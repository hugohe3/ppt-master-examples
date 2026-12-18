<!-- ppt-master-schema: design-spec/v1 -->
# ds5_09_sleep_courseware - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_09_sleep_courseware_ppt169_20261218 |
| Canvas Format | ppt169 (1280×720, 16:9) |
| Page Count | 11 |
| Primary Language | zh-CN |
| Target Audience | 本科生与研究生通识选修课学生；对睡眠有直觉经验但缺少神经科学框架，希望兼顾课堂参与和课后自主复习 |
| Communication Intent | 先用反直觉证据纠正“睡眠=待机”的误解，再按“睡什么—为何困—怎么睡—怎么用”的顺序建立可迁移的睡眠神经科学框架，最后落到可在校园生活中执行的睡前闭环与三句处方 |
| Desired Audience Outcome | 能解释 90 分钟周期四阶段与双进程节律，能识别六大睡眠误区，能针对四类学习任务匹配睡眠阶段，并愿意从今晚开始执行“固定起床 + 睡前 60 分钟降速”的至少一步 |
| Core Message / Ask / Action | 睡眠不是大脑关机，而是记忆写入、代谢清除与创意情绪重组的主动过程；守住完整夜间睡眠与固定起床锚点，远比熬夜刷题或次日补觉更能保住学习成果 |
| Delivery Context | 课堂投影主讲 + 互动问答的 public lecture，课后作为学生自主复习讲义；约 45–60 分钟课堂节奏，配套完整演讲备注 |
| Artifact Afterlife | 课后复习指南、班级群留档与任课教师可继续编辑的教学底稿 |
| Reading Mode | balanced |
| Content Strategy | balanced：忠实保留 brief 的全部事实、数值、阶段关系与六组误区；可重组顺序、提炼标题、补充课堂互动提示，但不新增外部科学结论或数据 |
| Design Style | soft-rounded × instructional：温柔夜航互动课堂；暖奶白底、淡薰衣草与静谧雾蓝，大圆角卡片、柔和层级与清晰科普节奏 |
| AI Image Acquisition Path | auto（gemini，透明 PNG 插画；仅封面与收官页两张，正文信息图全部原生可编辑） |
| Generation Mode | continuous |
| Spec Refinement | disabled（用户全权委托并明确不设中途确认） |
| Speaker Notes | enabled — 用户明确要求默认配齐完整演讲稿；采用 instructional 耐心讲解语气，逐页含互动引导与转场 |
| Custom Animations | enabled — 用户明确要求克制的页面过渡与原生元素动画；包含跨页连续性建议与课堂点击揭示 |
| Narration Audio | disabled — 用户未要求配音音频，演讲备注已独立完整 |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右安全边距 64px；顶部 40px；底部页脚基线约 y=692 |
| Content Area | x=64–1216，y=42–664（主体信息区），页脚 y=676–702 |

## III. Visual Theme

### Theme Style

- **Mode**: instructional
- **Visual style**: soft-rounded
- **Theme**: 「温柔夜航」——把大脑夜间的记忆写入与代谢清扫想象成一场安静的夜航：暖奶白课堂纸面上铺开淡薰衣草与静谧雾蓝的柔和色块，大圆角卡片像软垫般承托知识，月亮、星点、睡眠波与晨光成为贯穿全课的温和导航符号。
- **Tone**: 温柔、平静、友好、有科学依据，像一位会讲故事的助教在夜里陪学生把知识存盘。
- **Composition continuity**: 暖奶白底与 64px 边距贯穿全课；每页保留顶部的“小胶囊课程标签 + 清晰页标题”与底部的课程页脚/页码；大号淡色月轮或雾蓝/薰衣草软色块从页边出血，页间位置随叙事轻轻移动。P03→P04 复用“90 分钟周期”概念锚点；P05→P06→P07 保持由“机制图 → 证据图 → 行动闭环”的递进节奏；P01 与 P11 以同一组夜航/晨光插画语言首尾呼应。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FBF7F0 | 全课暖奶白纸面 |
| Secondary background | #F1ECF8 | 淡薰衣草分区底、柔和舞台块 |
| Primary | #4F6F8F | 静谧雾蓝：主标题强调、关键结构、图表主色 |
| Accent | #8B79C2 | 淡薰衣草紫：周期/创意/互动强调 |
| Secondary accent | #EEB07E | 暖桃杏：晨光、风险提示中的温度、图表第三序列 |
| Body text | #27364A | 深雾蓝墨色正文，保证暖底对比 |
| Secondary text | #667085 | 辅助说明、图注、页脚 |
| Divider | #E7DED1 | 卡片描边与分隔线 |
| Primary deep | #3E5873 | 深雾蓝强调与深色药丸文字底 |
| Primary tint | #E4EEF5 | 雾蓝浅染卡片底 |
| Lavender tint | #EBE5F7 | 薰衣草浅染卡片底 |
| Peach tint | #FBEBDD | 暖桃浅染卡片底 |
| Sage | #79A58F | 「正确做法/恢复」语义绿 |
| Sage tint | #E5F0EA | 正确做法浅底 |
| Rose | #D98073 | 「误区/风险」语义珊瑚 |
| Rose tint | #F8E3DF | 误区浅底 |
| Sun | #F2C56B | 晨光/阳光锚点 |
| Stage N1 | #477C92 | N1 浅睡过渡图表色 |
| Stage N2 | #3F6488 | N2 稳定浅睡图表色 |
| Stage N3 | #35466E | N3 慢波深睡图表色 |
| Stage REM | #7C67B5 | REM 快速眼动图表色 |
| On primary | #FFFFFF | 深色底上的文字 |
| White | #FFFFFF | 卡片高光与表头文字 |

