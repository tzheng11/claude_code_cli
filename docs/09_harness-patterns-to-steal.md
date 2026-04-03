# Patterns to Steal

> Specific patterns from Claude Code and deepagentsjs, translated to Vercel AI SDK TypeScript.

---

## Pattern 1: Differentiated Retry (from Claude Code)

**Source**: `src/services/api/withRetry.ts`

**The problem**: Vercel's `maxRetries: 2` treats all errors the same. A rate limit (429), an overload (529), and an auth expiry (401) need completely different recovery.

**The pattern**: Build as Vercel model middleware so it wraps any provider.

```typescript
import { wrapLanguageModel, type LanguageModelMiddleware } from 'ai'

interface RetryConfig {
  maxRetries?: number           // default 10
  baseDelayMs?: number          // default 500
  maxOverloadRetries?: number   // default 3
  onAuthError?: () => Promise<void>
}

function createRetryMiddleware(config: RetryConfig = {}): LanguageModelMiddleware {
  const {
    maxRetries = 10,
    baseDelayMs = 500,
    maxOverloadRetries = 3,
    onAuthError,
  } = config

  async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
    let overloadCount = 0

    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        return await fn()
      } catch (error: any) {
        const status = error?.status ?? error?.statusCode ?? error?.code

        // 429: rate limit — exponential backoff
        if (status === 429) {
          const retryAfter = error?.headers?.['retry-after']
          const delay = retryAfter
            ? Number(retryAfter) * 1000
            : baseDelayMs * Math.pow(2, attempt)
          await new Promise(r => setTimeout(r, delay))
          continue
        }

        // 529: overload — limited retries, bail fast
        // Claude Code insight: don't retry background work on 529
        if (status === 529) {
          if (++overloadCount >= maxOverloadRetries) throw error
          await new Promise(r => setTimeout(r, baseDelayMs * Math.pow(2, attempt)))
          continue
        }

        // 401/403: auth — refresh once and retry
        if ((status === 401 || status === 403) && onAuthError && attempt === 0) {
          await onAuthError()
          continue
        }

        // ECONNRESET/EPIPE: stale connection — retry once
        if (status === 'ECONNRESET' || status === 'EPIPE') {
          if (attempt < 2) {
            await new Promise(r => setTimeout(r, baseDelayMs))
            continue
          }
        }

        // Everything else: don't retry
        throw error
      }
    }
    throw new Error('Max retries exceeded')
  }

  return {
    wrapGenerate: async ({ doGenerate }) => retryOperation(doGenerate),
    wrapStream: async ({ doStream }) => retryOperation(doStream),
  }
}

// Usage:
const model = wrapLanguageModel({
  model: anthropic('claude-sonnet-4-5-20250929'),
  middleware: createRetryMiddleware({
    onAuthError: async () => { /* refresh your tokens */ },
  }),
})
```

---

## Pattern 2: Self-Calibrating Token Estimation (from deepagentsjs)

**Source**: `src/middleware/summarization.ts`

**The problem**: Token estimation is always wrong. You either under-estimate (context overflow) or over-estimate (compact too early). Static thresholds can't win.

**The pattern**: Start with a rough estimate, then learn from overflow errors.

```typescript
class TokenEstimator {
  private multiplier = 1.0

  estimate(messages: CoreMessage[]): number {
    // Rough: ~4 chars per token for English text
    // JSON overhead adds ~20% for tool calls
    const raw = JSON.stringify(messages).length / 4
    return Math.ceil(raw * this.multiplier)
  }

  // Called when the API returns context_length_exceeded
  recalibrate(estimatedTokens: number, actualLimit: number) {
    const observedRatio = estimatedTokens / actualLimit
    if (observedRatio > 1) {
      // Our estimate was too low — increase multiplier
      // 1.1x safety margin so we don't keep hitting the wall
      this.multiplier *= observedRatio * 1.1
    }
  }
}
```

---

## Pattern 3: Safe Cutoff Points (from deepagentsjs)

**Source**: `src/middleware/summarization.ts` — `findSafeCutoffPoint()`

**The problem**: When compacting messages, you might cut between an AI message with tool calls and the tool results that follow it. This corrupts the conversation — the LLM sees tool calls with no results.

