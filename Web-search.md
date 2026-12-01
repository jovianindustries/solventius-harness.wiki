# Web search (optional)

`web_search` needs [4get](https://git.lolcat.ca/lolcat/4get) (recommended) or [SearXNG](https://docs.searxng.org) (add `json` under `search:` → `formats:` in `settings.yml`). `/setup search` adds and tests one.

```json
"search_providers": [{ "id": "4get", "endpoint": "http://localhost:8081" }],
"active_search_provider": "4get"
```

The `endpoint` has **no** trailing `/`. Quick 4get: `docker run -d --name 4get -p 8081:80 -e FOURGET_SERVER_NAME="localhost" -e FOURGET_PROTO="http" luuul/4get:latest`
