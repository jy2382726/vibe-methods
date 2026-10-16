# scaffold-bmad 骑乘层实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建成 scaffold-bmad/ 第三实例化形态（BMad v7 管流程 × vibe 宪法管标准），两契约＋启动集＋库内三模式治理更新全部落库。
**Architecture:** 纯文档工程——新增 scaffold-bmad/ 目录（五根级文件＋五卡＋启动集），既有文件五处小改（README／AGENTS-CLAUDE 参数卡三字段／决策卡／术语表／CHANGELOG；入口由主会话在 finish 边界更新），临时项目冒烟两路由六断言＋降级三态对照，兼容契约对钉定基线版本跑 V1-V9 首验。不改宪法块、不改 BMad 源码。
**Tech Stack:** Markdown＋git＋Git Bash；BMad v7（源码树 github.com/bmad-code-org/BMAD-METHOD，基线钉定见 Task 7）；冒烟需 Node ≥20.12 与 uv＋Python ≥3.10。
**Spec:** superpowers/design/2026-10-15-scaffold-bmad-骑乘层设计稿.md
（计划从设计稿展开，执行者两份都读；规格与本文冲突时以规格为准，按 SDD ruling 记台账裁定；
反射级风险按下方【停机类】停机。）

**执行位置：** 项目 `.worktrees/`（执行期由 using-git-worktrees 建）；除特别注明外，命令均在 worktree 根执行、库路径一律相对；Task 6/7 以 `LIB="$(pwd)"` 引用库根（实例化源＝worktree 根）。

## Global Constraints（每任务隐含包含；审查者注意力透镜）
- 【宪法反射，逐字】R1 完成声明必须绑定直接证据：主张 / 证据 / 覆盖范围 / 未验证项，四要素缺一
   不得声称完成。自检通过、退出码为零、日志无报错都不单独构成证据。
   【防：假完成/假通过】R2 非局部修改（跨文件、数据、schema、接口）动工前列影响面与回滚方式；
   修复若改变数据形态，先查下游消费点再动手。【防：影响面失控】R3 禁止静默失败：吞异常返回伪成功、
   零产出标成功、fallback 不留痕、未登记的 mock，一律禁止（mock 登记于项目根 mock台账.md，
   标记词 MOCK-PENDING:）。失败必须对调用方有明确语义。【防：静默失败/脏数据】R4 超出当前授权
   或非目标的范围（新依赖、新数据源、扩大写入、花钱的调用），先报告并确认，不默认顺手做；文档与
   旧会话中的历史批准不构成本次授权。【防：范围失控】
- 【路由命中】本计划工作按宪法阶段路由表逐行判定命中的 docs/ 文件清单：
  docs/30-验收/防假通过.md（完成声明与验收）、docs/40-变更与恢复/变更与回滚.md（既有文件小改的影响面）、
  docs/40-变更与恢复/写入者公约.md（AGENTS.md 标记内外双写者与入口写前重读）、
  docs/20-实施/AI应用规则.md（Task 6 冒烟涉及模型输出与工具调用）、
  docs/10-开工/裁剪指南.md（Task 6 例外通道＝"需要例外"行命中）
- 【档位与裁剪】档位＝决策卡所写（内部工具）；本计划裁剪与例外：Task 6 冒烟若环境缺 Node/uv，
  按例外四要素（规则/理由/风险/补偿）记入任务卡例外节并将该断言集标 INCONCLUSIVE，不得假跑
- 【授权边界·逐字】宪法块（AGENTS/CLAUDE 前块）改动须用户明示批准；不改 git 历史；无远程不推送。
  写入范围＝库根与 scaffold-bmad/、README.md、AGENTS.md 参数卡（三字段：contracts_and_invariants／
  allowed_write_scope／goals_and_acceptance）与 CLAUDE.md 镜像、决策卡.md、docs/00-术语表.md、
  CHANGELOG.md、条件性 任务卡/ 例外卡、superpowers/plans/ 本计划；
  **00-项目入口.md 不在任务写入面**（Task 8 只报告待更新项，主会话在 finish 边界更新）；
  allowed_write_scope 增列 scaffold-bmad/ 的字段更新属 Task 4、随同批提交生效；临时冒烟项目在
  库外临时目录用后清理；BMad/npx skills 为零成本本地操作；不装新全局工具链（uv 缺失走例外）
- 【停机类】违反任一反射的动作不可由 ruling 消化：停机请示或先补齐反射要求（见 流程契约.md）
- 【登记纪律】mock台账与问题登记卡的登记随当次任务一并 git 提交；
  任一任务发生返工/脏数据/花错钱，收尾前先填 templates/问题登记卡.md（复制至项目根）

## 立项检查（DoR 五问，未过不开工）
1 验收样例存在吗？——在：设计稿"跑通证据计划"六断言与降级三态对照；失败场景＝同源断言非零退出（Task 5）与冒烟断言 FAIL 停机（Task 6）。
2 权威契约定了吗？——在：设计稿座位表 13 行＋推导表-BMAD＋九不变量 I1-I9。
3 外部依赖可用或有登记替身吗？——BMad 源码经 git 可达；冒烟需 Node/uv，缺失走例外（不装新工具链）。
4 未决问题低于开工阈值吗？——四条待证假设均带失败替代（设计稿），无阻断级未决。
5 失败路径与非目标写清了吗？——在：设计稿"决策与失败分支"表＋非目标六项。

---

### Task 1: scaffold-bmad 基座与同源件（AGENTS/CLAUDE/入口/五卡）

