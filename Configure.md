# Configure

**First start:** without a `settings.json`, `solv` runs a short setup:

1. Pick a model server: it finds a local one (Ollama, llama.cpp, LM Studio) or tests your address. For Gemini, Claude or OpenAI it asks for the key, tests it and saves it.
2. Pick a model.
3. Answer yes/no for session logs, full tool results and the model's reasoning (Enter = no).
4. Optional: a 4get or SearXNG search server.

Run it again with `/setup` or `solv --setup` (`/setup local|gemini|claude|openai|preferences|search` for one part). An empty answer skips it and writes a default `settings.json`.

> **Tip:** solv has a built-in guide to itself. Ask the model to change a setting for you.

**By hand:** edit `.solv/settings.json` next to the program, under `user_settings`. Leave `app_state` alone.

- **Read-only program folder** (e.g. `C:\Program Files`): solv uses `.solv` in your home folder instead.
- **All settings:** `settings.example.jsonc` in the zip comments each one. Copy parts **without the comments**; a comment stops the file from loading.
- **Upgrading:** a `settings.json` next to the program is no longer read; move it into `.solv` (an old-layout file is renamed `settings.json.old`).

## More

- [Model servers](Model-servers)
- [API keys](API-keys)
- [Web search](Web-search) (optional)
- [Settings](Settings): all other settings
