# Best of All Worlds Architecture

> The ideal agent harness, synthesized from Claude Code, deepagentsjs, and Vercel AI SDK.

---

## Design Principles

1. **Vercel AI SDK as the foundation** — use `generateText`/`streamText` for the LLM call, not a custom API client
2. **Own the loop** — don't rely on Vercel's built-in `stopWhen` for the outer loop; wrap it for control
3. **Two middleware layers** — agent-level (deepagentsjs-style) + model-level (Vercel-style)
4. **Steal production patterns from Claude Code** — retry, abort, concurrency, circuit breakers
5. **Steal architectural patterns from deepagentsjs** — backends, state, middleware, parity
6. **Keep it small** — target ~3-5K LoC for the harness itself

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     Your Application                     │
└──────────────────────────┬──────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    AgentHarness                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Agent Middleware Pipeline (deepagentsjs-style)   │    │
│  │  beforeRun → wrapStep → afterRun                │    │
│  │  [context, memory, permissions, compaction, ...]  │    │
│  └──────────────────────┬──────────────────────────┘    │
│                         ▼                                │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Outer Loop (you own this)                        │    │
│  │  while (shouldContinue(state)) {                 │    │
│  │    state = await runStep(state)                   │    │
│  │  }                                                │    │
│  └──────────────────────┬──────────────────────────┘    │
│                         ▼                                │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Step Execution                                    │    │
│  │  1. Pre-step middleware (context mgmt, memory)    │    │
│  │  2. Call LLM (via streamText + model middleware)  │    │
│  │  3. Stream-and-execute tools (parallel executor)  │    │
│  │  4. Post-step middleware (compaction check)        │    │
│  │  5. Return updated state                          │    │
│  └──────────────────────┬──────────────────────────┘    │
│                         ▼                                │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Model Middleware (Vercel wrapLanguageModel)       │    │
│  │  [retry, logging, caching, prompt injection]      │    │
│  └──────────────────────┬──────────────────────────┘    │
│                         ▼                                │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Vercel AI SDK (streamText / generateText)         │    │
│  │  Any provider: Anthropic, OpenAI, Google, etc.    │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. AgentHarness (the outer loop)

```typescript
interface AgentHarnessConfig {
  model: LanguageModel
  tools: Record<string, Tool>
  middleware: AgentMiddleware[]
  stopConditions: StopCondition[]
  retryConfig: RetryConfig
  abortSignal?: AbortSignal
  backend: Backend
  initialState?: Partial<AgentState>
}

// The harness owns the loop — Vercel AI SDK is used per-step only
class AgentHarness {
  async *run(input: string): AsyncGenerator<HarnessEvent> {
    let state = this.initState(input)
    state = await this.runMiddleware('beforeRun', state)

    while (this.shouldContinue(state)) {
      state = await this.runMiddleware('beforeStep', state)
      const stepResult = await this.executeStep(state)
      state = this.applyStepResult(state, stepResult)
      state = await this.runMiddleware('afterStep', state)
      yield { type: 'step', state, stepResult }
    }

    state = await this.runMiddleware('afterRun', state)
    yield { type: 'done', state }
  }
}
```

**Why own the loop?** Vercel's built-in loop (`stopWhen`) doesn't give you middleware hooks between steps, doesn't support hierarchical abort, and doesn't let you run context management between iterations.

### 2. Agent State (deepagentsjs-inspired)

```typescript
interface AgentState {
  messages: Message[]
  files: Map<string, FileData>       // backend-managed
  todos: TodoItem[]
  usage: { inputTokens: number; outputTokens: number }
  stepCount: number
  exitReason?: ExitReason
  compaction: CompactionState
  metadata: Record<string, unknown>  // middleware can extend
}

type ExitReason =
  | 'completed'          // LLM produced final response
  | 'max_steps'          // step limit reached
  | 'budget_exhausted'   // token/cost budget exceeded
  | 'context_overflow'   // unrecoverable context overflow
  | 'aborted'            // user cancelled
  | 'error'              // unrecoverable error
  | 'permission_denied'  // user denied critical permission
```

State updates via **typed update functions** (not raw mutation):

```typescript
function updateState(state: AgentState, update: Partial<AgentState>): AgentState {
  return { ...state, ...update }
}
```

### 3. Agent Middleware Pipeline (deepagentsjs-inspired)

```typescript
interface AgentMiddleware {
  name: string
  beforeRun?: (state: AgentState) => Promise<AgentState>
  beforeStep?: (state: AgentState) => Promise<AgentState>
  wrapModelCall?: (state: AgentState, callModel: CallModelFn) => Promise<ModelResult>
  afterStep?: (state: AgentState, result: StepResult) => Promise<AgentState>
  afterRun?: (state: AgentState) => Promise<AgentState>
  tools?: Record<string, Tool>  // middleware can contribute tools
}
```

**Middleware ordering** (deterministic):

```
1. MemoryMiddleware       — load AGENTS.md, inject into system prompt
2. PermissionMiddleware   — pre-execution tool gates
3. CompactionMiddleware   — context management before each step
4. ParityMiddleware       — patch dangling tool calls
5. ...custom middleware...
```

### 4. Model Middleware (Vercel-native)

```typescript
const retryMiddleware = {
  wrapGenerate: async ({ doGenerate, params }) => {
    return differentiatedRetry(doGenerate, params)
  },
  wrapStream: async ({ doStream, params }) => {
    return differentiatedRetry(() => doStream(), params)
  },
}

const model = wrapLanguageModel({
  model: anthropic('claude-sonnet-4-5-20250929'),
  middleware: [retryMiddleware, loggingMiddleware, cachingMiddleware],
})
```

### 5. Parallel Tool Executor (Claude Code-inspired)

