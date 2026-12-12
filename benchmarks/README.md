# Model Benchmarks（多模型评测对比）

本目录专门用于存放不同 AI 模型在 **PPT Master** 下同题生成的评测对比 PPT，并在在线示例站的 **「模型评测 / Model Benchmarks」** 分类中集中展示。

## 基准题与标准提示词（`pritzker_2026`）

- **统一源文章**：[2026“普利兹克奖大师季”：8座新作，8种深耕](https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw)
- **评测原则**：统一场景定位与高标准交付要求（善用原文实景图、配齐讲稿与克制动效、零中途人工确认），但**不预设页数、不暗示配色与具体版式、不泄露内部术语**，把所有模型拉齐到同一条高标准起跑线上比拼真实策划、视觉审美与工程自愈能力。

### 1. Default 完整赛道（[`prompt_default.txt`](./prompt_default.txt)）

```text
请根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 制作一份用于建筑美学专题分享、并适合会后留存查阅的高水准 PPT。请充分提炼原文内容并善用原文实景图片，配齐演讲稿与克制的动画过渡，走完整流程；所有确认环节全权委托你自行决定，不要启动确认页面也不要中途停下来等我确认，直接完成并导出最终 PPTX。
```

> 通过 PPT Master 官方 `explicit delegation`（显式委托）机制跳过确认弹窗，但完整保留 Strategist 三方案构思、`design_spec.md`、`spec_lock.md`、SVG 质检与导出工艺。

### 2. Quick 直出赛道（[`prompt_quick.txt`](./prompt_quick.txt)）

```text
请根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 快速制作一份用于建筑美学专题分享的高水准 PPT，善用原文实景图片并配齐演讲稿与过渡动画，直接导出最终 PPTX。
```

> 命中 `quick-generate` 无交互直出运行时，测单线快速生成与无锁质检质量。

## 当前收录样本

| 目录 | 赛道 | 模型 / 运行时 | 页数 | 日期 |
|---|---|---|---|---|
| `ppt169_pritzker_2026_masters` | `default` | Antigravity (Gemini 4 Neon XHigh) | 15 | 2026-12-10 |
| `ppt169_pritzker_2026_quick` | `quick` | Quick Generate | 13 | 2026-08-28 |

## 评测项目轻量化入库规范

为避免多模型反复存储相同的原始图文导致仓库和 GitHub Pages 体积膨胀，入库 `benchmarks/<project_id>/` 时遵循以下精简规则：

- **必留目录**：
  - `svg_final/` — 在线画廊渲染用的自包含页面（图片已内嵌）；
  - `exports/` — 导出的可编辑 `.pptx`（供下载核验）；
  - `benchmarks/_thumbs/<project_id>.webp` — 首页封面缩略图；
- **建议保留（轻量纯文本，合计通常 < 400 KB）**：
  - `README.md`、`design_spec.md`、`spec_lock.md`、`animations.json`、`notes/`、`svg_output/`（便于复查策略、讲稿、动效和 SVG 代码）；
- **无需入库（禁止重复存储大文件）**：
  - `sources/`（所有模型共享同一源链接，已在本文与 `examples.json` 的 `sourceUrl` 登记）；
  - `images/`（图片已内嵌于 `svg_final/` 与 `exports/*.pptx`，在线预览不读取 `images/`）；
  - `validation/`、`backup/`、`.preview/` 等临时工作目录。

## 新增模型评测入库步骤

1. 在全新干净会话中发送 `prompt_default.txt` 或 `prompt_quick.txt`，全程零人工干预跑完；
2. 按上方轻量化规范清理 `sources/`、`images/`、`validation/`、`backup/` 后，将项目目录放入 `benchmarks/<project_id>/`（并把封面缩略图放到 `benchmarks/_thumbs/<project_id>.webp`）；
3. 在 `examples/examples.json` 的 `projects` 数组中新增条目，设置：
   - `"style": "benchmark"`
   - `"root": "benchmarks"`
   - `"benchmarkCase": "pritzker_2026"`
   - `"benchmarkRoute": "default"` 或 `"quick"`
   - `"pptx"` 指向 `benchmarks/<project_id>/exports/<file>.pptx`
   - 在 `tags` 和描述中标明模型名称、推理档位与日期。
