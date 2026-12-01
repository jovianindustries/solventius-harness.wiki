<p align="center"><img src="https://github.com/jovianindustries/solventius-harness/raw/main/docs/logo.png" alt="Solventius Harness logo" width="160"></p>

# Solventius Harness

A self-contained .NET terminal (no need for a .NET install) coding assistant for **local language models** and the **Claude**, **Gemini** and **OpenAI** APIs. It runs preinstalled from any location, USB stick included, and it is tested on low-end machines.  
Pack it on a stick with llama.cpp and a small <=9B model configured to run on CPU/GPU and you have a small debugging assistant on the go.

**Why this one**

- **Built for local models:** shorter tool results on small contexts (32k or less), file reads sized to the context, automatic smart compaction.
- **Light:** one file, a low CPU and memory footprint. The machine stays free for the model.
- **Little setup:** the first start finds your local server or takes an API key, detects the server type, lists the models and reads their context size.
- **No cloud account needed.**

It does not include a model. It started as a learning project and became a tool I use every day. It began inspired by pi.dev's minimal approach, then grew a full tool set and the everyday comforts Claude Code users will find familiar: session modes, slash commands, skills, sub-agents, MCP servers and plan mode. It is tested on real game development work.

## Features

- **File tools:** read, list, search, find, create, edit and delete files in the workspace.
- **Shell commands:** PowerShell on Windows, `/bin/sh` elsewhere, after you allow them.
- **Session modes:** from asking before every change to running everything.
- **Safe for NDA work:** block paths with `.solv/.ignore`; `private` turns off saving and logging. See [Working with NDA files](NDA-files).
- **Plan mode:** the model plans a large change and you approve it before it builds.
- **Sub-agents:** self-contained tasks run in the background, several at once.
- **MCP servers:** tools from apps like Unity, Figma or Blender. `/mcp add` sets one up.
- **Sessions:** conversations are saved; `/resume` continues one.
- **Memory:** "remember …" keeps a fact for this project or all projects.
- **Code review:** `/code-review` reports only findings it has verified.
- **Scheduled prompts:** `/loop` repeats a prompt or command while solv is open.
- **Image generation:** placeholders, sprites and icons with an image model on your server.
- **Many servers:** llama.cpp, llama-swap, Ollama, LM Studio, vLLM, any OpenAI-compatible server, plus Claude, Gemini and OpenAI.
- **Images:** drop, paste or name an image for vision models, in the terminal or the web UI.
- **Documents:** text of PDF, `.docx`, `.xlsx`, `.odt` and `.ods` files.
- **Skills:** `SKILL.md` instructions the model loads when it needs them.
- **Web:** search with your own search server, and read web pages.
- **Web UI:** the same session in a browser, also from your phone.
- **Project rules:** an `AGENTS.md` per project, plus one for all projects.
- **[herdr](https://herdr.dev) support:** reports idle, working or blocked; the agent name shows the workspace.

## Start here

1. [Install](Install)
2. [Configure](Configure) a model server or an API key
3. [Using solv](Using-solv): commands, keys, non-interactive runs

Downloads: [latest release](https://github.com/jovianindustries/solventius-harness/releases/latest) · Source: [source/](https://github.com/jovianindustries/solventius-harness/tree/main/source) · [Changelog](https://github.com/jovianindustries/solventius-harness/blob/main/CHANGELOG.md) · [Issues](https://github.com/jovianindustries/solventius-harness/issues)
