# Implementation Guide

> How to actually build the best-of-all-worlds agent harness on Vercel AI SDK, phase by phase.

---

## Phase 1: Core Loop + Tools (Day 1-2)

### Step 1.1: Own the loop, use Vercel per-step

```typescript
// src/harness.ts
import { streamText, generateText, tool, type ToolResult } from 'ai'
import { anthropic } from '@ai-sdk/anthropic'
import { z } from 'zod'

type ExitReason = 'completed' | 'max_steps' | 'budget_exhausted' |
  'context_overflow' | 'aborted' | 'error' | 'permission_denied'

interface AgentState {
  messages: CoreMessage[]
  usage: { inputTokens: number; outputTokens: number }
  stepCount: number
  exitReason?: ExitReason
}

interface HarnessConfig {
  model: Parameters<typeof streamText>[0]['model']
  tools: Parameters<typeof streamText>[0]['tools']
  system?: string
  maxSteps?: number
  maxTokenBudget?: number
  abortSignal?: AbortSignal
}

async function* runAgent(
  input: string,
  config: HarnessConfig,
): AsyncGenerator<AgentState> {
  const state: AgentState = {
    messages: [{ role: 'user', content: input }],
    usage: { inputTokens: 0, outputTokens: 0 },
    stepCount: 0,
  }

  while (true) {
    // Check stop conditions
    if (state.stepCount >= (config.maxSteps ?? 100)) {
      state.exitReason = 'max_steps'
      break
    }
    if (config.maxTokenBudget &&
        state.usage.inputTokens + state.usage.outputTokens > config.maxTokenBudget) {
      state.exitReason = 'budget_exhausted'
      break
    }
    if (config.abortSignal?.aborted) {
      state.exitReason = 'aborted'
      break
    }

    // Single step via Vercel AI SDK (maxSteps: 1 = no internal loop)
    const result = await generateText({
      model: config.model,
      system: config.system,
      messages: state.messages,
      tools: config.tools,
      maxSteps: 1,  // WE own the loop, not Vercel
      abortSignal: config.abortSignal,
    })

    // Update state
    state.stepCount++
    state.usage.inputTokens += result.usage.promptTokens
    state.usage.outputTokens += result.usage.completionTokens

    // Append assistant message
    state.messages.push({ role: 'assistant', content: result.text })

    // If no tool calls, we're done
    if (!result.toolCalls.length) {
      state.exitReason = 'completed'
      yield state
      break
    }

    // Append tool results as messages
    for (const tc of result.toolResults) {
      state.messages.push({
        role: 'tool',
        content: [{ type: 'tool-result', toolCallId: tc.toolCallId, result: tc.result }],
      })
    }

    yield state
  }
}
```

**Why `maxSteps: 1`?** We call `generateText` once per loop iteration. This gives us full control between steps — middleware, compaction, permission checks, abort checks.

### Step 1.2: Define tools with Zod schemas

```typescript
const tools = {
  readFile: tool({
    description: 'Read a file from the filesystem',
    parameters: z.object({
      path: z.string().describe('Absolute file path'),
      offset: z.number().optional().describe('Line to start reading from'),
      limit: z.number().optional().describe('Max lines to read'),
    }),
    execute: async ({ path, offset, limit }) => {
      // your implementation
    },
  }),

  writeFile: tool({
    description: 'Write content to a file',
    parameters: z.object({
      path: z.string(),
      content: z.string(),
    }),
    execute: async ({ path, content }) => {
      // your implementation
    },
    // Custom property: not concurrency safe
    experimental_toToolResultContent: (result) => [{ type: 'text', text: String(result) }],
  }),
}
```

---

## Phase 2: Agent Middleware (Day 3-4)

### Step 2.1: Define the middleware interface

