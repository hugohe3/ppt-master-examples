<!-- ppt-master-schema: design-spec/v1 -->
# 千里江山图·十八岁的青绿 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 千里江山图·十八岁的青绿 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 对中国古典绘画、文物史料、传统矿彩工艺与当代文化转译有兴趣的普通文化受众与展览观众 |
| Communication Intent | 以叙事导览方式呈现北宋《千里江山图》的画卷尺度、十八岁创作考据、五层青绿矿彩工艺、九百年流传与当代回响，让观众真正“看见”这卷近十二米的青绿长卷 |
| Desired Audience Outcome | 理解并记住《千里江山图》的历史脉络（清晰区分1113年蔡京题跋与清初梁清标定名）、五层矿物叠彩工艺、自右向左展卷节奏，并在演后愿意细赏长卷细节 |
| Core Message / Ask / Action | 十八岁的希孟以半年心血与五层矿彩在近十二米绢帛上织出“众星之孤月”；留出一下午，慢慢把十二米青绿江山看完。 |
| Delivery Context | 文化艺术专题叙事演讲（Narrative Keynote），展厅暗房与古绢导览双节奏，兼顾现场讲述与会后策展细读 |
| Artifact Afterlife | 会后策展导览资料与藏品史料参考留存 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Template Application | Adopt the installed `narrative-keynote` Style workspace (`templates/design_spec.style.narrative-keynote.md`) for narrative cadence, claim discipline, quiet post-closing attribution, and restrained gallery hierarchy while composing all 14 slides flat (`pptx_structure.mode: flat`) in a Palace Museum dark-room gallery × aged-silk exhibition visual system. |
| Template Reuse Scope | style |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user explicit |
| Custom Animations | enabled — user explicit |
| Narration Audio | disabled — default |
| Required Coverage | 区分1113年蔡京题跋原文（仅称“希孟”，未记姓氏）与清初梁清标装裱外签确立“王希孟《千里江山图》”的史料脉络；呈现纵51.5×横1191.5厘米绢本尺度与自右向左展卷节奏；解析墨勾、赭石、两遍石绿、石青五层矿彩工艺；梳理1113–2017年九百年流传与2017年故宫特展46天展出/45天撤展休养及《只此青绿》当代回响；文末以洁净史料与公有领域图像致谢收束。 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: editorial

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F4EFE4 | Primary aged-silk parchment canvas on curatorial study slides (P02, P03, P06, P07, P08, P10, P11, P12, P14) |
| Secondary background | #EAE2D0 | Secondary warm silk panel and table header/band surface |
| Primary | #1C5D7A | Azurite mineral blue structural anchor and primary emphasis |
| Accent | #B83B2A | Cinnabar seal red focal highlight, locator frame, and curatorial callout |
| Secondary accent | #2B7A62 | Malachite mineral green complementary accent and data series |
| Body text | #1D222B | Primary dark ink text on aged-silk parchment |
| Secondary text | #525B66 | Captions, metadata, axis labels, and curatorial notes on parchment |
| Divider | #D5CBB8 | Subtle silk rules, table hairlines, and exhibition borders |
| Dark background | #12161D | Museum dark-room obsidian canvas on gallery & bookend slides (P01, P04, P05, P09, P13) |
| Dark surface | #1A202B | Dark exhibition vitrine surface and panel backing |
| Dark text | #F2EDE2 | Primary warm ivory typography on dark-room gallery slides |
| Dark secondary text | #B8B2A6 | Secondary exhibition caption text on dark-room gallery slides |
| Azurite light | #3A8CAE | Luminous azurite blue accent for dark-room highlights and charts |
| Malachite light | #4BA384 | Luminous malachite green accent for dark-room highlights and charts |
| Silk gold | #C9A45C | Antique silk gold hairlines, colophon frames, and gallery accents |

## IV. Typography System