**Files:**
- Create: `scaffold-bmad/AGENTS.md`（三块）、`scaffold-bmad/CLAUDE.md`（＝AGENTS.md 逐字节镜像）
- Create: `scaffold-bmad/00-项目入口.md`（瘦入口）
- Create: `scaffold-bmad/templates/{决策卡,任务卡,mock台账,交接卡,问题登记卡}.md`（五卡，与 scaffold/ 逐字节同源）

**Interfaces:**
- Consumes: 根 `AGENTS.md` 宪法块（第一块，从文件头至 `## 参数卡` 行之前）；`scaffold/templates/` 五卡
- Produces: `scaffold-bmad/AGENTS.md` 三块结构（块1 宪法逐字节、块2 参数卡 BMAD 版、块3 BMAD 流程偏好声明）；Task 2/3/4/5 依赖其存在与路径

**影响面与回滚（R2 落点）：** 纯新增目录，零既有文件改动；回滚＝删目录或 revert 提交。宪法块从根 AGENTS.md 机械提取，不引入漂移。

**验证计划：** 首项＝宪法块字节一致断言（最高风险＝宪法漂移）；同源五卡 diff 断言；AGENTS=CLAUDE 镜像断言。

- [ ] **Step 1: 建目录并复制五卡（先做同源断言的"绿"件）**

```bash
# 在 worktree 根执行（见"执行位置"）
mkdir -p scaffold-bmad/templates
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do cp "scaffold/templates/$f.md" "scaffold-bmad/templates/$f.md"; done
```

- [ ] **Step 2: 从根 AGENTS.md 机械提取宪法块到 scaffold-bmad/AGENTS.md**

```bash
awk '/^## 参数卡/{exit} {print}' AGENTS.md > scaffold-bmad/AGENTS.md
```

（awk 在首行 `## 参数卡` 前退出＝只保留宪法块；根 AGENTS.md 首块即宪法块。）

- [ ] **Step 3: 追加块2（参数卡 BMAD 版）与块3（BMAD 流程偏好声明）**

先读 `scaffold-sp/AGENTS.md` 的块2 作结构参照（**块2** 字段名与节结构须一致，取 12 字段；若 SP 模板字段措辞与下文有出入，以 SP 模板字段名为准适配并在任务报告注明）；
**块3 标题定名"BMAD 流程偏好声明（BMad v7 流程引擎适配）"**——设计稿定名，不与 SP 块3 同名，勿"纠正"回 SP 标题。追加内容：

````markdown
## 参数卡（12 字段）

```yaml
project:
  name: UNKNOWN（实例化时填：项目名，注明"BMAD 骑乘模式，实例化自 vibe-methods scaffold-bmad"）
  users_and_core_task: UNKNOWN（实例化时填）
  goals_and_acceptance: UNKNOWN（实例化时填）
  non_goals: UNKNOWN（实例化时填）
engineering:
  stack_and_versions: Markdown＋git＋BMad v7（基线见 兼容性契约-BMAD.md 基线行；运行时依赖 uv＋Python ≥3.10，安装需 Node ≥20.12）
  contracts_and_invariants: 宪法块逐字节稳定（版本钉子随库）；阶段推导以 流程契约-BMAD.md 推导表为准；桥接接口面以 兼容性契约-BMAD.md 九不变量（I1-I9）为准
  real_dependencies_and_allowed_stubs: BMad 技能（安装位 .claude/skills/）＋_bmad/ render 层为真实依赖；mock 照 mock台账 登记
quality:
  input_sizes_and_growth: UNKNOWN（实例化时填）
  data_sensitivity_and_permission_boundaries: UNKNOWN（实例化时填）
  autonomous_cost_limits: UNKNOWN（实例化时填；BMad 安装与本地运行零付费，外部付费 API 须另报）
delivery:
  allowed_write_scope: UNKNOWN（实例化时填；默认＝项目根 vibe 文件面＋_bmad/custom/ 启动集位——vibe 在 _bmad/ 内唯一写入位）
  prohibited_and_approval_boundaries: 宪法块改动须用户明示批准；不改 git 历史；BMad 技能源码不改（只经官方扩展点：AGENTS.md 标记外、plan context:、customize 启动集）
```

## BMAD 流程偏好声明（BMad v7 流程引擎适配）
- 本项目以 BMad v7 为流程引擎：宪法管标准，技能管流程，冲突时宪法优先并报告（BMad 无显式
  优先级条款，宪法经 AGENTS.md `bmad:context` 标记外常驻＋customize persistent_facts 双通道注入落实）。
- 入口无状态字段：宪法元规则二与开工范式"入口状态机"节的状态判定机制一律以 流程契约-BMAD.md
  推导表替代执行；入口四边界＝spec 定稿／plan 转 ready-for-dev／mark done／交接卡创建。
- 特性级需求归 BMad spec 体系（spec-* 文件夹，memlog 派生）；vibe 语义契约五件套经 companion
  约定注入；非计划通道（spike/bounded/三行最小卡）走项目根任务卡，照便携口径。
- 计划期把宪法阶段路由命中的 docs/ 文件清单写入 plan frontmatter `context:` 字段；
  R2 触发的非局部修改钉 `route = "full"`。
- mark done 前置完成声明四元组核验（主张/证据/覆盖/未验证）＋环境四层；step-05 摘要按四元组口径。
- 会话开工比对 BMad 版本（`bmad status`）与 兼容性契约-BMAD.md 基线行，不一致先跑 V1-V9 重验；
  无 BMad 会话按基线行版本执行知识层并在入口标记待重验。
- 方法层工件（卡片/契约/入口）保存后立即 git 提交。
````

- [ ] **Step 4: 生成 CLAUDE.md 镜像与瘦入口**

```bash
cp scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md
```

