# Model servers

The setup writes this. A default `settings.json` lists Gemini, Claude and OpenAI; delete what you don't use.

```json
{
  "user_settings": {
    "backends": [
      { "id": "home", "endpoint": "http://localhost:8080/" },
      { "id": "claude", "endpoint": "https://api.anthropic.com/", "api_key_env": "ANTHROPIC_API_KEY", "compact_at": 150000 }
    ]
  }
}
```

| Key | Meaning |
|---|---|
| `endpoint` | The server's root address, ending with `/`. |
| `id` | Optional name, shown in `/model` and the prompt. |
| `type` | Optional, skips detection: `llama-swap`, `llama.cpp`, `ollama`, `lmstudio`, `vllm`, `ninfer`, `gemini`, `anthropic`, `openai`, `generic`. `openai` is api.openai.com only; for any other OpenAI-compatible service use `generic` (or `openai-compatible`). |
| `api_key_env` | The **name** of the environment variable with the key. Never the key itself. |
| `key_command` | A command that prints the key (password manager, e.g. `op read op://Private/gemini/credential`). Runs once per session, within 15 s. |
| `compact_at` | Compact at this prompt size (tokens). Default: 95 % of the usable context. Caps the cost per request on cloud models. |
| `context_size` | For this backend's models whose server reports no context size (Amazon Bedrock). A model's `user_models` value and the server's value win. Nothing known: 262144, or 1000000 when `compact_at` is above 262144. |
| `cost_page` | The billing page `/cost` shows and opens. Filled in for Gemini, Claude and OpenAI when missing; your own value is kept (e.g. the AWS billing page on a Bedrock backend); `""` = none. |
| `defer_tools_above` | `defer_tools_above` for this backend's models. Set `0` on Gemini: Gemini 4 caches the start of each request (95 % cheaper), and loading a deferred tool changes the tool list and loses that cache. |

- Each server gets 5 s to answer at start; all their models show in `/model`.
- `user_models` overrides `context_size`, `max_tokens`, `compact_at`, `vision`, `parallel_tool_calls`, `stream` or `defer_tools_above` per model, or adds an unlisted one: `"user_models": [{ "id": "qwen3:8b", "context_size": 32768 }]`.
- An unlisted model on a server without a model list needs an `endpoint`. When that is the `endpoint` of a backend (a trailing `/` or `/v1` does not matter), the model uses that backend's API key and type. Example, Amazon Bedrock's `bedrock-runtime` endpoint: a backend `{ "id": "bedrock-runtime", "endpoint": "https://bedrock-runtime.eu-north-1.amazonaws.com/openai/v1", "type": "generic", "api_key_env": "AWS_BEARER_TOKEN_BEDROCK" }` and a model `{ "id": "global.amazon.ergo-1.0", "endpoint": "https://bedrock-runtime.eu-north-1.amazonaws.com/openai/v1", "context_size": 1000000 }`. Such a backend gives no "lists no models" warning for HTTP 404; other errors (a bad key) still warn.
- A large `max_tokens` is fine: solv lowers it per request so the answer fits (at most 1/8 of the context is kept free).
- HTTP 429 / 503: up to 3 retries, **Esc** stops the wait. A daily quota or a wait over 60 s gives a message at once.

> **Privacy and cost:** with a cloud provider, your prompts and the files the model reads go to that provider. Gemini's free tier may use them for Google's products. `/cost` shows your tokens.