- **Title stack**: Georgia, SimSun, serif
- **Body stack**: Arial, Microsoft YaHei, sans-serif

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 44 |
| Title | 38 |
| Subtitle | 26 |
| Body | 20 |
| Annotation | 16 |
| Footnote | 13 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| `tabler-outline/brush` | Painting craft, ink outline, brushwork |
| `tabler-outline/mountain` | Blue-green landscape peaks and terrain |
| `tabler-outline/compass` | Spatial direction, right-to-left unrolling |
| `tabler-outline/clock` | Creation span, exhibition duration, time |
| `tabler-outline/history` | Nine-century provenance and historical custody |
| `tabler-outline/calendar` | Historical dates and exhibition schedule |
| `tabler-outline/eye` | Exhibition viewing, close curatorial reading |
| `tabler-outline/book` | Historical colophons, poetry, and bibliography |
| `tabler-outline/archive` | Museum collection and conservation storage |
| `tabler-outline/award` | Imperial praise and artistic peak |
| `tabler-outline/feather` | Colophon inscription and literary tribute |
| `tabler-outline/sparkles` | Mineral gemstone luster across centuries |
| `tabler-outline/layers-union` | Five-layer mineral pigment stratification |
| `tabler-outline/palette` | Mineral pigments (azurite, malachite, ochre) |
| `tabler-outline/ruler` | Monumental scroll dimensions (51.5 × 1191.5 cm) |
| `tabler-outline/map-pin` | Spatial pivots and national touring cities |
| `tabler-outline/ticket` | Daily exhibition admission and visitor cap |
| `tabler-outline/theater` | Contemporary stage dance-drama resonance |
| `tabler-outline/building-bank` | Palace Museum and National Centre for the Performing Arts |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P06 | table | table/record_table | 五层矿物设色工艺分层详表 |
| P10 | chart | chart/horizontal_bar_chart | 1113–2017年九百年六时期流传跨度水平条形图 |
| P11 | chart | chart/donut_chart | 2017年故宫特展91天展期展出46天与撤展休养45天占比环图 |
| P14 | table | table/record_table | 策展核心史料与维基共享资源公有领域长卷扫描致谢表 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| scroll_start.jpg | 千里江山图卷首与乾隆御题诗段（维基共享资源公有领域扫描） | adaptive | user | Existing |
| scroll_section1.jpg | 千里江山图第一大段层峦叠嶂与虹桥水岸（公有领域扫描） | adaptive | user | Existing |
| scroll_bridge.jpg | 千里江山图主峰集群与木构亭桥全景段（公有领域扫描） | adaptive | user | Existing |
| scroll_river1_faded.jpg | 千里江山图江河烟波远山淡色背景衍生段（公有领域衍生） | adaptive | user | Existing |
| scroll_end.jpg | 千里江山图卷尾淡远烟水与蔡京、溥光纸本题跋段（公有领域扫描） | adaptive | user | Existing |
| scroll_strip.jpg | 千里江山图全卷近12米完整缩略长卷条（25:1公有领域衍生） | no-crop | user | Existing |
| mineral_azurite.png | 蓝铜矿石青原矿晶体透明标本图 | no-crop | user | Existing |
| mineral_malachite.png | 孔雀石石绿同心纹断面透明标本图 | no-crop | user | Existing |
| pigment_ochre_dish.png | 青瓷颜料碟盛装赭石矿粉透明标本图 | no-crop | user | Existing |
| song_brush.png | 宋式竹管兼毫毛笔透明标本图 | no-crop | user | Existing |
| cinnabar_seal.png | 云龙钮石质朱泥印章透明标本图 | no-crop | user | Existing |
| silk_scroll_roll.png | 锦带束缚古绢手卷透明标本图 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 展厅入卷 · 少年与尺度

#### Slide 01 - 千里江山图 · 十八岁的青绿