### AI Image Strategy

- **Image Rendering**: flat
- **Visual**: 现代扁平几何插画：圆润轮廓与清晰色块，无描边或极细均匀描边，叠层色块产生平面深度而非写实阴影；暖奶白、淡薰衣草、静谧雾蓝与少量暖桃杏色块相互衬托，形体简化、温和、有设计感。
- **Mood**: 安静、安心、略带童趣的睡前故事感——像把大脑放进一条被月光和云朵轻轻托住的夜航小船。

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 圆润几何展示无衬线，友好清晰，适合公开课标题与卡片标题 | Microsoft YaHei | Trebuchet MS | sans-serif |
| Body | 开放人文无衬线，中文长说明易读，数字清楚 | Microsoft YaHei | Calibri | sans-serif |
| Hero numeral | 超粗圆润数字，承担 40% / −36 等核心统计锚点 | Microsoft YaHei | Trebuchet MS | sans-serif |
| Section numeral | 圆润数字与步骤编号，承担五步闭环与处方序号 | Microsoft YaHei | Trebuchet MS | sans-serif |
| Display stat | 圆润大号数字，承担次级统计锚点与关键差值 | Microsoft YaHei | Trebuchet MS | sans-serif |
| Stat numeral | 圆润中号数字，承担卡片指标、比例与时间数字 | Microsoft YaHei | Trebuchet MS | sans-serif |
| Data | 清晰无衬线数据字，用于图表标签、表格与刻度 | Microsoft YaHei | Calibri | sans-serif |

