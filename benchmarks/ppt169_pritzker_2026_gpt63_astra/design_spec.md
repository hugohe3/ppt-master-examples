<!-- ppt-master-schema: design-spec/v1 -->
# ppt169_pritzker_2026_gpt63_astra - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_pritzker_2026_gpt63_astra |
| Canvas Format | ppt169 1280 × 720 |
| Page Count | 16 |
| Primary Language | zh-CN |
| Target Audience | 对建筑美学感兴趣的普通听众、设计学习者及会后独立阅读者 |
| Communication Intent | 先用实景引导观察，再对读八座建筑，留下可回查的项目与图源记录 |
| Desired Audience Outcome | 能从照片指出一种设计做法，解释它怎样改变人在场所中的体验，并按项目复查 |
| Core Message / Ask / Action | 看一座建筑怎样引人行走、看景和停留，就能读懂它的形式如何回应场所。 |
| Delivery Context | 约十二分钟的建筑美学现场专题分享，兼顾会后独立阅读 |
| Artifact Afterlife | 可跳转的作品图录、项目速查和逐页讲稿 |
| Reading Mode | balanced |
| Content Strategy | 平衡提炼，围绕水岸、结构、城市、气候重组原文。资料仅取孙琬童原文及图注，分析属于导读。区分活动、开放和预期，剔除书讯和二维码。 |
| Design Style | 四组建筑对读，摄影主导的建筑期刊 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Design Spec Depth | brief |
| Template Mode | free_design |
| Speaker Notes | enabled — 用户明确要求逐页演讲稿 |
| Custom Animations | enabled — 用户明确要求克制的动画过渡，自动入场，手动换页 |
| Narration Audio | disabled — 委托方案默认关闭，保留现场讲解 |
| Created Date | 2026-12-18 |