```typescript
// src/middleware.ts
interface AgentMiddleware {
  name: string
  beforeRun?: (state: AgentState) => Promise<AgentState>
  beforeStep?: (state: AgentState) => Promise<AgentState>
  afterStep?: (state: AgentState, result: StepResult) => Promise<AgentState>
  afterRun?: (state: AgentState) => Promise<AgentState>
  tools?: Parameters<typeof streamText>[0]['tools']
}

function applyMiddleware(
  middlewares: AgentMiddleware[],
  hook: 'beforeRun' | 'beforeStep' | 'afterStep' | 'afterRun',
  state: AgentState,
  extra?: StepResult,
): Promise<AgentState> {
  let s = state
  for (const mw of middlewares) {
    const fn = mw[hook]
    if (fn) {
      s = hook === 'afterStep'
        ? await (fn as any)(s, extra)
        : await fn(s)
    }
  }
  return s
}
```

### Step 2.2: Wire middleware into the loop

```typescript
async function* runAgent(input: string, config: HarnessConfig) {
  let state = initState(input)

  // Merge middleware tools into config tools
  const allTools = { ...config.tools }
  for (const mw of config.middleware ?? []) {
    if (mw.tools) Object.assign(allTools, mw.tools)
  }

  state = await applyMiddleware(config.middleware ?? [], 'beforeRun', state)

  while (true) {
    if (shouldStop(state, config)) break

    state = await applyMiddleware(config.middleware ?? [], 'beforeStep', state)

    const result = await generateText({
      model: config.model,
      system: config.system,
      messages: state.messages,
      tools: allTools,
      maxSteps: 1,
      abortSignal: config.abortSignal,
    })

    const stepResult = processResult(result)
    state = updateState(state, stepResult)
    state = await applyMiddleware(config.middleware ?? [], 'afterStep', state, stepResult)

    yield state

    if (!result.toolCalls.length) {
      state.exitReason = 'completed'
      break
    }
  }

  state = await applyMiddleware(config.middleware ?? [], 'afterRun', state)
  yield state
}
```

### Step 2.3: Build core middleware

```typescript
// Memory middleware (loads AGENTS.md into system prompt)
const memoryMiddleware: AgentMiddleware = {
  name: 'memory',
  beforeRun: async (state) => {
    const projectMemory = await tryReadFile('.agents/AGENTS.md')
    const userMemory = await tryReadFile('~/.agents/AGENTS.md')
    state.metadata.memory = [projectMemory, userMemory].filter(Boolean).join('\n---\n')
    return state
  },
  // Injected via system prompt in the harness config
}

// Parity middleware (patch dangling tool calls)
const parityMiddleware: AgentMiddleware = {
  name: 'parity',
  beforeStep: async (state) => {
    state.messages = patchDanglingToolCalls(state.messages)
    return state
  },
}
```

---

## Phase 3: Differentiated Retry (Week 1)

### Step 3.1: Build retry as Vercel model middleware

```typescript
// src/retry.ts
import { wrapLanguageModel } from 'ai'

interface RetryConfig {
  maxRetries: number
  baseDelayMs: number
  maxOverloadRetries: number
  onAuthError?: () => Promise<void>
  fallbackModel?: Parameters<typeof streamText>[0]['model']
}

function createRetryMiddleware(config: RetryConfig) {
  return {
    wrapGenerate: async ({ doGenerate, params }: any) => {
      let overloadCount = 0

      for (let attempt = 0; attempt <= config.maxRetries; attempt++) {
        try {
          return await doGenerate()
        } catch (error: any) {
          const status = error?.status ?? error?.statusCode

          // Rate limit (429): exponential backoff
          if (status === 429) {
            const delay = config.baseDelayMs * Math.pow(2, attempt)
            const retryAfter = error?.headers?.['retry-after']
            await sleep(retryAfter ? Number(retryAfter) * 1000 : delay)
            continue
          }

          // Overload (529): limited retries
          if (status === 529) {
            overloadCount++
            if (overloadCount >= config.maxOverloadRetries) throw error
            await sleep(config.baseDelayMs * Math.pow(2, attempt))
            continue
          }

          // Auth error (401/403): refresh and retry once
          if (status === 401 || status === 403) {
            if (config.onAuthError && attempt === 0) {
              await config.onAuthError()
              continue
            }
            throw error
          }

          // Connection reset: retry
          if (error?.code === 'ECONNRESET' || error?.code === 'EPIPE') {
            await sleep(config.baseDelayMs)
            continue
          }

          // Everything else: don't retry
          throw error
        }
      }
      throw new Error('Max retries exceeded')
    },

    // Same logic for wrapStream
    wrapStream: async ({ doStream, params }: any) => {
      // ... identical retry logic wrapping doStream()
    },
  }
}

// Usage:
const model = wrapLanguageModel({
  model: anthropic('claude-sonnet-4-5-20250929'),
  middleware: [createRetryMiddleware({
    maxRetries: 10,
    baseDelayMs: 500,
    maxOverloadRetries: 3,
    onAuthError: refreshTokens,
  })],
})
```

