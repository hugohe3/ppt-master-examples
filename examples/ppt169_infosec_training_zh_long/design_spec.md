<!-- ppt-master-schema: design-spec/v1 -->
# 信息安全意识培训（2026 版 · 新员工必修） - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 11_rebuild_infosec_training_zh_long_20261225 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 28 |
| Primary Language | zh-CN |
| Target Audience | 中国大陆企业新入职员工（非安全专业岗位），入职必修培训与日常合规速查 |
| Communication Intent | 系统讲授 2026 年现行信息安全法规红线、社工钓鱼与内鬼威胁、日常办公安全规范及法定应急上报路径，促使员工守住底线并在突发事件时第一时间规范处置 |
| Desired Audience Outcome | 理解个人日常行为即企业风险敞口，记住 2025 修正《网络安全法》现行条号与履职入罪门槛减半规则，掌握口令/MFA/数据分级/钓鱼核验与 4 小时内报动作，并通过随堂测验 |
| Core Message / Ask / Action | 个人行为即企业风险敞口；守住法律与数据红线，发现异常立即断网留证并上报——及时上报是免责条款，不是追责起点 |
| Delivery Context | 企业新员工入职必修线下/线上主讲课件，课后作为纯矢量印刷档案风格合规手册供自助查阅与考核复盘 |
| Artifact Afterlife | 新员工入职合规存档课件、季度复训教材与案头行为准则速查卡 |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user explicit |
| Custom Animations | enabled — user explicit |
| Narration Audio | disabled — default |
| Required Coverage | 2025年修正《网络安全法》条号整体后移及2026.01.01修改决定生效区分；《数据安全法》《个人信息保护法》《网络数据安全管理条例》与等保2.0现行义务；履职侵犯公民个人信息入罪门槛减半；IBM/Verizon 2026 全球量化态势、CNCERT 2026 银狐钓鱼与公安净网及国际社工案例；NIST SP 800-63B-4 口令与抗钓鱼 MFA、数据分级、可移动介质与 AI 工具红线；2025.11施行《国家网络安全事件报告管理办法》1/2/4小时时限、六类官方渠道与第十一条免责条款；4题情景随堂测验与十条行为准则 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: editorial, data-journalism
- **Visual Style Behavior**: Print-archive editorial training courseware built on warm paper ground, deep ink-slate chapter transitions with oversized numerals, seal-red legal and risk accents, pine-teal compliance cues, hairline column dividers, and aligned running headers, vertical archival progress rail, and human-readable source footers across all 28 slides. Information hierarchy leans on crisp serif-sans contrast, high-precision native charts and tables, and disciplined structured vector diagrams without bitmap imagery.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F5F0 | Warm archival paper primary canvas |
| Secondary background | #ECE8DF | Secondary archival card, table header and band tint |
| Primary | #1F2A37 | Deep ink-slate structural frames, headings, and chapter divider ground |
| Accent | #B83B2A | Seal-red legal warning, critical thresholds, and active chapter marker |
| Secondary accent | #2E6B62 | Archival pine-teal compliance guidance and positive action reinforcement |
| Body text | #1F2933 | High-contrast primary copy on light ground |
| Secondary text | #5A6572 | Kickers, annotations, captions, running header and footer citations |
| Divider | #D8D3C8 | Hairlines, column rules, and archival rail ticks |

## IV. Typography System

- **Title stack**: Times New Roman, SimSun
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 32 |
| Subtitle | 22 |
| Annotation | 14 |
| Chapter | 48 |
| Display | 188 |

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled

| Icon Path | Meaning |
| --- | --- |
| chunk-filled/shield | 信息安全防护与合规护盾 |
| chunk-filled/shield-check | 合规达标与安全核验通过 |
| chunk-filled/lock-closed | 加密存储、访问控制与离开锁屏 |
| chunk-filled/key | 身份认证、长口令与抗钓鱼 MFA |
| chunk-filled/triangle-exclamation | 高危风险告警与红线提醒 |
| chunk-filled/ban | 禁止行为与违规红线 |
| chunk-filled/book | 法律法规与现行条文 |
| chunk-filled/hammer | 执法处罚、禁业限制与刑事责任 |
| chunk-filled/envelope | 邮件钓鱼与合规告知通知 |
| chunk-filled/phone | 语音钓鱼、热线电话与独立回拨 |
| chunk-filled/mobile | 移动终端、短信社工与 SIM 卡交换 |
| chunk-filled/laptop | 办公主机、内网终端与补丁更新 |
| chunk-filled/floppy-disk | 可移动介质、U 盘与外设风险 |
| chunk-filled/database | 核心数据资产与个人信息库 |
| chunk-filled/user | 员工个体责任与最小权限 |
| chunk-filled/users | 组织协同与内部人员安全管理 |
| chunk-filled/clock | 法定报告时限、日志留存与滞后周期 |
| chunk-filled/clipboard | 核验清单、随堂测验与行为准则 |
| chunk-filled/magnifying-glass | 域名排查、审计留痕与溯源分析 |
| chunk-filled/globe | 外部网络、搜索引擎 SEO 与公网风险 |
| chunk-filled/bug | 系统漏洞、木马程序与恶意软件 |
| chunk-filled/bell | 安全事件预警与应急响应 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | chart | chart/donut_chart | IBM 2026 全球数据泄露根因构成（恶意攻击 55%、人为失误 23%、IT 故障 22%） |
| Slide 05 | chart | chart/horizontal_bar_chart | Verizon 2026 DBIR 初始入侵途径分布（漏洞利用 31%、钓鱼 16%、凭据滥用 13%、托词欺骗 6%） |
| Slide 06 | chart | chart/line_chart | IBM 2024–2026 全球平均单次数据泄露成本三年走势（488 / 444 / 499 万美元） |
| Slide 09 | table | table/comparison_matrix | 《网络安全法》2016 旧条号与 2025 修正现行条号核心对照表 |
| Slide 10 | table | table/record_table | 四部核心信息安全法规与等保 2.0 员工落地矩阵 |
| Slide 11 | chart | chart/column_chart | 现行法规直接责任人员个人法定罚款上限阶梯（万元） |
| Slide 14 | chart | chart/pie_chart | CNCERT 2026 银狐木马 439 个钓鱼域名后缀分布（hl.cn 42.6%、com.cn 30.8%、其他 26.6%） |
| Slide 19 | table | table/comparison_matrix | NIST SP 800-63B-4（2025.07）口令新旧规范对照矩阵 |
| Slide 21 | table | table/record_table | 企业办公四级数据分类与全生命周期操作规范表 |
| Slide 24 | table | table/record_table | 《国家网络安全事件报告管理办法》法定上报时限与对象矩阵 |

