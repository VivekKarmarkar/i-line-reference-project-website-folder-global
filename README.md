# i-line Reference Project Websites

A collection of standalone static reference sites — one per project — documenting the systems and protocols built under the **i-line** umbrella.

## Overview

Each subfolder is a self-contained website (single `index.html` plus any local assets) that introduces and documents one project. They're grouped here so the source for every "reference site" lives in one place and can be served, archived, or deployed independently.

## Sites in this repo

| Folder | Project | Tagline |
|--------|---------|---------|
| `claude-code-os reference project website/` | **Claude Code OS** | A personalized operating system for Claude Code — visualized |
| `professor-claude reference project website/` | **Professor Claude (Robo Chat)** | LiveKit + OpenAI Realtime API + Claude Code Channels — a voice AI system |
| `rcp reference project website/` | **RCP: Remote Control Protocol** | A protocol for remote-controlled GPU compute, born from friction |
| `vm-claude reference project website/` | **VM Claude** | An autonomous AI agent that plays educational simulations on its own computer |

The `claude-code-os` folder additionally bundles supporting reference PDFs (Hansen 1970 on multiprogramming, Tukey 1962 on the future of data analysis, the Unix philosophy) and a `data.json` data portrait that drives the page.

## Viewing a site

Each site is a plain static page with no build step. Pick a folder and open it however you like:

```bash
# Quote folder names because they contain spaces
cd "rcp reference project website"
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or just double-click the `index.html` to open it in your browser.

## Project Structure

```
.
├── claude-code-os reference project website/
│   ├── index.html
│   ├── data.json
│   ├── cover.png
│   └── *.pdf                    # cited reference papers
├── professor-claude reference project website/
│   └── index.html
├── rcp reference project website/
│   ├── index.html
│   └── remote-control-protocol-rcp-website.md
└── vm-claude reference project website/
    └── index.html
```

## Tech Stack

Plain HTML — no framework, no bundler, no dependencies. Each site is portable and viewable offline.

## License

No license file is included; all rights reserved by the author unless stated otherwise inside an individual site.
