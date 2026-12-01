# Troubleshooting

| Symptom | Fix |
|---|---|
| `Connection refused` / "did not answer" | Server not running, or wrong `endpoint`. |
| `HTTP 404` | Wrong model `id`, or `endpoint` misses its last `/`. |
| No cloud models in `/model` | Read the start-up warnings. `/setup gemini` (or `claude`, `openai`), or set the variable and open a **new** terminal. |
| Claude: "not scoped to a workspace" | Create the key inside a workspace in the Claude Console. |
| Only chats, never uses files | The model lacks tool calling. |
| `Free-tier limit` / `Rate limit` / `Server busy` | Wait, or `/model` another. |
| Image not sent, "no vision" | The model has no vision, or `"vision": false`. |
| `Conversation too long - use /reset` | Check `context_size`, then `/reset`. Lower `compact_at` compacts earlier. |
| A skill never loads by itself | `/<skill-name>`; make the description say *when*. |
| Settings ignored after an update | It must be `.solv/settings.json` next to the program. |
| Web UI: "Not signed in" | Open the address with `?t=` once (`/web` shows it). |
| `Permission denied` (Linux / macOS) | `chmod +x solv` |
| No `web_search` / search fails | No `search_providers`, server down, or SearXNG lacks `json`. `/setup search`. |
| Bug report | `"enable_logging": true`, repeat, attach `.solv/logs/` and `solv --selftest` output. |

## Small models

**Small models can break in long agentic loops** (seen with LFM2.5-8B-A1B, ~1B active): they stop calling tools and write the plan as JSON text, copy that reply afterwards, or repeat a failing command. Keep one small task per session, and `/reset` when it happens; don't argue it out of the loop.
