<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 中文 Python 开发者、基础架构工程师与技术负责人
- objective: 说明 uv 单一 Rust 静态二进制如何收编 7 件传统 Python 工具并贯通项目/脚本/工具/解释器生命周期，用 Astral 官方 macOS 基准实测与 0.12.x 稳定/Preview 边界建立可核验的工程可信度，推动听众今日在现有项目中执行 uv venv 与 uv pip install
- core_message: uv 0.12.10 以单一零依赖 Rust 静态二进制整合 pip/pip-tools/pipx/poetry/pyenv/twine/virtualenv，提供跨平台 uv.lock 与 10–100× 级提速（Astral macOS 实测），支持零锁定渐进式迁移
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: showcase
- mode_behavior: 采用开发者主题发布会的强揭示节奏：以 4 页暗场锚点锁定核心主张与性能峰值，穿插 8 页浅色工程规范与实测图表页展开架构、实时终端、交互映射与生产边界，先呈现真实证据与机制再收束零风险行动口径。

## visual_style
- visual_style: custom
- visual_style_references: dark-tech, data-journalism
- visual_style_behavior: 深浅双极工程美学：暗场锚点页采用深邃星际靛黑（#0D0A1A）、精密工程微网格与电光紫/赛博青发光几何容器；浅色展开页采用超净研发工作室底面（#F5F7FB）、纯白卡片、1px 发丝规则、出版级原生数据图表、语义表格与高对比等宽终端控制台；薄荷绿专司性能胜出与已稳定状态，锈迹琥珀专司旧工具裂缝与 Preview 边界。

## colors
- background: #F5F7FB
- secondary_bg: #FFFFFF
- dark_bg: #0D0A1A
- dark_surface: #17122E
- primary: #7C3AED
- primary_bright: #9D5CFF
- accent: #06B6D4
- secondary_accent: #10B981
- warning: #F59E0B
- body_text: #111827
- secondary_text: #4B5563
- dark_text: #F3F4F6
- dark_muted: #A5A3C2
- divider: #CBD5E1
- dark_divider: #2E2554
- grid: #E2E8F0

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: Microsoft YaHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: Microsoft YaHei, Arial, sans-serif
- subtitle_family: Microsoft YaHei, Arial, sans-serif
- lead_family: Microsoft YaHei, Arial, sans-serif
- data_family: Consolas, monospace
- code_family: Consolas, monospace
- annotation_family: Microsoft YaHei, Arial, sans-serif
- footnote_family: Microsoft YaHei, Arial, sans-serif
- display: 56
- data: 48
- title: 36
- subtitle: 26
- lead: 24
- body: 22
- code: 16
- annotation: 16
- footnote: 14

## icons
- library: phosphor-duotone
- inventory: phosphor-duotone/terminal-window, phosphor-duotone/terminal, phosphor-duotone/package, phosphor-duotone/lightning, phosphor-duotone/lock-key, phosphor-duotone/rocket-launch, phosphor-duotone/file-py, phosphor-duotone/wrench, phosphor-duotone/cube, phosphor-duotone/stack, phosphor-duotone/gauge, phosphor-duotone/shield-check, phosphor-duotone/flask, phosphor-duotone/warning, phosphor-duotone/arrows-merge, phosphor-duotone/link-simple-break, phosphor-duotone/cursor-click, phosphor-duotone/download-simple, phosphor-duotone/hard-drives, phosphor-duotone/globe, phosphor-duotone/check-circle, phosphor-duotone/cpu, phosphor-duotone/folder-open, phosphor-duotone/arrow-right, phosphor-duotone/clock-countdown, phosphor-duotone/book-open, simple-icons/rust, simple-icons/python, simple-icons/astral, simple-icons/pypi, simple-icons/github, simple-icons/apple, simple-icons/linux, simple-icons/windows, simple-icons/poetry, simple-icons/homebrew

## page_rhythm
- P01: anchor
- P02: dense
- P03: anchor
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: anchor
- P09: dense
- P10: dense
- P11: dense
- P12: anchor

## page_visualizations
- P07: table/comparison_matrix
- P08: chart/horizontal_bar_chart
- P09: chart/column_chart
- P10: chart/horizontal_bar_chart
- P11: table/feature_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- NO Cambria (user)
- Zero AI image generation (user)