`scaffold-bmad/00-项目入口.md` 内容（整文件）：

```markdown
# 项目入口
当前活动 initiative/spec/plan 指针：无
现行文档：流程契约-BMAD.md、兼容性契约-BMAD.md、决策卡.md
库版本钉子：见项目根 AGENTS.md 宪法头部版本行；升级比对走库 CHANGELOG（宪法级＋契约级修复均必报）；BMad 版本比对走 兼容性契约-BMAD.md 基线行
最后写入时间：实例化时填 / 会话工具名：实例化时填 / BMad 版本：见兼容性契约基线行

## 下一步
（实例化时填）

> 更新本文件前必须重读全文；发现"最后写入时间"晚于本会话开工时间即停止并报告冲突（写入者公约）。
> 阶段不入本文件：由 流程契约-BMAD.md 推导表从持久信号推导。写入时机＝四边界
> （spec 定稿／plan 转 ready-for-dev／mark done／交接卡创建）；唯一写入者＝当值会话。
```

- [ ] **Step 5: 运行同源断言（本任务验证）**

```bash
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-bmad/templates/$f.md" || exit 1; done
diff <(awk '/^## 参数卡/{exit} {print}' AGENTS.md) <(awk '/^## 参数卡/{exit} {print}' scaffold-bmad/AGENTS.md) || exit 1
diff scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md || exit 1
grep -c '^## ' scaffold-bmad/AGENTS.md   # 期望输出: 6（宪法块 4 节：四条反射/阶段路由/高危触发/边界 ＋ 参数卡 ＋ BMAD 流程偏好声明）
```

期望：三条 diff 全部静默通过（退出 0）。

- [ ] **Step 6: 提交**

```bash
git add scaffold-bmad/
git commit -m "feat: scaffold-bmad 基座——三块 AGENTS/CLAUDE 镜像/瘦入口/五卡同源（Task 1）"
```

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 2: 两契约文件（流程契约-BMAD 九节＋兼容性契约-BMAD）

**Files:**
- Create: `scaffold-bmad/流程契约-BMAD.md`
- Create: `scaffold-bmad/兼容性契约-BMAD.md`

**Interfaces:**
- Consumes: 设计稿"座位分配表/推导表-BMAD/入口四边界/九不变量/V1-V9 步骤/断裂处置"各节原文；SP 先例 `兼容性契约.md` 的文档结构（不变量表＋基线行＋重验清单＋断裂处置＋诚实边界＋首验记录）
- Produces: 两契约文件路径（Task 5 断言、Task 6 冒烟核对、Task 7 首验落档的对象）

**影响面与回滚（R2 落点）：** 纯新增两文件；回滚随 Task 1 同型。内容全部来自设计稿既有裁定，本任务零新决策——发现设计稿歧义即停机记 ruling，不自行裁。

**验证计划：** 首项＝逐节来源对照清单（最高风险＝搬运漂移；任务报告附设计稿节→契约节映射表）；次项＝结构断言（九节标题齐、九不变量行数、V1-V9 九行）。

- [ ] **Step 1: 起草 流程契约-BMAD.md（九节骨架，内容从设计稿对应节搬运定稿）**

节结构与内容来源（**文件开头一次性**置导语"术语以 docs/00-术语表.md 为准；实例化自方法库 scaffold-bmad/"与版本行 v1.3.0）：
1. 定位与优先级 ← 设计稿"座位分配表"常驻指令行＋"名词表"render 层行＋块3 首条（宪法管标准、技能管流程、冲突报告＋双通道；写入者公约"安全分离"登记句）
2. 座位分配表 ← 设计稿 13 行表**整表复制**＋判据句
3. 替代执行条款与推导表（含已知限制）← 设计稿"入口四边界的 BMAD 映射"＋"推导表-BMAD"六行表＋辅助信号段＋封闭性迁移链＋已知边界①②
4. 停机映射 ← 设计稿座位表"完成证据"行＋宪法高危触发的 BMAD 口径（越权/无影响面/未登记 mock/无四元组标完成＝停机类；BLOCKED 用 plan `status: blocked` 表达）；**SP 契约四节 SDD 专有内容的去向在此交代**：SDD 四类停机并入停机类口径、ruling 记 Plan Change Log／Review Triage Log（BMad 自带机制，不引入 SDD 词汇）、"SDD 不可用降级"对应 bmad-build 无子代理时直接实现（SKILL 自带 fallback）、SDD Finish 复核由 mark done 四元组核验承接
5. 裁剪与例外 ← 例外四要素记任务卡例外节（同 SP 五节口径）；oneshot/full 路由与 R2 钉 full 裁定
6. 审查与异源 ← SP `流程契约.md` 六节自备提示词**全文照搬**＋"宪法 lens 属 v2"注
7. 交接 ← 交接卡六字段照旧＋"最后可信版本"＝baseline_revision 或 commit＋initiative/plan 指向
8. 经验回流 ← 登记卡→LEDGER→PROMOTION 不变；retrospective/record 产出物单流入登记卡通道
9. 降级 ← 宪法＋路由＋推导表照常（输入为文件事实）；执行恢复以 git log＋plan status＋交接卡为进度源；BMad 版本不可知按基线行执行＋入口标记待重验

- [ ] **Step 2: 起草 兼容性契约-BMAD.md**