- **Decision**: 两轮均由用户委托。初选十五至十七页，自由设计。选定第一个方向，四组对读兼顾现场观看和独立理解，末附资料表。全程不启动确认页面。
- **Image notes**: provided。使用正文全部二十五张建筑相关图像和原图的局部调色版本。封面、桥的夕照和画廊室内由单幅照片主导，保留署名及效果图、模型标识。
- **Production inputs**: proactive_speaker_notes=true, proactive_custom_animations=true, proactive_narration_audio=false, refine_spec=false.
- **Directions considered**: 以下为委托阶段的三个备选，均仅使用资料图。各项图像风格描述只作候选，不触发生成。
  - 0 四组建筑对读。教学由四个观察问题展开，穿插单幅照片让人静看，建筑摄影与编辑式分栏交替。正文 24，标题宋体配 Cambria，正文微软雅黑配 Arial，无图标。六色见下。备选图像语言为自然光纪实摄影，真实边缘与材质保留中远景。光影划出前后层次，气氛像建筑期刊的现场专访。
  - 1 城市图录。按项目逐条查阅，项目名领读，城市、日期、建筑师与各视角并列。严格网格、锋利边缘、大空白和等重照片，双层均用微软雅黑配 Arial，正文 22，无图标。白、冷灰、深蓝、朱红、靛蓝、墨色依次为 #FFFFFF #EDF0F2 #193652 #AF3921 #2D5881 #17202B。图形候选以均匀直线和纯色平面界定材料分区。用大块负空间拉开距离，像排版展的平面海报。
  - 2 从街道走到檐下。随参观者从远望到落座，以一次转向或视角改变承接下一页。深色展场上边缘渐隐的宽幅连续画面，短标题与长停顿交替，标题楷体配 Georgia，正文微软雅黑配 Arial，正文 26，无图标。六色为 #192127 #29333A #FFFAEE #F9C47B #B9D7CD #F6EEE0。候选图像语言用低位阳光在材料上塑造细腻软边。远景的空气感和近景的轻微笔触保留层次，像傍晚的手绘电影场景。

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 常规 56 px，出血照片延伸至画布边界 |
| Content Area | 1168 × 608，页脚独立 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, showcase
- **Mode Behavior**: 用四个观察问题串起四对案例。先让观众在照片中找到线索，再用一句空间判断解释它，细节页之后留出静观时刻。最后从阅读室中的人回到日常使用，另页供检索。
- **Visual style**: custom
- **Visual Style References**: photo-editorial, editorial
- **Visual Style Behavior**: 让混凝土转角、金属檐线和门洞的开口感引导取景。整幅照片与不对称组图换气，标题用有笔锋的宋体，正文用疏朗黑体。小号图注、对齐的边栏和细线延续建筑读物的节奏。以材质本身构成肌理，墨绿衬托光线，陶红标出观察重点。
- **Theme**: 从河岸到庭院。章节序号、题签与页码帮助在四组作品间定位，转场由同一事物的远近变化驱动。
- **Tone**: 平静、可验证，像陪观众走读建筑的导览人。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F4EC | 暖白纸面 |
| Secondary background | #E7E8DE | 淡灰绿衬底 |
| Primary | #102F2C | 主标题、暗场 |
| Accent | #A33F25 | 陶土题签、重点词 |
| Secondary accent | #33655E | 次级提示与链接 |
| Body text | #203632 | 正文 |
| Secondary text | #52635B | 浅底注释 |
| Divider | #B9C1B6 | 结构线 |
| Inverse | #FFFCF4 | 深底文字 |
| Inverse muted | #DAE5DC | 深底图注 |
| Highlight | #FFBA89 | 深色强调 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 衬线刊头 | SimSun | Cambria | serif |
| Body | 人文黑体 | Microsoft YaHei | Arial | sans-serif |
| Display | 展示字 | SimSun | Cambria | serif |

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **Role rationale**: 封面与组别数字沿用刊头衬线，使摄影和注释各有主次。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 44 |
| Subtitle | 30 |
| Display | 84 |
| Annotation | 18 |
| Footnote | 15 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 从照片中的一处关系进入标题，视线落在简短说明与出处上。
- **Composition tendency**: 利用照片里的动线、光带和转角衔接文字。水岸顺行，结构放大，城市对照，气候从鸟瞰回到日常。
- **Cross-page continuity**: 米兰同一人流场景从远景移向细部，纽约扩建街景接模型，光线在首尾获得不同解释。靠组别、页码和链接定位。
- **Spacing posture**: 单幅静观与并列读图交替，索引密集，末页表格集约。
- **Spacing anchors**: page margin 56 px, block gap 24 px, column gutter 24 px, corner radius 0 px, body leading 36 px.

## VI. Icon Usage Specification

