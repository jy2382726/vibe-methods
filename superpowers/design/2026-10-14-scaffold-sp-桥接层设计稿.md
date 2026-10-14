# scaffold-sp 桥接层设计稿（superpowers 流程引擎适配）

- 日期：2026-10-14
- 版本：v1.0
- 状态：设计定稿（brainstorming 全流程：双侧深度调研 → 三方案对比选 A → 十二节逐节设计 → 用户逐节批准；含一处用户裁决修订：scaffold-sp 自包含）
- 来源：superpowers v6.3.0 技能文件与 RELEASE-NOTES 实读调研；vibe-methods 全库文件（宪法/开工范式/裁剪指南/防假通过/变更与回滚/写入者公约/交接卡说明/PROMOTION/设计稿 v1.3/实施计划 v2）；本会话两轮用户裁决——①阶段状态唯一属主＝superpowers，入口降级为指针索引；②scaffold-sp 目录独立可复制
- 性质：vibe-methods 库第二脚手架（流程适配层），与 scaffold/（便携流程）并列，共宪法共知识层

## 1. 目标与约束

| 维度 | 决定 |
|---|---|
| 定位 | superpowers 流程引擎 × vibe-methods 标准层的桥接模板集：宪法管标准，技能管流程 |
| 硬约束一 | 无互相打架的真相源：每类真相有唯一属主（§4 座位分配表） |
| 硬约束二 | 不过度耦合 superpowers 任何版本：只依赖 §15 所列八条接口面不变量，全部可检测、可定位、可降级 |
| 手段约束 | 不修改任何 superpowers 技能；一切注入走官方预留扩展点（§2.2） |
| 宪法约束 | 宪法零改动：两模式项目宪法逐字节相同，版本钉子与宪法级修复传播机制不变 |
| 自包含约束 | scaffold-sp/ 目录整体可复制，实例化不触碰 scaffold/ |

## 2. 调研结论（设计证据基础）

### 2.1 版本漂移实测（v6.0.0 → v6.3.0，源：RELEASE-NOTES.md）

已变过、不可依赖的：工件默认路径（`superpowers/plans/` → `docs/superpowers/plans/`）；审查者提示词两合一（v6.0.0）；worktree 目录（`~/.config/…` → 项目 `.worktrees/`）；SDD 草稿区两次搬迁并按计划分目录（v6.0.3 / v6.2.0）；SDD 才有 rulings-not-stalls 与计划 Spec 指针（v6.3.0）；brainstorming 才有 spike/bounded/architectural 分诊（v6.3.0）。

一直稳定的、本设计依赖的：技能名集合；阶段序列（brainstorm → worktree → plan → 执行 → 审查 → finish）；工件种类（设计稿 / 复选框计划 / SDD 台账 / worktree）；计划承重节（Goal / Spec 指针 / Global Constraints / Task N 的 Files+Interfaces+复选框步骤）；优先级规则（用户指令＞技能，v6.1.0 明确确认未变）。

### 2.2 官方预留的五个扩展点（桥接只走这些门）

1. **优先级规则**：using-superpowers 明文用户指令（CLAUDE.md/AGENTS.md）压过技能——"宪法标准层"的法理依据。
2. **计划 Global Constraints 节**：writing-plans 原文 "Every task's requirements implicitly include this section"，且该节原文抄送审查者作注意力透镜——宪法规则直达每个任务与每次审查的官方通道。
3. **工件路径用户偏好覆盖**：brainstorming 与 writing-plans 均注明 "User preferences for … location override this default"；worktree 偏好同理——我方声明路径后，其默认路径漂移与我方无关。
4. **计划 Spec 指针**：计划从设计稿展开、执行者两份都读、冲突以规格为准——设计稿升格为契约权威。
5. **派发提示词由控制者会话内组装**：报告契约、上下文、约束块皆组装点——不改技能即可扩展（如四元组进实现者报告格式）。