## IX. Content Outline

### 开篇：档案封面与课程导航

#### Slide 01 - 信息安全意识培训（2026 版 · 新员工必修）

- **Audience move**: 建立入职必修合规严肃基调，立即感知「个人行为即企业风险敞口」的核心命题
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 以印刷档案封面质感配合深墨青主碑版、印章红「2026 新修法实施版」标印与「62% 数据泄露涉及人为因素」核心警示句，开篇立住 2026 版时效与个人关联
- **Title**: 信息安全意识培训（2026 版）
- **Core message**: 个人行为即企业风险敞口——2026 新修法实施元年，每一位新员工都是第一道防线
- **Content**: 副标题「新员工入职必修档案课件（全 28 页）」；依据 2025 年修正《网络安全法》（修改决定自 2026 年 1 月 1 日起施行）、《数据安全法》《个人信息保护法》《网络数据安全管理条例》及 2025 年 11 月施行《国家网络安全事件报告管理办法》编写；核心引语：Verizon 2026 DBIR 显示 62% 的数据泄露涉及人为因素（Fact IDs: F001, F003, F021, F027, F035, F055, F076）

#### Slide 02 - 课程导航与培训法定依据

- **Audience move**: 掌握全卷五章一测验的知识地图，并理解「这门必修课本身由三法一条例明确规定」
- **Relationships**: order: 风险态势 -> 法律红线 -> 威胁识别 -> 日常规范 -> 应急上报 -> 随堂测验
- **Rhythm**: anchor
- **Title**: 课程总览与法定培训依据
- **Core message**: 全卷五章 28 页层层推进，从认知风险、明晰法责到日常操作与合规上报形成闭环
- **Hyperlinks**: 第一章卡片 -> #slide-3; 第二章卡片 -> #slide-8; 第三章卡片 -> #slide-13; 第四章卡片 -> #slide-18; 第五章卡片 -> #slide-23; 随堂测验与行为准则卡片 -> #slide-26
- **Content**: 五大章节与精确起始页码：01 风险态势与个人防线（P03–P07）、02 2026 法律红线与个人责任（P08–P12）、03 社工钓鱼与新型威胁识别（P13–P17）、04 日常办公安全操作规范（P18–P22）、05 安全事件应急与合规上报（P23–P25）、终章 随堂测验与十条准则（P26–P28）；右侧法定依据栏列明《网安法》第 22 条、《数安法》第 27 条、《个保法》第 51 条第（四）项及《网数条例》第 30 条对安全教育培训的法定要求（Fact IDs: F019, F022, F030, F038）

### 第一章：风险态势与个人防线

#### Slide 03 - 第一章：风险态势与个人防线

- **Audience move**: 切入第一章深色扉页，明确本章将用 2026 年全球实证与国内通报回答「为什么安全与每个新人有关」
- **Relationships**: membership: 第一章包含泄露根因、初始入侵、泄露成本、本土监管常态化 4 个递进单元
- **Rhythm**: anchor
- **Title**: 风险态势与个人防线
- **Core message**: 从全球数据泄露到本土监管通报，员工日常操作是攻击者最青睐的突破口
- **Content**: 章节序号 01；下设 4 节索引：P04 泄露根因与人为因素、P05 初始入侵途径与补丁缺口、P06 三年泄露成本与社工代价、P07 本土监管执法常态化

#### Slide 04 - 全球泄露根因：62% 的数据泄露与人有关

- **Audience move**: 通过权威统计破除「安全只是 IT 部门的事」的误区，看到人为因素与个人数据被窃规模
- **Relationships**: membership: 数据泄露三大根因构成（恶意攻击、人为失误、IT 故障）
- **Rhythm**: dense
- **Title**: 绝大多数安全事件都绕不开「人」
- **Core message**: 全球 62% 的数据泄露涉及人为因素，客户与员工个人身份信息是黑产首要目标
- **Native-ready**: p04-breach-causes=yes
- **Motion suggestion**: Morph from Slide 03（章节标识 01、印章红顶条与左侧档案轨连贯过渡）
- **Content**: 左侧原生环形图展示 IBM《2026 数据泄露成本报告》（602 家组织、17 行业、16 国家地区）泄露根因：恶意或犯罪攻击 55%（同比升近 8%）、人为失误 23%、IT 故障 22%；右侧关键数字：Verizon 2026 DBIR（>31,000 事件、>22,000 确认泄露）人为因素由 60% 升至 62%；被窃最多数据类型为客户 PII 占 52%（每条平均 192 美元），员工 PII 亦在 35% 的攻击中被窃（Fact IDs: F054, F055, F061, F064, F066）