- **Audience move**: 将观众瞬间带入故宫暗房展厅，以十八岁少年半年成卷的惊人反差确立全场凝视焦点
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 全幅暗房展柜质感中铺开《千里江山图》卷首真迹，配朱红竖排篆印徽记与“政和三年（1113）· 故宫博物院藏 · 纵 51.5 × 横 1191.5 cm”铭牌，直击“十八岁的青绿”视觉钩子
- **Title**: 千里江山图 · 十八岁的青绿
- **Core message**: 北宋政和三年，一位年仅十八岁的画学生徒在近十二米古绢上留下中国青绿山水孤峰
- **Content**: 作品全称《千里江山图》卷，北宋王希孟作，绢本设色，纵 51.5 厘米、横 1191.5 厘米，现藏故宫博物院（文物号 新00146004）；成卷于政和三年（1113），得宋徽宗亲授，为其唯一传世真迹。Fact IDs: F001, F002, F004, F007
- **Images (binding)**: scroll_start.jpg
- **Composition**: 深黑展厅底色，右侧大画幅展示卷首青绿峰峦与御题局部，左侧以柔和深色遮罩承托衬线主标题、核心铭文与朱红竖式印章徽记

#### Slide 02 - 十八岁的希孟：蔡京题跋与千年定名考

- **Audience move**: 破除笼统传说，让观众分辨“同时代第一手题跋”与“五百年后清代定名”的史料边界
- **Relationships**: 1113年蔡京题跋（一手记录：希孟十八岁、画学→文书库→徽宗亲授→不逾半岁成卷）与清初梁清标外签及宋荦诗（后世定名“王希孟”与早逝追记）构成史料对照与时间递进（contrast + order）
- **Rhythm**: dense
- **Title**: 十八岁的希孟：一手题跋与五百年后的定名
- **Core message**: 画卷本身并无作者款印，1113年蔡京题跋只记“希孟”二字，“王希孟”之名与画名直至清初梁清标重裱外签才最终确立
- **Content**:
  - 一手史料（政和三年/1113年蔡京纸本题跋原文）：“政和三年闰四月一日赐。希孟年十八岁，昔在画学为生徒，召入禁中文书库，数以画献，未甚工。上知其性可教，遂诲谕之，亲授其法，不逾半岁，乃以此图进。上嘉之，因以赐臣京，谓天下士在作之而已。”
  - 半年成卷轨迹：翰林画学三年未入画院 → 召入禁中文书库从事档案登记 → 屡献画作得徽宗赏识亲授笔法 → 不逾半岁进呈长卷、御赐蔡京。
  - 后世定名与追记（清初）：画卷无款印；清初藏家梁清标重裱时题外签“王希孟千里江山图”，姓氏与画名自此定型；清人宋荦《论画绝句》“进得一图身便死，空教肠断太师京”系后世追记，并非同时代实录。Fact IDs: F004, F006, F007, F009, F011
- **Composition**: 古绢宣纸底色；上部以四步原生箭头链呈现半年成卷历程，下部左栏呈宋徽宗朝1113年蔡京题跋原文展签、右栏呈清初梁清标外签定名与宋荦追记辨析，朱红与石青双色区分史料层级

#### Slide 03 - 纵半米、横近十二米：25:1 全景与自右向左的观画秩序

- **Audience move**: 用真实的 25:1 全卷横幅与面积对照，让观众直观感受近十二米手卷的物理震慑与传统展卷方向
- **Relationships**: 全卷 1191.5 cm 横展秩序（右端起首 → 中段群峰长桥 → 左端烟水收束 → 拖尾题跋）构成自右向左的线性空间序列（order）
- **Rhythm**: breathing
- **Title**: 纵半米、横近十二米：一座自右向左展开的青绿世界
- **Core message**: 《千里江山图》长高比接近 25:1，画幅面积逾《清明上河图》两倍，必须顺着传统手卷自右向左逐段行游阅读
- **Content**:
  - 物理尺度：纵 51.5 厘米、横 1191.5 厘米（近 12 米），长高比约 23.1:1（全景扫描图约 25:1），绢本设色；画幅面积约为《清明上河图》的两倍多。
  - 展卷秩序：传统手卷从右端起首徐徐向左展开，依次历经“卷首入画 → 峰峦起伏与长桥渡水 → 烟波浩淼渐远 → 纸本拖尾题跋”。Fact IDs: F001, F012, F016, F019
