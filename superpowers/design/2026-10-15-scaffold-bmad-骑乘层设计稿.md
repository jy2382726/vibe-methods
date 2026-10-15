# scaffold-bmad 骑乘层设计稿（BMAD v7 × vibe-methods）

> vibe 侧术语以 docs/00-术语表.md 为准；BMAD 侧术语见本文名词表（以 BMad 官方文档为准）。
> 来源：2026-10-15 brainstorming 会话（调查报告＋方法论对比＋两轮设计，用户已认可方案一与两轮设计）。
> 状态：待用户文件级审查 → writing-plans。基线依赖 BMAD v7 正式 tag（未落地，见待证假设②）。
> 证据基准：BMAD-METHOD master 分支（2026-10-15 经 zread 核读，文件级引用见各节）。

## 目标与非目标

目标：

1. 建 `scaffold-bmad/`，使项目可实例化为"BMad v7 管流程 × vibe-methods 管标准"的骑乘模式——便携 `scaffold/`、SP `scaffold-sp/` 之后的第三种实例化形态。
2. 两契约落盘：**流程契约-BMAD**（座位分配表＋阶段推导表＋工件映射表＋替代执行条款）与**兼容性契约-BMAD**（九项接口不变量＋基线行钉 v7 正式 tag＋V1-V9 重验清单）。
3. 库治理扩三模式：五卡三处同源；README 同源校验断言扩展；决策卡／参数卡／CHANGELOG 同批更新。

非目标（关键排除附理由）：

- **不改 BMAD 源码**：只用官方扩展点（AGENTS.md 标记外常驻、plan `context:` 字段、customize `persistent_facts`）。fork 会把契约面从"接口不变量"劣化为"维护分支"。
- **v1 不加 customize lens、不动 plan-template**：v7 alpha 期把暴露面压到最小；宪法审查 lens 留 v2，届时每项覆盖先进不变量清单再落。
- **库自身维护流程不切 BMAD**：仍 SP 模式 dogfooding；本特性自身走 SP 流程（本设计稿即 SP 流程产物）。
- **不承诺对 v7 任意后续版本免疫**：诚实边界与 SP 契约同——断裂可检测＋可定位＋可降级。
- **不做跨 harness 自动化**：BMAD v7 与 superpowers 同为 Claude Code 技能生态（技能名前缀 `bmad-` 与 `superpowers:` 不冲突），参数卡该 non_goal 维持。
- **v6.12 线不评估**：npm 安装器线已冻结、架构后继由 v7 接替（README：stable v6.12 "frozen aside from bug fixes"），建在其上是死路。

## 名词表（BMAD 侧，vibe 侧不重定义）

| 名词 | 含义（BMad 官方语义） |
|---|---|
| skill | BMad 装进 AI 工具的命名命令，一个目录一个 `SKILL.md`（Claude Code 落 `.claude/skills/`） |
| render 层 | `_bmad/scripts/render_skill.py` 按 customize 合并结果渲染 workflow 的运行时机制，依赖 `uv`；stdout 单行契约（`read and follow <file>` 或 `HALT: <reason>`） |
| memlog | spec 文件夹内 append-only 决策记录（`.memlog.md`）；`spec-{slug}.md` 由其派生，bmad-spec 为单写者 |
| spec kernel | 五字段规格核：Why／Capabilities／Constraints／Non-goals／Success signal |
| companion | spec 文件夹内承载"装不进 kernel 的承重内容"的伴生文件；命名按内容类型（`glossary.md`、`state-machines.md`、`failure-modes.md` 等）；分 spec 自著与 adopted（上游技能拥有） |
| ticket tree | `{output_folder}/{active_initiative}/` 下以 `tickets.toml` 组织的层级（initiative／epic／leaf） |
| entry／leaf | 计划叶（story／spike／bug）在容器 `tickets.toml` 中的一行；有稳定 `id`，无需文件即可 build |
| plan | bmad-build 产出的 `*-plan.md`；frontmatter `status` 为该叶状态**权威**（board 是派生物） |
| built≠done | build 最后状态只到 `built`；`done` 由人（或 orchestrator）经 `tickets.py mark` 落——"no skill moves a ticket past built" |
| baseline_revision | 实施前 HEAD 记录进 plan frontmatter，审查与回溯以此 diff |
| persistent_facts／activation_steps_prepend／append／on_complete | customize 注入面：常驻事实（支持 `file:` 路径/通配引用）、前置/后置激活步骤、完成钩子 |
| `bmad:context` 标记 | AGENTS.md 中 bmad-project-context 管理块的边界注释；splice 只动标记内，标记外内容保留 |
| initiative／output_folder | 活动专题目录与其输出根（默认 `_bmad-output`） |