结构照 SP `兼容性契约.md`：导语＋版本行 v1.3.0 → 依赖不变量清单（I1-I9 **九行整表复制**设计稿）→ 基线行（先写机制：`首验基线：（待钉——tag 落地即钉；延期钉 master commit SHA，2026-10-16 双查证实无 preview tag 线）`）→ V1-V9 重验步骤（**九行整表复制**设计稿步骤草案，去掉"草案，落契约文件时定稿"字样改为正式步骤）→ 断裂处置段（照设计稿）→ 诚实边界段（照设计稿）→ 首验记录（空节，注明"Task 7 落档"）→ 冒烟记录（空节，注明"Task 6 落档"）

- [ ] **Step 3: 结构断言**

```bash
grep -c '^## ' scaffold-bmad/流程契约-BMAD.md        # 期望: 9
grep -c '^| I[0-9] ' scaffold-bmad/兼容性契约-BMAD.md  # 期望: 9
grep -c '^- V[0-9] ' scaffold-bmad/兼容性契约-BMAD.md  # 期望: 9
grep -q '待钉' scaffold-bmad/兼容性契约-BMAD.md || exit 1   # 基线行机制在场
```

- [ ] **Step 4: 提交**

```bash
git add scaffold-bmad/
git commit -m "feat: 流程契约-BMAD 九节＋兼容性契约-BMAD 九不变量与 V1-V9（Task 2）"
```

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 3: customize 启动集

**Files:**
- Create: `scaffold-bmad/_bmad-custom-启动集/bmad-build.toml`
- Create: `scaffold-bmad/_bmad-custom-启动集/bmad-build-auto.toml`

**Interfaces:**
- Consumes: 设计稿"数据流矩阵"宪法要点冗余行（[workflow] 表头＋persistent_facts file: 语义）
- Produces: 实例化时复制到 `<项目根>/_bmad/custom/` 的两个 sparse 覆盖文件（Task 3 Step 2 自带结构断言；Task 6 冒烟断言②的上游）

**影响面与回滚（R2 落点）：** 纯新增；sparse 原则＝只写 `[workflow]` 与 `persistent_facts` 两键，不整抄官方 customize.toml（防更新静默遮蔽）。回滚随目录。

**验证计划：** TOML 结构断言（表头在前、file: 引用、无多余键）。

- [ ] **Step 1: 写两个文件（内容相同，逐字）**

```toml
# 复制到 <项目根>/_bmad/custom/bmad-build.toml（bmad-build-auto.toml 同理）
# vibe-methods 启动集：sparse 覆盖，只加常驻事实；表头不可省（顶层裸键解析不到＝注入静默失效）
[workflow]
persistent_facts = [
  "file:{project-root}/AGENTS.md",
]
```

- [ ] **Step 2: 结构断言**

```bash
for f in scaffold-bmad/_bmad-custom-启动集/*.toml; do
  head -1 "$f" | grep -q '^\s*#' || exit 1        # 首行注释在
  grep -q '^\[workflow\]' "$f" || exit 1           # 表头在
  grep -q '^persistent_facts' "$f" || exit 1       # 键在 [workflow] 下
  [ "$(grep -c '^[a-z[]' "$f")" -eq 2 ] || exit 1  # 仅两结构行（[workflow]＋persistent_facts），无多余键
done
```

- [ ] **Step 3: 提交**

```bash
git add scaffold-bmad/_bmad-custom-启动集/
git commit -m "feat: customize 启动集——[workflow] persistent_facts 指向 AGENTS.md 双文件（Task 3）"
```

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 4: 库内既有文件五处更新＋条件性任务卡（三模式治理）

**Files:**
- Modify: `README.md`（模式表/定位行/落位表/五卡校验循环/共享句）
- Modify: `AGENTS.md` 参数卡三字段（contracts_and_invariants／allowed_write_scope／goals_and_acceptance）＋`CLAUDE.md` 镜像同步
- Modify: `决策卡.md`（已决事项＋待证假设追加）
- Modify: `docs/00-术语表.md`（6 新词条＋"同源纪律"修订）
- Modify: `CHANGELOG.md`（v1.3.0 行）
- Create→Modify: 库根 `任务卡/`（本计划执行用三行最小卡的例外记录若发生）

**Interfaces:**
- Consumes: Task 1-3 产物（README 校验命令引用 scaffold-bmad/ 路径）
- Produces: 三模式治理口径（Task 5 断言的输入）；参数卡 allowed_write_scope 含 scaffold-bmad/（后续任务写入依据）

**影响面与回滚（R2 落点）：** 六文件既有内容小改，宪法块零字节改动（参数卡不在宪法块内）；根 AGENTS.md 与 CLAUDE.md 为逐字节镜像，改一处必同步另一处；下游消费点＝README 两处校验命令（Task 5 验证）与未来实例化读者。回滚＝revert 本任务提交。

**验证计划：** 宪法块字节不变断言（改前提取存证，改后 diff）；AGENTS=CLAUDE 镜像断言；CHANGELOG 顶部版本 v1.3.0。

- [ ] **Step 1: README 五处更新**

1. `## 两种流程模式（实例化前二选一）` → `## 三种流程模式（实例化前选一）`；表加第三行：
   `| BMAD 骑乘流程 | scaffold-bmad/ 整目录（五根级文件＋五卡＋启动集）＋库 docs/ 整棵 | 以 BMad v7 为流程引擎的会话 |`
2. `两模式共享同一宪法` → `三模式共享同一宪法`；其后补一句：`BMAD 模式的语义裁决见实例化后的 流程契约-BMAD.md；BMad 版本升级比对见 兼容性契约-BMAD.md。`
3. 工具栈定位行（"scaffold-sp/ 是显式声明的…"句后）补：`scaffold-bmad/ 是 BMad v7 骑乘适配层，依赖面收敛于其兼容性契约的九条不变量。`
4. 五卡校验循环替换为三处版：
   `for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" && diff "scaffold/templates/$f.md" "scaffold-bmad/templates/$f.md" || exit 1; done`
