# Best of All Worlds Architecture

> The ideal agent harness — Claude Code's production patterns + deepagentsjs's architectural patterns, built on raw Vercel AI SDK `generateText`.

---

## Design Principles

1. **Raw `generateText`/`streamText` only** — no `ToolLoopAgent`, no classes wrapping classes. Just function calls.
2. **Own the loop** — call `generateText` with `maxSteps: 1` per iteration. You control what happens between steps.
3. **Two middleware layers** — agent-level (deepagentsjs-style `beforeStep`/`afterStep`) + model-level (Vercel `wrapLanguageModel`)
4. **Steal production patterns from Claude Code** — retry, abort, concurrency, circuit breakers
5. **Steal architectural patterns from deepagentsjs** — backends, state, middleware, parity, self-calibrating compaction
6. **Subagents = `generateText` with `maxSteps > 1`** — a config object, not a class
7. **Keep it small** — ~2,000 LoC for the complete harness

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     Your Application                     │
└──────────────────────────┬──────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    Your Agent Loop                        │
│                                                          │
│  while (shouldContinue(state)) {                         │
│    state = beforeStep(state)          ← agent middleware │
│    result = generateText({            ← Vercel AI SDK    │
│      model,                             (maxSteps: 1)    │
│      messages: state.messages,                           │
│      tools,                                              │
│    })                                                    │
│    toolResults = parallelExecute(     ← Claude Code      │
│      result.toolCalls,                  pattern           │
│      permissions,                                        │
│    )                                                     │
│    state = afterStep(state, result)   ← agent middleware │
│  }                                                       │
│                                                          │
│  Subagent calls:                                         │
│    generateText({ ...subConfig, maxSteps: 20 })          │
│    (just a function call, no wrapper)                    │
└──────────────────────────┬──────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────┐
│  Model Middleware (Vercel wrapLanguageModel)              │
│  [differentiated retry, logging, caching]                │
└──────────────────────────┬──────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────┐
│  Vercel AI SDK: generateText / streamText                │
│  Any provider: Anthropic, OpenAI, Google, etc.           │
└─────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. The Loop (yours)

```typescript
async function* runAgent(input: string, config: HarnessConfig) {
  let state: AgentState = {
    messages: [{ role: 'user', content: input }],
    usage: { promptTokens: 0, completionTokens: 0 },
    stepCount: 0,
  }

  while (shouldContinue(state, config)) {
    // Agent middleware: compaction, memory, parity patching
    state = await runBeforeStep(config.middleware, state)

    // Vercel AI SDK does the LLM call (maxSteps: 1 = single call)
    const result = await generateText({
      model: config.model,
      system: config.system,
      messages: state.messages,
      tools: config.tools,
      maxSteps: 1,
    })

    // Your tool execution: parallel, permission-gated
    // (or let Vercel auto-execute if you don't need parallel/permissions yet)
    state = applyResult(state, result)

    // Agent middleware: compaction check, telemetry
    state = await runAfterStep(config.middleware, state)

    yield state
    if (!result.toolCalls.length) { state.exitReason = 'completed'; break }
  }
  yield state
}
```

**Why `maxSteps: 1`?** So you can run compaction, permissions, parity patching, and abort checks between every LLM call. Vercel's built-in loop doesn't expose these hook points.

### 2. Agent Middleware (from deepagentsjs)

```typescript
interface AgentMiddleware {
  name: string
  beforeRun?: (state: AgentState) => Promise<AgentState>
  beforeStep?: (state: AgentState) => Promise<AgentState>
  afterStep?: (state: AgentState) => Promise<AgentState>
  afterRun?: (state: AgentState) => Promise<AgentState>
}
```

Deterministic ordering:
```
1. MemoryMiddleware       — load AGENTS.md, inject into system prompt
2. CompactionMiddleware   — compact if approaching context limit
3. ParityMiddleware       — patch dangling tool calls
4. PermissionMiddleware   — pre-execution tool gates
5. ...your custom middleware...
```

### 3. Model Middleware (from Vercel)

```typescript
const model = wrapLanguageModel({
  model: anthropic('claude-sonnet-4-5-20250929'),
  middleware: [
    retryMiddleware,    // differentiated: 429 vs 529 vs 401 (Claude Code pattern)
    loggingMiddleware,
    cachingMiddleware,
  ],
})
```

### 4. Parallel Tool Executor (from Claude Code)

```typescript
// Per-tool concurrency declaration
const tools = {
  readFile:  { ...def, concurrencySafe: true },   // can run in parallel
  glob:      { ...def, concurrencySafe: true },
  grep:      { ...def, concurrencySafe: true },
  bash:      { ...def, concurrencySafe: false },   // exclusive access
  writeFile: { ...def, concurrencySafe: false },
}

// Safe tools run in parallel. Unsafe run sequentially.
// Bash errors cancel siblings via batchAbort controller.
// Results returned in original order.
```

