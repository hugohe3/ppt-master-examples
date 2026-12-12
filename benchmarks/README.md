# Model Benchmarks（多模型评测对比）

本目录专门用于存放不同 AI 模型在 **PPT Master** 下同题生成的评测对比 PPT，并在在线示例站的 **「模型评测 / Model Benchmarks」** 分类中集中展示。

## 基准题与标准提示词（`pritzker_2026`）

- **统一源文章**：[2026“普利兹克奖大师季”：8座新作，8种深耕](https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw)
- **评测原则**：同一篇实景建筑长图文、同一句无样式剧透提示词、全程零人工确认与干预，直接比拼不同模型在抓源提炼、真实摄影素材利用、版式多样性、视觉层级、质检自愈与原生 PPTX 导出上的真实差距。

### 1. Default 完整赛道（[`prompt_default.txt`](./prompt_default.txt)）

```text
根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 生成一份 PPT。请走完整流程，所有确认环节全权委托你按推荐方案自行决定，不要启动确认页面也不要中途停下来等我确认，直接完成并导出最终 PPTX。
```

> 通过 PPT Master 官方 `explicit delegation`（显式委托）机制跳过确认弹窗，但完整保留 Strategist 三方案构思、`design_spec.md`、`spec_lock.md`、SVG 质检与导出工艺。

### 2. Quick 直出赛道（[`prompt_quick.txt`](./prompt_quick.txt)）

```text
根据 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 快速生成一份 PPT，直接导出最终 PPTX。
```

> 命中 `quick-generate` 无交互直出运行时，纯测单线快速生成与无锁质检质量。

## 当前收录样本

| 目录 | 赛道 | 模型 / 运行时 | 页数 | 日期 |
|---|---|---|---|---|
| `ppt169_pritzker_2026_masters` | `default` | Antigravity (Gemini 4 Neon XHigh) | 15 | 2026-12-10 |
| `ppt169_pritzker_2026_quick` | `quick` | Quick Generate | 13 | 2026-08-28 |

## 新增模型评测入库方式

1. 在全新干净会话中发送 `prompt_default.txt` 或 `prompt_quick.txt`，全程零人工干预跑完；
2. 将最终项目目录放入 `benchmarks/<project_id>/`（并把封面缩略图放到 `benchmarks/_thumbs/<project_id>.webp`，清理 `validation/`、`backup/` 等临时目录）；
3. 在 `examples/examples.json` 的 `projects` 数组中新增条目，设置：
   - `"style": "benchmark"`
   - `"root": "benchmarks"`
   - `"benchmarkCase": "pritzker_2026"`
   - `"benchmarkRoute": "default"` 或 `"quick"`
   - `"pptx"` 指向 `benchmarks/<project_id>/exports/<file>.pptx`
   - 在 `tags` 和描述中标明模型名称、推理档位与 `ppt-master` 版本。
