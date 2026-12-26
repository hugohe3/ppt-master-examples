<!-- ppt-master-schema: design-spec/v1 -->
# 家用急救包怎么配 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | xiaohongshu_first_aid_kit_zh |
| Canvas Format | Xiaohongshu (RED) (1242 × 1660) |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 中国大陆普通家庭的小红书读者（非医护），多为家里有孩子或老人、希望一次性把家用急救包配对配齐并可长按保存备用的人 |
| Communication Intent | 按「先立四类骨架 → 逐类采购清单 → 误区清退与合规丢弃 → 存放与复检节奏 → 保质期量化参考 → 割伤与烫伤两条现场急救流程 → 一张长按保存总表」的教学顺序，让家庭读者照着配、照着清、照着做，不给具体药品剂量建议，所有医学条目严格溯源官方与权威指引 |
| Desired Audience Outcome | 读者合上手机后能立刻按四类骨架备齐家庭急救包、清理出红药水/紫药水与过期药并合规破坏包装丢弃、把急救箱放到阴凉干燥且儿童够不着的固定位置并定下每 3 个月复检提醒、遇割伤或烫伤时按正确步骤处置并识别立即送医/打 120 红线 |
| Core Message / Ask / Action | 急救包不是囤药，而是「止血包扎 + 清洗消毒 + 常用药 + 工具防护」四类齐全、避开禁用旧物、固定阴凉存放、每 3 个月自查一次，并掌握割伤与烫伤的正确现场流程 |
| Delivery Context | 读者自主滑动阅读为主的小红书 3:4 竖版图文轮播（兼顾长按存图与社区健康科普讲解复用），每张卡片需在手机竖屏上清晰易读、独立署名出处 |
| Artifact Afterlife | 读者收藏与长按保存单卡或总表随时查阅；亦可导出为原生可编辑 PPTX 供社区健康讲座、家庭应急科普课复用与二次编辑 |
| Reading Mode | text |
| Content Strategy | 严格基于导入的权威事实研究语料（F001–F078）重组为 10 张高可读竖版教学卡：不增编任何未经溯源的医学数值或剂量建议，明确标注国内与国际口径差异（如 3 个月 vs 1 年复检、15–30 分钟 vs 至少 20 分钟冲淋、止血粉争议），每张卡片底部清晰署名出处 |
| Design Style | 教学引导模式（instructional）× 暖米纸手绘编辑风（sketch-notes + editorial） |
| AI Image Acquisition Path | api |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (3 semantic focal-subject Morph pairs + tasteful step reveals) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | Xiaohongshu (RED) |
| Dimensions | 1242 × 1660 |
| viewBox | `0 0 1242 1660` |
| Margins | 72px left/right, 68px top, 76px bottom |
| Content Area | 1098 × 1516 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: 按「先建四类心智骨架 → 两页展开采购明细 → 纠偏清退旧物 → 存放与复检落地 → 物资保质期数据对比 → 割伤与烫伤两条实操流程图 → 一张总表收尾」的学习顺序推进；页标题直指本页教什么而非空泛口号；四个同级大类保持平行结构与同等深度；现场急救每步按「先给动作 → 再给关键参数 → 旁挂禁忌注记」排布，确保紧张时刻一眼扫懂。
- **Visual style**: custom
- **Visual Style References**: sketch-notes, editorial
- **Visual Style Behavior**: 以 `sketch-notes` 提供亲和质地——暖米纸底色、带轻微手绘韵味的炭黑墨线与局部手绘强调笔触、低饱和水彩/粉彩平涂色块与柔和圆角卡片、纯平面无厚重投影；以 `editorial` 建立杂志级竖版秩序——清晰眉题（kicker）、发丝分隔线、贯穿页首的序号与分类索引条、大号阶梯数字作视觉锚点、非机械均分的功能区块与充裕留白，以及高对比度的底部出处脚注栏。手绘负责温度，编辑排版负责效率。
- **Theme**: 家庭健康手账感编辑卡片体系；跨页母题为「页眉暖米细线 + 等宽卡片序号 `01 / 10` + 细描边药箱十字小标 + 编号胶囊徽章」，在封面放大为视觉焦点，在内页收敛为轻盈的章节与进度锚点，在总表与流程页承担清晰分区导视。
- **Tone**: 温和、克制、靠谱、接地气——像一位细心耐心的社区急诊护士或家医朋友写给全家人的手绘备忘录，既有医疗严肃度又无冰冷压迫感。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FBF6EC | 暖米纸主画布底色，降低手机夜间/长读视觉疲劳 |
| Secondary background | #F2E8D5 | 温和燕麦色分区带、底部总结条、图表浅底区 |
| Primary | #1F6F5C | 沉稳草本医疗墨绿：主结构标题、推荐动作、四类骨架与长效物资色 |
| Accent | #D94F3D | 暖朱红：急救十字标识、禁忌警示、1–2 年短效物资与 120 紧急红线 |
| Secondary accent | #E8A33D | 暖赭黄：关键提醒、3 年中效物资、3 个月自查徽章与细节注记 |
| Body text | #2B2A26 | 暖炭黑墨水正文字色（对比度 >12:1） |
| Secondary text | #6B6558 | 暖灰褐辅助文字、页脚出处说明、图表刻度与注释（对比度 >5.3:1） |
| Divider | #D9CDB8 | 暖纸感发丝分隔线与卡片细描边 |
| Surface | #FFFDF7 | 轻抬升象牙白内容卡片与表格单元格底色 |
| Block shade | #EFE3CC | 手绘底纹偏移块、步骤编号浅底与高亮呼应区 |
| Positive | #2E7D5B | 正确做法、安全存放与推荐项标识 |
| Warning | #D9822B | 慎用提示、口径差异注记与提前更换信号 |
| Negative | #C0392B | 禁用红线、清退旧物与立即送医警示 |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: sketch-notes
- **Image Rendering Behavior**: 暖米纸编辑手绘插画风——中等均匀粗细的炭黑手绘墨线（#2B2A26）带轻微自然抖动，绝非生硬矢量直尺线；色彩严格从草本墨绿（#1F6F5C）、暖朱红（#D94F3D）、暖赭黄（#E8A33D）派生为低饱和柔和水彩/彩铅平涂，色块轻微溢出墨线营造手工印刷与手账质感；全平面 2D、无 3D 渲染、无写实光影与硬投影；以纯净透明背景（RGBA）独立呈现主体物件或温和动作示意，无任何文字、数字、字母或标签，九幅插画保持统一的线宽、笔触温度与上色克制度。
- **Visual**: 独立透明底手绘编辑插画（1 幅封面俯视打开急救箱主视觉 + 8 幅四类物件与清退/存放/压迫止血/冲水降温动作小景），可直接融入暖米纸与象牙白卡片表面无接缝。
- **Mood**: 如同日本生活杂志或诚品健康科普绘本的插画页——温暖、亲切、准确、让人放心保存。

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Bold editorial Chinese Gothic + clean geometric Latin | SimHei | Arial | sans-serif |
| Body | Humanist legible Chinese sans + crisp Latin | Microsoft YaHei | Arial | sans-serif |
| Display | Heavy editorial display Chinese + crisp monospace lining numerals | SimHei | Consolas | sans-serif |
| Hero Number | Heavy editorial display numerals | SimHei | Consolas | sans-serif |
| Step Number | Crisp monospace step indices | Consolas | Microsoft YaHei | monospace |
| Data | Fixed-width technical numerals for card counters, durations, and chart ticks | Consolas | Microsoft YaHei | monospace |

