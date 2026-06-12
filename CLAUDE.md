# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

钨粉估值网站 — a single-page site for tungsten powder (钨粉) valuation analysis. Displays interactive charts, maps, and a real-time valuation calculator using cost-plus and market-comparison models, all hardcoded in a single HTML file with no backend.

The current deliverable is `output/v1.html` (the AGENTS.md references `index.html` — this needs reconciliation).

## How to Run

No build step. All dependencies loaded from CDN:

```sh
# Option 1: Open directly
open output/v1.html

# Option 2: Serve locally
python3 -m http.server 8000
# Then visit http://localhost:8000/output/v1.html
```

For the roadmap tool (`roadmap.html`):
```sh
python3 -m http.server 8000
# Visit http://localhost:8000/roadmap.html
```

## Architecture

- **Single-page app**: All data, CSS, JS in `output/v1.html` — no build, no bundler, no npm
- **Valuation logic**: Cost-plus model (APT cost → tungsten powder cost via ~1.416 conversion factor + processing fee + margin) and market-comparison model (APT price × historical APT/W-powder ratio). Both run client-side in vanilla JS
- **Research source of truth**: `research_钨粉估值/` for macro tungsten industry research; `literature_钨粉估值/` for academic literature review
- **No tests, no linting, no CI** — initially developed as a research-to-website prototype

## Project Structure

```
.
├── output/v1.html                  ← Main deliverable: valuation site
├── roadmap.html                    ← Separately built D3.js site-dev roadmap
├── AGENTS.md                       ← Project-specific Claude guidance
├── .claude/settings.local.json     ← Local permission allowlist
├── research_钨粉估值/               ← Macro tungsten industry research (Markdown)
│   ├── research_plan.md
│   ├── findings_钨粉估值方式.md      ← Core valuation methodology
│   ├── findings_全球钨矿资源分布.md
│   └── findings_1_reserves_production.md
└── literature_钨粉估值/             ← Academic literature review (Markdown)
    ├── research_plan.md
    ├── research_report.md
    └── findings_{1..4}_*.md
```

## CDN Dependencies (loaded in v1.html)

| Library | Version | Purpose |
|---------|---------|---------|
| Chart.js | 4.4.1 | Charts (price, reserves, production, demand, competition) |
| Chart.js datalabels | 2.2.0 | Data labels on charts |
| Leaflet.js | 1.9.4 | Interactive world map of tungsten mines |

`roadmap.html` uses D3.js v7 (no other dependencies).

## Key Content Conventions

- All UI text and data labels are in Simplified Chinese (zh-CN)
- All data is **hardcoded** in `<script>` blocks — update via research findings then edit HTML arrays
- Directory names use Chinese characters — use exact paths
- Valuation calculator inputs: APT price, processing fee, margin %, APT/W-powder ratio range

## What's Needed / Known Issues

The AGENTS.md specifies `index.html` as the deliverable, but the actual site lives in `output/v1.html`. A likely next step is consolidating to an `index.html` at the project root or keeping the output directory structure.