---

## Phase 4: Parallel Tool Executor (Week 2)

### Step 4.1: Replace Vercel's sequential execution

Instead of letting Vercel execute tools, intercept tool calls and run them yourself:

```typescript
// src/toolExecutor.ts
interface TrackedTool {
  call: ToolCall
  concurrencySafe: boolean
  status: 'queued' | 'executing' | 'completed'
  result?: ToolResult
  abortController: AbortController
}

class ParallelToolExecutor {
  private batchAbort: AbortController

  constructor(private parentAbort: AbortController) {
    this.batchAbort = new AbortController()
    // If parent aborts, abort batch
    parentAbort.signal.addEventListener('abort', () => {
      this.batchAbort.abort(parentAbort.signal.reason)
    }, { once: true })
  }

  async execute(
    toolCalls: ToolCall[],
    tools: Record<string, Tool>,
  ): Promise<ToolResult[]> {
    const tracked: TrackedTool[] = toolCalls.map(call => ({
      call,
      concurrencySafe: tools[call.toolName]?.concurrencySafe ?? false,
      status: 'queued',
      abortController: new AbortController(),
    }))

    // Group: concurrent-safe batch, then non-safe sequentially
    const safeBatch = tracked.filter(t => t.concurrencySafe)
    const unsafeBatch = tracked.filter(t => !t.concurrencySafe)

    // Run safe tools in parallel
    if (safeBatch.length > 0) {
      await Promise.all(safeBatch.map(t => this.runTool(t, tools)))
    }

    // Run unsafe tools sequentially
    for (const t of unsafeBatch) {
      if (this.batchAbort.signal.aborted) {
        t.result = { toolCallId: t.call.toolCallId, result: 'Cancelled: sibling error' }
        continue
      }
      await this.runTool(t, tools)

      // Bash errors cancel remaining
      if (t.call.toolName === 'bash' && t.result?.isError) {
        this.batchAbort.abort('sibling_error')
      }
    }

    // Return in original order
    return tracked.map(t => t.result!)
  }

  private async runTool(tracked: TrackedTool, tools: Record<string, Tool>) {
    try {
      tracked.status = 'executing'
      const tool = tools[tracked.call.toolName]
      tracked.result = await tool.execute(tracked.call.args, {
        abortSignal: tracked.abortController.signal,
      })
      tracked.status = 'completed'
    } catch (error) {
      tracked.result = {
        toolCallId: tracked.call.toolCallId,
        result: `Error: ${error}`,
        isError: true,
      }
      tracked.status = 'completed'
    }
  }
}
```

### Step 4.2: Use it in the loop

Instead of `maxSteps: 1` with auto-execution, use `toolChoice` to get tool calls without executing:

