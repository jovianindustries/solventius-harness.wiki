# MCP servers

Tools from apps with an MCP server (Unity, Figma desktop, Blender, …) or `npx` / `uvx` programs.

- `/mcp add` asks for the address (e.g. `http://localhost:3845/mcp`) or command, a name and an optional token, tests it and lets you pick tools. Web UI: ☰ → **App tools (MCP)**.
- `/mcp` status · `retry` reconnects · `tools <name>` lists · `disable` / `enable <name>` turns off / on.
- A closed app only warns; the next call reconnects after it restarts.
- They ask in Manual and Edit, are blocked in Plan (unless marked read-only), and are not limited to the workspace.
- Tokens go to `.solv/.credentials`; `${NAME}` in `settings.json` means an environment variable or saved token.
- Keep few tools for small models. Images from MCP tools reach vision models.
- Not yet: OAuth for remote servers, the old SSE transport.
