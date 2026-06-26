# Contributing

Thank you for your interest in contributing to `agent-skills`. This guide covers everything you need to create a high-quality skill.

---

## What makes a good skill

A skill should encode **non-obvious, reusable knowledge** that an agent wouldn't reliably produce on its own. Good candidates:

- Multi-step workflows with a specific order that matters (like `hypothesis-debugging`)
- Domain conventions that differ from common defaults (e.g. a security review checklist)
- Repetitive tasks where consistency matters across sessions

Avoid skills that are too generic ("write clean code") or too narrow ("rename this one variable"). A skill should be useful across different projects and codebases.

---

## File structure

Each skill lives in its own folder inside the repo root:

```
agent-skills/
└── your-skill-name/
    ├── SKILL.md         (required)
    ├── scripts/         (optional — helper scripts the skill references)
    ├── references/      (optional — supporting docs, examples, templates)
    └── assets/          (optional — images, diagrams)
```

The folder name must match the `name` field in the frontmatter exactly.

---

## SKILL.md format

```markdown
---
name: your-skill-name
description: One or two sentences. Explain what the skill does AND when the agent should invoke it. This text is used by the agent to decide relevance — be specific.
---

# Your Skill Title

[Skill content here]
```

### Name rules

- 1–64 characters
- Lowercase letters, numbers, and hyphens only
- No leading/trailing hyphens, no consecutive hyphens
- Must match the folder name exactly

Valid: `git-release`, `api-design`, `security-review`
Invalid: `Git Release`, `api_design`, `-my-skill`

### Writing a good description

The description is the most important field — agents use it to decide whether to invoke the skill. Make it:

- **Specific** — say what the skill actually does, not just its category
- **Trigger-aware** — include the conditions under which it should be used
- **Honest about scope** — if the skill is only for hard cases, say so

```yaml
# Too vague
description: Helps with debugging.

# Good
description: Hypothesis-driven debugging workflow for hard-to-diagnose bugs. Instruments code with runtime logs and iterates with human-in-the-loop verification. Only for bugs that resist straightforward inspection.
```

---

## Writing the skill content

### Be explicit about phases and order

If your skill has steps, number them and state explicitly when to stop and wait for the user. Agents tend to rush ahead — the skill needs to enforce the right cadence.

### Write for any language or stack

Avoid hardcoding language-specific APIs unless you provide alternatives for other languages. When a step depends on the language, use a table or `if language is X` branching.

### Define escape conditions

Every workflow can get stuck. Include explicit criteria for when to stop, escalate, or try a different approach. Without escape conditions, the agent may loop indefinitely.

### Use imperative rules at the end

Close the skill with a `## Rules` section — a flat list of hard constraints. These are easier for agents to follow than rules buried in prose.

```markdown
## Rules

- **Never skip Phase 2.** Even if the answer seems obvious.
- **Always wait for the user** before proceeding to the next phase.
- **Never modify production config** without explicit user confirmation.
```

### Keep it focused

One skill, one purpose. If you find yourself writing "and also...", that's a second skill.

---

## Testing your skill before submitting

1. **Install it locally** in your coding agent of choice (see [README](README.md) for paths).
2. **Invoke it explicitly** with `/your-skill-name` and walk through a real scenario.
3. **Check the edge cases** — what happens if the user skips a step? What if the environment is missing something the skill expects?
4. **Read it cold** — imagine you've never seen the skill before. Is every step unambiguous?

---

## Submitting a PR

1. Fork the repo and create a branch: `git checkout -b skill/your-skill-name`
2. Add your skill folder with `SKILL.md` and any supporting files
3. Update `README.md` — add a row to the Skills table with the name, a one-line description, and the invoke command
4. Open a PR with:
   - A brief description of what the skill does
   - An example scenario where it would be invoked
   - Any tools or languages it requires or assumes

---

## Updating an existing skill

- Open an issue first if the change is significant — it helps discuss intent before code
- Keep PRs focused: one improvement per PR
- Do not change the `name` field — it breaks existing installations

---

## Code of conduct

Be direct, be constructive. Feedback on skills should focus on clarity, correctness, and usefulness — not style preferences.