- **Title stack**: SimHei, Arial, sans-serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Display stack**: SimHei, Consolas, sans-serif
- **Hero Number stack**: SimHei, Consolas, sans-serif
- **Step Number stack**: Consolas, Microsoft YaHei, monospace
- **Data stack**: Consolas, Microsoft YaHei, monospace
- **Role rationale**: `Display` 与 `Hero Number` 承担封面大标题与大号数字锚点，保留粗黑视觉重量与等宽对齐数字；`Step Number` 与 `Data` 承担页眉序号 `01 / 10`、步骤徽标、时间参数与图表刻度，增强编辑杂志感与数据可扫读性。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 38 |
| Title | 76 |
| Subtitle | 46 |
| Lead | 44 |
| Kicker | 30 |
| Annotation | 30 |
| Table cell | 32 |
| Display | 124 |
| Hero number | 88 |
| Step number | 48 |
| Footnote | 24 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 竖版自上而下阅读流：页眉眉题与序号（y≈68–116）→ 核心大标题与副题引导（y≈136–290）→ 主信息工作区（y≈310–1490，随页角色变化采用主视觉居中、2×2 四象限、上下两段清单、避坑清退列表、左图右规/上下分段、全幅原生数据图、分叉流程图、五步阶梯流程图、原生语义总表）→ 页底发丝线与权威出处脚注栏（y≈1528–1596）。
- **Composition tendency**: 拒绝十页千篇一律的卡片矩阵——封面以手绘主视觉与大号排版定调，概览页以四象限图解建立骨架，明细页以类别进度条+双段清单展开，清退页用高对比红线警示条与丢弃专栏打破节奏，保质期页以全幅原生条形图作呼吸页，两条急救页用真实连接符构建清晰拓扑流程图，收尾页以全幅原生语义总表承接收藏需求。
- **Cross-page continuity**: 顶部眉题细线与右上角 `NN / 10` 序号贯穿全套；四类编号 `01–04` 与颜色编码（止血墨绿/消毒青绿/常用药暖赭/工具炭灰）在 P02/P03/P04/P10 保持一致；三组有明确意义的焦点主体 Morph 衔接 P02→P03、P03→P04、P06→P07。
- **Spacing posture**: 随 `page_rhythm` 弹性张弛——`anchor` 页与 `breathing` 图表页留白更充裕，核心清单与急救流程页严守行距 1.4× 以上、卡片内边距 ≥28px，确保手机竖屏零拥挤、零截断。
- **Spacing anchors**: page margin `72px`, block gap `32px`, column gutter `36px`, corner radius `18px`, body leading `54px`.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/first-aid-kit | 急救包主标识、四类骨架与总表标题提示 |
| tabler-outline/bandage | 止血包扎类目、创可贴与纱布包扎步骤 |
| tabler-outline/vaccine-bottle | 消毒类目、碘伏与生理盐水提示 |
| tabler-outline/pills | 常用药类目、退烧过敏肠胃药品与过期药清退 |
| tabler-outline/thermometer | 体温计、工具防护类目与水温监测 |
| tabler-outline/scissors | 医用圆头剪刀、烫伤剪开粘连衣物动作 |
| tabler-outline/droplet | 流动清水冲洗、生理盐水与烫伤冷水浸泡 |
| tabler-outline/flame | 烧烫伤主题标识与远离炉灶热源提示 |
| tabler-outline/alert-triangle | 禁忌警示、争议提示、红线送医门槛 |
| tabler-outline/trash | 过期药破坏包装分类丢弃与旧物清理 |
| tabler-outline/calendar-repeat | 每 3 个月自查与每年彻底翻箱周期徽章 |
| tabler-outline/clock-hour-3 | 冲洗 15–30 分钟、止血带时限等时间窗口 |
| tabler-outline/phone-call | 立即拨打 120 急救电话与紧急联系卡 |
| tabler-outline/ban | 红药水/紫药水禁用、切勿涂牙膏酱油等禁止项 |
| tabler-outline/hand-stop | 直接手掌按压止血与勿拔异物警示 |
| tabler-outline/mask | 医用外科口罩、基础防护用品 |
| tabler-outline/shield-check | 家庭安全保障、正确做法与合规核验 |
| tabler-outline/cut | 割伤出血主题、剪开粘连衣物 |
| tabler-outline/tools | 工具与防护类目 |
| tabler-outline/bottle | 外用药液与消毒瓶示意 |
| tabler-outline/stethoscope | 老人特殊配置、就医评估提示 |
| tabler-outline/medical-cross | 页眉医疗科普徽章与急救核心标记 |
| tabler-outline/snowflake | 禁止冰块冰敷烫伤、速冷冰袋 |
| tabler-outline/bath | 避坑提示：别放潮湿卫生间 |
| tabler-outline/clipboard-list | 检查五步清单与总表汇总 |
| tabler-outline/home | 家庭存放位置（客厅/书房阴凉干燥处） |
| tabler-outline/bulb | 实用贴士、口径差异注记 |
| tabler-outline/emergency-bed | 立即送医/急诊门槛 |
| tabler-outline/circle-number-1 | 步骤 1 标记 |
| tabler-outline/circle-number-2 | 步骤 2 标记 |
| tabler-outline/circle-number-3 | 步骤 3 标记 |
| tabler-outline/circle-number-4 | 步骤 4 标记 |
| tabler-outline/circle-number-5 | 步骤 5 标记 |
| tabler-outline/arrow-narrow-right | 流程导向与对照衔接 |
| tabler-outline/car | 车载急救包（放包扎工具，不放药品） |
| tabler-outline/lock | 儿童安全锁扣与儿童够不着处 |
| tabler-outline/sun-off | 避光阴凉存放要求 |
| tabler-outline/heart-rate-monitor | 冠心病老人上臂式电子血压计 |
| tabler-outline/check | 推荐做法与核对勾选 |
| tabler-outline/x | 错误误区与剔除项标记 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P07 | chart | horizontal_bar_chart | Compare American Red Cross reference shelf-life lower bounds (1–5 years) across 6 household first-aid item categories |
| P10 | table | record_table | Summarize the 4 household first-aid categories with must-have items, common pitfalls, and inspection cadence |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_kit.png | 627x685 | 0.92 | P01 封面打开的家用急救箱主视觉 | Illustration | Open transparent hero vignette floating over warm rice-paper center zone beneath cover headline | no-crop | ai | Generated | Open warm cream canvas household first-aid kit seen from a friendly gentle top-three-quarter angle, neatly revealing four intuitive compartments: rolled sterile gauze and bandages in muted sage accents, amber antiseptic bottle with cotton swabs, small medicine bottle and ointment tube in warm ochre, round-tip scissors and thermometer, small vermilion cross emblem on the inner lid, isolated cleanly on a pure transparent background with generous outer margin | none | local |
| kit_bandage.png | 540x421 | 1.28 | P02 概览与 P03 止血包扎明细插画 | Illustration | Unboxed transparent spot illustration floating inside Category 01 card on P02 and Morphing larger beside Category 01 list on P03 | no-crop | ai | Generated | Compact hand-drawn spot cluster of rolled white sterile gauze bandage, woven medical tape roll, and two crossed adhesive bandages with muted sage-green and warm cream pastel washes slightly overflowing charcoal ink outlines, isolated cleanly on a pure transparent background | none | local |
| kit_antiseptic.png | 540x531 | 1.02 | P02 概览与 P03 消毒明细插画 | Illustration | Unboxed transparent spot illustration floating inside Category 02 card on P02 and Morphing larger beside Category 02 list on P03 | no-crop | ai | Generated | Compact hand-drawn spot cluster of a small amber povidone-iodine bottle, three sterile cotton swabs, and a clear saline rinse ampoule with muted sage-green and warm amber watercolor washes slightly overflowing charcoal ink outlines, isolated cleanly on a pure transparent background | none | local |
| kit_medicine.png | 540x488 | 1.11 | P02 概览与 P04 常用药明细插画 | Illustration | Unboxed transparent spot illustration floating inside Category 03 card on P02 and anchoring Category 03 block on P04 | no-crop | ai | Generated | Compact hand-drawn spot cluster of a plain household medicine bottle without labels, a neat tablet blister strip, and a small cream ointment tube with warm ochre and soft cream pastel washes slightly overflowing charcoal ink outlines, isolated cleanly on a pure transparent background | none | local |
| kit_tools.png | 540x440 | 1.23 | P02 概览与 P04 工具防护明细插画 | Illustration | Unboxed transparent spot illustration floating inside Category 04 card on P02 and anchoring Category 04 block on P04 | no-crop | ai | Generated | Compact hand-drawn spot cluster of stainless round-tip medical scissors, fine-tip tweezers, a digital thermometer, and a pair of folded disposable medical gloves with muted sage-green and soft slate-cream washes slightly overflowing charcoal ink outlines, isolated cleanly on a pure transparent background | none | local |
| clear_out_drugs.png | 540x468 | 1.15 | P05 清退红紫药水与过期药插画 | Illustration | Unboxed transparent warning vignette anchoring the top-right header area on P05 | no-crop | ai | Generated | Hand-drawn editorial spot illustration of two vintage red and purple glass tincture bottles beside a crumpled open medicine box being crossed out by a bold hand-drawn vermilion X mark with light brush-away motion lines, muted vermilion and dusty plum washes slightly overflowing charcoal ink outlines, isolated cleanly on a pure transparent background | none | local |
| kit_storage.png | 540x516 | 1.05 | P06 阴凉高处存放插画 | Illustration | Unboxed transparent vignette anchoring the storage zone on P06 | no-crop | ai | Generated | Hand-drawn editorial spot illustration of a tidy cream first-aid box with a small vermilion cross emblem resting securely on an upper wooden cabinet shelf with a small brass safety padlock icon and gentle sage breeze leaf curl symbolizing cool dry airflow, isolated cleanly on a pure transparent background | none | local |
| cut_press.png | 540x436 | 1.24 | P08 割伤直接压迫止血插画 | Illustration | Compact transparent instructional vignette beside the major-bleeding pressure branch on P08 | no-crop | ai | Generated | Gentle hand-drawn editorial instructional vignette showing two calm hands pressing a folded thick white sterile gauze pad firmly onto a forearm with small clean vermilion downward pressure ticks, warm neutral skin wash and muted sage sleeve accent, zero gore or graphic blood, isolated cleanly on a pure transparent background | none | local |
| burn_water.png | 540x480 | 1.12 | P09 烫伤常温水持续冲洗插画 | Illustration | Compact transparent instructional vignette beside Step 1 cool-water rinse on P09 | no-crop | ai | Generated | Gentle hand-drawn editorial instructional vignette showing a forearm held horizontally under a steady cool stream of tap water from a simple curved faucet with soft sage-blue water ripples and tiny water droplets, clean charcoal ink outlines and soft pastel washes, isolated cleanly on a pure transparent background | none | local |

