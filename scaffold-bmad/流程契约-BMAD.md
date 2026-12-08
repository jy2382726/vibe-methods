# 流程契约（BMad v7 流程引擎 × vibe-methods 标准层）

> 术语以 docs/00-术语表.md 为准（BMAD 侧术语以 BMad 官方文档为准）。本文件是 BMAD 骑乘模式的语义条约：
> 宪法管标准，技能管流程，冲突时宪法优先并报告。本文件不放宽任何宪法义务；对宪法条文的 BMAD
> 解释仅限第三节"替代执行条款"。实例化自方法库 scaffold-bmad/。

版本：v1.33.0

## 一、定位与优先级

- 本项目以 BMad v7 为流程引擎：宪法管标准，技能管流程，冲突时宪法优先并报告（BMad 无显式
  优先级条款，宪法经 AGENTS.md `bmad:context` 标记外常驻＋跨技能规则 `_bmad/custom/rules.toml` 的 persistent_facts 双通道注入落实）。
- AGENTS.md 为共治面：宪法块在 `bmad:context` 标记外（vibe 拥有）；标记内块由 bmad-project-context
  管理。标记内外分割＝写入者公约"安全分离"裁定的登记结论（宪法高危触发"第二个写入者"的对表
  依据），两写者共守写前重读纪律。
- render 层：BMad 技能脚本经项目内 `_bmad/scripts/` 以 `uv` 运行，把按定制合并结果算出的工作流全文打印给模型；源码树位置、安装位与输出契约见 兼容性契约-BMAD.md I7。

- BMAD 流程偏好声明（AGENTS.md 第三块）可加严宪法义务，不可放宽；加严不构成宪法改动。
- 完整链口径（v1.4.0；v1.33.0 重钉批改写）：流程基座＝BMad 规划与交付全程（角色代理经文档引擎出规划文档→Sofia 建容器票→切片→计划→实施→审查→验收→回顾），vibe 补强层＝宪法四反射＋知识路由＋项目级四卡＋降级通道（设计稿 v1.3"目标与非目标"节目标 1＋"决策与失败分支"表；改动面经 v1.3 勘误补记）。

## 二、座位分配表