5. 落位表节补一行 BMAD 模式：`- BMAD 骑乘模式：scaffold-bmad/ 整目录 → 项目根；启动集 → 项目 _bmad/custom/；其余实例化规则（钉版本、自包含、回流）三模式相同。`

- [ ] **Step 2: AGENTS.md 参数卡三字段＋CLAUDE.md 同步**

改前先存证宪法块：`awk '/^## 参数卡/{exit} {print}' AGENTS.md > /tmp/vm-const-before.txt`
- `contracts_and_invariants:` 值改为：`宪法块逐字节稳定（版本钉子 v1.0）；五卡三处同源；root↔scaffold-sp 契约与模板两处同源；BMAD 模式无模板副本、以映射表核对事件驱动承载；阶段推导以 流程契约.md 推导表为准（BMAD 实例以 流程契约-BMAD.md）`
- `allowed_write_scope:` 值改为：`库根与 scaffold/、scaffold-sp/、scaffold-bmad/、docs/、superpowers/ 内文件＋根级卡片与入口`
- `goals_and_acceptance:` 值改为：`三模式模板与契约同源不漂移（五卡三处；SP 两模板两处；BMAD 映射制）；验收＝同源 diff 断言与指针对账全绿`（不改此字段则与 contracts_and_invariants 新值自相矛盾——原值仍写"两模式"）
然后 `cp AGENTS.md CLAUDE.md` 同步镜像。

- [ ] **Step 3: 决策卡追加（已决事项节末＋待证假设节末）**

已决事项追加一行：`BMAD 接入取骑乘式（scaffold-bmad 第三模式）＋契约基线钉 v7 正式 tag、延期钉 master commit SHA＋BMAD 模式模板走映射制不复制（均双向门，可经决策协议重开）`
待证假设追加四行（每行带验证法/最迟验证点/失败替代，全文照抄设计稿"待证假设"①-④）。

- [ ] **Step 4: 术语表更新（表末追加 6 行＋修订"同源纪律"行）**

```markdown
| 骑乘模式 | BMad v7 作流程引擎、vibe 宪法作标准层的第三种实例化形态（宪法经 AGENTS.md 标记外常驻与 customize 注入双通道骑乘） | — | scaffold-bmad 设计稿 |
| 启动集 | scaffold-bmad 附带、实例化时复制入 _bmad/custom/ 的 sparse customize 覆盖文件（[workflow] persistent_facts 指向 AGENTS.md） | — | scaffold-bmad 设计稿 |
| 推导表-BMAD | BMAD 模式下从 spec/plan 文件信号自上而下首行判定的阶段推导表（uv 可用时以 tickets.py status 为辅助信号） | derived state | scaffold-bmad 设计稿 |
| 流程契约-BMAD | BMAD 骑乘模式语义条约：九节镜像 SP 流程契约（座位分配/推导表/停机映射/审查异源/交接/回流/降级/已知限制） | — | scaffold-bmad 设计稿 |
| 兼容性契约-BMAD | BMAD 桥接依赖的九条接口不变量（I1-I9）＋基线行＋V1-V9 重验 | interface invariant | scaffold-bmad 设计稿 |
| 映射表核对 | plan-template 承重节与 vibe 语义对应物一一在位的人工核对（首验/重验 V2 载体，事件驱动不机检） | — | scaffold-bmad 设计稿 |
```
"同源纪律"行的一句话定义改为：`同名文件多处逐字节相同并以 diff 断言维护的规则（五卡三处；SP 两模板两处；BMAD 契约不复制、以映射表核对承载）`

- [ ] **Step 5: CHANGELOG 表头分隔行后插入 v1.3.0 首条数据行（库格式为表格，勿用小节式）**

```markdown
| 2026-10-16 | v1.3.0 | 新增 | scaffold-bmad/ 骑乘层：第三实例化形态（BMad v7 流程引擎 × vibe 宪法标准层）；流程契约-BMAD 九节＋兼容性契约-BMAD 九不变量（基线钉 v7 tag、兜底 master SHA）＋customize 启动集；README/参数卡/决策卡/术语表三模式口径同步 | superpowers 单流程引擎锁定、标准层不可迁移 |
```

- [ ] **Step 6: 验证断言**

```bash
diff <(awk '/^## 参数卡/{exit} {print}' AGENTS.md) /tmp/vm-const-before.txt || exit 1   # 宪法块零改动
diff AGENTS.md CLAUDE.md || exit 1                                                       # 镜像保持
awk '/^\|---\|/{f=1;next} f{print;exit}' CHANGELOG.md | grep -q '^| 2026-10-16 | v1.3.0 |' || exit 1   # 新表行为分隔行后首条
grep -q '骑乘式' 决策卡.md || exit 1                                                      # 已决事项追加在
grep -q '| 骑乘模式 |' docs/00-术语表.md || exit 1                                        # 术语表词条在
[ "$(grep -c 'scaffold-bmad' README.md)" -ge 4 ] || exit 1                               # README 模式表行/定位行/校验循环/落位行＝4 行命中
```

- [ ] **Step 7: 提交**

```bash
git add README.md AGENTS.md CLAUDE.md 决策卡.md docs/00-术语表.md CHANGELOG.md
git commit -m "feat: 三模式治理口径——README 模式表/参数卡三字段/决策卡/术语表/CHANGELOG v1.3.0（Task 4）"
```

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 5: 同源断言总验（README 校验命令三处版全绿）

**Files:**
- Test: 全库（不新增文件；本任务＝跑通 Task 4 更新后的 README 校验命令并留输出证据）