### 2.3 冲突定位（调研期真相源座位初查）

双状态机（入口五状态 vs 计划复选框＋SDD 台账）、双任务载体（任务卡 vs Task N）、双前置文档粒度（项目级决策卡 vs 特性级设计稿）、证据标准不对齐（四元组/三态/环境四层 vs verification 门）、审查独立性缺口、双交接格式、双晋升通道——逐项在 §4-§14 裁决。

## 3. 总体结构与复制面（含自包含修订）

```
vibe-methods/scaffold-sp/
├── AGENTS.md                ← 宪法（逐字）＋ 参数卡（12 字段）＋ 流程偏好声明（§5）
├── CLAUDE.md                ← 同源副本（内容一致）
├── 00-项目入口.md            ← 指针索引版（§8，无状态字段）
├── 流程契约.md               ← 语义条约（§4/§9-§14 各裁决＋降级说明）
├── 兼容性契约.md             ← 接口面不变量＋升级重验＋断裂处置（§15）
└── templates/
    ├── 计划模板.md           ← 计划骨架，宪法字段内嵌（§6）
    ├── 设计稿检查单.md        ← 特性级设计稿必答节（§7）
    ├── 决策卡.md             ┐
    ├── 任务卡.md             │
    ├── mock台账.md           ├ 五卡与 scaffold/templates/ 同源复制（逐字节相同）
    ├── 交接卡.md             │
    └── 问题登记卡.md         ┘
```

**实例化复制面**：`scaffold-sp/` 整目录（AGENTS/CLAUDE/入口/两契约 → 项目根；templates/ 七件 → 项目根 `templates/`）＋ 库 `docs/` 整棵平移。不触碰 `scaffold/`。mock台账与决策卡首次使用前由模板复制到项目根（决策卡＝首个立项会话，mock台账＝首次登记 mock 前）。

**同源纪律**（库内双份的治理，详见 §18）：五卡两处逐字节相同；库自检加 diff 断言；模板层晋升改动落点注明"两处同源同步"。

## 4. 座位分配表（流程契约核心节）

| 真相源种类 | 唯一属主 | 属主载体 | 另一方的消费方式 |
|---|---|---|---|
| 任务级执行进度 | superpowers | 计划复选框＋SDD 台账 | 宪法不追踪，入口不存 |
| 项目生命周期阶段 | 推导（不落盘） | 活动计划存在性（§9 推导表） | 宪法元规则二经推导表判定 |
| 特性级需求/契约 | superpowers | brainstorming 设计稿 | 必答节来自检查单；Spec 指针＝契约权威 |
| 项目级决策（档位/whole task） | vibe-methods | 决策卡（项目根，整项目一份） | brainstorming 立项时先读 |
| 任务定义 | superpowers | 计划 Task N | 宪法字段（DoR/影响面/验证计划）内嵌（§6） |
| 完成证据 | superpowers 门＋宪法格式 | verification 技能＋报告契约扩展 | 四元组/环境四层/三态 |
| 审查 | superpowers | 任务审查＋终审 | 异源加座可选（§12） |
| 跨会话交接 | vibe-methods | 交接卡 | 指向计划/台账/worktree（§13） |
| mock 登记 | vibe-methods | mock台账 | 宪法 R3 原样 |
| 经验回流 | vibe-methods | 登记卡→LEDGER→PROMOTION | writing-skills 仅纯流程规则且库外（§14） |
| 知识规则 | vibe-methods | docs/ 路由 | 计划 Global Constraints 列命中文件 |
| 工作区隔离 | superpowers | worktrees | 宪法无对应物 |

判据：每行只有一个写入者；另一方只读或经 §2.2 扩展点注入。

## 5. scaffold-sp/AGENTS.md 三块结构

第一块＝宪法逐字（版本行＝库宪法版本钉子，零改动）。第二块＝参数卡 12 字段（与 scaffold/ 相同，UNKNOWN/禁止编造）。第三块＝**流程偏好声明**（全文草案，约 8 行常驻成本）：