**The pattern**: Walk backward from the cutoff until you're not on a tool result.

```typescript
function findSafeCutoff(messages: CoreMessage[], targetIndex: number): number {
  let i = targetIndex

  // If we landed on tool results, walk back to include the assistant message
  // that generated the tool calls
  while (i > 0 && messages[i]?.role === 'tool') {
    i--
  }

  // If we landed on an assistant message with tool_calls, include its results too
  // (move cutoff forward past the tool results instead)
  if (i < messages.length - 1) {
    const msg = messages[i]
    if (msg?.role === 'assistant' && hasToolCalls(msg)) {
      // Find the end of this tool call group
      let j = i + 1
      while (j < messages.length && messages[j]?.role === 'tool') {
        j++
      }
      // Decide: keep the whole group or exclude it
      // If keeping means we'd summarize nothing, exclude it
      if (i === 0) return j
      return i
    }
  }

  return Math.max(0, i)
}

function hasToolCalls(msg: CoreMessage): boolean {
  if (typeof msg.content === 'string') return false
  return Array.isArray(msg.content) &&
    msg.content.some((p: any) => p.type === 'tool-call')
}
```

---

## Pattern 4: Circuit Breaker on Compaction (from Claude Code)

**Source**: `src/services/compact/autoCompact.ts`

**The problem**: If compaction keeps failing (context is irrecoverably too large), you burn API calls forever. Real data: sessions with 3,272 consecutive failures wasting ~250K API calls/day.

**The pattern**: Track consecutive failures, stop after 3.

```typescript
interface CompactionState {
  consecutiveFailures: number
  hasAttemptedReactive: boolean  // spiral guard
}

function shouldCompact(
  tokens: number,
  threshold: number,
  state: CompactionState,
): boolean {
  // Circuit breaker: stop after 3 consecutive failures
  if (state.consecutiveFailures >= 3) return false
  return tokens > threshold
}

async function tryCompact(
  messages: CoreMessage[],
  state: CompactionState,
  model: any,
): Promise<{ messages: CoreMessage[]; state: CompactionState }> {
  try {
    const compacted = await summarizeMessages(messages, model)
    return {
      messages: compacted,
      state: { consecutiveFailures: 0, hasAttemptedReactive: false },
    }
  } catch (error) {
    return {
      messages, // unchanged
      state: {
        consecutiveFailures: state.consecutiveFailures + 1,
        hasAttemptedReactive: state.hasAttemptedReactive,
      },
    }
  }
}
```

---

## Pattern 5: Parallel Tool Executor with Sibling Abort (from Claude Code)

**Source**: `src/services/tools/StreamingToolExecutor.ts`

**The problem**: Sequential tool execution is slow. But naive parallelism is dangerous — running `mkdir` and `write_file` in parallel can race. And if `bash` fails, continuing other tools is pointless.

**The pattern**: Per-tool concurrency declaration + sibling abort on Bash errors.

```typescript
// On your tool definitions, add a concurrencySafe flag:
const tools = {
  readFile: { ...readFileTool, concurrencySafe: true },
  glob: { ...globTool, concurrencySafe: true },
  grep: { ...grepTool, concurrencySafe: true },
  bash: { ...bashTool, concurrencySafe: false },  // exclusive
  writeFile: { ...writeFileTool, concurrencySafe: false },  // exclusive
}

async function executeToolsConcurrently(
  toolCalls: ToolCall[],
  tools: Record<string, any>,
): Promise<ToolResult[]> {
  const safe = toolCalls.filter(tc => tools[tc.toolName]?.concurrencySafe)
  const unsafe = toolCalls.filter(tc => !tools[tc.toolName]?.concurrencySafe)

  const batchAbort = new AbortController()
  const results = new Map<string, ToolResult>()

  // Run safe tools in parallel
  await Promise.all(safe.map(async (tc) => {
    if (batchAbort.signal.aborted) {
      results.set(tc.toolCallId, { toolCallId: tc.toolCallId, result: 'Cancelled' })
      return
    }
    try {
      const result = await tools[tc.toolName].execute(tc.args)
      results.set(tc.toolCallId, { toolCallId: tc.toolCallId, result })
    } catch (e) {
      results.set(tc.toolCallId, {
        toolCallId: tc.toolCallId,
        result: `Error: ${e}`,
        isError: true,
      })
    }
  }))

  // Run unsafe tools sequentially
  for (const tc of unsafe) {
    if (batchAbort.signal.aborted) {
      results.set(tc.toolCallId, { toolCallId: tc.toolCallId, result: 'Cancelled: sibling error' })
      continue
    }
    try {
      const result = await tools[tc.toolName].execute(tc.args)
      results.set(tc.toolCallId, { toolCallId: tc.toolCallId, result })
    } catch (e) {
      results.set(tc.toolCallId, {
        toolCallId: tc.toolCallId,
        result: `Error: ${e}`,
        isError: true,
      })
      // Bash errors cancel remaining tools
      if (tc.toolName === 'bash') batchAbort.abort()
    }
  }

  // Return in original order
  return toolCalls.map(tc => results.get(tc.toolCallId)!)
}
```