| 真相源 | 属主 | 载体 | 另一方消费方式 |
|---|---|---|---|
| 特性级需求/契约 | BMAD | 容器票（program／initiative／epic 各自的 `<type>-<slug>.md`：原子 EARS 需求、二值不变量、关键结果；派生行由 Sofia 的 SPEC 单写）＋叶文件＋计划冻结块内的逐字追溯行 | 检查单语义经容器票的 `companions:` 引用注入（只引用不改写）；Spec Law 与可反驳需求互认 |
| 任务定义 | BMAD | ticket entry＋plan | DoR 五问/影响面/验证计划经 AGENTS.md 常驻指令约束计划撰写（`context:` 载 docs 路由清单；Boundaries 通道 full 路由专属，见本契约五节路由条；计划通道票由 plan 承载三行最小卡、另建执行记录卡承载执行期证据（三节替代执行）；计划起草五核见十节） |
| 任务级执行进度 | BMAD | plan frontmatter `status`（权威）；board 派生 | 推导表读 status 与切片表（`tickets/tickets.toml`，纯文件事实） |
| 项目生命周期阶段 | 推导 | 推导表-BMAD（下文） | 宪法元规则二替代执行（同 SP 先例） |
| 完成证据 | 共治 | BMAD 门（Matrix Test Audit／Verification 节／step-04 verify-before-verdict）＋vibe 格式 | mark done 前置四元组核验（主张/证据/覆盖/未验证）＋环境四层；`mark` 只写 plan、不把关——库的四元组前置核验是唯一的事前门；mark done 落位见四节；三态口径叠加于 Verification |
| 需求探索/规划文档 | BMAD | 角色代理经文档引擎产出的文档（文档是运行期唯一持久状态）；预承诺的探索运行散落在 `{output_folder}/`，建容器时收编 | vibe 补强经 persistent_facts 注入（返工四源问句、可反驳需求口径、界面先行三步——触及用户可见面时界面对齐件先于架构与 spec、经项目负责人确认后切票）；界面清单由当值会话写入 vibe 侧载体并被 BMAD 侧工件引用（所有权见二节界面先行注记）；Spec Law rule 5 与可反驳需求互认；触发＝决策卡初版后经前门 `bmad` 或当值会话推荐入口，产物经 `sources:` 收编进容器票 |
| 审查 | BMAD | lenses＋triage | 异源自备提示词仍可选（提示词全文见本契约六节）；宪法 lens 属 v2 |
| 项目级决策 | vibe | 决策卡 | BMAD 无对应物；喂入约定＝档位与 whole task 作为交给代理的首条输入首行的文字事实（不依赖档位枚举透传）；单向门决策作为输入文本交给对应代理、由代理写入 BMAD 侧承载——Sofia 容器的 memlog 约束条目，或 Winston 的决策记录（改决策＝新记录取代旧记录）；决策卡仍是唯一真相源并回链其路径；项目级新决策由当值会话回写决策卡，代理技能不写 vibe 文件面 |
| epic 收口判定 | BMAD | bmad-retrospective 的三条硬规则（人的决定覆盖机器裁决；无人工决定且不达标的不得静默算通过；有未结票即 rejected，headless 也一样） | 回顾产物仍经登记卡通道单流入；库侧「收口事件」的文件信号口径见三节入口写入时机 |
| mock 登记 | vibe | mock台账 | BMAD 无对应物（R3 落点） |
| 经验回流 | vibe | 登记卡→LEDGER→PROMOTION | retrospective／record 产出物进登记卡通道单流入库 |
| 跨会话交接 | vibe | 交接卡 | 指向 initiative／plan／tickets；"最后可信版本"＝baseline_revision 或 commit |
| 知识规则 | vibe | docs/ 路由 | 双通道：跨技能规则 `rules.toml` 注入面（每个声明注入键的技能激活；名单、例外与钉法见 兼容性契约-BMAD.md I10）＋plan `context:`（实现者与评审者都加载） |
| 常驻指令 | 共治 | AGENTS.md：宪法块在标记外（vibe 拥有）；标记内块由 bmad-project-context 管理 | 冲突处置＝宪法"报告冲突"义务＋双通道冗余；标记内外分割＝**写入者公约"安全分离"裁定的登记结论**（宪法高危触发"第二个写入者"的对表依据），两写者共守写前重读纪律 |
| 工作区隔离 | BMAD（v1.33.0 起设座） | 链接工作树共用主检出的 `_bmad/`，除非它自有；自身没有 `_bmad/` 时项目根解析为主检出 | vibe 侧义务两句：`AGENTS.md` 须入库跟踪；自身没有 `_bmad/` 的工作树里，BMAD 通道（项目根占位符、团队层规则文件）读到的都是主检出那份——分支间 AGENTS.md 的非宪法部分有差异时，先合主干再开工作树，或让工作树自建 `_bmad/` |
| 团队并发 | 预留（无座） | — | BMad 已有团队接口（已有多仓与工作树分层：越出项目根的相对路径回退主检出，会改动状态的 setup 与引导命令防误写跨工作树）但多人写入纪律未设计；触发器＝第二个真人加入，或单人多 worktree 并行成为实际负载，触发后立独立批设计 |

判据：每行唯一写入者，另一方只读或经官方扩展点注入。
主副轨化注记：开工范式特性级工具为副轨——主轨＝BMad 规划与交付全程（角色代理＋文档引擎＋Sofia 票据树），副轨＝降级通道＋补强清单件。

界面先行注记（v1.22.0）：立项呈报首项判定是否触及用户可见面；触及则界面先行三步走完（开工范式「界面先行三步」）才进架构、spec 与切票。界面清单的所有权：由当值会话写入 vibe 侧载体（项目自定：epic 级任务卡附件或工程文档），不写 BMAD 侧工件区；BMAD 侧的票面、spec 与 plan 引用该载体，引用不改写；执行期回写仍在同一载体由当值会话进行。Sally（bmad-agent-ux-designer）在「全新交互范式」类型时必须跑，其余两类不强制；切票时后端票与前端票都只依赖契约，互不依赖。epic 级立项或开工提示词须载明本注记——v1.21.0 矩阵的首战即靠立项提示词明示才生效。

## 三、替代执行条款与推导表（含已知限制）