```markdown
## 流程偏好声明（superpowers 流程引擎适配）
- 本项目以 superpowers 为流程引擎：宪法管标准，技能管流程，冲突时宪法优先。
- 设计稿存于 superpowers/design/，实施计划存于 superpowers/plans/（用户偏好，覆盖各技能默认路径）。
- 计划按 templates/计划模板.md 起草：Global Constraints 首项预置四条反射与本计划路由命中的
  docs/ 文件清单；每 Task 含影响面与验证计划节；末任务含收尾固定步骤。
- 特性级设计稿必答节按 templates/设计稿检查单.md；项目立项先读项目根决策卡。
- 流程语义裁决（阶段推导、停机边界、审查加座）见 流程契约.md；superpowers 升级后先跑
  兼容性契约.md 的重验清单再继续。
```

宪法"本文件是唯一常驻方法文件"条款的解释（写入流程契约，不改宪法）：superpowers bootstrap 是 harness 流程指令，非项目方法文件；参数卡与流程偏好声明与宪法同文件落盘，不构成第二常驻文件。

## 6. 计划模板骨架（templates/计划模板.md）

严格沿用 superpowers 计划格式承重结构，宪法字段内嵌。骨架全文：

````markdown
# [特性名] 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [一句话]
**Architecture:** [2-3 句]
**Tech Stack:** [关键技术]
**Spec:** superpowers/design/YYYY-MM-DD-[特性名]-设计稿.md
（计划从设计稿展开，执行者两份都读；规格与本文冲突时以规格为准并停下报告。）

## Global Constraints（每任务隐含包含；审查者注意力透镜）
- 【宪法反射，逐字】R1-R4 四条从项目 AGENTS.md 逐字复制
- 【路由命中】本计划工作按宪法阶段路由表逐行判定命中的 docs/ 文件清单
- 【档位与裁剪】档位＝决策卡所写；本计划裁剪与例外：规则/理由/风险/补偿
- 【授权边界】参数卡 allowed_write_scope 与 prohibited_and_approval_boundaries 逐字
- 【问题登记】任一任务发生返工/脏数据/花错钱，收尾前先填 templates/问题登记卡.md（复制至项目根）
- 【停机类】违反任一反射的动作不可由 ruling 消化：停机请示或先补齐反射要求（见 流程契约.md）

## 立项检查（DoR 五问，未过不开工）
1 验收样例存在吗？（设计稿"目标与非目标"的可反驳样例）
2 权威契约定了吗？（设计稿状态机/所有权/不变量）
3 外部依赖可用或有登记替身吗？（mock台账）
4 未决问题低于开工阈值吗？（追问预算：只问会改变范围/权限/验收的问题，不得为省轮数在信息不足时猜测）
5 失败路径与非目标写清了吗？

---

### Task N: [组件名]

**Files:** Create / Modify / Test 精确路径
**Interfaces:** Consumes / Produces 精确签名
**影响面与回滚（R2 落点）：** 受影响调用者/数据/配置/测试/文档；回滚方式；数据形态变化→列下游消费点
**验证计划：** 首项＝最高风险最小探针；按 docs/30-验收/防假通过.md④ 选验证层；代码类任务照 TDD 步骤

- [ ] **Step 1: 写失败测试**（实际测试代码）
- [ ] **Step 2: 跑测试确认失败**（命令＋期望输出）
- [ ] **Step 3: 最小实现**（实际实现代码）
- [ ] **Step 4: 跑测试确认通过**
- [ ] **Step 5: 提交**

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### 末任务：收尾固定步骤
- [ ] 全计划完成声明四元组汇总
- [ ] mock 核对：grep -rn "MOCK-PENDING:" 清零或台账已登记逾期
- [ ] 本计划若发生返工/脏数据/花错钱 → 问题登记卡已填
````

