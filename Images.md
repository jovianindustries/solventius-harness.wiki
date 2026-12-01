# Images

Drop, paste (**Ctrl+V / Alt+V**, or 📎 in the web UI) or name a png, jpg, webp or gif (full, quoted, `~`, relative or `file://` path). Limits: 5 per message, 5 MB each, 14 MB per request; the last 5 stay, older ones become a note. `"vision": false` in `user_models` turns it off.

**Making images:** with an image model (OpenAI-style `/v1/images/generations`, e.g. FLUX behind llama-swap), ask "make a pixel-art slime placeholder". solv asks first and saves to `.solv/images/`; say where a copy goes, or name the folder in `AGENTS.md`.