## IX. Content Outline

### Part 1: 建立骨架与采购清单

#### Slide 01 - 封面：家用急救包怎么配

- **Audience move**: 以为急救包只是随便囤一盒感冒药和创可贴 → 立刻意识到「四类齐全 + 避坑清退 + 急救流程」才是真正救命的家用急救包，产生继续滑动和收藏的欲望
- **Relationships**: 封面主题与副题承诺、四类预览胶囊、核心主视觉插画构成单一焦点呼应（none）
- **Cover impact**: 钩子为「别再只囤感冒药：照着 4 类配齐、2 条流程保命、1 张总表长按存」；可调构图参考为上方杂志式大号中文标题与朱红急救眉标、中部敞开式手绘急救箱透明主视觉居中呼吸、底部四类精简预告胶囊与权威参考来源署名。
- **Composition**: Reference — 杂志封面构图：顶部小号眉题与 `01 / 10` 序号，上方超大粗黑主标题与暖墨绿副题，中部留白承托打开的手绘急救箱主视觉，下方一排四枚轻量类目胶囊与底部权威出处脚注。
- **Title**: 家用急救包怎么配
- **Core message**: 急救包不是囤药，而是四类齐备、随时可用、危急能救命的家庭基础设施
- **Content**:
  - 眉题：家庭应急科普手账 · 建议收藏备用
  - 主标题：家用急救包怎么配
  - 副题：不是囤药箱——4 类必备清单 + 避坑清退 + 割伤烫伤流程 + 1 张总表
  - 预告锚点：01 止血包扎 · 02 清洗消毒 · 03 常用药 · 04 工具防护
  - 底部声明：仅给品类级配置建议，不含药品剂量；用药请遵医嘱或看说明书
  - 来源署名：综合应急管理部 · 北京急救中心 · 广州市卫健委 · 美国红十字会 · Mayo Clinic