#### Slide 05 - 初始入侵途径与技术补丁滞后缺口

- **Audience move**: 认清攻击者进入企业内网的四条主要入口，以及为何不能把安全全部押注于自动补丁
- **Relationships**: contrast: 四大初始入侵途径占比排行与漏洞修复滞后/勒索抬头对照
- **Rhythm**: dense
- **Title**: 攻击如何进入内网：四大初始入口与补丁缺口
- **Core message**: 漏洞利用、钓鱼与凭据滥用占据前三位；当关键补丁平均滞后 43 天时，人的警觉是最后缓冲
- **Native-ready**: p05-initial-vectors=yes
- **Content**: 左侧原生水平条形图展示 Verizon 2026 DBIR 初始入侵途径分布：漏洞利用 31%（升至首位）、钓鱼 16%（与上版持平）、凭据滥用 13%、托词欺骗 6%；右侧两组实证指标：勒索软件占全部泄露由 44% 升至 48%（69% 受害者未付赎金，支付中位数由 15 万美元降至 139,875 美元）；CISA KEV 关键漏洞完全修复率由 38% 跌至 26%，中位完全修复耗时由 32 天拉长至 43 天（Fact IDs: F056, F057, F058, F060）

#### Slide 06 - 泄露成本创历史新高：社工与语音钓鱼代价最贵

- **Audience move**: 量化单次数据泄露的财务冲击，理解为何语音/短信社工比传统邮件更具破坏力
- **Relationships**: order: 2024 -> 2025 -> 2026 全球平均成本趋势，对照三大社工/账号途径高额损失
- **Rhythm**: dense
- **Title**: 单次泄露均价 499 万美元，语音短信社工最昂贵
- **Core message**: 2026 年全球平均单次泄露成本反弹至历史新高 499 万美元，其中语音/短信钓鱼单次损失高达 529 万美元
- **Native-ready**: p06-cost-by-vector=yes
- **Content**: 左侧原生折线图呈现 IBM 三年全球平均单次泄露成本：2024 年 488 万美元 → 2025 年 444 万美元（-9%）→ 2026 年 499 万美元（+12%，历史新高）；右侧按初始途径单次成本对比卡：语音/短信钓鱼 529 万美元（17% 攻击）、冒充服务台等社工 523 万美元（13% 攻击）、有效账户滥用 507 万美元；底部警示：钓鱼连续 4 年为头号入口（IBM），移动端语音/短信上钩率中位数比邮件高 40%（DBIR）（Fact IDs: F059, F062, F063）

#### Slide 07 - 本土监管常态化：从顶格双罚到日常巡检通报

- **Audience move**: 用中国大陆真实执法与常态化通报数据打消「小事没人查、只罚大公司」的侥幸心理
- **Relationships**: contrast: 顶格行政双罚标杆 vs 四部门/工信部/公安常态化高频执法治理
- **Rhythm**: breathing
- **Title**: 国内监管常态化：罚企业、罚个人，也不只抓大案
- **Core message**: 顶格处罚同时问责企业与高管，而日常 App/SDK 通报与公安「净网」已覆盖数千家机构
- **Content**: 左侧顶格双罚档案：2022.07 国家网信办罚滴滴 80.26 亿元，并对董事长兼 CEO、总裁各罚 100 万元；2023.09 国家网信办罚知网（CNKI）5000 万元（14 款 App 违规收集与未提供注销）；右侧常态化治理数字：2024 年全国公安「净网」侦破侵犯公民个人信息案 7000 余起；2025.05 中央网信办等四部门通报 15 款 App 与 16 款 SDK；2025.08 工信部第 49 批通报 23 款；2021–2025.03 网安协会受理举报 9.6 万条、推动 3500 余家整改（Fact IDs: F041, F042, F043, F047, F048, F053）

### 第二章：2026 法律红线与个人责任

#### Slide 08 - 第二章：2026 法律红线与个人责任

- **Audience move**: 切换至第二章深色扉页，聚焦 2026 年最新生效法律条款，建立「法条落到个人、处罚到人且可禁业入刑」的严肃认知
- **Relationships**: membership: 第二章覆盖网安法修法对照、四法框架、罚款禁业阶梯、刑法入罪减半 4 节
- **Rhythm**: anchor
- **Title**: 2026 法律红线与个人责任
- **Core message**: 《网络安全法》首次修正自 2026 年 1 月 1 日起施行，条号全面更新、罚则显著加重、员工入罪门槛减半
- **Content**: 章节序号 02；下设 4 节索引：P09 2025 修正《网络安全法》条号对照、P10 四法一体与员工日常红线、P11 钱罚到人与禁业红线、P12 刑法入罪门槛履职减半

#### Slide 09 - 2026 版必知：《网络安全法》首次修正与条号变动