- **Images (binding)**: scroll_strip.jpg
- **Composition**: 古绢底色；顶部大号石青数字标尺对照“51.5 cm × 1191.5 cm · 逾《清明上河图》两倍面积”，中段全宽无裁切横置 `scroll_strip.jpg` 并配自右向左的石青/朱红展卷方向轴与四幕坐标标注

### Part 2: 暗房展卷 · 三幕行游与青绿匠心

#### Slide 04 - 第一幕 · 卷首入画：御题之下初见青绿

- **Audience move**: 切换回故宫暗房展厅，让观众凝视全卷右端起首真迹，正式踏入自右向左的三幕导览
- **Relationships**: 卷首近景真迹与底部全卷右侧定位框形成局部与整体的对应（membership）
- **Rhythm**: breathing
- **Title**: 第一幕 · 卷首入画：江山千里望无垠
- **Core message**: 右端起首从古绢印鉴与乾隆御题下缓缓起势，青绿山峦初露端倪，拉开展卷序幕
- **Content**:
  - 卷首构图：右侧保留古锦装裱与历代藏印，上方为乾隆御题诗首句“江山千里望无垠”，下方石青石绿初起，松林坡岸引观者入画。
  - 导览坐标：位于全卷最右端起首段落，视线由此启程向左推进。Fact IDs: F003, F010, F019
- **Images (binding)**: scroll_start.jpg, scroll_strip.jpg
- **Composition**: 暗房展厅底色；左侧展柜大图展示 `scroll_start.jpg`，右侧竖向导览说明与御题引文，底部全宽 `scroll_strip.jpg` 导航条上以朱红取景框（`scroll-locator`）锁定最右端卷首区
- **Motion suggestion**: `scroll-locator` 从 P04 最右端平滑向左 Morph 滑动至 P05 中段主峰

#### Slide 05 - 第二幕 · 峰峦叠嶂与虹桥水岸

- **Audience move**: 推入全卷色彩与构图最炽烈的青绿高潮，感受石青石绿的浑厚与轻盈并置
- **Relationships**: 首段层峦（`scroll_section1.jpg`）与中段主峰长桥（`scroll_bridge.jpg`）构成自右向左的连续高潮展段，并对应底部全卷中段定位框（order + membership）
- **Rhythm**: dense
- **Title**: 第二幕 · 峰峦叠嶂与虹桥水岸
- **Core message**: 画卷中段群峰耸立、长桥跨水，石青石绿在浑厚与轻盈之间达到全卷视觉巅峰
- **Content**:
  - 画面气象：“峰峦起伏绵延，江河烟波浩淼”；左侧主峰重彩高耸，右侧木构亭桥飞架开阔水面，山水、建筑、舟楫与树木严丝合缝。
  - 色彩节律：石青石绿或浑厚凝重、或轻盈明快，山脚与远岫间以赭色温和衬托。Fact IDs: F003, F019
- **Images (binding)**: scroll_section1.jpg, scroll_bridge.jpg, scroll_strip.jpg
- **Composition**: 暗房展厅底色；上下双幅宽景玻璃展柜错落呈现 `scroll_section1.jpg` 与 `scroll_bridge.jpg` 并配极简策展标牌，底部 `scroll_strip.jpg` 上朱红取景框（`scroll-locator`）自右向左滑至全卷中段
- **Motion suggestion**: `scroll-locator` 承接 P04 Morph 向左滑动，并在后续滑向 P09 卷尾

#### Slide 06 - 五层矿彩叠染：山石墨勾、青绿施重彩