机制说明：Global Constraints 借 superpowers 自身的"每任务隐含包含＋审查者透镜"语义直达每个实现者与审查者；Task 内三节随 task-brief 提取进派发简报——不改任何技能。末任务可并入最后一个功能任务或单列（纯文档工程可无 TDD 步骤，验证计划改断言式命令）。

## 7. 设计稿检查单（templates/设计稿检查单.md）

首行指针→docs/10-开工/开工范式.md。必答节（源自语义契约＋十二项合同，按风险可省略但关键排除留理由）：目标与非目标（可反驳验收样例：≥1 成功场景＋≥1 失败/禁止场景）／名词表（核心名词用户心智模型）／数据流矩阵／状态机与所有权／持久化不变量／决策与失败分支／契约影响面（对称调用点、下游消费者）／切片与恢复／约束与授权／待证假设（验证方法＋最迟验证点＋失败替代路线）／跑通证据计划（brownfield＝先跑通现状；greenfield＝walking skeleton）／未验证项。

自载档位门槛：spike 与 bounded 路径不要求本单（裁剪指南既有授权）；architectural 路径必答。

## 8. 入口指针索引（scaffold-sp/00-项目入口.md）

```markdown
# 项目入口
当前活动计划：无（或指向 superpowers/plans/…，附工作区位置）
现行文档：（决策卡/设计稿/交接卡链接列表）
库版本钉子：见项目根 AGENTS.md 宪法头部版本行；升级比对走库 CHANGELOG
最后写入时间 / 会话工具名

> 更新本文件前必须重读全文；发现"最后写入时间"晚于本会话开工时间即停止并报告冲突（写入者公约）。
> 阶段不入本文件：由 流程契约.md 推导表从活动计划推导。多计划并行时本节列出全部活动计划及各自工作区。
```

写入时机＝阶段边界（设计稿完成/计划生成/计划完成/交接卡创建），单写者纪律照写入者公约。

## 9. 阶段推导表（宪法元规则二的 SP 解释，入流程契约）

"活动计划"定义：入口"当前活动计划"指针所指、且复选框未全勾或 SDD 台账无完成记录的计划。

| 现场事实 | 推导状态 | 主要路由行 |
|---|---|---|
| 无设计稿且无活动计划 | AWAITING_REQUIREMENTS | 开工范式、裁剪指南 |
| 有设计稿、无活动计划 | PLANNING | 开工范式、裁剪指南 |
| 有活动计划 | IMPLEMENTING | **＝该计划 Global Constraints 的路由清单** |
| 活动计划全任务完成且有完成记录 | DELIVERED | 防假通过 |
| 存在交接卡且残留首行标暂停 | PAUSED | 交接卡说明 |

IMPLEMENTING 状态的"主要路由行"就是活动计划的路由清单——宪法元规则二原样成立，输入从入口状态字段换成推导，宪法零改动。

## 10. 自治语义与停机映射（入流程契约）

- SDD 四类停机（不可逆/安全敏感/worktree 外副作用/计划全坏）照旧有效。
- **追加不可 ruling 消化的停机类**（经 Global Constraints 生效）：R1-R4 反射级风险动作（越权动工、未列影响面、未登记 mock、无四元组声称完成）——反射是底线，不是可裁定事项。
- 裁剪指南暂停条件的映射：授权不足→停机类；目标冲突→以设计稿为权威（Spec 指针条款）裁定，可 ruling；可能损坏非任务数据→停机类；关键依赖不可用→BLOCKED 状态契约；关键验证无法完成→INCONCLUSIVE，不得标完成。
- ruling 全部记 SDD 台账（其自带机制），终审 "Rulings I made" 清单交用户复核——落实宪法"报告冲突不静默绕过"。
- SDD 不可用（无子代理的 harness）→ executing-plans 照跑，计划模板字段照填。
- systematic-debugging 等调试技能是流程，宪法路由"修 bug"命中的变更与回滚/数据正确性是标准——路由是知识路由，不是流程所有权声明；两者叠加不冲突。

