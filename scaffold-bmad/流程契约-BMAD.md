# 流程契约（BMad v7 流程引擎 × vibe-methods 标准层）

> 术语以 docs/00-术语表.md 为准（BMAD 侧术语以 BMad 官方文档为准）。本文件是 BMAD 骑乘模式的语义条约：
> 宪法管标准，技能管流程，冲突时宪法优先并报告。本文件不放宽任何宪法义务；对宪法条文的 BMAD
> 解释仅限第三节"替代执行条款"。实例化自方法库 scaffold-bmad/。

版本：v1.38.0

## 一、定位与优先级

- 本项目以 BMad v7 为流程引擎：宪法管标准，技能管流程，冲突时宪法优先并报告（BMad 无显式
  优先级条款，宪法块在 AGENTS.md `bmad:context` 标记之外、由宿主原生加载落实；v1.36.0 起不设第二注入通道）。
- AGENTS.md 为共治面：宪法块在 `bmad:context` 标记外（vibe 拥有）；标记内块由 bmad-project-context
  管理。标记内外分割＝写入者公约"安全分离"裁定的登记结论（宪法高危触发"第二个写入者"的对表
  依据），两写者共守写前重读纪律。
- render 层：BMad 技能脚本经项目内 `_bmad/scripts/` 以 `uv` 运行，把按定制合并结果算出的工作流全文打印给模型；源码树位置、安装位与输出契约见 兼容性契约-BMAD.md I7。

- BMAD 流程偏好声明（AGENTS.md 第三块）可加严宪法义务，不可放宽；加严不构成宪法改动。
- 完整链口径（v1.4.0；v1.33.0 重钉批改写）：流程基座＝BMad 规划与交付全程（角色代理经文档引擎出规划文档→Sofia 建容器票→切片→计划→实施→审查→验收→回顾），vibe 补强层＝宪法四反射＋知识路由＋项目级四卡＋降级通道（设计稿 v1.3"目标与非目标"节目标 1＋"决策与失败分支"表；改动面经 v1.3 勘误补记）。

## 二、座位分配表

