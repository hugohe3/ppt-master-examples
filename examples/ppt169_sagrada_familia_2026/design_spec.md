<!-- ppt-master-schema: design-spec/v1 -->
# 圣家族大教堂 1882–2026 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 圣家族大教堂 1882–2026：高迪百年与 172.5 米主塔的石构奇迹 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 建筑设计研究者、文化专刊读者与高迪百年专题观众 |
| Communication Intent | 以巴塞罗那建筑专刊质感完整呈现圣家堂 144 年五代接力、自然几何力学、仿生空间光影、三立面神学对话、18 座尖塔高程与 2026 百年封顶工程飞跃 |
| Desired Audience Outcome | 理解高迪以重力与自然几何摆脱飞扶壁的石构算法，清晰把握 172.5 米主塔封顶里程碑、百年庆典与当代城市共生张力 |
| Core Message / Ask / Action | 高迪以自然几何写下跨越世纪的开放算法：2026 年 172.5 米主塔加冕世界最高教堂，让「独创性，就是回归本源」化为活态圣殿 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 1882–2026 六大历史节点与规模底座; 反重力悬链线与三大直纹曲面; 7.5m 模数石构森林与 30/45/60/75m 四级拱顶及双旋石柱; 维拉-格劳昼夜三重彩窗光谱; 三座立面五维度原生可编辑对照表; 18 座尖塔分级高度与乌尔姆/蒙特惠奇山原生可编辑柱状图; 2026 百年后张拉预应力石材/CNC/砂岩溯源; 高迪百年四幕庆典与当代城市治理博弈; 7 幅 Wikimedia 实拍建筑摄影与完整规范署名 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: photo-editorial

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F3EC | Catalan limestone ivory canvas for light monograph spreads |
| Secondary background | #EDE6DA | Warm stone tonal surface for editorial insets and table banding |
| Primary | #14191F | Volcanic basalt dark ground for bookends (P01, P10), dark gallery (P05), and architectural structure |
| Accent | #9E3F1E | High-contrast Catalan terracotta for focal numerals, rules, and Jesus Tower highlight (WCAG AA >= 5.3:1 on ivory/stone) |
| Secondary accent | #1D4E89 | Mediterranean morning cobalt for structural contrast, comparison series, and acoustic/water notes |
| Body text | #1C2229 | Deep basalt ink for primary monograph copy |
| Secondary text | #4F565E | Weathered limestone charcoal for captions, metadata, and credit lines (WCAG AA >= 6.0:1 on ivory) |
| Divider | #CFC6B8 | Fine architectural hairline rules |

## IV. Typography System

- **Title stack**: Cambria, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 24 |
| Annotation | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/building-church | 圣殿主体与立面建筑 |
| tabler-outline/building-arch | 拱券、穹顶与石构跨度 |
| tabler-outline/compass | 几何测绘与方位坐标 |
| tabler-outline/geometry | 直纹曲面与参数化数学 |
| tabler-outline/ruler-2 | 高程标尺与空间模数 |
| tabler-outline/sun-high | 清晨朝阳与顶层天光 |
| tabler-outline/sun-low | 日落暮色与受难西向暖光 |
| tabler-outline/music | 管风琴声学与合唱音乐会 |
| tabler-outline/star | 圣母塔十二角星与主塔高潮 |
| tabler-outline/mountain | 蒙特惠奇山自然高程标杆 |
| tabler-outline/crane | 高空预应力石材吊装施工 |
| tabler-outline/cpu | CAD 参数化复原与 CNC 铣石 |
| tabler-outline/coin-euro | 门票自筹预算与市政许可经费 |
| tabler-outline/calendar | 百年编年与官方四幕庆典 |
| tabler-outline/train | AVE 高铁隧道紧邻减振保护 |
| tabler-outline/users | 礼拜容量、访客与社区协商 |
| tabler-outline/award | 世界文化遗产与世界最高纪录 |
| tabler-outline/quote | 建筑大师名言与百年题词 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 06 | table | table/comparison_matrix | 三座立面五维度对照表（诞辰 / 受难 / 荣耀） |
| Slide 07 | chart | chart/column_chart | 18 座象征尖塔分级高度与标杆对照（单位：m） |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| exterior_basilica.jpg | 圣家族大教堂夜景外观全景（Maksim Sokolov / Wikimedia / CC BY-SA 4.0） | adaptive | user | Existing |
| hanging_chain_model.jpg | 高迪悬链负重模型镜面成像（Sagrada Família oficial / Wikimedia / CC BY-SA 3.0） | adaptive | user | Existing |
| interior_forest_vaults.jpg | 中殿石构森林分叉石柱与双曲面采光拱顶（SBA73 / Wikimedia / CC BY-SA 2.0） | adaptive | user | Existing |
| stained_glass_light.jpg | 维拉-格劳抽象彩绘玻璃冷暖光影（Pierre Selim Huard / Wikimedia / CC BY 3.0） | adaptive | user | Existing |
| nativity_facade.jpg | 东·诞辰立面自然主义石雕细节（Richard Mortel / Wikimedia / CC BY 2.0） | adaptive | user | Existing |
| passion_facade.jpg | 西·受难立面苏比拉克斯棱角雕塑与骨柱（Joseolgon / Wikimedia / CC BY-SA 4.0） | adaptive | user | Existing |
| tower_spires_detail.jpg | 圣母玛利亚塔 7m 十二角晶星与双曲碎瓷顶冠（Canaan / Wikimedia / CC BY-SA 4.0） | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 封面与百年编年