- **Images**: `cover_kit.png`（中部主视觉，无边框透明融入暖米纸底）
- **Fact IDs**: F001, F014, F012

#### Slide 02 - 四类骨架总览：记住四类，比记数量有用

- **Audience move**: 面对网上动辄几十件的零碎清单不知从何下手 → 掌握「止血包扎 / 清洗消毒 / 常用药 / 工具防护」四类心智骨架，并分清「医疗急救包」与「应急物资清单」的区别
- **Relationships**: 四个同级类别（01 止血包扎、02 清洗消毒、03 常用药、04 工具防护）为平行并列成员关系（membership），底部官方双口径为对照注记（contrast）
- **Composition**: Reference — 顶部标题区 + 中部 2×2 四象限均等手账卡片（每张带大号等宽序号 `01–04`、手绘透明插画、类别名与核心 3 件事）+ 底部窄横条解释北京急救中心《家庭医疗应急物品指导目录》与应急管理部 11 项清单的分工。
- **Title**: 记住四类，比记数量有用
- **Core message**: 只囤药不备外伤包扎与消毒工具，真遇割伤烫伤会直接卡壳——先搭齐四类骨架，再按家庭人口微调
- **Content**:
  - 01 止血包扎：无菌纱布、医用胶带、多尺寸创可贴、弹力绷带、三角巾（解决外伤止血与保护创面）
  - 02 清洗消毒：医用碘伏 + 无菌棉签/棉球、0.9% 生理盐水（温和清洁，替代淘汰旧药水）
  - 03 常用药：按退烧止痛、抗过敏、肠胃、外用止痛、清凉解暑 5 类对症备用，不盲目囤货
  - 04 工具防护：一次性医用外科手套、圆头剪刀、镊子、体温计、血压计、外科口罩与紧急联系卡
  - 口径注记：北京急救中心《家庭医疗应急物品指导目录》（2020）分基础与特殊配置，最贴医疗急救；应急管理部《全国基础版家庭应急物资储备建议清单》（2020，共 11 项）另含手电筒、救生哨等上位防灾物资
- **Images**: `kit_bandage.png`、`kit_antiseptic.png`、`kit_medicine.png`、`kit_tools.png`（四张透明插画分别位于对应象限；其中 `kit_bandage.png` 与 `kit_antiseptic.png` 独立顶层成组，作为 P02→P03 的 Morph 起点）
- **Motion suggestion**: `p02-bandage-illus` 与 `p02-antiseptic-illus` 作为 Morph 起点，切至 P03 时平滑移动放大进入两段采购明细区
- **Fact IDs**: F001, F003, F009, F010, F011, F012, F014, F015, F025

#### Slide 03 - 采购清单（上）：止血包扎与消毒，买什么

