<!-- ppt-master-schema: design-spec/v1 -->
# 家用急救包怎么配 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 66_opt_first_aid_xhs |
| Canvas Format | Xiaohongshu (RED) (1242×1660) |
| Outline Mode | planned |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 关注居家安全与日常外伤应急的中国家庭（含老人、儿童及常备药箱人群） |
| Communication Intent | 系统科普家庭急救包四类科学配置、老药箱避坑清退、正确存放与定期复检、常见物资保质期参考及割伤/烫伤现场急救标准流程，并以一张可长按收藏的总表收束行动。 |
| Desired Audience Outcome | 读者对照四类清单清点并配齐家中急救包，及时清退红紫药水等隐患物品，设好每 3 个月复检提醒，并在突发割伤或烫伤时按标准流程正确急救与送医。 |
| Core Message / Ask / Action | 不是囤药箱——4 类配齐 · 2 条流程 · 1 张总表；今晚对照总表清一次药箱，手机日历设好每 3 个月复检提醒。 |
| Reading Mode | text |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — default |
| Custom Animations | enabled — default |
| Narration Audio | disabled — default |
| Required Coverage | 四大分类配置（止血包扎/清洗消毒/常用药/工具防护）与官方清单对照; 避坑清退（红紫药水/过期药/双氧水与合规处置）、存放复检五步法与P07美国红十字会保质期原生水平条形图; P08割伤分诊急救、P09烫伤五步冲脱泡盖送与P10原生4×4收藏总表 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | Xiaohongshu (RED) |
| viewBox | `0 0 1242 1660` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: sketch-notes, editorial
- **Visual Style Behavior**: Warm lifestyle family medical handbook on cream-ivory paper with crisp white structured panels, editorial hairline rules, and hand-inked watercolor illustrations; reassuring clinical emerald-teal anchors structure, coral-red marks emergency prohibitions, warm amber signals cautions, and all cards fit copy height tightly with zero hollow lower voids.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF6F0 | Primary warm cream-ivory paper canvas |
| Secondary background | #FFFFFF | Clean card surfaces and structured bands |
| Primary | #1B6B5A | Reassuring clinical emerald-teal structural anchor |
| Accent | #C94032 | Emergency warning, prohibitions, and urgent triage highlights |
| Secondary accent | #B86B14 | Warm amber caution graphics, mid-tier shelf-life bars, and callout strokes |
| Body text | #1E2926 | Primary deep charcoal-ink copy |
| Secondary text | #42524D | High-contrast captions, labels, and source citations (>= 7:1 on cream/white) |
| Divider | #D8CFC2 | Warm editorial hairlines and structural separators |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 28 |
| Title | 56 |
| Subtitle | 34 |
| Annotation | 22 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-filled