#### Slide 01 - 圣家族大教堂 1882–2026
- **Audience move**: 建立加泰罗尼亚建筑专刊的庄重史诗基调，第一时间定格 2026 年高迪逝世百年与 172.5 米主塔封顶的历史坐标
- **Relationships**: order (1882.03.19 奠基 -> 1926.06.10 高迪逝世 -> 2026.02.20 主塔封顶)
- **Rhythm**: anchor
- **Cover impact**: 深玄武岩夜幕与圣家堂夜景尖塔并置，以 172.5 米世界第一教堂封顶与 144 年五代接力开篇
- **Title**: 圣家族大教堂 1882–2026
- **Core message**: 历经 144 年五代接力，2026 年高迪百年之际以 172.5 米耶稣基督主塔封顶世界最高教堂
- **Content**: 眉标 `ARCHITECTURAL MONOGRAPH · 巴塞罗那建筑专刊` 与坐标 `41°24′13″N 2°10′28″E · 世界文化遗产与宗座圣殿`；副标「高迪百年与 172.5 米主塔的石构奇迹 — 历经 144 年五代接力，以自然几何登顶世界最高教堂」；关键时间刻度（1882.03.19 奠基 / 1926.06.10 高迪逝世 / 2026.02.20 主塔封顶）与核心量级（144 年工期 / 18 座象征尖塔 / 172.5 m 世界第一）；文献来源 Wikipedia《Sagrada Família》· `sagradafamilia2026.org`；规范摄影署名
- **Images (binding)**: `exterior_basilica.jpg`

#### Slide 02 - 144 年接力：从奠基到 172.5 m 封顶
- **Audience move**: 沿着六大关键转折点看清 144 年如何从传统新哥特转向高迪自然几何，并历经战火重建迈向 2026 百年封顶
- **Relationships**: order (1882 奠基 -> 1883-84 高迪接任重构 -> 1925-26 首塔落成与逝世 -> 1936-40 内战焚毁与复原 -> 2010 祝圣圣殿 -> 2025-26 超越乌尔姆与百年祝圣)
- **Rhythm**: dense
- **Title**: 144 年接力：从奠基到 172.5 m 封顶
- **Core message**: 从 1882 奠基到 2026 百年祝圣，五代建筑师跨越内战焚毁，完成人类历时最长的自筹石构圣殿接力
- **Content**: 顶部核心标尺 `1882` 奠基 · `1926 → 2026` 高迪百年 · `172.5 m` 封顶；六大编年节点（1882.03.19 博卡贝拉倡议与维拉尔地下圣坛；1883–1884 31 岁高迪倾注 43 年重构蓝图；1925–1926 圣巴拿巴塔落成及逝世时完工不足 25%；1936–1940 内战焚毁后凭石膏残块与照片重启；2010.11.07 拱顶合龙、1,492 管风琴与教宗本笃十六世祝圣；2025–2026 2025.10 达 162.91 m 超越乌尔姆、2026.02.20 172.5 m 封顶、2026.06.10 教宗良十四世主持百年祝圣）；底部三大规模底座：`90 m × 60 m`（拉丁十字五廊平面 · 中殿净宽 45 m）、`9,000 人`（礼拜容量 · 2005 世界遗产）、`500 万 / 年`（2025 访客 · 门票与私募自筹）