```typescript
// In your loop, use generateText with tools that have no execute function
// (declaration-only), then execute manually:
const result = await generateText({
  model: config.model,
  messages: state.messages,
  tools: declarationOnlyTools,  // no execute functions
  maxSteps: 1,
})

if (result.toolCalls.length > 0) {
  // Permission check first
  for (const tc of result.toolCalls) {
    const allowed = await checkPermission(tc.toolName, tc.args, config.permissions)
    if (!allowed) {
      // Feed denial back to LLM
      state.messages.push(denialMessage(tc))
      continue
    }
  }

  // Parallel execution
  const executor = new ParallelToolExecutor(parentAbort)
  const results = await executor.execute(result.toolCalls, config.tools)

  // Append results to messages
  for (const r of results) {
    state.messages.push(toolResultMessage(r))
  }
}
```

---

## Phase 5: Context Management (Week 3)

### Step 5.1: Self-calibrating token estimation

```typescript
// src/context.ts
class ContextManager {
  private multiplier = 1.0
  private consecutiveFailures = 0
  private hasAttemptedReactive = false

  estimateTokens(messages: CoreMessage[]): number {
    // Rough estimate: ~4 chars per token for English
    const chars = JSON.stringify(messages).length
    return Math.ceil((chars / 4) * this.multiplier)
  }

  // Called when ContextOverflowError occurs
  recalibrate(estimatedTokens: number, actualLimit: number) {
    const ratio = actualLimit / estimatedTokens
    if (ratio > this.multiplier) {
      this.multiplier *= ratio * 1.1  // 10% safety margin
    }
    this.consecutiveFailures++
  }

  shouldCompact(messages: CoreMessage[], contextWindow: number): boolean {
    if (this.consecutiveFailures >= 3) return false  // circuit breaker
    const threshold = contextWindow * 0.85  // 85% of context window
    return this.estimateTokens(messages) > threshold
  }

  findSafeCutoff(messages: CoreMessage[], targetIndex: number): number {
    // Walk backward from targetIndex
    // If we land on a tool result, include the preceding assistant message
    let i = targetIndex
    while (i > 0 && messages[i]?.role === 'tool') {
      i--  // include the assistant message that generated these tool calls
    }
    return i
  }

  async compact(
    messages: CoreMessage[],
    model: any,
    contextWindow: number,
  ): Promise<CoreMessage[]> {
    const cutoff = this.findSafeCutoff(messages, Math.floor(messages.length / 2))
    const toSummarize = messages.slice(0, cutoff)
    const toKeep = messages.slice(cutoff)

    const { text: summary } = await generateText({
      model,
      system: 'Summarize this conversation concisely, preserving key decisions and file changes.',
      messages: [{ role: 'user', content: JSON.stringify(toSummarize) }],
      maxSteps: 1,
    })

    this.consecutiveFailures = 0  // reset on success
    this.hasAttemptedReactive = false

    return [
      { role: 'user', content: `[Previous conversation summary]\n${summary}` },
      ...toKeep,
    ]
  }
}
```

### Step 5.2: Wire into middleware

```typescript
const compactionMiddleware: AgentMiddleware = {
  name: 'compaction',
  beforeStep: async (state) => {
    const ctx = state.contextManager
    if (ctx.shouldCompact(state.messages, state.contextWindow)) {
      state.messages = await ctx.compact(state.messages, state.model, state.contextWindow)
    }
    return state
  },
}
```

---

## Phase 6: Backend Abstraction (Week 3-4)

### Step 6.1: Define the protocol

```typescript
// src/backend.ts
interface ReadResult { content: string; lineCount: number }
interface WriteResult { path: string; bytesWritten: number }
interface EditResult { path: string; replacements: number }

interface Backend {
  read(path: string, opts?: { offset?: number; limit?: number }): Promise<ReadResult>
  write(path: string, content: string): Promise<WriteResult>
  edit(path: string, old: string, replacement: string): Promise<EditResult>
  ls(path: string): Promise<string[]>
  glob(pattern: string): Promise<string[]>
  grep(pattern: string, opts?: { path?: string }): Promise<string[]>
}
```

