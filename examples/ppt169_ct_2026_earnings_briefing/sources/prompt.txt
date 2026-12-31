# Scenario: Create Template -> Structured Business Deck A (v8.4.1+ Quick Mode)

Prompt:
使用刚基于中国电信官方视觉素材制作的 7 版式可复用企业母版（china_telecom_2026_deck），实时联网调研中国电信 2025 全年业绩与 2026 Q1/H1/Q3 最新公开财报及「云改数转智惠」战略进展，以 structured 原生母版/版式绑定模式生成一份投资者与战略发展汇报 PPT（纯 fade 切页、无页内动画）。

CLI:
python3 skills/ppt-master/scripts/project_manager.py init ct_2026_earnings_briefing --format ppt169 --quick-generate
python3 skills/ppt-master/scripts/project_manager.py quick-verify <project_path> --native-charts-and-tables --with-notes -t fade -a none --image-sizing display --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <project_path> --publish-draft
