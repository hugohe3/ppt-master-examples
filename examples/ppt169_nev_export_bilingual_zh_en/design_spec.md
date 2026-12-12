<!-- ppt-master-schema: design-spec/v1 -->
# nev_export_bilingual_zh_en_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | nev_export_bilingual_zh_en_v2 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 15 |
| Primary Language | zh-CN |
| Target Audience | 一半中国同事(产业研究、销售与战略)、一半海外合作伙伴(经销商与合资方);双方都熟悉汽车行业,但对中国统计口径、企业口径与政策细节的掌握程度不同 |
| Communication Intent | 先用公开数据说明 2025 年中国新能源汽车出海的规模与结构;再解释关税与本地化如何改变出海方式;最后对齐 2026 年双方可共同判断的方向。报告与解释优先,不做投资建议 |
| Desired Audience Outcome | 中外双方能用同一套口径明确的数字描述 2025 年出海格局,能说出关税与海外建厂之间的因果关系,并对“增量重心从整车出口转向海外生产”形成共识 |
| Core Message / Ask / Action | 2025 年中国新能源汽车出口翻倍至 261.5 万辆(中汽协口径),但增长方式已从“卖整车”转向“在当地造车、建网络”;2026 年的增量要靠海外产能与价格承诺机制 |
| Delivery Context | 主要为有主讲人的 30 分钟双语行业例会现场讲解(投影);次要为会后中外双方各自独立阅读的简报材料 |
| Artifact Afterlife | 作为双方共享的事实基线与后续合作讨论的引用材料,需要可追溯到来源机构、年份与原始公开链接 |
| Reading Mode | balanced |
| Content Strategy | 平衡默认(按本简报沟通目标组织公开调研事实,保留全部实质数据与口径限定,严格以 sources/ 核验记录为准,不引入调研之外的数字;编者分析框架明确标注「整理 / Compiled」) |
| Design Style | 自由设计(free_design,阶段 1 与阶段 2 确认均由任务委派显式授权)——「双语公报 / Bilingual Gazette」数据新闻式栅格公报,中文主行与英文副行成对分层 |
| AI Image Acquisition Path | auto (沿用既定核验生成的 3 幅经济学人风格扁平编辑插画,本轮不重新调用生图接口) |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 显式委派要求(全 15 页双语讲稿,先中文段后英文段) |
| Custom Animations | enabled — 显式委派要求(对象级方向擦除、核心数字强调、背景弱化 dim、交互点击触发器与 ≥4 组跨页确定性 Morph) |
| Narration Audio | disabled — 工作流默认值(本轮不生成旁白音频) |
| Created Date | 2026-12-12 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 上 56 / 下 64 / 左右 72;底部 64 含常驻双语来源条(y=656..720) |
| Content Area | x 72–1208(宽 1136),y 56–656(高 600) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: briefing, pyramid
- **Mode Behavior**: 每一部分的首页先给一句可引用的判断句(pyramid 的结论先行),部分内的页面按 briefing 的等权可扫读方式铺开事实与口径,标题写成判断而非话题词;结尾把四个部分的判断收束为双方可共同使用的议题与公开出处,不做投资建议。
- **Visual style**: custom
- **Visual Style References**: data-journalism, swiss-minimal, editorial
- **Visual Style Behavior**: 以 data-journalism 负责多栏证据密度、原生图表/表格、微型图注与常驻来源条;swiss-minimal 负责 12 栏硬栅格、清晰留白、零阴影与 0px 公报硬边,使同页双语不靠孤立语言框分区而靠栅格、细规则线与精准几何轮廓分层;editorial 负责中文衬线标题与拉丁衬线副标题的层级互文、细规则线与边注。中文主行与英文副行永远上下成对,英文行以更小字号与次级文字色紧贴中文行下缘;有语义职责的导航、流程、括号、决策菱形与切角面板以克制的 Office 原生几何承载。
- **Theme**: 出海年鉴——用公报式栅格承载两种语言,同一栏里中文在上、英文在下,数字、口径与公开出处常驻可引用;跨页以口径锚定条、本地化进程箭头与关税转化条维持视觉连续性
- **Tone**: 克制、可核查、供双方引用;不渲染胜利叙事,也不淡化壁垒

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 页面主底,公报纸感 |
| Secondary background | #F2F4F7 | 数据面板、口径框与切角注记板的底 |
| Primary | #0E3A66 | 海军深蓝——中文标题、栅格主线、表格表头、结构性文字 |
| Accent | #D4541E | 信号橙——关键数字、增长方向与当页单一主焦点 |
| Secondary accent | #2E7D8F | 海外青蓝——第二数据序列、海外产能与补能网络 |
| Body text | #1B2430 | 深墨——中文正文 |
| Secondary text | #5C6673 | 石板灰——英文副行、注释、图注、页脚来源 |
| Divider | #D8DEE6 | 分栏细线、表格边线 |
| Surface | #FAFBFC | 抬升表面,比 secondary background 更浅 |
| Grid | #E8ECF1 | 图表发丝网格线,比 divider 更浅 |
| Positive | #2E7D32 | 同比增长、正向变化 |
| Negative | #C62828 | 同比下降、税率与壁垒 |
| Warning | #F57C00 | 未生效、待确认机制(价格承诺 MIP) |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: editorial, minimalist-swiss
- **Visual**: 扁平矢量编辑插画——只用简化的几何体块与 1.5px 轮廓表现滚装码头、厂房与充电阵列,平面无渐变,单一光源方向的浅色块面,不含任何真实品牌标识、车标与文字
- **Mood**: 克制的行业年鉴插图,像《经济学人》图表页旁的说明插画,而非广告主视觉
- **Image Rendering Behavior**: 由 editorial 负责杂志信息图的体块归纳与说明性构图,由 minimalist-swiss 负责大留白、硬边缘与近零装饰;线条为等宽 1.5px 深蓝轮廓,质感为纯平色块与 8% 主色薄阴影,深度靠体块重叠而非渐变,材质统一为哑光纸面,情绪安静、可引用。

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 衬线/公报权威 | SimSun | Cambria | serif |
| Body | 无衬线/屏幕可读 | Microsoft YaHei | Cambria | sans-serif |
| En title | 衬线/拉丁副标题 | Cambria | Cambria | serif |
| En body | 衬线/拉丁副行与数据标签 | Cambria | Cambria | serif |
| Display | 衬线/封面大字与超大数字 | SimSun | Cambria | serif |
| Kpi | 衬线/等高数字指标 | Cambria | Cambria | serif |