---

## Pattern 6: Tool Call Parity Patching (from deepagentsjs)

**Source**: `src/middleware/patch_tool_calls.ts`

**The problem**: After compaction, abort, or HITL resume, you can end up with dangling tool calls (AI message has tool_calls but no matching tool results) or orphaned tool results (tool result with no matching call). Gemini will reject these.

**The pattern**: Scan and patch before each model call.

```typescript
function patchMessageParity(messages: CoreMessage[]): CoreMessage[] {
  // Collect all tool call IDs from assistant messages
  const validCallIds = new Set<string>()
  for (const msg of messages) {
    if (msg.role === 'assistant' && Array.isArray(msg.content)) {
      for (const part of msg.content) {
        if (part.type === 'tool-call') validCallIds.add(part.toolCallId)
      }
    }
  }

  // Collect all tool result IDs
  const resultIds = new Set<string>()
  for (const msg of messages) {
    if (msg.role === 'tool' && Array.isArray(msg.content)) {
      for (const part of msg.content) {
        if (part.type === 'tool-result') resultIds.add(part.toolCallId)
      }
    }
  }

  const patched: CoreMessage[] = []

  for (const msg of messages) {
    // Remove orphaned tool results (result without matching call)
    if (msg.role === 'tool' && Array.isArray(msg.content)) {
      const filtered = msg.content.filter(
        (p: any) => p.type !== 'tool-result' || validCallIds.has(p.toolCallId)
      )
      if (filtered.length > 0) patched.push({ ...msg, content: filtered })
      continue
    }

    patched.push(msg)

    // After each assistant message, inject synthetic results for dangling calls
    if (msg.role === 'assistant' && Array.isArray(msg.content)) {
      for (const part of msg.content) {
        if (part.type === 'tool-call' && !resultIds.has(part.toolCallId)) {
          patched.push({
            role: 'tool',
            content: [{
              type: 'tool-result',
              toolCallId: part.toolCallId,
              result: '[Tool call was cancelled]',
            }],
          })
        }
      }
    }
  }

  return patched
}
```

---

## Pattern 7: Backend Abstraction (from deepagentsjs)

**Source**: `src/backends/`

**The problem**: If your tools always hit the real filesystem, tests are slow, flaky, and leave artifacts. You also can't run agents in sandboxed environments.

**The pattern**: A simple protocol with two implementations.