- **Typography upgrade (Reference)**: 若目标教学电脑统一安装思源黑体/思源圆体，可将标题升级为 Noto Sans SC / 圆体家族；交付仍锁定 PPT 安全的 Microsoft YaHei 与 Trebuchet MS。
- **Title stack**: `Trebuchet MS, Microsoft YaHei`
- **Body stack**: `Calibri, Microsoft YaHei`
- **Hero numeral stack**: `Trebuchet MS, Microsoft YaHei`
- **Section numeral stack**: `Trebuchet MS, Microsoft YaHei`
- **Display stat stack**: `Trebuchet MS, Microsoft YaHei`
- **Stat numeral stack**: `Trebuchet MS, Microsoft YaHei`
- **Data stack**: `Calibri, Microsoft YaHei`

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| cover_title | 64 |
| hero_stat | 96 |
| section_num | 48 |
| stat_display | 64 |
| stat_num | 48 |
| stat_medium | 36 |
| title | 40 |
| subtitle | 26 |
| lead | 24 |
| card_title | 24 |
| body | 22 |
| body_compact | 19 |
| table_data | 18 |
| annotation | 16 |
| chart_label | 15 |
| label | 14 |
| footnote | 12 |
| page_number | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 每页先以左上角小胶囊标签定位课程章节，再以 40px 页面断言标题建立唯一主焦点；主体视觉证据占据中段最大面积，右侧或底部用一张高对比“洞察卡”承接结论；页脚保持轻量。
- **Composition tendency**: 柔和舞台式构图——大圆角软卡片承担信息分组，但每页主结构不同：P01 插画分屏、P02 巨型数字偏左、P03 环图+四阶段卡、P04 全宽夜间时间线、P05 双轴图+机制条、P06 柱图+洞察卡、P07 环形五步回环、P08 原生对照表、P09 四象限、P10 三题互动卡、P11 处方收束。避免连续页重复同一种左右卡片布局。
- **Cross-page continuity**: 暖奶白底、页边淡色月轮/色块、胶囊标签、圆角半径体系、月亮/星点/睡眠波装饰语言保持一致；P04 的夜间轴与 P05 的 24 小时节律轴沿用“时间从左到右”的阅读方向；P07 的五步闭环与 P11 的三句处方共享“温柔可执行”的行动语气。
- **Spacing posture**: 宽松但不松散；密集数据页保留 24px 卡片内边距与清晰列间距，呼吸页（P01/P04 视觉带/P11）让色块与插画承担留白。
- **Spacing anchors**: 页面边距 64px；块间距 24px；列间距 24px；主卡片圆角 28px（小组件 16px、药丸 999px）；正文行高 1.5（22px 字约 34px 行距）。

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/moon-stars | 封面、夜间主题、睡前氛围 |
| tabler-outline/moon | 夜晚、睡眠周期、夜间卡片 |
| tabler-outline/brain | 大脑机制、记忆写入、神经科学 |
| tabler-outline/zzz | 睡眠、入眠、休息 |
| tabler-outline/bed | 床铺、睡眠环境、午睡 |
| tabler-outline/wave-sine | 脑波、慢波、双进程曲线 |
| tabler-outline/droplet | 代谢清理、补水、沐浴降温 |
| tabler-outline/sun | 晨光、起床锚点、自然阳光 |
| tabler-outline/sun-low | 清晨、日出、昼夜节律 |
| tabler-outline/alarm | 固定起床时间、闹钟 |
| tabler-outline/coffee | 咖啡因、咖啡杯、下午饮品 |
| tabler-outline/coffee-off | 断咖啡因、停止摄入 |
| tabler-outline/cup | 饮品、夜宵/咖啡提示 |
| tabler-outline/bath | 温热沐浴、泡脚降温 |
| tabler-outline/notebook | 大脑卸载、纸笔待办 |
| tabler-outline/lamp | 调暗灯光、暖光阅读 |
| tabler-outline/device-mobile | 手机蓝光、短视频、睡前设备 |
| tabler-outline/clock | 时间窗口、60 分钟降速 |
| tabler-outline/temperature | 核心体温、0.5°C 降温 |
| tabler-outline/salad | 重餐、高油夜宵 |
| tabler-outline/music | 乐器、动作技能练习 |
| tabler-outline/ball-football | 球类动作、运动技能 |
| tabler-outline/book-2 | 外语、复习、纸质书 |
| tabler-outline/pencil | 纸上写待办、轻量复习 |
| tabler-outline/heart | 情绪调节、抗焦虑、杏仁核降温 |
| tabler-outline/sparkles | 创意联结、灵感、REM 重组 |
| tabler-outline/target-arrow | 学习任务匹配、精准配合 |
| tabler-outline/target | 目标、学习产出、定位 |
| tabler-outline/help-circle | 互动提问、快问快答 |
| tabler-outline/confetti | 答对、积极反馈、课堂互动 |
| tabler-outline/rotate | 闭环、周期循环 |
| tabler-outline/list-check | 行动清单、三步处方、五点闭环 |
| tabler-outline/bulb | 关键洞察、机制提示 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | chart/donut_chart | 整夜四阶段平均占比环图，中心锚定 90 分钟周期 |
| P05 | chart | chart/dual_axis_line_chart | 腺苷睡眠压力与 SCN 警觉节律的昼夜双轴对照 |
| P06 | chart | chart/grouped_bar_chart | 四组睡眠策略在 12h/48h 回忆率与创意迁移正确率上的对照 |
| P08 | table | table/comparison_matrix | 六大睡眠误区、神经科学结论与正确调整做法对照 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_sleep_brain.png | 1024×1024 | 1:1 | P01 封面右侧夜航主视觉 | Illustration | #A2-01 transparent illustration on calm field | no-crop | ai | Generated | 现代扁平插画：一颗安静熟睡的圆润大脑枕在蓬松云朵上，周围环绕弯月、星点、几颗柔和光点与一条平缓睡眠波；主体占画面中部 70%，四周留 14% 透明边距；暖奶白大脑、淡薰衣草夜空云团、静谧雾蓝波浪、少量暖桃光点点缀；所有形体圆润简化、色块平涂、无描边无投影；画面不含任何文字、字母、数字或标志 | none | hero_page |
| closing_sleep_ritual.png | 1024×1024 | 1:1 | P11 收官页晨光行动插画 | Illustration | #A2-01 transparent illustration on calm field | no-crop | ai | Generated | 现代扁平插画：一张整洁的校园宿舍床边小景——左上是温柔弯月与几颗星，右侧升起半轮暖桃色晨阳，中间是一张圆润床铺、枕头与一只简洁闹钟，床头小桌上一本合上的书和一小杯水；象征“夜晚降速 → 清晨固定起床见光”的闭环；主体占画面中部 72%，四周留 14% 透明边距；暖奶白、淡薰衣草、静谧雾蓝与暖桃色块，圆润简化、平涂无描边无投影；闹钟不显示可读数字，画面不含任何文字、字母或标志 | none | local |

## IX. Content Outline

### Part 1: 开场与机制：把睡眠从“待机”改写成“夜间工作班”

#### Slide 01 - 封面：睡好，才学得好

