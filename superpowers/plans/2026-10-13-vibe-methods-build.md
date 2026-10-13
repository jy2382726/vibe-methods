# vibe-methods 个人方法库实施计划（v2）

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按设计稿 v1.3 在 `vibe-methods/` 仓库内建成个人 vibe coding 方法库——宪法 + 12 个知识文件 + 5 张模板 + 晋升协议，并用带断言层的机械自检与实例化冒烟验证。

**Architecture:** 三层加载模型（常驻宪法 ≤60 行 / 模板携带加载 / AGENTS.md 路由兜底）；内容从四份源材料按设计稿 §5 裁剪地图搬运，全库剥离课程痕迹；文档工程，无运行时代码，验证 = 断言式命令 + 负向自测。

**Tech Stack:** Markdown、git、Git Bash（GNU grep/sed/wc/mktemp/awk）。

**Spec:** `superpowers/design/2026-10-13-vibe-methods-库设计稿.md`（**v1.3**；本计划从它展开，执行者必须同时持有两份文件。规格与本文冲突时以规格为准并停下报告。）

## Global Constraints

- 语言：全部文件简体中文。内容唯一来源 = 四份源材料（下表），**不得凭记忆或想象编写规则正文**；规格 §5 地图标"剔除"的内容禁止出现。
- 可移植：不引入任何工具专属机制（无 hooks/skills/插件引用）。
- 库根 `AGENTS.md`（纯宪法）≤60 行；宪法正文 = 规格 §4 代码块**逐字复制**（v1.3 版，元规则二引用的是库内路径 docs/10-开工/开工范式.md，非规格章节号）。
- 一主题一文件；路由/指针只指向整文件，禁止章节号引用；库文件内不得出现对规格章节号（§N）的引用——引用一律写成库内文件路径。
- 全库禁止出现：`[[双链]]`、`[S数字]` 来源标记、I/P/D 台账编号任何变体（含 `[I34]`、裸 `I96`、全角括号/数字、范围式 `[S14-S16]`）；历史教训一律写成 `【教训】一句话` 白话注脚。
- 每个 docs 文件末尾加"来源"脚注：一行列出源文档节号（如 `来源：工程规范§6、SOP§5`——节号仅在脚注中出现，是出处追溯不是内部引用）。
- **断言层纪律**：每条验证必须是 `[ 实际 = 期望 ] || { 报错; exit 1; }` 形式的命令，禁止"命令 + # 期望注释"式裸检查；`grep -c` 计的是**行数**、多文件时输出 `路径:计数`，需要计次数用 `grep -o … | wc -l`，需要只输出匹配内容加 `-h`；每类检测器（剥离扫描、路由对账、MISSING 循环）在首次正式使用前必须先做一次**负向自测**（塞入已知假样本，确认它真的报警）。
- 行数约束：只有上限没有下限（短节允许 1-3 行）；每个文件的上限配 `wc -l` 断言；上限与骨架内容冲突时**内容完整优先**，由 Task 16 Step 4 地图对账兜底，此时放宽上限须在执行记录中注明。
- 提交：信息以 `docs:`/`feat:`/`chore:`/`test:` 开头，以 `Co-Authored-By: Claude Code <noreply@anthropic.com>` 结尾（第二个 `-m`）；`git add` 用显式路径；"跳过提交"的判断命令为 `if git status --porcelain | grep -q .; then …commit…; else echo 无修改跳过; fi`。
- 常用校验命令均在仓库根执行。仓库根绝对路径（冒烟测试回程用）：`E:/编成教程/赋范大模型教程/【专题课】Pi Agent 快速入门实战/Part 4. 交付 Pi 应用——从双端 Spec 到业务迁移/vibe-methods`

**源材料（只读，绝不修改）**——路径相对 `vibe-methods/`：

| 代号 | 文件 |
|---|---|
| 工程规范 | `../第四节课其他资料/项目材料/项目开工演示包/docs/方法/工程规范.md` |
| SOP | `../第四节课其他资料/项目材料/项目开工演示包/docs/方法/企业级SPEC驱动开发全周期SOP.md` |
| 防返工 | `../第四节课其他资料/项目材料/项目开工演示包/docs/方法/大型项目防返工开工范式.md` |
| 口述 | `../第四节课其他资料/项目材料/项目开工演示包/课堂口述提示词.md` |

---

### Task 1: 仓库基线 + 骨架 + 宪法（AGENTS.md + CLAUDE.md）

**Files:**
- Create: `AGENTS.md`、`CLAUDE.md`、`docs/00-术语表.md`（本任务仅占位：`# 术语表` + `（Task 2 填充）`）、`docs/10-开工/`、`docs/20-实施/`、`docs/30-验收/`、`docs/40-变更与恢复/`、`scaffold/templates/.gitkeep`

**Interfaces:**
- Produces: 库根 `AGENTS.md` = 纯宪法（Task 3 的 scaffold AGENTS.md 复制它）；11 个路径清单（Task 16 逐一核对用）；目录骨架。

- [ ] **Step 1: 提交既有基线并建骨架**

仓库内已有未提交的 `superpowers/`（设计稿与本计划），先单独入库，避免被后续库文件提交卷走：

```bash
git add superpowers && git commit -m "docs: 设计稿 v1.3 与实施计划 v2 入库" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
mkdir -p docs/10-开工 docs/20-实施 docs/30-验收 docs/40-变更与恢复 scaffold/templates
touch scaffold/templates/.gitkeep docs/00-术语表.md
printf '# 术语表\n（Task 2 填充）\n' > docs/00-术语表.md
```

- [ ] **Step 2: 写宪法**

把规格 §4 的 markdown 代码块内容（从 `# 项目宪法（常驻）` 到边界节末行，v1.3 版）逐字复制进 `AGENTS.md`，版本号写 `v1.0`。不得增删改任何行。

- [ ] **Step 3: 同源副本**

```bash
cp AGENTS.md CLAUDE.md && diff AGENTS.md CLAUDE.md && echo COPY_OK
```
期望输出 `COPY_OK`。

- [ ] **Step 4: 宪法路径清单断言**

```bash
n=$(grep -oE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u | wc -l); [ "$n" -eq 11 ] || { echo "FAIL: 路径数 $n ≠ 11"; exit 1; }
grep -oE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u
```
第二条的期望输出**恰为此 11 行**（逐行比对，多一行少一行都 FAIL）：
```
docs/00-术语表.md
docs/10-开工/开工范式.md
docs/10-开工/裁剪指南.md
docs/20-实施/AI应用规则.md
docs/20-实施/代码规则.md
docs/20-实施/数据正确性.md
docs/20-实施/配置与环境.md
docs/30-验收/防假通过.md
docs/40-变更与恢复/变更与回滚.md
docs/40-变更与恢复/交接卡说明.md
docs/40-变更与恢复/写入者公约.md
```
构成说明：8 个路由文件 + 高危触发新增的配置与环境.md 与写入者公约.md（数据正确性.md 在路由与触发中重复、开工范式.md 在路由与元规则中重复，均被 sort -u 去重）+ 首行引语里的 docs/00-术语表.md。