## 数据流矩阵（标准注入通道）

| vibe 标准 | 注入通道 | 生效环节 | 证据（BMAD 文件） |
|---|---|---|---|
| 宪法块（四反射＋路由＋边界） | AGENTS.md `bmad:context` 标记**外**常驻 | 全程 | bmad-project-context/SKILL.md（splice 只动标记内） |
| 宪法要点冗余 | customize 启动集：`_bmad/custom/bmad-build.toml` `persistent_facts = ["file:{project-root}/AGENTS.md"]` | 每次 build 激活 | docs/customize/customize-bmad.md（`file:` 引用语义） |
| 知识路由（docs/ 命中清单） | plan frontmatter `context:` 字段（step-02 计划期按宪法路由表填写） | 实施期（实现 agent 自行加载） | plan-template.md frontmatter＋step-03-implement.md（"never pre-load and paste"） |
| 语义契约五件套 | companion 约定（名词表→`glossary.md`、状态机→`state-machines.md`、失败模式→`failure-modes.md`；数据流矩阵/所有权并入同类或架构 companion） | spec 期 | bmad-spec/SKILL.md（companion 命名规则） |
| DoR 五问／影响面／验证计划 | plan `Boundaries(Always/Never)`＋`Verification` 节撰写口径（AGENTS.md 常驻指令约束计划撰写） | 计划期 | plan-template.md（Boundaries 两档／Verification 节） |
| 完成声明四元组／三态／环境四层 | mark done 前置核验＋step-05 摘要口径 | 验收期 | ticket-tree-rules.md（done 由 `tickets.py mark`）＋step-05-present.md |
| 五卡（决策／mock／登记／交接／任务卡） | 项目根常驻文件，照便携口径 | 各自触发点 | —（vibe 自有） |

矩阵边界：宪法与卡片不进 BMad 工件区（`{output_folder}` 不存 vibe 状态）；BMad 工件不进项目根（除 AGENTS.md 共治面）。

## 状态机与所有权

### 座位分配表（12 行，判据：每行唯一写入者，另一方只读或经官方扩展点注入）

| 真相源 | 属主 | 载体 | 另一方消费方式 |
|---|---|---|---|
| 特性级需求/契约 | BMAD | spec kernel＋companions（memlog 派生，单写者） | 检查单语义经 companion 约定注入（见数据流矩阵）；Spec Law 与可反驳需求互认 |
| 任务定义 | BMAD | ticket entry＋plan | DoR 五问/影响面/验证计划经 `context:`＋常驻指令注入计划撰写 |
| 任务级执行进度 | BMAD | plan frontmatter `status`（权威）；board 派生 | 推导表读 status／tickets.toml（纯文件事实） |
| 项目生命周期阶段 | 推导 | 推导表-BMAD（下文） | 宪法元规则二替代执行（同 SP 先例） |
| 完成证据 | 共治 | BMAD 门（Matrix Test Audit／Verification 节／step-04 verify-before-verdict）＋vibe 格式 | mark done 前置四元组核验（主张/证据/覆盖/未验证）＋环境四层；三态口径叠加于 Verification |
| 审查 | BMAD | lenses＋triage | 异源自备提示词仍可选（流程契约六先例）；宪法 lens 属 v2 |
| 项目级决策 | vibe | 决策卡 | BMAD 无对应物 |
| mock 登记 | vibe | mock台账 | BMAD 无对应物（R3 落点） |
| 经验回流 | vibe | 登记卡→LEDGER→PROMOTION | retrospective／record 产出物进登记卡通道单流入库 |
| 跨会话交接 | vibe | 交接卡 | 指向 initiative／plan／tickets；"最后可信版本"＝baseline_revision 或 commit |
| 知识规则 | vibe | docs/ 路由 | 双通道：`persistent_facts file:`（每 build）＋plan `context:`（每计划） |
| 常驻指令 | 共治 | AGENTS.md：宪法块在标记外（vibe 拥有）；标记内块由 bmad-project-context 管理 | 冲突处置＝宪法"报告冲突"义务＋双通道冗余 |