- **Primary bundled library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P16 | table | record_table | 八个项目的页码、地名及项目、设计关系、获奖年份与原文进度 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 640.jpg | 1080x810 | 1.33 | P03 | Photo | P3-08 | adaptive | user | Existing | H+美术馆，上塘河与馆址，保留前景建筑 | | local |
| 640_1.jpg | 667x937 | 0.71 | P02 P03 | Photo | P3-08 | adaptive | user | Existing | H+美术馆，墙角明暗分界与台阶 | | local |
| 640_2.jpg | 685x514 | 1.33 | P03 | Photo | P3-08 | adaptive | user | Existing | H+美术馆，水中倒影与天空 | | local |
| 640_3.jpg | 1080x810 | 1.33 | P05 P06 | Photo | C2-02 | adaptive | user | Existing | David Chipperfield Architects，环带下的人群 | | local |
| 640_4.jpg | 640x400 | 1.60 | P05 | Rendering | P3-01 | adaptive | user | Existing | David Chipperfield Architects，整体效果图，三环清晰 | | local |
| 640_5.jpg | 800x533 | 1.50 | P05 | Source | | adaptive | user | Existing | Unsplash，原文古罗马剧场对照，地点不详 | | local |
| theatre.jpg | 800x533 | 1.50 | P05 | Photo | A1-03 | adaptive | user | Existing | Derived from 640_5.jpg; treatment=duotone; 古剧场的弧线，按图注标明调色 | | local |
| 640_6.jpg | 1024x1365 | 0.75 | P06 | Photo | P1-03 | adaptive | user | Existing | David Chipperfield Architects，仰视金属环带 | | local |
| 640_7.jpg | 960x640 | 1.50 | P07 | Photo | P2-01 | adaptive | user | Existing | Zaha Hadid Architects，Paddy Chao，单塔偏置，桥面横跨画面 | | local |
| 640_8.jpg | 960x640 | 1.50 | P02 P07 | Photo | P3-01 | adaptive | user | Existing | Zaha Hadid Architects，Paddy Chao，仰看斜索汇聚 | | local |
| 640_9.jpg | 831x554 | 1.50 | P08 | Photo | P1-01 | adaptive | user | Existing | Zaha Hadid Architects，Paddy Chao，日落与塔身 | | hero_page |
| 640_10.jpg | 1080x652 | 1.66 | P04 | Photo | P3-01 | adaptive | user | Existing | Foster + Partners，仰拍花瓣状檐口 | | local |
| 640_11.jpg | 1080x1368 | 0.79 | P04 | Photo | P1-03 | adaptive | user | Existing | Foster + Partners，临街外观与入口 | | local |
| 640_12.jpg | 1080x809 | 1.33 | P09 | Photo | P3-03 | adaptive | user | Existing | OMA，Dean Kaufman，原主楼与天际线 | | local |
| 640_13.jpg | 1080x921 | 1.17 | P02 P09 P10 | Photo | P3-03 | adaptive | user | Existing | OMA，Jason O'Rear，错叠主楼和倾斜新翼 | | local |
| 640_14.jpg | 1080x608 | 1.78 | P10 | Photo | P3-11 | adaptive | user | Existing | OMA，体块模型与手 | | local |
| 640_15.jpg | 1080x896 | 1.21 | P10 | Photo | P3-11 | adaptive | user | Existing | OMA，Jason O'Rear，室内楼梯与街景 | | local |
| 640_16.jpg | 1080x720 | 1.50 | P11 | Photo | P2-03 | adaptive | user | Existing | ArchDaily，Iwan Baan，大道与横跨的展厅在下方 | | local |
| 640_17.jpg | 1080x608 | 1.78 | P11 | Photo | P3-09 | adaptive | user | Existing | ArchDaily，Iwan Baan，公共空间、楼梯与上层 | | local |
| 640_18.jpg | 1080x720 | 1.50 | P01 P12 | Photo | P1-01 | adaptive | user | Existing | ArchDaily，Iwan Baan，画廊内窗弧与光 | | hero_page |
| gallery-ink.jpg | 1080x720 | 1.50 | P01 | Photo | A3-03 | adaptive | user | Existing | Derived from 640_18.jpg; treatment=duotone; 与原片同位置的暗部书名底 | | hero_page |
| 640_19.jpg | 1080x608 | 1.78 | P13 | Rendering | P3-11 | adaptive | user | Existing | Gehry Partners，效果图，水岸全貌 | | local |
| 640_20.jpg | 1080x607 | 1.78 | P13 | Rendering | P3-11 | adaptive | user | Existing | Gehry Partners，效果图，体块与反光 | | local |
| 640_21.jpg | 1000x1000 | 1.00 | P13 | Rendering | P3-11 | adaptive | user | Existing | Gehry Partners，效果图，近人视角 | | local |
| 640_22.jpg | 818x546 | 1.50 | P14 | Photo | P3-01 | adaptive | user | Existing | ArchDaily，Iwan Baan，庭院猴面包树与土砖 | | local |
| 640_23.jpg | 630x944 | 0.67 | P02 P14 | Photo | P3-01 | adaptive | user | Existing | ArchDaily，Iwan Baan，镂空砖墙与阴影 | | local |
| 640_24.jpg | 980x654 | 1.50 | P15 | Photo | P1-02 | adaptive | user | Existing | ArchDaily，Iwan Baan，室内环坐读书的人与庭院 | | local |