| 真相源 | 属主 | 载体 | 另一方消费方式 |
|---|---|---|---|
| 特性级需求/契约 | BMAD | 读位＝容器票（program／initiative／epic 各自的 `<type>-<slug>.md`：原子 EARS 需求、二值不变量、关键结果；下游 build 读票不读 sources）＋叶文件＋计划冻结块内的逐字追溯行。写位＝PRD（需求层裁定：不变量、需求、关键结果与量法的增改）与容器 memlog（切片层裁定）；写位到读位只有一条通道＝Sofia 的 SPEC 重渲染（I8 单写者） | 检查单语义经容器票的 `companions:` 引用注入（只引用不改写）；Spec Law 与可反驳需求互认。裁定流程＝裁定交写位属主落一次→对受影响的容器逐级跑 SPEC→replan 点名 covers 受影响的票→`tickets.py trace` 与 spec_lint 核；不手抄 PRD 措辞进票、不按措辞二次同步、不派纯抄写任务（记录三则见 开工范式「唯一事实源与入口规则」节） |
| 任务定义 | BMAD | ticket entry＋plan | DoR 五问/影响面/验证计划经 AGENTS.md 常驻指令约束计划撰写（`context:` 载 docs 路由清单；Boundaries 通道 full 路由专属，见本契约五节路由条；计划通道票由 plan 承载三行最小卡、另建执行记录卡承载执行期证据（三节替代执行；`bmad-build-auto` 票例外见三节）；起草核对习惯见十节） |
| 任务级执行进度 | BMAD | plan frontmatter `status`（权威）；board 派生 | 阶段简表读 status 与切片表（`tickets/tickets.toml`，纯文件事实） |
| 项目生命周期阶段 | 推导 | 阶段识别简表（下文） | 替代开工范式状态字段，仅作进度参考 |
| 完成证据 | 共治 | BMAD 门（Matrix Test Audit／Verification 节／step-04 verify-before-verdict）＋vibe 格式 | mark done 前置四元组核验（主张/证据/覆盖/未验证；多环境软件项目加环境四层）；`mark` 只写 plan、不把关——库的四元组前置核验是唯一的事前门；mark done 落位见四节；三态口径叠加于 Verification |
| 需求探索/规划文档 | BMAD | 角色代理经文档引擎产出的文档（文档是运行期唯一持久状态）；预承诺的探索运行散落在 `{output_folder}/`，建容器时收编 | vibe 补强经 AGENTS.md 原生加载进入代理上下文（返工四源问句、可反驳需求口径、界面先行三步——触及用户可见面时界面对齐件先于架构与 spec、经项目负责人确认后切票）；界面清单由当值会话写入 vibe 侧载体并被 BMAD 侧工件引用（所有权见二节界面先行注记）；Spec Law rule 5 与可反驳需求互认；触发＝决策卡初版后经前门 `bmad` 或当值会话推荐入口，产物经 `sources:` 收编进容器票 |
| 审查 | BMAD | lenses＋triage | 异源自备提示词仍可选（提示词全文见本契约六节）；宪法 lens 属 v2 |
| 项目级决策 | vibe | 决策卡（载项目级定向：档位、whole task、范式与顶层范围、单向门选型；一行一事＋指针，不记来源提交号与行数） | BMAD 无对应物；喂入约定＝档位与 whole task 作为交给代理的首条输入首行的文字事实（不依赖档位枚举透传）；单向门决策作为输入文本交给对应代理，代理记不记进自己的 memlog 由上游惯例定、不算第二份记录。决定的家＝它被定下的地方：在决策卡上定的以决策卡为家；代理产出的架构与技术选型以其决策记录为家（改决定＝新记录取代旧记录），在决策卡只留一行＋指针。需求层与切片层裁定不进决策卡（见「特性级需求/契约」行）。项目级定向的新决策由当值会话回写决策卡，代理技能不写 vibe 文件面 |
| epic 收口判定 | BMAD | bmad-retrospective 的三条硬规则（人的决定覆盖机器裁决；无人工决定且不达标的不得静默算通过；有未结票即 rejected，headless 也一样） | 回顾产物仍经登记卡通道单流入；库侧「收口事件」的文件信号口径见三节入口写入时机 |
| mock 登记 | vibe | mock台账 | BMAD 无对应物（R3 落点） |
| 经验回流 | vibe | 登记卡→LEDGER→PROMOTION | retrospective／record 产出物进登记卡通道单流入库 |
| 跨会话交接 | vibe | 交接卡 | 指向 initiative／plan／tickets；"最后可信版本"＝baseline_revision 或 commit |
| 知识规则 | vibe | docs/ 路由 | plan `context:`（实现者与评审者都加载；路由命中的 docs 清单由计划期写入，见十节映射增补④） |
| 常驻指令 | 共治 | AGENTS.md：宪法块在标记外（vibe 拥有）；标记内块由 bmad-project-context 管理 | 冲突处置＝宪法"报告冲突"义务；标记内外分割＝**写入者公约"安全分离"裁定的登记结论**（宪法高危触发"第二个写入者"的对表依据），两写者共守写前重读纪律 |
| 工作区隔离 | BMAD（v1.33.0 起设座） | 链接工作树共用主检出的 `_bmad/`，除非它自有；自身没有 `_bmad/` 时项目根解析为主检出 | vibe 侧义务两句：`AGENTS.md` 须入库跟踪；自身没有 `_bmad/` 的工作树里，BMAD 通道（项目根占位符、团队层规则文件）读到的都是主检出那份——分支间 AGENTS.md 的非宪法部分有差异时，先合主干再开工作树，或让工作树自建 `_bmad/` |
| 团队并发 | 预留（无座） | — | BMad 已有团队接口（已有多仓与工作树分层：越出项目根的相对路径回退主检出，会改动状态的 setup 与引导命令防误写跨工作树）但多人写入纪律未设计；触发器＝第二个真人加入，或单人多 worktree 并行成为实际负载，触发后立独立批设计 |