- **Typography upgrade (Reference)**: 若目标机确认安装思源宋体 Source Han Serif,可将中文标题由 SimSun 升级为 Source Han Serif SC;未确认前保持 SimSun。
- **Title stack**: SimSun
- **Body stack**: Microsoft YaHei
- **En title stack**: Cambria
- **En body stack**: Cambria
- **Display stack**: SimSun
- **Kpi stack**: Cambria
- **Role rationale**: 双语同页使英文标题副行(`en_title`)、英文正文副行(`en_body`)与等高数字指标(`kpi`)成为全卷高频复现角色,全卷仅使用 SimSun、Microsoft YaHei 与 Cambria 三个字族,避免中文面渲染西文数字导致字宽与基线漂移。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Annotation | 17 |
| Display | 64 |
| Kpi | 48 |
| Lead | 26 |
| Footnote | 14 |
| En title | 24 |
| En body | 18 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 左上双语判断句 → 右侧或下方原生数据证据(图表/表格/核心数字)→ 底部常驻双语来源条;同一栏内永远中文在上、英文在下,读者选定语言后只需垂直扫视
- **Composition tendency**: 12 栏硬栅格上的双语成对分层;每页一个焦点证据对象或核心数字,辅以语义明确的公报几何(章节标牌、切角注记板、进程燕尾、括号归组、政策菱形)
- **Cross-page continuity**: 常驻页眉细规则线、右上角双语部分索引、底部来源条(机构 + 年份 + 页码);通过口径锚定条(P03→P04→P05)、核心数字(P05→P06)、本地化支柱标带(P09→P10→P11)与关税/价格承诺转化条(P12→P13)形成确定性跨页 Morph
- **Spacing posture**: variable by page rhythm——dense 页以高信息密度图表/表格居中展开,breathing 页留出大尺度论证轴与清晰空白
- **Spacing anchors**: 页边距 72px;块间距 28px;栏间距 32px;圆角 0px(公报硬边);正文行距 32px

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/chunk-filled/ship.svg | 整车出口、滚装运输、出海总量 |
| icons/chunk-filled/factory.svg | 海外工厂、本地生产、产能 |
| icons/chunk-filled/truck.svg | 商用车与物流、交付 |
| icons/chunk-filled/plug.svg | 充电与补能网络 |
| icons/chunk-filled/globe.svg | 目的市场、区域分布 |
| icons/chunk-filled/map-pin.svg | 具体国家与工厂所在地 |
| icons/chunk-filled/chart-bar.svg | 数量对比与排名 |
| icons/chunk-filled/chart-line.svg | 年度序列与增速 |
| icons/chunk-filled/table.svg | 口径对照与企业对照 |
| icons/chunk-filled/percent.svg | 税率、占比、同比 |
| icons/chunk-filled/shield-check.svg | 合规、价格承诺、准入 |
| icons/chunk-filled/circle-exclamation.svg | 壁垒、风险与未生效事项 |
| icons/chunk-filled/circle-checkmark.svg | 已落地事实与已投产 |
| icons/chunk-filled/calendar.svg | 生效日期与时间表 |
| icons/chunk-filled/coin.svg | 投资额与均价 |
| icons/chunk-filled/building.svg | 企业主体与机构 |
| icons/chunk-filled/target.svg | 2026 目标与展望 |
| icons/chunk-filled/arrow-trend-up.svg | 增长方向 |
| icons/chunk-filled/link.svg | 公开出处与链接引用 |
| icons/chunk-filled/arrow-up-right-from-square.svg | 外部公开来源跳转提示 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | chart | donut_chart | 2025 年汽车出口总量中新能源与传统燃料的构成比例 |
| P05 | chart | column_chart | 2022–2025 年新能源汽车出口量的逐年台阶式变化 |
| P06 | table | comparison_matrix | 中汽协与乘联分会两套 2025 年新能源出口统计口径的维度对照 |
| P07 | chart | horizontal_bar_chart | 2025 年前三大汽车出口目的国的出口量对比 |
| P08 | table | metric_table | 五家代表企业 2025 年出口量、同比与集团总销量/落点对照 |
| P10 | table | record_table | 四个已落地海外基地的国别、时间、产能与投资就业记录 |
| P12 | chart | horizontal_bar_chart | 美国 301 与欧盟分企业叠加 10% 基准后的综合电动汽车关税对比 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_port_roro.jpg | 1920×1920 | 1:1 | 封面主视觉:出海的实体场景锚点 | Illustration | 右侧竖幅插画与左侧浅灰双语公报标题栏相接,外缘辅以信号橙括号标界 | adaptive | ai | Generated | 简化几何体块的滚装码头:一艘侧视滚装船、三层车辆甲板轮廓、岸边两台岸桥与整齐排列的无标识乘用车块;深蓝主色体块 + 暖橙单点强调;无任何品牌标识、车标、文字与人物 | none | hero_page |
| local_plant.jpg | 1264×848 | 1.49:1 | 本地化部分首页:说明“在当地造车”的场景 | Illustration | 右上栏说明性插画,与左栏双语主判断并列,下方承接三步进程燕尾带 | adaptive | ai | Generated | 简化几何体块的整车工厂:长条厂房轮廓、两座焊装车间体块、屋顶光伏条纹、厂前三辆无标识整车与一列集装箱;深蓝轮廓 + 青蓝屋面;无品牌标识与文字 | none | local |
| charging_array.jpg | 1376×768 | 1.79:1 | 充电与售后网络页:补能网络的视觉锚点 | Illustration | 下半幅左中区域横向插画,上方承接欧洲/美洲/亚太三地闪充站数字与 6000 座总量,右侧承接落地难点注记 | adaptive | ai | Generated | 简化几何体块的公共快充站阵列:六根等距充电桩剪影、顶棚横板、两辆无标识车辆侧视轮廓、地面标线;深蓝轮廓 + 暖橙充电指示点;无品牌标识与文字 | none | local |