### ticket／plan 状态生命周期与 vibe 映射

BMAD 侧：`draft → ready-for-dev → in-progress → in-review → built → done｜dropped`（blocked 为挂起态）。
vibe 映射：`built≠done` 对齐"完成判定权在人"——**built 属 IMPLEMENTING 尾（待验收）**，mark done（四元组核验＝DoD 证据）后才是 DELIVERED。

### 推导表-BMAD（信号全部文件化，工具中立；自上而下首行为准）

| 现场事实 | 推导状态 | 主要路由行 |
|---|---|---|
| 交接卡存在且"残留"首行标暂停 | PAUSED | 交接卡说明 |
| 未结 spec（`spec-*/` 存在且其容器内既无 `tickets.toml` 亦无任何 `*-plan.md`），或存在 `status: draft` 的 plan | PLANNING | 开工范式、裁剪指南 |
| 活动计划：任一 `*-plan.md` status ∈ {ready-for-dev, in-progress, in-review, built} | IMPLEMENTING | ＝各活动 plan `context:` 清单**并集** ∪ 在工任务卡命中 |
| 在工任务卡（非计划通道：spike／bounded／三行最小卡，照便携口径） | IMPLEMENTING | ＝便携口径主要路由行（代码规则/数据正确性/AI应用规则） |
| 存在 `status: done` 的 plan（无论入口指针） | DELIVERED | 防假通过 |
| 无未结 spec、无活动 plan、无在工任务卡 | AWAITING_REQUIREMENTS | 开工范式、裁剪指南 |

封闭性自查（七迁移）：全新实例→AWAITING；spec 落盘→PLANNING；plan 经 ready-for-dev→IMPLEMENTING；mark done→DELIVERED；下一特性新 spec→PLANNING（行序在 DELIVERED 之上）；中途交接→PAUSED（置顶）；照卡核验清除标记→回原态；bounded 卡四元组填毕→按其余信号回落。

### 入口四边界的 BMAD 映射

设计稿完成＝spec 定稿（`spec-{slug}.md` 落盘）；计划生成＝plan status 转 `ready-for-dev`；finish＝mark done（四元组核验后）；交接＝交接卡创建。唯一写入者＝主会话（无 SDD 时当值会话），与 SP 模式先例同。00-项目入口.md 为瘦入口：现行文档指针＋写入者约定，状态不入文件。

## 兼容性契约-BMAD（不变量与基线）

| # | 不变量（桥接层依赖的接口面） | 断裂症状 | 重验 |
|---|---|---|---|
| I1 | 九技能存在（bmad／bmad-build／bmad-build-auto／bmad-spec／bmad-ticket／bmad-code-review／bmad-retrospective／bmad-project-context／bmad-correct-course）＋SKILL.md description 触发语义 | 技能缺失或改名 | V1 |
| I2 | plan-template 承重节：`frozen-after-approval` 块／Boundaries(Always/Never)／I/O & Edge-Case Matrix／Tasks & Acceptance／Verification 节／frontmatter `context:` 字段 | 节消失或语义弱化 | V2 |
| I3 | `context:` 语义：实现 agent 自行加载、派发方不得预载粘贴 | 提取/粘贴语义改变 | V3 |
| I4 | AGENTS.md `bmad:context` 标记机制：splice 只动标记内，标记外保留 | 标记外内容被改写 | V4 |
| I5 | customize 三层合并（base/team/user）＋sparse 覆盖原则＋`persistent_facts` 支持 `file:` 引用＋数组 append-only | 合并规则改变或 `file:` 失效 | V5 |
| I6 | ticket 状态权威在 plan frontmatter；no skill moves past built；done 由人经 `tickets.py mark` | 状态权威移位或技能越权标 done | V6 |
| I7 | render 层存在（`_bmad/scripts/render_skill.py`＋`resolve_customization.py`）＋HALT 单行 stdout 契约 | 脚本缺失或输出契约变 | V7 |
| I8 | memlog 派生语义：`spec-{slug}.md` 由 `.memlog.md` 派生、bmad-spec 单写者 | 手改 spec 成合法操作 | V8 |
| I9 | 审查纪律：step-04 verify-before-verdict（finding 先验证再定 verdict）＋step-03 Matrix Test Audit（覆盖测试"存在但没跑＝缺失"） | 验证义务删除 | V9 |

