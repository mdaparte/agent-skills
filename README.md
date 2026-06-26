# agent-skills

A collection of reusable skills for AI coding agents — compatible with Claude Code, Cursor, and Freebuff/Codebuff.

## Installation

Skills are discovered automatically when placed in the right directory. Choose global (all projects) or project-level (current project only).

### Global

```bash
# Claude Code & Freebuff
cp -r hypothesis-debugging ~/.claude/skills/

# Cursor
cp -r hypothesis-debugging ~/.cursor/skills/
```

### Project-level

```bash
# Claude Code & Freebuff
cp -r hypothesis-debugging .claude/skills/

# Cursor or any agent using the open standard
cp -r hypothesis-debugging .agents/skills/
```

## Skills

### [`hypothesis-debugging`](hypothesis-debugging/SKILL.md)

A structured, hypothesis-driven debugging workflow for hard-to-diagnose bugs. Instead of jumping to fixes, it guides the agent through six phases:

1. **Understand the Bug** — collects stack traces, runtime versions, git history, and checks reproducibility
2. **Generate Hypotheses** — ranked by confidence (`[High]` / `[Medium]` / `[Low]`), classified as logic or data bugs
3. **Instrument the Code** — writes structured logs to `.debug/debug.log` using the language's native file-append API, never stdout
4. **Analyze Logs & Diagnose** — maps log evidence to hypotheses, handles concurrent code
5. **Generate a Fix** — verifies against a failing test if one was written
6. **Verify & Clean Up** — removes all instrumentation only after the user confirms the fix

**Invoke with:** `/hypothesis-debugging`

**Supports:** JavaScript/TypeScript, Python, Go, Rust, Java, Kotlin, C#, Ruby, PHP, Swift, Shell, and more.

## Compatibility

| Tool | Global skills path | Project skills path |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` or `.agents/skills/` |
| Freebuff / Codebuff | `~/.claude/skills/` | `.claude/skills/` or `.agents/skills/` |

## Contributing

PRs welcome. To add a new skill:

1. Create a folder with your skill name (e.g. `git-release/`)
2. Add a `SKILL.md` with the required frontmatter:
   ```yaml
   ---
   name: your-skill-name
   description: What it does and when the agent should invoke it — be specific.
   ---
   ```
3. Add a row to the Skills table above
4. Open a PR with a brief description and an example scenario

The `description` field is the most important part — agents use it to decide when to invoke the skill. Make it specific and trigger-aware.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide: naming rules, how to write good phases and escape conditions, testing checklist, and PR guidelines.