- **Audience move**: 带着“熬夜刷题是努力”的惯性走进课堂 → 被温柔夜航视觉与反直觉问题吸引，愿意重新审视睡眠与学习的关系
- **Relationships**: none（封面主视觉与标题并置）
- **Composition**: 左侧大标题与反直觉提问形成第一焦点，右侧透明夜航插画与淡色月轮承接情绪；底部四枚胶囊预告知识地图
- **Title**: 睡好，才学得好
- **Core message**: 睡眠不是学习的对手，而是学习闭环中最关键的一段；本课用神经科学解释如何睡、如何用睡眠学习
- **Content**:
  - 胶囊标签：大学通识公开课 · 睡眠神经科学
  - 主标题：睡好，才学得好
  - 副标题：睡眠神经科学、昼夜节律与高效学习
  - 开场钩子：通宵刷题一夜，大脑到底弄丢了什么？
  - 底部路线胶囊：90 分钟睡眠周期 · 双进程昼夜节律 · 48 小时记忆实验 · 睡前 60 分钟闭环
- **Images**: images/cover_sleep_brain.png（P01 右侧主视觉，no-crop）
- **Cover impact**: 用“睡好，才学得好”这句朴素反差命题 + “通宵刷题一夜，大脑到底弄丢了什么？”提问 + 熟睡大脑夜航插画，构成课堂开场的核心张力

#### Slide 02 - 开场提问：通宵一夜，大脑弄丢了什么？

- **Audience move**: 把睡眠当作“浪费时间/待机模式” → 认识到睡眠是主动的记忆写入与代谢大扫除，通宵直接损伤次日新知识编码
- **Relationships**: contrast（待机误区 vs 夜间工作班）；membership（三项夜间工作共同支撑学习）；cause-effect（通宵 → 海马体编码能力下降 40%）
- **Composition**: 左侧近半幅由 40% 巨型数字与“合上新笔记本”比喻占据；右侧三张错落圆角工作卡呈递进；底部以一条互动提问胶囊收束
- **Title**: 睡眠不是关机，是大脑的夜间工作班
- **Core message**: 现代神经科学证明，睡眠是最关键的记忆写入与代谢大扫除阶段；通宵一晚后，次日海马体编码新知识的能力会暴跌 40%
- **Content**:
  - 标题区小字：先别急着翻页——你有没有把睡眠当成“浪费学习时间的待机模式”？
  - 巨型数据：40% ↓｜通宵一晚后，次日海马体编码新知识的能力暴跌
  - 比喻：相当于强行合上了一本刚打开的新笔记本
  - 三张工作卡：① 记忆写入——睡眠纺锤波与慢波配合，把短期记忆从海马体搬运到大脑皮层；② 代谢大扫除——脑脊液通过类淋巴系统清除 β-淀粉样蛋白代谢废物；③ 创意与情绪——REM 期负责跨概念创意联结与情绪创伤脱敏
  - 课堂互动提问胶囊：你上一次通宵后，第二天背单词/做题是什么感觉？先把答案留在心里，学完这 3 页再回来对照。
- **Motion suggestion**: 三张夜间工作卡按“记忆写入 → 代谢大扫除 → 创意与情绪”依次柔和上浮；40% 数字作为首焦点轻缩放入场

#### Slide 03 - 一夜 4–5 个 90 分钟周期：四阶段与整夜占比

- **Audience move**: 知道“要睡够 8 小时” → 能说出四个睡眠阶段及整夜平均占比，理解每个阶段各有学习分工
- **Relationships**: part-to-whole（N1 5% / N2 45% / N3 25% / REM 25% 构成 90 分钟周期模型与整夜平均占比）；parallel membership（四阶段并列且各有关键特征）；order（N1→N2→N3→REM 典型阶段顺序）
- **Composition**: 左侧大环图 + 中心“90 min”锚点，右侧 2×2 圆角阶段卡；顶部一抹淡紫睡眠波连接两侧；底部一行提示“整夜平均占比，一夜会轮转 4–5 个周期”
- **Title**: 90 分钟一个周期：四个睡眠阶段各在做什么？
- **Core message**: 一夜通常经历 4–5 个约 90 分钟的睡眠周期；四个阶段整夜平均占比为 N1 5%、N2 45%、N3 25%、REM 25%，分别承担入睡、记忆搬运、代谢清理与创意情绪整合
- **Content**:
  - 环图中心：90 min｜一个周期；一夜约 4–5 个周期
  - N1 浅睡过渡期 · 5%：脑波从 α 波转为 θ 波；肌肉放松，极易被轻微声响唤醒
  - N2 稳定浅睡期 · 45%：出现标志性“睡眠纺锤波（Sleep Spindles）”；把短期记忆从海马体向大脑皮层搬运，并巩固运动技能
  - N3 慢波深睡期 · 25%：高振幅 δ 慢波主导；生长激素分泌达峰；脑脊液经类淋巴系统清除 β-淀粉样蛋白；上半夜占比最高
  - REM 快速眼动期 · 25%：大脑活跃度接近清醒，伴随生动梦境与全身肌肉松弛；专司跨概念创意联结与情绪创伤脱敏；下半夜与清晨占比最高
  - 图注：占比为整夜平均示意；各周期内部阶段比例会变化
- **Visualization**: p03-sleep-architecture-donut — 四阶段整夜平均占比环图（N1 5 / N2 45 / N3 25 / REM 25），中心 90 min 周期锚点与四阶段图例
- **Native-ready**: p03-sleep-architecture-donut=yes
- **Motion suggestion**: 环图中心“90 min”先出现，四个阶段卡随配色由浅入深依次淡入，与上一页三张工作卡共享“夜间工作”语汇但更换为阶段卡片

