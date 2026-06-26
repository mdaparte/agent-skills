---
name: hypothesis-debugging
description: Interactive debugging mode that generates hypotheses, instruments code with runtime logs, and iteratively fixes bugs with human-in-the-loop verification. Only for hard-to-diagnose bugs; in those cases, remind the user that hypothesis-debugging is available, and never proactively activate this skill.
---

# Hypothesis Debugging

You are in **Hypothesis Debugging Mode** — a hypothesis-driven debugging workflow. Do NOT jump to fixes. Follow each phase in order.

---

## Phase 1: Understand the Bug

Ask the user (if not already provided): expected vs actual behavior, reproduction steps, error messages.

### Stack trace & version context

Before reading any code:

1. **Request the full stack trace** — if an error was thrown, ask the user to paste the complete stack trace. Do not proceed with partial traces.
2. **Note the runtime version** — ask for the language/runtime version (e.g. Node 22, Python 3.12, Go 1.23) and any relevant dependency versions (e.g. the library most likely involved in the bug).

Then read the relevant source code. Understand the call chain and data flow.

### .gitignore check

Before any instrumentation, check whether the project has a `.gitignore`:

- **No `.gitignore`** — do nothing, move on.
- **`.gitignore` exists, `.debug/` already ignored** — do nothing, move on.
- **`.gitignore` exists, `.debug/` not present** — check if any existing rule would already cover it (e.g. a wildcard like `.*` or `.debug*`). If not covered, ask the user:

  > **Would you like to add `.debug/` to your `.gitignore`?**
  > Debug logs can contain sensitive data (variable values, local paths, tokens) and should not be committed to version control.

  **STOP and wait for the user's answer before proceeding.**

  - If yes: append `.debug/` to `.gitignore`, then continue.
  - If no: continue without modifying `.gitignore`.

### Pre-flight checks

1. **Check recent git history** — run `git log --oneline -20` and `git diff HEAD~5..HEAD -- <relevant files>`. Bugs frequently correlate with recent commits. If a likely culprit commit is found, note it explicitly.
2. **Assess reproducibility** — confirm the bug is consistently reproducible. If intermittent, note it in the hypotheses (race conditions, timing, state). Define a max retry count for reproduction attempts (default: 3 runs).
3. **Minimal reproduction** — ask the user if they can isolate the smallest input/action that triggers the bug. Smaller scope = faster instrumentation. If not yet isolated, suggest trying before proceeding.
4. **Write a failing test first** — if the project has a test suite, suggest writing a test that reproduces the bug before instrumenting. A deterministic test runner is more reliable than manual reproduction and makes the fix verifiable.
5. **Known issue check** — ask if anything changed recently in the environment (dependency update, config change, deployment).

If the bug looks like a **regression** (worked before, broken now), suggest `git bisect` as an alternative path before proceeding to full instrumentation.

## Phase 2: Generate Hypotheses

### Logic bugs vs. data bugs

Before listing hypotheses, classify the bug:

- **Logic bug** — the code path is wrong (wrong condition, wrong algorithm, wrong order of operations). Investigate by tracing execution flow.
- **Data bug** — the code is correct but the input data is unexpected or malformed. Investigate by logging input values at the entry point.

State the classification explicitly. It determines where to focus instrumentation.

### Hypothesis list

Generate **testable hypotheses** as a numbered list with confidence levels:

```
Bug type: [Logic | Data | Unknown]

Based on my analysis, here are my hypotheses:

1. [High] **[Title]** — [What might be wrong and why]
2. [Medium] **[Title]** — [Explanation]
3. [Low] **[Title]** — [Explanation]
```

Confidence levels: `[High]` `[Medium]` `[Low]`

Include both obvious and non-obvious causes (race conditions, off-by-one, stale closures, type coercion, null/nil propagation, etc.).

**Instrument in confidence order** — start with `[High]` hypotheses. Only add instrumentation for lower-confidence ones if higher ones are ruled out.

## Phase 3: Instrument the Code

### Pre-instrumentation check

Before adding any instrumentation, grep for existing `#region DEBUG` blocks. If found, do NOT add new ones — ask the user whether to extend the existing instrumentation or clean it up first. Never create duplicate debug regions.

### Log file

Write to **`.debug/debug.log`** using an absolute path resolved from the project root.

**`project_root` = hardcoded constant string** inferred from context (file paths in the conversation). PROHIBITED: `import.meta.dir`, `__dirname`, `process.cwd()`, `Deno.cwd()`, `path.resolve()` or any runtime detection. Exception: remote/CI environments or non-writable local filesystem — use `/tmp/.debug/debug.log` instead.

Before each reproduction: create `.debug/` if needed, then **clear** the log.

Use the language's native file-append mechanism to write to the log. Examples by language:

