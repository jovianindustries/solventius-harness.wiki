# Settings

All inside `user_settings`.

| Key | Meaning | Default |
|---|---|---|
| `auto_compact` | Compact by itself near the limit. `false` = only `/compact` and after a "context too long" error. `/auto-compact` sets it per model. | `true` |
| `compact_at` | Compact at this prompt size (tokens), for models without their own value. | 95 % of usable context |
| `request_timeout` | Seconds to wait for one answer. | `600` |
| `classifier_model` | Model for side jobs: checks Auto-mode shell commands; a separate model also writes session titles and checks a reply's commands in parallel. Empty = the chat model, `off` = every non-read-only command asks. Falls back to the chat model with one warning. On a one-slot local server, use two slots or another server to keep the prompt cache. Old name: `shell_judge_model`. | `""` |
| `batch_tool_calls` | Ask the model to batch independent reads and searches. Turned off per model if the server rejects `parallel_tool_calls`. | `true` |
| `stream` | Show the answer while the model writes it; Esc keeps the text so far. `false` = wait for the whole answer. Also per model in `user_models`. | `true` |
| `system_prompt` | Instructions at the start of every conversation. | `You are a terse AI assistant` |
| `show_reasoning` | Show the model's thinking. | `false` |
| `show_tool_response` | Show each tool result. | `false` |
| `check_for_updates` | Tell you at start when a release is out (at most 20 checks a day). | `true` |
| `enable_logging` | Log and transcript in `.solv/logs/`, for bug reports. | `false` |
| `cleanup_period_days` | Delete sessions and logs unused this long. `0` = keep. | `30` |
| `save_sessions` | Save conversations for `/resume`. `false` = nothing on disk; `/restart` starts empty. | `true` |
| `private` | For NDA files: web and MCP tools always ask ("always" not remembered), nothing saved or logged (typed prompts included), shell output deleted at exit. | `false` |
| `defer_tools_above` | Above this many MCP tools, send names only; the model loads what it needs. `0` = always in full. Also per backend and per model (the model's value wins). | `10` |
| `sub_agents` | `false` = no sub-agents. `/sub-agents on\|off`. | `true` |
| `mcp_servers` | MCP servers; written by `/mcp add` or the web UI. See [MCP servers](MCP-servers). | `{}` |
| `image_model` | Model for `generate_image`. Empty = found by itself, `off` = no image tool. | `""` |
| `notify_after_seconds` | Ring the bell when an answer ends or a prompt waits after this many idle seconds. Not in herdr. `0` = never. | `30` |
