# Skills

A skill is instructions the model loads when it needs them; it adds no tools. Create `<folder>/SKILL.md` in `.agents/skills/` in the workspace (this project; wins, with a warning) or `.solv/skills/` next to the program (every project):

```markdown
---
name: release-notes
description: Use when the user asks for release notes.
---
Read the git log since the last tag. Group the changes by type.
```

The model loads it when your request matches the description; small models often miss this, so `/<skill-name> [text]` forces it. `/skills` lists them. Rescanned after `/reset` and `/set-workspace`.

| Built-in | Does |
|---|---|
| `solv-guide` | Answers questions about solv: commands, modes, skills, settings. |
| `skill-creator` | Writes or improves a skill. |
| `handoff` | `/handoff [goal]` writes `.solv/HANDOFF.md` so a fresh session continues the work; loaded once at the next start. |
| `init` | `/init [wishes]` writes a short `AGENTS.md` (`/init .solv` writes `.solv/AGENTS.md`) (build, test, layout, rules); asks before changing one. |
| `code-review` | `/code-review [branch\|commit\|path]` reviews changes, verifies each finding, changes no file. |

A skill of yours with the same name replaces a built-in one.

| Rule | |
|---|---|
| Name | Letters, digits, `-`, `_`. |
| Description | Say *when* to use it. The first 1024 characters are kept; all descriptions go with every request. |
| `$ARGUMENTS` | Replaced by your text, else the text is appended. |
| Extra files | Next to `SKILL.md`, read on demand; the instructions say which and when. |
| Limits | First 50 skills (by name) in the prompt, the rest by `/<skill-name>`. Files over 1 MB and links are refused. |

> **Trust:** the model follows skills. Read a foreign project's skills as you would its `AGENTS.md`.