## IX. Content Outline

### Part 1: 四组建筑对读

#### Slide 01 - 从河岸到庭院
- **Audience move**: 从作品名录走进一处有光的室内。
- **Relationships**: none
- **Title**: 从河岸到庭院
- **Core message**: 透过八座建筑观察设计怎样改变人和场所的关系。
- **Content**: 2026 普利兹克奖得主作品选读，建筑美学专题，洛杉矶画廊图注及出处。
- **Cover impact**: 以画廊窗边的弧线和日光引入八座作品。
- **Images**: gallery-ink.jpg、640_18.jpg 同场景显露明暗。

#### Slide 02 - 读建筑的四个问题
- **Audience move**: 掌握四个可迁移的问题，取得回查入口。
- **Relationships**: membership，水岸含苏州与上海，结构含米兰与淡江，城市含纽约与洛杉矶，气候含阿布扎比与达喀尔。
- **Title**: 读建筑的四个问题
- **Core message**: 同一个问题可以在两座建筑中看到不同答案。
- **Content**: 人怎样遇见水，结构怎样形成节奏，展厅怎样接上街道，阳光怎样被调节。四组地名和页段，附速查入口。
- **Images**: 640_1.jpg、640_8.jpg、640_13.jpg、640_23.jpg，各取一处线索。
- **Hyperlinks**: 水岸 #slide-3，结构 #slide-5，城市 #slide-9，气候 #slide-13，项目速查 #slide-16。

### Part 2: 水岸

#### Slide 03 - 把园林的路引上屋顶
- **Audience move**: 在三处场景中读出回游。
- **Relationships**: order，苏州街巷和上塘河、馆内折转、屋面水景。
- **Title**: 把园林的路引上屋顶
- **Core message**: 安藤忠雄借行走顺序，在有限的空间里创造深度。
- **Content**: 苏州 H+ 美术馆，2026 年 1 月开馆。清水混凝土遮挡与放开视线，屋顶水面收住天空。
- **Images**: 640.jpg、640_1.jpg、640_2.jpg，三处按行进次序。
- **Motion suggestion**: 先岸后墙再到屋顶。

#### Slide 04 - 从展厅望向苏州河
- **Audience move**: 比较回游末端的水和观展途中看见的河。
- **Relationships**: contrast，苏州的屋顶水景与上海的沿河视野。link，外展结构与河畔采光。
- **Title**: 从展厅望向苏州河
- **Core message**: 花瓣状结构向上展开，让日光和城市景色进入观展过程。
- **Content**: 上海嘉艺术，诺曼·福斯特与团队。沿着立面竖线看它向外翻卷，比较两座临水展馆。
- **Images**: 640_11.jpg 与 640_10.jpg，街景与仰望。

### Part 3: 结构

#### Slide 05 - 看台的弧线，延伸到街边
- **Audience move**: 从剧场原型认出冰球馆的椭圆秩序。
- **Relationships**: contrast，古剧场向内收拢的看台与现代场馆向外可见的环带。
- **Title**: 看台的弧线，延伸到街边
- **Core message**: 奇普菲尔德把古罗马剧场的围合感带到冬奥会场馆。
- **Content**: 米兰圣朱利亚冰球馆，椭圆形与三层金属环带。古剧场只作形态参照，标出整体效果图与外景实拍。
- **Images**: theatre.jpg、640_4.jpg、640_3.jpg，历史参照及两种当代视角。