替代执行条款（流程契约必载，声明前置）：BMAD 项目中，宪法元规则二的"00-项目入口.md 当前状态"读作本表推导状态；开工范式.md"入口状态机"节的**状态判定机制（状态表）**由本表取代（同 SP 先例），该节的**节奏约束**（一次只产出一个文档、产完即更新入口）、**过渡步条款**与**本阶段产出**列继续适用，产出按 BMAD 通道映射（“产完即更新入口”按下列写入时机执行）。00-项目入口.md 为瘦入口：现行文档指针＋定长骨架（"下一步"节＝当前状态一段／待办清单≤5／观察池／批次历史指引句，口径句见入口页脚）＋写入者约定，阶段状态不入文件。

**任务卡的替代执行（v1.23.0；执行记录卡 v1.29.0）**：任务定义按通道分治（座位表“任务定义”行）。计划通道（有 plan 的票）：宪法边界节“动工前若无任务卡，先建三行最小卡（目标/影响面/验证方式）”由 plan 承载——目标＝Intent，影响面＝Boundaries & Constraints 与 Tasks & Acceptance，验证方式＝Verification；route＝oneshot 票照五节路由条退化承载（AGENTS.md 常驻指令＋Verification 节），即视同承载。承载不在位（full 票三节缺任一）仍须先补齐 plan，不得无承载动工。执行期证据落**执行记录卡**：计划通道票动工时建（项目根任务卡，一票一卡），承载验证轮次台账、verify 汇总行与失败片段、真实调用记录、实施期注记与执行期例外节；卡是其耐久载体，关键数字权威位按防假通过③落点唯一（首次落盘处），plan 的 Implementation Notes 只留一行指针；意图、冻结块、四元组与票级状态的权威位仍在 plan（四节），卡不参与推导表。例外四要素（规则／理由／风险／补偿）按偏离时期记：起草期与冻结块修订记该 plan 的 Plan Change Log，执行期记执行记录卡例外节；vibe 规则页凡称“任务卡例外节”处，计划通道票照此读。非计划通道（spike／bounded／三行最小卡）照旧走项目根任务卡，照便携口径。

入口写入时机（v1.23.0；v1.33.0 重锚）：容器票落盘（`<type>-<slug>.md` 在其容器目录内出现）、epic 收口事件、交接卡创建，三项必写；项目自设段级授权批次的可在段边界加写。ticket 级的 plan 转 `ready-for-dev` 与 mark done 不写入口——票级进度权威＝plan frontmatter `status`，入口指针行只列容器级。唯一写入者＝当值会话（BMAD 无执行控制者概念），与 SP 模式先例同。

收口事件是库侧的文件信号口径：该容器下每一片叶都有了归宿（done 或 dropped），且切片表里没有未建 plan 的条目；上游本身把关闭 epic 交给 Sofia 的收尾检查并由用户确认。

判定规则：**自上而下取首个成立的行**（信号全部文件化，工具中立）；接手会话照交接卡核验现场后清除"残留"首行的暂停标记，状态即离开 PAUSED。

推导规程：读文件信号之前，先解析输出目录与当前 initiative 两个配置键并把取值落痕在交接卡——当前 initiative 记在个人层配置，该层不入库，不落痕则推导跨会话、跨工作树不可复现；无 uv 的会话声明「未解析个人层」。

