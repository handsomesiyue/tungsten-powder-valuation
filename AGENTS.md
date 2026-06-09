# AGENTS.md — 钨粉估值网站

## First principles

- 不假设用户清楚自己想要什么，目标不清晰时停下来讨论
- 目标清晰但路径不是最优时，直接建议更好的办法
- 遇到问题追根因，不打补丁，每个决策要能回答"为什么"
- 输出说重点，砍掉一切不改变决策的信息

## Project goal

一个能清晰显示钨粉相关信息、给出**钨粉估值**界面的网页。

## Project structure

```
index.html                     ← the deliverable: 钨粉估值 single-page site
research_钨粉估值/              ← 钨矿行业研究 markdown (储量、产量、竞争格局)
consultation_钨粉咨询/          ← 用户提供的钨粉咨询来源，严格按用户给定存放
```

### Note on directories

- `research_钨粉估值/` — 宏观行业研究（已存在）
- `consultation_钨粉咨询/` — 钨粉咨询来源（用户给定，需单独文件夹）
- 两个目录用途不同，不可混用

## How to run

No build step. Open `index.html` directly in a browser, or serve locally:

```sh
python3 -m http.server 8000
```

All dependencies (Chart.js, Chart.js datalabels plugin, Leaflet.js, Tailwind CSS) are loaded from CDN — no `npm install` needed.

## Architecture

- **Data source**: All chart/map/valuation data is hardcoded in `index.html` `<script>` blocks.
- **Research source of truth**: `.md` files in `research_钨粉估值/` for macro tungsten data; `consultation_钨粉咨询/` for valuation-specific source materials.
- **Maps**: Leaflet with OpenStreetMap tiles (no API key required).
- **Charts**: Chart.js with the datalabels plugin.

## Content updates

To update the site:
1. Update findings in the appropriate directory (`research_钨粉估值/` or `consultation_钨粉咨询/`).
2. Edit the corresponding data arrays in `index.html`.

## Conventions

- All text and data labels are in Simplified Chinese (zh-CN).
- Directory names use Chinese characters — use exact paths when referencing them.
