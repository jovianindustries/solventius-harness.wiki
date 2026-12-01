# About

## Built with

- **One self-contained file:** no .NET install. About 18 MB on Windows, 24–26 MB elsewhere.
- **C# / .NET 10:** a native (NativeAOT) binary on Windows, a trimmed single file on Linux and macOS.
- **[Spectre.Console](https://spectreconsole.net)** (MIT) for the terminal UI and **[PdfPig](https://github.com/UglyToad/PdfPig)** (Apache-2.0)
  for reading PDFs, the only dependencies. Thanks to their authors.

## How it's made

I am a game developer, and this initiative came from my desire to make something that fits my needs better than other similar solutions. While the core functionality is written by hand, everything else is a combination of agentic and human code. All code is manually reviewed(for real), approved, committed, pushed by hand. Every build is manually generated and tested on Windows, Linux and Intel based Mac (don't have the other). I am building this to learn how to work with local models, to understand their quirks and limitations and to optimize to the best of my abilities the agentic work results they will generate.

My end goal is to make this a tool designed specifically to work best for game developers using local open models.

Third-party licences: [THIRD-PARTY-NOTICES.md](https://github.com/jovianindustries/solventius-harness/blob/main/THIRD-PARTY-NOTICES.md).

## Licence

Copyright 2026 Jovian Industries. Licensed under the [Apache License, Version 2.0](https://github.com/jovianindustries/solventius-harness/blob/main/LICENSE): you may use, change and
share it, also commercially, if you keep the copyright and [NOTICE](https://github.com/jovianindustries/solventius-harness/blob/main/NOTICE) files. Versions up to 0.20.1 were freeware
under their own licence.