- **Audience move**: 立即纠正网上过时旧课件中的 2016 版旧条号与施行日期误写，建立 2026 版权威准确度
- **Relationships**: contrast: 2016 年版旧条号 vs 2025 年修正现行条号映射
- **Rhythm**: dense
- **Title**: 《网络安全法》首次修正：条号整体后移，旧课件已过期
- **Core message**: 2025 年 10 月 28 日首次修正并自 2026 年 1 月 1 日起施行修改决定，全文增至 81 条，第 12 条后条号全面更新
- **Native-ready**: p09-csl-mapping=yes
- **Motion suggestion**: Morph from Slide 08（章节标识 02、印章红顶条与左侧档案轨连贯过渡）
- **Content**: 顶部严谨口径提示：第八十一条仍载明原法自 2017 年 6 月 1 日起施行，2026 年 1 月 1 日为修改决定生效日；本次净增 2 条（含新增第 20 条人工智能安全监管与第 61 条第三款加重罚则）；主体原生对照表列出 8 项核心条号变迁：用户行为红线（12→13）、等保与日志留存六个月（21→23）、应急报告（25→27）、禁止危害活动（27→29）、个人信息保护（41–43→43–45）、等保罚则（59→61）、危害活动罚则（63→66）、侵害个人信息罚则（64→71，改为转致个保法）（Fact IDs: F001, F002, F003, F004, F005, F007, F008, F009, F010, F011, F014, F015, F016, F018, F020）

#### Slide 10 - 四法一体合规底座与员工日常红线

- **Audience move**: 将《网安法》《数安法》《个保法》《网数条例》与等保 2.0 翻译成四条能直接指导日常工位行为的清晰规则
- **Relationships**: membership: 四部核心法律行政法规与等保 2.0 对应员工义务清单
- **Rhythm**: dense
- **Title**: 四法一体：落到工位日常的法定行为红线
- **Core message**: 用公司网络做的每一件事都有法可依且日志留存不少于六个月，帮人跑脚本、私查导出数据皆触红线
- **Native-ready**: p10-law-matrix=yes
- **Content**: 主体原生记录表对照四部核心法规及等保 2.0（GB/T 22239-2019 现行，安全技术+安全管理两大部分，不列未核实子条款号）：《网络安全法》（2025 修正，2026.01.01 生效）第 13/23/29/46/48 条、《数据安全法》（2021.09.01 施行）第 3/27/29/32 条、《个人信息保护法》（2021.11.01 施行）第 5–7/10/51/57 条、《网络数据安全管理条例》（国务院令第 790 号，2025.01.01 施行）第 10/11/30 条；底部 3 句员工红线口诀：操作日志留存不少于六个月；帮朋友跑脚本或供工具同样违法；严禁窃取、非法买卖或越权提供数据（Fact IDs: F004, F005, F006, F008, F012, F013, F021, F022, F023, F025, F027, F028, F029, F030, F034, F035, F036, F037, F038）

#### Slide 11 - 钱罚到人、终身禁业：2026 加重罚则与职业禁令

- **Audience move**: 看清违法不再只是「公司交罚款」，个人最高可罚 100 万元并面临 5 年至终身禁业
- **Relationships**: contrast: 四个法定违规层级下直接责任人罚款上限对比与企业顶格阶梯/禁业后果
- **Rhythm**: dense
- **Title**: 钱罚到人，更能断送整条职业路径
- **Core message**: 2025 修法新增最高 1000 万企业罚则与 100 万个人罚则，治安或刑事处罚更直接触发 5 年至终身禁业
- **Native-ready**: p11-fine-ladder=yes
- **Content**: 左侧原生柱状图展示个人直接责任罚款上限阶梯（万元）：网安法第 61 条一般拒不改正 / 数安法第 45 条一般 / 个保法第 66 条一般（10 万元）、网安法第 61 条第三款严重后果 / 数安法第 45 条严重（20 万元）、网安法第 66 条一般危害活动（50 万元，并处 5 日以下拘留）、网安法第 61 条第三款特别严重 / 第 66 条较重 / 个保法第 66 条情节严重（100 万元）；右侧企业顶格阶梯（5 万 → 50 万 → 200 万 → 1000 万 → 个保法 5000 万或年营业额 5%）与双禁业牌：网安法第 66 条第三款（治安处罚 5 年禁业、刑事处罚终身禁业关键岗位）；个保法第 66 条（可禁任相关企业董监高及个保负责人）（Fact IDs: F014, F015, F016, F017, F026, F032, F033）

#### Slide 12 - 刑事红线：同样一份名单，在职员工入罪门槛减半

- **Audience move**: 牢记全卷最具警示力的单条刑事规则——利用职务便利泄密，入罪条数直接砍半
- **Relationships**: contrast: 一般主体 vs 在职员工履职/服务获取的四档「情节严重」入罪门槛对照
- **Rhythm**: breathing
- **Title**: 刑事红线：员工身份让入罪门槛直接减半
- **Core message**: 同样一份名单，你因为是员工，入罪门槛只要一半——泄露 25 条行踪或财产信息即涉刑罪
- **Content**: 依据《刑法》第二百五十三条之一及两高法释〔2017〕10 号司法解释（2017.06.01 施行），可视化双轨减半标尺呈现四类「情节严重」门槛对比：敏感核心类（行踪轨迹、通信内容、征信、财产）50 条 → 员工减半 **25 条**；重要类（住宿、通信记录、健康生理、交易）500 条 → 员工减半 **250 条**；其他公民个人信息 5000 条 → 员工减半 **2500 条**；违法所得 5000 元 → 员工减半 **2500 元**（不引用未核实的「情节特别严重」倍数条款）（Fact IDs: F039, F040）

### 第三章：社工钓鱼与新型威胁识别

#### Slide 13 - 第三章：社工钓鱼与新型威胁识别

