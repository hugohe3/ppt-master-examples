<!-- ppt-master-schema: design-spec/v1 -->
# 粉笔写下的节日 · 第 42 个教师节黑板报 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 粉笔写下的节日 · 第 42 个教师节黑板报 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 中小学与高校师生、家长及校园文化活动参与者，熟悉教师节日期但较少系统了解四次日期变迁、1985 年立法动议与全国教师队伍结构 |
| Communication Intent | 以教室黑板报的温情叙事，沿“节日是怎么来的 → 今天有多少老师 → 尊师传统与致敬”三条主线讲清第 42 个教师节的历史脉络、教育部 2025 统计事实与古籍原典 |
| Desired Audience Outcome | 观众读完能准确说出 9 月 10 日设节缘由与四次日期演变，看清全国 1,870.10 万专任教师的规模与学历口径，并在不放假的教师节用真诚日常小事致敬老师 |
| Core Message / Ask / Action | 九月十日不是放假的日子，而是一代代师者与 1,870.10 万专任教师共同写下的校园节日；在日常课堂里用具体真诚的致谢守住尊师重教风尚 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Required Coverage | 1931—1985 四次教师节变迁与 44 天立法接力（用完整表述“第六届全国人民代表大会常务委员会第九次会议”）；2025 教育部公报 1,870.10 万专任教师与 44.07 万所学校及七学段分布（明示七学段合计 1,869.42 万与总数 0.68 万差额）及四学段本科率（学前专科 96.05% 与中职双师型 57.49% 单独分卡不混排）；UNESCO 世界教师日与五国对照及《宋史·杨时传》《论语》《师说》原典（保留“受业”不改“授业”） |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: chalkboard

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #1B3128 | Deep slate-green classroom chalkboard canvas |
| Secondary background | #233D32 | Subtle elevated chalk-bordered panel surface |
| Primary | #F2C96B | Warm chalk yellow for headings, milestones, and focal numerals |
| Accent | #E88D72 | Chalk coral-pink for highlights, statutory markers, and emotional emphasis |
| Secondary accent | #89C4D8 | Chalk sky-blue for data comparisons, international facts, and secondary series |
| Body text | #F3F1E6 | Crisp chalk white for primary copy |
| Secondary text | #DDD9C8 | Soft chalk cream for captions, annotations, and source footnotes |
| Divider | #4C6B5E | Chalk-dust slate dividers and dashed board rules |

## IV. Typography System

- **Title stack**: KaiTi, Georgia, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 24 |
| Annotation | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/calendar | 节日日期与历史节点 |
| tabler-outline/school | 学校、校园与学段 |
| tabler-outline/book-2 | 古籍原典与教材教案 |
| tabler-outline/pencil | 粉笔书写与教学日常 |
| tabler-outline/bulb | 倡议灵感与教育启发 |
| tabler-outline/gavel | 法定决议与放假办法 |
| tabler-outline/award | 表彰荣誉与教育家精神 |
| tabler-outline/users | 师生群体与专任教师规模 |
| tabler-outline/chart-bar | 分学段数据与统计结构 |
| tabler-outline/certificate | 学历达标与双师型资质 |
| tabler-outline/world | 世界教师日与国际对照 |
| tabler-outline/snowflake | 程门立雪典故意象 |
| tabler-outline/quote | 经典原句引用 |
| tabler-outline/heart | 感恩致敬与师道温情 |
| tabler-outline/mail | 慰问信与手写贺卡 |
| tabler-outline/sparkles | 节日风尚与课堂微光 |
| tabler-outline/clock | 44 天立法接力与时间线 |
| tabler-outline/message-2 | 课堂对话与真诚致谢 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | table | table/record_table | 1931—1985 中国四次教师节日期与性质完整脉络表 |
| P08 | chart | chart/column_chart | 2025 年全国七个学段专任教师规模分布（万人） |
| P09 | chart | chart/horizontal_bar_chart | 2025 年四个可比学段本科及以上学历比例（%） |
| P10 | table | table/comparison_matrix | 世界教师日及中、印、韩、美、泰五国教师节对照表 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_chalkboard_bg.jpg | 深绿教室黑板全景底图，四角绘粉笔藤蔓花纹，底部木质粉笔槽与白黄粉笔 | adaptive | user | Existing |
| art_podium.png | 粉笔手绘木质讲台、翻开的教案本、粉笔盒与粉笔 | no-crop | user | Existing |
| art_eraser_chalk.png | 粉笔手绘黑板擦、扬起的粉笔灰轨迹与两支粉笔 | no-crop | user | Existing |
| art_desk_lamp.png | 粉笔手绘温暖台灯、笔记本与红色铅笔 | no-crop | user | Existing |
| art_globe_books.png | 粉笔手绘地球仪、蓝黄叠书与三角板 | no-crop | user | Existing |
| art_snow_gate.png | 粉笔手绘冬雪庭院大门、红灯笼与杨时游酢侍立剪影 | no-crop | user | Existing |
| art_carnation_card.png | 粉笔手绘康乃馨花束与带爱心火漆的感谢信封 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 一 · 节日是怎么来的