- [ ] **Step 5: 行数断言与提交**

```bash
[ "$(wc -l < AGENTS.md)" -le 60 ] || { echo "FAIL: 宪法超过 60 行"; exit 1; }
git add AGENTS.md CLAUDE.md docs scaffold && git commit -m "docs: 库骨架与宪法 v1.0（AGENTS.md+CLAUDE.md）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 2: 术语表 + LEDGER + CHANGELOG + README

**Files:**
- Create: `docs/00-术语表.md`（覆盖占位）、`LEDGER.md`、`CHANGELOG.md`、`README.md`

**Interfaces:**
- Produces: 术语表（全库正名依据，43 条）；LEDGER/CHANGELOG 表头（宪法边界与 PROMOTION 引用）。

- [ ] **Step 1: 写术语表**

按规格 §7 种子清单（43 个分组条目）建四列表：`正名 | 一句话定义 | 业界对应 | 源材料别名/出处`。出处定位规则：规格 §7 括注了源的 8 条直接用；其余条目先查规格 §5 地图行名；**地图行名查不到的（如 黄金集、保留样本、fitness function、brownfield/greenfield、whole task、档位、标记词、变更协议、回滚验证），在四份源材料全文检索词条定位节号**（例：黄金集→防返工§3.7"评测标尺先行"、whole task→防返工§3.1、fitness function→防返工§3.7 升级条件）。仍找不到出处的条目不得编造——停下报告。**斜线复合词条**（"学习性/失控性返工""最迟决策点/验证点""单向门/双向门""walking skeleton/tracer bullet" 等）：正名列只写第一个成分，其余成分写入"源材料别名"列——保证正名单元格是单个可检索词条（Task 16 的覆盖检查以正名首个空格前片段为键）。**walking skeleton 条目的别名列必须含"跑通证据"**（决策卡与开工范式正文使用的中文正名，规格 §7 已注明）。

- [ ] **Step 2: 写 LEDGER 与 CHANGELOG**

`LEDGER.md`：
```markdown
# 跨项目问题总账
条目由各项目"问题登记卡"在库复核时誊入；晋升判据（复发≥2 或单次代价超阈值）在此计数。

| 日期 | 项目 | 现象 | 根因 | 修复 | 代价 | 证据 | 复发# |
|---|---|---|---|---|---|---|---|
```
`CHANGELOG.md`：
```markdown
# 库变更记录
"宪法级修复"行必须打标；老项目开工比对宪法版本与本表后按 README 版本规则请示合并。

| 日期 | 版本 | 类型 | 变更 | 防的具名风险 |
|---|---|---|---|---|
| 2026-10-13 | v1.0 | 建库 | 初始版本 | — |
```

- [ ] **Step 3: 写 README**

章节：① 这是什么（一句话 + 规格 §1 定位三行）；② 实例化步骤：复制面与落位表——**改写自规格 §2 规则 1，改写时把规格内部指代替换为库内引用**（"见 §7 版本规则"→"见库 CHANGELOG.md"，其余 §N 指代一律删除或改文件路径），复制面与落位内容不变；③ 晋升入口：指向 PROMOTION.md 与 LEDGER.md；④ 出处与边界：三行（源材料四份、规格 §9 前三条边界、规则语气以 docs/10-开工/裁剪指南.md 为准）。

- [ ] **Step 4: 断言式验证**

```bash
n=$(awk -F'|' 'NF==6 && $2!="" && $2 !~ /^-/ && $2 !~ /正名/' docs/00-术语表.md | wc -l); [ "$n" -ge 43 ] || { echo "FAIL: 术语条目 $n < 43"; exit 1; }
grep -q '^| 日期 | 版本 | 类型 | 变更 | 防的具名风险 |$' CHANGELOG.md || { echo "FAIL: CHANGELOG 表头"; exit 1; }
grep -q 'CHANGELOG' README.md || { echo "FAIL: README 未指向 CHANGELOG"; exit 1; }
grep -qE '§[0-9]' README.md && { echo "FAIL: README 含规格章节号悬空引用"; exit 1; } || echo PASS
```

- [ ] **Step 5: Commit**

```bash
git add docs/00-术语表.md LEDGER.md CHANGELOG.md README.md && git commit -m "docs: 术语表/LEDGER/CHANGELOG/README" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 3: scaffold 三件（项目 AGENTS.md / CLAUDE.md / 00-项目入口.md）

**Files:**
- Create: `scaffold/AGENTS.md`、`scaffold/CLAUDE.md`、`scaffold/00-项目入口.md`

- [ ] **Step 1: 写 scaffold/AGENTS.md**

三段结构：
1. 宪法全文：逐字复制库根 `AGENTS.md`（保持 `v1.0` 版本行——钉版本）。
2. 参数卡（规格 §6 定死的 12 字段，YAML 形式，值全部 `UNKNOWN  # 禁止编造，开工时填写`）：
```yaml
project:
  name: UNKNOWN
  users_and_core_task: UNKNOWN
  goals_and_acceptance: UNKNOWN
  non_goals: UNKNOWN
engineering:
  stack_and_versions: UNKNOWN
  contracts_and_invariants: UNKNOWN
  real_dependencies_and_allowed_stubs: UNKNOWN
quality:
  input_sizes_and_growth: UNKNOWN
  data_sensitivity_and_permission_boundaries: UNKNOWN
  autonomous_cost_limits: UNKNOWN
delivery:
  allowed_write_scope: UNKNOWN
  prohibited_and_approval_boundaries: UNKNOWN
```
（stage_and_risk 已并入决策卡"档位"，repository_state 已并入 00-项目入口——不写进参数卡。）
3. 入口指针一行：`当前状态与现行文档见 00-项目入口.md。`

- [ ] **Step 2: 副本与入口文件**

```bash
cp scaffold/AGENTS.md scaffold/CLAUDE.md && diff scaffold/AGENTS.md scaffold/CLAUDE.md && echo COPY_OK
```
`scaffold/00-项目入口.md`：
```markdown
# 项目入口
状态：AWAITING_REQUIREMENTS
最后写入时间：填写本会话开工时间
会话工具名：填写当前工具

## 现行文档
（暂无——需求/设计/Spec 按阶段生成后在此登记链接）

## 下一步
让 Agent 读取本文件与 AGENTS.md，复述约束并追问。

> 更新本文件前必须重读全文；发现"最后写入时间"晚于本会话开工时间即停止并报告冲突。
> 状态集合：AWAITING_REQUIREMENTS / PLANNING / IMPLEMENTING / DELIVERED / PAUSED（映射见库 docs/10-开工/开工范式.md 入口状态机节）。
```

- [ ] **Step 3: 断言式验证**

