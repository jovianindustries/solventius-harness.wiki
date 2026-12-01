# Project rules

`AGENTS.md` in the workspace (this project, wins) and `.solv/AGENTS.md` next to the program (every project). A project file can also live in the workspace's `.solv/AGENTS.md`, easy to ignore in git; both load, the root one wins. Read at start and after `/reset`, `/set-workspace` or a model switch. Limit 40,000 characters together, less on small models (~13,000 at 32k); a long project file is cut, a global one over the limit skipped. `.solv/HANDOFF.md` is read at start too.