| Icon Path | Meaning |
| --- | --- |
| tabler-filled/medical-cross | 家庭急救与医疗应急主标识 |
| tabler-filled/bandage | 止血包扎与创口敷料 |
| tabler-filled/droplet | 清洗消毒与生理盐水冲洗 |
| tabler-filled/pill | 常用对症药物分类 |
| tabler-filled/shield-check | 安全防护与合规配置 |
| tabler-filled/shield-lock | 儿童安全锁与收纳隔离 |
| tabler-filled/alert-triangle | 风险警示与争议/红线提醒 |
| tabler-filled/circle-x | 明确禁用与禁止操作 |
| tabler-filled/forbid | 避坑清退红牌与禁忌行为 |
| tabler-filled/trash | 过期药品合规销毁与丢弃 |
| tabler-filled/home | 家庭客厅/书房适宜存放点 |
| tabler-filled/bath | 卫生间潮湿禁用存放区 |
| tabler-filled/flame | 炉灶热源与烫伤警示 |
| tabler-filled/car | 汽车手套箱高温禁放药品 |
| tabler-filled/calendar | 每 3 个月与年度复检周期 |
| tabler-filled/clock | 急救时长与效期时限 |
| tabler-filled/phone-call | 立即拨打 120 紧急求助 |
| tabler-filled/hospital-circle | 及时送医与破伤风/急诊处置 |
| tabler-filled/clipboard-list | 采购清单与复检核对清单 |
| tabler-filled/bookmark | 长按收藏与行动保存提示 |
| tabler-filled/info-circle | 合规说明与权威口径注释 |
| tabler-filled/check | 正确做法与核对完成项 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| 07 | chart | chart/horizontal_bar_chart | 美国红十字会 6 类常见急救物资保质期参考下限（单位：年） |
| 10 | table | table/record_table | 四大分类 4×4 家庭急救包收藏总表（必配核心项、避坑红线、复检与效期） |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_kit.png | 敞开的家用急救箱全景手绘插画（纱布、碘伏、药瓶、剪刀、体温计） | no-crop | user | Existing |
| kit_bandage.png | 止血包扎用品手绘插画（纱布卷、绷带、创可贴、医用胶带） | no-crop | user | Existing |
| kit_antiseptic.png | 清洗消毒用品手绘插画（医用碘伏瓶、生理盐水、无菌棉签棉球） | no-crop | user | Existing |
| kit_medicine.png | 家庭常用对症药品手绘插画（药瓶、药盒、药膏） | no-crop | user | Existing |
| kit_tools.png | 急救工具防护手绘插画（一次性手套、圆头剪刀、镊子、电子体温计） | no-crop | user | Existing |
| clear_out_drugs.png | 清退老药箱红紫药水与过期药手绘插画 | no-crop | user | Existing |
| kit_storage.png | 家庭安全收纳存放急救箱手绘插画 | no-crop | user | Existing |
| cut_press.png | 割伤用无菌纱布直接加压止血手绘插画 | no-crop | user | Existing |
| burn_water.png | 烫伤用流动常温冷水持续冲洗降温手绘插画 | no-crop | user | Existing |

## IX. Content Outline

### 封面

#### Slide 01 - 封面：家用急救包怎么配

- **Audience move**: 破除“急救包=囤药箱”的误区，建立“4 类配齐 · 2 条流程 · 1 张总表”的全局框架并触发收藏意愿
- **Relationships**: membership(4 类骨架预览属于同一家用急救包体系)
- **Rhythm**: anchor
- **Title**: 家用急救包怎么配
- **Core message**: 不是囤药箱——4 类配齐 · 2 条流程 · 1 张总表
- **Cover impact**: 敞开式温暖手绘急救箱主插画居中领衔，搭配醒目手账眉标与紧凑四类预览底条，清晰划定品类级科普合规边界。
- **Content**:
  - 眉标：家庭应急科普手账 · 建议收藏备用 | 01 / 10
  - 副标题：不是囤药箱——4 类配齐 · 2 条流程 · 1 张总表
  - 主图：`cover_kit.png`
  - 四大骨架预览条：`01 止血包扎`（纱布·绷带·创可贴）· `02 清洗消毒`（碘伏·生理盐水）· `03 常用药`（5类对症不囤货）· `04 工具防护`（手套·圆头剪·体温计）
  - 合规边界提示：仅给品类级配置建议，不含具体药品剂量；用药请看说明书或遵医嘱。
  - 来源：应急管理部 · 北京急救中心 · 广州市卫健委 · 国家药监局 · 美国红十字会
- **Composition**: 顶部眉标与大字主副标题居上，中段大尺寸敞开急救箱插画配温暖圆形纸纹底托，下方紧凑 2×2 四类骨架速览带（高度严格贴合双行文案），底部合规免责与来源栏。

### Part 1: 先建骨架与采购清单

#### Slide 02 - 先建骨架：记住四类，比记数量有用