- **Audience move**: 知道了前两类名称但买的时候拿不准具体规格与消毒液怎么选 → 拿走直接能照单下单的止血包扎+消毒清单，并记住「碘伏+生理盐水」替代「酒精直接上伤口」
- **Relationships**: 顶部四类进度条标定当前归属（membership）；主体上下两大区块分别对应 01 止血包扎与 02 清洗消毒，各自内部「必买项 vs 避坑/争议注记」构成对照（contrast）
- **Composition**: Reference — 标题下方嵌入精简 4 类进度条（高亮胶囊锁定 01·02）；主体分为上下两大象牙白编辑板块，左侧各放一枚放大后的手绘插画（承接 P02 Morph），右侧列明具体必买项、四口之家量化参考与醒目琥珀色避坑注记条。
- **Title**: 止血包扎与消毒，买什么
- **Core message**: 外伤优先备齐纱布绷带，消毒认准「0.9% 生理盐水冲 + 医用碘伏涂」，酒精和碘酒别直接碰开放伤口
- **Content**:
  - 01 止血包扎（必买）：无菌纱布（独立小包装）、医用布质胶带、多种尺寸创可贴、弹力绷带、三角巾
  - 四口之家参考量（美国红十字会）：创可贴 25 片、3×3 与 4×4 英寸无菌纱布各 5 片、吸收性敷料 2 片、绷带 2 卷、三角巾 2 条、胶带 1 卷
  - 争议注记（止血粉）：应急管理部清单虽列止血粉，但国防部网止血科普提醒尽量不用——会刺激并遮盖创面、影响医生清创
  - 02 清洗消毒（必买）：医用碘伏（温和不刺激、可成保护膜；碘过敏禁用、甲亢慎用）+ 无菌棉签/棉球；0.9% 生理盐水（清洗伤口首选，小浅伤口冲净即可贴敷）
  - 消毒红线：75% 酒精与碘酊（碘酒）仅用于伤口周围皮肤消毒，切勿直接涂擦开放伤口（刺痛且凝固蛋白影响愈合；碘酒还需 75% 酒精脱碘）
- **Images**: `kit_bandage.png`、`kit_antiseptic.png`（分别位于上下两大块左侧，独立成组承接 P02 Morph）
- **Motion suggestion**: 接收来自 P02 的 `bandage-illus` 与 `antiseptic-illus` 双焦点 Morph；同时顶部四类进度高亮胶囊 `p03-category-focus` 作为 Morph 起点，切至 P04 时右滑至 03·04
- **Fact IDs**: F002, F004, F005, F009, F010, F015, F016, F017, F021, F022, F028

#### Slide 04 - 采购清单（下）：常用药与工具，怎么备

- **Audience move**: 容易把急救箱塞满乱买的神药，或忽略手套剪刀等救命小工具 → 建立「5 类常备药按需备 + 按老人孩子追加 + 关键防护工具配齐」的理性配置逻辑
- **Relationships**: 顶部四类进度条承接 P03 右滑至 03·04（order）；主体上下分列 03 常用药与 04 工具防护，常用药内部拆分为「通用 5 品类」与「老人/小孩特殊追加」两组归属（membership）
- **Composition**: Reference — 延续 P03 顶部四类进度条（高亮胶囊平滑移至右侧 03·04）；上部 03 常用药板块左侧放 `kit_medicine.png`，右侧 5 枚品类标签 + 老人/小孩双追加栏；下部 04 工具防护板块左侧放 `kit_tools.png`，右侧分「防护隔离」与「处置监测」两列，并附紧急联系卡提醒。
- **Title**: 常用药与工具，怎么备
- **Core message**: 常用药只备品类不盲目囤货、按家庭成员精准加配；防护手套、圆头剪刀和体温计同样关键
- **Content**:
  - 03 常用药（五类对症备用，不囤货、不写剂量、遵医嘱看说明书）：退烧止痛 · 抗过敏 · 肠胃应急 · 外用止痛 · 清凉解暑
  - 特殊成员追加（广州市卫健委）：有确诊冠心病老人 → 硝酸甘油片或速效救心丸 + 上臂式电子血压计；有小孩家庭 → 儿童退热药、退热贴、无菌敷贴、蚊虫叮咬膏、生理盐水洗鼻剂；另加个人长期慢病药
  - 04 工具与防护（基础必备）：一次性医用外科手套（非乳胶优先，施救先护己）、医用圆头剪刀（防剪伤皮肤）、镊子、非水银电子体温计、电子血压计（定期查电量与校准）
  - 进阶补充（北京急救中心 / 美国红十字会）：医用外科口罩、护目镜、速冷冰袋、急救毯、带单向阀 CPR 人工呼吸面膜，以及一张写好病史/过敏史与紧急联系人的纸卡
- **Images**: `kit_medicine.png`、`kit_tools.png`（分别位于上下两大块左侧，保持与 P03 平行视觉韵律）
- **Motion suggestion**: 接收来自 P03 的 `category-focus-pill`（从左侧 01·02 滑至右侧 03·04）焦点进度 Morph
- **Fact IDs**: F007, F008, F011, F012, F013, F015

### Part 2: 避坑清退与日常维护

#### Slide 05 - 误区清退：这几样，今天就清出去