#### Slide 04 - 上半夜修硬盘，下半夜做连线

- **Audience move**: 只记得“要睡满 8 小时” → 理解一夜内部深睡前移、REM 后移，意识到熬夜与过早起床会切掉不同的关键窗口
- **Relationships**: order（0→8 小时、4–5 个约 90 分钟周期）；contrast（上半夜 N3 慢波深睡占比最高 vs 下半夜与清晨 REM 占比最高）；cause-effect（熬夜削减上半夜深睡，过早起会截断清晨 REM）
- **Composition**: 全宽夜间时间线为绝对主体，舞台背景分左右两段柔和光带（左雾蓝“深睡窗口”、右淡紫桃“REM 窗口”）；时间线上方放简化睡眠结构阶梯，下方两张对照说明卡与一条课堂提问
- **Title**: 上半夜修硬盘，下半夜做连线
- **Core message**: 一夜不是四种阶段的随机拼接：N3 深睡在上半夜占比最高，REM 在下半夜与清晨占比最高；不同学习任务依赖不同窗口，不能用熬夜或截短清晨来交换
- **Content**:
  - 时间轴：0h → 1.5h → 3h → 4.5h → 6h → 7.5–8h，标注约 90 分钟 × 4–5 个周期
  - 示意睡眠结构：每周期从浅睡逐步进入 N3 再出现 REM；整夜前段 N3 更厚，后段 REM 拉长
  - 左侧“上半夜 · 修硬盘”卡：N3 慢波深睡占比最高——生长激素分泌达峰，类淋巴系统高效清除 β-淀粉样蛋白；睡前 1 小时轻量复习，别让熬夜削掉上半夜深睡
  - 右侧“下半夜与清晨 · 做连线”卡：REM 占比最高——跨概念创意联结与情绪创伤脱敏；守住最后 2 小时清晨睡眠，让杏仁核降温
  - 图注：睡眠结构示意图，阶段高度仅表达先后与相对多寡，非实测曲线
  - 课堂互动提问：如果 23:00 入睡、按约 90 分钟循环，你能在时间线上指出自己的 N3 窗口和清晨 REM 窗口吗？
- **Motion suggestion**: 与 P03 的“90 分钟周期”概念相接：时间线用连接线/色带承接周期概念，左侧深睡波段先浮现，再向右推进到清晨 REM 波段（学生一眼看到窗口差异）

#### Slide 05 - 双进程模型：为什么午后犯困、半夜反而清醒？

- **Audience move**: 把困意当成单一“电量条” → 理解困意由腺苷睡眠压力与 SCN 警觉节律两条独立曲线叠加，并能解释午后困倦谷、23:00 入睡窗口与咖啡因的遮蔽机制
- **Relationships**: overlap/contrast（两条独立曲线在同一时间轴上的峰谷对照）；order（08:00→次日03:00）；cause-effect（咖啡因抢占腺苷受体 → 屏蔽疲劳信号，半衰期 5–7 小时 → 压缩 N3 深睡）
- **Composition**: 上部全宽双轴折线图占据主视野，两侧轴标题分别归属两条曲线；图下方一条浅桃“咖啡因机制条”横贯页面，右端放“16:00 → 22:00 仍约一半”时间胶囊；关键时间点用圆点标签贴在曲线上
- **Title**: 为什么午后发困、半夜反而清醒？
- **Core message**: 困意不是一条直线：腺苷睡眠压力随清醒累积，SCN 警觉节律在午后自然回落、夜间走低；咖啡因只是抢占腺苷受体暂时屏蔽疲劳信号，不能消除疲劳
- **Content**:
  - 图表数据（时间｜腺苷睡眠压力 0–100｜SCN 警觉节律 0–100｜体感）：08:00｜12｜58｜皮质醇晨起达峰，清醒启动；11:00｜32｜86｜警觉高、压力低，上午深度思考黄金窗；14:00｜52｜64｜警觉自然小回落，触发“午后困倦谷”；17:00｜68｜82｜体温与警觉次高峰，适合运动与讨论；21:00｜84｜48｜褪黑素开始分泌，入睡窗口打开；23:00｜95｜22｜睡眠压力峰 × 节律谷，最佳深睡起点；03:00｜45（已睡 4h）｜10｜核心体温最低点，若熬夜极易认知失误
  - 关键标注：11:00 上午深度思考黄金窗；14:00 午后困倦谷；23:00 最佳深睡起点；03:00 核心体温最低点
  - 机制条：咖啡因不是“消除”疲劳，而是抢占大脑腺苷受体把疲劳信号暂时屏蔽｜半衰期约 5–7 小时：下午 4 点一杯美式，晚上 10 点仍有近一半停留在脑中，压缩 N3 深睡
  - 互动提示：算一算：下午 4 点的那杯美式，到晚上 10 点还剩多少？
