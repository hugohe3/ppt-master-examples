# Model Benchmarks（多模型评测对比）

[在线画廊](https://hugohe3.github.io/ppt-master-examples/)共 **86 套、1,180 页**。[多模型评测](https://hugohe3.github.io/ppt-master-examples/?filter=benchmark)收录普利兹克建筑美学同题作品 **11 套、206 页**。完整提示词对应 10 套、193 页，快速提示词对应 1 套、13 页。

## 基准题与标准提示词（`pritzker_2026`）

- **统一源文章**：[2026“普利兹克奖大师季”：8座新作，8种深耕](https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw)
- **评测原则**：统一场景定位与高标准交付要求（善用原文实景图、配齐讲稿与克制动效、零中途人工确认），但**不预设页数、不暗示配色与具体版式、不泄露内部术语**，把所有模型拉齐到同一条高标准起跑线上比拼真实策划、视觉审美与工程自愈能力。

### 1. Default 完整赛道（[`prompt_default.txt`](./prompt_default.txt)）

```text
请根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 制作一份用于建筑美学专题分享、并适合会后留存查阅的高水准 PPT。请充分提炼原文内容并善用原文实景图片，配齐演讲稿与克制的动画过渡，走完整流程；所有确认环节全权委托你自行决定，不要启动确认页面也不要中途停下来等我确认，直接完成并导出最终 PPTX。
```

> 这里的 `default` 记录所用提示词。v7.3.0 的 Default 作品保留设计规范和执行锁。v8.1.0 开发版允许模型依照任务选择快速或常规模式，实际模式另记在 `benchmarkMeta.mode`。两份新稿均使用同一链接预先转换的原文和配图。

### 2. Quick 直出赛道（[`prompt_quick.txt`](./prompt_quick.txt)）

```text
请根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 快速制作一份用于建筑美学专题分享的高水准 PPT，善用原文实景图片并配齐演讲稿与过渡动画，直接导出最终 PPTX。
```

> 命中 `quick-generate` 无交互直出运行时，测单线快速生成与无锁质检质量。

## 有运行记录的 9 套作品

2026 年 12 月 24 日新增 Kimi-K3.2-Flash，并更新 MiniMax-M4。两份成品均由 Qoder 独立生成，没有指定大纲或人工改写内容。Kimi 使用 CLI 默认推理档位。MiniMax 在原会话中断后恢复，用时按两段运行时间相加，积分取最终回执。另七套保留 12 月 18 日的记录。

| 模型（档位） | 运行时 | 版本 | 模式 | 页数 | 用时 | 积分 | 原生图表 | 原生表格 | 非矩形形状 | Morph 页 | 媒体图 |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [Kimi-K3.2-Flash (default)](./ppt169_pritzker_2026_kimi_k32_flash/) | Qoder CLI | v8.1.0-dev | Quick | 23 | 20m27s | 18.81 | 0 | 1 | 0 | 0 | 25 |
| [MiniMax-M4 (max)](./ppt169_pritzker_2026_minimax_m4/) | Qoder CLI | v8.1.0-dev | Guided | 26 | 42m28s | 209.88 | 0 | 1 | 6 | 0 | 24 |
| [Claude Sonnet 5.5 (high)](./ppt169_pritzker_2026_claude_sonnet55/) | Antigravity CLI | v7.3.0 | Default | 21 | 28m34s | — | 2 | 0 | 70 | 1 | 64 |
| [GPT-6.3-Astra (max)](./ppt169_pritzker_2026_gpt63_astra/) | Codex CLI | v7.3.0 | Default | 16 | 22m13s | — | 0 | 1 | 7 | 2 | 26 |
| [GPT-6.2-Sol (max)](./ppt169_pritzker_2026_gpt62_sol/) | Codex CLI | v7.3.0 | Default | 14 | 24m33s | — | 0 | 1 | 17 | 1 | 26 |
| [DeepSeek-Flash (max)](./ppt169_pritzker_2026_deepseek_flash/) | Qoder CLI | v7.3.0 | Default | 24 | 22m41s | 58.67 | 0 | 1 | 11 | 0 | 25 |
| [Kimi-K3.1-Pro (max)](./ppt169_pritzker_2026_kimi_k31_pro/) | Qoder CLI | v7.3.0 | Default | 20 | 55m34s | 514.14 | 0 | 1 | 45 | 3 | 55 |
| [Qwen4-Max (xhigh)](./ppt169_pritzker_2026_qwen4_max/) | Qoder CLI | v7.3.0 | Default | 13 | 31m29s | 150.42 | 0 | 1 | 0 | 0 | 25 |
| [GLM-5.4 (max)](./ppt169_pritzker_2026_glm54/) | Qoder CLI | v7.3.0 | Default | 21 | 46m49s | 971.16 | 0 | 0 | 0 | 0 | 24 |

积分取 Qoder 回执并保留两位小数，其他运行时用「—」表示。12 月 18 日的记录来自高峰时段。12 月 24 日的记录仅列实付积分，未推断计费档位。图表按嵌入 Excel 工作簿的原生图表统计，表格按 PowerPoint 原生表格统计，形状按非矩形预设形状统计。Morph 按转场页数统计，图片按 PPTX 中的媒体图片文件计数。

入库时压缩图片、同步相对路径并重导出。Kimi 第 20 页由原脚本重新生成，统一了日期列的正文对齐。MiniMax 的打包清单排除了未使用的照片，按清单重新编译执行锁。各页正文和讲稿保留原稿。

## 已有的 2 套对照作品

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
- **本轮随附的创作材料**：
  - `README.md`、`animations.json`、`notes/`、`svg_output/` 与 `analysis/image_analysis.csv`。常规模式同时保留 `design_spec.md` 和 `spec_lock.md`，快速模式不补造规划文件。
  - `images/` 保留源 SVG 引用的压缩图片、衍生图所需底图与来源记录，`icons/` 按设计规格随附。在线预览使用自包含的 `svg_final/`，旧样本维持原有目录结构。
- **无需入库（禁止重复存储大文件）**：
  - `sources/`（所有模型共享同一源链接，已在本文与 `examples.json` 的 `sourceUrl` 登记）；
  - 预览 PNG、PDF、历史导出、运行日志及 `validation/`、`backup/`、`.preview/` 等临时工作目录。

## 新增模型评测入库步骤

1. 在全新干净会话中发送 `prompt_default.txt` 或 `prompt_quick.txt`，全程零人工干预跑完；
2. 按上方清单将成品复制到 `benchmarks/<project_id>/`，检查源 SVG 图片相对路径，并将 640×360 封面放到 `benchmarks/_thumbs/<project_id>.webp`。
3. 在 `examples/examples.json` 的 `projects` 数组中新增条目，设置：
   - `"style": "benchmark"`
   - `"root": "benchmarks"`
   - `"benchmarkCase": "pritzker_2026"`
   - `"benchmarkRoute": "default"` 或 `"quick"`
   - 单版导出用 `pptx` 指向 `benchmarks/<project_id>/exports/<project_id>.pptx`。若另有独立的原生图表表格版，用 `pptxNative` 指向 `<project_id>_native_charts_tables.pptx`。
   - 标题与中英文简介写明模型、推理档位与视觉特点，`benchmarkMeta` 记录运行时、版本、耗时、积分及成品对象统计。按最终 SVG 页序填写 `slides`，同步更新 `generatedAt`、索引日期与全站统计。