## IX. Content Outline

### Part 0: 开篇 Opening

#### Slide 01 - 封面 Cover

- **Audience move**: 从“又一份出口数据汇报”→ 立刻知道本场要讲的是出海方式的结构切换,而不只是总量数字
- **Relationships**: 标题与副标题为 parent(主题与年度范围);中文主行与英文副行为 link(同一内容的双语对译);钩子判断句与副标题为 contrast(数量翻倍 vs 增长方式转变)
- **Cover impact**: 钩子为“出口翻倍，但增长方式变了 / Exports doubled — the growth model changed”(binding 的是这句判断,构图可改)
- **Composition**: 左侧浅灰公报标题栏配刊头标牌、双语主标题、切角钩子框与口径元数据,右侧配滚装码头插画与括号标界;底部通栏双语来源条
- **Title**: 中国新能源汽车出海 2025 / China's NEV Exports 2025
- **Core message**: 2025 年出口翻倍,但真正的变化是从卖整车转向在当地造车
- **Content**: 刊头“2025 行业公报 · 公开数据 / INDUSTRY GAZETTE · PUBLIC DATA” · 主标题中英并置 · 钩子判断句(中英成对) · 口径说明“中汽协为主，乘联分会并列标注 · 15 页 / CAAM primary, CPCA shown alongside · 15 slides” · 日期 2026-12
- **Images**: cover_port_roro.jpg
- **Motion suggestion**: 刊头与双语标题先进场,钩子判断句方向擦除展开,插画淡入到位,元数据最后显现;来源条静止
- **Fact IDs**: F001, F002

#### Slide 02 - 本次简报的四个部分 Agenda

- **Audience move**: 从不知道信息顺序 → 清晰掌握四个部分各回答什么问题以及四段递进逻辑
- **Relationships**: 四个部分为 order(规模与口径 → 市场与企业 → 本地化 → 壁垒与展望);每个部分名与其核心问句为 parent
- **Composition**: 上方一句双语导语,下方四栏等宽章节模块由左向右以方向箭头依次串联,每栏配章节标牌、双语标题、核心问句与页码范围
- **Title**: 本次简报的四个部分 / Four Parts of This Briefing
- **Core message**: 从规模到方式再到规则,四个部分逐层回答四个关键问题
- **Content**: 01 规模与口径 Scale & Calibres(P03–P06):出口了多少，按谁的口径 / How many, and by whose count? · 02 市场与企业 Markets & Players(P07–P08):卖到哪里，谁在领跑 / Where they go, and who leads · 03 本地化 Localization(P09–P11):为何转向当地造车与建网 / Why local plants & networks · 04 壁垒与展望 Barriers & Outlook(P12–P15):规则怎么变，2026 怎么看 / Rules changing, 2026 outlook
- **Motion suggestion**: 导语先进场,四栏及串联箭头按 01→04 依次从左向右擦除显现

### Part 1: 规模与口径 Scale & Calibres

#### Slide 03 - 先说口径:本简报怎么读 How to Read the Numbers