| 现场事实 | 推导状态 | 主要路由行 |
|---|---|---|
| 交接卡存在且"残留"首行标暂停 | PAUSED | 交接卡说明 |
| （存在未结容器，或存在 `status: draft` 的 plan）**且无活动 plan**。未结容器＝`{output_folder}/` 下存在 `program-*/`、`initiative-*/` 或独立的 `epic-*/` 目录且含同名 `<type>-<slug>.md`，并满足以下任一条：(a) 其子树内无 status ∈ {ready-for-dev, in-progress, in-review, built, blocked, done} 的 `*-plan.md`；(b) 逐容器看，它或它下属的任一容器满足「切片表 `tickets/tickets.toml` 里 `[[entry]]` 表头数，大于其 `tickets/` 目录直接含有的 `*-plan.md` 数」——没有文件也没有 plan 的条目在上游读作 `planned`，此条为库侧启发式；切片表里列了而目录尚未建出的子容器（`[[epic]]`／`[[initiative]]`）也算未结。(a) 覆盖「已建容器未切片」「已切片未开工」「全部叶被弃」；(b) 堵住「有 done 的 plan、切片表里还剩没开工的条目」被判成交付 | PLANNING | 开工范式、裁剪指南 |
| 活动计划：任一 `*-plan.md` status ∈ {ready-for-dev, in-progress, in-review, built, blocked}（blocked＝叶级挂起仍属实施；项目级 PAUSED 由交接卡独占） | IMPLEMENTING | ＝各活动 plan `context:` 清单**并集** ∪ 在工任务卡命中 |
| 在工任务卡（非计划通道：spike／bounded／三行最小卡，照便携口径） | IMPLEMENTING | ＝便携口径主要路由行（开工范式「入口状态机」节 IMPLEMENTING 行所列） |
| 存在 `status: done` 的 plan，且无活动 plan、无 draft plan、无未结容器 | DELIVERED | 防假通过 |
| 无容器、无任何 plan、无在工任务卡 | AWAITING_REQUIREMENTS | 开工范式、裁剪指南 |

辅助信号（uv 可用会话；镜像 SP"台账存在＝运行期辅助信号"先例）：`tickets.py status` 报未完结叶（backlog／in-progress／review／planned）→ 不落 DELIVERED，按叶状态归 IMPLEMENTING／PLANNING，**优于文件口径**。文件口径（无 uv 降级）下，多叶部分交付（一叶 done、余叶未建 plan）会落 DELIVERED——已知粗粒度，续作主通道为 BMAD 前门 `bmad`（`bmad` 技能按 initiative 推荐下一步）。`tickets.py status` 新增的容器元数据可作辅助信号，键名以脚本实际输出为准；无容器的 `backlog/` 叶不在文件口径内，以该命令为准。

封闭性自查（迁移链）：全新实例→AWAITING；容器票落盘→PLANNING；切片出切片表而无 plan→仍 PLANNING；全部叶 dropped→容器复归未结→PLANNING；plan 经 ready-for-dev→IMPLEMENTING；blocked 挂起→仍 IMPLEMENTING（叶级）；活动期间建新容器或他叶 draft→仍 IMPLEMENTING（**活动优先**，镜像 SP"未结设计稿行带无活动计划限定"的机制，路由取并集——新立容器的路由在其自身 plan 激活时生效）；mark done 且无余信号→DELIVERED；下一特性新容器（无活动 plan 时）→PLANNING（行序在 DELIVERED 之上）；中途交接→PAUSED（置顶）；照卡核验清除标记→回原态；bounded 卡四元组填毕→按其余信号回落。

已知限制（v1.33.0 重钉改写）：①探索期（决策卡初版后至容器票落盘前）现场读 AWAITING_REQUIREMENTS，外部可能误读为闲置——活跃与否以 `{output_folder}/` 下的探索运行与交接卡为准（设计行为非 bug）；接手规则：AWAITING＋存在未收编的探索运行 → 经前门 `bmad` 续跑，不重开开工访谈。②容器目录已建而容器文件尚未写出的瞬时态读 AWAITING——上游对这种态的处理是直接查看文件夹。③多层容器（program 下嵌 initiative）按最近一层含 `tickets/` 的容器判「未结」，粗粒度同现行。④`tickets.py status` 仍优于文件口径；无 uv 会话按三节辅助信号注降级。

## 四、停机映射