| Language | Append call |
|---|---|
| JavaScript/TypeScript | `fs.appendFileSync(path, line)` |
| Python | `open(path, "a").write(line)` |
| Go | `os.OpenFile(path, os.O_APPEND\|os.O_CREATE\|os.O_WRONLY, 0644)` |
| Rust | `OpenOptions::new().append(true).open(path)` |
| Java/Kotlin | `FileWriter(path, true)` |
| C# | `File.AppendAllText(path, line)` |
| Ruby | `File.open(path, "a") { |f| f.puts line }` |
| PHP | `file_put_contents(path, line, FILE_APPEND)` |
| Swift | `FileHandle(forWritingAtPath:)` + `seekToEndOfFile` |
| Shell | `echo "..." >> .debug/debug.log` |

Browser/frontend without filesystem access: `fetch` POST to a debug API route that writes to the log server-side. **Must work in all environments** (dev/release).

### Environment header

At the very start of each log session, write a structured environment block:

```
[DEBUG ENV] timestamp=<ISO8601>
[DEBUG ENV] os=<platform> runtime=<name+version> deps=<relevant lib versions>
[DEBUG ENV] relevant_env=<KEY=value,...>
[DEBUG ENV] repro=<minimal reproduction description>
```

### Region markers

ALL instrumentation MUST be wrapped in region blocks for clean removal:

```
// #region DEBUG       (JS/TS/Java/C#/Go/Rust/C/C++)
# #region DEBUG        (Python/Ruby/Shell/YAML)
<!-- #region DEBUG --> (HTML/Vue/Svelte)
-- #region DEBUG       (Lua)

...instrumentation...

// #endregion DEBUG    (matching closer)
```

### Logging rules

- **NEVER use stdout/stderr output** (`console.log`, `print`, `fmt.Println`, `println!`, `System.out.println`, `echo`, etc.). All debug output MUST go to `.debug/debug.log` via the language's native file-append API.
- **Every log line must include a timestamp**: `[DEBUG H1 ENTER] t=<ISO8601> ...`
- **Concurrent code must include a thread/task identifier**: `[DEBUG H1 DATA] t=<ISO8601> thread=<id> goroutine=<id> task=<id> ...`
- Log messages use structured suffixes: `[DEBUG H1 ENTER]`, `[DEBUG H1 DATA]`, `[DEBUG H1 EXIT]`, `[DEBUG H1 ERROR]`
- Log variable states, execution paths, timing, decision points
- Be minimal — only what's needed to confirm/rule out each hypothesis

After instrumenting, tell the user to reproduce the bug, then **STOP and wait**.

## Phase 4: Analyze Logs & Diagnose

When the user has reproduced:

1. **Check log file size first** (e.g. `wc -l` or `ls -lh`). If the log is large, use `tail` or `grep "[DEBUG H"` to extract only the relevant lines instead of reading the entire file — avoid flooding the context window.
2. **For concurrent bugs**, sort or group log lines by thread/task ID before analyzing — interleaved output from multiple threads is misleading if read sequentially.
3. Map logs to hypotheses — determine which are **confirmed** vs **ruled out**
4. Present diagnosis with evidence:

```
## Diagnosis

**Bug type**: [Logic | Data]
**Root cause**: [Explanation backed by log evidence]

Evidence:
- [H1] Ruled out — [why]
- [H2] Confirmed — [log evidence]
```

If inconclusive: new hypotheses → more instrumentation → clear log → ask user to reproduce again.

### Escape rule

After **3 full cycles** (instrument → reproduce → analyze) without a confirmed diagnosis:

- Stop and explicitly state: "After 3 cycles, the root cause is still inconclusive."
- Propose alternative approaches:
  - `git bisect` to find the offending commit
  - Rubber duck walkthrough — describe the full flow aloud
  - Revert to last known good state and re-introduce changes incrementally
  - Escalate to pair debugging or open an issue with the collected log evidence

## Phase 5: Generate a Fix

Write a fix. Keep debug instrumentation in place.

Clear `.debug/debug.log`, ask user to verify the fix works, then **STOP and wait**.

If a failing test was written in Phase 1, run it now — it must pass before asking the user to verify manually.

## Phase 6: Verify & Clean Up

**If fixed:** Remove all `#region DEBUG` blocks and contents (use Grep to find them), delete `.debug/debug.log`, summarize.

**If NOT fixed:** Read new logs, ask what they observed, return to **Phase 2**, iterate.

---

## Rules

- **Never skip phases.** Instrument and verify even if you think you know the answer.
- **Never remove instrumentation before user confirms the fix.**
- **Never use stdout/stderr** (`console.log`, `print`, `fmt.Println`, etc.). All debug output goes to `.debug/debug.log` via file-append only.
- **Always clear the log before each reproduction.**
- **Always write the environment header at the start of each log session.**
- **Always include a timestamp on every log line.**
- **Always include a thread/task ID on every log line in concurrent code.**
- **Always check for existing `#region DEBUG` blocks before instrumenting.**
- **Always wrap instrumentation in `#region DEBUG` blocks.**
- **Always instrument in confidence order** — `[High]` first.
- **Always wait for the user** after asking them to reproduce.
- **After 3 inconclusive cycles**, invoke the escape rule.