- **Audience move**: 进入第三章深色扉页，从法律红线转向实战攻防——识别 2026 年最活跃的外部社工与内部渗透手法
- **Relationships**: membership: 第三章包含银狐钓鱼链、全渠道语音社工、本土内鬼案例、一线四维核验法 4 节
- **Rhythm**: anchor
- **Title**: 社工钓鱼与新型威胁识别
- **Core message**: 当钓鱼披上 AI 外衣、借搜索引擎投毒、改用语音轰炸甚至通过应聘潜入内网，仅凭「不点可疑邮件」已远远不够
- **Content**: 章节序号 03；下设 4 节索引：P14 CNCERT 2026 银狐钓鱼产业链、P15 语音社工与 MGM 复盘、P16 公安净网四大本土内鬼案例、P17 一线四维核验清单

#### Slide 14 - 2026 当期高发：CNCERT「银狐」木马钓鱼全链路

- **Audience move**: 认清中国大陆 2026 年当期最真实的威胁样本——搜索引擎里搜出来的「WPS/Chrome 官网」可能是 AI 批量生成的木马站
- **Relationships**: order: AI 批量建站 -> 仿冒办公软件 -> Bing SEO 投毒与 Refer 规避 -> 投放银狐远控木马
- **Rhythm**: dense
- **Title**: 2026 警钟：「银狐」木马如何借 AI 与搜索投毒渗透办公电脑
- **Core message**: 2026 年 2–5 月监测的 439 个钓鱼域名中 77.4% 仿冒 WPS/Chrome，且通过 SEO 投递与 Refer 检测逃避人工核验
- **Native-ready**: p14-silverfox-tld=yes
- **Motion suggestion**: Morph from Slide 13（章节标识 03、印章红顶条与左侧档案轨连贯过渡）
- **Content**: 左侧原生饼图展示 CNCERT 2026.05.22 风险提示分析的 439 个银狐钓鱼域名后缀集中度：hl.cn 占 42.6%、com.cn 占 30.8%、其他后缀 26.6%；右侧三步攻防链拆解：① AI 编码疑似批量生成（高度标准化前端结构与规整 HTML 注释，峰值 1 分钟注册 15 条 letsvpn 相关域名）；② 精准仿冒高频办公软件（wps + chrome 合计 340 个占 77.4%）；③ Bing SEO 投递 + 检测 Refer 头（直接输入域名访问会自动跳转规避分析，搜出来的下载站极易中招）（Fact IDs: F049, F050, F074）

#### Slide 15 - 全渠道社工实证：Scattered Spider / MGM 语音重置复盘

- **Audience move**: 警惕「电话+短信+推送轰炸」的组合社工攻击，理解为何 IT 服务台与普通员工都可能被一句话攻破
- **Relationships**: order: 冒充员工/服务台 -> 语音/短信钓鱼与 MFA 推送轰炸 -> 诱导重置密码与令牌 -> 攻入核心内网
- **Rhythm**: dense
- **Title**: 钓鱼不止在邮箱：冒充服务台的语音社工攻击链
- **Core message**: 攻击者无需一行恶意代码，仅凭冒充身份与语音社工说服服务台重置密码和 MFA，即可攻破大型企业
- **Content**: 依据 CISA·FBI 等七国机构联合预警 AA23-320A（2023.11 首发，2025.07 修订），以横向箭形攻击链复盘 Scattered Spider 攻破 MGM、凯撒等企业手法：收集公开资料 → 冒充员工或 IT 服务台发起语音钓鱼（Vishing）/短信钓鱼（Smishing）→ 配合 MFA 推送轰炸与 SIM 卡交换 → 说服服务台重置密码与 MFA 令牌；底部双数据锚定：移动端语音/短信社工上钩率中位数比邮件高 40%（Verizon 2026 DBIR）；语音/短信钓鱼单次平均成本达 529 万美元（IBM 2026）（Fact IDs: F051, F059, F063）

#### Slide 16 - 员工即入口：公安部「净网」通报的四大本土内鬼案例

- **Audience move**: 从四个真实的中国本土内部人员案件看到：威胁既可能「应聘进来」，也可能源自合法运维权限被滥用或失控
- **Relationships**: contrast: 四类内部风险形态（卧底入职、内外勾结、运维滥权、权限失管）并行对照
- **Rhythm**: dense
- **Title**: 攻击者有时不是「黑」进来的，而是「应聘」进来的
- **Core message**: 公安部「净网」与网安协会通报显示，应聘卧底、勾结员工、滥用运维便利与权限失控构成四大内部失陷路径
- **Content**: 四份真实本土案件档案卡：① 北京海淀·教培木马案：团伙制作木马并组织人员应聘入职目标教培机构，定向投放木马控机窃取客户信息（抓获 8 人）；② 甘肃张掖·快递内鬼案：外部团伙勾结快递员工窃卖订单信息（2024.03 抓获 18 人，涉案 300 余万元）；③ 四川凉山·在线学习运维案：彭某利用开发运维工作便利非法获取出售个人信息（全案抓获 45 人）；④ 某药房内部盗卖案（2023.11）：根源在于未严格限制与监控员工数据访问权限、缺乏全流程管理与审计（Fact IDs: F044, F045, F046, F052）

#### Slide 17 - 钓鱼与社工一线识别清单：四维核验法