```typescript
interface Backend {
  read(path: string): Promise<string>
  write(path: string, content: string): Promise<void>
  edit(path: string, old: string, replacement: string): Promise<void>
  ls(path: string): Promise<string[]>
  exists(path: string): Promise<boolean>
}

// For tests: everything in memory
class MemoryBackend implements Backend {
  private files = new Map<string, string>()

  async read(path: string) {
    const content = this.files.get(path)
    if (!content) throw new Error(`ENOENT: ${path}`)
    return content
  }
  async write(path: string, content: string) { this.files.set(path, content) }
  async edit(path: string, old: string, rep: string) {
    const content = await this.read(path)
    if (!content.includes(old)) throw new Error(`Not found in ${path}`)
    this.files.set(path, content.replace(old, rep))
  }
  async ls(path: string) {
    const prefix = path.endsWith('/') ? path : path + '/'
    return [...this.files.keys()]
      .filter(k => k.startsWith(prefix))
      .map(k => k.slice(prefix.length).split('/')[0])
      .filter((v, i, a) => a.indexOf(v) === i)
  }
  async exists(path: string) { return this.files.has(path) }
}

// For production: real filesystem
class FilesystemBackend implements Backend {
  constructor(private root: string) {}
  private resolve(p: string) {
    const resolved = require('path').resolve(this.root, p)
    if (!resolved.startsWith(this.root)) throw new Error('Path traversal')
    return resolved
  }
  async read(path: string) {
    return require('fs/promises').readFile(this.resolve(path), 'utf-8')
  }
  async write(path: string, content: string) {
    const full = this.resolve(path)
    await require('fs/promises').mkdir(require('path').dirname(full), { recursive: true })
    await require('fs/promises').writeFile(full, content)
  }
  async edit(path: string, old: string, rep: string) {
    const content = await this.read(path)
    if (!content.includes(old)) throw new Error(`Not found in ${path}`)
    await this.write(path, content.replace(old, rep))
  }
  async ls(path: string) {
    return require('fs/promises').readdir(this.resolve(path))
  }
  async exists(path: string) {
    try { await require('fs/promises').access(this.resolve(path)); return true }
    catch { return false }
  }
}
```

---

## Pattern 8: Permission Gate with LLM Feedback (from Claude Code)

**Source**: `src/hooks/toolPermission/`

**The problem**: You don't want the agent running `rm -rf /` without asking. But you also don't want it blocked silently — the LLM should know it was denied so it can try a different approach.

**The pattern**: Pre-execution check, rule matching, denial as a message.

```typescript
interface PermissionRule {
  tool: string
  pattern?: string       // glob pattern for args, e.g. "git *"
  action: 'allow' | 'deny' | 'ask'
}

const defaultRules: PermissionRule[] = [
  { tool: 'readFile', action: 'allow' },
  { tool: 'glob', action: 'allow' },
  { tool: 'grep', action: 'allow' },
  { tool: 'bash', pattern: 'git *', action: 'allow' },
  { tool: 'bash', pattern: 'npm test*', action: 'allow' },
  { tool: 'bash', pattern: 'rm *', action: 'deny' },
  { tool: 'writeFile', action: 'ask' },
  { tool: 'bash', action: 'ask' },
]

async function checkPermission(
  toolName: string,
  args: Record<string, any>,
  rules: PermissionRule[],
  askUser: (tool: string, args: any) => Promise<boolean>,
): Promise<{ allowed: boolean; message?: string }> {
  // Find first matching rule
  for (const rule of rules) {
    if (rule.tool !== toolName) continue
    if (rule.pattern) {
      const argStr = args.command ?? args.path ?? JSON.stringify(args)
      if (!matchGlob(rule.pattern, argStr)) continue
    }

    if (rule.action === 'allow') return { allowed: true }
    if (rule.action === 'deny') {
      return {
        allowed: false,
        message: `Permission denied: ${toolName} is not allowed with these arguments.`
      }
    }
    if (rule.action === 'ask') {
      const approved = await askUser(toolName, args)
      if (approved) return { allowed: true }
      return {
        allowed: false,
        message: `User denied permission for ${toolName}. Try a different approach.`
      }
    }
  }

  // Default: ask
  const approved = await askUser(toolName, args)
  if (approved) return { allowed: true }
  return { allowed: false, message: `User denied ${toolName}.` }
}

// Simple glob matcher (or use micromatch)
function matchGlob(pattern: string, str: string): boolean {
  const regex = new RegExp('^' + pattern.replace(/\*/g, '.*') + '$')
  return regex.test(str)
}
```

---

## See Also

- [Decisions](06_harness-decisions.md) — Why build your own and what to use from where
- [Build Guide](10_harness-build-guide.md) — Step-by-step implementation
- [Three Systems Deep Dive](03_harness-deep-dive.md) — Source analysis of Claude Code, deepagentsjs, Vercel AI SDK
