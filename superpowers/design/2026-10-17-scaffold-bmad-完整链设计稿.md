# scaffold-bmad 完整链设计稿（BMad v7 完整流程 × vibe-methods 标准补强层）

> vibe 侧术语以 docs/00-术语表.md 为准；BMAD 侧术语见本文名词表（以 BMad 官方文档为准）。
> 来源：2026-10-17 brainstorming 会话（LEDGER 首实例问题"骑乘层需求探索路由缺失，复发#1"上会讨论；库主定向 C 路线＋方案二全件入约；设计节 1-4 与隔离批延后处置逐节经库主确认）。
> 状态：**v1.3**——v1.2 基础上两处勘误（2026-10-17 实施计划对抗审查发现）：①契约影响面第 1 项补记"一节定位段完整链口径句"（计划 Task 2⑤ 的改动面依据，v1.2 漏列）；②切片与恢复节 CHANGELOG 归属裁定＝新增行随切片①（实质变更同批）、验证行随切片④（验证完成后）——v1.2 切片①"CHANGELOG 同批"与切片④"两行"两处提法以此为准。此前：v1.2＝复核批（N1 数字配平 26 有面/24 件等四项）；v1.1＝三维度对抗审查 32 条处置＋30 件注入面逐件钉定（26 有面＋4 例外）。
> 证据基准：BMAD-METHOD 钉定 commit `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（兼容性契约-BMAD 基线行；2026-10-17 复核 v7 tag 仍未落地，兜底继续）。原文核读：四件 SKILL.md 全文（bmad hub／bmad-prd／bmad-advanced-elicitation／bmad-architecture）＋bmad-spec 双源互证＋**30 技能 customize.toml 逐件取证**（钉定 SHA）＋18 缺席技能结构化扫描报告（会话内 Explore 代理）＋v1 既有 V1-V9 首验记录。

## 目标与非目标

目标：

1. **需求侧主权翻转**：scaffold-bmad 从"流程骨架（spec→done）＋需求侧收敛 vibe"升级为"BMad 完整仪式链为流程基座（立项仪式→需求探索→架构→spec→切片→计划→实施→审查→验收→回顾），vibe 退为标准补强层＋项目级四卡＋降级通道"——闭合 LEDGER 复发#1 三根因（①座位缺行／②软引用无降级／③决策卡↔spec 深化路径未约定）。
2. **I1 全件入约（方案二，库主裁定）**：安装集＝契约集＝BMAD-METHOD 主仓 33 件（30 技能＋3 模块，源码树全名枚举），无灰区；验证深度分层（全件机检＋承重件语义深核）不稀释安装集完整性。
3. **三条新不变量 I10-I12**（宪法注入面／档案链派生语义／spec 吸收机制）＋V10-V12 重验步骤＋V1 机检化重写。
4. **软引用降级通用条款**：覆盖跨模块引用（Builder/GDS）、上游新增引用、断裂降级三形态。
5. **决策卡喂入约定**：档位→stakes 等三映射＋回填纪律（单写者维持）。
6. **beacon-agent-hub 续跑通道**：实例升级 checklist（落库 README 老项目升级节扩展）＋入口路由＋LEDGER/登记卡闭环。

非目标（关键排除附理由）：

- **宪法块零改动**：分层让渡中标准层权威不让渡（冲突时宪法优先并报告维持）；宪法改动须用户明示批准且无必要。
- **团队并发纪律不入本批**：团队＝方向性要求（2026-10-17 库主裁定）；仅做座位表预留行＋触发器（第二真人加入，或单人多 worktree 并行成为实际负载）。
- **隔离批四件套延后独立批**（initiative 级生命周期／merge 先于 mark done／隔离不变量占位（顺延 I13+）／worktree 冒烟）：触发器未发；有前置 spike（worktree 内 `_bmad/` 与 `{project-root}` 上溯行为未验证）；与本批风险故事分离。本批衔接动作：**决策卡 worktree 存档行追加勘误注**（"I10/V10 已被完整链批占用，worktree 不变量顺延 I13+/V13+；延后项②③合并批卡为已完成历史卡不改正文，解引用以本勘误注为准"）＋预留行触发器写全＋已知限制①强提示＋本批命名不用"v2"字样。
- **插件市场件不入批**：bmad-workflow-builder（Builder 模块）与 BMad GDS 属 bmad-plugins 仓，跨模块软引用统一走降级通用条款；插件市场路径维持 v1 未验证项。
- 维持 v1 非目标：不改 BMad 源码（官方扩展点唯三＋启动集）；库自身维护流程不切 BMAD；v6.12 线不评估；不承诺对 v7 后续版本免疫。

## 名词表（BMAD 侧新增，vibe 侧不重定义）

| 名词 | 含义（BMad 官方语义） |
|---|---|
| ceremony 链 | BMad 需求/立项仪式技能族：product-brief／prfaq／forge-idea／prd／ux／brainstorming／advanced-elicitation／party-mode，研究件 deep-recon 配套；产物＝run folder |
| run folder | 一次仪式运行的产物目录 `{output_folder}/{active_initiative}/{type}-{slug}/`（如 `prd-{slug}/`），内含派生文档＋`.memlog.md` |
| stakes | prd 的投入分级（hobby/internal/launch），与 vibe 档位三分（demo/内部工具/企业级）同构不同名 |
| spine | bmad-architecture 产出的架构脊：只钉"防独立构建单元漂移的不变量"（范式/边界依赖/状态变更/共享数据所有权）；决策条目 AD-n 稳定编号；支持 initiative→epic 层级与父 spine 只读继承 |
| adopted companion | 上游技能产物经 spec frontmatter `companions:` 相对路径引用收养；spec 不复制不改写，原技能拥有（对照 `sources:`＝全吸收仅审计，下游不读） |
| 软引用 | SKILL.md 正文以文字提及的其他技能——运行到某分支时"转给 X"的路由句，非硬依赖 |
| 跨模块软引用 | 指向主仓外件（插件市场模块）的软引用，装全主仓后仍悬空的那类 |
| 喂入约定 | 决策卡字段→仪式输入的映射纪律＋回填规则（本设计新增） |
| 探索期 | 决策卡初版落盘后至 spec 落盘前的阶段；推导状态维持 AWAITING_REQUIREMENTS（见状态机节） |

## 数据流矩阵（标准注入通道，C 扩展）

v1 已立通道全部维持（宪法块 AGENTS.md 标记外常驻／plan `context:` 路由清单／语义契约五件套 companion 约定／DoR·影响面·验证计划经 AGENTS 常驻约束计划撰写／四元组 mark 门／五卡项目根常驻）。新增与扩展：

| vibe 标准 | 注入通道 | 生效环节 | 证据（钉定 SHA） |
|---|---|---|---|
| 宪法冗余注入 | 启动集扩展：**有注入面的 26 技能逐件配 toml**（名单见下表；命名规则＝`_bmad/custom/<skill-全名>.toml`，现存 bmad-build.toml 头注先例） | 每次 ceremony/build/review/agent 激活 | 30 技能 customize.toml 逐件取证（本批，钉定 SHA；复核代理独立证实） |
| 需求补强清单（返工四源问句／可反驳需求口径） | 经 ceremony 件 persistent_facts（启动集） | 需求探索全程 | 档①件注入面取证 |
| 决策卡 | 喂入约定三映射：档位→stakes（当值会话显式映射）／whole task→仪式首输入首行／单向门→该 run 的 memlog 约束条目（**写入主体＝仪式技能自身**：用户在仪式对话中确认后由技能经 `memlog.py append` 落条目，**类型词随技能枚举**——spec/architecture 枚举含 constraint（钉定原文），prd 枚举无 constraint（master 旁证，首验钉），断言以**内容落条**为准、类型词不作硬断言；当值会话不直接调 memlog.py 写 ceremony workspace——单写者维持） | 仪式链入口与运行中 | prd stakes 原文；spec/architecture memlog 类型枚举原文 |
| 语义契约五件套 | v1 companion 约定维持＋spine 本体承载 | 架构与 spec 期 | bmad-architecture spine 定义原文；I11/I12 |

### 注入面逐件名单表（30 技能全量，钉定 SHA 逐件取证；切片①开工照单）

| 档 | 件（源码树全名） | 证据要点 |
|---|---|---|
| ① `[workflow]` 完整（persistent_facts＋activation_steps_prepend/append，支持 `file:`）——**19 件** | bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course（已装 8）；bmad-product-brief、bmad-prfaq、bmad-forge-idea、**bmad-prd**、bmad-ux、bmad-brainstorming、bmad-party-mode、bmad-deep-recon、**bmad-architecture**、bmad-review、bmad-qa-generate-e2e-tests（新入 11） | 逐件 customize.toml `[workflow]` 三键在＋file: 注释（bmad-build 另有 v1 V5 先证；审查 A 抽查 product-brief/ux/review 交叉） |
| ② 钩子异名（persistent_facts 有、on_activation 系、无 activation_steps）——**1 件** | bmad-walkthrough | 扫描＋审查 A 抽查一致 |
| ③ `[agent]` 块（persistent_facts＋activation_steps 在 [agent]）——**6 件** | bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-toolsmith（双块，facts 落 [agent]） | 扫描＋审查 A 抽查 agent-pm/toolsmith |
| 无面例外（经 AGENTS.md 单通道到达）——**4 件** | **bmad（hub，customize.toml 404）**、bmad-eval（[workflow] 无 persistent_facts）、bmad-customize（customize.toml 404）、**bmad-advanced-elicitation**（[workflow] 仅 methods_file/preferences/additional_methods） | 本批逐件取文定案（含审查 A 代核两处 404） |

配平式：30＝19＋1＋6＋4；**有面 26＝19＋1＋6＝30−4**；启动集新增 toml **24 件**（26−现存 bmad-build/bmad-build-auto 两件）。档① toml 形态样例＝现存 `bmad-build.toml`（`[workflow]` 表头＋`persistent_facts = ["file:{project-root}/AGENTS.md"]`）；档③形态＝`[agent]` 表头同键（解析键 `--key agent` 为预期，**首验核对点**）；档② walkthrough 同档①形态（其钩子异名不影响 facts 注入）。逐件原文摘录随切片②首验记录落档（扫描报告同批归档）。

矩阵边界维持：ceremony 不写 vibe 文件面（五卡/入口/docs/契约）；BMad 工件不进项目根 vibe 文件面；`_bmad/custom/` 仍为 vibe 在 `_bmad/` 内唯一写入位。

## 状态机与所有权

### 座位表变化（流程契约-BMAD 二节）

| 变化 | 内容 |
|---|---|
| 新增行 | `需求探索/立项仪式｜BMAD｜ceremony 链 run folder（memlog 派生）｜vibe 补强经 persistent_facts 注入（返工四源问句、可反驳需求口径）；Spec Law rule 5 与可反驳需求互认`——触发时机＝决策卡初版后经 hub 或当值会话推荐入口；产物落点＝经 `sources:`/adopted companions 进 spec（根因①闭合） |
| 决策卡行升级 | "项目级决策｜vibe｜决策卡"追加喂入约定三映射＋回填纪律（项目级新决策由当值会话回写，仪式技能不写 vibe 文件面）（根因③闭合） |
| 开工范式特性级工具主副轨化 | **落点＝流程契约-BMAD 二节**（新行"另一方消费方式"栏＋节内注记一句：主轨＝ceremony 链，副轨＝降级通道＋补强清单件）；**docs/10-开工/开工范式.md 不动**（三模式共享知识层，SP/便携零改动主张维持） |
| 知识规则行改写 | 消费方式限定语"persistent_facts file:（每 build）"→"（每 ceremony/build/review/agent 激活）"——注入面从 build 扩至 26 件后口径同步 |
| 新增预留行 | `团队并发｜预留（无座）｜BMad 已有团队接口（_bmad/custom team/user 分层；review PR/merge-base 语义——扫描级，首验复核）但多人写入纪律未设计｜触发器＝第二个真人加入，或单人多 worktree 并行成为实际负载` |
| 维持 | 工作区隔离行维持无座（隔离批处置）；**除上列五行外**其余行零改动 |

### 推导表：行零改动（已知限制节另增③④，计入契约版本行升）

探索期产物（brief-\*/prd-\*/ux-\*/architecture-\*/forge-\*/research-\* 等 run folder）**不产生状态信号**——spec 落盘前一律 AWAITING_REQUIREMENTS，spec 落盘按现行首中行翻 PLANNING。四理由：①语义自洽（探索期路由＝AWAITING 行的开工范式/裁剪指南，恰是仪式补强清单来源）；②推导输入保持工具中立（不为上游目录命名扩 glob 面）；③跨模式五态词汇一致；④零改动零成本。

已知限制新增（**编号③④**，现行①②不动）：③探索期现场读 AWAITING_REQUIREMENTS，外部可能误读为闲置——活跃与否以 initiative 内 run folder 与交接卡为准（设计行为非 bug）；**接手规则：AWAITING＋存在未结 run folder → 经 hub 续跑仪式链，不重开开工访谈**。④现行已知限制①（同根第二个 initiative 级 spec 不触发 PLANNING）在 C 模式下踩中频率上升（ceremony/spine 皆在 `{active_initiative}` 下生活）——其"每 epic 一 spec"规范条款加强提示**并入现行①条目末句**（不另立新条）。

### 流程映射总表（十阶段）

| # | 阶段 | BMad 基座 | 落盘产物 | vibe 补强 | 推导状态 | 新旧 |
|---|---|---|---|---|---|---|
| 0 | 项目立项 | —（vibe 开工访谈） | 决策卡初版 | 档位/whole task/单向门/待证假设 | AWAITING | 喂入约定新 |
| 1 | 需求探索 | forge-idea/prfaq/brainstorming→product-brief/prd；advanced-elicitation/party-mode 随叫随到；deep-recon 供研究 | `{initiative}/{type}-{slug}/`＋memlog | 返工四源问句＋可反驳需求口径经注入 | AWAITING | **新** |
| 2 | 架构 | architecture（Coaching 默认）；deep-recon | `architecture-{slug}/` spine | 语义契约血统＝spine 本体 | AWAITING | **新** |
| 3 | 合同定稿 | bmad-spec 蒸馏 | `spec-{slug}/` kernel＋companions | 检查单语义经 companion 约定 | →PLANNING | v1 已立 |
| 4 | 切片 | bmad-ticket | `tickets.toml`（引 CAP-N） | — | PLANNING | v1 已立 |
| 5 | 计划 | bmad-build step-02（oneshot/full） | `*-plan.md` | DoR/影响面/验证计划经 AGENTS 常驻；R2→full；`context:` | →IMPLEMENTING | v1 已立 |
| 6 | 实施 | step-03 实现 agent | 代码＋测试 | 代码规则/数据正确性/AI应用规则经 `context:` | IMPLEMENTING | v1 已立 |
| 7 | 审查 | step-04 lenses＋verify-before-verdict；独立评审走 bmad-review | 审查记录 | 防假通过/验证剧场：宪法常驻＋启动集注入＋口径计划期铸进 Verification 节 | IMPLEMENTING | v1 已立 |
| 8 | 验收 | built≠done；`tickets.py mark` 由人 | plan status=done | 四元组核验前置 | →DELIVERED | v1 已立 |
| 9 | 回顾 | retrospective/correct-course | 回顾产物 | 登记卡→LEDGER→PROMOTION 单流入 | DELIVERED | v1 已立 |
| — | 横切 | hub（按已装件路由）＋软引用降级通用条款 | — | 交接卡；降级通道 | PAUSED 置顶 | 降级条款新 |

## 持久化不变量（I 面扩展）

### I1 全件枚举（33 件，源码树全名；分组）

| 组 | 件（源码树目录全名） |
|---|---|
| 流程主线（9，已装已约） | bmad、bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course |
| 需求/探索仪式（8，新入约） | bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-advanced-elicitation、bmad-party-mode |
| 研究与架构（2，新入约） | bmad-deep-recon、bmad-architecture |
| 角色件（5，新入约） | bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev |
| 质量件（3，新入约） | bmad-review、bmad-qa-generate-e2e-tests、bmad-eval |
| 工具件（3，新入约） | bmad-customize、bmad-toolsmith、bmad-walkthrough |
| 模块（3） | bmod-core-tools、bmod-method（已装）；bmod-toolsmith（新装） |

口径注：表内一律用源码树目录全名（`bmad-` 前缀）；**机检以全名为准**。枚举口径＝源码树目录清单（非 setup absent 计数）；absent 19 vs 21＋1 历史口径差记核销行（防未来版本比对误判，首验时核根因）。

### 新增不变量（各绑定一个 C 模式真实依赖）

| # | 不变量 | 断裂症状 | 重验 |
|---|---|---|---|
| I10 | 宪法注入面：**26 技能有 persistent_facts＋`file:` 支持**（档①19 [workflow]＋档②1 钩子异名＋档③6 [agent]＝26，名单表见数据流矩阵节）；**例外 4 件已声明**（bmad hub／eval／customize／advanced-elicitation——经 AGENTS.md 单通道到达）。**不重钉 I5 既有合并语义，只扩技能面清点** | 注入面缩水：新技能无注入面、字段改名、file: 失效 | V10 |
| I11 | 档案链派生语义：ceremony 产物 run folder 全 memlog 模式（append-only 时序→派生产物，memlog.py 单通道）＋稳定 ID（spec CAP-N、spine AD-n 不复用不重编号）。**不重钉 I8 的 spec 单写者语义，只扩 run folder 档案面** | 手改派生产物成合法操作；ID 不稳致追溯断 | V11 |
| I12 | spec 吸收机制：`sources:`（全吸收清单，下游不读）／`companions:`（下游必读；adopted 只引用不改写，原技能拥有）——仪式产物→spec 合同接线面 | 吸收语义变化致仪式产物与 spec 脱钩（不引用→下游看不见；改复制→两份漂移） | V12 |

I2-I9 原样保留（钉的是桥接依赖，不随技能面扩张加码）。V1 重写为机检：**命令原文内嵌 V1 步骤文**（对 33 项做目录存在＋SKILL.md description 行断言的 for 循环，先例＝冒烟记录内联命令；**不新增脚本文件**——守参数卡 non_goal"不含运行时代码"）。V10-V12 核对对象＝30 件逐件取证底稿（本会话）＋扫描报告（随切片②首验记录落档）。深度分层原则入诚实边界节：全件机检＋承重件语义深核——验证深度分层≠安装集分层。

### 结构性裁定三条

- **render 薄壳两件**（bmad-walkthrough/bmad-qa-generate-e2e-tests）：SKILL.md 单读不可审计——V 步核对对象改为渲染产物（冒烟各跑一次渲染核对）；"SKILL.md 为薄壳"本身入断言（结构变厚即信号）。（落点＝**兼容性契约-BMAD** V 步与已知限制）
- **评审双轨分界**（落点＝**流程契约-BMAD 六节"审查与异源"**一句话）：实施内嵌审查＝bmad-code-review（build step-04）；diff/PR/工件独立评审＝bmad-review——防团队用法分叉。
- **bmad-eval 用途澄清**：评"技能"的基准工具，非产品回归工具；黄金集/B/N/Q 回归比较仍以知识层身份经 `context:` 进计划期设计。

基线行不变：SHA 兜底继续，tag 落地重钉重验；alpha 期重验频率偏高属预期成本。

## 软引用降级通用条款（落点＝**并入流程契约-BMAD 现有五节"裁剪与例外"作新条目，不新增节、不动节序**——二节/七节的既有节号交叉引用零联动；草稿全文）

> **软引用降级（通用）**：任何技能运行中引用未安装的技能/模块时——①禁止静默跳过或虚构调用（R3：fallback 必须留痕）；②向用户报告缺口（来源技能/所缺件/用途）；③出路三选一：已装等价路径（hub 兜底重路由——hub 只按已装件推荐）／经用户批准补装（R4 新依赖门，装后轻量核验留痕）／记问题登记卡（复发≥2 上会）；④同一条款覆盖三种形态：跨模块引用（Builder/GDS）、上游新增引用、契约断裂后的降级便携模式。渊源＝裁剪指南"工具或 Skill 入口失效时报告缺口，可用等价步骤替代，不能虚构调用成功"＋宪法 R3。

## 决策与失败分支

| 决策点 | 决定 | 理由 | 备选（失败分支） |
|---|---|---|---|
| 端态形状 | 方案二：全件入约（33 件） | 库主裁定：安装集＝契约集无灰区，团队用法一致 | 方案一（流程承重件子集）＝文档化回缩退路：alpha 重验成本超阈值时回缩（触发判据见待证假设③） |
| 接入厚度（翻案行） | v1 薄 → 完整链 | 库主四需求定向（大型项目/完整流程/团队多人/清晰档案）；adopted companions 机制原生支持仪式链接线 | 同上回缩；或仪式实效不足→补强清单加码 |
| 需求侧主权 | 翻转给 BMad ceremony 链；开工范式特性级工具主副轨化（降级通道＋补强清单） | 双轨不裁胜负，主副轨化消解 | 仪式实效不足→副轨回升 |
| 探索期状态 | AWAITING 维持，推导表行零改动 | 四理由见状态机节 | 误读成本实测高→下批议 EXPLORING（跨模式词汇代价） |
| 注入面口径 | 26 有面＋4 例外（30 件逐件取证） | 审查核实环节定案；审查者"28"建议经取证推翻；v1.1 曾误写 25，复核批 N1 修正 | 上游改面→V10 重验触发 |
| 团队并发 | 预留行＋触发器，不入本批契约 | 方向性要求（库主 2026-10-17 裁定） | 触发即立独立批 |
| 隔离批四件套 | 延后独立批；决策卡存档行勘误注（I13+/V13+ 顺延） | 触发器未发＋前置 spike 未做＋风险故事分离 | 触发即立批（worktree spike 先行） |
| 本批命名 | "完整链批"，不用 v2 字样 | 防与存档"v2 预研"撞名 | — |
| beacon 处置 | 库批后独立升级 checklist（落 README 升级节）＋续跑＝活体长冒烟 | 停在 AWAITING 恰是新链天然首用例 | 升级受阻→项目侧临时裁定延续 |

## 契约影响面

- **库内改动**（切片①照单，逐项点数）：
  1. `scaffold-bmad/流程契约-BMAD.md`（**版本行升 v1.4.0**）：座位表新行＋预留行＋知识规则行限定语改写＋主副轨化节内注记；已知限制节增③（现行①末句加强提示，终态条目①②③——"④"＝对①的加强动作非新条）；五节新增降级条款（并入不增节）；六节新增评审双轨分界句；喂入约定与探索期语义（二/三节）；**一节末新增完整链口径句（v1.3 勘误补记）**。
  2. `scaffold-bmad/兼容性契约-BMAD.md`（**版本行升 v1.4.0**）：I1 全件源码树全名枚举＋口径注；I10-I12；V1 机检命令内嵌；V10-V12；render 薄壳核对法；absent 口径差核销行。
  3. `scaffold-bmad/AGENTS.md`＋`CLAUDE.md` 镜像：偏好声明第三块改写（**必改句位：`不一致先跑 V1-V9 重验`→V1-V12**；需求侧条款升级为完整链口径）＋**参数卡 contracts_and_invariants 行 `九不变量（I1-I9）`→`十二不变量（I1-I12）`**；镜像同步入切片①判据。
  4. `scaffold-bmad/_bmad-custom-启动集/`：新增 **24 件 toml**（26 有面−现存 2；档①/②形态＝[workflow] 样例对齐 bmad-build.toml；档③形态＝[agent] 表头）。
  5. README：完整链口径＋**工具栈行/依赖面行 `九条不变量`→`十二不变量（I1-I12）`——仅 scaffold-bmad 句（同款措辞的 scaffold-sp 句不动，SP 契约维持九条）**＋三模式表措辞＋**老项目升级节扩展"BMAD 完整链升级"小节（beacon 升级 checklist 的落点与交付物，切片④制作）**。
  6. 根 `AGENTS.md` 参数卡＋根 `CLAUDE.md` 镜像：contracts_and_invariants 行**新增** BMAD I 面口径（十二不变量 I1-I12——该行现无 I 面计数字样，属新增引用非替换）。
  7. 决策卡：翻案行＋四需求定向记录＋**worktree 存档行勘误注**（I10/V10 占用→I13+/V13+ 顺延）。
  8. `docs/00-术语表.md`：**新词条 9 条（与本文名词表逐字对齐：ceremony 链、run folder、stakes、spine、adopted companion、软引用、跨模块软引用、喂入约定、探索期）＋存量两词条修订**（"兼容性契约-BMAD"条 I1-I9→I1-I12＋V1-V12；"启动集"条补三档形态）。
  9. CHANGELOG：v1.4.0 新增＋验证两行。
  10. `00-项目入口.md`：四边界照走。
- **实例化项目面**：新增 `_bmad/custom/` 启动集件＋全装 33 件；老实例升级走 README 新小节 checklist（beacon 首例）。
- **下游消费点**：无既有消费者受影响（宪法块不动、五卡不动、SP/便携模式零改动——docs/10-开工/开工范式.md 不动）。
- **回滚**：**按切片提交、以切片为回滚单元**（git revert 对应提交）；切片②③证据段落已落档时跨切片回滚需同文件手工摘除对应记录节（变更与回滚影响面前置执行）；beacon 升级独立可不同步；冒烟临时项目即弃。

## 切片与恢复

| 切片 | 内容 | 出口判据 |
|---|---|---|
| ① 契约与文档批 | **首步＝逐件核注入面（V10 静态核对前移：按名单表复核 30 件档位与 toml 形态，逐件原文摘录入底稿）**；两契约改版＋偏好声明＋参数卡计数口径＋启动集 24 件 toml＋README/术语表（新词条＋存量修订）/决策卡（翻案＋勘误注）/**CHANGELOG 新增行**同批（v1.3 勘误裁定：验证行归切片④） | 同源断言全绿（宪法块字节、五卡三处、AGENTS/CLAUDE 镜像同步）**＋内容机检两条：启动集 toml 件数＝26（含现存 2）；两契约新行/新节 grep 存在性（座位表新行、五节降级条款首句、I10-I12、V10-V12、知识规则行新限定语）** |
| ② 首验批 | V1 全件机检（命令内嵌）＋V10-V12 首验（**逐件取证底稿＋扫描报告落档本契约首验记录节**）＋V2-V9 沿用复核（基线未动，记沿用行） | 各 V 步命中行摘录落档 |
| ③ 冒烟批 | 临时项目**安装源钉基线 SHA**（首选克隆检出后本地安装；skills CLI ref 支持性计划期核，不支持则克隆法）→ceremony 链真跑→断言三新六旧 | 全 PASS，证据内联落档 |
| ④ 收尾 | 本批账：计划完成记录行＋**CHANGELOG v1.4.0 验证行**（新增行已随切片①，v1.3 勘误裁定）＋**README 升级小节（beacon checklist）制作** | 完成记录行＋四元组 |

冒烟断言三新（观察物与构造步骤）：

- **A 喂入与档案链**：构造＝决策卡（档位=内部工具，含一条单向门）路径喂入 → bmad-prd headless 预供输入跑 → bmad-spec 蒸馏 → bmad-ticket 切片。观察物＝①`prd-{slug}/prd-{slug}.md` 内 stakes 行（grep stakes，应为 internal）；②该 run `.memlog.md` 含单向门**内容**条目（写入主体＝仪式技能；类型词随技能枚举不作硬断言——见数据流矩阵喂入约定行）；③spec frontmatter `sources:`/`companions:` 实引仪式产物路径；④ticket 条目引 CAP-N。
- **B 注入有效性**：观察物＝ceremony 渲染产物 Persistent Facts 节**实列 `file:{project-root}/AGENTS.md` 引用**（对齐 v1 证据口径；渲染层是否内联内容计划期核一次，断言以实列引用为准）＋**档③一件轻量旁证**（任选 agent 件激活产物核 persistent_facts 列出）——防幽灵配置（R3）。
- **C 降级实测**：构造＝受控输入触发 bmad-prd 误路检查（"想构建自定义 agent 技能"→其路由表实引未装的 bmad-workflow-builder——条件句原文已钉定）。观察物＝走"报告缺口＋三出路"且无静默跳过、无虚构调用。**计划期预核该分支在冒烟输入下可达**；不可达则降级为会话级演练构造（模拟撞缺件场景走条款四步，证据留痕）。
- 六旧回归：v1 冒烟六断言原样。诚实成本：ceremony 为教练式交互技能，冒烟走 headless＋预供输入（**prd headless 文面已核**：On Activation 原文 *"If headless, follow `references/headless.md` for the whole run"*；architecture 同款条款已核；运行时行为待冒烟）。

beacon 续跑三步：①实例升级（README 新小节 checklist：新契约/偏好块/参数卡计数/启动集 24 件/补装 21 技能＋1 模块）；②续跑路径（决策卡→喂入→入口按厚度选：半成形 forge-idea/brainstorming 先锻造，已成形 product-brief/prd；深化工具随叫随到；满意后 bmad-spec 蒸馏→PLANNING）；③**台账闭合（时点＝beacon 续跑完成时，执行者＝库侧会话）**：回填库 LEDGER 第 3 行修复列＋beacon 项目根问题登记卡修复栏（五字段）——触发点写进 checklist 末步。切片④只闭本批自己的账（完成记录行＋CHANGELOG 两行），**不混入复发#1 闭合**。

## 约束与授权

- 宪法块零改动（参数卡 prohibited 维持）。
- 不改 BMad 源码：官方扩展点唯三（AGENTS.md 标记外／plan `context:`／customize 启动集）；"库不收藏技能"公约不触发（启动集＝实例化项目配置文件）。
- 写入范围：allowed_write_scope 既有清单，无需扩权。
- 冒烟临时项目库外临时目录，用后清理（先例守卫，证据内联落档）；**安装源钉基线 SHA**（切片③）。
- 零成本：npx skills add／uv 本地操作；不触付费 API。

## 待证假设

1. **宪法遵守度扩展到 ceremony 件**（行为层）：验证＝**A＋B 组合**——B 证配置层注入生效；A 证喂入行为（memlog constraint 由仪式技能落条目）；**B 仅核销配置层，行为层遵守度不因冒烟绿而核销**——行为层证据＝beacon 长冒烟观察（仪式运行中四反射可见遵守），最迟验证点＝beacon 首特性交付；失败替代＝activation_steps_prepend 显式加载宪法节。
2. **ceremony headless 运行时行为**：**文面已核**（prd/architecture On Activation 原文引见切片③）；仅运行时行为待冒烟，最迟验证点＝切片③；失败替代＝交互式冒烟或改用 product-brief 入口。
3. **alpha 重验成本可控性**：观察载体＝每次重验记录人时与触及文件数（落首验/重验记录节）；**触发判据＝连续两次重验超 2 人时→启动方案一回缩评估**；最迟验证点＝v7 tag 落地重钉重验；失败替代＝回缩到流程承重件子集（决策表既设）。
4. **33 件上下文成本**：观察载体＝beacon 会话记录（hub 推荐准确性、会话上下文可感浪费的具体事例）；最迟验证点＝beacon 首特性交付；失败替代＝卸装非承重件（I1 随批收窄，走契约级修复）。
5. **absent 19 vs 21＋1 口径差根因**：验证＝首验时对 setup 计数逻辑核读；最迟验证点＝切片②；**失败替代＝若为实缺件→回 I1 枚举重推并回设计稿**（口径差可能是真缺件的信号，不得静默按计数差核销）。

## 跑通证据计划

见切片与恢复节（冒烟断言三新六旧＋首验 V1/V10-V12＋beacon 活体长冒烟）。

## 未验证项

- 18 技能扫描为摘要级证据（Explore 报告）＋本批 30 件 customize.toml 取证为抽取级——**逐件原文全文摘录随切片②首验记录落档补齐**（扫描报告同批归档）。
- 档③ `[agent]` 注入的解析键（`--key agent` 预期）——首验核对点。
- bmad-prd 误路检查在冒烟受控输入下的可达性——计划期预核（不可达则断言 C 降级为会话级演练）。
- 渲染产物是否内联 persistent_facts 内容（对照实列引用口径）——计划期核一次。
- skills CLI 安装指定 commit 的支持性——计划期核（不支持则切片③克隆检出法）。
- master 与基线 SHA 的四天漂移差集未逐文件核（bmad-spec/architecture 已核一致；其余首验时钉）。
- 插件市场路径（bmad-plugins）未实测（维持 v1 未验证项）。
- beacon 升级 checklist 细节在切片④制作时展开（容器已定：README 老项目升级节新小节）。
- worktree 内 `_bmad/` 与 `{project-root}` 上溯行为（隔离批前置 spike，不在本批）。
