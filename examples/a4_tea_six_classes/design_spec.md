<!-- ppt-master-schema: design-spec/v1 -->
# 中国茶六大类速查手账 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 中国茶六大类速查手账 |
| Canvas Format | A4 Print (1240×1754) |
| Outline Mode | unrestricted |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 茶饮爱好者、新茶友、茶席讲者及需单页打印/近距速查的读者 |
| Communication Intent | 依据国家标准与博物馆科普框架，系统梳理中国六大茶类的加工工艺分野、汤色外观、冲泡参数与选购避坑，形成可打印速查的新中式东方茶谱手账 |
| Desired Audience Outcome | 能按发酵光谱准确识别六大茶类，借助图表与速查表科学控温控时冲泡，避开常见选购误区，并清晰辨识公开资料中的两说冲突与未载明边界 |
| Core Message / Ask / Action | 决定一杯茶归属的不是茶树品种，而是加工工艺与发酵路径；依原料老嫩与器具差异控温出汤，坚守事实边界不臆测 |
| Reading Mode | unrestricted |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user explicit |
| Custom Animations | enabled — user explicit |
| Narration Audio | disabled — default |
| Required Coverage | 完整涵盖六大茶类（绿、白、黄、青/乌龙、红、黑）核心工序、代表名茶、汤色/外观、冲泡水温与出汤节奏及选购避坑；诚实保留所有未载明项（仅青茶有 8%–85% 氧化区间、白茶/青茶整类通用汤色及黑茶“红浓”未载明）与三处公开资料水温/时长两说冲突；包含原生图表（六大茶类常规水温上下限对照、第 1–4 泡工夫出汤递增曲线）与 6×7 全景速查语义表格，全部出处以规范公开机构/文献名称标注并融入全部 7 张预置水墨茶图 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | A4 Print |
| viewBox | `0 0 1240 1754` |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_tea_ink_bg.jpg | 暖宣纸底新中式水墨淡彩茶花嫩枝与远山梯田茶园竖幅主图 | adaptive | user | Existing |
| slice_01_green_tea.png | 嫩绿茶芽与玻璃杯清绿茶汤水墨淡彩透明切片 | no-crop | user | Existing |
| slice_02_white_tea.png | 银毫芽针与素青盖碗水墨淡彩透明切片 | no-crop | user | Existing |
| slice_03_yellow_tea.png | 玻璃杯立芽金黄茶汤水墨淡彩透明切片 | no-crop | user | Existing |
| slice_04_oolong_tea.png | 紧结乌龙干茶、朱泥小壶与金橙茶汤水墨淡彩透明切片 | no-crop | user | Existing |
| slice_05_black_tea.png | 细紧红茶条索与青花白瓷红艳茶汤水墨淡彩透明切片 | no-crop | user | Existing |
| slice_06_dark_tea.png | 熟普茶砖角、散茶与紫砂壶深褐茶汤水墨淡彩透明切片 | no-crop | user | Existing |

## Forbidden

- No AI-generated images; use only the 7 pre-supplied images (user)
- Never display internal fact IDs (F001-F036) or internal filenames (*.facts.json) anywhere on slides, captions, tables, or closing credits (user)
- Never fabricate unrecorded oxidation percentages or unrecorded liquor color terms (e.g., white/oolong general liquor color or dark tea "红浓"); keep all NO DATA boundaries explicit (user)
- Avoid cluttered small boxes on the cover and prohibit low-contrast light text on light paper backgrounds (user)
