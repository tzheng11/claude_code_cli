# Build Guide: Agent Harness on Vercel AI SDK

> Complete, copy-pasteable code for each phase. Build incrementally — ship after each phase.

---

## Prerequisites

```bash
npm install ai @ai-sdk/anthropic zod
```

---

## Phase 1: The Core Loop (Day 1)

This is the foundation. Everything else layers on top.

### `src/harness/types.ts`

```typescript
import type { CoreMessage, ToolSet } from 'ai'

export type ExitReason =
  | 'completed'
  | 'max_steps'
  | 'budget_exhausted'
  | 'context_overflow'
  | 'aborted'
  | 'error'

export interface AgentState {
  messages: CoreMessage[]
  steps: StepRecord[]
  usage: { promptTokens: number; completionTokens: number }
  stepCount: number
  exitReason?: ExitReason
}

export interface StepRecord {
  stepNumber: number
  toolCalls: { toolName: string; args: any }[]
  text?: string
  usage: { promptTokens: number; completionTokens: number }
}

export interface HarnessConfig {
  model: Parameters<typeof import('ai').generateText>[0]['model']
  tools: ToolSet
  system?: string
  maxSteps?: number
  maxTokenBudget?: number
  abortSignal?: AbortSignal
  onStep?: (state: AgentState) => void | Promise<void>
}
```

### `src/harness/run.ts`

```typescript
import { generateText, type CoreMessage } from 'ai'
import type { AgentState, HarnessConfig, StepRecord } from './types'

export async function* runAgent(
  input: string | CoreMessage[],
  config: HarnessConfig,
): AsyncGenerator<AgentState> {
  const initialMessages: CoreMessage[] =
    typeof input === 'string'
      ? [{ role: 'user', content: input }]
      : input

  const state: AgentState = {
    messages: [...initialMessages],
    steps: [],
    usage: { promptTokens: 0, completionTokens: 0 },
    stepCount: 0,
  }

  const maxSteps = config.maxSteps ?? 100

  while (true) {
    // --- Stop conditions ---
    if (state.stepCount >= maxSteps) {
      state.exitReason = 'max_steps'
      break
    }
    if (config.abortSignal?.aborted) {
      state.exitReason = 'aborted'
      break
    }
    if (config.maxTokenBudget) {
      const total = state.usage.promptTokens + state.usage.completionTokens
      if (total > config.maxTokenBudget) {
        state.exitReason = 'budget_exhausted'
        break
      }
    }

    // --- Single LLM step (Vercel handles the call + tool execution) ---
    try {
      const result = await generateText({
        model: config.model,
        system: config.system,
        messages: state.messages,
        tools: config.tools,
        maxSteps: 1,
        abortSignal: config.abortSignal,
      })

      // Record the step
      const step: StepRecord = {
        stepNumber: state.stepCount,
        toolCalls: result.toolCalls.map(tc => ({
          toolName: tc.toolName,
          args: tc.args,
        })),
        text: result.text || undefined,
        usage: {
          promptTokens: result.usage.promptTokens,
          completionTokens: result.usage.completionTokens,
        },
      }

      state.stepCount++
      state.steps.push(step)
      state.usage.promptTokens += result.usage.promptTokens
      state.usage.completionTokens += result.usage.completionTokens

      // Append all response messages (assistant + tool results)
      state.messages.push(...result.response.messages)

      // Notify listener
      await config.onStep?.(state)

      // If no tool calls, the agent is done
      if (!result.toolCalls.length) {
        state.exitReason = 'completed'
        yield state
        break
      }

      yield state
    } catch (error: any) {
      // Handle context overflow specifically
      if (isContextOverflow(error)) {
        state.exitReason = 'context_overflow'
        break
      }
      state.exitReason = 'error'
      throw error
    }
  }

  yield state
}

function isContextOverflow(error: any): boolean {
  const msg = error?.message?.toLowerCase() ?? ''
  return msg.includes('context_length') ||
    msg.includes('prompt_too_long') ||
    msg.includes('max_tokens')
}
```

### Usage

```typescript
import { anthropic } from '@ai-sdk/anthropic'
import { tool } from 'ai'
import { z } from 'zod'
import { runAgent } from './harness/run'

const result = runAgent('What files are in the current directory?', {
  model: anthropic('claude-sonnet-4-5-20250929'),
  tools: {
    bash: tool({
      description: 'Run a shell command',
      parameters: z.object({ command: z.string() }),
      execute: async ({ command }) => {
        const { execSync } = require('child_process')
        return execSync(command, { encoding: 'utf-8', timeout: 30000 })
      },
    }),
  },
  maxSteps: 20,
  onStep: (state) => {
    console.log(`Step ${state.stepCount}: ${state.steps.at(-1)?.toolCalls.length ?? 0} tool calls`)
  },
})

for await (const state of result) {
  if (state.exitReason) {
    console.log(`Done: ${state.exitReason}`)
    const lastText = state.steps.at(-1)?.text
    if (lastText) console.log(lastText)
  }
}
```