### Step 6.2: In-memory backend (for testing)

```typescript
class StateBackend implements Backend {
  private files = new Map<string, string>()

  async read(path: string) {
    const content = this.files.get(path)
    if (!content) throw new Error(`ENOENT: ${path}`)
    return { content, lineCount: content.split('\n').length }
  }

  async write(path: string, content: string) {
    this.files.set(path, content)
    return { path, bytesWritten: content.length }
  }

  async edit(path: string, old: string, replacement: string) {
    const content = this.files.get(path)
    if (!content) throw new Error(`ENOENT: ${path}`)
    if (!content.includes(old)) throw new Error(`String not found in ${path}`)
    this.files.set(path, content.replace(old, replacement))
    return { path, replacements: 1 }
  }

  // ... ls, glob, grep implementations over this.files
}
```

### Step 6.3: Filesystem backend (for production)

```typescript
import { readFile, writeFile, readdir } from 'fs/promises'
import { glob as globFn } from 'fast-glob'

class FilesystemBackend implements Backend {
  constructor(private rootDir: string) {}

  private resolve(path: string): string {
    const resolved = resolve(this.rootDir, path)
    if (!resolved.startsWith(this.rootDir)) throw new Error('Path traversal')
    return resolved
  }

  async read(path: string, opts?: { offset?: number; limit?: number }) {
    const content = await readFile(this.resolve(path), 'utf-8')
    const lines = content.split('\n')
    const sliced = lines.slice(opts?.offset ?? 0, (opts?.offset ?? 0) + (opts?.limit ?? lines.length))
    return { content: sliced.join('\n'), lineCount: sliced.length }
  }

  // ... write, edit, ls, glob, grep over real filesystem
}
```

---

## Phase Summary & Effort

| Phase | What | LoC | Time |
|---|---|---|---|
| 1 | Core loop + tools | ~200 | Day 1-2 |
| 2 | Agent middleware pipeline | ~300 | Day 3-4 |
| 3 | Differentiated retry | ~200 | Week 1 |
| 4 | Parallel tool executor + permissions | ~400 | Week 2 |
| 5 | Context management | ~300 | Week 3 |
| 6 | Backend abstraction | ~400 | Week 3-4 |
| **Total** | **Core harness** | **~1,800** | **~4 weeks** |

### Optional additions (add when needed):

| Feature | LoC | When to add |
|---|---|---|
| Sub-agent spawning | ~300 | When you need delegation |
| Memory system (AGENTS.md) | ~150 | When you need persistence |
| Tool call parity patching | ~200 | When you add non-Anthropic providers |
| Streaming tool execution | ~300 | When latency matters (stream-and-execute) |
| Hierarchical abort (3-level) | ~150 | When you add parallel tools |

---

## Key Decisions Recap

| Decision | Choice | Why |
|---|---|---|
| Use Vercel AI SDK | Yes, for LLM calls only | Model-agnostic, good streaming, don't reinvent API client |
| Own the loop | Yes, `maxSteps: 1` per call | Full control between steps for middleware/compaction/abort |
| Use LangGraph | No | Too heavyweight, ties you to LangChain ecosystem |
| Use deepagentsjs | No (steal patterns, not code) | It's LangGraph-dependent; take the ideas, reimplement |
| Middleware: two layers | Agent-level + model-level | Agent concerns (compaction) vs model concerns (retry) |
| Parallel tools | Build it | Biggest perf win, no framework provides it |
| Backend abstraction | Build it | Essential for testing; ~200 LoC for both backends |

---

## See Also

- [Three Systems Deep Dive](03_harness-deep-dive.md)
- [What's Similar vs Different](04_harness-comparison.md)
- [What's Better Where and Why](05_harness-tradeoffs.md)
- [Best of All Worlds Architecture](07_harness-best-of-all-worlds.md)
