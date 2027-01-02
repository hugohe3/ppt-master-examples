---
deck_id: china_telecom_2026_deck
kind: deck
category: brand
summary: 中国电信企业业绩发布会、战略复盘与政企数字化解决方案汇报模板；采用单母版七版式结构与纯净红蓝白品牌体系。
keywords: [中国电信, 政企方案, 业绩汇报, 云改数转智惠, 央企模板]
primary_color: "#C8102E"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
native_structure_mode: structured
page_count: 7
placeholders:
  05_data_split: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{CONTENT_AREA}}", "{{KEY_MESSAGE}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  06_two_column: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{LEFT_COLUMN}}", "{{RIGHT_COLUMN}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
---

# 中国电信 2026 — Design Specification

> **Installed from**: `/root/ppt-master-examples/examples/china_telecom_2026_template/` (explicit)

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 中国电信年度/中期经营业绩发布会、管理层战略解读、政企客户行业解决方案与项目评审汇报 |
| Intended audiences and outcomes | 面向投资者、集团管理层、政企大客户决策者与技术评审团队；清晰传达经营数据、技术架构与落地价值并支撑决策 |
| Delivery and reading assumptions | 兼顾高管现场汇报与会后传阅复核；页面信息层次克制清晰、数据与结论并重，无需口头补充即可独立理解核心判断 |
| Representative narrative/page roles | 覆盖封面、目录、章节过渡、通用正文、左图右结论数据分栏、双栏对比架构与收尾页共 7 套可复用原生版式 |

- 视觉基调为纯净白底 `#FFFFFF`、电信红 `#C8102E` 与电信深蓝 `#004C97` 双品牌主色、冰灰 `#F5F7FA` 辅助面板与精致细线分隔，摒弃厚重灰条与满屏粗框，体现央企科技领军者的权威与现代感。
- 全套模板采用单一共享母版 `China Telecom 2026`（承载白底与顶部蓝红双色品牌线）统筹全部 7 个版式，兼顾封面/章节/尾页的红色丝带品牌仪式感与正文页的 5G 页眉高信息密度承载力。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Primary Telecom Red | #C8102E | 顶部主品牌线、栏目红底胶囊、目录序号徽标、核心指标强调与分隔线 |
| Secondary Telecom Blue | #004C97 | 顶部左段品牌线、左栏标识线、科技/云网架构主色与图表主序列 |
| Pure White | #FFFFFF | 母版画布主底色与深色色块反白文字 |
| Soft Ice Gray | #F5F7FA | 品牌展示卡、数据分栏右侧结论区与轻底色信息承载面 |
| Hairline Border | #DCE3EC | 页眉/页脚分隔线、卡片细描边与双栏中轴细线 |
| Primary Ink | #0F172A | 封面标题、页面标题与关键数据文字 |
| Body Slate | #334155 | 正文说明、结论要点与表格文字 |
| Muted Meta | #64748B | 副标题、图注、数据来源与浅底页码 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Chinese title and body | `Arial, Microsoft YaHei, sans-serif` | 主标题、页面标题、目录项、章节名与正文内容（正文基线 16px） |
| Latin, numbers and folio | `Arial, sans-serif` | 英文品牌标语、大号水印序号、日期、数据指标与页码 |

## IV. Signature Design Elements

- **共享单母版顶线**：全部 7 套版式共享母版纯白底与顶部 5px 蓝红拼接品牌线（左 216px `#004C97` 接右段 `#C8102E`），一眼建立中国电信双色识别。
- **品牌仪式页体系（Cover / Section / Closing）**：左上角官方蓝色 `logo.png`、左侧 6px 电信红竖条与深蓝短线锚定主标题簇、右侧 `#F5F7FA` 圆角品牌卡片承载 `slogan_red.png` 红色书法口号与 `skyline_bg.png` 城市线稿、底部通栏铺陈 `footer_ribbon.png` 红色丝带。
- **5G 政企正文页眉体系（Agenda / Content / Data Split / Two Column）**：顶部 83px 浅冰灰页眉区配右侧 `header_brand.png`（中国电信 | 5G）、左侧 156×40px 电信红圆角栏目胶囊与宽幅左对齐页面标题区（778px 宽，消除标题异常折行），下方 1px `#DCE3EC` 通栏细线配红段短底线；底部统一 1px 页脚分隔线、左侧来源占位与右侧页码占位。
- **分栏与双栏无重框语法**：`05_data_split` 左侧保留纯白开放图表/表格区、右侧采用 `#F5F7FA` 结论面板配 4px 红色竖条；`06_two_column` 以左蓝 `#004C97` / 右红 `#C8102E` 顶部 3px 细色条加居中 1px 竖向细线划分双栏，通透利落。
- **对齐规则**：全部文本占位默认左上角左对齐；仅页码右对齐、目录数字徽标及品牌卡片图形居中。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | China Telecom 2026 | cover | Cover | 左标题竖条簇、右品牌口号城市卡、底部红色丝带 | 标题、副标题、汇报单位、日期 |
| `02_toc.svg` | China Telecom 2026 | agenda | Agenda | 5G 页眉、左品牌导览卡、右四项红色序号目录 | 页面标题、四组目录标题与说明、页码 |
| `03_chapter.svg` | China Telecom 2026 | section | Section Header | 大号浅红水印序号、清晰章节标题、右品牌卡、底部丝带 | 章节序号、章节标题、章节说明、页码 |
| `04_content.svg` | China Telecom 2026 | content | Title and Content | 5G 页眉、红底栏目胶囊、大面积纯白开放主体区 | 栏目名、页面标题、主体内容对象、来源、页码 |
| `05_data_split.svg` | China Telecom 2026 | data_split | Data Split | 5G 页眉、左 62% 开放数据展示区、右 38% 冰灰高管结论区 | 栏目名、页面标题、左侧数据对象、右侧结论对象、来源、页码 |
| `06_two_column.svg` | China Telecom 2026 | two_column | Two Column | 5G 页眉、蓝/红双色顶条与中轴细线对称双栏 | 栏目名、页面标题、左栏对象、右栏对象、来源、页码 |
| `07_ending.svg` | China Telecom 2026 | closing | Closing | 左致谢与联络区、右品牌口号城市卡、底部红色丝带 | 结束标题、副标题、联系信息、页码 |

## VI. Assets

| File | Intended usage |
| --- | --- |
| `logo.png` | 封面、章节页与尾页左上角官方蓝色中国电信标志 |
| `header_brand.png` | 目录、正文、数据分栏与双栏页右上角“中国电信 \| 5G”横向标志 |
| `footer_ribbon.png` | 封面、章节页与尾页底部红色丝带视觉底纹 |
| `slogan_red.png` | 封面、目录、章节页与尾页品牌卡片红色书法口号 |
| `skyline_bg.png` | 封面、目录、章节页与尾页品牌卡片科技城市线稿 |

## VII. Placeholder Overrides

- `05_data_split` 使用 `{{SECTION_NAME}}`、`{{PAGE_TITLE}}`、`{{CONTENT_AREA}}`、`{{KEY_MESSAGE}}`、`{{SOURCE}}`、`{{PAGE_NUM}}`，分别对应栏目、标题、左侧图表/数据区、右侧高管结论区、来源与页码。
- `06_two_column` 使用 `{{SECTION_NAME}}`、`{{PAGE_TITLE}}`、`{{LEFT_COLUMN}}`、`{{RIGHT_COLUMN}}`、`{{SOURCE}}`、`{{PAGE_NUM}}`，分别对应栏目、标题、左栏对比/架构区、右栏对比/架构区、来源与页码。
