<!-- ppt-master-schema: design-spec/v1 -->
# uv：一个 Rust 二进制，终结 Python 工具碎片化 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | uv：一个 Rust 二进制，终结 Python 工具碎片化 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | Python 开发者与工程团队 |
| Communication Intent | 面向开发者发布 uv 0.12.10，以 Astral Keynote 技术气质阐释单个 Rust 二进制终结 Python 工具碎片化的架构原理、工作流命令、官方基准实测与生产稳定边界 |
| Desired Audience Outcome | 理解 uv 7→1 架构与 0.12 稳定/Preview 边界，会后可据此核验官方口径并立即在存量项目中零锁定试用 |
| Core Message / Ask / Action | 一个 Rust 二进制，终结 Python 工具碎片化；先换一条命令，再谈换一套流程 |
| Delivery Context | 现场开发者技术发布主题演讲（Astral Keynote 技术气质） |
| Artifact Afterlife | 会后作为工程文档与官方来源核验参考 |
| Reading Mode | unrestricted |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖 source_39_uv_launch.md 七大板块（7→1 核心定位、三裂缝与四大 Rust 支柱、4 条项目命令与官网逐字终端实录、PEP 723/uvx/Managed Python/pip 对照、Astral 官方 Trio 热缓存与 venv 基准及冷缓存/sdist/OS 边界、6 大模块 38 条子命令与 0.12.0–0.12.10 稳定/Preview 边界、独立安装与三步渐进落地）；全卷所有性能倍率严格标注 Astral（hyperfine）macOS Python 3.12.4 官方实测条件与未做本机复测声明，官方终端输出逐字引用并注明未公布机型条件 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## Forbidden

- No raster or AI-generated images — pure native charts, tables, diagrams, code/terminal typography, preset geometry, and vector icons only (user)
- Never omit Astral (hyperfine, macOS, Python 3.12.4) source attribution and unverified-locally disclaimer on performance benchmarks (user)