## 11. 裁剪与例外通道（入流程契约）

superpowers 技能无条件触发与按风险裁剪的张力，经优先级规则化解：用户在会话内明示跳过某技能步骤时，技能让位于用户指令；跳过必须记录——记录在计划 Global Constraints 例外项或任务卡例外节（规则/理由/风险/补偿），与裁剪指南"例外＝有记录的裁剪"同构。demo 档位据此可轻装，不留静默省略。

## 12. 审查与异源加座（入流程契约）

任务审查＋终审照 superpowers。异源加座为按条件启用项：档位＝企业级或涉单向门变更 → 终审跨 harness 独立跑一遍（用 superpowers 的 code-reviewer 提示词模板、异厂 CLI 执行，只交目标/diff/契约与证据，不递诱导性结论）；无法安排时在计划例外节记录"异源不可得"。审查建议采纳前反向三验（事实可验/与既有约束一致/代价评估），与 receiving-code-review 流程叠加。

## 13. 交接（入流程契约）

计划内恢复靠 SDD 台账（自带恢复语义）；跨会话/跨工具/上下文污染 → 交接卡六字段照旧："最后可信版本"指 git 提交，"精确下一步"指计划未完任务，"活跃决策"收纳未复核 ruling，台账位置字段写"以当前技能解析的工作区为准"（不硬编码路径）。台账随工作区删除消失，PAUSED 时交接卡是唯一持久交接物；设计稿/计划/git 是持久记录。

## 14. 经验回流单一化（入流程契约）

一切教训走问题登记卡→LEDGER→PROMOTION（不变）。纯 superpowers 用法经验也先进 LEDGER；晋升判定为"纯流程引擎规则"才用 writing-skills 成技能，且产物在库外（库不收录技能）。防膨胀门照常把关。

## 15. 兼容性契约（templates 之外的独立文件，scaffold-sp/兼容性契约.md）

**依赖不变量清单**：

| # | 不变量 | 断裂症状 |
|---|---|---|
| I1 | 技能名集合（brainstorming/writing-plans/executing-plans/subagent-driven-development/test-driven-development/systematic-debugging/requesting-code-review/receiving-code-review/verification-before-completion/using-git-worktrees/finishing-a-development-branch） | 技能不存在或改名 |
| I2 | 阶段序列 brainstorm→worktree→plan→执行→审查→finish | 阶段缺失或重排 |
| I3 | 工件种类：设计稿/复选框计划/SDD 台账/worktree | 某类工件消失 |
| I4 | 计划承重节：Goal/Spec 指针/Global Constraints（任务隐含包含）/Task N Files+Interfaces | 节消失或语义弱化 |
| I5 | 优先级规则：用户指令＞技能 | 条款被删 |
| I6 | 用户偏好覆盖（工件路径/worktree） | 条款被删 |
| I7 | Spec 权威：计划从规格展开、冲突以规格为准 | 条款被删 |
| I8 | 派发报告契约可由组装扩展（Status 枚举开放于派发方） | 报告格式封闭化 |

**升级重验清单**（superpowers 更新后、继续项目前跑；方式是读当前版技能文件核对**语义存在性**，不依赖记忆中的条款文本）：
V1 逐技能名核对存在 → V2 读当前版 writing-plans 核对 Global Constraints 语义 → V3 读当前版 using-superpowers 核对优先级条款 → V4 核对 brainstorming/writing-plans 偏好覆盖条款 → V5 在临时项目用当前版 writing-plans 生成一份小计划，核对其产出仍含四承重节与复选框语法、且与计划模板兼容。

**断裂处置**：兼容性契约页记"版本 X 断裂于 I#"→ 库侧修模板/条约（走 CHANGELOG）→ 或该项目临时降级便携模式（宪法＋路由＋任务卡通道仍在）。首验基线（对 6.3.0 的 V1-V5 结果）留档于本文件。