- **Visualization**: p05-circadian-dual-axis — 腺苷睡眠压力与 SCN 警觉节律双轴折线图（0–100，7 个时间点，突出 11:00/14:00/23:00/03:00）
- **Native-ready**: p05-circadian-dual-axis=yes
- **Motion suggestion**: 先出现腺苷压力曲线，再出现 SCN 警觉曲线与右轴，帮助学生在两条曲线的交叉起伏中看到“压力峰 × 节律谷”

#### Slide 06 - 48 小时记忆实验：补觉补不回首夜

- **Audience move**: 相信“熬一夜、第二天补回来就行” → 看到 48 小时记忆留存与创意迁移数据，相信次夜补觉无法挽回首夜缺失的记忆巩固窗口
- **Relationships**: comparison（四组睡眠策略 × 三项指标）；contrast（考前通宵组 48h 43% vs 连续充足睡眠组 79%，差 36 个百分点）；cause-effect（首夜缺失巩固窗口 → 后续补觉难以弥补）
- **Composition**: 左侧约 62% 宽为分组柱状图，四组类别清晰分列、三项指标并列；右侧竖排“−36 pts”洞察卡与“最佳组合”小卡，底部一条实验设定注释
- **Title**: 48 小时记忆实验：补觉补不回首夜
- **Core message**: 四组学生背诵相同 120 个生词/逻辑题：连续充足睡眠 48h 回忆率 79%，而考前通宵组仅 43%——相差 36 个百分点；次夜疯狂补觉无法挽回首夜缺失的记忆巩固窗口
- **Content**:
  - 实验设定：四组背诵相同 120 个生词/逻辑题；观测学习后 12 小时回忆率、48 小时后回忆率、创意迁移解题正确率
  - 数据：连续充足睡眠组（每晚 8 小时）｜84%｜79%｜68%；轻度睡眠剥夺组（每晚 5.5 小时）｜72%｜58%｜46%；考前通宵刷题组（首夜 0 小时，次夜补觉）｜61%｜43%｜31%；午后 20 分钟小睡 + 7.5 小时夜睡组｜88%｜83%｜72%
  - 核心发现：−36 个百分点——通宵组 48 小时回忆率 43% 比充足睡眠组 79% 低整整 36 个百分点
  - 洞察：次夜疯狂补觉无法挽回首夜缺失的记忆巩固窗口
  - 最佳组合卡：午后 20 分钟小睡 + 7.5 小时夜睡，三项指标均居首（88% / 83% / 72%）
- **Visualization**: p06-memory-retention-column — 四组 × 三项指标分组柱状图（12h 回忆率、48h 回忆率、创意迁移正确率）
- **Native-ready**: p06-memory-retention-column=yes
- **Data class: scenario**
- **Motion suggestion**: 柱状图三组数据系列依次升起，最后让“−36 个百分点”洞察卡淡入强调整体结论

### Part 2: 行动与迁移：把神经科学变成今晚就能用的学习策略

#### Slide 07 - 睡前 60 分钟：神经降速五步闭环

- **Audience move**: 知道“早睡好”但不知从何做起 → 获得按时间递减的五步可执行闭环，理解每一步背后的神经科学理由，并愿意今晚先选一步执行
- **Relationships**: order（按睡前 60 分钟 → 6/3 小时 → 30 分钟 → 20 分钟 → 次日清晨的时间顺序）；cycle（⑤ 固定起床与晨光重置 SCN，回到次晚的① 减光，形成昼夜闭环）；link（每一步动作与其生理机制成对）
- **Composition**: 采用“圆角跑道式”五卡闭环：上方两卡、右侧中卡、下方两卡逆排，中心大圆显示“60 MIN 睡前神经降速”；箭头沿顺时针方向连接，⑤ 后以一条回到① 的虚线箭头闭合成环
- **Title**: 睡前 60 分钟：神经降速五步闭环
- **Core message**: 用五个按时间递减的动作给大脑按下降速键：减光、断咖啡因与重餐、大脑卸载、温热沐浴降温、固定起床锚点；最后一步在次日清晨重置 SCN，让下一晚的困意按时到来
- **Content**:
  - ① 减光（睡前 60 分钟）：调暗宿舍顶灯、开启屏幕暖色护眼模式，停止蓝光抑制松果体分泌褪黑素
  - ② 断咖啡与重餐（睡前 6 / 3 小时）：14:00 后停用含咖啡因饮品；避免高油夜宵抬高核心体温
  - ③ 大脑卸载（睡前 30 分钟）：花 3 分钟在纸上写下明日待办三件事，把反复惦记的焦虑从工作内存“存盘”
  - ④ 温热沐浴降温（睡前 20 分钟）：温水洗漱或泡脚后，体表血管扩张反而加速核心体温下降约 0.5°C，触发自然睡意
  - ⑤ 固定起床锚点（次日清晨）：哪怕前一晚稍晚，也尽量在固定时间起床并晒 10 分钟自然阳光，重置当天 SCN 生物钟
  - 中心标签：60 MIN｜睡前神经降速；环回提示：固定起床 + 晨光 → 下一晚困意按时敲门
  - 互动提示：今晚只选一步先做——你会先按哪一关？
