# Tools

| Tool | Does |
|---|---|
| `read_file` | Read a file, in parts sized to the context. Text of `.pdf`, `.docx`, `.xlsx`, `.odt`, `.ods`; other binaries and scanned PDFs refused. Ask to see a file and it shows in full. |
| `list_dir`, `grep`, `glob` | List, search, find by pattern (`**/*.cs`, newest first). |
| `create_file`, `edit_file` | Create or rewrite a file, replace text in a file. |
| `delete_file_or_folder` | Delete. Never the workspace itself. |
| `run_shell` | PowerShell / `/bin/sh`. 120 s timeout (up to 600 s). Long output saved to `.solv/temp/`. |
| `web_search`, `web_fetch` | Search ([setup](Web-search)) · read a public page (no local or private addresses, no system proxy). |
| `ask_user_question` | One question with 2–4 options. |
| `report_findings` | Show review findings as a table. |
| `tool_search` | Load MCP tools by name when there are more than `defer_tools_above`; also loads rare tools like `cron`. |
| `cron`, `schedule_wakeup` | Schedule prompts by cron expression · during an interval-less `/loop`, rerun in 60 s–1 h or stop. |
| `enter_plan_mode`, `exit_plan_mode` | Ask to switch to Plan mode · show the plan for approval and pick the build mode. |
| `spawn_agent` | Run a task in a sub-agent with its own context, in the background; the summary comes back as a message. Asks once about approvals; a model on the same machine asks first. |
| `memory` | Remember / forget facts, global or per workspace, in `.solv/memory` (titles only until one fits). |
| `generate_image` | Images with your image model, saved in `.solv/images/`. |
| `use_skill` | Load a skill or one of its files. |
| `<server>__<tool>` | Tools of your [MCP servers](MCP-servers). |

**Searches skip** (`grep`, `glob`, `list_dir`, `@` completion) what ignore files list: `.gitignore`, `ignore.conf` (Plastic / Unity VCS), `.p4ignore`, `.tfignore`, `.hgignore`, `.bzrignore`, `.fossil-settings/ignore-glob`, `.ignore`, `.rgignore`; subfolder `.gitignore` / `.ignore` / `.rgignore` too (`!` brings back). Without any, `bin`, `obj`, `node_modules`, `dist`, `build` and similar are skipped. `.git`, `.hg`, `.svn`, `.plastic`, `.solv` always are. A skipped folder given as the path is still searched. `grep` uses `rg` when installed. Not read: git's global ignore file.

**Block paths** with `.solv/.ignore` (`.gitignore` rules) in the workspace or next to the program: hidden from searches and refused by every file tool. The model cannot read or change it. See [Working with NDA files](NDA-files).