- **Audience move**: 从“中国的出口数字总是对不上”→ 明确本简报的三套来源口径、各自用途与不混用原则
- **Relationships**: 三个口径实体为 contrast(中汽协 / 乘联分会 / 乘联分会整车与均价);口径规则与后续全卷数据为 parent;底部口径锚定条与 P04 为 link(延续主口径)
- **Composition**: 上方一句双语判断与「整理 / Compiled」标注,中段三张切角口径档案板并列,下方配政策菱形规则条与通往 P04 的中汽协主口径锚定条
- **Title**: 先说口径：同一年有两个“新能源出口”数字 / Two Calibres, One Year
- **Core message**: 本简报以中汽协口径为主,乘联分会口径并列标注,不做相加与折中
- **Content**: 本页为整理页(整理 / Compiled)· 中汽协 CAAM:2025 年新能源出口 261.5 万辆(+103.7%),本简报主口径 · 乘联分会 CPCA:同年新能源出口 343 万辆(+70%),统计范围更宽,并列标注 · 整车目的国与均价:乘联分会崔东树整车口径(含燃油车),2025 均价 1.6 万美元 · 使用原则:不相加、不折中,每页底部常驻机构与年份来源条
- **Fact IDs**: F002, F008, F009, F006
- **Motion suggestion**: 判断句先进场,三张口径板依次呈现,菱形规则条擦除展开;底部中汽协口径锚定条为延续至 P04 的 Morph 候选

#### Slide 04 - 2025 年出口总量与构成 2025 Volumes

- **Audience move**: 从模糊的“中国出口很多车”→ 记住 709.8 万辆总量中新能源 261.5 万辆(+103.7%),且增量全部来自新能源
- **Relationships**: 总量与两个分项为 parent(709.8 = 261.5 + 448.3);新能源与传统燃料增速为 contrast(+103.7% vs −2%);主口径锚定条承接 P03 并延续至 P05(link)
- **Composition**: 顶部承接来自 P03 的中汽协口径锚定条;左侧原生环形构成图与中心 709.8 总量,右侧三组双语数据条目配切角占比总结板
- **Title**: 总量 709.8 万辆，增量全部来自新能源 / All the Growth Came from NEVs
- **Core message**: 2025 年汽车出口 709.8 万辆中新能源占 261.5 万辆,传统燃料同比下降 2%
- **Content**: 汽车出口总量 709.8 万辆,同比 +21.1%(中汽协,2026 年 1 月发布) · 新能源汽车 261.5 万辆,同比 +103.7%,占比约 36.8%(由前两项计算) · 传统燃料汽车 448.3 万辆,同比 −2%,占比约 63.2% · 结论:传统燃料微降,新能源是 2025 年唯一增长引擎
- **Visualization**: 原生环形构成图 `export-mix-donut`,两段为新能源 261.5 万辆(36.8%)与传统燃料 448.3 万辆(63.2%),中心标注总量 709.8 万辆;Native-ready `export-mix-donut=yes`
- **Fact IDs**: F001, F002, F003
- **Motion suggestion**: 中汽协口径锚定条自 P03 原地 Morph 到位;环形图扇形显现,总量、新能源、传统燃料依次入场,其中新能源 261.5 万辆与 +103.7% 获焦点强调,切角占比板收尾;口径锚定条延续至 P05

#### Slide 05 - 四年台阶 Four-Year Step Change

- **Audience move**: 从“出口匀速增长”→ 看清 2024 年近乎走平(+6.7%)、2025 年翻倍(+103.7%)的两级台阶结构
- **Relationships**: 四个年度值为 order(2022→2023→2024→2025);2024 平台与 2025 跃升为 contrast(+6.7% vs +103.7%);2025 焦点数字块与 P06 构成跨页衔接(link)
- **Composition**: 顶部承接自 P04 的口径锚定条;左三分之二为原生四年柱状图(2025 柱信号橙高亮),右栏上方配楔形注记呼出框与条纹加速箭头,下方配独立 261.5 万辆焦点数字卡
- **Title**: 不是匀速，是两级台阶 / Not Steady Growth, but Two Steps
- **Core message**: 新能源出口自 2022 年 67.9 万辆攀升至 2025 年 261.5 万辆,2024 年平台后在 2025 年翻倍
- **Content**: 2022 年 67.9 万辆(中汽协,发改委引述;同年汽车总出口 311.1 万辆) · 2023 年 120.3 万辆 · 2024 年 128.4 万辆(2023→2024 仅约 +6.7%,计算值) · 2025 年 261.5 万辆(同比 +103.7%) · 两级台阶:先上 120 万平台,再跃上 260 万台阶
- **Visualization**: 原生年度柱状图 `nev-export-series`,类别为 2022/2023/2024/2025,值为万辆(67.9/120.3/128.4/261.5);Native-ready `nev-export-series=yes`
- **Fact IDs**: F005, F004, F002
- **Motion suggestion**: 口径锚定条自 P04 Morph 到位;四年柱图向上擦除升起,261.5 万辆焦点数字显现并触发强调效果,台阶呼出框最后揭示;261.5 万辆焦点数字块作为延续至 P06 的 Morph 候选

#### Slide 06 - 同一年,两个数字 Same Year, Two Numbers