```bash
n=$(grep -o 'UNKNOWN' scaffold/AGENTS.md | wc -l); [ "$n" -eq 12 ] || { echo "FAIL: UNKNOWN 出现 $n 次 ≠ 12"; exit 1; }
for fld in name users_and_core_task goals_and_acceptance non_goals stack_and_versions contracts_and_invariants real_dependencies_and_allowed_stubs input_sizes_and_growth data_sensitivity_and_permission_boundaries autonomous_cost_limits allowed_write_scope prohibited_and_approval_boundaries; do grep -q "$fld" scaffold/AGENTS.md || { echo "FAIL: 缺字段 $fld"; exit 1; }; done; echo FIELD_OK
grep -q '最后写入时间' scaffold/00-项目入口.md || { echo FAIL; exit 1; }
grep -q '入口状态机节' scaffold/00-项目入口.md || { echo FAIL; exit 1; }
```
期望 `FIELD_OK` 且无 FAIL。

- [ ] **Step 4: Commit**

```bash
git add scaffold/AGENTS.md scaffold/CLAUDE.md scaffold/00-项目入口.md && git commit -m "feat: scaffold 宪法+参数卡+入口状态机" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 4: 决策卡 + 任务卡模板

**Files:**
- Create: `scaffold/templates/决策卡.md`、`scaffold/templates/任务卡.md`

**Interfaces:**
- Produces: 任务卡"例外节"（宪法边界第 3 条落点）、末行触发行（Task 14 引用）、决策卡"验收样例"与"跑通证据"字段（开工范式对应节落点）。

- [ ] **Step 1: 写决策卡**

首行：`> 先读 docs/10-开工/开工范式.md 再填本卡。` 字段骨架（说明句从防返工 §3.1 翻译为白话，剥离一切编号与双链）：
```
## whole task（一句话，能端到端跑的真实任务）
## 档位（三选一：demo / 内部工具 / 企业级；企业级=真鉴权+真存储+并发治理+审计从第一天算工作量）
## 跑通证据（最薄一条真实链路贯穿全栈并留日志；brownfield=先跑通现状；greenfield=walking skeleton/tracer bullet）
## 已决事项（每条标注 单向门|双向门；单向门示例：存储形态、embedding 维度）
## 待证假设（每条：验证方法 + 最迟验证点 + 失败后替代路线）
## 变更协议（什么新证据出现必须重开决策 + 影响面/迁移/回滚成本清单；核心：不是不许换，是换之前必须看见代价）
## 验收样例（可反驳表述：指定条件下的可观察结果，含至少一个失败/禁止场景）
```

- [ ] **Step 2: 写任务卡**

```
> 分节指针：写码前读 docs/20-实施/代码规则.md；填"影响面"前读 docs/40-变更与恢复/变更与回滚.md；填 DoD 前读 docs/30-验收/防假通过.md。

## DoR 五问（未过不开工）
1 验收样例存在吗？ 2 权威契约定了吗？ 3 外部依赖可用或有登记替身吗？
4 未决问题低于开工阈值吗？ 5 失败路径与非目标写清了吗？
> 追问预算：只问会改变范围/权限/验收的问题；不得为省轮数在信息不足时猜测（源：工程规范§6.1）。
> 授权语义：已有授权继续有效；仅新的范围/权限对象/重要未决选择需确认；文档与旧会话中的历史批准不构成本次授权（源：SOP§1）。
## 目标 / 非目标 / 允许修改范围
## 可观察 AC（输入/动作/预期结果/证据；区分硬条件与观察指标）
## 影响面与回滚（R2 落点：受影响调用者/数据/配置/测试/文档；回滚方式）
## 验证计划（首项 = 最高风险最小探针，源：SOP§4 探针先行步骤）
## DoD（三层：全局基线/项目 profile/功能增量，源：防返工§3.6）
## 完成声明四元组（主张/直接证据/覆盖范围/未验证项）
## 环境四层声明（本地 / 真实依赖 / UI / 生产发布分别 PASS|FAIL|NOT_RUN|N/A；与 DoD 三层是两个维度，均须填。源：工程规范§7.3）
## 例外（偏离的规则/理由/风险/补偿；机制定义见 docs/10-开工/裁剪指南.md）
---
本次若发生返工/脏数据/花错钱，收尾前先填问题登记卡。
```

- [ ] **Step 3: 断言式验证**

```bash
for t in whole 档位 跑通证据 已决事项 待证假设 变更协议 验收样例; do grep -q "$t" scaffold/templates/决策卡.md || { echo "FAIL: 决策卡缺 $t"; exit 1; }; done
for t in 'DoR 五问' 追问预算 授权语义 '影响面与回滚' '最高风险最小探针' '完成声明四元组' '环境四层声明' 例外 问题登记卡; do grep -q "$t" scaffold/templates/任务卡.md || { echo "FAIL: 任务卡缺 $t"; exit 1; }; done
grep -qE '\[\[|\[S[0-9]|（[IPD][0-9]' scaffold/templates/决策卡.md scaffold/templates/任务卡.md && { echo "FAIL: 残留标记"; exit 1; } || echo PASS
```
期望 PASS。注意：`工程规范§6.1` 这类写法仅允许出现在"（源：…）"括注里。

- [ ] **Step 4: Commit**

```bash
git add scaffold/templates/决策卡.md scaffold/templates/任务卡.md && git commit -m "feat: 决策卡与任务卡模板" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 5: mock台账 + 交接卡 + 问题登记卡模板

**Files:**
- Create: `scaffold/templates/mock台账.md`、`scaffold/templates/交接卡.md`、`scaffold/templates/问题登记卡.md`
- Delete: `scaffold/templates/.gitkeep`

- [ ] **Step 1: 写三张卡**

`mock台账.md`（自足，无外读指针）：
```
# mock 台账
规则：允许 mock，禁止不登记的 mock。逾期未接真自动升为阻断项。
统一标记词：MOCK-PENDING:（代码内注释必须含此词）
| 登记日 | 位置(文件:行) | 用途 | 真实消费点 | 截止阶段 |
汇总命令：grep -rn "MOCK-PENDING:" . | grep -v mock台账
```
`交接卡.md`（首行 `> 先读 docs/40-变更与恢复/交接卡说明.md`）：
字段：最后可信版本 / 已验证证据 / 活跃决策 / 已知失败模式 / 残留 / 精确下一步（每字段一行说明，内容从防返工 §4"会话交接契约"+SOP §8"任务下发/中断续跑"翻译）。
`问题登记卡.md`（首行 `> 规则与晋升判据见库 PROMOTION.md；复核时条目誊入库根 LEDGER.md`）：
字段表：现象 / 根因 / 修复 / 代价 / 证据；顶部红线：`未填全五字段不得声称已修复。`

- [ ] **Step 2: 断言式验证与清理**

```bash
n=$(grep -o 'MOCK-PENDING' scaffold/templates/mock台账.md | wc -l); [ "$n" -ge 2 ] || { echo "FAIL: MOCK-PENDING $n < 2"; exit 1; }
grep -q '未填全五字段不得声称已修复' scaffold/templates/问题登记卡.md || { echo FAIL; exit 1; }
grep -q '交接卡说明' scaffold/templates/交接卡.md || { echo FAIL; exit 1; }
grep -q 'PROMOTION' scaffold/templates/问题登记卡.md || { echo FAIL; exit 1; }
rm scaffold/templates/.gitkeep && echo CLEAN_OK
```