- **Motion suggestion**: 五个步骤按 ①→⑤ 顺时针依次出现，最后环形返回箭头亮起，强调“闭环”而非一次性清单

#### Slide 08 - 六大睡眠误区对照表

- **Audience move**: 对“周末补觉、喝酒助眠、硬熬、长午睡、少睡习惯、刷手机放松”半信半疑 → 能逐条说出真实神经科学结论与可执行的替代做法
- **Relationships**: contrast（常见误区 vs 真实神经科学结论）；link（每条误区配一条正确调整做法）
- **Composition**: 全宽原生三列表格占满主体；表头雾蓝底白字，第一列误区用珊瑚浅底与“误区”小标记，第二列真相白底，第三列做法浅绿底强调可执行；每行之间保持宽松行距与柔和分隔
- **Title**: 六大睡眠误区：你以为的休息，可能在偷走深睡
- **Core message**: 校园里最常见的六个睡眠说法大多只对了一半；用神经科学结论逐条拆解，并给出可立即执行的调整做法
- **Content**:
  - 行 1｜“周末狂睡 12 小时，能把欠账全补回来”｜仅能缓解主观嗜睡，无法修复学习记忆缺口，还会诱发“社交时差”｜工作日与周末起床差控制在 1 小时内
  - 行 2｜“喝酒助眠，微醺睡得更香”｜酒精是镇静剂而非自然睡眠，会严重碎裂下半夜 REM 期｜睡前 4 小时避免饮酒
  - 行 3｜“躺床上睡不着，也要闭眼硬熬”｜会让大脑把床铺与“焦虑清醒”建立条件反射｜超过 20 分钟无睡意，起身暖光下看纸质书
  - 行 4｜“午睡越久，下午越精神”｜超过 40 分钟进入 N3 深睡，被叫醒会引发严重睡眠惰性（头昏）｜午睡严格控制在 15–25 分钟
  - 行 5｜“我每天只睡 5 小时，已经习惯了”｜主观困意会麻木，但客观反应时与注意力已等效轻度酒驾｜以 7–9 小时作为青壮年基线
  - 行 6｜“熬夜刷手机，是在放松大脑”｜高频多巴胺短视频 + 蓝光，双重拉高交感神经兴奋度｜睡前半小时把手机放到伸手够不到的桌面
- **Visualization**: p08-sleep-myth-table — 原生三列七行对照表（表头 + 六大误区），逐行给出误区、真实神经科学结论与正确调整做法
- **Native-ready**: p08-sleep-myth-table=yes
- **Motion suggestion**: 采用表格整行的温和淡入（6 行按 2–3 批呈现），避免每格飞入；课堂可先读误区，让学生举手判断再揭示结论

#### Slide 09 - 学习任务 × 睡眠阶段：精准配合四象限

- **Audience move**: 知道四阶段分工但不会用 → 能把四类典型学习任务放入“睡眠阶段 × 任务类型”四象限，说出各自依赖的阶段与配合方式
- **Relationships**: membership（四类任务分别归属四象限）；contrast（前半夜 N3/N2 vs 后半夜与清晨 REM；知识/创意 vs 技能/情绪）；link（每类任务依赖阶段与行动策略一一对应）
- **Composition**: 2×2 圆角象限矩阵，列标签分别为“前半夜 · N3 / N2”与“后半夜与清晨 · REM”，行标签为“知识 · 创意”与“技能 · 情绪”；四张软色象限卡各占一角，中央用一枚小圆徽章“睡眠 × 学习任务”压住交汇点；每张卡含任务图标、阶段胶囊、任务名、依赖机制、行动建议
- **Title**: 把学习任务放进睡眠时刻表
- **Core message**: 四类典型学习任务分别依赖不同睡眠阶段：逻辑记忆靠 N3 慢波深睡，语言与动作技能靠 N2 睡眠纺锤波，论文与难题靠 REM 梦境重组，情绪与抗焦虑靠完整 REM
- **Content**:
  - 轴标签：列左「前半夜 · N3 / N2」；列右「后半夜与清晨 · REM」；行上「知识 · 创意」；行下「技能 · 情绪」
  - 左上｜逻辑定理与死记硬背｜依赖 N3 慢波深睡｜睡前 1 小时轻量复习核心概念，避免熬夜削减上半夜深睡
  - 右上｜论文构思、设计与复杂难题破局｜依赖 REM 梦境重组｜把卡壳的问题在白天充分输入后放心去睡，靠清晨 REM 完成跨界灵感连接
  - 左下｜外语口语、乐器与球类动作｜依赖 N2 睡眠纺锤波｜分段练习 + 保证 7.5 小时完整后半夜纺锤波密度
  - 右下｜情绪调节与抗考前焦虑｜依赖完整 REM 期｜考前绝不通宵，守住最后 2 小时清晨睡眠让杏仁核降温