- **Audience move**: 暂离暗房回到研究台，拆解九百年后仍“散发宝石般光芒”的五层矿物设色工艺
- **Relationships**: 五道工序（墨线勾底 → 赭石铺底 → 石绿头遍 → 石绿二遍 → 石青点巅）构成严格自下而上的叠层工艺顺序（order）
- **Rhythm**: dense
- **Title**: 五层矿彩叠染：九百年宝石光泽的工艺密码
- **Core message**: 全卷恪守“山石墨勾、青绿施重彩”，自墨稿打底至石青收顶共叠五层矿物颜料，历经九百余年仍熠熠生辉
- **Content**:
  - 五层设色工艺表：第1层墨线勾勒（定峰峦轮廓与屋宇细节）→ 第2层赭石铺底（暖调衬托绢底，远山及水天交界以赭色渲染）→ 第3层孔雀石石绿首遍（大面积敷染山体主调）→ 第4层孔雀石石绿二遍（加厚青绿层次与质感）→ 第5层蓝铜矿石青重彩（点染主峰山巅；唐以后蓝铜矿渐代青金石）。
  - 工艺实证：全卷仅用半年完成，九百余年后青绿仍散发出宝石般的光芒。Fact IDs: F003, F012, F013
- **Images (binding)**: song_brush.png, pigment_ochre_dish.png, mineral_malachite.png, mineral_azurite.png
- **Native-ready**: pigment-layers-table=yes
- **Composition**: 古绢底色；左侧精致原生语义表格呈现五层工序、矿物来源与视觉功用，右侧展陈四件透明工艺与矿物标本（宋笔、赭石瓷碟、孔雀石、蓝铜矿）配层级对应指示线

#### Slide 07 - 长卷节奏与四个空间枢纽

- **Audience move**: 退后一步鸟瞰 1191.5 cm 全局，看清十八岁少年如何用疏密开合控制近十二米的视觉呼吸
- **Relationships**: 全卷四个空间枢纽（起势入画 → 群峰聚拢 → 长桥渡水 → 烟波收束）按自右向左顺序编排，长桥枢纽预览框与 P08 放大细节相连（order + link）
- **Rhythm**: dense
- **Title**: 十二米的视觉呼吸：四段疏密开合与长桥枢纽
- **Core message**: 宏阔长卷并非平铺直叙，而是以高山群峰与开阔水岸交替起落，并以中段木构长桥收束空间转折
- **Content**:
  - 四段节奏（自右向左）：① 起首疏朗坡岸引势入画；② 主峰群落高密度堆叠形成重彩核心；③ 木构亭桥横跨辽阔水域，完成由密转疏的空间转换；④ 远山平波留白收束，过渡至纸本拖尾题跋。
  - 焦点预告：以朱红取景框标出中段亭桥核心区，引出下一页局部细读。Fact IDs: F003, F019
- **Images (binding)**: scroll_strip.jpg, scroll_bridge.jpg
- **Composition**: 古绢底色；上部全宽 `scroll_strip.jpg` 辅以四枚自右向左节奏节点与空间密度起伏折线，下部左侧简析四段开合逻辑、右侧呈现带朱红取景框（`bridge-frame`）的 `scroll_bridge.jpg` 焦点预告图
- **Motion suggestion**: `bridge-frame` 从 P07 右下焦点框 Morph 放大至 P08 细节特写框

#### Slide 08 - 咫尺万里：画中烟火与“众星之孤月”