#### Slide 01 - 粉笔写下的节日 · 第 42 个教师节黑板报

- **Audience move**: 用熟悉的教室黑板与讲台瞬间唤起校园记忆，将观众带入第 42 个教师节的三段式黑板报阅读情境
- **Relationships**: membership — 三栏黑板报目录同属一期教师节特刊（由来与变迁、今天有多少老师、尊师传统与致敬）
- **Rhythm**: anchor
- **Cover impact**: 全出血深绿黑板底图配右侧手绘讲台插画，以粉笔楷体主标与“2026 年 9 月 10 日 · 第 42 个教师节”角章建立鲜明教室黑板报第一印象
- **Title**: 粉笔写下的节日
- **Core message**: 2026 年 9 月 10 日是第 42 个教师节，这期黑板报从“由来、数据、典故”三栏讲清粉笔背后的故事
- **Content**: 主标题“粉笔写下的节日”，副标题“第 42 个教师节黑板报 · 2026 年 9 月 10 日”；黑板报三栏导览：一·节日是怎么来的、二·今天有多少老师、三·尊师传统与致敬；2026 年教育部主题预告（Fact IDs: F001）
- **Images (binding)**: cover_chalkboard_bg.jpg, art_podium.png
- **Hyperlinks**: 第 01 栏节日是怎么来的 → #slide-2; 第 02 栏今天有多少老师 → #slide-7; 第 03 栏尊师传统与致敬 → #slide-11
- **Composition**: 全出血黑板底图（轻压暗保证字对比）+ 左侧手绘虚线报头与三栏导览条 + 右侧讲台插画浮于黑板面

#### Slide 02 - 为什么定在九月十日？

- **Audience move**: 解答“为什么不是其他日子、为什么教师节不放假”两个最常见的校园疑问
- **Relationships**: contrast — 设节双理由（新学年开端 + 九月节日少）与法定定位（仅有的三个行业性节日之一 + 不放假规定）形成制度全貌
- **Rhythm**: dense
- **Title**: 为什么定在九月十日？
- **Core message**: 九月十日贴合新学年开端且九月全国性节日少；作为我国仅有的三个行业性节日之一，教师节依法不放假
- **Content**: 设节两大理由：新学年新生入学伊始即展开尊师重教，为“教师教好、学生学好”营造氛围；九月份全国性节日少，便于集中组织活动与宣传报道。法定定位：我国仅有的三个行业性节日之一（另两个是护士节、记者节）；依据《全国年节及纪念日放假办法》第五条，教师节不放假（Fact IDs: F009, F011, F012）
- **Images (binding)**: art_eraser_chalk.png
- **Composition**: 左栏两大设节理由粉笔板书卡 + 右上法定定位与三行业节日徽章组 + 右下黑板擦插画与“不放假”制度手记

#### Slide 03 - 从民间倡议到首次立节：1931 与 1939