- **Audience move**: 将前 3 页威胁案例浓缩为工位可直接照做的 4 条条件反射动作
- **Relationships**: membership: 核域名、核渠道、核身份、拒轰炸四维一线防线
- **Rhythm**: breathing
- **Title**: 一线防钓鱼四维核验：遇到异常先停十秒
- **Core message**: 核域名拼写、走内网软件库、独立回拨核验身份、坚决拒绝不明 MFA 推送——十秒核验挡住绝大多数社工入侵
- **Content**: 四维核验面板：① 核域名：警惕 zh/cn/apps/web/office 模板拼接、字母重复/缺字/错拼及陌生 hl.cn/com.cn 仿冒域名（CNCERT 2026）；② 核渠道：办公软件（WPS/Chrome/VPN）一律从公司内网软件库安装，不点搜索引擎推广及陌生下载站；③ 核身份：凡自称 IT/领导/财务要求重置密码、提供验证码或紧急操作，挂断后通过公司官方通讯录独立回拨；④ 拒轰炸：非本人发起的 MFA 登录请求立即拒绝并上报安全团队（Fact IDs: F050, F051, F059, F073, F074）

### 第四章：日常办公安全操作规范

#### Slide 18 - 第四章：日常办公安全操作规范

- **Audience move**: 进入第四章深色扉页，从「识别外部危险」转向「把每天用电脑、设密码、管数据、用 AI 的动作做规范」
- **Relationships**: membership: 第四章覆盖口令新规、抗钓鱼 MFA、数据分级权限、终端介质与 AI 边界 4 节
- **Rhythm**: anchor
- **Title**: 日常办公安全操作规范
- **Core message**: 淘汰过时的「90 天改密」习惯，用权威新标、抗钓鱼认证与最小权限管好每一份办公数据
- **Content**: 章节序号 04；下设 4 节索引：P19 NIST 2025 口令新规范、P20 抗钓鱼多因素认证升级、P21 数据分级与最小权限、P22 物理终端、可移动介质与办公 AI 红线

#### Slide 19 - 2026 口令新规：告别「90 天改密与复杂符号」

- **Audience move**: 用 2025 年 7 月发布的 NIST SP 800-63B-4 刷新认知，掌握「长度优先、禁用泄露库、不复用」的现代口令法
- **Relationships**: contrast: 过时传统口令习惯 vs NIST SP 800-63B-4（2025.07）现行权威要求
- **Rhythm**: dense
- **Title**: 口令新规：长度优先于复杂度，彻底告别定期强换
- **Core message**: NIST SP 800-63B-4 明确废除强制定期改密与字符混排规则，改以 ≥15 位长口令与泄露黑名单校验为核心
- **Native-ready**: p19-password-rules=yes
- **Motion suggestion**: Morph from Slide 18（章节标识 04、印章红顶条与左侧档案轨连贯过渡）
- **Content**: 主体原生对照表覆盖 5 个维度（旧误区 vs 2025.07 新规范）：长度（单因素口令最少 15 个字符；仅作 MFA 组成最少 8 个字符；系统建议支持至少 64 字符）、字符规则（不得强制大小写/数字/符号混排组合）、更换周期（不得要求定期更换，仅在有泄露证据时强制更换）、弱口令拦截（必须对照已知常用/可预期/已泄露黑名单完整比对，命中即拒并告知原因）、找回机制（禁止可被未认证者访问的口令提示及「第一只宠物」类安全问题）；底部核心口诀：长度优先于复杂度；不复用、不撞库，比定期更换更重要（Fact IDs: F068, F069, F070, F071, F072）

#### Slide 20 - 多因素认证升级：为什么短信验证码已经不够

- **Audience move**: 理解不同 MFA 形态的抗攻击能力层级，优先启用公司提供的 FIDO/WebAuthn 或 PKI 抗钓鱼认证
- **Relationships**: order: 弱防线（短信 OTP） -> 中防线（App 推送） -> 推荐防线（FIDO/WebAuthn 与 PKI 抗钓鱼 MFA）
- **Rhythm**: breathing
- **Title**: 多因素认证三阶演进：向抗钓鱼 MFA 升级
- **Core message**: 短信验证码怕 SIM 交换、推送通知怕疲劳轰炸；唯有 FIDO/WebAuthn 或 PKI 抗钓鱼认证能抵御现代社工
- **Content**: 三阶演进对照结构（依据 CISA/FBI 联合预警 AA23-320A）：① 短信验证码（风险较高）：易受语音骗码、SIM 卡交换与钓鱼中继拦截；② App 推送审批（风险中等）：易受 Scattered Spider 式 MFA 推送轰炸（诱导员工误点同意）；③ 抗钓鱼 MFA（CISA/FBI 明确推荐）：FIDO/WebAuthn 硬件密钥、通行密钥或基于 PKI 的 MFA，域名级加密绑定，天然免疫钓鱼网站、推送轰炸与 SIM 卡交换（Fact IDs: F051, F073）

#### Slide 21 - 数据分级分类管理与最小权限原则

- **Audience move**: 学会按敏感程度区分手头文档与报表，在申请权限、传文件与外发资料时遵循法定分类与最小权限
- **Relationships**: membership: 公开 / 内部 / 机密 / 核心敏感与重要数据四级管控规范
- **Rhythm**: dense
- **Title**: 数据分级管控：只拿工作必需的最小权限
- **Core message**: 分类管理、加密备份与最小权限既是《网安法》《个保法》法定义务，也是防止「无意泄密」的工程护栏
- **Native-ready**: p21-data-handling=yes
- **Content**: 主体原生记录表展示企业办公四级数据分类教学框架（公开级、内部级、机密级、核心个人敏感与重要数据，标注教学参考分层并对应《网安法》第 23 条第（四）项、《个保法》第 51 条与网安协会 2025.03 最小权限建议，Data class: scenario 用于企业内部分级标签示例，法条与数据统计均为真实事实）：涵盖典型样本、权限范围、存储传输要求、外发与留痕红线；底部提醒：客户 PII 占被窃数据 52%（每条 192 美元），员工 PII 占 35%——不越权查、不私存、不随意转个人微信/网盘（Fact IDs: F006, F030, F066, F075）