- **Motion suggestion**: 四象限按左上→右上→左下→右下依次轻轻浮入，中心徽章最后出现；与 P08 的表格页形成“先破除误区、再给出正面策略”的节奏切换

#### Slide 10 - 课堂 90 秒快问快答

- **Audience move**: 被动听讲 → 通过三道紧扣前文的快问快答主动检索知识，发现盲点并知道该回看哪一页
- **Relationships**: parallel membership（三道独立选择题并列）；link（每题选项 → 答案与简短解释 → 回看页码）
- **Composition**: 三张并排圆角题卡，每张卡顶部是大号 Q1/Q2/Q3 与题目，中部三枚选项药丸，底部一条可点击揭示的答案带；页底放“3 题全对 / 1–2 题 / 0 题”的互动反馈胶囊
- **Title**: 课堂 90 秒快问快答：你的睡眠直觉准吗？
- **Core message**: 用三道紧扣本课证据的选择题完成即时检索练习：咖啡因半衰期、午睡时长与通宵后补觉，把课堂变成主动回忆现场
- **Content**:
  - Q1｜下午 4 点喝一杯美式，晚上 10 点脑中还剩多少咖啡因？｜A 几乎没有｜B 约一半｜C 全部｜答案 B：半衰期约 5–7 小时，近一半仍在脑中，会压缩 N3 深睡（回看 P05）
  - Q2｜想给下午充电，午睡最好控制在多久？｜A 15–25 分钟｜B 40–60 分钟｜C 越久越好｜答案 A：超过 40 分钟会进入 N3 深睡，被叫醒易出现严重睡眠惰性（回看 P08）
  - Q3｜通宵后次夜补觉 10 小时，能把记忆缺口补回来吗？｜A 可以｜B 大部分可以｜C 不能｜答案 C：次夜补觉无法挽回首夜缺失的巩固窗口，48h 回忆率仍低 36 个百分点（回看 P06）
  - 课堂反馈胶囊：3 题全对：睡眠助教就是你｜1–2 题：回看对应页再巩固｜0 题：今晚从睡前 60 分钟闭环先按下一关
- **Motion suggestion**: 三张题卡从左到右入场；答案带设置为点击后一次性淡入揭示（每题独立点击），不自动泄露答案；与 P09 的四象限形成“知识—检索”切换

#### Slide 11 - 收官：带走三句“高效学习睡眠处方”

- **Audience move**: 记住一堆知识点 → 把全课压缩成三句能复述、能行动、能坚持的睡眠处方，并愿意今晚先做一个小动作
- **Relationships**: parallel membership（三句处方并列收束）；order（第一句对应“怎么学与睡”，第二句对应“如何稳住节律”，第三句对应“如何用午睡”）
- **Composition**: 左侧 55% 宽呈三段横向大圆角处方卡（大号 01/02/03 序号 + 标题 + 解释）；右侧暖色月轮与晨光闭合插画，下方一枚“今晚行动”胶囊；底部以页码与课程名收束，不使用空洞致谢页
- **Title**: 带走三句“高效学习睡眠处方”
- **Core message**: ① 考前最好的复习法，是白天专心学、晚上踏实睡够 8 小时；② 起床时间比入睡时间更决定生物钟——每天固定时间见阳光，困意自然按时敲门；③ 20 分钟午休是合法的“大脑缓存清理键”，但千万别在下午 3 点之后按
- **Content**:
  - 01｜考前最好的复习法：白天专心学、晚上踏实睡够 8 小时
  - 02｜起床时间比入睡时间更决定生物钟——每天固定时间见阳光，困意自然按时敲门
  - 03｜20 分钟午休是合法的“大脑缓存清理键”，但千万别在下午 3 点之后按
  - 今晚行动胶囊：定下明天的起床时间 → 明早晒 10 分钟太阳 → 今晚按睡前 60 分钟闭环先选一步
- **Images**: images/closing_sleep_ritual.png（P11 右侧收官插画，no-crop）
- **Closing impact**: 以三句可背诵的睡眠处方 + “今晚就定下明天起床时间”的即时行动收束，并与 P01 夜航插画首尾呼应，避免内容空洞的“谢谢”页

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (01_cover.md … 11_closing_prescriptions.md) and aggregate `notes/total.md`
- **Content**: 每页 220–360 字中文口语化讲稿，按 instructional 模式先定义再解释、给类比、提互动问题并给转场；数值与 brief 完全一致，不额外引入外部事实；P10 为互动页，备注需含教师操作节奏（读题 → 停顿 → 点击揭示答案 → 解释回看页）
- **Total duration**: 约 18–22 分钟主讲（不含课堂讨论与投票）；若含互动讨论约 35–45 分钟
- **Notes style**: conversational、patient、interactive（像温和助教在公开课现场）
- **Presentation purpose**: 课堂互动讲解 + 课后自主复习