- **Audience move**: 打破“教师节只有 9 月 10 日”的单一印象，看见民国时期教育界争取权益与尊师立节的早期探索
- **Relationships**: contrast — 1931 年教师自发“六·六”倡议与 1939 年官方“八·二七”孔子诞辰日方案在发起主体、诉求与落地范围上形成对照
- **Rhythm**: dense
- **Title**: 1931 与 1939：早期的两次尝试
- **Core message**: 早在 1931 年中国教育界便自发拟定“六·六”教师节，1939 年又曾另立孔子诞辰日“八·二七”，但均未在全国全面落地
- **Content**: 1931 年“六·六”教师节：邰爽秋、程其保等教授联络京沪教育界发起，拟定 6 月 6 日并发表《教师节宣言》，提出改善教师待遇、保障教师工作、增进教师修养三项目标；系教师自发设立，当时国民党政府未承认，但在全国产生一定影响。1939 年“八·二七”教师节：另立孔子诞辰日 8 月 27 日，颁发《教师节纪念暂行办法》，当时未能在全国推行（Fact IDs: F002, F003, F004, F012）
- **Composition**: 顶部四时期进度标尺（高亮前两段）+ 左右双粉笔档案板对照 1931 三大诉求与 1939 暂行办法 + 底部历史过渡眉注

#### Slide 04 - 四次日期变迁：1931—1985 完整脉络

- **Audience move**: 用一张完整可检视的表格把半个多世纪的四次尝试收束为一目了然的制度演变
- **Relationships**: order — 按 1931 → 1939 → 1951 → 1985 时间顺序对照四次教师节的日期、发起方式、法律地位与执行结果
- **Rhythm**: dense
- **Title**: 四次日期变迁：1931—1985 完整脉络
- **Core message**: 从民间自发、孔子诞辰、与“五一”并设到全国人大常委会法定“九·一〇”，中国教师节历经半个世纪才找到独立而长久的日子
- **Content**: 1931 年 6 月 6 日（“六·六”，教授自发倡议《教师节宣言》，政府未承认但有影响）；1939 年 8 月 27 日（“八·二七”，孔子诞辰日，《教师节纪念暂行办法》，未能全国推行）；1951 年 5 月 1 日（“五·一”，1951 年 4 月 19 日教育部长与全国教育工会主席书面谈话宣布与劳动节并设，缺少教师特点、效果不理想）；1985 年 9 月 10 日（“九·一〇”，1985 年 1 月 21 日第六届全国人民代表大会常务委员会第九次会议决议确定，沿用至今）（Fact IDs: F002, F003, F004, F005, F008, F012）
- **Native-ready**: teachers-day-lineage-table=yes
- **Motion suggestion**: Morph from P03 — 顶部时间标尺徽章与 1931/1939 节点平滑过渡至 P04 四行完整对照表的表头与年代列
- **Composition**: 主视觉深绿粉笔风格 4 行原生语义表 + 底部“1951 并设教训 → 1985 独立立法”双要点总结条

#### Slide 05 - 四十四天立法接力：1984.12—1985.1

- **Audience move**: 感受一个清晨灵感如何在短短 44 天内经由报端发声、七位名师联名与国家最高立法机关化为全国节日
- **Relationships**: order — 1984.12.9 创意萌生 → 12.10 报刊报道 → 12.15 北师大七教授联名 → 1985.1.11 国务院议案 → 1985.1.21 全国人大常委会决议
- **Rhythm**: dense
- **Title**: 44 天立法接力：从清晨灵感，到国家决议
- **Core message**: 从王梓坤 1984 年 12 月 9 日萌生设节想法到 1985 年 1 月 21 日正式决议，前后仅用 44 天
- **Content**: 1984 年 12 月 9 日：中科院院士王梓坤教授产生设节想法并告知《北京晚报》；12 月 10 日：《北京晚报》刊出《王梓坤校长建议开展尊师重教月活动》；12 月 15 日：北京师范大学钟敬文、启功、王梓坤、陶大镛、朱智贤、黄济、赵擎寰七位教授联名正式提议；1985 年 1 月 11 日：国务院向全国人大常委会提出确定每年 9 月 10 日为教师节的议案；1985 年 1 月 21 日：第六届全国人民代表大会常务委员会第九次会议正式决议通过（Fact IDs: F006, F007, F008）
- **Images (binding)**: art_desk_lamp.png
- **Composition**: 上方横跨黑板的 5 节点粉笔阶梯接力轴 + 下左七位联名教授手写名单黑板牌 + 下右温暖台灯插画

