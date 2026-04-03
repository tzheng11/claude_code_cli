# Three Agent Harnesses: Deep Dive

> Source-code-level analysis of Claude Code, deepagentsjs, and Vercel AI SDK's agent primitives.

---

## 1. Claude Code (`src/QueryEngine.ts` + `src/query.ts`)

### What It Is

A production CLI agent with a custom-built harness. 512K+ LoC, Anthropic-only, vertically integrated from terminal UI to API layer.

### The Loop (source: `src/query.ts`)

```
while (true) {
  // 1. Pre-loop: 4-layer context cascade (snip → microcompact → collapse → autocompact)
  // 2. Call Anthropic API with streaming
  // 3. As tokens stream in, start executing tools immediately (StreamingToolExecutor)
  // 4. Permission check before each tool (checkPermissions → rules engine → user prompt)
  // 5. Collect tool results, feed back as messages
  // 6. Check 14 possible exit conditions
  // 7. If tool calls remain and no exit triggered → loop
}
```

Exit conditions: `completed`, `max_turns`, `prompt_too_long`, `aborted_streaming`, `aborted_tools`, `stop_hook_prevented`, `max_output_tokens_escalate`, `max_output_tokens_recovery`, `blocking_limit`, `model_error`, `hook_stopped`, `image_error`, `budget_exhausted`.

### Query State (`src/query.ts:268`)

```typescript
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState
  maxOutputTokensRecoveryCount: number   // up to 3 retries
  hasAttemptedReactiveCompact: boolean   // spiral guard
  turnCount: number
  transition: Continue | undefined
}
```

### Retry System (`src/services/api/withRetry.ts`)

An async generator that yields error messages while retrying:

- **10 max retries** (configurable)
- **429 (rate limit)**: exponential backoff, 500ms base
- **529 (overload)**: max 3 retries, **only for foreground queries** — background work (summaries, classifiers) bails immediately to avoid cascade amplification
- **401/403**: refresh OAuth, recreate API client
- **ECONNRESET/EPIPE**: disable keep-alive, reconnect
- **Model fallback**: `FallbackTriggeredError` switches to fallback model, strips thinking blocks

### Tool Execution (`src/services/tools/StreamingToolExecutor.ts`)

Starts tools **as they stream in** (before the LLM finishes its response):

```typescript
canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executing = this.tools.filter(t => t.status === 'executing')
  return executing.length === 0 ||
    (isConcurrencySafe && executing.every(t => t.isConcurrencySafe))
}
```

- Concurrency-safe tools (Glob, Grep, FileRead) run in parallel
- Non-safe tools (Bash, FileWrite) get exclusive access
- Results buffered and emitted in original order
- **Sibling abort**: Bash error cancels parallel siblings without killing the query
- **Three-level abort hierarchy**: parent (query) → sibling (batch) → per-tool

### Context Management (`src/services/compact/`)

**4-layer cascade** applied proactively before each API call:

| Layer | What It Does |
|---|---|
| Snip | Lightweight message trimming |
| Microcompact | Targeted compression |
| Context collapse | Structural reduction |
| Auto-compact | Full LLM-powered summarization |

**Auto-compact threshold**: `effectiveContextWindow - 13K buffer tokens`

**Circuit breaker**: `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3` — stops retrying after 3 failures. Added because production data showed sessions hitting 3,272 consecutive failures wasting ~250K API calls/day.

**Reactive compact**: on `prompt_too_long` API error, guarded by `hasAttemptedReactiveCompact` to prevent infinite loops.

### Permission System (`src/hooks/toolPermission/`)

Every tool invocation passes through `checkPermissions()`:
- Wildcard rules: `Bash(git *)`, `FileRead(*)`
- Modes: `default`, `plan`, `auto`, `bypassPermissions`
- Denials fed back to LLM as messages so it can adapt

### Hook Lifecycle (`src/utils/hooks.ts`)

`PreToolUse` → `PostToolUse`/`PostToolUseFailure` → `Stop` → `SessionEnd` — plugins and project configs can intercept at each point.

---

## 2. deepagentsjs (`libs/deepagents/src/`)

### What It Is

