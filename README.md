# 钨粉估值网站

一个**单文件、零构建**的钨粉估值展示网站。基于 `index.html` 即可双击运行。

> 战略资源定价视角 · 2025-2026 钨产业链研究

---

## 快速开始

```sh
# 方式 1：直接双击 index.html
open index.html

# 方式 2：本地起 HTTP server（推荐，部分浏览器对 file:// 协议限制更严）
python3 -m http.server 8000
# 打开 http://localhost:8000
```

所有依赖（Chart.js、Leaflet、Inter、Noto Serif SC、Noto Sans SC）均通过 CDN 加载，**无需 npm install**。

---

## 架构总览

### 单文件架构
- `index.html` —— 全部 HTML + CSS + JS 在一个文件里，便于演示、复制、离线查看
- 无构建步骤、无 npm、无 framework

### 6 个 SPA 分页（JS 切换 + URL hash）
| 页面 | URL hash | 核心内容 |
|---|---|---|
| 总览 Overview | `#overview` | 4 个 KPI + 6 行情 ticker + 5 入口卡片 + 战略溢价 mini 图 |
| 行情数据 Data | `#data` | 现货报价表 + APT/钨粉走势（含 3m/6m/1y/全部切换） + 7/15 日外推 |
| 估值计算器 Calc | `#calc` | 公式法（默认）+ 全链传导（精矿→APT→钨粉 切换） |
| 市场结构 Structure | `#structure` | 储量 / 产量 / 需求 / 企业份额 4 张图 |
| 新闻政策 News | `#news` | 6 条关键事件（网格 / 时间线 切换） |
| 全球资源 Map | `#map` | 9 个钨矿点 + 6 类筛选（全部/中国/海外/超大型/大型/中型） + 点击矿点看详情 |

切换由 `<html data-theme="...">` 控制 + `history.pushState` 同步 URL，前进后退可用。

### 双主题（dark / light）
- 切换按钮在导航栏右上角（sun/moon icon）
- 状态持久化到 `localStorage.钨粉-theme`
- 首次访问跟随系统 `prefers-color-scheme`
- 切换时 Chart.js 全部实例 + Leaflet 矿点 + popup/legend 全部重绘

### 设计 token
所有颜色都是 CSS 变量，定义在 `:root[data-theme="..."]`：

```css
--bg / --bg-alt / --surface / --surface-2 / --surface-3
--text / --text-2 / --text-3 / --text-4
--gold / --gold-2 / --gold-3 / --gold-soft / --gold-glow   ← 唯一贯穿色
--green / --red / --amber / --blue (各自带 -soft 弱化)
--border / --border-line / --shadow-card / --shadow-hover
--chart-grid / --chart-tick / --chart-legend / --map-filter  ← JS 读取
```

**主色 = 钨金 `#d4a857`（深）/ `#a87a25`（浅）**。调性为"战略物质感"：深色 + 米白文字 + 唯一金 accent + serif (Noto Serif SC) 做 hero + mono (JetBrains Mono) 做数据。

---

## 5 个 page 的设计意图（不是均匀用力）

| 页面 | 120% 细节 |
|---|---|
| Overview | 4 KPI 大数字（钨金 featured） + 5 入口卡片用衬线 + 战略溢价 mini 图（含渐变填充）|
| Data | 表格高亮钨粉行（渐变金）+ Chart.js 4 档时间范围 + 7/15 日外推带区间 |
| Calc | 公式法 + 全链传导双模式（3 步骤可视化 + 系数标注 + 战略溢价特写）|
| News | 6 卡 hover 升 2px + 时间线视图带左轴 + 按 type 配色（政策金/市场琥珀/数据蓝）|
| Map | 9 矿点带详情面板（储量/所有者/产量/坐标/备注）+ 6 类筛选 + Leaflet 瓦片深色 invert |

---

## 数据来源（硬编码于 `<script>`）

- 行情：6 月 10 日各品种报价（中钨在线） + 章源钨业 6 月长单 + 赣州钨协预测
- 走势：13 个月月度 APT/钨粉均价（2025-06 → 2026-06）
- 市场结构：USGS 储量 + 2023-2024 产量 + 钨企份额（中钨在线 / 章源 IPO）
- 矿点：9 个全球主要钨矿（手工数据）
- 新闻：2026 年 6 条关键政策/市场/数据事件

**更新数据**：直接编辑 `index.html` 末尾 `<script>` 块里对应的 `const xxx = [...]` 数组。

---

## 估值公式（Calc 页核心）

**公式法（默认）**：
```
P(元/kg) = APT(万元/吨) × 14.16 + 加工费 + 战略溢价
k = 1.416  ← 章源钨业 IPO 文件
```

**全链传导**：
```
精矿标吨价(万元) = 吨度价 × 品位 × 10 / 10000
APT 出厂价(万元/吨) = (精矿价 + 冶炼费) / (1 − 损耗率)
钨粉(元/kg) = APT × 14.16 + 还原加工费 + 战略溢价
```

输入参数实时联动三层价格（挂牌/预测/成交），含置信度评估和异常 alert。

---

## 文件结构

```
.
├── index.html                      ← 主交付物
├── index.v1-2026-06-12.html       ← v1 备份（单页滚动版）
├── README.md                       ← 本文件
├── AGENTS.md                       ← 原始项目规范
├── CLAUDE.md                       ← 原始会话记忆
├── research_钨粉估值/              ← 行业研究 markdown
└── output/                         ← 早期原型
```

---

## 验证 / 开发

### 本地验证（Playwright）
```python
# 见 /tmp/verify_钨粉.py
# 6 个 page 切换 + 2 主题切换 + console 0 错
```

### 已知 Caveats
- **Leaflet 瓦片深色 invert**：深色主题下用 `filter: invert(0.9) hue-rotate(180deg)` 把 OSM 瓦片变暗，等高线/标签会反色。如觉得丑，删 `.leaflet-tile-pane { filter: var(--map-filter); }` 即可
- **color-mix() 浏览器支持**：浅色主题的 box-shadow 用 `color-mix(in srgb, ...)`，需要 Chrome 111+/Safari 16.2+/Firefox 113+。老浏览器会回退到无 shadow 但不影响功能
- **News 时间线排序**：按 `data-date` 字符串倒序。2026-06 这种只有月没日的排在月内末尾
- **Calc 公式仅供演示**：实际估值需考虑订单规格、付款条件、物流、汇率等更多因素
- **未做的导出**：PDF / MP4 视频导出（huashu-design skill 有方案，需要时启用）

### 扩展建议
- 加新矿点：在 `mines` 数组里 push 即可，附 `reserves / owner / output / note` 字段
- 加新闻：在 `#newsGrid` 里加 `<article>`，附 `data-type="policy|market|data" data-date="2026-MM-DD"`
- 加主题：在 `:root[data-theme="xxx"]` 复制一份 token 块，覆盖所有颜色变量
- 加分页：在 `<section class="page" id="page-xxx">` 包一段内容，在 nav 里加 `<a data-page="xxx">`

---

## License / Disclaimer

本页数据为研究演示用途，**仅供决策参考，不构成交易建议**。所有价格随市场实时变化，请以中钨在线 / 赣州钨协 / Fastmarkets 最新发布为准。