#### Slide 06 - 1985 年首届庆典，与 2026 年当届主题

- **Audience move**: 将 1985 年第一个教师节的历史温度与 2026 年第 42 个教师节的当下主题连成跨越 42 年的回响
- **Relationships**: contrast — 1985 首届教师节实况（慰问信、万人大会、11,871 表彰）与 2026 第 42 届官方主题形成起点与今朝的呼应
- **Rhythm**: dense
- **Title**: 1985 首届回响，与 2026 当届主题
- **Core message**: 从 1985 年首届万人大会与 11,871 项省级表彰，到 2026 年第 42 个教师节“大力弘扬教育家精神，共筑尊师重教风尚”，尊师之风已延续 42 载
- **Content**: 1985 年 9 月 10 日首届教师节：时任国家主席李先念向全国教师发慰问信祝贺；首都召开万人庆祝大会；全国 20 个省市共表彰 11,871 个省级优秀教师集体和个人。2026 年 9 月 10 日第 42 个教师节：教育部办公厅印发通知，确定当届官方主题为“大力弘扬教育家精神，共筑尊师重教风尚”（Fact IDs: F001, F010）
- **Motion suggestion**: Morph from P05 — 1985 年 1 月 21 日决议勋章与粉笔弧线平滑演进为 1985→2026 四十二年连桥
- **Composition**: 左栏 1985 首届三大历史数字与事件板 + 中央“42 载”粉笔时间连桥 + 右栏 2026 官方主题大字粉笔花框

### Part 2: 二 · 今天有多少老师

#### Slide 07 - 二 · 今天有多少老师？2025 全国教育图景

- **Audience move**: 黑板翻面切入第二板块，用教育部 2025 统计公报的三个宏观巨数直观感知全国教师队伍的体量
- **Relationships**: membership — 全国专任教师 1,870.10 万、学历教育在校生 2.80 亿、各级各类学校 44.07 万所共同构成 2025 教育大盘，义务教育 1,069.76 万教师居核心基座
- **Rhythm**: anchor
- **Title**: 二 · 今天有多少老师？
- **Core message**: 2025 年全国共有 1,870.10 万名专任教师，在 44.07 万所学校里托举着 2.80 亿名在校学生
- **Content**: 教育部《2025 年全国教育事业发展统计公报》核心总量：全国专任教师 1,870.10 万人；各级各类学历教育在校生 28,040.43 万人（约 2.80 亿）；各级各类学校 44.07 万所；其中义务教育阶段专任教师 1,069.76 万人、在校生 15,687.63 万人（Fact IDs: F013, F021）
- **Images (binding)**: cover_chalkboard_bg.jpg
- **Composition**: 全出血黑板底图配柔和暗绿遮罩 + 顶部第二栏粉笔报头 + 三列超大粉笔黄/天蓝/珊瑚数字碑 + 底部义务教育基座注释带

#### Slide 08 - 分学段教师分布：七个学段谁最庞大？

- **Audience move**: 从总量拆进七个学段，一眼看清小学与初中构成了全国教师队伍的绝对主体，同时保持严谨统计口径
- **Relationships**: order — 按规模降序排列 2025 年七个学段专任教师人数，并与全国总数说明 0.68 万人的统计差额
- **Rhythm**: dense
- **Title**: 1,870.10 万老师都在哪里教书？
- **Core message**: 小学（645.82 万）与初中（423.95 万）合计超千万，占全部专任教师近六成；七学段合计 1,869.42 万，与总数差额 0.68 万含其他学校教师
- **Content**: 2025 年七学段专任教师（万人）：小学 645.82、初中 423.95、学前教育 261.26、普通高中 237.20、高等教育 222.36、中等职业教育 70.32、特殊教育 8.51。关键解读：义务教育阶段合计 1,069.76 万；小学/初中/普高生师比分别为 15.76:1、13.00:1、12.81:1。严谨口径提示：七学段分学段合计 1,869.42 万人，与全国总数 1,870.10 万人相差 0.68 万人（公报另含工读学校等其他学校教师），不得混写为等于总数（Fact IDs: F013, F014, F015, F016, F017, F018, F019, F020, F021）
- **Native-ready**: teachers-by-tier-chart=yes
- **Motion suggestion**: Morph from P07 — P07 的 1,870.10 万大数与第二板块章印平滑缩小锚定至 P08 右上角统计卡片
- **Composition**: 左侧 7 学段粉笔风原生柱状图 + 右侧三层解读卡（义务教育占比、三学段生师比、0.68 万差额口径说明）