#### Slide 22 - 物理终端、可移动介质与办公 AI 工具三条边界

- **Audience move**: 管好身边最容易被忽略的三个泄密出口：U 盘移动硬盘、工位电脑桌面、外部公开 AI 工具
- **Relationships**: membership: 可移动介质、物理终端与办公 AI 工具三支柱安全守则
- **Rhythm**: dense
- **Title**: 管住三个高频泄密出口：U 盘、终端与办公 AI
- **Core message**: 可移动介质泄密平均潜伏 258 天最难发现；未锁屏终端与向外部 AI 投喂涉密数据同样构成直接合规风险
- **Content**: 三栏档案边界卡：① 可移动介质红线：IBM 2026 显示近 10% 泄露通过可移动介质非法复制，平均历时 258 天才被识别遏制（与供应链并列最长，高于整体均值 241 天）→ 严禁插入来源不明 U 盘、禁以个人介质拷贝业务数据；② 终端与桌面清屏：离座即锁屏、按时安装补丁（缩小 43 天 KEV 修复缺口）、含 PII 纸质件即打即取并碎纸、公网办公必连 VPN；③ 办公 AI 工具边界：呼应 2025 修正《网络安全法》新增第二十条（人工智能伦理规范、风险监测评估与安全监管）→ 严禁将客户 PII、源代码、合同底稿与未公开财报粘贴至外部公共大模型（Fact IDs: F020, F058, F065, F067）

### 第五章：安全事件应急与合规上报

#### Slide 23 - 第五章：安全事件应急与合规上报

- **Audience move**: 切换至第五章深色扉页，明确「发生异常不可怕，瞒报拖延才致命」，引出 2025.11 施行的国家法定上报机制
- **Relationships**: membership: 第五章覆盖法定报告时限与六类渠道、一线黄金五步法与免责条款 2 节
- **Rhythm**: anchor
- **Title**: 安全事件应急与合规上报
- **Core message**: 《国家网络安全事件报告管理办法》已于 2025 年 11 月 1 日正式施行，为企业与员工划出清晰时限与免责保护
- **Content**: 章节序号 05；下设 2 节索引：P24 法定上报时限矩阵与六大官方渠道、P25 一线黄金五步处置法与第十一条免责护盾

#### Slide 24 - 法定报告时限与六类官方渠道（已正式施行）

- **Audience move**: 记住企业侧「4 小时」核心时钟，分清「较大以上事件 1/2/4 小时」与「涉国安公共利益漏洞 24 小时」两套法定口径
- **Relationships**: contrast: 不同主体法定报告最迟时限与两套法规适用情形区分
- **Rhythm**: dense
- **Title**: 法定时钟：较大以上事件 1 / 2 / 4 小时上报红线
- **Core message**: 多数企业面临「4 小时内报属地省级网信部门」的法定硬时钟，员工第一时间内部上报才能为研判留足窗口
- **Native-ready**: p24-reporting-sla=yes
- **Motion suggestion**: Morph from Slide 23（章节标识 05、印章红顶条与左侧档案轨连贯过渡）
- **Content**: 依据 2025.09.15 发布、2025.11.01 施行的《国家网络安全事件报告管理办法》（共 14 条，附《网络安全事件分级指南》），主体原生表格呈现 6 行法定时限：关键信息基础设施运营者（1 小时→保护部门、公安）、中央国家机关及直属（2 小时→本部门网信机构）、其他网络运营者/多数企业（4 小时→属地省级网信部门）、重大/特重上报国家网信与公安（半小时 / 1 小时）、处置结束总结报告（30 日内原渠道上报），并专行区分《网络数据安全管理条例》第 10 条（产品服务漏洞涉危害国家安全或公共利益→24 小时内报告）；底部列出网信部门 6 类官方渠道：12387 热线、12387.cert.org.cn 网站、微信「12387」小程序、「国家互联网应急中心 CNCERT」公众号、12387@cert.org.cn 邮箱、010-82992387 传真（Fact IDs: F036, F076, F077, F078, F080, F083）

#### Slide 25 - 一线黄金处置五步法与「及时上报免责条款」

- **Audience move**: 记住怀疑中招后的标准 5 步动作，并因了解第十一条免责条款而敢于第一时间主动报告
- **Relationships**: order: 断网隔离 -> 留存证据 -> 即刻内报 -> 协同上报与报案 -> 30日复盘总结
- **Rhythm**: dense
- **Title**: 怀疑中招怎么办：黄金五步法与免责护盾
- **Core message**: 及时上报是免责条款，不是追责起点——立即断网、留存现场、第一时间上报，切勿私自重装毁证
- **Content**: 上部五步箭形处置流：① 断网隔离（拔网线/关 Wi-Fi，不直接断电或重装以免破坏内存与日志现场）；② 留存证据（保留钓鱼链接、邮件头、勒索界面截图）；③ 即刻内报（马上通知 IT/安全团队，为企业守住 4 小时法定研判上报窗口）；④ 规范报告与报案（按第七条填报 8 项要素；勒索攻击须报赎金金额、方式与日期；涉违法犯罪即向公安/国安报案；危害个人合法权益及时通知利害关系人）；⑤ 30 日复盘与供应商协查（第八条 30 日内提交总结报告，第五条督促运维服务方协同）；底部印章红法条护盾：《管理办法》第十一条明确，已采取合理必要防护、按预案处置降低危害且按规定及时报告的，可视情从轻或不予追究相关单位和人员责任（Fact IDs: F007, F031, F037, F079, F080, F081, F082）

