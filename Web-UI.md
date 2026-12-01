# Web UI

The same session in a browser, locally, on the LAN or on your phone over Tailscale: type, attach files, allow tools, switch model and mode, steer, `/btw`, and stop from either side. `?` in the empty box lists the keys.

| Command | Effect |
|---|---|
| `solv --web` / `/web start` | Start it and print the address (`http://localhost:8787/my-project/?t=<token>`). Open it once with `?t=`, then bookmark. |
| `solv --web-only` | Run hidden in the background. ☰ → **Quit solv** stops it; it quits after 30 idle minutes without a browser (`web_idle_minutes`). |
| `solv --list-sessions`, `--kill <id>` | List running sessions · stop one. |
| **☰** menu | Every command as a button; **Settings** edits models, servers, keys, safety and search, then **Restart solv** keeps the conversation. |
| File links | Open workspace files in a viewer. |
| **Agents** | Sub-agent live logs in a side panel, with **Stop**. |

**Other devices:** set `"web_bind": "0.0.0.0", "web_port": 8787` (default `127.0.0.1` = this computer). On Windows, once as admin: `netsh http add urlacl url=http://+:8787/ user=%USERDOMAIN%\%USERNAME%`.

> **Security:** the page can do all the harness can, over plain HTTP; the token is the only lock. Use trusted networks or Tailscale. New token: delete `.solv/web-token` and restart.