### Part 2: 自然几何与空间光影

#### Slide 03 - 反重力悬链线：让石头摆脱飞扶壁的重力算法
- **Audience move**: 通过哥特飞扶壁与高迪倒置悬链实验的直接对比，领悟「以物理重力反求纯受压结构」的参数化思维
- **Relationships**: contrast (传统哥特外挂飞扶壁 vs 高迪倒置悬链零飞扶壁); order (倒挂纯受拉求解 -> 180° 镜像纯受压)
- **Rhythm**: dense
- **Title**: 反重力悬链线：让石头摆脱飞扶壁的重力算法
- **Core message**: 将绳链与铅袋纯受拉曲线倒置 180° 转化为纯受压斜柱与拱券，使石头摆脱「建筑拐杖」飞扶壁
- **Content**: 传统哥特式外推力依赖飞扶壁（高迪称为「建筑拐杖」）对比高迪科洛尼亚·古埃尔 1:10 倒置悬链体系（绳链铅袋纯受拉自动求解 -> 180° 镜像为纯受压斜柱，重力线与柱轴重合、零飞扶壁，牵一袋即重算整网的物理参数化计算）；配圣家堂博物馆悬链负重模型镜面摄影并附示意图；三大直纹曲面（双曲面、抛物面、螺旋面）均可直线扫掠生成，既利石匠放样采光声学，也是当代 CNC 重建的数学密码
- **Images (binding)**: `hanging_chain_model.jpg`

#### Slide 04 - 石构森林：从方形基座生长为 75 米穹顶
- **Audience move**: 仰视分叉石柱与双曲面天光拱顶，同步解码 7.5 m 模数柱网、四级递升标高与螺旋石柱截面演化
- **Relationships**: order (拱顶四级递升 30m -> 45m -> 60m -> 75m; 螺旋柱截面演化 4 边 -> 8 边 -> 16 边 -> 圆形分枝)
- **Rhythm**: dense
- **Title**: 石构森林：从方形基座生长为 75 米穹顶
- **Core message**: 7.5 m 模数拉丁十字平面之上，正反双旋石柱分枝托起 30–75 m 四级递升双曲面穹顶与立体声光空间
- **Content**: 仰拍中殿交叉口分叉石柱与四福音圆徽摄影；7.5 m 模数拉丁十字五廊平面（主殿五廊与三廊耳堂相交、后殿马蹄形柱列、四根中央斑岩柱承托交叉口）；四级递升拱顶标高（侧廊 30 m / 98 ft -> 中殿主拱 45 m、2000 完工 -> 交叉口 60 m -> 后殿主穹顶 75 m）；双旋螺旋柱截面演化（4 边基座 -> 8 边形 -> 16 边形 -> 圆形分枝）；声学与光轴（2010 装 1,492 音管管风琴，全殿联动将达 8,000 管；光轴贯通东晨光与西暮光）
- **Images (binding)**: `interior_forest_vaults.jpg`