- **Audience move**: 从“数字打架”困惑 → 通过结构化对照表一眼看懂中汽协与乘联分会为何相差 81.5 万辆,并记住同期均价下滑
- **Relationships**: 261.5 万辆与 343 万辆为 contrast(不等关系与口径维度对照);出口量增与均价从 1.8 万降至 1.6 万美元为 overlap(同批出口的量价两面)
- **Composition**: 上半幅左侧承接自 P05 Morph 到位的 CAAM 261.5 万辆焦点块、中置不等号、右侧 CPCA 343 万辆对照块;中段全宽原生双语口径对照表;底部配均价下滑箭头注记条
- **Title**: 261.5 还是 343 万辆，取决于谁在统计 / It Depends Who Is Counting
- **Core message**: 口径差异源于统计范围而非数据矛盾,引用须带机构名;同期整车均价从 1.8 万降至 1.6 万美元
- **Content**: 中汽协 CAAM:2025 年新能源出口 261.5 万辆,同比 +103.7%,汽车企业新能源整车出口,全卷主口径 · 乘联分会 CPCA:同年 343 万辆,同比 +70%,范围更宽(含更广新能源与混动类别),并列标注 · 两者不相加、不折中 · 同期整车出口均价 1.6 万美元(2024 年 1.8 万美元):量增价减
- **Visualization**: 原生语义对照表 `calibre-compare-table`,列为对比维度 / 中汽协 CAAM / 乘联分会 CPCA,行覆盖 2025 出口量、同比增速、统计范围与简报用法;Native-ready `calibre-compare-table=yes`
- **Fact IDs**: F002, F009, F008
- **Motion suggestion**: P05 的 261.5 万辆数字块 Morph 至本页左上,CPCA 343 万辆与不等号依次出现,对照表向下擦除展开,底部均价下滑条最后进场

### Part 2: 市场与企业 Markets & Players

#### Slide 07 - 目的地换位 The Map Has Shifted

- **Audience move**: 从“中国车主要卖去俄罗斯”的旧印象 → 明确 2025 年墨西哥以 62.52 万辆首超俄罗斯登顶,前三名差距不到 6 万辆
- **Relationships**: 三个目的国为 order(出口量降序);墨西哥与俄罗斯为 contrast(首次易位);第四至第六位为 membership(紧随梯队但无确切数值不作图)
- **Composition**: 上方双语判断与“#1 新首位”标牌;中段左侧原生横向条形图对比前三目的国,右侧以左括号归组三地所属大区;下方切角注记板说明第 4–6 位与整车口径提示
- **Title**: 第一目的国换成了墨西哥 / Mexico Took the Top Spot
- **Core message**: 2025 年墨西哥以 62.52 万辆首次超过俄罗斯成为第一目的国,前三名差距不到 6 万辆
- **Content**: 墨西哥 62.52 万辆(北美,首次登顶) · 俄罗斯 58.27 万辆(独联体,居第二) · 阿联酋 57.2 万辆(中东,居第三) · 第四至第六位为英国、巴西、沙特(调研未提供确切数值,不作图) · 口径提示:本页为乘联分会崔东树整车出口统计,含燃油车
- **Visualization**: 原生横向条形图 `destination-top3`,类别为墨西哥 Mexico / 俄罗斯 Russia / 阿联酋 UAE,值为 62.52 / 58.27 / 57.2 万辆;Native-ready `destination-top3=yes`
- **Fact IDs**: F006, F007
- **Motion suggestion**: 切入第二部分推入转场;判断句与首位标牌先进场,横向条形图向右擦除伸出,大区括号与标签显现,底部口径与梯队注记收尾

#### Slide 08 - 谁在卖:五家企业 Who Is Exporting

- **Audience move**: 从模糊的品牌印象 → 清楚区分“出口量第一(奇瑞 134.4 万)”与“增速第一(比亚迪 +145%)”,掌握五家头部车企量级差
- **Relationships**: 五家车企为 order(按 2025 出口量降序);奇瑞量第一与比亚迪增速第一为 contrast;出口量与集团总销量/欧洲落点为 parent
- **Composition**: 上方双语导语配两枚切角焦点指标签(量第一 vs 增速第一);中段通栏原生五家企业指标表;下方补充上汽通用五菱 26.7 万辆(+128.6%)与 MG 欧洲亮点
- **Title**: 量第一与增速第一不是同一家 / The Largest Is Not the Fastest
- **Core message**: 奇瑞以 134.4 万辆稳居出口第一,比亚迪以 +145% 增速首破百万辆大关
- **Content**: 奇瑞 Chery:2025 出口 134.4 万辆,同比 +17.4%,集团总销量 280.6 万辆 · 上汽 SAIC:出口 107.1 万辆,集团总销量 450.7 万辆,MG 品牌欧洲销量 30 万辆以上(同比接近 +30%) · 比亚迪 BYD:海外销量 104.96 万辆,同比 +145%,集团总销量 460.2 万辆,出口占总销量约 23% · 长安 Changan:海外 63.7 万辆,同比 +18.9% · 长城 GWM:海外 50.6 万辆,同比 +11.7% · 补充:上汽通用五菱出口 26.7 万辆,同比 +128.6%(长安与长城调研未披露集团总销量,不臆造)
- **Visualization**: 原生语义指标表 `exporter-metrics`,列为企业 OEM / 2025 出口 Exports(万辆) / 同比 YoY / 集团总销量与亮点 Group & Highlights;Native-ready `exporter-metrics=yes`
- **Fact IDs**: F010, F011, F012, F013
- **Motion suggestion**: 导语与双焦点标签先进场,原生五家企业表格向下擦除展开,补充说明条最后显现