- **Audience move**: 从零散囤药转向四大功能模块的系统记忆，同时理清国内两份权威官方清单的定位差异
- **Relationships**: membership(四大功能模块构成完整家用急救包); contrast(北京急救中心日常医疗目录 vs 应急管理部上位防灾清单)
- **Rhythm**: dense
- **Title**: 记住四类，比记数量有用
- **Core message**: 只囤药不备外伤用品，急用时直接卡壳——先搭齐这四块
- **Content**:
  - 导语：只囤药不备外伤用品，急用时直接卡壳——先搭齐这四块
  - 2×2 四大模块（分别配 `kit_bandage.png`、`kit_antiseptic.png`、`kit_medicine.png`、`kit_tools.png`）：
    - `01 止血包扎`：无菌纱布、胶带、多尺寸创可贴、弹力绷带与三角巾
    - `02 清洗消毒`：首推医用碘伏与无菌棉签，配 0.9% 生理盐水冲净伤口
    - `03 常用药`：退烧止痛、抗过敏、肠胃、外用与解暑 5 类对症不囤货
    - `04 工具防护`：外科手套、圆头剪刀、镊子、体温计、血压计与紧急联系卡
  - 底部官方清单对照（国内两份官方清单的区别）：
    - 北京急救中心指导目录（2020）：分基础与特殊两类，最贴日常医疗急救
    - 应急管理部基础版清单（11 项）：另含手电筒、救生哨等上位防灾物资
- **Composition**: 顶部 `PART 01 先建骨架` 眉标与标题导语，中部 2×2 均等图文四象限卡（图居上、编号徽章与双行精练文案紧凑排布无下空），底部双栏浅米色官方清单对照条。

#### Slide 03 - 采购清单（上）：止血包扎与消毒，买什么

- **Audience move**: 拿到 01 止血包扎与 02 清洗消毒可直接照单采购的品种、四口之家参考数量与两项关键禁忌
- **Relationships**: membership(01 止血包扎与 02 清洗消毒并列详单); contrast(推荐的碘伏/生理盐水 vs 禁直接入开放伤口的酒精/碘酒与争议止血粉)
- **Rhythm**: dense
- **Title**: 止血包扎与消毒，买什么
- **Core message**: 外伤先备齐无菌敷料与温和消毒两件套，避开止血粉与刺激性消毒液误区
- **Content**:
  - 顶部导航：`当前：01 止血 · 02 消毒` | `下页：03 常用药 · 04 工具`
  - **01 止血包扎 · 必买项**（配 `kit_bandage.png`）：无菌纱布（独立装）+ 医用胶带；多尺寸创可贴 + 弹力绷带 + 三角巾。四口之家参考量（美国红十字会）：创可贴 25 片 · 3×3 / 4×4 寸纱布各 5 片 · 吸收性敷料 2 片 · 绷带 2 卷 · 三角巾 2 条。
  - 争议提示·止血粉不列必买：应急管理部清单虽含止血粉，但国防部网止血科普提醒尽量不用，会刺激并遮盖创面、影响医生诊断与清创。
  - **02 清洗消毒 · 认准两样**（配 `kit_antiseptic.png`）：医用碘伏 + 无菌棉签/棉球（温和无刺激、可在创面成保护膜）；0.9% 生理盐水（清洗首选，小浅伤口冲净即可贴创可贴或纱布）。注：碘过敏禁用、甲亢慎用；可另备消毒湿巾。
  - 消毒红线：75% 酒精与碘酊（碘酒）只消毒伤口周围皮肤，切勿直接涂开放伤口——刺痛且凝固蛋白影响愈合；碘酒涂后还须用酒精脱碘。
- **Composition**: 顶部进度切换条，主体上下两大横向图文板块（上块 01 止血包扎左图右清单 + 琥珀色争议提示条，下块 02 清洗消毒左清单右图 + 珊瑚红消毒红线框），每块紧密贴合文本高度。
- **Motion suggestion**: 导航进度条与 P04 承接推进，板块按 01→争议→02→红线依次渐显。

#### Slide 04 - 采购清单（下）：常用药与工具，怎么备