- **Audience move**: 家里药箱还留着长辈传下来的红药水、紫药水或舍不得扔的过期药 → 明白它们的明确危害，立刻动手清退，并学会中国官方口径的「破坏包装后合规丢弃」做法
- **Relationships**: 三项应清退旧物（红药水、紫药水、过期/变质及误用消毒液）构成并列警示项（membership），下方中国国家药监局过期药处置两条路径构成行动收束（link）
- **Composition**: Reference — 顶部朱红警示眉题 + 主标题，右上角嵌入 `clear_out_drugs.png` 透明手绘插画；中部三条横向高对比清退警示条（左朱红叉标+品名，右危害理由与替代品）；底部燕麦色高亮专栏介绍「过期药怎么合规扔」的两条官方途径，特别放大「破坏药盒包装」这一关键动作。
- **Title**: 这几样，今天就清出去
- **Core message**: 红药水含汞、紫药水潜藏致癌且遮盖伤口、过期药失效生菌——立刻清箱，丢弃前记得破坏包装盒
- **Content**:
  - 清退 01 · 红药水（汞溴红）：含重金属汞有机化合物有毒、抑菌弱，大面积擦伤易致皮肤坏死，且严禁与碘酊混用或同部位先后使用（广西药监局 / 广州市卫健委）
  - 清退 02 · 紫药水（龙胆紫）：结痂太快易致深脏伤口痂下积脓、染色遮盖创面观察，且已被列为潜在致癌剂（广西药监局 / 广州市卫健委）
  - 清退 03 · 过期/变质药 & 误用高浓消毒液：过期药效价下降甚至滋生细菌；未过期但变色、粘连、开裂、异味也禁服；双氧水若备浓度绝不超 3%，Mayo Clinic 建议割伤擦伤也不用双氧水或碘酊
  - 过期药怎么扔（国家药监局 · 《国家危险废物名录》2021）：家庭未集中收集的废药可按生活垃圾处理——途径 ① 送正规回收点无害化处理；途径 ② **破坏药品包装盒后**随生活垃圾分散丢弃、分类回收（防不法翻新流入）
- **Images**: `clear_out_drugs.png`（位于页首右侧与第一警示条呼应，透明底无外框）
- **Fact IDs**: F018, F019, F020, F023, F024, F025, F026, F027, F072, F073, F074, F075

#### Slide 06 - 存放与复检：放哪儿、多久查一次

- **Audience move**: 习惯把药箱塞进卫生间柜子或床底角落、买完三年没打开过 → 立刻改放到阴凉干燥且大人顺手、孩子够不着的位置，并用 5 步法落定每 3 个月自查习惯
- **Relationships**: 上半区「放对位置 vs 三处别放」构成对照（contrast）；下半区「每 3 个月自查徽章 + 每年彻底翻箱」驱动「检查五步」顺序执行（order）
- **Composition**: Reference — 上半区左右不对称布局：左置 `kit_storage.png` 透明插画与「阴凉·干燥·避光·儿童锁」核心口诀，右列三处最常见错误存放地（卫生间、灶台电器旁、汽车手套箱）；下半区以醒目的「每 3 个月自查」暖赭圆角徽章（作为 P06→P07 Morph 起点）领起，旁列国内 3 个月 vs 美国红十字会 1 年双节点，下方紧凑排布「检查五步」横向/列表动作条。
- **Title**: 放哪儿、多久查一次
- **Core message**: 找一个「成人秒拿、孩子够不着、阴凉干燥」的固定位，每 3 个月快查效期、每年彻底翻箱一次
- **Content**:
  - 放哪儿对：客厅/书房抽屉、橱柜或储物盒——阴凉干燥、通风避光，成人熟悉顺手，儿童看不见够不着（优选带儿童安全锁扣）
  - 三处别放：① 别放卫生间（淋浴高温潮气令药品提前变质）；② 远离炉灶、水槽与发热电器；③ 药品别放汽车手套箱（车载急救包只放包扎工具，药品另论）
  - 多久查一次：国内卫健委与药师口径——**每 3 个月自查 1 次**效期与性状；美国红十字会口径——**每年 1 次完整翻箱复核**（两节点互补）
  - 检查五步（美国红十字会）：① 查箱体开合与破损锈蚀 → ② 逐件查包装渗漏污渍与效期 → ③ 清箱内灰尘碎屑 → ④ 换掉过期/损坏品 → ⑤ 写下本次检查日期贴箱边
- **Images**: `kit_storage.png`（上半区左侧透明插画）
- **Motion suggestion**: `p06-cadence-badge`（「每 3 个月自查」圆角焦点徽章）作为 Morph 起点，切至 P07 时平滑缩移至保质期图表右上角作持续呼应
- **Fact IDs**: F029, F030, F031, F032, F033, F034, F035, F036, F037, F040

#### Slide 07 - 保质期参考：常见物资能放几年？

- **Audience move**: 觉得纱布、软膏、湿巾买一次就能用十年 → 看清不同品类 1–5 年的明显保质期梯度，明白为什么软膏湿巾必须高频巡检，以及「没过期也要换」的 3 条红线
- **Relationships**: 六类急救物资按保质期下限（年）构成数值排序对比（chart/horizontal_bar_chart），底部三条「未过期也须提前换」信号与上方柱图形成风险补充（link）
- **Composition**: Reference — 呼吸感数据专页：顶部左侧大标题与副题，右侧承接 P06 Morph 滑入的「每 3 个月自查」焦点徽章；中部全幅原生校准水平条形图（朱红标 1–2 年高频更换、暖赭标 3 年、墨绿标 4–5 年耐放品类），留足坐标与数值空间；底部燕麦色横条列出 3 个「未过期也立刻换」的实物信号。
- **Title**: 常见物资能放几年？
- **Core message**: 烧伤软膏与消毒湿巾仅 1–2 年就可能失效，而未拆封纱布工具可达 5 年——短效软膏湿巾是每 3 个月自查的重点
- **Content**:
  - 数据口径说明：按美国红十字会急救包保质期参考下限（单位：年；区间项标注完整区间并取下限提前提醒）
  - 烧伤软膏（参考 1–2 年）：1 年（高频盯防）
  - 酒精湿巾：2 年（高频盯防）
  - 抗生素软膏：2 年（高频盯防）
  - 洗眼液：3 年（中期复核）
  - 免洗洗手液（参考 4–5 年）：4 年（长效巡检）
  - 无菌纱布·绷带·胶带·工具（包装完好）：5 年（长效巡检）
  - 没过期也要换的 3 个信号：① 创可贴与医用胶布久放黏性明显下降；② 纱布包装受潮或发黄变色；③ 药片变色、粘连、变软变硬、开裂缺角或有异味