**诚实边界**：本设计承诺的是断裂可检测＋可定位＋可降级，不是对任意未来大改的免疫——这是不修改技能前提下可达的上限。

## 16. 实例化与降级

- 库 README 增"两种流程模式"节：scaffold/（便携，Pi/无插件工具）与 scaffold-sp/（superpowers），复制面与落位表各自列出；维护节增五卡同源校验命令。
- **降级安全**：SP 实例化项目被无插件工具打开时，宪法＋路由＋推导表照常工作（推导输入是复选框/文件存在性，工具中立）；执行计划＝手动跟复选框；新工作走任务卡通道——标准层从不缺席。
- 两契约文件与 docs/ 同版本故事：实例化时复制、库升级按需刷新、宪法级修复强制请示合并。

## 17. 验收冒烟

1. 实例化临时项目 → 断言：宪法逐字节＝库宪法；AGENTS.md 三块齐全；全部模板/契约指针可解析。
2. demo 档度特性全流程（brainstorm→检查单→计划模板→SDD 两任务→finish）→ 断言：入口未被写入任何状态字段；计划含四反射＋路由清单；任务报告含四元组与环境四层；触发 mock 时台账有登记。
3. 降级测试：模拟无插件会话读宪法＋入口 → 推导表不误报冲突、元规则二可用。
4. 对当前 6.3.0 跑 V1-V5 首验并留档基线。
5. 异源加座路径走通一次（可选）。
6. 库级：五卡 diff 断言（scaffold/templates ↔ scaffold-sp/templates）为空。

## 18. 库治理集成

- scaffold-sp 入库走 PROMOTION，防的具名风险："双方法体系管辖权未定义导致的状态双源与停车请示"。
- 同源纪律：五卡两处逐字节相同，库自检加 diff 断言，模板层晋升改动落点注明"两处同源同步"。
- 术语表补 9 条：流程契约、流程偏好声明、座位分配（唯一属主）、活动计划、推导状态、兼容性重验、异源加座、计划模板、设计稿检查单。
- 库 CHANGELOG 记版本行（版本号实施时按语义化定，功能集新增→次版本号提升）；scaffold/ 便携模式零改动。
- 库自身后续维护继续 dogfooding SP 流程（设计稿/计划落 superpowers/ 目录）。

## 19. 边界与非目标

- 不修改任何 superpowers 技能；不做 superpowers 插件/技能（标准层不做流程层的事）。
- 不承诺对 superpowers 任意未来版本的免疫（上限见 §15 诚实边界）。
- 不改变便携模式 scaffold/ 与库既有治理文件（PROMOTION/LEDGER/CHANGELOG）。
- 异源加座不内置自动化（跨 harness 调用由用户发起），只留通道与记录格式。

## 20. 实施顺序（供实施计划展开）

1. 写 流程契约.md（核心条约，§4/§9-§14）。
2. 写 templates/计划模板.md 与 设计稿检查单.md。
3. 写 兼容性契约.md（含对 6.3.0 首验留档）。
4. 写 AGENTS.md（宪法逐字＋参数卡＋流程偏好声明）与 CLAUDE.md 同源副本。
5. 写 00-项目入口.md 指针版。
6. 五卡同源复制进 scaffold-sp/templates/，跑 diff 断言。
7. README 增"两种流程模式"节与维护命令；术语表补 9 条；CHANGELOG 记行。
8. 全库自检扩展：指针对账覆盖 scaffold-sp；五卡 diff；scaffold-sp AGENTS.md 宪法块与库 AGENTS.md 逐字节一致。
9. 冒烟剧本 §17 全项。

## 21. 修订记录

- v1.0（2026-10-14）：调研→方案对比（A 库内第二脚手架 / B 独立库 / C 单脚手架覆盖层，选 A）→十二节设计经用户逐节批准。含用户裁决修订一处：scaffold-sp 目录自包含（五卡同源复制＋diff 断言），实例化不触碰 scaffold/。