#### Slide 05 - 以光为材：从晨蓝到暮红的昼夜剧场
- **Audience move**: 切换至深色光影剧场节奏，沉浸感受彩绘玻璃如何随巴塞罗那日照流转改写整座石构森林的色温
- **Relationships**: contrast (东侧清晨钴蓝翠绿 vs 顶层无色自然天光 vs 西侧日落炽红琥珀)
- **Rhythm**: breathing
- **Title**: 以光为材：从晨蓝到暮红的昼夜剧场
- **Core message**: 维拉-格劳自 1999 年依高迪构想织就冷暖三重光谱，让每日移动的地中海阳光成为圣殿真正的建筑材料
- **Content**: 暗色全幅展陈与彩绘玻璃实拍主视觉；加泰罗尼亚大师胡安·维拉-格劳（Joan Vila-Grau）自 1999 年起创作抽象彩窗；三重昼夜光谱：东侧诞辰立面清晨朝阳（钴蓝与翠绿冷调静谧冥想）、顶层高窗与拱顶天眼（无色透明漫射日光直达 45–75 m 拱顶，呈现石雕树冠肌理）、西侧受难立面日落暮色（炽红与琥珀暖光烘托牺牲与重生张力）
- **Images (binding)**: `stained_glass_light.jpg`

### Part 3: 立面神学、尖塔高程与现代工程

#### Slide 06 - 三立面神学对话：诞辰、受难与荣耀
- **Audience move**: 将东西两座已落成立面摄影与未来荣耀正门摘要并置，再用清晰五维度原生表格一次性完成神学、时代与雕塑语汇对照
- **Relationships**: contrast (诞辰自然主义清晨 vs 受难棱角苦痛日落 vs 荣耀正午未来主入口)
- **Rhythm**: dense
- **Title**: 三立面神学对话：诞辰、受难与荣耀
- **Core message**: 三座立面跨度超百年的雕塑语汇，以朝阳、落日与正午日照共同谱写基督生平的立体石雕史诗
- **Content**: 顶部并置东·诞辰立面（1893–1936）与西·受难立面（1954–1987）实拍照片及南·荣耀立面青铜正门摘要（2002 动工、2008 装苏比拉克斯 50 种语言《主祷文》青铜大门、门把嵌「A·G」）；下方五维度原生可编辑对照表覆盖方位与日照、建造年代、雕塑与风格、标志建筑符号、遗产与现况（含 2005 UNESCO、6 根筋骨斜柱/18 骨柱/33 幻方、跨街 57 m 大台阶协商中）
- **Images (binding)**: `nativity_facade.jpg`, `passion_facade.jpg`
- **Native-ready**: `facades-comparison-table=yes`

#### Slide 07 - 18 座象征尖塔高程标尺：172.5 米与自然山峰的约定
- **Audience move**: 以精确数值柱状图直观锚定 172.5 m 主塔超越乌尔姆（161.5 m）却止步于蒙特惠奇山（177.7 m）的空间尺度与谦卑哲学
- **Relationships**: order (107m 诞辰使徒 -> 112m 受难使徒 -> 120m 荣耀使徒* -> 135m 四福音塔 -> 138m 圣母塔 -> 161.5m 乌尔姆* -> 172.5m 耶稣主塔 -> 177.7m 蒙特惠奇山)
- **Rhythm**: dense
- **Title**: 18 座象征尖塔高程标尺：172.5 米与自然山峰的约定
- **Core message**: 2026 年 172.5 m 耶稣主塔超出乌尔姆 11.0 m 登顶世界最高教堂，却谨守高迪定格于蒙特惠奇山下的谦卑尺度
- **Content**: 原生可编辑柱状图展示 8 级高程标尺（单位 `m`：107 / 112 / 120 / 135 / 138 / 161.5 乌尔姆* / 172.5 耶稣主塔高亮 / 177.7 蒙特惠奇山）；右侧塔群现状（2026 已建 14 / 18 座：12 使徒塔已建 8 座、4 福音书塔 135 m 狮牛鹰人像、圣母玛利亚塔 138 m 7 m 晶星、耶稣主塔 172.5 m 四臂玻璃十字架与内部预计 2028 完工）及「蒙特惠奇山的谦卑约定」（海拔 177.72 m，「人之造物不应超越上帝之造物」）
- **Native-ready**: `spires-elevation-chart=yes`