A composable agent library (~5K LoC) built on LangGraph. Model-agnostic (Anthropic, OpenAI, Google, etc.), middleware-based, with pluggable backends.

### The Loop (source: `src/agent.ts`)

```typescript
const agent = createDeepAgent({
  model,
  tools,
  middleware: [
    TodoListMiddleware,
    SkillsMiddleware,
    FilesystemMiddleware,
    SubAgentMiddleware,
    SummarizationMiddleware,
    PatchToolCallsMiddleware,
    ...customMiddleware,
    CacheMiddleware,
    MemoryMiddleware,
  ],
  subagents: [...],
  recursionLimit: 10_000,
})
```

The loop is LangGraph's `ReactAgent` — call model, check for tool calls, execute, feed back, repeat. `recursionLimit: 10_000` is the safety net.

### Middleware Pipeline (source: `src/middleware/`)

Each middleware implements up to three hooks:

| Hook | When | What It Does |
|---|---|---|
| `beforeAgent` | Before loop starts | Load memory, parse skills, patch dangling tool calls |
| `wrapModelCall` | Before each LLM call | Inject system prompt additions, memory, skill summaries |
| `afterAgent` | After loop ends | Handle async subagent completions, callbacks |

**Deterministic order**: todo → skills → fs → subagents → summarization → patch → async → custom → cache → memory → HITL.

### Tool System (source: `src/middleware/fs.ts`)

7 built-in filesystem tools: `ls`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `execute`.

**Large result auto-eviction**: tool outputs >20K tokens saved to `/large_tool_results/` with truncated preview. HumanMessages >50K tokens evicted to `/conversation_history/`.

### Summarization (source: `src/middleware/summarization.ts`)

**Three parallel triggers**: message count, token count, or fraction of max context.

**Self-calibrating token estimation**:
```
On ContextOverflowError:
  observedRatio = maxInputTokens / measuredTokens
  multiplier *= observedRatio * 1.1
```
Learns the gap between estimated and actual tokens dynamically.

**Safe cutoff**: `findSafeCutoffPoint()` never splits AI/Tool message pairs.

**Emergency compaction**: `compactToolResults()` truncates tool outputs proportionally when summarization alone isn't enough.

### Tool Call Parity (source: `src/middleware/patch_tool_calls.ts`)

Two-layer enforcement:
1. `beforeAgent`: patch state at loop start
2. `wrapModelCall`: safety net before each model call

Inserts synthetic cancellation messages for dangling tool calls. Removes orphaned ToolMessages. Essential for multi-provider support (Google Gemini requires strict 1:1 parity).

### Backend Abstraction (source: `src/backends/`)

| Backend | Description |
|---|---|
| `StateBackend` | Ephemeral, in-memory (default) |
| `StoreBackend` | Persistent via LangGraph BaseStore |
| `FilesystemBackend` | Direct filesystem with symlink/traversal protection |
| `LocalShellBackend` | Filesystem + shell execution (dev only) |
| `CompositeBackend` | Path-prefix routing across backends |
| `LangSmithSandbox` | Remote sandboxed execution |

### Sub-Agents (source: `src/middleware/subagents.ts`)

Three variants:
- **Sync**: Execute within main context, filtered parent state
- **Compiled**: Pre-built LangGraph runnable
- **Async**: Remote execution via Agent Protocol (launch → poll → collect)

State isolation: subagents receive filtered state (messages, todos, structuredResponse excluded).

### Memory (source: `src/middleware/memory.ts`)

Loads `AGENTS.md` files (project + user scope) and injects into system prompt. Modeled after Claude Code's `CLAUDE.md` pattern.

---

## 3. Vercel AI SDK (`ai` package)

### What It Is

A minimal, model-agnostic SDK providing `generateText()` and `streamText()` with built-in multi-step tool execution. Not a framework — a primitive.

### The Loop (source: `generateText` / `streamText`)

```typescript
const result = await generateText({
  model: anthropic('claude-sonnet-4-5-20250929'),
  tools: { myTool: tool({ ... }) },
  stopWhen: hasNoToolCalls(),          // or stepCountIs(10), tokenUsageExceeds(50000)
  prepareStep: ({ steps, stepNumber }) => ({
    // Override model, tools, system prompt per step
  }),
  maxRetries: 2,
  abortSignal: controller.signal,
  onStepFinish: (step) => { /* observe */ },
})
```