### 终章：随堂测验与行为准则

#### Slide 26 - 新员工随堂测验：四个真实办公情景判断

- **Audience move**: 主动思考检验学习效果，将法条与攻防要点转化为四个一线决策判断
- **Relationships**: membership: Q1 口令复用、Q2 搜索下载、Q3 离职导出、Q4 误点勒索四道实战情景题
- **Rhythm**: breathing
- **Title**: 随堂测验：遇到这四种场景，你会怎么选？
- **Core message**: 四个最常见的新员工真实工位陷阱，检验你是否真正掌握 2026 新规红线
- **Content**: 四张情景考题卡（Data class: scenario 教学情景，紧扣 2026 权威规则）：Q1（口令复用）系统取消 90 天强换后，小李把 8 位带符号旧密码复用在公司邮箱与外部网站，是否合规？Q2（搜索下载）入职首日用搜索引擎搜「WPS 官方下载」点开 hl.cn 域名安装包，存在什么风险？Q3（帮同事导数）同事离职前请你私下导出 30 条客户行踪与交易记录留存，是否触及刑责？Q4（误点勒索）不慎点开附件弹出勒索提示，怕担责决定先自己重装电脑明天再说，错在哪里？

#### Slide 27 - 随堂测验权威解析与 2026 依据溯源

- **Audience move**: 核对四道情景题的明确判定与权威依据，彻底固化四条高危防线
- **Relationships**: contrast: 四道情景题的一一对应判定结论与法定/权威溯源
- **Rhythm**: dense
- **Title**: 随堂测验解析：每一题背后都有刚性依据
- **Core message**: 30 条客户行踪记录已越过在职员工 25 条入刑红线，私自重装更会同时毁证并错失免责窗口
- **Motion suggestion**: Morph from Slide 26（四张情景考题卡平滑演变为四张红/青判定解析卡）
- **Content**: 与 P26 一一对应的四张解析卡：A1 判定「不合规」——NIST SP 800-63B-4 要求单因素 ≥15 字符且必须过泄露黑名单校验，跨站复用极易撞库，且应启用抗钓鱼 MFA；A2 判定「极高危」——CNCERT 2026 通报银狐木马 77.4% 仿冒 wps/chrome、42.6% 用 hl.cn 后缀并借 SEO 投毒，办公软件必走内网软件库；A3 判定「已达入罪标准」——法释〔2017〕10 号规定行踪信息一般 50 条入罪，在职员工履职获取减半为 25 条，30 条即涉侵犯公民个人信息罪；A4 判定「错失免责窗口」——私自重装破坏溯源现场且延误 4 小时法定报告时钟，依《管理办法》第十一条及时上报方可争取从轻或免责（Fact IDs: F039, F040, F049, F050, F068, F071, F073, F077, F081）

#### Slide 28 - 新员工信息安全十条行为准则（结业归档）

- **Audience move**: 带走一张结构紧凑、可打印可贴桌的「十条行为准则」，完成新员工必修培训闭环
- **Relationships**: membership: 十条可立即执行的新员工安全行为准则归档
- **Rhythm**: anchor
- **Title**: 新员工信息安全十条行为准则
- **Core message**: 安全意识不是免责声明，而是职业底线——把十条准则落进每一天的工位动作
- **Hyperlinks**: 返回课程目录按钮 -> #slide-2
- **Content**: 左侧深墨青结业宣言碑版（「安全意识不是免责声明，而是职业底线」+ 2026 版必修归档印章 + 返回目录跳转）；右侧两列 10 条编号行为准则：① 单因素口令 ≥15 位、不复用不撞库；② 优先启用抗钓鱼 MFA、坚决拒点不明推送；③ 办公软件只走内网库、不点搜索仿冒站；④ 敏感转账改密请求一律独立通讯录回拨；⑤ 遵循最小权限、绝不越权查询导出客户/员工 PII；⑥ 严禁私接不明 U 盘或私拷数据至个人介质；⑦ 离座即锁屏、按时打补丁、纸质涉密件即打即碎；⑧ 不向外部公共大模型粘贴公司涉密与个人数据；⑨ 谨记操作日志留存 ≥6 个月且履职泄密入罪减半；⑩ 发现异常立即断网留证并第一时间上报（牢记及时上报可免责）（Fact IDs: F005, F020, F030, F040, F050, F065, F068, F073, F077, F081）

## Forbidden

- No bitmap or AI-generated images; pure vector only (user)
- Never display internal .facts.json fact IDs (such as F001) or workspace source filenames (such as .md) in any visible slide text (user)
- Never cite unverified GB/T 22239-2019 internal clause numbers, GB/T 35273-2020, or unverified 2017 emergency plan grading criteria (user)
- Never present outdated 2016 Cybersecurity Law article numbers as current law or conflate the 2017 original effective date with the 2026.01.01 amendment effective date (user)