#### Slide 09 - 学历结构：四学段本科率与两项独立口径

- **Audience move**: 呈现基础教育与职教教师高学历化的同时，示范负责任的数据素养——把不同统计口径清晰隔离
- **Relationships**: contrast — 四个统一按“本科及以上”统计的学段放进主图横向比较；学前“专科及以上”与中职“双师型”因口径不同单列对照卡
- **Rhythm**: dense
- **Title**: 学历结构：四个可比学段，与两项独立口径
- **Core message**: 普通高中、中职与初中本科及以上教师比例均超 95%，小学达 85.30%；学前专科率与中职“双师型”比例口径独立，不可并入主图
- **Content**: 四学段本科及以上学历比例（统一口径，原生条形图）：普通高中 99.47%、中等职业教育 97.59%、初中 95.51%、小学 85.30%。两项非同口径独立指标卡：其一，学前教育专任教师中专科及以上学历比例 96.05%（统计起点为专科，不可与本科率并列一组）；其二，中等职业教育“双师型”专任教师占专业（技能）课程专任教师比例 57.49%（分母为专业技能课教师，属实践师资口径）（Fact IDs: F022, F023, F034, F035, F036）
- **Native-ready**: bachelor-share-chart=yes
- **Motion suggestion**: Morph from P08 — 图表主画框与板块标题饰线平滑切换为横向四学段本科率条形图与右侧口径隔离栏
- **Composition**: 左栏 4 学段原生横向条形图（清晰标注“本科及以上”口径）+ 右栏虚线粉笔隔离带与两张独立口径卡

#### Slide 10 - 世界教师日与五国教师节日期对照

- **Audience move**: 将目光从中国教室投向世界，发现各国都用自己的文化记忆为教师定下一个专属日子
- **Relationships**: contrast — 联合国教科文组织 10 月 5 日世界教师日作为国际基准，与中国、印度、韩国、美国、泰国五国日期与纪念缘由并置对照
- **Rhythm**: dense
- **Title**: 走出教室看世界：各国的教师节
- **Core message**: 联合国自 1994 年起将 10 月 5 日定为世界教师日，而各国多以教育立法、先贤诞辰或开学节点确立本国教师节
- **Content**: 世界教师日（UNESCO）：每年 10 月 5 日，1994 年设立，纪念 1966 年国际劳工组织/联合国教科文组织《关于教师地位的建议》通过。五国对照表：中国（9 月 10 日，1985 年全国人大常委会决议，新学年伊始）；印度（9 月 5 日，1962 年起纪念学者、第二任总统拉达克里希南诞辰）；韩国（5 月 15 日，1965 年起定于世宗大王诞辰日）；美国（5 月第一个整周的星期二，1985 年起由 NEA 确定）；泰国（1 月 16 日，源于 1945 年《教师法》公布，1957 年首办）（Fact IDs: F008, F024, F025, F026, F027, F028）
- **Native-ready**: world-teachers-day-table=yes
- **Images (binding)**: art_globe_books.png
- **Composition**: 左侧 5 行深绿粉笔原生对照表 + 右上 UNESCO 10 月 5 日专题卡片 + 右下地球仪与书本插画

### Part 3: 三 · 尊师传统与致敬

#### Slide 11 - 程门立雪：《宋史·杨时传》中的四十岁求学