- [ ] **Step 3: Commit**

```bash
git add scaffold/templates && git commit -m "feat: mock台账/交接卡/问题登记卡模板" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 6: docs/10-开工/开工范式.md

**Files:**
- Create: `docs/10-开工/开工范式.md`

**来源与骨架**（正文从源翻译；本文件是宪法元规则二与入口文件共同指向的"入口状态机节"宿主）：

| 节 | 内容 | 来源 |
|---|---|---|
| 引言 | 定性一句：返工修复在实证复盘里占相当比例、其中大多数本可在开工前或用轻量机制消除——这就是本范式存在的理由（**不带任何具体分数**） | 防返工§0（定性化） |
| 三原理 | 显式化并转可执行约束 / 反馈回路半径 / 变更=影响面+迁移回滚+回归证据 | 防返工§1 |
| 主线流程总览 | 七阶段表 + "依赖关系非瀑布、新证据可回退" | 工程规范§3 |
| 入口状态机 | **五状态映射表**（状态/进入条件/本阶段产出/主要路由行，逐字采用规格 §2 规则 3 的表）+ 节奏约束"一次只产出一个文档，产完即更新入口" | 规格§2 规则 3 + 口述模式① |
| 返工四源诊断 | 意图未决（检查单含"关键选型的最迟决策点登记了吗"问句）/契约不明/反馈迟滞/变更失控四张检查单（白话失败故事替换一切编号）+ 学习性 vs 失控性区分 + 剩余约两成本质不可前置清单 + **五条典型返工链的白话版**（多文件静默丢失连锁、慢任务×短超时假失败、超时数值反复横跳、参数接真半途语义全错、数据清理三度误伤——各 2-3 行，标注属哪一源） | 防返工§2 + 附录 |
| 语义契约 | 名词表/数据流矩阵/状态机/所有权/持久化不变量 + 设计四问 | 防返工§3.2 + 工程规范§3.2 |
| 可反驳需求 | 可观察成功场景 + 关键失败/禁止场景；可见入口对应必要操作、不因 SDK 暴露就要求手动装配 | 工程规范§3.1（含末段） |
| 十二项合同 | 十二行精简表（何时需要列保留） | SOP§3 |
| 唯一事实源与入口规则 | 契约与决策卡是共同真相源；阶段结果增量回填、入口指针唯一、不整体重写 | 防返工§4 + SOP§8 |

- [ ] **Step 1: 按骨架编写正文**（总量 ≤180 行；表格优先；短节可 1-3 行）
- [ ] **Step 2: 断言式验证**

```bash
for t in 反馈回路半径 学习性返工 失控性返工 数据流矩阵 持久化不变量 最迟决策点 AWAITING_REQUIREMENTS PLANNING IMPLEMENTING DELIVERED PAUSED 一次只产出一个文档; do grep -q "$t" docs/10-开工/开工范式.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < docs/10-开工/开工范式.md)" -le 180 ] || { echo "FAIL: 超行数上限"; exit 1; }
grep -qE '\[\[|\[S[0-9]|（[IPD][0-9]|[IPD][0-9]{2}[^:0-9年]|１/３|[０-９]' docs/10-开工/开工范式.md && { echo "FAIL: 残留标记或量化数字"; exit 1; } || echo CLEAN_OK
tail -1 docs/10-开工/开工范式.md
```
末行期望：`来源：防返工§0-4、工程规范§3、SOP§3/§8、口述模式①`（逐字）。

- [ ] **Step 3: Commit**

```bash
git add docs/10-开工/开工范式.md && git commit -m "docs: 开工范式（三原理/入口状态机/四源/语义契约/十二项合同）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 7: docs/10-开工/裁剪指南.md

**Files:**
- Create: `docs/10-开工/裁剪指南.md`

**骨架**：① 风险档位表（demo/内部工具/企业级 × 最小要求 × 何时加码，合并 SOP§1 表 + 工程规范§2 表 + 防返工§六；含"裁剪必须留痕：跳过哪件/对应风险/补做触发器/最迟复核点"）；② 规则语气三档（**必须**=底线、**应当**=默认允许有证据的例外、**按条件启用**=触发后才需要——源工程规范§1.1）；③ 例外记录机制（例外=有记录的裁剪；记录在任务卡"例外"节：规则/理由/风险/补偿；源工程规范§9）；④ 暂停条件（授权不足/目标冲突/可能损坏非任务数据/关键依赖不可用/关键验证无法完成；说明已完成部分、缺口和最小下一步，源工程规范§9）；⑤ 技术审与需求审之分 + 工具入口失效时报告缺口、可在授权内用等价步骤替代但不虚构调用成功（源 SOP§4 表后段）；⑥ 异源审核（可选项，多工具互审：实现者只交目标/diff/契约/证据不递诱导性结论；建议采纳前反向三验：事实可验/与既有约束一致/代价评估；源防返工§4）。

- [ ] **Step 1: 编写正文**（≤130 行）→ **Step 2: 断言式验证**

```bash
n=$(grep -cE '^\| (demo|内部工具|企业级)' docs/10-开工/裁剪指南.md); [ "$n" -ge 3 ] || { echo "FAIL: 档位行 $n < 3"; exit 1; }
for t in 必须 应当 按条件启用 例外 暂停条件 异源审核 技术审 需求审; do grep -q "$t" docs/10-开工/裁剪指南.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < docs/10-开工/裁剪指南.md)" -le 130 ] || { echo FAIL; exit 1; }
tail -1 docs/10-开工/裁剪指南.md   # 期望逐字：来源：SOP§1/§4、工程规范§1.1/§2/§9、防返工§4/§六
```

- [ ] **Step 3: Commit**：`git add docs/10-开工/裁剪指南.md && git commit -m "docs: 裁剪指南（档位/语气/例外/暂停/异源审核）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 8: docs/20-实施/代码规则.md

**Files:**
- Create: `docs/20-实施/代码规则.md`

**骨架**：① 六种误导要求纠偏表（源工程规范§1.3，逐行保留）；② C01-C08 表（默认行为+检查方式与边界，源§4.1）；③ 嵌套与循环处理（六种情形，源§4.2，含"不得用递归/链式调用规避静态阈值"）；④ 技术栈落点表（Python/TS/React/HTTP 流式，源§4.3，剥离 [S14-S16] 标记）；⑤ 依赖与接口核验（真实存在且版本适配的 API；不凭名称猜接口；不未经核验装可疑包；记录解析结果——源工程规范§9.2 第 2 条 + R08）；⑥ **历史经验注脚**：SOP§9 表中与代码相关的行（骨架实现配虚构 import、React key 类重复缺陷、过度工程与需求审缺位）各译为一行 `【教训】…` 附在对应规则旁；⑦ 末行链式路由：`涉及数据规模增长或热点路径 → 读 docs/20-实施/性能与复杂度.md`。

- [ ] **Step 1: 编写**（≤140 行）→ **Step 2: 断言式验证**

```bash
n=$(grep -c '^| C0' docs/20-实施/代码规则.md); [ "$n" -eq 8 ] || { echo "FAIL: C 行 $n ≠ 8"; exit 1; }
for t in 误导 C01 循环 技术栈 猜接口 可疑包 教训; do grep -q "$t" docs/20-实施/代码规则.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
grep -q '性能与复杂度.md' docs/20-实施/代码规则.md || { echo FAIL; exit 1; }
[ "$(wc -l < docs/20-实施/代码规则.md)" -le 140 ] || { echo FAIL; exit 1; }
tail -1 docs/20-实施/代码规则.md   # 期望逐字：来源：工程规范§1.3/§4/§9.2、SOP§9
```

- [ ] **Step 3: Commit**：`git add docs/20-实施/代码规则.md && git commit -m "docs: 代码规则" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 9: 性能与复杂度.md + 配置与环境.md