**基线行**：v7 正式 release tag（落地即钉；若延期，钉当时最新 preview tag 并在契约页标注）。首验 V1-V9 对 tag 跑，各步命中行摘录落"首验记录"节（格式同 SP 契约）。触发＝会话开工比对 BMad 版本（`bmad status`）与基线行不一致；无 BMad 会话按基线行版本执行知识层并在入口标记待重验。

**断裂处置**：契约页记"版本 X 断裂于 I#"→库侧修映射/覆盖（走 CHANGELOG，打**契约级修复**标）→或该项目临时降级便携模式（宪法＋路由＋任务卡通道仍在）。

**诚实边界**：承诺的是断裂可检测＋可定位＋可降级，不是对 v7 任意后续大改的免疫；v7 alpha 期重验频率高于 SP 契约属预期成本。

## 持久化不变量

- 宪法块逐字节同源（三 scaffold ＋库根四处一致）。
- 五卡三处同源（scaffold／scaffold-sp／scaffold-bmad 的 templates/）；SP 两模板两处同源维持；BMAD 模式无计划模板/检查单副本，"同源"义务变形为**映射表断言**（plan-template 承重节 ↔ vibe 语义对应物一一在位，由兼容契约 V2 承载）。
- 座位表每行唯一写入者（含共治行的分界：AGENTS.md 标记内/外）。
- 推导表输入仅为文件存在性与文件内容（frontmatter/toml 均为文本可核）。
- AGENTS.md 宪法块永在 `bmad:context` 标记外。
- customize 启动集遵守 sparse 原则（只写改动字段，不整抄 customize.toml——防更新被静默遮蔽）。

## 决策与失败分支

| 决策点 | 决定 | 理由 | 备选（失败分支） |
|---|---|---|---|
| 接入形态 | 骑乘式（方案一） | 消费模式与 scaffold 同构；宪法常驻性保住；库定位（个人方法库）不漂移 | 模块式（vibe 降格为按需技能、丢失常驻）；混合式（骑乘稳定后可作 v2+ 演进） |
| 接入厚度 | v1 薄（AGENTS.md＋context:＋persistent_facts 启动集；无 lens、不动 plan-template） | v7 alpha 暴露面最小化 | 厚接入各元素逐项经不变量清单后再加（v2） |
| 基线钉法 | v7 正式 tag | master 仍在进 breaking change（CHANGELOG Unreleased 节证实） | tag 延期则钉 preview tag＋标注 |
| spec↔设计稿 | BMAD 拥有座位；检查单降为 companion 约定＋映射条款 | memlog 单写者防漂移强于增量回填；Spec Law 与可反驳需求同质互认 | 若 companion 约定实效不足（待证假设①连带），v2 经 customize 加检查单 lens |
| 计划模板 | 映射制非复制制 | plan 由 bmad-build 渲染，复制即双轨 | — |
| 宪法遵守度保障 | 双通道冗余（AGENTS.md 常驻＋persistent_facts file: 注入） | BMAD 无 superpowers 式显式"用户指令＞技能"条款（调查确认） | 遵守度不足则 activation_steps_prepend 显式加载宪法节 |
| Windows/中文路径 | 冒烟本地真实验证；失败→WSL 或便携降级 | 本机 win32＋Git Bash；BMAD 工具链（uv/Python）在 Windows 的表现为未知项 | WSL（beacon-agent 项目已验证 WSL 可用）/便携 |

## 契约影响面

- 库内新增：`scaffold-bmad/`（AGENTS.md／CLAUDE.md 镜像／00-项目入口.md／流程契约-BMAD.md／兼容性契约-BMAD.md／templates/ 五卡／`_bmad-custom-启动集/` 待复制文件）。纯新增目录。
- 库内小改（既有文件字节级改动，均为追加/单行替换）：README（同源校验命令扩展）、AGENTS.md 参数卡（contracts_and_invariants 三模式口径）、决策卡（已决事项＋待证假设追加）、CHANGELOG（minor v1.3.0）、00-项目入口.md（四边界照走）。
- 实例化项目面：`_bmad/`＋`.claude/skills/`（安装产物）＋AGENTS.md（宪法块＋管理块）＋docs/＋项目根卡片＋`_bmad/custom/` 启动集。
- 下游消费点：无既有消费者受影响（两既有 scaffold 与知识层零改动；宪法块不动）。
- 回滚：目录级新增→git revert 单提交即净；四处小改随同一提交回滚。