### Part 3: 本地化 Localization

#### Slide 09 - 从卖整车到当地造车 From Shipping to Building

- **Audience move**: 从把海外建厂视作普通扩张 → 理解本地化同时回应关税、交付与服务三大制约,并把目光聚焦到海外产能
- **Relationships**: 三步演进为 order(出口整车 → 当地生产 → 当地网络);关税约束与建厂为 link(因果);第二步与第三步分别引领 P10 与 P11(parent)
- **Composition**: 上半幅左侧双语判断与带条纹箭头的 2026 增量判断条(标明「整理 / Compiled」),右侧配整车工厂插画;下半幅三枚水平衔接的燕尾进程体展现三步演进
- **Title**: 建厂不是扩张动作，是回答三个问题 / Local Plants Answer Three Questions
- **Core message**: 本地化同时回答关税、交付与服务三个问题,2026 年增量重心转向海外产能而非纯整车出口
- **Content**: 本页分析框架为编者按调研事实整理(整理 / Compiled)· 第一步 出口整车 Shipping finished cars:受关税与运输成本直接约束 · 第二步 当地生产 Building locally:东南亚与拉美服务本地与区域市场,欧洲直接对冲关税并满足投资要求 · 第三步 当地网络 Local networks:充电与售后决定复购,投入大、回报周期长 · 核心判断:2026 年的增量更多来自海外产能,而非整车出口
- **Images**: local_plant.jpg
- **Motion suggestion**: 切入第三部分推入转场;三步燕尾依次从左向右进场后,第一步“出口整车”触发淡化弱化(dim)以突出第二步“当地生产”与第三步“当地网络”;第二步燕尾作为延续至 P10 的 Morph 候选

#### Slide 10 - 四个海外基地 Four Overseas Bases

- **Audience move**: 从泛化的“海外建厂”印象 → 记住泰国、巴西、匈牙利、西班牙四个基地的确切时间节点、产能与投资/就业规模
- **Relationships**: 四个基地为 membership(已落地的海外产能案例);欧洲两基地(匈牙利/西班牙)与东南亚/拉美两基地(泰国/巴西)为 contrast(对冲关税 vs 服务本地);顶栏支柱带承接 P09 并通往 P11(order)
- **Composition**: 上方左侧承接自 P09 Morph 到位的“二 当地生产”燕尾带、右侧双语战略导语与指向第三步的桥接箭头;中段通栏原生四基地记录表;下方双语注记补充匈牙利试产/初期产能与西班牙合资属性
- **Title**: 四个已落地的海外基地 / Four Bases on the Ground
- **Core message**: 泰国、巴西、匈牙利、西班牙四个基地分别承担服务本地市场与对冲欧洲关税两种使命
- **Content**: 泰国罗勇府(比亚迪):2024 年 7 月 4 日竣工投产,年产能约 15 万辆,同日下线第 800 万辆新能源车 · 巴西卡马萨里(比亚迪):2025 年 7 月 1 日首车下线,规划产能 15 万辆,投资 55 亿雷亚尔(约 71 亿元人民币),预计 2 万个就业岗位 · 匈牙利塞格德(比亚迪):投资 40 亿欧元(约 350 亿元人民币),最大年产能 30 万辆、初期约 15 万辆,2026 年 Q1 试产、Q2 量产,首款 Dolphin Surf · 西班牙巴塞罗那(奇瑞与埃布罗合资):2024 年 11 月 23 日投产首款 SUV S700,有望带来 1250 个当地就业岗位
- **Visualization**: 原生语义记录表 `overseas-plants`,列为基地与车企 Plant & OEM / 时间节点 Milestone / 年产能 Capacity / 投资与就业 Investment & Jobs;Native-ready `overseas-plants=yes`
- **Fact IDs**: F014, F015, F016, F017
- **Motion suggestion**: “二 当地生产”燕尾带自 P09 Morph 至顶部左栏;导语与桥接箭头显现,原生四基地表向下擦除展开,注记收尾;支柱燕尾带作为继续演进至 P11 的 Morph 候选

#### Slide 11 - 卖车之后:补能与售后 After the Sale

