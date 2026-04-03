# Build Your Own Agent Harness: Decisions

> Why build your own, what to use from where, and what NOT to build.

---

## The Decision

| Option | Verdict | Why |
|---|---|---|
| **Vercel AI SDK `ToolLoopAgent`** | Skip entirely | It's a 50-line config holder that calls `generateText`. A plain object + `generateText` does the same thing. Zero value. |
| **deepagentsjs / LangGraph** | Steal patterns, don't adopt | Good architecture, but you inherit LangChain/LangGraph ecosystem + ~300 lines of generics just for type safety. |
| **Build your own loop on raw `generateText`** | Yes | ~200 lines for phase 1. You own every decision. Vercel AI SDK handles the hard part (API client, streaming, schema validation). |

## What You Use From Each

### From Vercel AI SDK (use directly)

| What | How |
|---|---|
| `generateText()` with `maxSteps: 1` | One LLM call per loop iteration — you control what happens between steps |
| `streamText()` with `maxSteps: 1` | Same but streaming |
| `generateText()` with `maxSteps: 20` | For subagents — short-lived, let Vercel manage their loop |
| `tool()` + Zod schemas | Tool definition + input validation |
| `wrapLanguageModel()` | Model-level middleware for retry, caching, logging |
| `abortSignal` | Cancellation primitive |
| Provider packages (`@ai-sdk/anthropic`, etc.) | Model-agnostic LLM access |

**Not used**: `ToolLoopAgent` — it's a class wrapper around `generateText` that adds nothing. A config object spread into `generateText` is simpler, more transparent, and equally reusable.

### From Claude Code (steal the patterns)

| Pattern | Why It Matters |
|---|---|
| Differentiated retry (429 vs 529 vs 401) | Different errors need different recovery |
| Background vs foreground retry distinction | Don't amplify capacity cascades |
| `StreamingToolExecutor` concurrency model | `isConcurrencySafe` per tool, parallel read-only tools |
| 3-level abort hierarchy (query → batch → tool) | Bash error kills siblings, not the whole query |
| 4-layer compaction cascade | Graduated response to context pressure |
| Circuit breaker on compaction failures | Stop runaway retries after 3 failures |
| Permission gates with denial feedback to LLM | "Permission denied for rm -rf" → model tries safer approach |
| Named exit reasons for every loop termination | Always know WHY the agent stopped |

### From deepagentsjs (steal the patterns)

| Pattern | Why It Matters |
|---|---|
| Self-calibrating token estimation | Learns the gap between estimated and actual tokens |
| `findSafeCutoffPoint()` | Never orphan AI/Tool message pairs during compaction |
| Auto-eviction of large tool results (>20K tokens) | One tool can't blow the context budget |
| Tool call parity patching | Essential for multi-provider (Gemini requires strict 1:1) |
| Backend protocol (StateBackend + FilesystemBackend) | In-memory for tests, real FS for production |
| Agent middleware interface (beforeStep/afterStep) | Clean separation of concerns |

## What You DON'T Build

These are product concerns, not harness concerns. Skip them:

- Terminal UI / React components
- 40+ tools (build what you need)
- IDE bridge / VS Code extension
- OAuth / JWT / MDM policies
- Plugin marketplace
- Session persistence / resume (add later if needed)
- Telemetry / analytics (add later if needed)
- Voice input / vim mode / keybindings

## The Stack

```
Your harness (~1,800 LoC over 6 phases)
├── ai (Vercel AI SDK)              — generateText, streamText, tool, wrapLanguageModel
├── @ai-sdk/anthropic               — or any provider
├── zod                             — tool input schemas
└── nothing else
```

No LangChain. No LangGraph. No framework opinions.

## Build Order

Build incrementally. Ship after each phase. Only build the next phase when you hit the problem it solves.

| Phase | What | When You Need It | LoC |
|---|---|---|---|
| 1 | Core loop + tools | Day 1 | ~200 |
| 2 | Differentiated retry | First 529 in production | ~200 |
| 3 | Context compaction | First context overflow | ~300 |
| 4 | Parallel tool executor | Tool latency is your bottleneck | ~400 |
| 5 | Permission gates | Agent exposed to users | ~200 |
| 6 | Backend abstraction | First time you write a test | ~200 |

Phase 1 is 30 minutes. The full harness is ~4 weeks if you build everything, but you probably won't need everything.

---

## See Also

- [Patterns to Steal](08_harness-patterns-to-steal.md) — Specific code patterns from each system
- [Build Guide](09_harness-build-guide.md) — Step-by-step implementation with complete code
- [Three Systems Deep Dive](03_harness-deep-dive.md) — Source-code analysis of all three
- [What's Better Where](05_harness-tradeoffs.md) — Tradeoff analysis per dimension
