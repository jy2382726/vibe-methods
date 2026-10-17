# scaffold-bmad 完整链设计稿（BMad v7 完整流程 × vibe-methods 标准补强层）

> vibe 侧术语以 docs/00-术语表.md 为准；BMAD 侧术语见本文名词表（以 BMad 官方文档为准）。
> 来源：2026-10-17 brainstorming 会话（LEDGER 首实例问题"骑乘层需求探索路由缺失，复发#1"上会讨论；库主定向 C 路线＋方案二全件入约；设计节 1-4 与隔离批延后处置逐节经库主确认）。
> 状态：v1.0。
> 证据基准：BMAD-METHOD 钉定 commit `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（兼容性契约-BMAD 基线行；2026-10-17 复核 v7 tag 仍未落地，兜底继续）。原文核读：bmad（hub）／bmad-prd／bmad-advanced-elicitation／bmad-architecture 四件钉定原文＋bmad-spec 双源互证（master 与基线一致性已核）＋18 缺席技能结构化扫描报告（会话内 Explore 代理，钉定 SHA，转首验底稿）＋v1 既有 V1-V9 首验记录（兼容性契约-BMAD 首验记录节）。

## 目标与非目标

目标：

1. **需求侧主权翻转**：scaffold-bmad 从"流程骨架（spec→done）＋需求侧收敛 vibe"升级为"BMad 完整仪式链为流程基座（立项仪式→需求探索→架构→spec→切片→计划→实施→审查→验收→回顾），vibe 退为标准补强层＋项目级四卡＋降级通道"——闭合 LEDGER 复发#1 三根因（①座位缺行／②软引用无降级／③决策卡↔spec 深化路径未约定）。
2. **I1 全件入约（方案二，库主裁定）**：安装集＝契约集＝BMAD-METHOD 主仓 33 件（30 技能＋3 模块），无灰区；验证深度分层（全件机检＋承重件语义深核）不稀释安装集完整性。
3. **三条新不变量 I10-I12**（宪法注入面／档案链派生语义／spec 吸收机制）＋V10-V12 重验步骤＋V1 机检化重写。
4. **软引用降级通用条款**：覆盖跨模块引用（Builder/GDS）、上游新增引用、断裂降级三形态。
5. **决策卡喂入约定**：档位→stakes 等三映射＋回填纪律（单写者维持）。
6. **beacon-agent-hub 续跑通道**：实例升级 checklist＋入口路由＋LEDGER/登记卡闭环。

非目标（关键排除附理由）：

- **宪法块零改动**：分层让渡中标准层权威不让渡（冲突时宪法优先并报告维持）；宪法改动须用户明示批准且无必要。
- **团队并发纪律不入本批**：团队＝方向性要求（2026-10-17 库主裁定）；仅做座位表预留行＋触发器（第二真人加入，或单人多 worktree 并行成为实际负载）。
- **隔离批四件套延后独立批**（initiative 级生命周期／merge 先于 mark done／隔离不变量占位（顺延 I13+）／worktree 冒烟）：触发器未发；有前置 spike（worktree 内 `_bmad/` 与 `{project-root}` 上溯行为未验证）；与本批风险故事分离。本批做四个衔接动作：编号顺延防撞／预留行触发器写全／已知限制①强提示／本批命名不用"v2"字样（防与存档"v2 预研"撞名）。
- **插件市场件不入批**：bmad-workflow-builder（Builder 模块）与 BMad GDS 属 bmad-plugins 仓，跨模块软引用统一走降级通用条款；插件市场路径维持 v1 未验证项。
- 维持 v1 非目标：不改 BMAD 源码（官方扩展点唯三＋启动集）；库自身维护流程不切 BMAD；v6.12 线不评估；不承诺对 v7 后续版本免疫（断裂可检测＋可定位＋可降级）。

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
| 宪法冗余注入 | 启动集扩展：有注入面的 28 技能逐件配 `persistent_facts = ["file:{project-root}/AGENTS.md"]`（三档分层见下） | 每次 ceremony/build/review 激活 | 各件 customize.toml `[workflow]`/`[agent]` schema（扫描报告 B 节）；BMad 官方头注"repo-wide context belongs in AGENTS.md... which every skill already sees" |
| 需求补强清单（返工四源问句／可反驳需求口径） | 经 ceremony 件 persistent_facts（启动集或 `_bmad/custom/` team 层） | 需求探索全程 | bmad-prd/architecture 等注入面已核（扫描报告） |
| 决策卡 | 喂入约定三映射：档位→stakes（当值会话显式映射）／whole task→仪式首输入首行／单向门→该 run memlog `constraint` 条目；**回填**：项目级新决策由当值会话回写决策卡，仪式技能不写 vibe 文件面 | 仪式链入口与运行中 | prd stakes 三级原文；memlog.py append 机制 |
| 语义契约五件套 | v1 companion 约定维持＋spine 本体承载（所有权/状态机/持久化不变量＝spine 定义域） | 架构与 spec 期 | bmad-architecture spine 定义原文；I11/I12 |

注入面三档（I10 承载）：①`[workflow]` 完整（persistent_facts＋activation_steps，支持 `file:` glob）——product-brief、prfaq、forge-idea、ux、brainstorming、party-mode、deep-recon、review、qa-generate-e2e-tests＋已装九件；②persistent_facts 有、钩子名异（on_activation 系）——walkthrough；③`[agent]` 块注入面——agent-pm/analyst/architect/ux-designer/dev＋toolsmith（双块）；**无面例外**——eval（无 persistent_facts）、customize（无 customize.toml）——经 AGENTS.md 单通道到达，记已知限制。

矩阵边界维持：ceremony 不写 vibe 文件面（五卡/入口/docs/契约）；BMad 工件不进项目根 vibe 文件面；`_bmad/custom/` 仍为 vibe 在 `_bmad/` 内唯一写入位。

## 状态机与所有权

### 座位表变化（流程契约-BMAD 二节）

| 变化 | 内容 |
|---|---|
| 新增行 | `需求探索/立项仪式｜BMAD｜ceremony 链 run folder（memlog 派生）｜vibe 补强经 persistent_facts 注入（返工四源问句、可反驳需求口径）；Spec Law rule 5 与可反驳需求互认`——触发时机＝决策卡初版后经 hub 或当值会话推荐入口；产物落点＝经 `sources:`/adopted companions 进 spec（根因①闭合） |
| 决策卡行升级 | "项目级决策｜vibe｜决策卡"追加喂入约定三映射＋回填纪律（根因③闭合） |
| 开工范式特性级工具 | 主副轨化：主轨＝BMad ceremony 链；副轨＝降级通道（无 BMad 会话全流程可用）＋补强清单件（双轨重叠由此消解，不删除 vibe 方法论） |
| 新增预留行 | `团队并发｜预留（无座）｜BMad 已有团队接口（_bmad/custom team/user 分层、review PR/merge-base 语义）但多人写入纪律未设计｜触发器＝第二个真人加入，或单人多 worktree 并行成为实际负载` |
| 维持 | 工作区隔离行维持无座（隔离批处置）；其余各行零改动 |

### 推导表：零改动

探索期产物（brief-\*/prd-\*/ux-\*/architecture-\*/forge-\*/research-\* 等 run folder）**不产生状态信号**——spec 落盘前一律 AWAITING_REQUIREMENTS，spec 落盘按现行首中行翻 PLANNING。四理由：①语义自洽（探索期路由＝AWAITING 行的开工范式/裁剪指南，恰是仪式补强清单来源）；②推导输入保持工具中立（不为上游目录命名扩 glob 面）；③跨模式五态词汇一致；④零改动零成本。

已知限制新增两条（契约已知限制节）：①探索期现场读 AWAITING_REQUIREMENTS，外部可能误读为闲置——活跃与否以 initiative 内 run folder 与交接卡为准（设计行为非 bug）；②现行已知限制①（同根第二个 initiative 级 spec 不触发 PLANNING）在 C 模式下踩中频率上升（ceremony/spine 皆在 `{active_initiative}` 下生活）——"每 epic 一 spec"规范加强提示。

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
| 7 | 审查 | step-04 lenses＋verify-before-verdict；独立评审走 bmad-review | 审查记录 | 防假通过/验证剧场：宪法常驻＋启动集注入＋口径计划期铸进 Verification 节（四元组四要素/三态/环境四层/独立证伪层） | IMPLEMENTING | v1 已立 |
| 8 | 验收 | built≠done；`tickets.py mark` 由人 | plan status=done | 四元组核验前置 | →DELIVERED | v1 已立 |
| 9 | 回顾 | retrospective/correct-course | 回顾产物 | 登记卡→LEDGER→PROMOTION 单流入 | DELIVERED | v1 已立 |
| — | 横切 | hub（按已装件路由）＋软引用降级通用条款 | — | 交接卡；降级通道 | PAUSED 置顶 | 降级条款新 |

## 持久化不变量（I 面扩展）

### I1 全件枚举（33 件，分组）

| 组 | 件 |
|---|---|
| 流程主线（9，已装已约） | bmad、bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course |
| 需求/探索仪式（8，新入约） | product-brief、prfaq、forge-idea、prd、ux、brainstorming、advanced-elicitation、party-mode |
| 研究与架构（2，新入约） | deep-recon、architecture |
| 角色件（5，新入约） | agent-pm、agent-analyst、agent-architect、agent-ux-designer、agent-dev |
| 质量件（3，新入约） | review、qa-generate-e2e-tests、eval |
| 工具件（3，新入约） | customize、toolsmith、walkthrough |
| 模块（3） | bmod-core-tools、bmod-method（已装）；bmod-toolsmith（新装） |

枚举口径＝源码树目录清单（非 setup absent 计数）；absent 19 vs 21＋1 历史口径差记核销行（防未来版本比对误判，首验时核根因）。

### 新增不变量（各绑定一个 C 模式真实依赖）

| # | 不变量 | 断裂症状 | 重验 |
|---|---|---|---|
| I10 | 宪法注入面：28 技能有 persistent_facts＋`file:` 支持（[workflow] 或 [agent]；walkthrough 用 on_activation 系钩子——分层记载）；eval/customize 无注入面为已声明例外（AGENTS.md 单通道） | 注入面缩水：新技能无注入面、字段改名、file: 失效 | V10 |
| I11 | 档案链派生语义：ceremony 产物 run folder 全 memlog 模式（append-only 时序→派生产物，memlog.py 单通道）＋稳定 ID（spec CAP-N、spine AD-n 不复用不重编号） | 手改派生产物成合法操作；ID 不稳致追溯断 | V11 |
| I12 | spec 吸收机制：`sources:`（全吸收清单，下游不读）／`companions:`（下游必读；adopted 只引用不改写，原技能拥有）——仪式产物→spec 合同接线面 | 吸收语义变化致仪式产物与 spec 脱钩（不引用→下游看不见；改复制→两份漂移） | V12 |

I2-I9 原样保留（钉的是桥接依赖，不随技能面扩张加码）。V1 重写为机检（33 项存在＋description 触发语义行，脚本化）。V10-V12 核对对象＝本会话钉定原文清单（首验底稿已备）。深度分层原则入诚实边界节：全件机检＋承重件语义深核——验证深度分层≠安装集分层。

### 结构性裁定三条

- **render 薄壳两件**（walkthrough/qa-generate-e2e-tests）：SKILL.md 单读不可审计——V 步核对对象改为渲染产物（冒烟各跑一次渲染核对）；"SKILL.md 为薄壳"本身入断言（结构变厚即信号）。
- **评审双轨分界**（契约审查节一句话）：实施内嵌审查＝bmad-code-review（build step-04）；diff/PR/工件独立评审＝bmad-review——防团队用法分叉。
- **bmad-eval 用途澄清**：评"技能"的基准工具，非产品回归工具；黄金集/B/N/Q 回归比较仍以知识层身份经 `context:` 进计划期设计。

基线行不变：SHA 兜底继续，tag 落地重钉重验；alpha 期重验频率偏高属预期成本。

## 软引用降级通用条款（流程契约-BMAD 五节新增，草稿全文）

> **软引用降级（通用）**：任何技能运行中引用未安装的技能/模块时——①禁止静默跳过或虚构调用（R3：fallback 必须留痕）；②向用户报告缺口（来源技能/所缺件/用途）；③出路三选一：已装等价路径（hub 兜底重路由——hub 只按已装件推荐）／经用户批准补装（R4 新依赖门，装后轻量核验留痕）／记问题登记卡（复发≥2 上会）；④同一条款覆盖三种形态：跨模块引用（Builder/GDS）、上游新增引用、契约断裂后的降级便携模式。渊源＝裁剪指南"工具或 Skill 入口失效时报告缺口，可用等价步骤替代，不能虚构调用成功"＋宪法 R3。

## 决策与失败分支

| 决策点 | 决定 | 理由 | 备选（失败分支） |
|---|---|---|---|
| 端态形状 | 方案二：全件入约（33 件） | 库主裁定：安装集＝契约集无灰区，团队用法一致 | 方案一（流程承重件子集）＝文档化回缩退路：alpha 重验成本超阈值时回缩 |
| 接入厚度（翻案行） | v1 薄 → 完整链 | 库主四需求定向（大型项目/完整流程/团队多人/清晰档案）；adopted companions 机制原生支持仪式链接线 | 同上回缩；或仪式实效不足→补强清单加码 |
| 需求侧主权 | 翻转给 BMad ceremony 链；开工范式特性级工具主副轨化（降级通道＋补强清单） | 双轨不裁胜负，主副轨化消解 | 仪式实效不足→副轨回升 |
| 探索期状态 | AWAITING 维持，推导表零改动 | 四理由见状态机节 | 误读成本实测高→下批议 EXPLORING（跨模式词汇代价） |
| 团队并发 | 预留行＋触发器，不入本批契约 | 方向性要求（库主 2026-10-17 裁定） | 触发即立独立批 |
| 隔离批四件套 | 延后独立批；占位编号顺延 I13+/V13+ | 触发器未发＋前置 spike 未做＋风险故事分离 | 触发即立批（worktree 内 `_bmad/` 行为 spike 先行） |
| 本批命名 | "完整链批"，不用 v2 字样 | 防与存档"v2 预研"撞名 | — |
| beacon 处置 | 库批后独立升级 checklist＋续跑＝活体长冒烟 | 停在 AWAITING 恰是新链天然首用例 | 升级受阻→项目侧临时裁定延续（登记卡既有裁定） |

## 契约影响面

- 库内改动：`scaffold-bmad/流程契约-BMAD.md`（版本行升：座位表新行＋预留行、已知限制两条、五节降级条款、喂入约定、探索期语义）；`scaffold-bmad/兼容性契约-BMAD.md`（版本行升：I1 全件、I10-I12、V1 机检重写、V10-V12、口径差核销行、render 薄壳/评审双轨裁定）；`scaffold-bmad/AGENTS.md`＋`CLAUDE.md` 镜像（偏好声明第三块改写）；`scaffold-bmad/_bmad-custom-启动集/` 扩展（有注入面技能的 toml）；README（完整链口径）；根 AGENTS.md 参数卡（contracts_and_invariants I 面口径）；决策卡（翻案行＋四需求定向记录）；docs/00-术语表.md（新词条：ceremony 链/run folder/stakes 映射/spine/软引用降级条款/喂入约定/探索期）；CHANGELOG（v1.4.0 新增＋验证两行）；00-项目入口.md（四边界照走）。
- 实例化项目面：新增 `_bmad/custom/` 启动集件＋全装 33 件；老实例（beacon-agent-hub）走升级 checklist（新契约/偏好块/启动集/补装 21 技能＋1 模块——README 老项目升级步骤先例通道）。
- 下游消费点：无既有消费者受影响（宪法块不动、五卡不动、SP/便携模式零改动）。
- 回滚：库内文件改动，git revert 单提交净滚；beacon 升级独立可不同步；冒烟临时项目即弃。

## 切片与恢复

| 切片 | 内容 | 出口判据 |
|---|---|---|
| ① 契约与文档批 | 两契约改版＋偏好声明＋启动集扩展＋README/参数卡/决策卡/术语表/CHANGELOG 同批 | 同源断言全绿（宪法块字节、五卡三处、镜像同步） |
| ② 首验批 | V1 全件机检＋V10-V12 首验（钉定原文底稿转正）＋V2-V9 沿用复核（基线未动，记沿用行） | 各 V 步命中行摘录落档 |
| ③ 冒烟批 | 临时项目全装→ceremony 链真跑→断言三新六旧 | 全 PASS，证据内联落档 |
| ④ 收尾 | 计划模板收尾固定步骤；LEDGER/登记卡闭合 | 完成记录行＋四元组 |

冒烟断言三新：A 喂入与档案链（决策卡→prd headless→stakes 可见＋单向门进 memlog constraint→spec `sources:`/`companions:` 实引仪式产物→ticket 引 CAP-N）；B 注入有效性（ceremony 渲染产物 Persistent Facts 节含 AGENTS.md 内容——防幽灵配置）；C 降级实测（对 prd 触发跨模块引用撞缺件→断言报告＋三出路、无静默跳过）。六旧回归：v1 冒烟六断言原样。诚实成本：ceremony 为教练式交互技能，冒烟走 headless＋预供输入（bmad-spec/architecture headless 已核；prd headless 计划期核，未核实项）。

beacon 续跑三步：实例升级（独立 checklist）→续跑路径（决策卡→喂入→入口按厚度选：半成形 forge-idea/brainstorming 先锻造，已成形 product-brief/prd；深化工具随叫随到；满意后 bmad-spec 蒸馏→PLANNING）→台账闭合（登记卡修复栏回填＋CHANGELOG 验证行，复发#1 闭环）。

## 约束与授权

- 宪法块零改动（参数卡 prohibited 维持）。
- 不改 BMad 源码：官方扩展点唯三（AGENTS.md 标记外／plan `context:`／customize 启动集）；"库不收藏技能"公约不触发（启动集＝实例化项目配置文件）。
- 写入范围：allowed_write_scope 既有清单（库根＋scaffold-bmad/ 等内文件＋根级卡片与入口），无需扩权。
- 冒烟临时项目库外临时目录，用后清理（先例守卫，证据内联落档）。
- 零成本：npx skills add／uv 本地操作；不触付费 API。

## 待证假设

1. **宪法遵守度扩展到 ceremony 件**：实施侧正向证据仍少（审查侧 quick lens 条款已有）。验证＝冒烟断言 B；最迟验证点＝冒烟；失败替代＝activation_steps_prepend 显式加载宪法节。
2. **prd headless 支持**：计划期核 SKILL.md/references；失败替代＝交互式冒烟或改用 product-brief 入口。
3. **alpha 重验成本可控性**：33 件面每次版本漂移重验的负担。观察项（V1 机检化缓解）；失败替代＝方案一回缩（决策表既设）。
4. **33 件上下文成本**：安装≠常驻（激活才进上下文，hub 按需推荐）。观察项，不预设问题。
5. **absent 19 vs 21＋1 口径差根因**：首验时核销（setup 计数 vs 源码树差异）。

## 跑通证据计划

见切片与恢复节（冒烟断言三新六旧＋首验 V1/V10-V12＋beacon 活体长冒烟）。

## 未验证项

- 18 技能扫描为摘要级证据（Explore 报告）：ux/product-brief/prfaq/forge-idea/brainstorming/deep-recon/review/eval 等的完整原文未逐件核读——首验时逐件钉原文补齐。
- bmad-customize 无 customize.toml 为扫描报告结论（404）——首验复核。
- master 与基线 SHA 的四天漂移差集未逐文件核（bmad-spec/architecture 已核一致；其余首验时钉）。
- 插件市场路径（bmad-plugins）未实测（维持 v1 未验证项）。
- beacon 升级 checklist 细节在计划期展开。
- worktree 内 `_bmad/` 与 `{project-root}` 上溯行为（隔离批前置 spike，不在本批）。
