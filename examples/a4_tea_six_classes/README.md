# 中国茶六大类 · 一张纸讲清楚（A4 典藏印刷速查手账）

基于 PPT Master v6.11.0 **Default Generate** 完整流程制作的 10 页 A4 竖版（`1240×1754`）新中式水墨茶谱手账。全册严格依据国家标准 `GB/T 30766-2014《茶叶分类》` 与 36 条公开事实出处（`sources/tea_six_classes_research.md` / `.facts.json`，`F001–F036`）编纂，不编造缺失的发酵百分数与审评术语，并透明并列呈现资料中的两说冲泡水温冲突。

## 成品交付

- **标准原生 DrawingML 导出**：`exports/a4_tea_six_classes.pptx`（5.4 MB，全矢量形状 + 透明水墨插画 + 10 页讲稿 + Morph 动画）
- **原生图表与表格替换版**：`exports/a4_tea_six_classes_native_charts_tables.pptx`（5.4 MB，含 2 个可编辑 PowerPoint 原生图表与 1 个原生语义对照表）
- **自包含 SVG 预览**：`svg_final/01_cover.svg` – `10_brewing_sources.svg`

## 视觉与载体亮点

- **新中式水墨茶谱视觉体系**：暖宣纸底色（`#FAF8F3` / `#F2EEE5`）、深松烟墨（`#1F2421`）与六类专属茶汤语意色（绿茶嫩碧 `#3D6B4F` · 白茶杏清 `#8A7956` · 黄茶明黄 `#B28218` · 青茶金橙 `#B85D1F` · 红茶琥珀红 `#A8442C` · 黑茶陈褐红 `#5C3828`）。
- **跨页连续 Morph 发酵光谱轴**：顶部六阶发酵定位条（`tea-spectrum-axis`）与茶类指示箭头（`tea-spectrum-pointer`）从 P02 总览平滑过渡至 P03–P08 六类单页，逐页点亮当前茶类。
- **水墨淡彩专属插画**：通过 `image_gen.py --manifest`（Gemini `gemini-nano-banana-3`）生成全出血宣纸茶山封面与 2×3 原生透明茶枝茶器母表，并经 `slice_images.py --trim --alpha --strict-alpha` 裁切为 6 枚透明单页插画。
- **原生图表、语义表与预设几何**：
  - P02 原生分组柱状图（六大茶类常规冲泡建议水温上下限，0.0 px 坐标校准）
  - P09 原生语义对照矩阵（`ppt-master.semantic-table.v2`，6 大茶类 × 7 维速查）
  - P10 原生折线图（碧螺春、新白茶、武夷岩茶工夫第 1–4 泡出汤递进曲线，0.0 px 坐标校准）
  - 89 个 Office 原生预设形状（燕尾工艺流、括号对照、切角印章铭牌）与 50 处 `tabler-outline` 细线图标
- **全简体中文茶席讲稿**：`notes/total.md` 与 `notes/01_cover.md`–`10_brewing_sources.md`。

## 目录结构

- `sources/` — 核查事实文档与 JSON 出处库（`F001–F036`）
- `design_spec.md` / `spec_lock.md` — 完整 I–X 设计规范与执行锁
- `images/` — 封面水墨底图、6 枚透明切片插画及生成提示词清单
- `icons/tabler-outline/` — 16 枚精选细线图标库
- `svg_output/` / `svg_final/` — 10 页源 SVG 与自包含预览 SVG
- `notes/` — 汇总讲稿与 10 份分镜讲稿
- `animations.json` — Morph 跨页连续与克制入场动画配置
- `exports/` / `validation/` — 两份原生 PPTX 成品及质量/导出后检报告