**Interfaces:**
- Consumes: Task 1-4 全部产物
- Produces: 全绿证据（任务报告粘贴命令与输出；完成记录行引用）

**影响面与回滚（R2 落点）：** 只读验证，零写入。

**验证计划：** 三组命令全绿＝本任务完成证据；任一红＝上游任务缺陷，回上游修。

- [ ] **Step 1: 跑 README 两处校验命令（更新后版本），全部退出 0**

```bash
# 在 worktree 根执行（见"执行位置"）
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" && diff "scaffold/templates/$f.md" "scaffold-bmad/templates/$f.md" || exit 1; done
for f in 流程契约.md 兼容性契约.md; do diff "$f" "scaffold-sp/$f" || exit 1; done; for f in 计划模板.md 设计稿检查单.md; do diff "templates/$f" "scaffold-sp/templates/$f" || exit 1; done
```

- [ ] **Step 2: 宪法块四处一致断言（根/scaffold/scaffold-sp/scaffold-bmad）**

```bash
awk '/^## 参数卡/{exit} {print}' AGENTS.md > /tmp/c0
for f in scaffold/AGENTS.md scaffold-sp/AGENTS.md scaffold-bmad/AGENTS.md; do awk '/^## 参数卡/{exit} {print}' "$f" > /tmp/cx; diff /tmp/c0 /tmp/cx || exit 1; done
diff scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md || exit 1
```

- [ ] **Step 3: 任务报告粘贴全部命令输出（退出码逐条），不提交（无文件变更）**

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 6: 冒烟（临时项目两路由六断言＋降级三态对照）

**Files:**
- Test: 库外临时目录 `${TMPDIR:-/tmp}/bmad-smoke-<时间戳>`（路径落盘 `/tmp/bmad-smoke-path` 供跨步骤回读；用后清理；证据内联摘录回 `scaffold-bmad/兼容性契约-BMAD.md` 冒烟记录节）
- Modify: `scaffold-bmad/兼容性契约-BMAD.md`（冒烟记录节填档）

**Interfaces:**
- Consumes: Task 1-4 的库内容（实例化源＝worktree 根，经 `LIB` 变量引用）；BMad skills CLI（npx skills add）；本机 Node/uv（审查实测在场：node v22.20.0、uv 0.7.21）
- Produces: 六断言＋降级三态证据摘录（设计稿待证假设①③④的验证结果）；兼容性契约-BMAD 冒烟记录节内容

**影响面与回滚（R2 落点）：** 库外临时目录，库内仅改兼容性契约-BMAD 冒烟记录节；回滚＝revert 该节提交＋删临时目录。环境缺 Node/uv 或任一断言 FAIL＝停机报告并按例外四要素记任务卡；**失败替代**（来自设计稿待证假设③④）：Windows 工具链失败→WSL 执行（注意 wsl.exe 命令内嵌 `$(...)` 会被 Windows 侧预展开，WSL 内一律直接命令）；中文路径失效→项目根 ASCII 别名路由文件；断言 FAIL 时证据照落档并标 FAIL、现场保留，不得静默跳过。

**验证计划：** 首项＝断言①宪法块逐字节（最高风险＝宪法漂移/I4 标记外保全）；六断言逐条可观察（命令/摘录落档）；降级三态对照预期＝DELIVERED→IMPLEMENTING→DELIVERED。

- [ ] **Step 1: 环境前置与例外分支**

```bash
node --version || echo "NODE-MISSING"; uv --version || echo "UV-MISSING"
```
若任一 MISSING：本任务剩余步骤不执行；在库根 `任务卡/` 建《scaffold-bmad 冒烟环境例外卡》（例外四要素：规则＝冒烟必跑/理由＝缺工具链且不擅自安装/风险＝待证假设①③④悬置/补偿＝装齐后补跑，最迟复核点＝Task 7 前或用户批准延期），提交该卡，断言集标 INCONCLUSIVE，报告停机。

- [ ] **Step 2: 实例化临时项目（路径落盘供跨步骤回读）**

```bash
LIB="$(pwd)"                                   # worktree 根（见"执行位置"）
T="${TMPDIR:-/tmp}/bmad-smoke-$(date +%Y%m%d%H%M%S)"; echo "$T" > /tmp/bmad-smoke-path
mkdir -p "$T" && cd "$T" && git init -q
cp -r "$LIB/scaffold-bmad/." . && cp -r "$LIB/docs" ./docs
mkdir -p _bmad/custom && cp _bmad-custom-启动集/*.toml _bmad/custom/
```
（本机实测 TMPDIR 为空、/tmp 可写且映射用户 Temp 目录——`${TMPDIR:-/tmp}` 为兜底；后续步骤回读一律 `T=$(cat /tmp/bmad-smoke-path)`，shell 变量不跨步骤保持。）

- [ ] **Step 3: 安装 BMad 技能并记录安装版本**

```bash
npx -y skills add bmad-code-org/BMAD-METHOD --skill bmad --skill bmod-core-tools --skill bmod-method --skill bmad-build --skill bmad-build-auto --skill bmad-spec --skill bmad-ticket --skill bmad-code-review --skill bmad-retrospective --skill bmad-project-context --skill bmad-correct-course
git ls-remote https://github.com/bmad-code-org/BMAD-METHOD.git HEAD   # 安装时刻 master HEAD，摘录进冒烟记录
ls .claude/skills/ | sort   # 摘录清单进冒烟记录
```
（若 CLI 交互询问目标工具，选 claude-code；若 `--skill` 语法不符，先 `npx -y skills add --help` 摘录用法再调整，语法差异记入冒烟记录；网络失败＝停机请示，不重试不换源。）

