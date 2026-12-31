# Model Benchmarks（多模型评测对比）

[在线画廊](https://hugohe3.github.io/ppt-master-examples/)共 **90 套、1,251 页**。[多模型评测](https://hugohe3.github.io/ppt-master-examples/?filter=benchmark)收录普利兹克建筑美学同题作品 **14 套、234 页**，其中 **11 个活跃模型**（共 **190 页**，含 12 月 31 日在 **PPT Master v8.4.1** 下新增的 Claude Opus 5.5 与更新的 Gemini 4 Helium、12 月 30 日在 **v8.4.0** 下更新的 Gemini 4 Neon，及 12 月 27 日在 **v8.3.0** 下重跑的 8 个模型）均使用同一句零引导极简提示词，另保留 1 套 v7.3.0 历史模型样本与 2 套早期对照样本。

## 基准题与统一提示词（`pritzker_2026`）

- **统一源文章**：[2026“普利兹克奖大师季”：8座新作，8种深耕](https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw)
- **评测原则**：全部活跃模型在全新干净会话中收到**同一句零引导极简提示词**（不指定页数、风格、配色、版式、构图工具或讲稿/动效细节），默认进入 Quick Mode 自主完成策划、构图召回、讲稿、动画、预览自查与导出，直接反映真实开箱默认体验。

### 标准极简提示词（[`prompt_default.txt`](./prompt_default.txt)）

```text
请根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 制作一份中文 PPT。
```

> 自 v8.3.0 起，Quick Mode 即为默认主线，不再区分“完整提示词”与“快速提示词”两套脚本；本批 9 套新稿均基于同一篇预先转换的原文与配图（`--copy` 只读导入）独立生成。历史对照作品在 `examples.json` 中保留原提示词记录。

## 有运行记录的 12 套作品

11 个活跃模型均在默认 Quick Mode 下使用同一句零引导极简提示词自主跑完并一次通过交付校验：2026 年 12 月 31 日在 **PPT Master v8.4.1**（`d30c0e26`）下新增 **Claude Opus 5.5 (High)**（含 1 张原生 Excel 图表、1 张原生合并单元格表、AI 双档底面与 3 枚手绘水彩建筑徽章）并更新 **Gemini 4 Helium (XHigh)**（首次含 2 张原生 Excel 图表、8 枚透明 AI 手绘建筑徽记）；2026 年 12 月 30 日在 **PPT Master v8.4.0**（`837ebe1c`）下更新 **Gemini 4 Neon (XHigh)**；其余 8 个模型保留 12 月 27 日的 **v8.3.0**（`abdb748e`）基线；`GPT-6.2-Sol` 保留 12 月 18 日的 v7.3.0 历史记录。

| 模型（档位） | 运行时 | 版本 | 模式 | 页数 | 用时 | 积分 | 原生图表 | 原生表格 | 非矩形形状 | Morph 页 | 媒体图 |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [Claude Opus 5.5 (High)](./ppt169_pritzker_2026_claude_opus55/) | Antigravity CLI | v8.4.1 | Quick | 16 | 30m01s | — | 1 | 1 | 28 | 2 | 29 |
| [Gemini 4 Helium (XHigh)](./ppt169_pritzker_2026_gemini4_helium/) | Antigravity | v8.4.1 | Quick | 17 | 9m47s\* | — | 2 | 1 | 5 | 2 | 36 |
| [Gemini 4 Neon (XHigh)](./ppt169_pritzker_2026_gemini4_neon/) | Antigravity | v8.4.0 | Quick | 16 | 16m28s | — | 0 | 1 | 21 | 3 | 26 |
| [GPT-6.3-Astra (ultra+fast)](./ppt169_pritzker_2026_gpt63_astra/) | Codex CLI | v8.3.0 | Quick | 17 | 12m51s | — | 0 | 0 | 10 | 3 | 27 |
| [Kimi-K3.1-Pro](./ppt169_pritzker_2026_kimi_k31_pro/) | Qoder CLI | v8.3.0 | Quick | 15 | 16m52s | — | 0 | 0 | 0 | 0 | 21 |
| [Claude Sonnet 5.5 (High)](./ppt169_pritzker_2026_claude_sonnet55/) | Antigravity CLI | v8.3.0 | Quick | 22 | 17m54s | — | 0 | 0 | 15 | 0 | 48 |
| [GLM-5.4](./ppt169_pritzker_2026_glm54/) | Qoder CLI | v8.3.0 | Quick | 15 | 33m07s | — | 0 | 0 | 82 | 0 | 18 |
| [MiniMax-M4](./ppt169_pritzker_2026_minimax_m4/) | Qoder CLI | v8.3.0 | Quick | 24 | 40m35s | — | 0 | 0 | 1 | 0 | 40 |
| [Qwen4-Max](./ppt169_pritzker_2026_qwen4_max/) | Qoder CLI | v8.3.0 | Quick | 12 | 28m43s | — | 0 | 0 | 48 | 1 | 36 |
| [Kimi-K3.2-Flash](./ppt169_pritzker_2026_kimi_k32_flash/) | Qoder CLI | v8.3.0 | Quick | 15 | 18m05s | — | 0 | 1 | 17 | 0 | 36 |
| [DeepSeek-Flash](./ppt169_pritzker_2026_deepseek_flash/) | Qoder CLI | v8.3.0 | Quick | 21 | 23m56s | — | 0 | 0 | 12 | 0 | 26 |
| [GPT-6.2-Sol (max)](./ppt169_pritzker_2026_gpt62_sol/) | Codex CLI | v7.3.0 | Default | 14 | 24m33s | — | 0 | 1 | 17 | 1 | 26 |

\*`Gemini 4 Helium (XHigh)` 用时为完成环境依赖安装与代理确认后的活跃生成时长（含等待用户确认的总耗时为 `29m00s`），全程无内容、配色或版式干预。积分列仅在运行时提供独立积分回执时填写，其余标「—」（12 月 27 日批次 Qoder CLI 未开 `-o stream-json`，未采集到独立积分回执）。图表按嵌入 Excel 工作簿的原生图表统计，表格按 PowerPoint 原生表格统计，形状按非矩形预设形状统计，Morph 按转场页数统计，媒体图按 PPTX 中嵌入的图片文件计数。

入库时对图片与 PPTX 媒体执行无损结构的有损体积压缩（长边 ≤1600px、JPEG Q82），同步 `svg_output/` 相对路径并生成自包含 `svg_final/`，经 `pptx_delivery_check.py` 逐套验证 0 阻断；所有正文、版式、动画与讲稿保持模型原稿。

## 历史对照作品（2 套）

| 目录 | 赛道 | 模型 / 运行时 | 页数 | 日期 |
|---|---|---|---|---|
| `ppt169_pritzker_2026_masters` | `legacy_default` | Antigravity (Gemini 4 Neon XHigh · Guided) | 15 | 2026-12-10 |
| `ppt169_pritzker_2026_quick` | `legacy_quick` | Quick Generate | 15 | 2026-12-25 |

## 评测项目轻量化入库规范

为避免多模型反复存储相同的原始图文导致仓库和 GitHub Pages 体积膨胀，入库 `benchmarks/<project_id>/` 时遵循以下精简规则：

- **必留目录**：
  - `svg_final/` — 在线画廊渲染用的自包含页面（图片已压缩内嵌）；
  - `exports/` — 压缩校验后的可编辑 `.pptx`（供下载核验）；
  - `benchmarks/_thumbs/<project_id>.webp` — 首页封面缩略图（640×360）；
- **本轮随附的创作材料**：
  - `README.md`、`animations.json`、`notes/`、`svg_output/` 与 `analysis/image_analysis.csv`（如有）。常规模式同时保留 `design_spec.md` 和 `spec_lock.md`，快速模式不补造规划文件。
  - `images/` 仅保留源 SVG 实际引用的压缩图片与来源记录，`icons/` 按实际使用随附。
- **无需入库（禁止重复存储大文件）**：
  - `sources/`（所有模型共享同一源链接，已在本文与 `examples.json` 的 `sourceUrl` 登记）；
  - 预览 PNG、PDF、历史导出、运行日志及 `validation/`、`backup/`、`.preview/` 等临时工作目录。

## 新增模型评测入库步骤

1. 在全新干净会话中发送 [`prompt_default.txt`](./prompt_default.txt)（若使用 Qoder CLI，加 `-o stream-json` 采集 `total_credits`），全程零人工干预跑完；
2. 按上方清单将成品复制到 `benchmarks/<project_id>/`，压缩图片并同步 `svg_output/` 相对路径、运行 `finalize_svg.py` 生成 `svg_final/`、压缩并校验 `exports/<project_id>.pptx`，同时生成 640×360 封面放到 `benchmarks/_thumbs/<project_id>.webp`；
3. 在 `examples/examples.json` 的 `projects` 数组中更新或新增条目（`"style": "benchmark"`、`"root": "benchmarks"`、`"benchmarkCase": "pritzker_2026"`、`"benchmarkRoute": "default"`），填写准确 `benchmarkMeta`、`slides` 与 UTC `updatedAt`，并按 `updatedAt` 倒序重排与刷新 `stats`。