#### Slide 06 - 三道金属环之间的光
- **Audience move**: 从形状转向感知尺度。
- **Relationships**: link，玻璃层间带与立面轻盈感，灯带与展演。
- **Title**: 三道金属环之间的光
- **Core message**: 透光的水平间隙让大体量看起来更轻。
- **Content**: 16,000 名观众，三道金属环带之间嵌玻璃，LED 改变夜间立面，比赛之外承接文化演出。
- **Images**: 640_3.jpg、640_6.jpg，行人与仰视细部。
- **Motion suggestion**: 与 P05 的 640_3.jpg 配对，放大行人所在的视角。

#### Slide 07 - 顺着斜索，找到桥塔
- **Audience move**: 从横向重复过渡到不对称的线束。
- **Relationships**: link，单塔、斜索与桥面。contrast，远观偏置与仰视汇聚。
- **Title**: 顺着斜索，找到桥塔
- **Core message**: 斜索从桥面向单塔聚拢，形成有方向的节奏。
- **Content**: 淡江大桥，扎哈·哈迪德建筑事务所，淡水河口，全长 920 米，单塔不对称斜拉桥。图中施工设备保留。
- **Images**: 640_7.jpg、640_8.jpg，侧面与仰视。

#### Slide 08 - 夕阳穿过斜索
- **Audience move**: 对照米兰和淡江的结构节奏。
- **Relationships**: contrast，金属环带的水平延伸与斜索的收束。
- **Title**: 夕阳穿过斜索
- **Core message**: 光把环带之间的缝与斜索之间的空隙显现出来。
- **Content**: 原文记载通车日期为 2026 年 5 月 12 日。以夕照中的桥收住两种线条。
- **Images**: 640_9.jpg，保护太阳与塔身。

### Part 4: 城市

#### Slide 09 - 一座美术馆，两种轮廓
- **Audience move**: 在两张街景中辨认原楼与新增体量。
- **Relationships**: contrast，纽约新美术馆扩建前后。membership，SANAA 原主楼，OMA 新翼。
- **Title**: 一座美术馆，两种轮廓
- **Core message**: 新翼贴近原楼，保留错叠和斜切两种轮廓。
- **Content**: 纽约新美术馆，原楼妹岛和世与西泽立卫，新翼雷姆·库哈斯领衔的 OMA，2026 年 3 月 21 日扩建开放。两张照片机位不同。
- **Images**: 640_12.jpg、640_13.jpg，对应前与后。

#### Slide 10 - 从模型的接缝走进新翼
- **Audience move**: 从轮廓关系看到内部走动时的街景。
- **Relationships**: link，体块衔接、展览空间拓展和临街视野。
- **Title**: 从模型的接缝走进新翼
- **Core message**: 衔接发生在两栋楼之间，也发生在展厅与街道之间。
- **Content**: 新翼面积约 5,574 平方米，原文造价 8,200 万美元，体块模型与室内楼梯说明斜向联系和外部视野。
- **Images**: 640_13.jpg、640_14.jpg、640_15.jpg，外观回看、模型与内部。
- **Motion suggestion**: 与 P09 的 640_13.jpg 配对，由主体退为参照。

#### Slide 11 - 展厅横跨威尔希尔大道
- **Audience move**: 看清展览层与街面各自的连续性。
- **Relationships**: contrast，原四座分散建筑与新的连贯展馆。link，七座混凝土亭与公共空间。
- **Title**: 展厅横跨威尔希尔大道
- **Core message**: 洛杉矶把展厅抬高，让街道从下方延续。
- **Content**: 彼得·卒姆托，洛杉矶郡立艺术博物馆大卫·格芬画廊。七座混凝土亭与下方供餐饮和活动的公共空间。
- **Images**: 640_16.jpg 与 640_17.jpg，鸟瞰定位，地面看上层。