- 完成证据为共治座位（座位表）：BMAD 门（Matrix Test Audit／Verification 节／step-04 verify-before-verdict）＋vibe 格式——mark done 前置四元组核验（主张/证据/覆盖/未验证）＋环境四层，二者在该 plan 内写一次（Verification 节或完成记录行），step-05 摘要一句指向该处、不重写（人读输出规则的白话摘要照附）；mark done 落位（v1.24.0）与前述核验结果同一次提交完成，另含两件：plan `status` 置 `done`；本票缺口与延期项已显式归票（既有具名票，或经 Sofia（bmad-agent-po）立新票）并在该 plan 留其 ref，deferred-work.md 条目与 plan 内 defer 记录不替代具名票。置 `done` 的决定权在用户（较上游加严）：人工点票经用户确认，非人工点票依事先授予的门批准或段级授权并记 Plan Change Log；由 build 运行之外的当值会话经 `tickets.py mark` 执行（依据见兼容性契约-BMAD I6），脚本无法运行时（仅 repo store）直接置 plan frontmatter、留痕并报告缺口；bmad-build-auto 票不适用；三态口径叠加于 Verification 节；verify 取证的轮次按 docs/30-验收/防假通过.md③「验证分层与成本预算」——分层只改各层轮次，Matrix Test Audit 的审计面不变；本票各层轮次台账落执行记录卡（三节）；外部依赖层的 INCONCLUSIVE 覆盖行写入 plan Verification 节留痕，收口门补证。
- 停机类（不可 ruling 消化）：越权动工、未列影响面动工、未登记 mock、无四元组标完成＝停机类——反射是底线，不是可裁定事项。不可逆／安全敏感／worktree 外副作用／计划全坏四类风险动作并入同一停机类口径。
- BLOCKED 用 plan frontmatter `status: blocked` 表达（blocked＝叶级挂起仍属实施；项目级 PAUSED 由交接卡独占）。
- ruling 记 Plan Change Log／Review Triage Log（BMad 自带机制，不引入 SDD 词汇）。
- 关键依赖不可用→BLOCKED；关键验证无法完成→完成声明记 INCONCLUSIVE（不得标 PASS）。
- 降级（无子代理的 harness）：bmad-build 无子代理时直接实现（SKILL 自带 fallback）。
- 收官 ruling 复核（"Rulings I made"交用户复核）：由 mark done 四元组核验承接。

### 冻结块批准权威（非人工点票）

plan 的 `frozen-after-approval` 块锁定的是“意图与其批准状态”。**票型判定以 build 路由与批准路径记录为准，不以 ticket 的 `hitl` 字段推导**：

- **标准 `bmad-build`**：step-02 的计划批准停点在（"HALT and give the user a choice"）→ **人工点票**（与兼容性契约 I7 的渲染失败停机 `HALT: <reason>` 是两回事）。
- **项目 customization 以硬性门替代 step-02 HALT** → **非人工点票**；Plan Change Log 首行引用 customization 路径/commit、门判据与放行结论。
- **`bmad-build-auto`**：使用 `<intent-contract>`，**不适用本节**；如需治理另批。

**人工点票**：`ready-for-dev` 之前按用户输入起草；转 `ready-for-dev` 之后只有用户重谈（renegotiate）可改；会话、子代理与任何门不得代改。

**非人工点票**：转 `ready-for-dev` 之前门可修订 frozen 块，每次修订记 Plan Change Log；转 `ready-for-dev` 之后重新过门并记 Plan Change Log；门判据须在改动前登记并引用改动前 commit，不得由同一作者临场发明判据。

**判据**：任一 frozen 块改动须能回答三问——改前状态是 draft 还是 ready-for-dev；批准权威是人工还是门；Plan Change Log 条目在哪。三问答不出＝停机类。

**边界**：本节是对 `bmad-build` 的 `step-02-plan.md` 中 “only the human can change it” 一句的项目级覆盖（句子锚，不钉行号），不改 BMad plan-template 的 `reason` 字面；I2 承重节清单不变，V2 核对对象不变；V2 的 `reason` 核对是漂移检测，不是对 vibe 覆盖的验证。

**Plan Change Log**：首行记票型依据（人工／门／不适用）；本节覆盖 plan-template“Empty until the first bad_plan loopback”的默认——票型判定与门修订记录不因无 bad_plan 回环而省略。

**冻结块 renegotiate 解释权（实施期/起草后）**：段授权（非人工点票）语境下，renegotiate 允许当值行使，三要件缺一即停——Plan Change Log 留痕＋改动理由（同源授权/意图零变）＋收官呈报（收官摘要向用户呈报当值改动）。本条固化 A1.6/A1.8 实践（2026-11-17 两例由本条款追认合规）。