判据：每行唯一写入者，另一方只读或经官方扩展点注入。vibe 侧卡片之间的记录座位（权威位与指针写法）见 开工范式「唯一事实源与入口规则」节。
主副轨化注记：开工范式特性级工具为副轨——主轨＝BMad 规划与交付全程（角色代理＋文档引擎＋Sofia 票据树），副轨＝降级通道＋补强清单件。

界面先行注记（v1.22.0）：立项呈报首项判定是否触及用户可见面；触及则界面先行三步走完（开工范式「界面先行三步」）才进架构、spec 与切票。界面清单的所有权：由当值会话写入 vibe 侧载体（项目自定：epic 级任务卡附件或工程文档），不写 BMAD 侧工件区；BMAD 侧的票面、spec 与 plan 引用该载体，引用不改写；执行期回写仍在同一载体由当值会话进行。Sally（bmad-agent-ux-designer）在「全新交互范式」类型时必须跑，其余两类不强制；切票时后端票与前端票都只依赖契约，互不依赖。epic 级立项或开工提示词须载明本注记——v1.21.0 矩阵的首战即靠立项提示词明示才生效。

## 三、替代执行条款与阶段识别简表

BMAD 项目入口不存状态字段，由票据树与 plan 文件信号判读当前阶段（仅作进度参考，不与宪法阶段路由冲突停机；开工范式「一次只产出一个文档」的节奏约束仍适用）。00-项目入口.md 为瘦入口：现行文档指针＋定长骨架（当前状态一段／待办清单≤5／观察池≤8／批次历史指引句）＋写入者约定。

**任务卡的替代执行（v1.23.0；执行记录卡 v1.29.0）**：任务定义按通道分治（座位表“任务定义”行）。计划通道（有 plan 的票）：宪法边界节“动工前若无任务卡，先建三行最小卡（目标/影响面/验证方式）”由 plan 承载——目标＝Intent，影响面＝Boundaries & Constraints 与 Tasks & Acceptance，验证方式＝Verification；route＝oneshot 票照五节路由条退化承载（AGENTS.md 常驻指令＋Verification 节），即视同承载。承载不在位（full 票三节缺任一）仍须先补齐 plan，不得无承载动工。执行期证据落**执行记录卡**：计划通道票动工时建（项目根任务卡，一票一卡），承载验证轮次台账、verify 汇总行与失败片段、真实调用记录、实施期注记与执行期例外节；卡是其耐久载体，关键数字权威位按防假通过③落点唯一（首次落盘处），plan 的 Implementation Notes 只留一行指针；意图、冻结块、四元组与票级状态的权威位仍在 plan（四节），卡不参与阶段识别。`bmad-build-auto` 票例外（v1.38.0）：不建执行记录卡——建造运行一次跑完，执行期没有当值会话维护一张卡；本票的验证轮次与失败片段由 plan 的 Verification 节与 Review Triage Log 承载（上游座位见兼容性契约-BMAD I16），编排者台账逐票记一行补位。例外四要素——规则＝本段一票一卡；理由＝上述运行形态；风险＝库侧「一票一卡」读数在这类票上没有；补偿＝上游自带座位＋编排者台账行。例外四要素（规则／理由／风险／补偿）按偏离时期记：起草期与冻结块修订记该 plan 的 Plan Change Log，执行期记执行记录卡例外节；vibe 规则页凡称“任务卡例外节”处，计划通道票照此读。非计划通道（spike／bounded／三行最小卡）照旧走项目根任务卡，照便携口径。

入口写入时机（v1.23.0；v1.33.0 重锚）：容器票落盘（`<type>-<slug>.md` 在其容器目录内出现）、epic 收口事件、交接卡创建，三项必写；项目自设段级授权批次的可在段边界加写。ticket 级的 plan 转 `ready-for-dev` 与 mark done 不写入口——票级进度权威＝plan frontmatter `status`，入口指针行只列容器级。唯一写入者＝当值会话（BMAD 无执行控制者概念），与 SP 模式先例同。

收口事件是库侧的文件信号口径：该容器下每一片叶都有了归宿（done 或 dropped），且切片表里没有未建 plan 的条目；上游本身把关闭 epic 交给 Sofia 的收尾检查并由用户确认。

