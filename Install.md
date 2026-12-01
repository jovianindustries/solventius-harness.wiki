# Install

## Quick install

**Windows** (PowerShell):

```powershell
irm https://raw.githubusercontent.com/jovianindustries/solventius-harness/main/install.ps1 | iex
```

**Linux / macOS:**

```sh
curl -fsSL https://raw.githubusercontent.com/jovianindustries/solventius-harness/main/install.sh | sh
```

Then open a new terminal and follow [Configure](Configure). Or **[download the latest release](https://github.com/jovianindustries/solventius-harness/releases/latest)** as a zip.

## Requirements

- Windows x64, Linux x64, or macOS (arm64 / x64, untested). No .NET install needed.
- A model with **tool calling** (others can only chat), or an API key for
  [Claude](https://platform.claude.com), [Gemini](https://aistudio.google.com/apikey) or [OpenAI](https://platform.openai.com).

| Server | Address (`endpoint`) |
|---|---|
| llama.cpp `llama-server`, llama-swap | `http://localhost:8080/` |
| Ollama | `http://localhost:11434/` |
| LM Studio | `http://localhost:1234/` |
| vLLM, any OpenAI-compatible server | its address |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| Claude | `https://api.anthropic.com/` |
| OpenAI | `https://api.openai.com/v1/` |

## Other folders, updates, nightly builds

The [Quick install](Install#quick-install) commands download the latest release, check its SHA-256 and add the folder to `PATH`
(Windows: `%LOCALAPPDATA%\solv`, Linux / macOS: `~/solv`). Open a new terminal afterwards.

- **Other folder:** set `SOLV_INSTALL_DIR` to a folder of its own that you can write to (not `Program Files`, `/usr/local/bin`
  or `~/.local/bin`), and use the same one for every update:
  - Windows: `$env:SOLV_INSTALL_DIR = "D:\tools\solv"; irm https://raw.githubusercontent.com/jovianindustries/solventius-harness/main/install.ps1 | iex`
  - Linux / macOS: `curl -fsSL https://raw.githubusercontent.com/jovianindustries/solventius-harness/main/install.sh | SOLV_INSTALL_DIR="$HOME/tools/solv" sh`
- **Update:** `solv --update` or `/update`, then `/restart`. It checks the SHA-256, keeps `.solv`, and adds the folder to `PATH` if missing.
  solv tells you at start when a release is out (`check_for_updates`).
- **Nightly builds:** `solv --update nightly` installs the newest GitHub pre-release. Can have bugs; the next normal `--update` replaces it.

## By hand

1. Download and unzip the zip for your system from [releases](https://github.com/jovianindustries/solventius-harness/releases/latest), for example into `C:\solv` or `~/solv`.
2. Linux / macOS: `chmod +x solv`. macOS, if blocked: `xattr -d com.apple.quarantine solv`, then `codesign --force --sign - solv` (unsigned; Apple Silicon stops unsigned programs).
3. Check it: `solv --selftest`. Every line must say `PASS` or `SKIP`.
4. Add the **folder** to `PATH` (don't copy or link the program; its settings live in `.solv` next to it):
   - **Windows:** *Edit environment variables for your account* → **Path** → **New** → `C:\solv`.
   - **Linux:** `echo 'export PATH="$HOME/solv:$PATH"' >> ~/.bashrc` (macOS: `~/.zshrc`).
5. Open a **new** terminal and run `solv --help`.