**Files:**
- Create: `docs/20-实施/性能与复杂度.md`、`docs/20-实施/配置与环境.md`

**性能与复杂度骨架**（≤110 行）：① 三种复杂性分离表（认知/算法/运行，源§5.1）；② 复杂度说明义务六问模板（源§5.2 的 text 代码块原样保留）+ "不要求每个 getter 提交算法报告"；③ 数据结构速查（源§5.3 压缩一行一条）；④ 双实现实例（源§5.4：两个函数原样 + 输入契约 + 成本模型 + "第二种不是无条件更好"反例段）；⑤ 性能优化闭环七步（源§5.5）。
**配置与环境骨架**（≤100 行）：① env 消费点登记（消费点→默认值→生效条件，源防返工§3.5）；② CONFIG 与 SECRET 分离（数值配置可进 DB 分层覆盖；密钥只在 .env/KMS、UI 只暴露脱敏指纹）；③ 启动校验与**幽灵配置**告警（未知/未消费键告警 + 关键配置打印最终解析值与来源层——防"语法正确、系统未消费"）；④ 付费探针（执行前确认授权覆盖模型/资源、预算与次数上限；超预算再确认不自动扩大调用，源 SOP§8）；⑤ 密钥与数据外发（不把密钥/无关私有材料/生产数据发往未授权服务，源工程规范§9.2 第 5 条前半）。

- [ ] **Step 1: 编写两文件** → **Step 2: 断言式验证**

```bash
n=$(grep -c 'def select_orders' docs/20-实施/性能与复杂度.md); [ "$n" -eq 2 ] || { echo "FAIL: 实例函数 $n ≠ 2"; exit 1; }
grep -q '幽灵配置' docs/20-实施/配置与环境.md || { echo "FAIL: 缺幽灵配置"; exit 1; }
for t in 消费点 SECRET 付费探针 密钥; do grep -q "$t" docs/20-实施/配置与环境.md || { echo "FAIL: 缺 $t"; exit 1; }; done
[ "$(wc -l < docs/20-实施/性能与复杂度.md)" -le 110 ] && [ "$(wc -l < docs/20-实施/配置与环境.md)" -le 100 ] || { echo "FAIL: 超行数"; exit 1; }; echo PASS
```

- [ ] **Step 3: Commit**：`git add docs/20-实施/性能与复杂度.md docs/20-实施/配置与环境.md && git commit -m "docs: 性能与复杂度、配置与环境" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 10: docs/20-实施/数据正确性.md

**Files:**
- Create: `docs/20-实施/数据正确性.md`

**骨架**（≤120 行）：① R01-R08 表（源工程规范§6，逐行保留）；② 输入转换语义范围（未支持条件明确拒绝或澄清；验证"合法主条件＋未支持附加条件"不会变成成功执行——源§6 表后段）；③ 错误可观察（禁吞异常伪成功/禁默默切假数据/SDK 返回对象存在≠成功）；④ 重试与幂等（幂等键作用域、get-or-create 非 create 默认语义、退避+抖动、避免多层叠加、超时≠远端无副作用——源 R04 + §6 表后重试段 + SOP§6 前两行）；⑤ SOP§6 可靠性规则合并表（多层过滤失效先观测命中层/权威状态定所有者/依赖不可靠先比较实测/暂时失败限次限预算/持续失败重查假设）；⑥ 测试数据前缀命名约定（源防返工§3.7）；⑦ **历史经验注脚**：SOP§9 表中数据相关行（多轮修改未改善先定位命中层等）译为 `【教训】…`。

- [ ] **Step 1: 编写** → **Step 2: 断言式验证**

```bash
n=$(grep -c '^| R0' docs/20-实施/数据正确性.md); [ "$n" -eq 8 ] || { echo "FAIL: R 行 $n ≠ 8"; exit 1; }
for t in 未支持附加条件 幂等 退避 权威状态 前缀 教训; do grep -q "$t" docs/20-实施/数据正确性.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < docs/20-实施/数据正确性.md)" -le 120 ] || { echo FAIL; exit 1; }
tail -1 docs/20-实施/数据正确性.md   # 期望逐字：来源：工程规范§6、SOP§6/§9、防返工§3.7
```

- [ ] **Step 3: Commit**：`git add docs/20-实施/数据正确性.md && git commit -m "docs: 数据正确性" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 11: docs/20-实施/AI应用规则.md

**Files:**
- Create: `docs/20-实施/AI应用规则.md`

**骨架**（≤150 行）：① A01-A07 表（源工程规范§6.1）；② 生成与执行分离（不可信生成结果与可信执行控制分离；结构化输出≠业务正确）；③ 会话轮数与单次预算之分（人参与澄清不限总轮数，但每次自动运行可取消、有资源预算；不逼模型信息不足时猜测；首 token/完整任务耗时/成功率/单次成本分开衡量）；④ fail-open/fail-closed 裁决表（逐类定义：检索路由失败→保守多检索；rerank 失败→fail-open 保留全部；鉴权失败→永远 fail-closed；不设一刀切——源防返工§3.4）；⑤ 评估节（确定性测试与模型评估分离；评估集含正常/模糊/无答案/越权/对抗样本；**保留样本＝未用于调提示的样本**；LLM-as-judge 辅助但关键正确性需可核对依据与人工抽检；线上观察漂移；评估机制进 CI 升级为 fitness function——架构约束自动验证，源防返工§3.7）；⑥ 评测语料保护名单（源防返工§3.7）；⑦ 无人值守（显式限定可写对象/Git 发布边界/费用/停止条件，缺权限不能推断获准——源 SOP§8）；⑧ 外部数据与工具结果视为不可信输入（源工程规范§9.2 第 5 条后半）；⑨ 交叉注记一行：输入转换的部分条件静默降级风险另见 docs/20-实施/数据正确性.md；⑩ **历史经验注脚**：SOP§9 表中 AI 相关行（多模型分工按当前能力不写死厂商等）译为 `【教训】…`。

- [ ] **Step 1: 编写** → **Step 2: 断言式验证**