- [ ] **Step 4: bmad setup＋project-context 建块（I4 前置）**

以 Claude 会话（或执行 agent 按 `.claude/skills/bmad/SKILL.md` 启动契约直接运行 uv render 命令）在 `$(cat /tmp/bmad-smoke-path)` 执行：调 bmad 技能跑 `bmad setup`；随后调 bmad-project-context（setup/adopt 模式）建立 `bmad:context` 管理块。两步输出摘录进冒烟记录——**本步之后 AGENTS.md 才同时含标记内（BMAD 管理）与标记外（宪法）两面**，断言①在其后执行才有检验对象（I4）。

- [ ] **Step 5: 建 ticket 并跑 oneshot build，收集断言①-⑤**

续上会话在临时项目执行：
a. 调 bmad-ticket 在 backlog 建一个小 story（标题 `smoke util`：加一个纯函数模块＋单元测试）；
b. 调 bmad-build（oneshot 路由）实现该 story。
断言收集（每条摘录证据；`T=$(cat /tmp/bmad-smoke-path)`，`LIB`＝worktree 根）：
① `T=$(cat /tmp/bmad-smoke-path); LIB=<worktree 根>; diff <(awk '/^## 参数卡/{exit} {print}' "$T/AGENTS.md") <(awk '/^## 参数卡/{exit} {print}' "$LIB/scaffold-bmad/AGENTS.md")` ＝零差异——在 Step 4 之后执行，检验 I4 标记外保全；
② `T=$(cat /tmp/bmad-smoke-path); PLAN=$(find "$T" -name '*-plan.md' | head -1); grep -A5 'context:' "$PLAN"`——frontmatter `context:` 含宪法路由命中 docs（代码类变更至少含 `docs/20-实施/代码规则.md`）；plan 位于 `_bmad-output/{initiative}/` 树下，须 find 定位、不可在项目根 glob；
③ step-05 完成摘要含四元组四要素（主张/证据/覆盖/未验证）——会话摘录；
④ 按 流程契约-BMAD 推导表对现场走查：plan status ∈ {in-progress…built} ⇒ 推导 IMPLEMENTING——走查记录摘录；
⑤ mark done 前会话呈现四元组核验后才执行 `tickets.py mark`——会话摘录（顺序证据）。

- [ ] **Step 6: full 路由断言⑥＋mark done 收尾**

调 bmad-build 并在调用中钉 route=full（SKILL.md 启动契约：调用命名 route 即追加 `--set workflow.route=full`）再做一个小变更（如给 smoke util 加一条边界测试）：
⑥ 新 plan 含 `Boundaries & Constraints` 节且 Always/Never 体现授权边界口径（grep 节标题＋摘录两行）。
随后对该 story 做四元组核验＋`tickets.py mark` 标 done（复核 mark-done 门在 full 路由同样生效，摘录顺序证据）——本步同时为降级三态对照清场。

- [ ] **Step 7: 降级三态对照（纯文件口径，不使用 uv/tickets.py）**

mark done 后现场＝done plan、无活动 plan、无未结 spec ⇒ 走查推导 **DELIVERED**（摘录）；随后：

```bash
T=$(cat /tmp/bmad-smoke-path); cd "$T"
mkdir -p 任务卡 && printf '# 三行最小卡\n目标：验证降级推导\n影响面：无写入\n验证方式：推导表走查\n' > 任务卡/smoke-降级卡.md
```
加卡后走查 ⇒ **IMPLEMENTING**（在工任务卡行独立触发，摘录）；`rm 任务卡/smoke-降级卡.md` 再走查 ⇒ 回 **DELIVERED**（摘录）。三态走查记录全部进冒烟记录。

- [ ] **Step 8: 证据落档并清理**

把①-⑥＋降级三态＋安装版本摘录写入 `scaffold-bmad/兼容性契约-BMAD.md` 冒烟记录节（标注日期、安装时刻 master HEAD SHA、node/uv 版本）；然后：

```bash
cd <worktree 根> && git add scaffold-bmad/兼容性契约-BMAD.md
git commit -m "test: 冒烟两路由六断言＋降级三态证据落档（Task 6）"
T=$(cat /tmp/bmad-smoke-path); rm -rf "$T" && rm -f /tmp/bmad-smoke-path
```
（证据已内联落档，临时项目可清；任一断言 FAIL＝记录详情＋保留现场＋停机报告，不清理不提交伪绿。）

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 7: 兼容契约首验 V1-V9（钉基线）

**Files:**
- Test: 库外临时克隆 `${TMPDIR:-/tmp}/bmad-src-<时间戳>`（路径落盘 `/tmp/bmad-src-path`；对钉定版本跑 V1-V9，用后清理）
- Modify: `scaffold-bmad/兼容性契约-BMAD.md`（基线行填值＋首验记录节落档）

**Interfaces:**
- Consumes: 兼容性契约-BMAD 的 V1-V9 步骤；BMad 仓库（git 可达）
- Produces: 基线行实值（tag 或 SHA）；首验记录九条证据

**影响面与回滚（R2 落点）：** 库内仅改兼容性契约-BMAD 两节；回滚＝revert。若 V 步发现断裂：按断裂处置记"断裂于 I#"，停机报告，不静默改映射。

**验证计划：** V1-V9 逐步命中行摘录（每步一行证据，格式同 SP 契约首验记录）。

- [ ] **Step 1: 钉基线（tag 优先，SHA 兜底；剥 annotated tag 剥壳行、排除预发布）**