- **Audience move**: 凑近画绢细看微观人间烟火，借元代高僧溥光九字评语凝练其历史高度
- **Relationships**: 长桥亭阁特写与水岸村落舟楫细节并行互证（contrast），共同印证元代溥光“众星之孤月”的千载定评（link）
- **Rhythm**: dense
- **Title**: 咫尺万里：画中人间烟火与“众星之孤月”
- **Core message**: 宏大江山之中遍藏亭桥、水榭、行旅与孤舟；元代高僧溥光赞其“在古今丹青小景中，自可独步千载，殆众星之孤月耳”
- **Content**:
  - 局部细读一（长桥段）：飞架烟波的木构长桥与桥心亭阁，勾连两岸山居院落。
  - 局部细读二（山岸段）：层峦山麓间水村屋宇、松林竹影与江上小舟，山水、建筑、人物、植物浑然一体。
  - 千载评语（元大德七年/1303年溥光题跋）：“在古今丹青小景中，自可独步千载，殆众星之孤月耳。” Fact IDs: F003, F005, F019
- **Images (binding)**: scroll_bridge.jpg, scroll_section1.jpg
- **Composition**: 古绢底色；上部双细节放大画幅（左侧承接 P07 `bridge-frame` Morph 聚焦长桥亭阁，右侧聚焦山村舟楫），下部以古碑引文版式醒目呈献溥光“众星之孤月”题跋全文

#### Slide 09 - 第三幕 · 卷尾烟波与纸本题跋

- **Audience move**: 再次回到暗房展厅，随长卷抵达 1191.5 cm 最左端，在淡远烟水与蔡京、溥光真迹题跋前静默收卷
- **Relationships**: 卷尾真迹（烟波远岫与纸本拖尾题跋）与底部全卷最左端定位框一一对应（membership）
- **Rhythm**: breathing
- **Title**: 第三幕 · 卷尾烟波与纸本题跋
- **Core message**: 喧腾重彩在卷尾化为清旷平远的江天烟波，紧接其后的蔡京与溥光纸本题跋成为后世识画的唯一钥匙
- **Content**:
  - 卷尾意境：层峰渐缓为辽阔江面与淡淡远山，为十二米青绿旅途留下悠长余韵。
  - 拖尾双跋：画卷左端纸本拖尾依次保存 1113 年蔡京题跋与 1303 年溥光题跋，跨越百九十年共同守护画卷身世。Fact IDs: F004, F005, F008, F019
- **Images (binding)**: scroll_end.jpg, scroll_river1_faded.jpg, scroll_strip.jpg
- **Composition**: 暗房展厅底色；背景微透淡远 `scroll_river1_faded.jpg` 雾景，主展柜全幅呈现 `scroll_end.jpg`（重点标注左端蔡京、溥光纸本拖尾区），底部 `scroll_strip.jpg` 上朱红取景框（`scroll-locator`）抵达最左端终点
- **Motion suggestion**: `scroll-locator` 承接前序 Morph 滑抵最左端卷尾

### Part 3: 九百年流转 · 当代回响与尾声

#### Slide 10 - 九百零四年流传谱系（1113–2017）

- **Audience move**: 用精确的年代跨度量化这卷绢画如何在靖康战火、王朝更迭与出宫流散中幸存九百年
- **Relationships**: 1113 至 2017 年六个有史料确证的流传阶段按时间先后排列，跨度以真实年数驱动柱长（order）
- **Rhythm**: dense
- **Title**: 九百零四年流传谱系（1113–2017）
- **Core message**: 从宋徽宗御赐蔡京、金兵掠夺、南宋缉熙殿复归到清宫递藏与 1953 年入藏故宫，这卷薄绢穿越六段历史跨度幸存至今
- **Content**:
  - 六时期真实跨度（合计 904 年，全部起止年份据史料确证）：
    1. 北宋赐藏至靖康流散（1113–1127）：14 年（徽宗赐蔡京 → 1126 查抄 → 1127 金兵掠走）
    2. 南宋复归至溥光题跋（1127–1303）：176 年（复归南宋内府钤“缉熙殿宝”印 → 1303 溥光收藏）
    3. 元明流传至乾隆御题（1303–1786）：483 年（溥光藏后历经元明 → 清初梁清标重裱定名 → 1786 乾隆题诗钤印）
    4. 清宫递藏至溥仪携出（1786–1922）：136 年（乾隆、嘉庆、宣统三朝钤印 → 1922 溥仪带出宫）
    5. 流散过渡至拨交故宫（1922–1953）：31 年（出宫流散 → 1953 拨交故宫博物院）
    6. 故宫永藏至全卷特展（1953–2017）：64 年（入藏故宫 → 2013 展一天 → 2017 首次全卷打开）Fact IDs: F008, F010, F014, F018