**Never/冻结条款验收现场突破三要件（验收时点）**：验收现场突破 Never 或冻结条款须经用户明示授权，三要件缺一即违规——用户明示授权留痕＋改动清单入 Plan Change Log＋重验档补全（verify 全绿＋用户复测）。与上条场景互斥：验收现场突破≠实施期当值行使，两场景不得混同适用（LEDGER 行 29＋行 44 并案）。

## 五、裁剪与例外

- 例外＝有记录的裁剪（同裁剪指南与 SP 契约五节口径）：对默认流程的任何偏离记入任务卡例外节（计划通道票按偏离时期分期记，见三节替代执行），例外四要素＝规则／理由／风险／补偿；不留静默省略。
- oneshot/full 路由：plan-template 对 Boundaries／I/O & Edge-Case Matrix／Tasks 各节标注 "Delete this section if route is oneshot"；默认 auto 下 ≤100 行走 oneshot，oneshot 时 DoR 五问／影响面／验证计划通道退化至 AGENTS.md 常驻＋Verification 节。route＝oneshot 票的五核/体量承载：五核走 N/A 声明位——未命中项逐项标 N/A＋一句理由（「oneshot 精简形」为合法理由之一），命中项照常亲核留痕锚（route 不豁免命中项义务，与十节「命中即必须」连续），声明位统一落 plan 既有节 Verification 内（I2 清单成员，不新增承重节）。
- plan 体量（观测值，不设区间与门槛；v1.23.0 修剪）：plan 头记 wc -m 值（命令：wc -m < plan 文件）＋计数法声明，值或声明缺＝红；字段权威时点＝批准定稿时（转 ready-for-dev／人工批准；起草期含门修订，修订后重钉合法；人工点票重谈放行视同新批准时点，复测重钉记 Plan Change Log），此后追加（mark done／完成记录行）不计入、不回写；收尾终检＝字段在位断言。体量超出 BMad plan-template 自带提示时，先删冗余，不删 I2 承重节；不得以“代行 Keep”替代门审。详见 兼容性契约-BMAD.md 校准注记节。
- 裁定：R2 触发的非局部修改钉 `route = "full"`（full 专属通道，Boundaries(Always/Never) 节承载授权边界口径）。
- 提交分工：方法层工件（卡片/契约/入口）保存后立即 git 提交（提交到当前分支）；代码与 BMad 工件的提交时机遵 plan Boundaries；两类规则各自适用、互不豁免。
- **软引用降级（通用）**：①任何技能运行中引用未安装的技能/模块时——禁止静默跳过或虚构调用（R3：fallback 必须留痕）；②向用户报告缺口（来源技能/所缺件/用途）；③出路三选一：已装等价路径（经前门 `bmad` 按已装件推荐）／经用户批准补装（R4 新依赖门，装后轻量核验留痕）／记问题登记卡（复发≥2 上会）；④同一条款覆盖三种形态：跨模块引用、上游新增引用、契约断裂后的降级便携模式。上游安装文档载明部分技能会提示用 `npx skills add` 安装缺失的技能；较这个自带处理，本条多出两项义务：补装先经用户确认、留痕。渊源＝裁剪指南"工具或 Skill 入口失效时报告缺口，可在授权范围内用明确的等价步骤替代，不能虚构调用成功"＋宪法 R3。

## 六、审查与异源

- 任务审查与终审照 BMad（lenses＋triage；座位表"审查"行）。
- 审查输入的改动面清单按 docs/20-实施/代码规则.md「改动面清单（审查与提交前）」取并集（diff 文件清单＋未跟踪新件）。
- 评审工具分界（v1.23.0 勘误；v1.33.0 对上游 v7.2.1 复核：step-04 对 bmad-code-review 零提及）：实施内嵌审查＝bmad-build step-04 自带的 lens 与 triage（I9；step-04 不调用 bmad-code-review）；bmad-code-review＝用户点名时对既有代码变更跑的独立审查技能；diff／PR／工件独立评审＝bmad-review——防工具误指与用法分叉。
- 异源加座为按条件启用项：档位＝企业级或涉单向门变更，终审跨 harness 独立跑一遍，用下方
  自备提示词；无法安排时在任务卡例外节记录"异源不可得"。
- 宪法 lens 属 v2（v7 alpha 期不加 customize lens；届时每项覆盖先进不变量清单再落）。
- 审查建议采纳前反向三验：事实可验／与既有约束一致／代价评估。