The loop runs internally: call model → if tool calls and `stopWhen` not met → execute tools → feed results → repeat.

### What It Gives You

| Feature | Details |
|---|---|
| **Tool definition** | `tool({ description, inputSchema: z.object(...), execute })` |
| **Loop control** | `stopWhen` conditions: `hasNoToolCalls()`, `stepCountIs(n)`, `tokenUsageExceeds(n)` |
| **Per-step customization** | `prepareStep` can swap model, tools, system prompt each iteration |
| **Streaming** | `streamText` with `fullStream` events: text, tool-call, tool-result, start-step, finish-step |
| **Abort** | `abortSignal` + `onAbort` callback |
| **Retry** | `maxRetries: 2` (default), automatic on failed requests |
| **Timeout** | `timeout: { totalMs, stepMs }` |
| **Callbacks** | `onStepFinish`, `onFinish`, `onChunk`, experimental lifecycle hooks |
| **Model middleware** | `wrapLanguageModel({ model, middleware })` with `transformParams`, `wrapGenerate`, `wrapStream` |
| **Tool repair** | `experimental_repairToolCall` for fixing malformed tool calls |
| **Error events** | `fullStream` yields `error` and `tool-error` event types |

### What It Does NOT Give You

- No context/token management (no compaction, no summarization)
- No sub-agent spawning
- No permission system
- No backend abstraction (no filesystem, no sandbox)
- No memory system
- No tool concurrency control (sequential only)
- No hierarchical abort (single AbortSignal)
- No differentiated retry (same strategy for all errors)
- No circuit breakers
- No tool call parity enforcement

### Model Middleware (`wrapLanguageModel`)

```typescript
const middleware = {
  transformParams: async ({ params }) => {
    // Modify prompts, inject context before EVERY call
    return { ...params, prompt: [...params.prompt, ragContext] }
  },
  wrapGenerate: async ({ doGenerate, params }) => {
    // Intercept non-streaming: caching, logging, retry
    return doGenerate()
  },
  wrapStream: async ({ doStream, params }) => {
    // Intercept streaming: transform chunks, log
    const { stream, ...rest } = await doStream()
    return { stream: transformedStream, ...rest }
  },
}
```

Composable: `wrapLanguageModel({ model, middleware: [first, second] })` applies as `first(second(model))`.

---

## Summary: What Each System Owns

| Concern | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| Tool-call loop | Custom `while(true)` | LangGraph ReactAgent | Built-in `generateText`/`streamText` |
| Loop guard | `maxTurns` + 14 exit paths | `recursionLimit: 10_000` | `stopWhen` conditions |
| Tool execution | Streaming parallel (concurrency-safe) | Sequential (LangGraph default) | Sequential (built-in) |
| Retry | Differentiated by error type | None (LangGraph default) | `maxRetries: 2` (uniform) |
| Context management | 4-layer cascade + circuit breakers | Self-calibrating summarization | None |
| Permissions | Full rules engine + denial feedback | None | None |
| Sub-agents | Teams, messaging, worktree isolation | 3 variants (sync, compiled, async) | None |
| Backend abstraction | None (real FS only) | 6 pluggable backends | None |
| Middleware | Ad-hoc (hooks, plugins, observers) | Unified pipeline (11+ middleware) | Model-level only (`wrapLanguageModel`) |
| Memory | CLAUDE.md files | AGENTS.md files | None |
| State management | Global mutable AppState | LangGraph reducers + Commands | Steps array (immutable) |
| Tool parity | Implicit (always produces results) | Explicit patching middleware | `experimental_repairToolCall` |
| Abort | 3-level hierarchy | LangGraph interrupts | Single AbortSignal |
| Model support | Anthropic only | Any LangChain model | Any AI SDK provider |

---

## See Also

- [What's Similar vs Different](04_harness-comparison.md)
- [What's Better Where and Why](05_harness-tradeoffs.md)
- [Best of All Worlds Architecture](07_harness-best-of-all-worlds.md)
- [Implementation Guide](11_harness-implementation-guide-legacy.md)