- **Audience move**: 掌握 5 类对症常用药的家庭定制逻辑（老人/儿童）与救命防护小件及紧急信息卡配置
- **Relationships**: membership(03 常用药含基础5类+老人/儿童特需; 04 工具防护含必配小件+进阶装备与联系卡)
- **Rhythm**: dense
- **Title**: 常用药与工具，怎么备
- **Core message**: 常用药 5 类按需小量备并兼顾老人儿童，防护工具与纸质紧急信息卡同样关键
- **Content**:
  - 顶部导航：`已看：01 止血 · 02 消毒` | `当前：03 常用药 · 04 工具`
  - **03 常用药 · 五类对症备**（配 `kit_medicine.png`）：退烧止痛 / 抗过敏 / 肠胃应急 / 外用止痛 / 清凉解暑；按需小量备齐、不盲目囤货；另加个人长期慢病药，服药一律看说明书或遵医嘱。
    - 家有确诊冠心病老人：常备硝酸甘油片或速效救心丸 + 上臂式电子血压计（定时查电）
    - 家有儿童额外补充：儿童退热药、退热贴、无菌敷贴、蚊虫叮咬膏、生理盐水洗鼻剂
  - **04 工具防护 · 救命小件**（配 `kit_tools.png`）：一次性医用外科手套（非乳胶）、圆头医用剪刀 + 镊子（防剪伤）、非水银电子体温计 + 电子血压计（定期查电校准）。
  - 进阶补充与紧急信息卡（北京急救中心 / 美国红十字会）：可增配医用外科口罩、护目镜、速冷冰袋、急救毯、单向阀 CPR 面膜；箱内放一张写清过敏史、慢病与紧急联系人的纸卡。
- **Composition**: 顶部与 P03 呼应的进度切换条，上半区 03 常用药配 5 类紧凑标签矩阵 + 老人/儿童双分栏专配提示，下半区 04 工具防护配三联关键小件 + 底部进阶补充与纸质信息卡手账便签。

### Part 2: 避坑清退、存放复检与效期

#### Slide 05 - 避坑清退：这几样，今天就清出去

- **Audience move**: 识别并立刻清理老药箱里高风险的红紫药水与过期/误用物品，并学会合规安全的废药处置动作
- **Relationships**: contrast(三条红牌清退项与风险根因); order(废药处置的两种合规途径与破盒细节)
- **Rhythm**: dense
- **Title**: 这几样，今天就清出去
- **Core message**: 老药箱里留最久的，往往最该先清——留着不仅没用，还可能耽误或伤身
- **Content**:
  - 导语：老药箱里留最久的，往往最该先清——留着不仅没用，还可能耽误或伤身（配 `clear_out_drugs.png`）
  - 三条红牌清退：
    - `禁用 01` **红药水（红汞 / 汞溴红）**：含重金属汞有毒、抑菌弱，大面积擦伤易致坏死；严禁与碘酊混用或同部位先后涂，请改用碘伏。
    - `禁用 02` **紫药水（龙胆紫 / 甲紫）**：结痂太快易致深脏伤口痂下积脓，且染色遮伤口；属潜在致癌剂，卫健系统科普要求全部清出。
    - `清退 03` **过期 / 变质药 & 误用消毒液**：过期药失效生菌，变色粘连开裂未过期也禁服；双氧水不超 3%，Mayo 建议外伤不用它和碘酒。
  - 过期药合规处置（国家药监局口径 / 《国家危险废物名录》2021：家庭未集中收集废药可按生活垃圾处理）：
    - 途径 ① 集中回收：送到药店或社区正规回收点，集中收集并作无害化处理
    - 途径 ② 关键细节别漏：先破坏药品包装盒，再随生活垃圾分散丢弃、分类回收
- **Composition**: 顶部标题与右侧 `clear_out_drugs.png` 视觉锚点形成不对称开篇，中段三条红边清退警示带（左红牌序号、右粗体品名与紧贴双行说明），底部绿色双柱合规处置框。