自备异源审查提示词（发起方复制给异厂 CLI，材料由发起方填充）：

  你是独立审查者，与实现方无共享上下文，只依据下列材料审查：
  【目标】<一句话：本次变更要达成什么>
  【契约与验收】<设计稿路径或关键内容：状态机/所有权/不变量/验收样例>
  【改动面清单】<diff 文件清单与未跟踪新件的并集：路径或粘贴>
  审查规则：
  1. 只报有证据的问题：每条给 文件:行、问题、为什么重要、建议修法；
  2. 分级：严重（错误/数据风险/安全）/一般（架构、缺失、测试缺口）/轻微；
  3. 实现方的自我评价不作为证据；不重述实现方结论；
  4. 结论三选一：可合并／修后可合并／阻断（附阻断条目）。
  边界：只读审查；不运行有副作用的命令；不修改任何文件。

## 七、交接

- 计划内恢复：plan frontmatter `status` 为叶状态权威（board 是派生物），配合 git log 与 plan 文件恢复进度（进度源条款见本文件九节）。
- 跨会话／跨工具／上下文污染 → 交接卡六字段照旧（字段不增不改）："最后可信版本"＝baseline_revision 或 commit，"精确下一步"指 plan 未完任务；交接卡指向 initiative／plan／tickets（座位表"跨会话交接"行）。
- 交接卡须随保存即提交（工程约束）；PAUSED 时它是唯一持久交接物；spec／plan／git 是持久记录。

## 八、经验回流

- 一切教训走问题登记卡→LEDGER→PROMOTION（不变）；防膨胀门照常把关。
- BMad 的 retrospective／record 产出物不直接入库：单流入登记卡通道（座位表"经验回流"行）。
- "库不收藏技能"公约照旧：BMad 跨技能规则文件 `rules.toml` 是实例化项目的配置文件（TOML 覆盖），非库知识层技能，不触发该公约（设计稿约束与授权节）。

## 九、降级

- 宪法＋路由＋推导表照常工作（推导输入为文件存在性与文件内容，工具中立）。
- 执行恢复以 git log＋plan status＋交接卡为进度源；board 为派生物，不作权威进度源。
- 新工作走任务卡通道（非计划通道）。
- BMad 版本不可知（无 BMad 会话）时按 兼容性契约-BMAD.md 基线行版本执行知识层，并在入口标记待重验。

## 十、计划起草亲核纪律（五核）

计划定稿前逐项核；命中即必须，未命中的项在计划内写 N/A 并说明理由。五核不新增 I2 承重节，
分别落位到 plan-template 既有承重节：断言证据→Verification；清单/锚粒度→Tasks & Acceptance；
成员归属→Boundaries(Always/Never)＋Tasks & Acceptance；前票教训→Plan Change Log/Notes；
校准源锚→Verification。route＝oneshot 分支：五核声明位统一落 Verification 节（Tasks & Acceptance／Boundaries 已删，清单核/归属核落位由声明位承接）。

计划内五核留痕按上述落位映射结构化留痕承载：full 票五项每项在对应承重节内留痕（命中项附证据锚——断言核命中项的证据锚＝核对命令与命中行；未命中项标 N/A＋说明），oneshot 票按五节路由条声明位（Verification 节）留痕，缺项即计划缺陷（红）；机检三点＝起草者定稿前自跑＋硬性门复核＋收尾终检，断言＝full 票五项关键词各 ≥1、oneshot 票 N/A 声明位锚在位（适用范围＝本条款生效时点后起草的 plan）。