```typescript
interface ToolExecutorConfig {
  tools: Record<string, Tool>
  permissionCheck: (toolName: string, input: unknown) => Promise<PermissionResult>
  parentAbort: AbortController
}

class ParallelToolExecutor {
  private batchAbort: AbortController  // child of parentAbort

  async execute(toolCalls: ToolCall[]): Promise<ToolResult[]> {
    const classified = toolCalls.map(tc => ({
      ...tc,
      concurrencySafe: this.tools[tc.name].concurrencySafe ?? false,
    }))

    // Execute concurrency-safe tools in parallel, non-safe sequentially
    // Bash errors cancel siblings via batchAbort
    // Results returned in original order
  }
}
```

### 6. Differentiated Retry (Claude Code-inspired)

```typescript
interface RetryConfig {
  maxRetries: number           // default: 10
  baseDelayMs: number          // default: 500
  maxOverloadRetries: number   // default: 3
  foregroundOnly529: boolean   // default: true
  authRefresh?: () => Promise<void>
  modelFallback?: string
}

async function differentiatedRetry<T>(
  operation: () => Promise<T>,
  config: RetryConfig,
): Promise<T> {
  for (let attempt = 0; attempt <= config.maxRetries; attempt++) {
    try {
      return await operation()
    } catch (error) {
      if (isRateLimit(error))    → exponentialBackoff(attempt)
      if (isOverload(error))     → if (overloadCount >= 3) throw
      if (isAuthError(error))    → await config.authRefresh?.(); recreateClient()
      if (isConnectionError(error)) → reconnect()
      if (isUnrecoverable(error)) → throw
    }
  }
}
```

### 7. Context Manager (hybrid)

```typescript
interface CompactionState {
  tokenEstimationMultiplier: number  // deepagentsjs: self-calibrating
  consecutiveFailures: number         // Claude Code: circuit breaker
  hasAttemptedReactive: boolean       // Claude Code: spiral guard
}

class ContextManager {
  // deepagentsjs: self-calibrating estimation
  estimateTokens(messages: Message[]): number {
    return rawEstimate(messages) * this.state.tokenEstimationMultiplier
  }

  // deepagentsjs: safe cutoff
  findSafeCutoff(messages: Message[], targetIndex: number): number {
    // Never split AI message from its tool results
  }

  // deepagentsjs: auto-evict large results
  evictLargeResults(messages: Message[], threshold: number): Message[] {
    // Save to backend, replace with truncated preview
  }

  // Claude Code: circuit breaker
  shouldCompact(state: AgentState): boolean {
    if (state.compaction.consecutiveFailures >= 3) return false
    return this.estimateTokens(state.messages) > this.threshold
  }

  // Hybrid: summarize with safety
  async compact(state: AgentState): Promise<AgentState> {
    try {
      const cutoff = this.findSafeCutoff(state.messages, ...)
      const summary = await this.summarize(state.messages.slice(0, cutoff))
      return { ...state, messages: [summary, ...state.messages.slice(cutoff)] }
    } catch (error) {
      if (isContextOverflow(error)) {
        // deepagentsjs: recalibrate
        this.state.tokenEstimationMultiplier *= (observedRatio * 1.1)
        // Claude Code: track failure
        this.state.consecutiveFailures++
      }
    }
  }
}
```

### 8. Backend Protocol (deepagentsjs-inspired)

```typescript
interface Backend {
  read(path: string, options?: { offset?: number; limit?: number }): Promise<ReadResult>
  write(path: string, content: string): Promise<WriteResult>
  edit(path: string, oldStr: string, newStr: string): Promise<EditResult>
  ls(path: string): Promise<ListResult>
  glob(pattern: string): Promise<string[]>
  grep(pattern: string, options?: GrepOptions): Promise<SearchResult>
  execute?(command: string, options?: ExecOptions): Promise<ExecResult>
}

// In-memory for testing
class StateBackend implements Backend { ... }

// Real filesystem for production
class FilesystemBackend implements Backend { ... }

// Route by path prefix
class CompositeBackend implements Backend { ... }
```

### 9. Permission Gate (Claude Code-inspired)

```typescript
interface PermissionConfig {
  mode: 'prompt' | 'auto-approve' | 'deny-all'
  rules: PermissionRule[]  // e.g. { tool: 'bash', pattern: 'git *', action: 'allow' }
  onDenied: (tool: string, input: unknown) => ToolResult  // feed back to LLM
}

// Pre-execution check
async function checkPermission(
  tool: string,
  input: unknown,
  config: PermissionConfig,
): Promise<{ allowed: boolean; message?: string }> {
  // Check rules first (fast path)
  // Then prompt user if mode === 'prompt'
  // Return denial message for LLM feedback
}
```

---

## What You DON'T Build

These are product concerns, not harness concerns:

- Terminal UI (React/Ink) — that's Claude Code's product
- 40+ tools — build what you need
- IDE bridge — product concern
- OAuth/JWT/MDM — product concern
- Session persistence — optional, add later
- Telemetry — optional, add later
- Plugin marketplace — product concern

---

## Dependency Map

```
Your Harness (~3-5K LoC)
├── ai (Vercel AI SDK)           — generateText, streamText, tool, wrapLanguageModel
├── @ai-sdk/anthropic            — (or any provider)
├── zod                          — tool input schemas
└── (no other framework dependencies)
```

No LangChain. No LangGraph. Just Vercel AI SDK + your harness code.

---

## See Also

- [Three Systems Deep Dive](harness-deep-dive.md)
- [What's Similar vs Different](harness-comparison.md)
- [What's Better Where and Why](harness-tradeoffs.md)
- [Implementation Guide](harness-implementation-guide.md)