阶段识别顺序（自上而下取首个成立行；uv 可用时优先以 `tickets.py status` 确认票据树状态）：

| 现场信号 | 当前阶段 |
|---|---|
| 交接卡存在且"残留"首行标暂停 | PAUSED |
| 有活动 plan（status ∈ {ready-for-dev, in-progress, in-review, built, blocked}）或在工任务卡 | IMPLEMENTING |
| 有未结容器票（含未建 plan 的切片）或 `status: draft` 的 plan，且无活动 plan | PLANNING |
| 存在 `status: done` 的 plan，且无上述在工或未结信号 | DELIVERED |
| 无容器、无 plan、无在工任务卡（探索期探索产物散落 `{output_folder}/` 亦归此，经前门 `bmad` 续跑不重开访谈） | AWAITING_REQUIREMENTS |

说明：读取配置时若涉及个人层 `active_initiative`，交接卡顺带记明其取值以便跨会话复现；`blocked` 为叶级挂起仍属 IMPLEMENTING，项目级暂停由交接卡独占。

## 四、停机映射

- 完成证据为共治座位（座位表）：BMAD 门（Matrix Test Audit／Verification 节／step-04 verify-before-verdict）＋vibe 格式——mark done 前置四元组核验（主张/证据/覆盖/未验证；多环境软件项目加环境四层），在该 plan 内写一次（Verification 节或完成记录行），step-05 摘要一句指向该处、不重写（人读输出规则的白话摘要照附）；mark done 落位（v1.24.0）与前述核验结果同一次提交完成，另含两件：plan `status` 置 `done`；本票缺口与延期项已显式归票（既有具名票，或经 Sofia（bmad-agent-po）立新票）并在该 plan 留其 ref，deferred-work.md 条目与 plan 内 defer 记录不替代具名票。置 `done` 的决定权在用户（较上游加严）：人工点票经用户确认，非人工点票依事先授予的门批准或段级授权并记 Plan Change Log；由 build 运行之外的当值会话经 `tickets.py mark` 执行（依据见兼容性契约-BMAD I6），脚本无法运行时（仅 repo store）直接置 plan frontmatter、留痕并报告缺口；`bmad-build-auto` 票的落位见本节「`bmad-build-auto` 票的治理」条；三态口径叠加于 Verification 节；verify 取证的轮次按 docs/30-验收/防假通过.md③「验证分层与成本预算」——分层只改各层轮次，Matrix Test Audit 的审计面不变；本票各层轮次台账落执行记录卡（三节；`bmad-build-auto` 票落 Verification 节）；外部依赖层的 INCONCLUSIVE 覆盖行写入 plan Verification 节留痕，收口门补证。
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
- **`bmad-build-auto`**：使用 `<intent-contract>`，**不适用本节**；意图批准权威与置 done 落位见本节末「`bmad-build-auto` 票的治理」条。

**人工点票**：`ready-for-dev` 之前按用户输入起草；转 `ready-for-dev` 之后只有用户重谈（renegotiate）可改；会话、子代理与任何门不得代改。

**非人工点票**：转 `ready-for-dev` 之前门可修订 frozen 块，每次修订记 Plan Change Log；转 `ready-for-dev` 之后重新过门并记 Plan Change Log；门判据须在改动前登记并引用改动前 commit，不得由同一作者临场发明判据。

**判据**：任一 frozen 块改动须能回答三问——改前状态是 draft 还是 ready-for-dev；批准权威是人工还是门；Plan Change Log 条目在哪。三问答不出＝停机类。

**边界**：本节是对 `bmad-build` 的 `step-02-plan.md` 中 “only the human can change it” 一句的项目级覆盖（句子锚，不钉行号），不改 BMad plan-template 的 `reason` 字面；I2 承重节清单不变，V2 核对对象不变；V2 的 `reason` 核对是漂移检测，不是对 vibe 覆盖的验证。

