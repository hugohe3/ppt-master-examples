# Scenario: Create Template -> Structured Business Deck B (Same Reusable Master, v8.4.1+)

Prompt:
复用同一套中国电信 7 版式企业母版（china_telecom_2026_deck），联网核实天翼云「息壤」智算平台（118.8 EFLOPS、Triless 三无关架构、星辰 TokenHub）与中电信量子（QKD+PQC 40+ 城市量子安全基础设施）公开资料，以 structured 模式生成一份面向政企大客户的智算与量子安全解决方案汇报 PPT。

CLI:
python3 skills/ppt-master/scripts/project_manager.py init ct_xirang_ai_cloud_solution --format ppt169 --quick-generate
python3 skills/ppt-master/scripts/project_manager.py quick-verify <project_path> --native-charts-and-tables --with-notes -t fade -a none --image-sizing display --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <project_path> --publish-draft