- **Audience move**: 放慢节奏，以“雪夜立门”的画意与史书原句唤起对“求道尊师”的深沉共鸣
- **Relationships**: order — 拜谒程颐（年四十）→ 遇师瞑坐侍立不去 → 程颐醒后门外雪深一尺的完整叙事瞬间
- **Rhythm**: breathing
- **Title**: 程门立雪：四十岁仍立于门外一尺雪中
- **Core message**: 程门立雪不是稚童听训，而是四十岁的杨时与游酢在洛阳敬待程颐小憩、门外积雪一尺而不扰的求道之敬
- **Content**: 出处：《宋史·杨时传》。原句简体转写：“（杨时）又见程颐于洛，时盖年四十矣。一日见颐，颐偶瞑坐，时与游酢侍立不去。颐既觉，则门外雪深一尺矣。”三处易被忽略的史实细节：杨时其时已年近四十、与同门游酢并立门外、因不忍惊扰先生小憩而非刻意受罚（Fact IDs: F033）
- **Images (binding)**: art_snow_gate.png
- **Composition**: 左侧大尺度庭院飞雪粉笔画意区 + 右侧竖排装饰粉笔括弧、史书原句诵读板与三枚史实注脚

#### Slide 12 - 古籍里的师道：《论语》与韩愈《师说》

- **Audience move**: 从一段典故扩展为两千年的师道精神坐标——从孔子论“学无常师”到韩愈界定“传道、受业、解惑”
- **Relationships**: membership — 四条可核出处的古籍原句（《论语》两则、韩愈《师说》两则）共同勾勒中国传统师道核心
- **Rhythm**: dense
- **Title**: 写在竹简与粉笔间的四句师道
- **Core message**: 从《论语》的谦学自省到韩愈《师说》的“传道、受业、解惑”与“道之所存，师之所存”，尊师敬的是道，更是点燃思想的人
- **Content**: 1. 《论语·述而》第二十二章：“子曰：三人行，必有我师焉。择其善者而从之，其不善者而改之。” 2. 《论语·为政》第十一章：“子曰：温故而知新，可以为师矣。” 3. 韩愈《师说》开篇：“古之学者必有师。师者，所以传道、受业、解惑也。” 4. 韩愈《师说》：“是故无贵无贱，无长无少，道之所存，师之所存也。” 底部校勘小注：底本均转写为规范简体、原字词不改；韩愈原文作“受业”（接受学业），不改作“授业”（Fact IDs: F029, F030, F031, F032）
- **Motion suggestion**: Morph from P11 — 第三板块章印与粉笔典籍括弧平滑延展为四方古籍原句黑板牌
- **Composition**: 2×2 非对称诗意黑板牌匾（上排《论语》双则、下排《师说》双则，配不同粉笔彩线与章节章）+ 底部校勘小贴条

#### Slide 13 - 不放假的九月十日，把谢意写进日常

- **Audience move**: 把历史、数据与古籍归拢到今天教室里的三个微小行动，留下余韵悠长、温暖落地的黑板报尾声
- **Relationships**: membership — 三件日常小事（说一句具体致谢、给一次认真回应、写一张手写小卡）构成教师节行动倡议，下方附权威资料索引
- **Rhythm**: anchor
- **Title**: 不放假的九月十日，把谢意写进日常
- **Core message**: 最好的教师节礼物不在隆重仪式里，而在平时课堂上的一句具体感谢、一次认真回应与一封手写心意
- **Content**: 致敬倡议三件小事：01 说一句具体的感谢（记住老师讲过的某道题或某句鼓励）；02 给课堂一次专注回应（认真听讲、完成作业是最踏实的礼物）；03 写一张手写粉笔卡（把平时不好意思开口的话落在纸上）。底部权威资料总览：中华人民共和国教育部（教师节专题、第 42 个教师节通知、2025 年全国教育事业发展统计公报）、UNESCO 与印/美/泰/韩官方教育发布、《论语》《师说》《宋史·杨时传》（Fact IDs: F001, F011, F013）
- **Images (binding)**: cover_chalkboard_bg.jpg, art_carnation_card.png
- **Composition**: 全出血黑板底图 + 左栏三件小事粉笔清单卡 + 右侧康乃馨与爱心信封手绘插画 + 底部齐整权威资料来源条

## Forbidden

- Never print internal fact IDs (F001–F099) or source filenames in any slide SVG, table cell, or speaker note (user)
- Never generate or replace images with AI — reuse only the 7 existing chalkboard assets (user)
- Never alter "受业" to "授业" when quoting Han Yu's 《师说》 (user)
- Never merge preschool junior-college+ (96.05%) or secondary-vocational dual-qualified (57.49%) ratios into the 4-tier bachelor+ bar chart (user)