#### Slide 12 - 走到窗边，城市又出现了
- **Audience move**: 对照纽约与洛杉矶两种连接街道的方式。
- **Relationships**: contrast，纽约贴着旧馆扩建，洛杉矶跨过街道。link，环绕玻璃让城市进入视野。
- **Title**: 走到窗边，城市又出现了
- **Core message**: 纽约从两楼之间接续街景，洛杉矶从高处再看街道。
- **Content**: 清水混凝土与环绕玻璃界定展厅。展陈让古典与当代艺术平等相遇。开馆、面积、造价和二十年历程在附录或讲稿列明。
- **Images**: 640_18.jpg，回到封面完整画面。

### Part 5: 气候与日常

#### Slide 13 - 沙漠里的金属表面
- **Audience move**: 区分可见的光影与设计所述的隔热目标。
- **Relationships**: link，体块朝向与反光，强烈日照与遮阳隔热。
- **Title**: 沙漠里的金属表面
- **Core message**: 盖里用错动曲面改变反光，设计也要应对沙漠热量。
- **Content**: 阿布扎比古根海姆博物馆，近二十年设计。三图均为效果图，原文预计 2026 年开幕，未据此确认实际开幕。
- **Images**: 640_19.jpg、640_20.jpg、640_21.jpg，由水岸到近处。

#### Slide 14 - 土砖墙让风穿过庭院
- **Audience move**: 比较金属外层与本土土砖的气候回应。
- **Relationships**: link，本地压制土砖、遮阳、通风与采光。contrast，金属反光与土砖滤光。
- **Title**: 土砖墙让风穿过庭院
- **Core message**: 凯雷以土砖形成可以透风透光的界面。
- **Content**: 塞内加尔歌德学院，达喀尔，2026 年 4 月。院落以猴面包树为中心，借自然通风降低空调依赖。
- **Images**: 640_22.jpg、640_23.jpg，院落与砖孔。

#### Slide 15 - 哪里让人愿意坐下来？
- **Audience move**: 用人的动作复述四组观察，带走下一次看建筑的方法。
- **Relationships**: link，歌德学院的开放空间与阅读、交流。四组观察共同落在人如何使用空间。
- **Title**: 哪里让人愿意坐下来？
- **Core message**: 看建筑怎样改变人的脚步、视线与停留，就能读懂它如何回应场所。
- **Content**: 落在达喀尔阅读室的围坐人群，联系看水、看结构、看街道和气候。邀请观众到下一处建筑留意自己停在哪里。
- **Closing impact**: 从八座建筑收回到一张有人围坐的照片。
- **Images**: 640_24.jpg，保留读者和院门。

### Part 6: 留存

#### Slide 16 - 八座建筑速查
- **Audience move**: 能以页码、设计者或进度找回八个案例，并核对原文。
- **Relationships**: membership，每条记录对应一个项目，获奖年归于人，项目节点按原文性质区分。
- **Title**: 八座建筑速查
- **Core message**: 八项作品分属不同建设和公开节点，时间均按原文。
- **Content**: 03 苏州安藤 1995，1 月开馆。04 上海福斯特 1999，4 月到访。05–06 米兰奇普菲尔德 2023，冬奥场馆。07–08 淡江哈迪德 2004，5 月 12 日通车。09–10 纽约 OMA 库哈斯 2000、SANAA 妹岛与西泽 2010，3 月 21 日扩建开放。11–12 洛杉矶卒姆托 2009，5 月 4 日开放。13 阿布扎比盖里 1989，预计年内开幕。14–15 达喀尔凯雷 2022，4 月开幕。附文章作者与题名。
- **Visualization**: works-index，项目资料一览。
- **Native-ready**: works-index=yes
- **Hyperlinks**: 孙琬童原文 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw 及目录 #slide-2。

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页独立成段，基于孙琬童原文。先说观众看得见的细节，再讲材料和使用者。数字口语化。图像与时间限定保留在可见页或讲稿中，回查页解释进度差异。
- **Total duration**: 约十二分钟，含静看照片时间。
- **Notes style**: 现场导览，有明确观察方向和页间衔接。
- **Presentation purpose**: 先用实景引导观察，再对读八座建筑，留下可回查的项目与图源记录。