**Plan Change Log**：首行记票型依据（人工／门／不适用）；本节覆盖 plan-template“Empty until the first bad_plan loopback”的默认——票型判定与门修订记录不因无 bad_plan 回环而省略。

**冻结块 renegotiate 解释权（实施期/起草后）**：段授权（非人工点票）语境下，renegotiate 允许当值行使，三要件缺一即停——Plan Change Log 留痕＋改动理由（同源授权/意图零变）＋收官呈报（收官摘要向用户呈报当值改动）。本条固化 A1.6/A1.8 实践（2026-11-17 两例由本条款追认合规）。

**Never/冻结条款验收现场突破三要件（验收时点）**：验收现场突破 Never 或冻结条款须经用户明示授权，三要件缺一即违规——用户明示授权留痕＋改动清单入 Plan Change Log＋重验档补全（verify 全绿＋用户复测）。与上条场景互斥：验收现场突破≠实施期当值行使，两场景不得混同适用（LEDGER 行 29＋行 44 并案）。

**`bmad-build-auto` 票的治理（v1.38.0）**：无人值守建造的 step-02 不设人工批准停点（上游规定本步不问不等），意图批准与置 done 改按下列两条；所依赖的上游座位见兼容性契约-BMAD I16：

- **意图批准权威**：票据树经用户批准即意图批准——`<intent-contract>` 在建造运行内只读。被用户点名（或切片时标 `plan_checkpoint`）的地基票另在计划就绪处呈用户一次：编排者以 `Halt after planning.` 调用，建造在计划就绪处停下（状态 `ready-for-dev`），用户看过后再续建。
- **置 done 落位三步**（三步齐备才可置 done）：①**写**——建造方会话（运行 `bmad-build-auto` 的会话）把完成声明四元组写进本票 plan 的 Verification 节并提交；②**核**——置 done 前编排者核验该节四元组与命令证据在位、frontmatter `deferred` 里仍成立的项与票面缺口已归具名票并在 plan 留 ref、三态口径已写入 Verification 节（归票与三态由点票收尾会话补齐，无具名票时经 Sofia（bmad-agent-po）立新票；点票收尾会话＝建造运行之外、负责收尾的会话）；③**置**——用户验收通过后，由该点票收尾会话经 `tickets.py mark` 置 done（脚本无法运行时照上文处置）。本票各层轮次台账落 Verification 节，执行记录卡例外见三节。

## 五、裁剪与例外

- 例外＝有记录的裁剪（同裁剪指南口径）：跳过语气为「必须」的底线规则时，记入任务卡例外节（计划通道票按偏离时期分期记，见三节替代执行），例外四要素＝规则／理由／风险／补偿；常规轻量化调整不记例外。
- oneshot/full 路由：遵上游 plan-template 注释，默认 auto 下 ≤100 行走 oneshot（不适用节直接删，不强制写 N/A），oneshot 时 DoR／影响面／验证计划由 AGENTS.md 常驻与 Verification 节承载。
- 计划长度：不设强制 `plan 体量` 字段与红门；超出 BMad plan-template 自带提示时，先删冗余、不删 I2 承重节，不得以“代行 Keep”替代门审。
- 裁定：R2 触发的非局部修改钉 `route = "full"`（full 专属通道，Boundaries(Always/Never) 节承载授权边界口径）。
- 提交分工：方法层工件（卡片/契约/入口）保存后立即 git 提交（提交到当前分支）；代码与 BMad 工件的提交时机遵 plan Boundaries；两类规则各自适用、互不豁免。
- **软引用降级（通用）**：①任何技能运行中引用未安装的技能/模块时——禁止静默跳过或虚构调用（R3：fallback 必须留痕）；②向用户报告缺口（来源技能/所缺件/用途）；③出路三选一：已装等价路径（经前门 `bmad` 按已装件推荐）／经用户批准补装（R4 新依赖门，装后轻量核验留痕）／记问题登记卡（复发≥2 上会）；④同一条款覆盖三种形态：跨模块引用、上游新增引用、契约断裂后的降级便携模式。上游安装文档载明部分技能会提示用 `npx skills add` 安装缺失的技能；较这个自带处理，本条多出两项义务：补装先经用户确认、留痕。渊源＝裁剪指南"工具或 Skill 入口失效时报告缺口，可在授权范围内用明确的等价步骤替代，不能虚构调用成功"＋宪法 R3。