- **Visualization**: `p07-shelf-life-chart` — 水平条形图（`chart/horizontal_bar_chart`），展示 6 类急救物资保守保质期下限（1, 2, 2, 3, 4, 5 年），短效 1–2 年以朱红高亮、3 年以暖赭区分、4–5 年以草本墨绿呈现
- **Native-ready**: p07-shelf-life-chart=yes
- **Motion suggestion**: 接收来自 P06 的 `cadence-badge` 焦点徽章 Morph（落位于标题右侧独立组，绝不触碰原生图表组 `p07-shelf-life-chart`）
- **Fact IDs**: F038, F039, F075

### Part 3: 两条现场急救流程与长按总表

#### Slide 08 - 现场急救一：割伤出血怎么处理

- **Audience move**: 家里有人切菜或摔伤流血时手忙脚乱，甚至拔异物、撒止血粉或揭掉浸透的纱布 → 沿着清晰分叉流程图 3 秒判断轻重，掌握「小伤湿润护创」与「大出血打 120 + 原位加压」的保命动作
- **Relationships**: 顶部伤情判断节点分叉链接（order + link）到左侧「小伤口 4 步自理」与右侧「大出血 4 步急救」两条并行流程，底部汇总「何时就医 / 破伤风 / 立即打 120 四种情况」红线提示（contrast）
- **Composition**: Reference — 拓扑装配流程图：顶部居中判断菱形/胶囊节点经真实连接线箭头分叉为左右双轨竖向流程（左墨绿轨 4 步小伤口、右朱红轨 4 步大出血，步骤间以真实箭头连接符串联，右轨旁嵌 `cut_press.png` 压迫止血手绘小图与止血带保守红线注记）；底部通栏朱红边框提示条列出破伤风就医信号与立即拨打 120 的 4 种情况。
- **Title**: 割伤出血怎么处理
- **Core message**: 先分轻重：小伤口冲净消毒后湿润覆盖；大出血先打 120、不拔深嵌异物、用纱布用力直压且渗血只加盖不揭原敷料
- **Content**:
  - 起点判断：先看出血量与伤口深度（浅小可控 → 走左轨；深、脏、喷涌或不确定 → 走右轨）
  - 左轨 · 小伤口自理：① 洗手并轻压抬高止血 → ② 流动清水或 0.9% 生理盐水冲净（周围可用肥皂勿入伤口；酒精消毒镊子去浅表污物）→ ③ 碘伏由内向外消毒 → ④ 薄涂抗生素软膏/凡士林并覆纱布或创可贴（勿自然风干、包扎勿过紧；换药口径：Mayo 建议每日或沾湿即换，国内国防部网科普指一般 3–5 天，按医嘱/创面情况执行）
  - 右轨 · 大出血急救：① 立即拨打 120，有条件戴一次性手套，勿拔除深嵌或较大异物、不探查伤口 → ② 覆盖无菌纱布手掌用力直接按压；渗血只在原敷料上叠加新纱布继续压，绝不揭下原敷料 → ③ 先盖后包、力度适中、持续止血（眼伤/异物处/疑颅骨骨折勿按压）→ ④ 平躺保暖并观察休克征象，疑骨折或头颈脊柱伤勿搬动
  - 止血带红线：仅四肢危及生命且压迫无效并受过训练时使用成品止血带；禁用电线/尼龙绳/皮带自制；一旦扎紧切勿自行松开或取下，务必记下使用时间交给急救人员处理
  - 就医与 120 红线：深脏伤口且近 5 年未打破伤风疫苗，或出现红肿渗液发热应就医；立即打 120 四情形：疑似心梗的胸痛或胸口压榨感（不要等待）、意识模糊/抽搐昏迷、严重创伤出血不止、呼吸困难面色青紫
- **Images**: `cut_press.png`（紧贴右轨直接压迫止血步骤的透明手绘动作小图）
- **Fact IDs**: F017, F041, F042, F043, F044, F045, F046, F047, F048, F049, F050, F051, F052, F053, F054, F055, F056, F078

#### Slide 09 - 现场急救二：烫伤五步：冲·脱·泡·盖·送

- **Audience move**: 烫伤后本能去抹牙膏、酱油、敷冰块或挑破水疱 → 牢记「冲·脱·泡·盖·送」五步硬参数，第一秒就打开 15–25℃ 常温自来水冲满 15–30 分钟
- **Relationships**: 冲 → 脱 → 泡 → 盖 → 送五步构成严格单向时序拓扑流程（order），紧邻各步挂载关键参数与人群禁忌，底部三项严禁土方构成强反差警示（contrast）
- **Composition**: Reference — 拓扑装配五步纵向阶梯流程图：左侧贯穿一条真实带箭头连接符串联的「冲 → 脱 → 泡 → 盖 → 送」五枚大字序号徽章，右侧为对应五张等宽动作卡（第 1 步「冲」旁嵌 `burn_water.png` 手绘冲水小图并重点突出 `15–25℃ · 15–30 分钟`；第 5 步「送」转为朱红强调送医门槛）；底部通栏禁用警示条列出严禁涂抹物、严禁冰敷与水疱 1 cm 分界原则。
- **Title**: 烫伤五步：冲·脱·泡·盖·送
- **Core message**: 烫伤黄金第一步是用 15–25℃ 常温流动水持续冲 15–30 分钟，绝不冰敷、不涂牙膏酱油、不挑破水疱
- **Content**:
  - 01 冲（最关键）：立即用 15–25℃ 常温自来水持续冲洗 **15–30 分钟**（至少 15 分钟；国际 NHS / ANZCOR 建议至少 20 分钟，事发 3 小时内降温仍有意义）
  - 02 脱：充分冲凉后轻柔脱衣，肿胀前先摘戒指手表；衣物与皮肤粘连时，用剪刀剪开周围、保留粘连处，绝不硬撕
  - 03 泡：小面积烫伤可冷水浸泡 **10–20 分钟**；大面积烫伤及老人、婴幼儿禁止久泡，未伤部位注意保暖防低体温
  - 04 盖：用无菌纱布或干净棉布轻覆创面；冷却后也可用干净保鲜膜**平铺**覆盖勿缠绕，禁用创可贴等黏性敷料
  - 05 送（立即急诊）：烫伤面积大于手掌（或直径 >8 cm）、起泡变色/干硬焦黑、位于头面部/手足/大关节/会阴、婴幼儿或老人、渗液异味，以及化学或电烧伤
  - 绝对禁止：严禁涂牙膏、酱油、醋、香油、黄油、草木灰或药膏（封热加重伤情）；严禁冰块/冰水直接冰敷；严禁自己挑破水疱（<1 cm 保留，>1 cm 交医生处理）
