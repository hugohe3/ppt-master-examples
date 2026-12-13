# qianli_jiangshan_scroll_2026 — 《千里江山图》青绿长卷展陈导赏

- **Pipeline**: PPT Master v6.11.0 **Default Generate**（完整 `design_spec.md` + `spec_lock.md` + 质量门控 + 双版本导出），采用官方 `narrative-keynote` Style 工作区（`templates/design_spec.style.narrative-keynote.md`），导出结构 `flat`
- **Canvas & Language**: PPT 16:9 (`1280×720`) · 14 页 · 100% 简体中文（`zh-CN`）
- **Factual Grounding**: 严格立足 `sources/qianli_jiangshan_research.md` 与 `sources/qianli_jiangshan_research.facts.json`（19 条已核实权威出处 `F001–F019`），零臆造参数
- **Authentic Museum Scans**: 完整保留 6 幅 Wikimedia Commons 公有领域故宫《千里江山图》真迹扫描（`scroll_start.jpg`、`scroll_section1.jpg`、`scroll_bridge.jpg`、`scroll_end.jpg`、`scroll_river1_faded.jpg`、`scroll_strip.jpg`，版权溯源见 `images/image_sources.json`），零 AI 伪造画作
- **Complementary Mineral Specimens**: 单张 Gemini NB3 原生透明母表切分出的 6 枚博物标本级透明切图（石青蓝铜矿、石绿孔雀石、赭石颜料碟、宋式毛笔、朱砂寿山石印、卷起绢卷；母表提示词见 `images/image_prompts.json`）
- **Native Objects & Motion**:
  - 2 张经 `svg_position_calculator.py` 0.0px 精度校验的原生图表（P10 九百年递藏阶段跨度横向条形图 `bar`；P11 2017 故宫午门特展 91 天全期真迹在展 46 天占比环形图 `doughnut`）
  - 2 张 `ppt-master.semantic-table.v2` 原生语义表格（P06 五遍设色矿物颜料工艺表；P14 权威文献与公版影像溯源总表）
  - 9 处原生 Office 预设形状（`halfFrame`、`leftArrow`、`rightArrow`、`leftBracket`、`rightBracket`）与 6 枚 `tabler-outline` 博物馆图标
  - 3 条主体 Morph 跨页动效弧线（P03→P04→P05 全卷定位导航带平滑左移；P07→P08 长桥细节焦窗放大推入；P12→P13 烟波江山与朱砂印章纪念碑式终局升华）+ 全套 14 页策展人演讲备注（`notes/total.md` + `notes/01..14_*.md`）

## 目录说明

- `design_spec.md` / `spec_lock.md` — 完整十段设计规范与执行锁
- `svg_output/` — 14 页手写源 SVG（原生 PPTX 导出唯一权威输入）
- `svg_final/` — 14 页内嵌图标与图像的自包含预览 SVG
- `images/` — 6 幅故宫公版真迹扫描 + 6 枚透明矿物/画具标本（总计约 3.3 MB）
- `icons/` — 6 枚 `tabler-outline` 项目本地同步图标
- `notes/` — 合并演讲稿 `total.md` 及 14 份逐页演讲稿
- `animations.json` — 经 `animation_config.py validate` 通过的转场、Morph 配对与逐页对象动效配置
- `exports/` — 双版本原生 PPTX 交付物：
  - `ppt169_qianli_jiangshan_scroll.pptx`（标准可编辑 DrawingML 形状版）
  - `ppt169_qianli_jiangshan_scroll_native_charts_tables.pptx`（原生可编辑 PowerPoint 图表与表格版）

## 重新校验与导出

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py projects/qianli_jiangshan_scroll_2026_ppt169_20261213 --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate projects/qianli_jiangshan_scroll_2026_ppt169_20261213
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/qianli_jiangshan_scroll_2026_ppt169_20261213 -o projects/qianli_jiangshan_scroll_2026_ppt169_20261213/exports/ppt169_qianli_jiangshan_scroll.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/qianli_jiangshan_scroll_2026_ppt169_20261213 --native-charts-and-tables -o projects/qianli_jiangshan_scroll_2026_ppt169_20261213/exports/ppt169_qianli_jiangshan_scroll_native_charts_tables.pptx
```