**That's it for phase 1.** You have a working agent. Ship it.

---

## Phase 2: Differentiated Retry (Week 1)

Wrap your model with retry middleware. See [Patterns to Steal: Pattern 1](harness-patterns-to-steal.md#pattern-1-differentiated-retry-from-claude-code) for the full implementation.

### `src/harness/retry.ts`

```typescript
import { wrapLanguageModel, type LanguageModelMiddleware } from 'ai'

// Full implementation in harness-patterns-to-steal.md Pattern 1
export function createRetryMiddleware(config?: {
  maxRetries?: number
  baseDelayMs?: number
  maxOverloadRetries?: number
  onAuthError?: () => Promise<void>
}): LanguageModelMiddleware { /* ... */ }
```

### Wire it in

```typescript
import { wrapLanguageModel } from 'ai'
import { createRetryMiddleware } from './harness/retry'

const model = wrapLanguageModel({
  model: anthropic('claude-sonnet-4-5-20250929'),
  middleware: createRetryMiddleware(),
})

// Pass to runAgent — everything else stays the same
for await (const state of runAgent('...', { model, tools, maxSteps: 20 })) { }
```

---

## Phase 3: Context Compaction (Week 2)

Add as a pre-step hook in the main loop. Combines three patterns from the patterns doc: self-calibrating estimation (#2), safe cutoffs (#3), and circuit breakers (#4).

### `src/harness/compaction.ts`

```typescript
import { generateText, type CoreMessage } from 'ai'

export interface CompactionConfig {
  model: any
  contextWindowTokens: number  // e.g. 200_000 for Claude
  compactAtPercent?: number    // default 85 — compact at 85% of context
}

export class ContextManager {
  private multiplier = 1.0
  private consecutiveFailures = 0
  private threshold: number

  constructor(private config: CompactionConfig) {
    const pct = config.compactAtPercent ?? 85
    this.threshold = Math.floor(config.contextWindowTokens * (pct / 100))
  }

  estimateTokens(messages: CoreMessage[]): number {
    return Math.ceil((JSON.stringify(messages).length / 4) * this.multiplier)
  }

  shouldCompact(messages: CoreMessage[]): boolean {
    if (this.consecutiveFailures >= 3) return false  // circuit breaker
    return this.estimateTokens(messages) > this.threshold
  }

  recalibrate(estimated: number, actual: number) {
    const ratio = estimated / actual
    if (ratio > 1) this.multiplier *= ratio * 1.1
    this.consecutiveFailures++
  }

  async compact(messages: CoreMessage[]): Promise<CoreMessage[]> {
    // Find safe cutoff point (~half the messages)
    const targetIdx = Math.floor(messages.length / 2)
    const cutoff = this.findSafeCutoff(messages, targetIdx)

    if (cutoff <= 1) return messages  // nothing to compact

    const toSummarize = messages.slice(0, cutoff)
    const toKeep = messages.slice(cutoff)

    try {
      const { text: summary } = await generateText({
        model: this.config.model,
        system: 'Summarize this conversation history concisely. Preserve: key decisions, file paths mentioned, errors encountered, and current task state. Be brief.',
        messages: [{
          role: 'user',
          content: toSummarize.map(m =>
            `[${m.role}]: ${typeof m.content === 'string' ? m.content : JSON.stringify(m.content)}`
          ).join('\n\n'),
        }],
        maxSteps: 1,
      })

      this.consecutiveFailures = 0  // reset on success
      return [
        { role: 'user', content: `[Conversation summary]\n${summary}` },
        { role: 'assistant', content: 'Understood. I have the context from the summary. Continuing.' },
        ...toKeep,
      ]
    } catch (error) {
      this.consecutiveFailures++
      return messages  // return unchanged on failure
    }
  }

  private findSafeCutoff(messages: CoreMessage[], target: number): number {
    let i = target
    // Don't cut between tool calls and results
    while (i > 0 && messages[i]?.role === 'tool') i--
    return Math.max(0, i)
  }
}
```

### Wire it into the loop

Add this block right before the `generateText` call in `run.ts`:

```typescript
// In runAgent(), before the generateText call:
if (config.contextManager?.shouldCompact(state.messages)) {
  state.messages = await config.contextManager.compact(state.messages)
}
```

And add `contextManager?: ContextManager` to `HarnessConfig`.

---

## Phase 4: Parallel Tool Execution (Week 3)

This is the biggest performance win. See [Patterns to Steal: Pattern 5](harness-patterns-to-steal.md#pattern-5-parallel-tool-executor-with-sibling-abort-from-claude-code) for the full implementation.

To use this, you need to stop letting Vercel auto-execute tools. Instead:

1. Define tools **without** `execute` functions (declaration-only)
2. Let `generateText` return the tool calls
3. Execute them yourself with the parallel executor
4. Append results as messages
5. Loop

```typescript
// In your loop, replace the generateText call:
const result = await generateText({
  model: config.model,
  system: config.system,
  messages: state.messages,
  tools: declarationOnlyTools,  // no execute functions
  maxSteps: 1,
})

if (result.toolCalls.length > 0) {
  // Execute with your parallel executor
  const toolResults = await executeToolsConcurrently(result.toolCalls, executableTools)

  // Append assistant message + tool results
  state.messages.push(...result.response.messages)
  for (const tr of toolResults) {
    state.messages.push({
      role: 'tool',
      content: [{ type: 'tool-result', toolCallId: tr.toolCallId, result: tr.result }],
    })
  }
}
```

---

## Phase 5: Permission Gates (Week 3-4)

See [Patterns to Steal: Pattern 8](harness-patterns-to-steal.md#pattern-8-permission-gate-with-llm-feedback-from-claude-code) for the full implementation.

Wire it in between tool call detection and execution:

```typescript
if (result.toolCalls.length > 0) {
  for (const tc of result.toolCalls) {
    const perm = await checkPermission(tc.toolName, tc.args, rules, askUser)
    if (!perm.allowed) {
      // Feed denial BACK to the LLM so it can try a different approach
      state.messages.push(...result.response.messages)
      state.messages.push({
        role: 'tool',
        content: [{ type: 'tool-result', toolCallId: tc.toolCallId, result: perm.message! }],
      })
      continue  // next loop iteration — LLM will see the denial
    }
  }
  // ... execute approved tools
}
```

---

## Phase 6: Backend Abstraction (When You Write Tests)

See [Patterns to Steal: Pattern 7](harness-patterns-to-steal.md#pattern-7-backend-abstraction-from-deepagentsjs) for `MemoryBackend` and `FilesystemBackend`.

Inject the backend into your tools:

```typescript
function createTools(backend: Backend) {
  return {
    readFile: tool({
      parameters: z.object({ path: z.string() }),
      execute: async ({ path }) => backend.read(path),
    }),
    writeFile: tool({
      parameters: z.object({ path: z.string(), content: z.string() }),
      execute: async ({ path, content }) => { await backend.write(path, content); return 'ok' },
    }),
    // ...
  }
}

// In production:
const tools = createTools(new FilesystemBackend(process.cwd()))

// In tests:
const tools = createTools(new MemoryBackend())
```

---

## File Structure (When Complete)

```
src/harness/
├── types.ts             # AgentState, HarnessConfig, ExitReason
├── run.ts               # Core loop (runAgent)
├── retry.ts             # Differentiated retry middleware
├── compaction.ts        # ContextManager (estimation, cutoffs, circuit breaker)
├── executor.ts          # Parallel tool executor with sibling abort
├── permissions.ts       # Permission rules + denial feedback
└── backend.ts           # Backend protocol + MemoryBackend + FilesystemBackend
```

Total: ~1,800 LoC across all phases.

---

## What You Have When Done

| Concern | How It's Handled |
|---|---|
| LLM calls | Vercel AI SDK (`generateText`/`streamText`) |
| Model-agnostic | Any `@ai-sdk/*` provider |
| Tool schemas | Zod via `tool()` |
| The loop | Yours — full control between steps |
| Retry | Differentiated by error type (model middleware) |
| Context management | Self-calibrating compaction with safe cutoffs + circuit breaker |
| Tool concurrency | Parallel safe tools, sequential unsafe, sibling abort |
| Permissions | Rule-based gates, denial fed back to LLM |
| Testing | In-memory backend, no filesystem needed |
| Subagents | `ToolLoopAgent` (Vercel) for short-lived delegation |
| Abort | `AbortSignal` (hierarchical when you add parallel tools) |

---

## See Also

- [Decisions](harness-decisions.md) — Why build your own and what to use from where
- [Patterns to Steal](harness-patterns-to-steal.md) — Specific patterns with full code
- [Three Systems Deep Dive](harness-deep-dive.md) — Source analysis of all three systems
- [What's Better Where](harness-tradeoffs.md) — Tradeoff analysis per dimension