- **Images**: `burn_water.png`（紧贴第 1 步「冲」右侧的透明手绘冲水动作小图）
- **Fact IDs**: F057, F058, F059, F060, F061, F062, F063, F064, F065, F066, F067, F068, F069, F070, F071, F077

#### Slide 10 - 收尾总表：一张总表，长按保存

- **Audience move**: 看完九张卡片需要一页随时翻看、对照采购与每季度自查的浓缩行动工具 → 长按保存这张清晰总表，并在合上页面前记住「备对药 + 懂急救」的家庭培训行动建议
- **Relationships**: 四大类目作为行记录 ×「必配核心项 / 避坑红线 / 复检与效期」三列属性构成标准记录表格（table/record_table）
- **Closing impact**: 绑定收尾行动句为「备对药 + 懂急救才是双重保障：建议每个家庭至少一人参加红十字会或急救中心的基础培训，学会止血、包扎与心肺复苏」；可调构图参考为顶部清晰保存提示标题 + 中部全幅原生语义记录总表（四行四列，高可读 32px 正文与温和斑马纹）+ 底部草本墨绿行动呼吁卡与完整权威参考署名。
- **Composition**: Reference — 收藏收尾卡：顶部标题与「长按保存 · 照单采购 · 每 3 个月勾检」眉标；中部占据核心画幅的原生语义记录总表（`table/record_table`）；底部温暖收尾行动卡（引用 F076 双重保障建议）与完整官方出处索引。
- **Title**: 一张总表，长按保存
- **Core message**: 按表配齐四类、避开四大高频坑、定好 3 个月自查提醒，再让家里至少一人学一次基础急救
- **Content**:
  - 表格列头：分类 | 必配核心项（品类级） | 避坑红线 | 复检与参考效期
  - 行 1 · 01 止血包扎：无菌纱布、多种尺寸创可贴、医用胶带、弹力绷带、三角巾 | 止血粉有争议不作必配；大出血渗血不揭原敷料；止血带禁自制 | 包装完好约 5 年；受潮失黏即换
  - 行 2 · 02 清洗消毒：医用碘伏 + 无菌棉签/棉球、0.9% 生理盐水、消毒湿巾 | 清理红药水与紫药水；75% 酒精与碘酒勿直接涂开放伤口 | 湿巾约 2 年；每 3 个月查密封
  - 行 3 · 03 常用药：退烧止痛/抗过敏/肠胃/外用止痛/解暑 5 类 + 老人小孩专配 | 不囤货不凭经验用药；变色开裂即弃；丢弃前破坏药盒包装 | 软膏 1–2 年；每 3 个月必查效期
  - 行 4 · 04 工具防护：一次性外科手套、圆头剪刀、镊子、体温计、血压计、口罩、联系卡 | 别放卫生间、灶台旁；药品别放车内手套箱；防儿童触及 | 工具可达 5 年；每年彻底翻箱 + 校血压计
  - 收尾行动卡：「备对药」加「懂急救」才是双重保障——建议每个家庭至少有一人参加一次红十字会或急救中心的培训，学会止血、包扎、心肺复苏等基础技能（广州市卫健委）
  - 权威出处汇总：应急管理部《全国基础版家庭应急物资储备建议清单》· 北京急救中心《家庭医疗应急物品指导目录》· 广州市卫健委 · 广西药监局 · 国家药监局 · 首都之窗 · 国防部网 · 美国红十字会 · Mayo Clinic · MedlinePlus · NHS · ANZCOR
- **Visualization**: `p10-master-checklist` — 原生语义记录总表（`table/record_table`），4 行数据 × 4 列，完整承载 `ppt-master.semantic-table.v2` 单元格样式、列宽、对齐与细横线分割
- **Native-ready**: p10-master-checklist=yes
- **Fact IDs**: F001, F009, F010, F011, F012, F013, F014, F018, F019, F021, F024, F028, F029, F030, F032, F035, F037, F038, F039, F048, F073, F075, F076

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 严格立足每页最终 SVG 内容与已验证事实（F001–F078），不做未经溯源的剂量或诊断建议；每页讲稿补充生活化场景代入与平实易懂的转场衔接
- **Total duration**: 约 8–10 分钟（每张卡片 45–65 秒，适合社区健康微课或家庭科普短视频口播）
- **Notes style**: 温和实用、像社区医生或急诊科普朋友面对面聊天的口语化表达（conversational community-health-talk）
- **Presentation purpose**: 让普通中国家庭读者照着四类骨架把急救包配齐、清退禁用旧物并合规处理过期药、落实存放与 3 个月检查节奏，并记住割伤与烫伤的正确急救流程