#### Slide 06 - 存放与复检：放哪儿、多久查一次

- **Audience move**: 选定家中正确存放位置、避开三大毁药雷区，并建立“3 个月自查 + 1 年翻箱”的五步复检节律
- **Relationships**: contrast(正确存放四要素 vs 三处千万别放); order(复检五步法 ①查箱体→②查效期→③清灰尘→④换破损→⑤记日期)
- **Rhythm**: dense
- **Title**: 放哪儿、多久查一次
- **Core message**: 选对“阴凉干燥避光儿童锁”位置，每 3 个月自查、每年按五步彻底翻箱
- **Content**:
  - 正确存放（配 `kit_storage.png`）：阴凉 · 干燥 · 避光 · 儿童锁——放客厅或书房抽屉、橱柜，大人顺手秒拿，儿童看不见够不着（优选带安全锁扣）。
  - 这三处千万别放：① 别放卫生间柜子（高温潮气致药变质失效）；② 远离炉灶、水槽与发热电器（热源水汽加速受潮）；③ 药品别放汽车手套箱（过热过冷受潮，车载包只放包扎工具）。
  - 复检周期：每 3 个月自查、1 年彻底翻箱复核（国内卫健委/药师口径每 3 个月查效期与性状；美国红十字会口径每年翻箱）。
  - 复检五步法（美国红十字会）：`① 查箱体`（开合顺畅有无破损锈蚀）→ `② 查效期`（逐件查渗漏污渍与过期）→ `③ 清灰尘`（倒空擦净灰尘碎屑）→ `④ 换破损`（过期受潮损坏立刻补换）→ `⑤ 记日期`（写下检查日期贴箱边）。
- **Composition**: 上半区左图（`kit_storage.png`）+ 右侧正确存放四关键词胶囊与说明，中段横向三联紧凑禁区红卡（带浴室/火焰/汽车图标），下段双口径复检节律条 + 开放式五步编号阶梯流程（每步紧凑贴合单行/双行说明，绝不拉高空框）。

#### Slide 07 - 保质期量化参考：常见物资能放几年？

- **Audience move**: 通过清晰量化条形图一眼锁定短效软膏与湿巾，并掌握“未过期也必须立刻更换”的 3 个实物失效信号
- **Relationships**: contrast(6 类物资按保质期下限 1–5 年分层对比); membership(3 个提前更换信号)
- **Rhythm**: breathing
- **Title**: 常见物资能放几年？
- **Core message**: 软膏和湿巾 1–2 年最快到期，效期内失黏、受潮、变色也必须立刻换
- **Native-ready**: shelf-life-bar=yes
- **Content**:
  - 原生水平条形图（美国红十字会保质期参考下限，单位：`年`）：
    - `烧伤软膏 (1–2年)`: 1
    - `酒精湿巾`: 2
    - `抗生素软膏`: 2
    - `洗眼液`: 3
    - `免洗洗手液 (4–5年)`: 4
    - `纱布·胶带·剪镊工具`: 5
  - 颜色分层图例：`1–2 年·高频盯防`（珊瑚红） / `3 年·中期复核`（温润琥珀） / `4–5 年·包装完好耐放`（医疗翠青绿）；提示角标：`每 3 个月自查 · 重点盯紧短效软膏`
  - 没到有效期也要立刻换的 3 个信号：
    - `01 创可贴与胶布`：放久未必变质，但黏性会明显下降，贴不牢立刻更换
    - `02 无菌纱布敷料`：外包装一旦受潮、破损或发黄变色，无菌失效必须换
    - `03 盒内常备药品`：药片变色、粘连、开裂、软硬异常或有异味均禁服
- **Composition**: 上中段大面积白底卡片承载原生可编辑水平条形图（含顶部分层图例与角标），下段三条横向紧致信号带（左翠青/琥珀编号徽标、右品名+单行/双行判断标准，紧贴文本高度零空洞）。