- **Native-ready**: provenance-eras-chart=yes
- **Composition**: 古绢底色；左侧宽幅原生水平条形图精确量化六段真实年数，右侧竖排关键鉴藏节点与钤印档案卡片对照解读

#### Slide 11 - 珍稀的现身：2017 年故宫特展与古绢休养

- **Audience move**: 用 46 天展出与 45 天撤展的直观比例，让观众体会古绢矿彩的脆弱珍稀与一票难求的时代热度
- **Relationships**: 2017 年故宫 91 天特展总展期拆分为“实展 46 天”与“换展撤下休养 45 天”的部分与整体关系（membership）
- **Rhythm**: dense
- **Title**: 珍稀的现身：91 天特展为何只展出 46 天
- **Core message**: 矿物重彩厚敷古绢极易受损，2017 年故宫首次全卷打开仅展 46 天便提前撤展，随即进入约三年休养期
- **Content**:
  - 2017 年特展实录：2017 年 9 月 15 日至 12 月 14 日，“千里江山——历代青绿山水画特展”于故宫午门及东西雁翅楼 2800 ㎡ 展厅举办，共展文物 86 件套，《千里江山图》首次全卷打开。
  - 保护与热度：10 月 30 日换展提前退场，共展出 46 天（占 91 天总展期 50.5%，余下 45 天撤展休养，随后进入约 3 年休养期）；展期内每日限接待 2400 名观众，开门半个多小时全天领票即发完。
  - 此前现身极稀：1949 年后此前仅亮相两回；2013 年故宫历代书画展第六期于武英殿仅展出一天。Fact IDs: F014, F015, F018
- **Native-ready**: exhibition-2017-donut=yes
- **Composition**: 古绢底色；左侧大尺度原生环图直观呈现 46 天展出（石青）vs 45 天撤展休养（古绢暖灰）占比与中心“46 / 91天”核心数字，右侧三枚展陈实证指标卡（2800 ㎡ / 86 件套、每日 2400 人限流、2013 年武英殿仅展 1 天）

#### Slide 12 - 当代回响：从故宫展柜到《只此青绿》

- **Audience move**: 将目光从脆弱的博物馆展柜转向活态当代舞台，展现九百年青绿美学如何跨越时空引发全民共鸣
- **Relationships**: 2021 年大剧院首演 → 2022 年央视春晚破圈 → 2024 年 50 城近 400 场巡演构成当代传播的递进时间轴（order）
- **Rhythm**: dense
- **Title**: 当代回响：从深宫长卷到《只此青绿》
- **Core message**: 即使真迹深藏休养，青绿山水仍经由舞蹈诗剧《只此青绿》走入五十座城市与四百余场舞台，成为当代文化符号
- **Content**:
  - 创作与首演：舞蹈诗剧《只此青绿——舞绘〈千里江山图〉》（总编导周莉亚、韩真），2021 年 8 月于国家大剧院首演。
  - 破圈与巡演：2022 年 1 月 31 日登上央视虎年春晚，引发全国关注；截至 2024 年 1 月，已走过全国 50 座城市、演出近 400 场。Fact IDs: F017
- **Images (binding)**: silk_scroll_roll.png, cinnabar_seal.png
- **Composition**: 古绢底色；左侧以三节点递进时间轴配大号指标（2021 首演 · 2022 春晚 · 50 城 / 近 400 场）勾勒传播曲线，右侧以沉静展台托举 `silk_scroll_roll.png` 与 `cinnabar_seal.png`（作为 P13 尾声收卷的 Morph 起点）
- **Motion suggestion**: `closing-scroll` 与 `closing-seal` 从 P12 右侧平滑 Morph 过渡至 P13 暗房尾声视觉中心