```bash
n=$(grep -c '^| A0' docs/20-实施/AI应用规则.md); [ "$n" -eq 7 ] || { echo "FAIL: A 行 $n ≠ 7"; exit 1; }
c=$(grep -c 'fail-open' docs/20-实施/AI应用规则.md); [ "$c" -ge 2 ] || { echo "FAIL: fail-open $c < 2"; exit 1; }
grep -q 'fail-closed' docs/20-实施/AI应用规则.md || { echo FAIL; exit 1; }
for t in 保留 黄金集 保护名单 无人值守 不可信输入 数据正确性 fitness; do grep -q "$t" docs/20-实施/AI应用规则.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < docs/20-实施/AI应用规则.md)" -le 150 ] || { echo FAIL; exit 1; }
tail -1 docs/20-实施/AI应用规则.md   # 期望逐字：来源：工程规范§6.1/§7.2/§9.2、防返工§3.4/§3.7/§4、SOP§8/§9
```

- [ ] **Step 3: Commit**：`git add docs/20-实施/AI应用规则.md && git commit -m "docs: AI应用规则（A01-A07/裁决表/评估节）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 12: 防假通过.md + 回归比较.md

**Files:**
- Create: `docs/30-验收/防假通过.md`、`docs/30-验收/回归比较.md`

**防假通过骨架**（≤170 行）：① 证据分级与三态（PASS/FAIL/INCONCLUSIVE 定义；已知失败判 FAIL 不以证据不足掩盖；INCONCLUSIVE 不当 PASS——源 SOP§5）；② AC 可观察三句式（命中集合包含/多处字段一致/trace→工具调用→命中→引用逐层可追溯）+ 边界（不要求同时用三种，源 SOP§9 末段）；③ 真跑门控（每个验收声明绑定可重复获取的直接证据；代理指标只有在相关性已被验证时才可作门控——源防返工§3.7）；④ 按风险选验证层表（源工程规范§7.1）；⑤ 验证规则（测试从需求导出不复制实现；bug 修复先留暴露用例；失败不得删断言/扩容差/跳过/换假依赖掩盖；覆盖率定位遗漏≠正确性证明；多个 Agent 一致意见≠独立证据）；⑥ 验证剧场（实现者自写测试不得单独作验收依据；至少留一层独立证伪——源防返工§4）；⑦ 机读退出码契约（PASS→0/FAIL·BLOCK→1/INCONCLUSIVE→2；接入前核对调用方同契约解释）；⑧ diff 非 Git 核验（Git 禁用或不可用时先保留只读基线再文件比对，不因验收突破 Git 禁令）；⑨ 上下文污染与矛盾证据（暂停受影响动作、定位最后可信记录独立核实）；⑩ 历史 PASS 不当作本轮结论（多处状态摘要指定唯一权威并核对）；⑪ 末行链式路由：`做回归比较 → 读 docs/30-验收/回归比较.md`。
**回归比较骨架**（≤60 行）：B/N/Q 定义与三公式（基线命中子集保留率=|B∩N|/|B|，B 空报 N/A 不报 100%；新版全量命中率=|N|/|Q|；基线全量=|B|/|Q|）+ 构造例（10 题、基线命中 q1-q4、新版仍命中 q1-q4 → 同时报告 4/4=100% 子集保留与 4/10=40% 全量命中）+ 坏题排除规则（独立判定才排除，保留原始总数/理由/调整后分母）+ 声明边界（仅可说"基线已命中题中未丢失"；子集保留通过不能抵消全量 AC 失败）。全部源 SOP§5。

- [ ] **Step 1: 编写两文件** → **Step 2: 断言式验证**

```bash
c=$(grep -o 'INCONCLUSIVE' docs/30-验收/防假通过.md | wc -l); [ "$c" -ge 3 ] || { echo "FAIL: INCONCLUSIVE $c < 3"; exit 1; }
for t in 三句式 真跑门控 代理指标 验证剧场 退出码 '非 Git 核验' 历史 回归比较.md; do grep -q "$t" docs/30-验收/防假通过.md || { echo "FAIL: 缺 $t"; exit 1; }; done
for t in 'B∩N' '4/10' N/A 坏题 全量; do grep -q "$t" docs/30-验收/回归比较.md || { echo "FAIL: 回归比较缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < docs/30-验收/防假通过.md)" -le 170 ] && [ "$(wc -l < docs/30-验收/回归比较.md)" -le 60 ] || { echo FAIL; exit 1; }
tail -1 docs/30-验收/防假通过.md; tail -1 docs/30-验收/回归比较.md   # 期望分别为：来源：SOP§5/§8/§9、防返工§3.7/§4、工程规范§7.1-7.3 ／ 来源：SOP§5
```

- [ ] **Step 3: Commit**：`git add docs/30-验收 && git commit -m "docs: 防假通过与回归比较" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 13: 变更与回滚.md + 写入者公约.md + 交接卡说明.md

**Files:**
- Create: `docs/40-变更与恢复/变更与回滚.md`、`docs/40-变更与恢复/写入者公约.md`、`docs/40-变更与恢复/交接卡说明.md`

**变更与回滚骨架**（≤110 行）：① 影响面前置（非局部修改前列受影响调用者/数据/配置/测试/文档+回滚方式；修复改变数据形态先查下游消费点）；② 回滚与恢复（只撤销明确属于本次的改动；回滚验证——撤销后确认对象真实回到预期状态；数据恢复须有准确对象/恢复点/授权/恢复验证；只读任务无物理回滚——源 SOP§7）；③ 发布要点（产物与源码版本可对应；配置凭据分离；上线失败能停用/回退/前向修复；DB 与外部副作用不靠 Git 回退——源工程规范§8.1）；④ 删除 SOP（先平台侧、容忍后端 404；每次清理列删除清单与影响——源防返工§3.7，返工链"数据清理三度误伤"的白话教训附此）；⑤ 维护退出（弃用与数据生命周期受控下线——源工程规范§3 末行）。
**写入者公约骨架**（≤50 行）：单写者规则（共享文件/DB/端口/队列同一阶段一个写入者）；用户未提交改动保留；**00-项目入口.md 是必然共享文件**（点名：写前重读、时间戳冲突即停）；并行仅用于独立任务且子任务带目标/边界/输出/验收。
**交接卡说明骨架**（≤40 行）：六字段（最后可信版本/已验证证据/活跃决策/已知失败模式/残留/精确下一步）各一句定义与填写标准。

- [ ] **Step 1: 编写三文件** → **Step 2: 断言式验证**

```bash
for t in 影响面 下游消费点 恢复点 回滚验证 删除 SOP 维护退出; do grep -q "$t" docs/40-变更与恢复/变更与回滚.md || { echo "FAIL: 缺 $t"; exit 1; }; done
grep -q '00-项目入口' docs/40-变更与恢复/写入者公约.md || { echo FAIL; exit 1; }
for t in 最后可信版本 精确下一步; do grep -q "$t" docs/40-变更与恢复/交接卡说明.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < docs/40-变更与恢复/变更与回滚.md)" -le 110 ] && [ "$(wc -l < docs/40-变更与恢复/写入者公约.md)" -le 50 ] && [ "$(wc -l < docs/40-变更与恢复/交接卡说明.md)" -le 40 ] || { echo FAIL; exit 1; }
```