### Part 3: 两大现场急救流程

#### Slide 08 - 现场急救流程（一）：割伤出血怎么处理

- **Audience move**: 遇到割伤时先完成轻重分诊，小伤口按四步规范清创保护，大出血立即拨打 120 并正确加压止血
- **Relationships**: contrast(小伤口自行处理四步 vs 大出血先打120四步); order(两侧各自 1→2→3→4 急救时序)
- **Rhythm**: dense
- **Title**: 割伤出血怎么处理
- **Core message**: 先判轻重深浅：小伤口四步规范清护，深脏涌血先打 120 再持续直压止血
- **Content**:
  - 分诊决策头（配 `cut_press.png`）：先判轻重与深浅 → 左路「浅小可控 · 小伤口自行处理四步」 vs 右路「深/脏/涌血 · 大出血先打 120 再急救」
  - **小伤口四步**：
    1. 洗手 + 轻压止血（抬高伤处直至止血）
    2. 清水或生理盐水冲净（肥皂只洗周围勿入伤口，酒精镊子去污，清不净须就医）
    3. 碘伏由内向外消毒（不回头碰伤口）
    4. 湿润覆盖勿风干过紧（薄涂凡士林/软膏覆纱布；换药 Mayo 每日/沾湿即换，国防部网一般 3–5 天）
  - **大出血四步**：
    1. 立即打 120 + 戴手套（切勿拔出深嵌异物或探查伤口）
    2. 手掌直接用力按压（覆无菌纱布直压，渗血绝不揭原敷料，原位叠加继续压）
    3. 先盖后包稳妥固定（眼伤/异物/疑颅骨骨折勿按压）
    4. 平躺保暖减少搬动（观察休克征象，疑骨折/头颈脊柱伤勿搬动）
  - 止血带红线：仅四肢致命大出血且受训时用成品，禁电线皮带自制；一旦扎紧切勿自行松开或取下，务必记下使用时间交给急救人员。
  - 急救底栏：即打 120（疑似心梗胸痛/压榨感勿等 · 昏迷抽搐 · 大出血 · 呼吸困难）；就医/破伤风（深脏伤近 5 年未打破伤风，或红肿热痛渗液扩大须就医）。
- **Composition**: 顶部左标题与分诊决策头 + 右侧 `cut_press.png` 加压止血示意，中段翠绿（左·小伤口）与珊瑚红（右·大出血）双列四步对照流程，下段琥珀色止血带红线带 + 深炭红急救 120/就医分界底栏。

#### Slide 09 - 现场急救流程（二）：烫伤五步：冲·脱·泡·盖·送

- **Audience move**: 牢记“冲·脱·泡·盖·送”五字标准步骤、明确送医指征，并彻底戒掉涂牙膏酱油、冰敷与挑水疱三大误区
- **Relationships**: order(冲→脱→泡→盖→送五步时序流程); contrast(标准五步处置 vs 三条绝不能做的红牌禁忌)
- **Rhythm**: dense
- **Title**: 烫伤五步：冲·脱·泡·盖·送
- **Core message**: 烫伤黄金第一步是 15–25℃ 流动水冲足 15–30 分钟，绝不涂偏方、不冰敷、不挑泡
- **Content**:
  - 顶部配图 `burn_water.png` + 五字口诀摘要带
  - 五步纵列流程：
    - **冲**：15–25℃ 常温水冲 15–30 分钟（至少 15 分钟越早越好；NHS/ANZCOR 建议至少 20 分钟，事发 3 小时内降温仍有帮助）
    - **脱**：冲后轻脱衣物，先摘戒指手表；若衣物粘连皮肤，用圆头剪刀剪开周围、保留粘连部分，绝不硬撕
    - **泡**：小面积冷水泡 10–20 分钟；大面积烫伤及老人、婴幼儿禁止久泡，注意保暖防低体温
    - **盖**：无菌纱布轻覆或冷却后保鲜膜平铺（切勿缠绕肢体，禁用创可贴或带黏性敷料）
    - **送**：面积大于手掌（直径 >8 cm）、起泡变色干硬焦黑；累及头面、手足、会阴、大关节；婴幼儿/老人；化学或电烧伤 → 立即送医急诊
  - 三条绝不能做的底卡：`严禁涂偏方`（牙膏酱油醋香油黄油封热加重损伤）· `严禁冰块冰敷`（导致进一步冻伤）· `严禁挑破水疱`（<1 cm 保留护创，>1 cm 交医生处理）。