- **Audience move**: 从“车卖出去就结束”→ 记住 6000 座海外闪充站的明确区域拆分,并理解用地审批与跨行业协作为何拖慢落地
- **Relationships**: 欧洲 3000 / 美洲 2000 / 亚太 1000 为 membership(同属 6000 座计划);宏大建站计划与落地瓶颈为 contrast(投入意愿 vs 推进速度);顶栏“三 当地网络”燕尾带承接 P10(order)
- **Composition**: 上方承接自 P10 Morph 演进的“三 当地网络”青蓝燕尾带与双语导语;中段三地闪充站数字与双括号环抱的 6000 座总量并列;下方左侧为快充阵列横向插画,右侧为售后与基建落地难点面板
- **Title**: 6000 座闪充站，和它为什么慢 / 6,000 Fast-Charging Sites, and Why It Is Slow
- **Core message**: 海外补能已有明确量级规划(2026.03–2027.03 建 6000 座),但售后配套与基建审批决定真实落地节奏
- **Content**: 计划自 2026 年 3 月至 2027 年 3 月底在海外建成 6000 座闪充站:欧洲 3000 座 · 美洲 2000 座 · 亚太 1000 座(比亚迪李云飞,2026 年 7 月披露) · 落地难点:解决充电难与维修难须配套售后服务中心、零件仓库与充换电设施;基础设施投入大、回报周期长,用地审批与跨行业协作使进度常不及预期
- **Images**: charging_array.jpg
- **Motion suggestion**: 支柱燕尾带自 P10 Morph 转为“三 当地网络”;三区域数字依次上升显现,双括号 6000 总量缩放强调,快充插画淡入,难点面板最后展开

### Part 4: 壁垒与展望 Barriers & Outlook

#### Slide 12 - 两道关税墙 Two Tariff Walls

- **Audience move**: 从“听说欧美加关税”→ 准确对比欧盟叠加 10% 基准后的分级税负(最高 45.3%)与美国 301 条款一刀切 100% 税率
- **Relationships**: 欧盟分级叠加与美国统一 100% 为 contrast;七档综合税率为 order(从高到低直观比较);10% 基准与 7.8%–35.3% 反补贴税为 overlap(叠加关系);底部欧盟最高综合税负条与 P13 为 link(替代起点)
- **Composition**: 左侧七档综合税率原生横向条形图(美国 100% 与欧盟上汽 45.3%/未抽样 30.3%/吉利 28.8%/比亚迪 27.0%/特斯拉 17.8%/基准 10.0%)配底部欧盟最高综合税负 45.3% 独立转化条;右侧配两枚政策生效菱形与切角面板说明欧盟个别税率与美国 301 同批电池/光伏税率
- **Title**: 一道按企业分级，一道一刀切 / One Tiered, One Flat
- **Core message**: 欧盟自 2024-10-31 起在 10% 关税上叠加 7.8%–35.3% 反补贴税(最高 45.3%),美国自 2024-09-27 起将 EV 关税升至 100%
- **Content**: 欧盟确定性反补贴税(2024-10-31 生效,叠加 10% 进口关税):特斯拉 7.8%(综合 17.8%) · 比亚迪 17.0%(综合 27.0%) · 吉利 18.8%(综合 28.8%) · 配合调查未抽样企业加权平均 20.3%(综合 30.3%) · 上汽 35.3%(综合 45.3%) · 美国 301 条款(2024-09-27 生效,USTR):电动汽车 100%,同批光伏电池 50%、动力电池与关键矿产 25%
- **Visualization**: 原生横向条形图 `tariff-rates-bar`,展示美国 100% 及欧盟叠加 10% 基准后的六档综合税率(45.3%/30.3%/28.8%/27.0%/17.8%/10.0%);Native-ready `tariff-rates-bar=yes`
- **Fact IDs**: F018, F019
- **Motion suggestion**: 切入第四部分推入转场;综合税率条形图向右擦除展开,美国 100% 面板显现并触发焦点强调,欧盟 45.3% 综合税负条擦除显现并作为 Morph 转化至 P13 的候选

#### Slide 13 - 2026 年:价格承诺替代关税 Price Undertaking Instead of Duties

- **Audience move**: 从“高关税就是终局”→ 理解 2026 年 1 月达成的最低进口价格(MIP)替代框架及其建厂附加条件,同时清醒看到生效日未明
- **Relationships**: 静态惩罚性关税路径与价格承诺 MIP 机制为 contrast(替代对比);MIP 与在欧建厂投资承诺为 link(附加条件);框架达成与生效日未明为 overlap(未生效边界)
- **Composition**: 上方承接自 P12 Morph 转化而来的琥珀色 MIP 机制条;中段以政策菱形分隔左右双栏交互对比区——左侧“关税路径 / Tariff Path”标牌按钮及静态税负详情板,右侧“价格承诺 / Price Undertaking”标牌按钮及 MIP 定价与建厂条件详情板;底部配警示状态条
- **Title**: 框架已达成，生效日还没有 / Framework Agreed, Date Unset
- **Core message**: 最低进口价格(MIP)可替代 17%–35.3% 反补贴税,但须附带在欧建厂承诺且尚未明确生效日期
- **Content**: 2026 年 1 月欧盟发布《关于提交价格承诺申请的指导文件》,中国商务部同日通报 · 关税路径对比:17%–35.3% 反补贴税叠加 10% 基准税,最高综合税负 45.3%,按辆刚性征税 · 价格承诺路径(MIP):依调查期到岸价加反补贴税额、对标欧盟同类非补贴纯电车售价确定最低进口价;企业须承诺在欧建厂的投资规模与时间表 · 状态边界:进入“软着陆”阶段,未明确生效日期——本页严格按未生效处理
- **Fact IDs**: F020, F018
- **Motion suggestion**: P12 欧盟 45.3% 税负条 Morph 转化为本页琥珀色 MIP 机制条;静态关税基线卡片触发淡化弱化(dim)以突出价格承诺机制;两枚标牌按钮支持交互点击触发(trigger_shape)分别展开关税路径与 MIP 机制详情;未生效警示条压轴