## 切片与恢复

实施切片预告（writing-plans 展开）：

1. scaffold-bmad 六文件＋启动集（含宪法块逐字节复制、五卡同源复制）；
2. README 同源断言扩展＋参数卡/决策卡/CHANGELOG 同批；
3. 冒烟（临时项目：实例化→skills add→bmad setup→oneshot build 五断言＋降级冒烟）；
4. v7 tag 落地后兼容契约首验 V1-V9＋证据落档；
5. 收尾固定步骤（按计划模板）。

恢复：任一切片失败按变更与回滚影响面前置执行；冒烟临时项目用后清理（守卫同 scaffold-sp 冒烟先例，证据以内联摘录落档防随删丢失）。

## 约束与授权

- 宪法块零改动（参数卡 prohibited 维持：宪法改动须用户明示批准）。
- 不改 BMAD 源码、不收藏技能入库：启动集是**实例化项目的配置文件**（TOML 覆盖），非库知识层技能——"库不收藏技能"公约（流程契约八）不触发。
- 写入范围：库根与 scaffold-bmad/、README、决策卡、CHANGELOG、入口（参数卡 allowed_write_scope 内）。
- 冒烟的临时项目在库外临时目录，用后清理。
- 授权边界：`npx skills add`／插件市场安装均为零成本本地操作；不触付费 API。

## 待证假设

1. **宪法遵守度**：BMAD skill 对 AGENTS.md 标记外宪法的实际遵守度（BMAD 无显式优先级条款）。验证＝冒烟第⑤断言（step-05 摘要含四元组即间接证据）；最迟验证点＝冒烟；失败替代＝activation_steps_prepend 显式加载宪法节。
2. **tag 漂移幅度**：v7 正式 tag vs 调查日 master 接口面。验证＝tag 落地跑 V1-V9；最迟验证点＝首验；失败替代＝按断裂处置修映射（契约级修复标）。
3. **Windows 工具链**：uv＋render_skill.py 在 win32/Git Bash 可用性。验证＝冒烟本地真跑；最迟验证点＝冒烟；失败替代＝WSL 执行 BMad 或便携降级。
4. **中文路径**：汉字 docs 文件名在 `persistent_facts file:` 引用的兼容性。验证＝冒烟（知识路由注入是否生效）；最迟验证点＝冒烟；失败替代＝ASCII 别名路由文件（项目根单页指向 docs/）。

## 跑通证据计划

冒烟（临时项目，两段）：

- **主段**：实例化 scaffold-bmad → `npx skills add bmad-code-org/BMAD-METHOD`（选九技能＋两模块记录）→ `bmad setup` → 跑一条 oneshot `bmad-build` 小变更 → 断言五项：①AGENTS.md 宪法块与库 scaffold-bmad 逐字节 diff 绿；②plan `context:` 含宪法路由命中的 docs/ 文件；③step-05 摘要含四元组四要素；④推导表从 plan status 推出 IMPLEMENTING；⑤mark done 走四元组核验。
- **降级段**：无 uv 会话走任务卡通道（三行最小卡），推导表状态正确、无静默失败。

## 未验证项

- v7 正式 tag 未落地——基线行暂空，I1-I9 的"对 tag 首验"未执行。
- BMAD 侧未核读文件：bmad-ticket 的 references/（slice/ticket/board/validate/store-setup）、bmad-review lens 文件、step-01/step-05 之外的 step-oneshot、bmad/SKILL.md（hub）、toolsmith 全套——映射表相关细节以首验核对为准。
- 插件市场路径（`bmad-code-org/bmad-plugins`）未实测；npm `bmad-method` 安装器在 v7 线的可用性未测（README 指 v7 走 skills CLI／插件）。
- 冒烟未跑（属实施计划切片③）。
- v6.12 线行为未评估（非目标）。