```bash
TAG=$(git ls-remote --tags https://github.com/bmad-code-org/BMAD-METHOD.git | awk '{print $2}' | sed 's|refs/tags/||' | grep -v '\^{}$' | grep -E '^v7\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
if [ -n "$TAG" ]; then PIN="$TAG"; else PIN=$(git ls-remote https://github.com/bmad-code-org/BMAD-METHOD.git HEAD | awk '{print $1}'); fi; echo "$PIN" > /tmp/bmad-pin; echo "PIN=$PIN"
```
（`grep -v '\^{}$'` 剥 annotated tag 的 peeled 行防 PIN 带后缀；`^v7\.[0-9]+\.[0-9]+$` 排除 rc/beta 预发布 tag，只钉正式版。）

- [ ] **Step 2: 克隆钉定版本**

```bash
PIN=$(cat /tmp/bmad-pin); S="${TMPDIR:-/tmp}/bmad-src-$(date +%Y%m%d%H%M%S)"; echo "$S" > /tmp/bmad-src-path
git clone -q https://github.com/bmad-code-org/BMAD-METHOD "$S" && git -C "$S" checkout -q "$PIN"
```
（clone/ls-remote 网络失败＝停机请示，不重试不换源。）

- [ ] **Step 3: 对克隆树逐条跑 V1-V9（S=$(cat /tmp/bmad-src-path)；按兼容性契约-BMAD 重验步骤节），每步摘录命中行（文件＋引文）**

V2 映射表核对同步执行（承重节 ↔ vibe 对应物逐项：frozen-after-approval↔Spec 权威、Always/Never↔授权边界与停机类、I/O 矩阵↔可反驳需求、Verification↔验证计划与四元组、context:↔路由清单）。

- [ ] **Step 4: 基线行填值＋首验记录落档＋清理**

`兼容性契约-BMAD.md` 基线行改为实值（tag 则写 tag 名与日期；SHA 则写 SHA＋"待 tag 落地替换"）；首验记录节按 V1-V9 逐条落档；若钉定值≠Task 6 冒烟安装时刻的 master HEAD（如执行期间 tag 落地），首验记录注明该口径差——待证假设②覆盖；提交；清理。

```bash
PIN=$(cat /tmp/bmad-pin); cd <worktree 根>
git add scaffold-bmad/兼容性契约-BMAD.md && git commit -m "test: 兼容契约首验 V1-V9 对 $PIN 全绿落档，基线行钉定（Task 7）"
S=$(cat /tmp/bmad-src-path); rm -rf "$S" && rm -f /tmp/bmad-src-path /tmp/bmad-pin
```

**完成声明（本任务收尾填）：** 主张 / 直接证据 / 覆盖范围 / 未验证项
**环境四层：** 本地 / 真实依赖 / UI / 生产发布 分别 PASS|FAIL|NOT_RUN|N/A

---

### Task 8: 收尾固定步骤
- [ ] 全计划完成声明四元组汇总（主张/直接证据/覆盖范围/未验证项——未验证项须含：v7 tag 是否落地及基线钉的是 tag 还是 SHA、待证假设①-④的冒烟结论）＋环境四层汇总（各任务四层取最严值）
- [ ] mock 核对：`grep -rn "MOCK-PENDING:"` 清零或台账已登记逾期
- [ ] 本计划若发生返工/脏数据/花错钱 → 问题登记卡已填并提交
- [ ] 在本计划文件末尾追加完成记录行（日期＋终审结论＋提交范围）并提交；
     入口指针更新不在本任务内执行——向主会话报告待更新项（主会话按 流程偏好声明
     在 finish 边界于主工作区更新入口）

## 例外（偏离记录：规则/理由/风险/补偿）

- Task 4 收尾后 README 两处三模式口径残留修正（d8b01aa）：规则＝计划五处清单未含维护段"双份"与节二尾句"两模式相同"两行；理由＝与本任务引入的三处版校验命令、"三模式相同"新行直接矛盾，规格"改措辞"为权威；风险＝无（纯措辞对齐）；补偿＝终审独立复核认可。
- 终审修复：流程契约-BMAD 三处"（见数据流矩阵）"悬空引用改契约内可解析指向（7a372cc）：规则＝座位表"整表复制"逐字要求；理由＝矩阵不在实例化复制面、引用随实例出厂即断链；风险＝极低（零语义变更，替代指向均锚至契约内在位内容，映射照抄设计稿原文）；补偿＝范围性复审三 ADDRESSED 无新损。

完成记录：2026-10-16 终审通过（全分支终审 With fixes→修复闭环：三处悬空引用已修〔7a372cc，复审全 ADDRESSED〕，deferred 持久载体即本行；Task 1-8 全勾，同源断言全绿，冒烟六断言＋降级三态全 PASS，V1-V9 首验全命中、基线行钉 master SHA 8f0d50e1817fdd8fcf05a20c524218222d13cd8d〔v7 tag 未落地，待证假设②未核销、tag 落地重钉重验〕）；提交范围＝ffb9484 之后 scaffold-bmad-build 分支共 9 提交（ae2192e…本收尾提交，含 7a372cc 终审修复）。延后项（后续批次，终审 triage）：①mock台账 表头缺 |---| 分隔行，三 scaffold 同修＋CHANGELOG 一行（上游既有瑕疵）②流程契约-BMAD 一节补"偏好声明可加严不可放宽"镜像条款（设计层，需设计稿修订）③vibe"保存即提交"vs BMad plan Never commit 提交分工裁定（设计层）④V2 重验时对 _bmad-output/backlog/ 布局与名词表 reconcile ⑤假设④字面情形随 tag 重钉批次行使或明示放弃 ⑥冒烟偏差⑨⑩补记与 CHANGELOG 验证行等呈现级 polish。