- [ ] **Step 3: Commit**：`git add docs/40-变更与恢复 && git commit -m "docs: 变更与回滚、写入者公约、交接卡说明" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 14: PROMOTION.md

**Files:**
- Create: `PROMOTION.md`

**骨架**（≤90 行；文件标题行写 `# 晋升协议（PROMOTION）`）：① 项目侧登记（问题登记卡五字段+红线；复核誊入 LEDGER.md）；② 晋升判据（LEDGER 复发≥2 或单次代价超阈值：返工超半天/脏数据/花错钱 → 提炼规则 → 必须回答"防哪个具名风险" → 进对应层（反射/知识/模板）→ CHANGELOG 记行、宪法级修改打"宪法级修复"标）；③ 防膨胀门（入库过具名风险关；宪法 60 行硬上限，加一条必须答挤掉哪条）；④ 修剪回路（每 2-3 项目复盘；删从未路由命中且复盘未引用的文件/规则）；⑤ 机械固化优先（同类可机械检测缺陷复发时先评估 lint/静态约束/回归用例，比逐处修补合算才做）。

- [ ] **Step 1: 编写** → **Step 2: 断言式验证**

```bash
n=$(grep -c '^## ' PROMOTION.md); [ "$n" -ge 5 ] || { echo "FAIL: 章节数 $n < 5"; exit 1; }
for t in '复发≥2' 晋升协议 具名风险 宪法级修复 防膨胀 修剪 机械固化 LEDGER; do grep -q "$t" PROMOTION.md || { echo "FAIL: 缺 $t"; exit 1; }; done; echo TERM_OK
[ "$(wc -l < PROMOTION.md)" -le 90 ] || { echo FAIL; exit 1; }
```

- [ ] **Step 3: Commit**：`git add PROMOTION.md && git commit -m "docs: 晋升协议与防膨胀门" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"`

---

### Task 15: 全库剥离工序（宽进扫描 + 负向自测）

**Files:**
- Modify: 全库任一含违禁内容的文件（各任务已就地剥离，本任务宽进兜底）

- [ ] **Step 1: 负向自测（先证明检测器会响）**

```bash
printf '旧教训 [I34]：x\n[S14-S16] y\n（P12）z\n[[双链]] w\n' > /tmp/negtest.md
hits=$(grep -cE '\[\[|\[[ISPD][0-9]|（[^）]*[IPDS][0-9]|[【(][IPDS][0-9]|[IPD][0-9]{2}[^:0-9年]|[０-９]' /tmp/negtest.md); [ "$hits" -ge 3 ] || { echo "FAIL: 检测器未报警（$hits 行命中 < 3）"; exit 1; }
rm /tmp/negtest.md && echo DETECTOR_OK
```

- [ ] **Step 2: 全库宽进扫描（零命中才通过，不设白名单）**

```bash
out=$(grep -rEn '\[\[|\[[ISPD][0-9]|（[^）]*[IPDS][0-9]|[【(][IPDS][0-9]|[IPD][0-9]{2}[^:0-9年]|[０-９]' --include='*.md' AGENTS.md CLAUDE.md README.md PROMOTION.md LEDGER.md CHANGELOG.md docs scaffold)
[ -z "$out" ] || { echo "FAIL: 违禁残留："; echo "$out"; exit 1; }; echo SCAN_CLEAN
```
若有命中：**修复文本**（编号改白话【教训】、双链改库内路径、全角数字改半角）后重跑至零；不允许保留命中或建白名单。注意范围刻意排除 `superpowers/`（设计稿与计划本身引用源节号是合法的出处标注）。

- [ ] **Step 3: 提交（有修改才提交）**

```bash
if git status --porcelain | grep -q .; then git add AGENTS.md CLAUDE.md README.md PROMOTION.md LEDGER.md CHANGELOG.md docs scaffold && git commit -m "chore: 全库剥离工序通过" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"; else echo "无修改，跳过提交"; fi
```

---

### Task 16: 全库自检（断言版）

- [ ] **Step 1: 路由/触发/指针/链式四方对账 + 负向自测**

```bash
# 1a 宪法路径数与逐文件存在（11 个，清单见 Task 1 Step 4）
n=$(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u | wc -l); [ "$n" -eq 11 ] || { echo "FAIL: 宪法路径 $n ≠ 11"; exit 1; }
miss=""; for f in $(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u); do [ -f "$f" ] || miss="$miss $f"; done; [ -z "$miss" ] || { echo "FAIL MISSING:$miss"; exit 1; }
# 1b 模板指针（期望恰 5 个不同 docs 路径：开工范式/代码规则/变更与回滚/防假通过/交接卡说明）
n=$(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' scaffold/templates/*.md | sort -u | wc -l); [ "$n" -eq 5 ] || { echo "FAIL: 模板指针 $n ≠ 5"; exit 1; }
miss=""; for f in $(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' scaffold/templates/*.md | sort -u); do [ -f "$f" ] || miss="$miss $f"; done; [ -z "$miss" ] || { echo "FAIL MISSING:$miss"; exit 1; }
# 1c 链式路由两跳
grep -q 'docs/20-实施/性能与复杂度.md' docs/20-实施/代码规则.md || { echo "FAIL: 代码规则链断"; exit 1; }
grep -q 'docs/30-验收/回归比较.md' docs/30-验收/防假通过.md || { echo "FAIL: 防假通过链断"; exit 1; }
# 1d 库级文件对账
for f in LEDGER.md CHANGELOG.md PROMOTION.md README.md AGENTS.md CLAUDE.md docs/00-术语表.md; do [ -f "$f" ] || { echo "FAIL MISSING $f"; exit 1; }; done
# 1e 负向自测：塞假路径，确认 MISSING 真的报出来，再还原
cp AGENTS.md /tmp/agents.bak && printf '\n- 临时 docs/不存在.md\n' >> AGENTS.md
if grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u | while read f; do [ -f "$f" ] || echo "MISSING: $f"; done | grep -q MISSING; then echo NEG_TEST_OK; else cp /tmp/agents.bak AGENTS.md; echo "FAIL: 检测器对假路径不报警"; exit 1; fi
cp /tmp/agents.bak AGENTS.md && rm /tmp/agents.bak && echo ALL_ROUTE_OK
```

- [ ] **Step 2: 宪法与副本断言**

```bash
[ "$(wc -l < AGENTS.md)" -le 60 ] || { echo FAIL; exit 1; }
diff -q AGENTS.md CLAUDE.md || { echo "FAIL: 库根双副本不一致"; exit 1; }
diff -q scaffold/AGENTS.md scaffold/CLAUDE.md || { echo "FAIL: scaffold 双副本不一致"; exit 1; }; echo CONST_OK
```

- [ ] **Step 3: 术语表 43 条全量覆盖（排除术语表自身；键=正名首个空格前片段）**