#### Slide 08 - 现代石构工程：2026 百年加冕的技术飞跃
- **Audience move**: 透过圣母塔 7 米晶星与双曲碎瓷顶冠的竖幅特写，揭秘总建筑师法乌利如何用预应力石材与 CNC 兑现高迪百年图纸
- **Relationships**: order (直纹曲面参数化建模 -> 场外 CNC + 预应力预装 -> 高空吊装 · 172.5 m 封顶)
- **Rhythm**: dense
- **Title**: 现代石构工程：2026 百年加冕的技术飞跃
- **Core message**: 后张拉预应力石材板、CAD/CNC 数控铣石与跨海砂岩供应链，将原本需数世纪的石工化为 2026 百年封顶现实
- **Content**: 左侧完整竖幅特写 `tower_spires_detail.jpg`（圣母玛利亚塔 138 m、7 m 十二角晶星与双曲碎瓷顶冠）；顶部封顶里程碑（172.5 m 耶稣主塔 2026.02.20 外部玻璃陶瓷十字架封顶 · 2026.06.10 教宗良十四世祝圣 · 内部 2028）；总建筑师 Jordi Faulí（2012 至今）三大工程飞跃：后张拉预应力石材板工场预装张拉吊装、1980s 起 CAD 参数化与法乌利/马克·伯里金刚石 CNC 数控铣石、2018 年起英国 Withnell 砂岩溯源与 €2,500 万年度门票自筹预算；底部三步现代施工链路
- **Images (binding)**: `tower_spires_detail.jpg`

### Part 4: 百年庆典、城市博弈与终章

#### Slide 09 - 百年庆典与城市博弈：圣殿融入当代巴塞罗那
- **Audience move**: 左看百年四幕官方庆典的情感高潮，右看圣殿与当代大都市在许可、高铁与住房之间的现实协商
- **Relationships**: order (MOMENTUM 1 -> MOMENTUM 2 -> MOMENTUM 3 核心高潮 -> MOMENTUM 4); contrast (百年文化盛典 vs 当代城市治理张力)
- **Rhythm**: dense
- **Title**: 百年庆典与城市博弈：圣殿融入当代巴塞罗那
- **Core message**: 在 2025–2026 四幕百年盛典之外，圣家堂以许可补偿、隧道减振与大台阶协商回应当代巴塞罗那的城市现实
- **Content**: 左侧 `Any Gaudí · sagradafamilia2026.org` 四幕庆典：M1 2025.10–12 圣巴拿巴塔竣工百年（11.30 致敬与钟楼模型特展）；M2 2026.01–04 整座城市的集体劳作（03.19 奠基 144 周年弥撒、合唱与影像展）；M3 2026.05–07 核心高潮耶稣主塔照亮天际（06.10 逝世百年教宗良十四世大弥撒与主塔祝圣）；M4 2026.09–12 独创性即回归本源（「共享之梦的力量」展览、ONCE 触觉模型、12.23 蒙特塞拉特童声闭幕）；右侧三项城市张力：`€3,600 万` 补办 136 年许可（2018 协议、2019.06.07 获证升级地铁接驳）、`4 米` AVE 高铁隧道紧邻穿过（2013 通车、双层弹性减振道床）、`3,000 户` 荣耀 57 m 跨街大台阶（依 1976 总规恐涉两街区搬迁，住房压力下协商中）

#### Slide 10 - 独创性，就是回归本源
- **Audience move**: 回归深玄武岩夜幕书脊，以高迪与沙利文双名言及三条永恒设计启示为整册建筑专刊收束余韵
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 独创性，就是回归本源
- **Core message**: 向自然求取结构算法、以开放几何跨越世纪、在永恒纪念与活态城市间共生，成就永不止步的石构传奇
- **Content**: 主标「独创性，就是回归本源」与加泰罗尼亚语副铭 `L'ORIGINALITAT ÉS TORNAR A L'ORIGEN`（圣家堂 2026 百年终章题词）；双名言：「我的委托人并不着急。」（安东尼·高迪）与「它是凝固在石头中的精神！」（路易斯·沙利文）；三条永恒启示（向自然求取结构算法 / 以开放几何跨越世纪 / 在永恒纪念与活态城市间共生）；权威文献来源 Wikipedia《Sagrada Família》· `sagradafamilia2026.org` 与摄影署名
- **Images (binding)**: `exterior_basilica.jpg`

## Forbidden

- No AI-generated or newly fetched images (user)
- No high-risk missing-glyph symbols such as ↗ ↙ ▸ ➔ (user)