### 5. Context Manager (hybrid: deepagentsjs + Claude Code)

| Feature | Source |
|---|---|
| Self-calibrating token estimation | deepagentsjs — learns from overflow errors |
| Safe cutoff points | deepagentsjs — never orphan AI/Tool pairs |
| Large result auto-eviction | deepagentsjs — >20K tokens saved to backend |
| Circuit breaker (max 3 failures) | Claude Code — stops runaway compaction |
| Spiral guard (`hasAttemptedReactive`) | Claude Code — prevents infinite loops |
| Summarization via `generateText` | Your code — uses the same Vercel SDK |

### 6. Backend Protocol (from deepagentsjs)

```typescript
interface Backend {
  read(path: string): Promise<string>
  write(path: string, content: string): Promise<void>
  edit(path: string, old: string, replacement: string): Promise<void>
  ls(path: string): Promise<string[]>
  exists(path: string): Promise<boolean>
}

class MemoryBackend implements Backend { ... }     // tests
class FilesystemBackend implements Backend { ... }  // production
```

### 7. Permission Gate (from Claude Code)

- Pre-execution check before every tool call
- Wildcard rules: `{ tool: 'bash', pattern: 'git *', action: 'allow' }`
- Denial fed back to LLM as a tool result message so it can adapt

### 8. Subagents (just `generateText`)

```typescript
// A subagent is a config object:
const researchConfig = {
  model: anthropic('claude-sonnet-4-5-20250929'),
  system: 'You are a research agent. Summarize findings concisely.',
  tools: { search, readFile },
  maxSteps: 20,
}

// Run it — just a function call:
const { text } = await generateText({ ...researchConfig, prompt: task })

// Expose as a tool in the main loop:
const researchTool = tool({
  description: 'Delegate research to a specialized agent',
  parameters: z.object({ task: z.string() }),
  execute: async ({ task }) => {
    const { text } = await generateText({ ...researchConfig, prompt: task })
    return text  // main agent sees summary only
  },
})
```

No `ToolLoopAgent`. No classes. Just `generateText` with a config spread.

---

## What Comes From Where

| Component | Pattern Source | Implementation |
|---|---|---|
| LLM call | Vercel AI SDK | `generateText({ maxSteps: 1 })` |
| Model middleware (retry, cache) | Vercel AI SDK | `wrapLanguageModel()` |
| Tool schemas | Vercel AI SDK | `tool()` + Zod |
| Agent middleware pipeline | deepagentsjs | `beforeStep` / `afterStep` interface |
| Backend abstraction | deepagentsjs | `MemoryBackend` / `FilesystemBackend` |
| Self-calibrating compaction | deepagentsjs | Dynamic `multiplier` on overflow |
| Safe cutoff points | deepagentsjs | `findSafeCutoff()` |
| Tool parity patching | deepagentsjs | `patchMessageParity()` |
| Differentiated retry | Claude Code | 429 vs 529 vs 401 vs ECONNRESET |
| Parallel tool execution | Claude Code | `isConcurrencySafe` per tool |
| Sibling abort hierarchy | Claude Code | `batchAbort` controller |
| Circuit breaker on compaction | Claude Code | Max 3 consecutive failures |
| Permission gates + denial feedback | Claude Code | Rules engine → denial as tool result |
| Named exit reasons | Claude Code | Every loop exit is named and tracked |
| Subagents | Both (same idea) | `generateText({ maxSteps: 20 })` |

---

## What You DON'T Build

Product concerns — skip these:

- Terminal UI / React components
- 40+ tools (build what you need)
- IDE bridge / OAuth / MDM
- Session persistence (add later)
- Telemetry (add later)
- Plugin marketplace

---

## Dependency Map

```
Your Harness (~2,000 LoC)
├── ai                    — generateText, streamText, tool, wrapLanguageModel
├── @ai-sdk/anthropic     — (or any provider)
├── zod                   — tool input schemas
└── nothing else
```

No LangChain. No LangGraph. No `ToolLoopAgent`. Just raw Vercel AI SDK functions + your harness code.

---

## See Also

- [Decisions](06_harness-decisions.md) — Why build your own and what to use from where
- [Patterns to Steal](09_harness-patterns-to-steal.md) — 8 patterns with complete TypeScript code
- [Build Guide](10_harness-build-guide.md) — Phase-by-phase implementation with runnable code
- [Three Systems Deep Dive](03_harness-deep-dive.md) — Source analysis of all three systems
- [What's Better Where](05_harness-tradeoffs.md) — Tradeoff analysis per dimension
- [Implementation Guide (legacy)](11_harness-implementation-guide-legacy.md) — Earlier version of the build guide