#### Slide 14 - 2026 与 2030 Outlook

- **Audience move**: 从只看 2025 的高增速 → 接受 2026 出口增速回落至个位数,并将跟踪焦点切向海外产能占比与三大战略观察点
- **Relationships**: 中汽协 740 万与车百会 800 万为 contrast(2026 预测区间);2026 与 2030 为 order(短期回落 → 长期海外生产占半);三大观察点为 membership(2026 共同追踪清单)
- **Composition**: 上半幅左侧以成对括号框定两个 2026 出口预测(740 万/+4.3% vs 800 万)并配增速回落向下箭头,右侧突出 2030 年 1000 万辆与海外生产占 50% 目标;下半幅三组带标牌按钮的交互式 2026 战略观察点
- **Title**: 总量增速回落，重心转向海外生产 / Slower Volume, Local Production Leads
- **Core message**: 2026 年出口增速预计回落至个位数(+4.3%),到 2030 年海外产销有望达 1000 万辆且海外生产占半
- **Content**: 中汽协 2026-01-14 预测:2026 年中国汽车出口 740 万辆,同比 +4.3%(对比 2025 实际 +21.1% 明显回落) · 车百会理事长张永伟预测 2026 年冲击 800 万辆 · 车百会预计 2030 年含出口在内的海外产销达 1000 万辆,海外生产销售占比冲击 50% · 2026 三个战略观察点(整理 / Compiled):01 海外产能爬坡(匈牙利 Q1 试产/Q2 量产与巴西 15 万产能) · 02 MIP 生效节奏(框架已成但日期未明) · 03 均价与补能(1.6 万美元均价走势与 6000 座闪充推进)
- **Fact IDs**: F023, F024, F001, F015, F016, F020, F008, F021
- **Motion suggestion**: 2026 预测括号区与 2030 展望依次显现,增速回落箭头强调;下方三枚 2026 观察点标牌按钮绑定交互点击触发(trigger_shape),按需揭示对应观察详情

#### Slide 15 - 结论与共同议题 Takeaway & Shared Agenda

- **Audience move**: 从分散记住若干数字 → 带走一句双方可共同引用的核心结论、三项可执行共同议题与四条可核查原始出处链接
- **Relationships**: 核心结论与三项共同议题为 parent;三项议题为 membership(口径、配套、规则);四条原始出处链接与全卷事实为 link(溯源依据)
- **Closing impact**: 绑定的收束是“下一阶段比的不是出口量，而是本地产能、网络与规则适配 / Next: local capacity, networks and rules”(构图可改)
- **Composition**: 上半幅浅灰结论带配方向箭头与双语收束断言;中段三栏切角共同议题板并列;底部上方配置四枚可点击的官方原始来源链接徽标条,保留常驻来源脚条
- **Title**: 下一阶段比什么 / What the Next Stage Is About
- **Core message**: 出口量已翻倍,下一阶段比的是本地产能、网络与规则适配
- **Content**: 核心结论:2025 年新能源出口翻倍至 261.5 万辆(中汽协),下一阶段比的是本地产能、网络与规则适配 · 01 口径对齐 Align the numbers:双方引用数字时始终标注机构与年份 · 02 本地化配套 Match the plants:按海外基地时间表对齐产能、零部件与售后计划 · 03 规则跟踪 Track the rules:共同跟踪欧盟 MIP 生效进展与主要市场准入变化 · 公开出处直达:中汽协 2025 统计、发改委 2022 基线、欧盟反补贴终裁、美国 301 关税公告
- **Hyperlinks**: 中汽协 2025 统计 / CAAM 2025 (`https://auto.cctv.cn/2026/01/16/ARTIfn04w0RFImDnVhh4O9Q0260116.shtml`); 发改委引述中汽协 2022 / NDRC–CAAM 2022 (`https://www.ndrc.gov.cn/fggz/cyfz/zcyfz/202301/t20230131_1348149.html`); 欧盟反补贴终裁 / EU Definitive Duties (`https://www.clearytradewatch.com/2024/10/definitive-duties-adopted-by-the-eu-on-chinese-battery-electric-vehicles-to-counteract-subsidies-to-apply-by-october-30/`); 美国 301 关税 / US Sec. 301 EV Tariff (`https://cnevpost.com/2024/09/13/us-100-duty-chinese-evs-take-effect-sept-27-report/`)
- **Motion suggestion**: 核心结论先进场并触发轻度强调,三项共同议题按 01→03 依次上升显现,公开出处链接条最后平滑出现

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页备注先中文段后英文段,中间空一行;英文段为中文段的专业对应表述而非逐字直译;仅使用页面呈现与 `sources/nev_export_2025_research.facts.json` 中的核验事实,数字一律标明机构与年份;不加入列表符号或舞台标记,不做投资建议
- **Total duration**: 约 30 分钟(15 页,平均每页约 2 分钟,含中英双语表述)
- **Notes style**: formal
- **Presentation purpose**: 先用公开数据说明 2025 年规模与结构,再解释关税与本地化的因果,最后对齐 2026 年的共同判断
