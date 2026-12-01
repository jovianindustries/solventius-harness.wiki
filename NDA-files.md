# Working with NDA files

No setup protects everything; this is as close as solv gets.

**1. Session**

- **Any model:** the block list and `private` work the same with local and cloud models; a blocked file is never read, so never sent. With a cloud model, files the model *may* read go to the provider.
- `private: true`: nothing saved or logged; web and MCP tools always ask.
- **Manual** mode (every shell command asks), or at least Edit.
- `/mcp disable` servers you don't need; MCP tools are not limited to the workspace.

**2. Block list**

`.gitignore` only hides from searches; a known path is still readable. Only `.solv/.ignore` blocks.

- **Global** (next to the program): keys, env files. **Workspace**: the project's NDA folders; adds to global, its `!` cannot un-block a global rule.
- Block **folders**, not files: new files are covered, forgotten ones are not.
- Block **copies** too: exports, build output, caches, logs, backups (e.g. Unity `Library/`).
- Block **documents by type**: solv reads `.pdf`, `.docx`, `.xlsx`, `.odt`, `.ods`.
- Invalid lines are named at start.

```gitignore
# workspace .solv/.ignore
ClientX/
Contracts/
Exports/
Library/
*.pdf
*.docx
```

```gitignore
# global .solv/.ignore
*.pem
*.key
.env*
secrets/
```

**3. Test:** `@` + a blocked path must not complete; listing, searching and reading it by full path must be refused. Changes apply without a restart.

**4. Limits**

- **Shell** can reach blocked files (wildcards, variables, scripts). Naming a blocked path asks first; read every command.
- A file read **before** you blocked it stays in the conversation until `/reset`.
- **Memories** in `.solv/memory` stay, even with `private`.
