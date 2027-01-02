# Scenario: High School Mathematics Open Class & Lesson Plan Integration (v8.4.1+ Guided Mode)

Prompt:
请按 Guided Mode（完整两阶段约束确认 + 10 节 design_spec.md + compile-lock 生成 spec_lock.md）为我这份高二数学公开课教案（sources/hs_math_derivative_lesson_plan.md，人教 A 版选择性必修第二册《5.1.2 导数的概念及其几何意义》，45 分钟市级示范课）制作一套教室大屏可直接使用的公开课课件与完整授课逐字稿：完整覆盖五环节、关键数学公式全部用原生可编辑 OMML、双侧数值逼近做原生 Excel 图表、割线逼近切线用 Morph 动态演示、“在点”vs“过点”易错题型做原生表格对照、随堂快测支持课堂分步揭晓答案、配三区教室黑板板书全景与分层作业。

CLI:
python3 skills/ppt-master/scripts/project_manager.py init teacher_openclass_hs_math_derivative --format ppt169
python3 skills/ppt-master/scripts/project_manager.py import-sources <project_path> sources/hs_math_derivative_lesson_plan.md
python3 skills/ppt-master/scripts/project_manager.py compile-lock <project_path>
python3 skills/ppt-master/scripts/project_manager.py validate <project_path>
python3 skills/ppt-master/scripts/project_manager.py quick-verify <project_path> --native-charts-and-tables --with-notes --image-sizing display --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <project_path> --publish-draft
