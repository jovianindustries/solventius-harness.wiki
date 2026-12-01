# Session modes

| Mode | Reads | Writes | Deletes, commands |
|---|---|---|---|
| `Manual` | run | ask | ask |
| `Plan` | run | blocked | blocked |
| `Edit` | run | run | ask |
| `Auto` (default) | run | run | run; the classifier asks you about risky commands |
| `Full` | run | run | run, also outside the workspace |
| `Restricted` | run | run; memory, skills, `AGENTS.md` ask | run; no shell, no MCP tools |

- **Auto:** read-only commands (`git status`, `git diff`, `ls`, `pwd`, …) run. Others go to the classifier, which allows normal steps (builds, tests) and asks about deletes, installs, pushes, network access or anything unclear, with its reason. Auto trusts the model with the workspace; use `Edit` or `Manual` on untrusted projects.
- **Restricted:** for private files listed in `.solv/.ignore`. No shell and no MCP tools, so nothing can read a blocked file; `!command` asks first. Leave it with `/session-mode`.
- **Answers:** `y` once, `a` for the session (`run_shell`: that exact command), anything else refuses.
- The model knows the mode and is told when it changes.