```bash
miss=""; while IFS= read -r t; do [ -z "$t" ] && continue; grep -rq --exclude='00-术语表.md' "$t" docs scaffold README.md PROMOTION.md AGENTS.md || miss="$miss [$t]"; done < <(awk -F'|' 'NF==6 && $2!="" && $2 !~ /^-/ && $2 !~ /正名/{split($2,a," "); print a[1]}' docs/00-术语表.md)
[ -z "$miss" ] || { echo "FAIL 术语无正文锚点:$miss"; exit 1; }; echo GLOSSARY_OK
```
说明：以首片段为键（"B/N/Q 口径"→`B/N/Q`、"whole task"→`whole`）是为避免复合词条的连续匹配假失败；词条完整性由 Step 4 地图对账与 Task 2 的具名行抽查兜底。

- [ ] **Step 4: 规格地图逐行对账（穷尽，非抽查）**

对照规格 §5.1/§5.2/§5.3 三张表的**每一行**（含"剔除"行），在执行记录中建一张对账清单：`地图行 → 去向文件:确认小节` 或 `→ 已剔除（依据）`。任何一行无法指出落点即 FAIL，回对应 Task 补写（行数上限按全局约束"内容完整优先"处理）。

- [ ] **Step 5: 提交（有修改才提交）**

```bash
if git status --porcelain | grep -q .; then git add -A ':!superpowers' && git commit -m "chore: 全库自检通过" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"; else echo "无修改，跳过提交"; fi
```

---

### Task 17: 实例化冒烟（路径锚点文件版，防跨步骤 shell 状态断裂）

> 本任务各步骤可能在不同 Bash 调用中执行：**不依赖环境变量与 OLDPWD 跨步骤存活**，一切位置经 `/tmp/vibe-smoke.path` 锚定；每条命令自带 `cd`。

- [ ] **Step 1: 实例化到临时目录**

```bash
SMOKE=$(mktemp -d) && echo "$SMOKE" > /tmp/vibe-smoke.path && cd "$(cat /tmp/vibe-smoke.path)" && cp -r "E:/编成教程/赋范大模型教程/【专题课】Pi Agent 快速入门实战/Part 4. 交付 Pi 应用——从双端 Spec 到业务迁移/vibe-methods/scaffold/." . && cp -r "E:/编成教程/赋范大模型教程/【专题课】Pi Agent 快速入门实战/Part 4. 交付 Pi 应用——从双端 Spec 到业务迁移/vibe-methods/docs" ./docs && echo SMOKE_READY
```

- [ ] **Step 2: 落位与路由解析断言（含计数，防空洞通过）**

```bash
cd "$(cat /tmp/vibe-smoke.path)" || exit 1
[ -f AGENTS.md ] && [ -f CLAUDE.md ] && [ -f 00-项目入口.md ] && [ -d templates ] && [ -f templates/任务卡.md ] || { echo "FAIL: 落位缺失"; exit 1; }
n=$(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u | wc -l); [ "$n" -eq 11 ] || { echo "FAIL: 提取数 $n ≠ 11（空洞通过风险）"; exit 1; }
miss=""; for f in $(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' AGENTS.md | sort -u); do [ -f "$f" ] || miss="$miss $f"; done; [ -z "$miss" ] || { echo "FAIL MISSING:$miss"; exit 1; }
n=$(grep -ohE 'docs/[^`|)（）　；“”，。 ]*\.md' templates/任务卡.md | sort -u | wc -l); [ "$n" -eq 3 ] || { echo "FAIL: 任务卡指针 $n ≠ 3"; exit 1; }; echo ROUTE_OK
```

- [ ] **Step 3: 最小流程 + 行为断言**

```bash
cd "$(cat /tmp/vibe-smoke.path)" || exit 1
cp templates/决策卡.md 决策卡.md && cp templates/任务卡.md 任务卡.md
# 填实质内容（不是全 yes）：决策卡三行 + 任务卡影响面节一行
printf '本机记账小工具：录入、保存、看月汇总\ndemo\n跑通证据：CLI 录入一条→重启→仍在\n' >> 决策卡.md
sed -i 's/^## 影响面与回滚.*/## 影响面与回滚\n涉及 storage.py 与月汇总查询；回滚=git checkout 该两文件/' 任务卡.md
# 行为断言：影响面节非空、末行触发行在、DoR 不许全空敷衍
sec=$(sed -n '/^## 影响面与回滚/,/^## /p' 任务卡.md | grep -vc '^#\|^$\|^>'); [ "${sec:-0}" -ge 1 ] || { echo "FAIL: 影响面节为空"; exit 1; }
grep -q '问题登记卡' 任务卡.md || { echo FAIL; exit 1; }
grep -q 'MOCK-PENDING' templates/mock台账.md || { echo FAIL; exit 1; }; echo BEHAVIOR_OK
```

- [ ] **Step 4: 清理、记录与提交（回程用绝对路径，不用 cd -）**

```bash
SMOKE=$(cat /tmp/vibe-smoke.path); rm -rf "$SMOKE" && rm -f /tmp/vibe-smoke.path
cd "E:/编成教程/赋范大模型教程/【专题课】Pi Agent 快速入门实战/Part 4. 交付 Pi 应用——从双端 Spec 到业务迁移/vibe-methods" || exit 1
printf '| 2026-10-13 | v1.0 | 验证 | 实例化冒烟通过（含行为断言与负向自测；不构成宪法行为级验证） | — |\n' >> CHANGELOG.md
git add CHANGELOG.md && git commit -m "test: 实例化冒烟通过" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

## Self-Review 记录（v2）

1. **规格覆盖**：规格 §8 步骤 0-9 → Task 1-17 逐一对上；规格 §3 树 **27 个文件**（库根 6 + docs 13 + scaffold 3 + 模板 5）全部有 Create 项（.gitkeep 为临时占位，Task 5 删除）；§4 宪法→T1；§6 五张模板（含新增跑通证据字段）→T4/T5；§7→T2/T14。
2. **占位符扫描**：无 TBD/TODO；每步有命令、期望值与断言；内容任务均指定源节、骨架与逐词验证清单。
3. **一致性**：11 路径清单、12 字段、5 模板指针、2 链式路由、五状态、MOCK-PENDING、【教训】格式等跨任务引用已核对；所有验证命令为断言式（`|| exit 1`），检测器均有负向自测。
4. **v2 修订来源**：三路计划审查（忠实度 11 / 红队 10 / 可执行性 12，去重后 27 条独立发现）全部采纳；规格连带升级 v1.3（元规则二引用路径化、决策卡跑通证据、参数卡 12 字段砍定）。
5. **v2.1 回归复核**：独立回归 6 条（2 阻塞 + 4 非阻塞）全部修复——路径提取正则排除类补 ASCII 空格与中文标点（全局 6 处）；两处 awk 增"正名"表头过滤；最迟决策点/晋升协议/fitness/回滚验证四词条补正文落点与断言；防假通过断言词改"非 Git 核验"；规格 §4 标题改 v1.3/45 行、"约 40 条"改实数 43。