1. **断言核（L12）**：计划里一切关于既有代码的事实断言，成文前逐条用 grep 或读码亲核——否定式与唯一性断言（“无/零/不存在/仅/只有/唯一”）、消费面断言（“X 走 Y 链路/由 Y 承载/只经 Y”），以及正向事实断言（路由、符号、状态码、行号、接口语义，如“该接口返回 409”）。触发看断言类型，不看措辞。留痕写核对命令与命中行（或 `文件:行` 加该行原文）的转录，写入对应 Task 的验证计划；Code Map（plan-template 的代码地图节）与各类锚表（文件、行号、符号的清单）条目的行号同样照此转录，plan 无此类条目时记 N/A；只写“已亲读”“已二次实读”一类声称句不算留痕。例：写“仓库无第二写入者”前，grep 全部写入口并读码确认；写“X 走 Y 链路”前，读调用链而非凭模块名推断；写“重复提交返回 409”前，grep 该处理分支的实际返回码并把命中行贴进计划。防：假否定/假唯一/假事实/错归因致计划前提失实、漏项或改错落点、把不存在的语义写进验收标准或冻结块；声称式留痕让未兑现的核对通过关键词机检。
2. **清单核（L15）**：向共享清理面（同一前缀/目录/清理脚本的成员集合）追加成员时，先核锚粒度（前缀、glob、正则、目录边界）是否覆盖新成员并同步扩锚；列举式修复/盘点清单对全集 grep 二次核，清单条目数与实际命中数对账；能用前缀/glob 覆盖的优先用前缀族，不逐个枚举。例：清理脚本用 `foo-*` 前缀族时，新增 `foo-3` 自动覆盖；若脚本逐个列 `foo-1 foo-2`，必须同步补 `foo-3`，否则漏项。防：锚粒度失配致清理漏项、前缀族误伤或清单不完整。
3. **归属核（L34）**：清单每成员在写 AC 前逐项标归属三选一——可收敛（本次改）／禁区不动（列禁区与理由）／如实改判（原判断不成立，改口径）；未标归属的成员不得进入 AC。禁区例：宪法块、`_bmad/`、BMad 技能源码、历史记录。防：清单成员撞禁区仍写进 AC，导致越权改动或计划级不可实施而返工。
4. **前票核（L26）**：起草计划前，回查同域/同蓝本前票的 Plan Change Log（或同等评审台账）中的 BLOCKER/RISK；命中项在计划内显式处置（规避/接受并说明/升级为用户裁定），不得静默忽略；无同域前票记 N/A。防：重复已知 BLOCKER/RISK，二次返工。
5. **校准核（L48）**：清单类交付物自称“校准版/对账版/全量版”时，逐项标注源锚（`文件:行`/命令输出/URL）；两源合并只能称“合并稿”，不构成校准——每项仍须对源落锚；无源锚的条目不得进入校准清单。防：两源合并冒充校准或清单项无源锚，假校准被当权威。

**计划模板映射增补（v1.33.0；上游 v7.2.x 计划模板增量，骨架未变）**：①Intent 节新增逐字追溯行——把叶票的需求、不变量、关键结果编号原样抄入，库「目标」承载位随之多一个必填行；②边界矩阵每行须追溯到需求、不变量或关键结果编号——五核的「断言核」可据此定位；③验证节默认跑覆盖改动文件的最窄测试、全量只在项目指令要求时跑——Verification 节写明本票的因果层命令与是否触发收口门；④`context:` 由实现者与评审者共同加载，计划期写入 docs/ 路由清单的义务不变，评审者自动获得同一份清单。

**N/A 声明的项目级覆盖（v1.33.0）**：上游计划模板注释写「不适用就删节，不要写 N/A」，oneshot 路由下多节直接删；库的纪律是「未命中的项写 N/A 并说明理由，不得静默省略」。二者并存时读作：五核的 N/A 声明不是占位符——Verification 节因五核声明而保留，节内把「命令」与「五核声明」分块；oneshot 分支的声明位照五节路由条落 Verification。先例同构：Plan Change Log 首行记票型依据、Review Triage Log 由评审后填写，都是库对上游「可为空」默认的覆盖。

来源：完整链设计稿 v1.3（superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md）；十节来源＝superpowers/design/2026-11-07-晋升批二-计划起草亲核纪律-设计稿.md；界面先行注记与断言核改写＝superpowers/design/2026-11-24-批二十二-界面先行与验证分层批-设计稿.md（beacon 证据见该稿与 LEDGER 行10）；任务卡的替代执行、入口写入时机、四元组单一载体与体量修剪＝superpowers/design/2026-11-25-批二十三-治理与修剪批-设计稿.md；执行记录卡＝superpowers/design/2026-12-04-批二十八-承批核验条款批-设计稿.md；v1.33.0 重钉＝superpowers/design/2026-12-07-BMAD-v721重钉批-设计稿.md
