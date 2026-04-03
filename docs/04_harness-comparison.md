# What's Similar vs Different

> Side-by-side comparison of Claude Code, deepagentsjs, and Vercel AI SDK agent harnesses.

---

## What's Similar (All Three Share)

### 1. The Fundamental Pattern

All three implement the same core loop:

```
Call LLM → extract tool calls → execute tools → feed results back → repeat
```

This is the universal agentic pattern. The differences are entirely in what surrounds this loop.

### 2. Zod-Based Tool Schemas

All three validate tool inputs with Zod:

```typescript
// Vercel AI SDK
tool({ inputSchema: z.object({ path: z.string() }), execute: async (input) => { ... } })

// deepagentsjs (via LangChain)
tool({ schema: z.object({ path: z.string() }), func: async (input) => { ... } })

// Claude Code
// Each tool in src/tools/ defines inputSchema as a Zod schema
```

### 3. Streaming Support

All three can stream LLM responses token-by-token:
- **Claude Code**: Anthropic streaming API + custom event handling
- **deepagentsjs**: LangGraph streaming events
- **Vercel AI SDK**: `streamText()` with `fullStream` yielding typed events

### 4. Abort/Cancellation via AbortController

All three use `AbortController`/`AbortSignal` for cancellation:
- **Claude Code**: `abortController` in QueryEngine config
- **deepagentsjs**: LangGraph's built-in signal propagation
- **Vercel AI SDK**: `abortSignal` parameter

### 5. Step/Turn Callbacks

All three provide post-step observability:
- **Claude Code**: Hook lifecycle (`PostToolUse`, telemetry events)
- **deepagentsjs**: Middleware `afterAgent` hook
- **Vercel AI SDK**: `onStepFinish`, `onFinish`, `onChunk`

### 6. Model-Agnostic Tool Interface

All three separate tool definition from LLM provider:
- Tools are plain objects with schema + execute function
- Tool execution is provider-independent
- (Claude Code is Anthropic-only but the *tool interface* is still decoupled)

---

## What's Different

### D1: Loop Control

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Mechanism** | `while(true)` + 14 named exits | `recursionLimit: 10_000` | `stopWhen` conditions |
| **Granularity** | Per-exit-reason telemetry | Single limit | Composable predicates |
| **Dynamic** | State-driven (budget, compact, hooks) | Fixed limit | `prepareStep` can modify per-step |

### D2: Retry Strategy

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Approach** | Differentiated by error type | None built-in | Uniform `maxRetries: 2` |
| **429** | Exponential backoff, 10 retries | N/A | Same as all errors |
| **529 (overload)** | 3 retries, foreground only | N/A | Not distinguished |
| **Auth errors** | Refresh tokens, recreate client | N/A | Not handled |
| **Connection** | Disable keep-alive, reconnect | N/A | Not handled |
| **Model fallback** | Switch to fallback model | N/A | Not built-in |

### D3: Context/Token Management

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Approach** | 4-layer cascade | Self-calibrating summarization | None |
| **Proactive** | Auto-compact before API call | Threshold-based triggers | N/A |
| **Reactive** | Handle `prompt_too_long` | Handle `ContextOverflowError` | N/A |
| **Calibration** | Static thresholds + circuit breaker | Dynamic multiplier learning | N/A |
| **Cutoff safety** | Not detailed | `findSafeCutoffPoint()` | N/A |
| **Large results** | Tools self-truncate | Auto-eviction >20K tokens | N/A |

### D4: Tool Execution Model

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Concurrency** | Parallel (concurrency-safe declaration) | Sequential | Sequential |
| **Timing** | Stream-and-execute (starts before response completes) | After full response | After full response |
| **Error cascade** | Sibling abort (Bash errors cancel siblings) | N/A | N/A |
| **Result ordering** | Buffered, emitted in original order | N/A | N/A |

### D5: Abort Granularity

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Levels** | 3: query → batch → per-tool | 1: graph-level | 1: single signal |
| **Sibling cancel** | Bash error kills siblings, not query | N/A | N/A |
| **User interrupt** | Synthetic "rejected" messages | Graph interrupt | `onAbort` callback |

### D6: Middleware / Extensibility

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Model** | Ad-hoc (plugins, hooks, observers) | Unified pipeline (11+ middleware) | Model-level `wrapLanguageModel` |
| **Scope** | Full agent lifecycle | Full agent lifecycle | LLM call only |
| **Composability** | Manual wiring | Deterministic ordering | Nested wrapping |

### D7: Permission / Safety

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Pre-execution gate** | Full rules engine per tool | None | None |
| **Denial feedback** | Fed back to LLM as message | N/A | N/A |
| **HITL** | Terminal/IDE prompts | `interruptOn` config | None |

### D8: State Management

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Pattern** | Global mutable AppState | Typed reducers + Commands | Immutable steps array |
| **Persistence** | SQLite transcripts | LangGraph checkpointing | None |
| **Sub-agent state** | Isolated QueryEngine | Filtered parent state | N/A |

### D9: Backend / Filesystem Abstraction

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Approach** | Real filesystem always | 6 pluggable backends | N/A |
| **Testing** | Needs real FS | In-memory StateBackend | N/A |
| **Sandboxing** | Git worktree isolation | LangSmithSandbox, BaseSandbox | N/A |

### D10: Sub-Agent Orchestration

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Spawning** | AgentTool → new QueryEngine | SubAgentMiddleware → filtered state | Not built-in |
| **Communication** | Inter-agent messaging (SendMessageTool) | Return values only | N/A |
| **Async** | Remote agents, background tasks | Agent Protocol remote execution | N/A |
| **Isolation** | Git worktree (FS-level) | State filtering (logical) | N/A |

### D11: Tool Call Parity

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Approach** | Implicit (always produce results) | Explicit patching middleware | `experimental_repairToolCall` |
| **Multi-provider** | Not needed (Anthropic only) | Essential (Gemini is strict) | Helpful for edge cases |

### D12: Memory System

| | Claude Code | deepagentsjs | Vercel AI SDK |
|---|---|---|---|
| **Files** | `CLAUDE.md` (project/user/team) | `AGENTS.md` (project/user) | None |
| **Auto-extract** | `extractMemories` service | Agent writes via `edit_file` | N/A |
| **Injection** | System prompt at query time | `wrapModelCall` hook | N/A |

---

## The Gap: What Vercel AI SDK Gives You vs What You Need

If you use Vercel AI SDK as your starting point, you get D1 (partial), D2 (basic), D5 (basic), D11 (basic). You need to build **everything else** yourself:

| You Get | You Must Build |
|---|---|
| Tool-call loop (`generateText`/`streamText`) | Context management (D3) |
| Basic `stopWhen` + `prepareStep` | Parallel tool execution (D4) |
| `maxRetries: 2` uniform retry | Differentiated retry (D2) |
| Single `abortSignal` | Hierarchical abort (D5) |
| `wrapLanguageModel` middleware | Agent-level middleware (D6) |
| `experimental_repairToolCall` | Full parity patching (D11) |
| | Permission system (D7) |
| | State management (D8) |
| | Backend abstraction (D9) |
| | Sub-agents (D10) |
| | Memory (D12) |

---

## See Also

- [Three Systems Deep Dive](03_harness-deep-dive.md)
- [What's Better Where and Why](05_harness-tradeoffs.md)
- [Best of All Worlds Architecture](07_harness-best-of-all-worlds.md)
- [Implementation Guide](11_harness-implementation-guide-legacy.md)
