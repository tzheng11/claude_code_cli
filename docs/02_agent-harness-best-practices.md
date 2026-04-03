# Agent Harness Best Practices

> Patterns for building a production-quality agentic tool-call loop, drawn from Claude Code and [LangChain deepagentsjs](https://github.com/langchain-ai/deepagentsjs).

Both systems implement the same fundamental pattern — LLM calls tools, gets results, decides what to do next, repeats until done — but make very different design choices in how the harness is built.

---

## Architecture Comparison

| | Claude Code | deepagentsjs |
|---|---|---|
| **Type** | Vertically integrated CLI product (512K+ LoC) | Composable library/framework (~5K LoC) |
| **Runtime** | Bun + React/Ink terminal UI | Node.js + LangGraph |
| **LLM coupling** | Anthropic API only | Any LangChain model |
| **Loop driver** | Custom `QueryEngine` with `while(true)` + 14 exit paths | LangGraph `ReactAgent` with `recursionLimit: 10_000` |
| **Extensibility** | Plugin system + MCP servers | Middleware pipeline |
| **State** | Global mutable `AppState` + React context | LangGraph state with reducers + `Command` pattern |

---

## 1. Loop Guard / Recursion Limit

Every agent loop needs a safety net against infinite iteration.

### Claude Code

- `maxTurns` config parameter (callers set it, no hardcoded default)
- Per-subsystem circuit breakers: `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3`
- 14 distinct named exit reasons for observability

### deepagentsjs

- `recursionLimit: 10_000` (hardcoded in `createDeepAgent`)
- Relies on LangGraph's built-in recursion tracking

### Best Practice

**Use both**: a global recursion cap (prevents runaway loops) AND per-subsystem failure limits (prevents runaway retries within a single subsystem). Name every exit path for telemetry — you always want to know *why* the agent stopped.

---

## 2. Retry & Error Recovery

Different errors need different strategies.

### Claude Code (`src/services/api/withRetry.ts`)

```
Error Type          │ Strategy
────────────────────┼──────────────────────────────────────────
429 (rate limit)    │ Retry with backoff, up to 10 attempts
529 (overload)      │ Max 3 retries, foreground queries only
401 (auth expired)  │ Refresh OAuth token, recreate client
403 (token revoked) │ Force token refresh
ECONNRESET/EPIPE    │ Disable keep-alive, reconnect
```

Key insight: **background queries (summaries, classifiers) do NOT retry on 529** — each retry amplifies capacity cascades 3-10x. Only foreground queries where the user is blocking get retried.

### deepagentsjs

No built-in retry — relies on LangChain/LangGraph defaults.

### Best Practice

- **Differentiate error types**: rate limits, overload, auth failures, and connection errors all need different recovery paths
- **Don't retry background work on overload**: prevents cascade amplification
- **Refresh credentials in the retry loop**: re-create the API client after auth errors instead of reusing stale tokens
- **Heartbeat during long waits**: for unattended sessions, yield keepalive signals so the host doesn't kill the process

---

## 3. Context / Token Budget Management

The hardest operational problem in long-running agents.

### Claude Code (`src/services/compact/`)

**4-layer cascade** (most to least aggressive):

| Layer | Mechanism |
|---|---|
| Snip | Lightweight message trimming |
| Microcompact | Targeted compression |
| Context collapse | Structural reduction |
| Auto-compact | Full LLM-powered summarization |

Thresholds: `effectiveContextWindow - 13K buffer tokens`. Circuit breaker stops after 3 consecutive failures (real production data: sessions hit 3,272 consecutive failures wasting ~250K API calls/day before this was added).

Reactive compact on `prompt_too_long` with `hasAttemptedReactiveCompact` guard against infinite loops.

### deepagentsjs (`src/middleware/summarization.ts`)

**Self-calibrating token estimation**: instead of static thresholds, learns the gap between estimated and actual tokens dynamically:

```
On ContextOverflowError:
  observedRatio = maxInputTokens / measuredTokens
  if observedRatio > currentMultiplier:
    multiplier *= observedRatio * 1.1
```

**Safe cutoff points**: `findSafeCutoffPoint()` never splits AI/Tool message pairs during compaction.

**Auto-eviction of large results**: tool outputs >20K tokens automatically saved to `/large_tool_results/` with a truncated preview. HumanMessages >50K tokens evicted to backend storage.

### Best Practice

| Pattern | Source | Why |
|---|---|---|
| Self-calibrating token estimation | deepagentsjs | Learns from overflow errors instead of static thresholds |
| Safe cutoff points | deepagentsjs | Never orphan tool call/result pairs during compaction |
| Large result auto-eviction | deepagentsjs | Prevent single tools from blowing the context budget |
| Multi-layer cascade | Claude Code | Granular response — don't nuke everything when a light trim suffices |
| Circuit breakers on compact failures | Claude Code | Stop runaway retries when context is irrecoverably over limit |
| Reactive compact with spiral guard | Claude Code | Handle API rejections without infinite loops |

---

## 4. Tool Execution Concurrency

### Claude Code (`src/services/tools/StreamingToolExecutor.ts`)

Per-tool concurrency declaration via `isConcurrencySafe()`:

```
canExecuteTool(isConcurrencySafe):
  - No tools executing → start immediately
  - All executing are concurrency-safe AND this one is too → parallel
  - Otherwise → wait in queue
```

This lets `GlobTool` + `GrepTool` run in parallel while `BashTool` gets exclusive access. Results buffered and emitted in original order regardless of completion order.

**Sibling abort controller**: if one parallel tool errors (e.g., Bash fails), sibling tools are cancelled immediately via a child abort controller — without killing the parent query.

### deepagentsjs

Sequential tool execution only (LangGraph default).

### Best Practice

- **Declare concurrency safety per-tool** — read-only tools (search, glob, grep) are safe to parallelize; mutating tools (bash, file write) need exclusive access
- **Preserve result ordering** — buffer and emit in the order tools were requested, not completed
- **Use hierarchical abort controllers** — parent abort = kill query; sibling abort = cancel parallel batch; neither propagates unnecessarily

---

## 5. Tool Call / Result Parity

LLM providers require 1:1 correspondence between tool calls and tool results.

### Claude Code

Handled implicitly — the loop always produces a result for every tool call, even on error or user rejection (synthetic error messages).

### deepagentsjs (`src/middleware/patch_tool_calls.ts`)

Explicit `patchDanglingToolCalls` middleware that:
1. Collects all valid tool_call_ids from AIMessages
2. Removes orphaned ToolMessages
3. Inserts synthetic cancellation messages for dangling tool calls
4. Enforces at two points: `beforeAgent` + `wrapModelCall` (safety net for HITL resume edge cases)

### Best Practice

- **If targeting one LLM provider**: implicit handling (always produce results) is simpler
- **If supporting multiple providers**: explicit parity patching is essential (Google Gemini is strict about this)
- **Two enforcement layers**: patch at loop start AND before model call — edge cases (HITL, resume) can create orphans between the two points

---

## 6. Streaming Architecture

### Claude Code

**Stream-and-execute**: starts executing tools AS they stream in (before the full response arrives) via `StreamingToolExecutor`. The first tool begins executing while the LLM is still outputting the second tool call.

On streaming failure: `discard()` abandons partial results with synthetic error messages, falls back to non-streaming retry.

### deepagentsjs

Tools start after the full response is received (LangGraph default).

### Best Practice

Stream-and-execute is strictly better for latency — but requires careful handling of the failure case. The `discard()` pattern (mark all pending tools as discarded, emit synthetic errors, retry cleanly) is the right approach.

---

## 7. Abort / Cancellation

### Claude Code

Hierarchical `AbortController` tree:

```
Query AbortController (parent)
  └─ StreamingToolExecutor siblingAbortController (child)
       └─ Per-tool child controllers
```

- Parent abort = kill the whole query
- Sibling abort = one tool failed, kill parallel siblings but don't end the turn
- User interrupt (ESC) = abort + synthetic "User rejected" messages for pending tools

### deepagentsjs

LangGraph's built-in interrupts + `interruptOn` config for HITL pause points.

### Best Practice

Hierarchical abort controllers are the right pattern for any system that supports parallel tool execution. The key insight: **a tool failure should cancel its siblings, not the entire query** — the LLM can recover from a failed tool batch.

---

## 8. Permission / Safety Gates

### Claude Code (`src/hooks/toolPermission/`)

Every tool invocation passes through `checkPermissions()`:

- Rule-based: wildcard patterns like `Bash(git *)`, `FileRead(*)`
- Modes: `default` (prompt each), `plan` (batch approval), `auto` (ML classifier), `bypassPermissions`
- Denials fed back to LLM as messages — the model can adapt and try a different approach

### deepagentsjs

No built-in permission system. Has `interruptOn` for HITL at tool boundaries but no granular per-tool rules.

### Best Practice

- **Permission check BEFORE execution**, not after
- **Feed denial as a message back to the LLM** — "Permission denied for `rm -rf /`" lets the model try a safer approach
- **Rule-based auto-approval** for known-safe operations avoids user fatigue
- This is the hardest part of production agent safety and the most impactful

---

## 9. State Management

### Claude Code

Global mutable `AppState` (100+ fields) with React context + change observers. Grew organically.

### deepagentsjs

LangGraph state with typed reducers and `Command` objects (no direct mutation). Middleware states composed via TypeScript generics:

```typescript
MergedDeepAgentState = CustomMiddlewareStates & SubAgentMiddlewareStates
```

### Best Practice

deepagentsjs's approach is architecturally cleaner:
- **Reducers > direct mutation** — predictable state transitions, composable
- **Type-safe state inference** — middleware declares what state it needs, types compose automatically
- **Command pattern** — state updates are explicit objects, not side-effects

Claude Code's approach works but is harder to reason about at scale.

---

## 10. Backend Abstraction

### Claude Code

Always operates on the real filesystem. No abstraction layer.

### deepagentsjs

Pluggable backends via protocol interface:

| Backend | Description |
|---|---|
| `StateBackend` | Ephemeral, in-memory (default) |
| `StoreBackend` | Persistent via LangGraph BaseStore |
| `FilesystemBackend` | Direct filesystem access |
| `LocalShellBackend` | Filesystem + shell execution |
| `CompositeBackend` | Path-prefix routing across backends |
| `LangSmithSandbox` | Remote sandboxed execution |

### Best Practice

Backend abstraction is important for:
- **Testing** — run agents entirely in-memory with deterministic state
- **Safety** — sandbox untrusted operations
- **Cloud deployment** — agents that don't need a real filesystem
- **Composability** — route different paths to different backends

---

## 11. Middleware Composition

### Claude Code

No unified middleware system. Tools, hooks, and behaviors are registered via separate systems (tools registry, React hooks, state observers, plugins).

### deepagentsjs

Deterministic middleware pipeline:

```
1. Todo → 2. Skills → 3. Filesystem → 4. Subagents →
5. Summarization → 6. Patch Tool Calls → 7. Async Subagents →
8. Custom User Middleware → 9. Cache → 10. Memory → 11. HITL
```

Each middleware can:
- `addTools` — register tools
- `wrapModelCall` — intercept/modify model requests
- `beforeAgent` / `afterAgent` — lifecycle hooks

### Best Practice

A unified middleware pipeline is better for developer experience:
- **Composable** — add/remove capabilities by adding/removing middleware
- **Predictable ordering** — clear execution sequence
- **Testable** — test middleware in isolation
- **Extensible** — users add custom middleware without modifying the core

---

## 12. Multi-Agent Orchestration

### Claude Code

Rich multi-agent support:
- `AgentTool` spawns sub-agents with isolated `QueryEngine` instances
- `SendMessageTool` for inter-agent messaging
- `TeamCreateTool` / `TeamDeleteTool` for team management
- Git worktree isolation (filesystem-level)
- Remote agent execution

### deepagentsjs

Three subagent variants:
- **Sync SubAgent** — executes within main agent context, filtered parent state
- **Compiled SubAgent** — pre-built LangGraph runnable
- **Async SubAgent** — remote execution via Agent Protocol

Communication: return values only (result flows back to parent).

### Best Practice

| Need | Better Choice |
|---|---|
| Simple parent→child delegation | deepagentsjs's filtered state model |
| Complex multi-agent workflows | Claude Code's teams + messaging |
| Filesystem isolation | Claude Code's git worktree pattern |
| Remote execution | deepagentsjs's Agent Protocol integration |

---

## Summary: The Ideal Agent Harness

| Practice | Take From | Why |
|---|---|---|
| Self-calibrating token estimation | deepagentsjs | Learns from overflow errors |
| Safe cutoff points (never orphan tool pairs) | deepagentsjs | Prevents corrupted context |
| Large result auto-eviction | deepagentsjs | Single tool can't blow budget |
| Tool call parity patching | deepagentsjs | Essential for multi-provider |
| Pluggable backends | deepagentsjs | Testing, sandboxing, cloud |
| Middleware composition | deepagentsjs | Cleaner separation of concerns |
| Typed state with reducers | deepagentsjs | Predictable, composable |
| Hierarchical abort controllers | Claude Code | Granular cancellation |
| Streaming tool execution | Claude Code | Start tools before response completes |
| Concurrency-safe parallel tools | Claude Code | Per-tool safety declaration |
| Differentiated retry strategies | Claude Code | Different errors, different recovery |
| Background vs foreground retry | Claude Code | Don't amplify capacity cascades |
| Permission gates with denial feedback | Claude Code | Feed denials back to LLM |
| Per-subsystem circuit breakers | Claude Code | Stop runaway retries surgically |
| Multi-layer context compaction | Claude Code | Granular response to context pressure |
| Named exit paths | Claude Code | Always know why the agent stopped |

**Claude Code has the better production harness** — retry differentiation, abort hierarchies, streaming concurrency, circuit breakers. **deepagentsjs has the better architectural patterns** — middleware composition, backend abstraction, self-calibrating thresholds, defensive parity enforcement.

The ideal agent harness combines both.

---

## See Also

- [Agent Lifecycle](01_agent-lifecycle.md) — How Claude Code's lifecycle works end-to-end
- [Architecture](architecture.md) — High-level system overview
- [Tools Reference](tools.md) — Complete tool catalog
- [Subsystems Guide](subsystems.md) — Bridge, MCP, permissions, skills, plugins