## 六、审查与异源

- 任务审查与终审照 BMad（lenses＋triage；座位表"审查"行）。
- 审查输入的改动面清单按 docs/20-实施/代码规则.md「改动面清单（审查与提交前）」取并集（diff 文件清单＋未跟踪新件）。
- 评审工具分界（v1.23.0 勘误；v1.33.0 对上游 v7.2.1 复核：step-04 对 bmad-code-review 零提及）：实施内嵌审查＝bmad-build step-04 自带的 lens 与 triage（I9；step-04 不调用 bmad-code-review）；bmad-code-review＝用户点名时对既有代码变更跑的独立审查技能；diff／PR／工件独立评审＝bmad-review——防工具误指与用法分叉。
- 异源加座为按条件启用项：档位＝企业级或涉单向门变更，终审跨 harness 独立跑一遍，用下方
  自备提示词；无法安排时在任务卡例外节记录"异源不可得"。
- 宪法 lens 属 v2；对上游既有审查视角的覆盖件，先入兼容性契约-BMAD 不变量清单（现有三件见 I15）再落。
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

## 九、降级

- 宪法＋路由＋阶段识别简表照常工作（推导输入为文件存在性与文件内容，工具中立）。
- 执行恢复以 git log＋plan status＋交接卡为进度源；board 为派生物，不作权威进度源。
- 新工作走任务卡通道（非计划通道）。
- BMad 版本不可知（无 BMad 会话）时按 兼容性契约-BMAD.md 基线行版本执行知识层，并在入口标记待重验。

## 十、计划起草核对习惯与模板增量映射

起草计划时保持五项核对习惯（留习惯、去强制留痕与关键词机检；未命中项直接跳过、不要求写 N/A，不覆盖上游 `oneshot` 删节规则；项目若需防代码锚漂移，优先走项目侧轻脚本）：

1. **事实断言先亲核**：计划内关于既有代码的否定式、唯一性、调用链、接口语义与行号断言，成文前用 grep 或读码实核。
2. **清单与禁区二次核**：共享清理面追加成员核锚粒度（前缀族优先）；列举式清单对全集 grep 对账，并确认成员未撞禁区。
3. **前票阻断回查**：回查同域前票 Plan Change Log 的 BLOCKER/RISK，避免重踩已知坑。
4. **校准清单对源**：自称“校准版/全量版”的清单逐项对源，两源合并只称合并稿。

**计划模板映射增补（v1.33.0；上游 v7.2.x 计划模板增量，骨架未变）**：①Intent 节新增逐字追溯行——把叶票的需求、不变量、关键结果编号原样抄入；②边界矩阵每行须追溯到需求、不变量或关键结果编号；③验证节默认跑覆盖改动文件的最窄测试、全量只在项目指令要求时跑——Verification 节写明本票因果层命令与是否触发收口门；④`context:` 由实现者与评审者共同加载，计划期写入 docs/ 路由清单的义务不变。

来源：完整链设计稿 v1.3（superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md）；十节来源＝superpowers/design/2026-11-07-晋升批二-计划起草亲核纪律-设计稿.md；界面先行注记与断言核改写＝superpowers/design/2026-11-24-批二十二-界面先行与验证分层批-设计稿.md（beacon 证据见该稿与 LEDGER 行10）；任务卡的替代执行、入口写入时机、四元组单一载体与体量修剪＝superpowers/design/2026-11-25-批二十三-治理与修剪批-设计稿.md；执行记录卡＝superpowers/design/2026-12-04-批二十八-承批核验条款批-设计稿.md；v1.33.0 重钉＝superpowers/design/2026-12-07-BMAD-v721重钉批-设计稿.md；v1.38.0 防护定制入约与 `bmad-build-auto` 票治理＝任务卡/2026-12-20-BMAD防护定制与build-auto两句半-条款稿.md