#### Slide 13 - 尾声：留出一下午，慢慢把十二米看完

- **Audience move**: 熄暗全场灯光回归暗房余韵，用一句诚恳克制的邀约收束全场情绪，让观众记住少年与青绿
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 留出一下午，慢慢把十二米看完
- **Core message**: 九百年前十八岁少年用半年绘就的青绿江山，值得我们在快节奏的当下留出一下午，从卷首到卷尾慢慢看尽
- **Content**:
  - 结语寄语：留出一下午，慢慢把十二米看完。
  - 收卷铭记：北宋政和三年（1113）· 纵 51.5 × 横 1191.5 cm · 墨勾、赭石、两遍石绿、石青五层叠染 · 九百年后犹焕宝石光芒。Fact IDs: F001, F004, F012
- **Images (binding)**: scroll_river1_faded.jpg, silk_scroll_roll.png, cinnabar_seal.png
- **Composition**: 暗房展厅底色；上部柔和铺展淡远烟波 `scroll_river1_faded.jpg` 并叠宽幅暗房渐变遮罩，中央偏左留白处以大号宋楷主句收束，右下静置承接自 P12 Morph 的 `silk_scroll_roll.png` 与 `cinnabar_seal.png`
- **Motion suggestion**: `closing-scroll` 与 `closing-seal` 承接 P12 Morph 落位收卷

#### Slide 14 - 策展史料文献与公有领域图像致谢

- **Audience move**: 在尾声情绪完整落地之后，为希望进一步考据或回查高清晰扫描件的读者提供安静、完整、零内部编号污染的资料索引
- **Relationships**: 藏品档案、史料文献与维基共享资源公有领域长卷图像构成平行的结构化出处清单（membership）
- **Rhythm**: dense
- **Title**: 策展史料文献与公有领域图像致谢
- **Core message**: 本次导览全部历史事实与高清长卷图像均溯源至故宫博物院公开藏品档案、权威文博报道与维基共享资源公有领域扫描
- **Content**:
  - 原生语义致谢表（零内部编号、零源文件名）：
    1. 故宫博物院官网藏品档案 — 《王希孟千里江山图卷》（文物号 新00146004，尺寸、材质、设色与政和三年蔡京题跋概述）
    2. 《国家人文历史》专题考证 — 蔡京与溥光题跋、清初梁清标外签定名、五层矿彩工艺与 1113–1953 年流传脉络
    3. 《新京报》文博报道 — 蔡京题跋录文与清·宋荦《论画绝句》考述
    4. 雅昌艺术网矿彩研究 — 蓝铜矿石青、孔雀石石绿与赭石铺底工艺解析
    5. 《光明日报》与新浪收藏 — 2017 年故宫“千里江山”特展（2800 ㎡ / 86 件套 / 46 天展期 / 每日 2400 人）实录
    6. 新华网文化报道 — 舞蹈诗剧《只此青绿》2021 首演、2022 春晚及 50 城近 400 场巡演数据
    7. Wikimedia Commons 公有领域长卷扫描 — 《千里江山图》全卷扫描（39974×1600 px）及卷首、首段、长桥、江河、卷尾分段（北宋王希孟，Public Domain / CC0）Fact IDs: F001, F002, F003, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013, F014, F015, F016, F017, F018, F019
- **Native-ready**: curatorial-sources-table=yes
- **Composition**: 古绢底色；克制安静的书目排版，主体为宽幅原生语义表格分列“来源类别 / 机构与文献 / 涵盖内容与授权说明”，底部一行极简策展版权声明

## Forbidden

- No AI-generated images (user)
- Never print internal F001-F099 fact IDs or source filenames in any slide SVG, table cell, title, or speaker note (user)