- **Composition**: 顶部标题与右侧 `burn_water.png` 冲洗插画并置，中段纵列连接线串联的五步徽章条目（大字圆徽“冲/脱/泡/盖/送”+ 右侧紧凑实务操作说明），底段三列紧致珊瑚红禁止卡（精准贴合三行文案高度，绝无底部空白）。

### 收藏总表

#### Slide 10 - 收藏总表：一张总表，长按保存

- **Audience move**: 收获一页可长按保存并随时核对的全景速查表，并立刻采取“今晚清箱 + 设 3 个月提醒 + 家人学急救”行动
- **Relationships**: membership(4×4 总表汇总四类配置、避坑红线与复检效期)
- **Rhythm**: anchor
- **Title**: 一张总表，长按保存
- **Core message**: 「备对药」+「懂急救」才是双重保障；今晚对照总表清一次药箱，设好每 3 个月复检提醒
- **Native-ready**: master-kit-table=yes
- **Content**:
  - 原生 4×4 语义总表（表头：`四大分类` | `必配核心项（品类）` | `避坑红线` | `复检与效期`）：
    - `01 止血包扎` | 无菌纱布、医用胶带、多尺寸创可贴、弹力绷带、三角巾 | 止血粉有争议不列必配；渗血不揭原敷料；止血带禁自制 | 完好约 5 年；受潮失黏即换
    - `02 清洗消毒` | 医用碘伏 + 无菌棉签棉球、0.9% 生理盐水、消毒湿巾 | 全清红药水紫药水；酒精碘酒勿直接涂开放伤口 | 湿巾约 2 年；每 3 个月查封
    - `03 常用药` | 退烧、过敏、肠胃、外用、解暑 5 类 + 老人小孩专配 | 不囤货看说明书；变色开裂即弃；弃前破坏药盒包装 | 软膏 1–2 年；每 3 个月必查
    - `04 工具防护` | 外科手套、圆头剪刀、镊子、体温计、血压计、口罩、联系卡 | 别放卫生间灶台旁；药品别放车手套箱；防儿童触及 | 工具达 5 年；每年翻箱校电
  - 底部呼吁与行动小贴士：「备对药」+「懂急救」才是双重保障（建议每个家庭至少有一人参加一次红十字会或急救中心基础培训，学会止血、包扎与心肺复苏，广州市卫健委建议）；行动小贴士：今晚对照总表清一次药箱，手机日历设好「每 3 个月复检」提醒。
  - 完整出处：应急管理部 · 北京急救中心 · 广州市卫健委 · 广西与国家药监局 · 首都之窗 · 国防部网 · 美国红十字会 · Mayo Clinic · MedlinePlus · 英国 NHS · ANZCOR
- **Composition**: 顶部收藏眉标与标题，中段醒目原生可编辑 4×4 语义总表（翠青深绿表头 + 斑马柔米交替行，精确控列宽零中文单字孤行），下方翠青底行动倡议卡与小贴士，最底完整权威来源栏。

## Forbidden

- No AI-generated images (user)
- No cropping or aspect-ratio distortion of the 9 provided illustrations (user)
- No text or badges below 4.5:1 WCAG contrast against their background (user)
- No tall empty lower voids inside cards or boxes (user)
- No specific drug dosage recommendations beyond category-level configuration (user)
