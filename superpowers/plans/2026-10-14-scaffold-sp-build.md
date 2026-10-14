# scaffold-sp 桥接层实施计划（v1）

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按设计稿 v1.2 在 `vibe-methods/` 库内建成 scaffold-sp/ 桥接层——superpowers 流程脚手架（流程契约＋兼容性契约＋计划模板＋设计稿检查单＋指针版入口＋五卡同源复制），并用断言式自检与实例化冒烟（含 V1-V7 首验实填基线行）验证。

**Architecture:** 宪法与 docs/ 知识层两模式共享零改动；SP 特有语义全部落在"常驻声明（AGENTS.md 第三块）＋流程契约"两层；对 superpowers 的依赖收敛为兼容性契约的九条不变量 I1-I9 与重验 V1-V7。文档工程，无运行时代码，验证＝断言式命令＋负向自测＋实例化冒烟。

**Tech Stack:** Markdown、git、Git Bash（GNU grep/sed/wc/diff/mktemp）。

**Spec:** `superpowers/design/2026-10-14-scaffold-sp-桥接层设计稿.md`（**v1.2**；本计划从它展开，执行者必须同时持有两份文件。规格与本文冲突时以规格为准，按 SDD ruling 记台账裁定；反射级风险按【停机类】停机。）

## Global Constraints

- 语言：全部新文件简体中文。**内容唯一来源＝设计稿 v1.2**——设计稿已给全文的块（§5 声明、§6 计划模板骨架、§8 入口、§9 信号定义与推导表、§15 不变量表与 V 清单）逐字复制，不得凭记忆改写；需组装的正文以本计划内联稿为准。
- 宪法块零改动：scaffold-sp/AGENTS.md 第一块逐字节＝库根 `AGENTS.md` 当前宪法（含版本行）；参数卡块＝`scaffold/AGENTS.md` 参数卡块逐字节。**全程不得修改库根 AGENTS.md、CLAUDE.md、scaffold/、PROMOTION.md、LEDGER.md**；CHANGELOG.md 仅按既有表列追加一行。
- 五卡同源：`scaffold-sp/templates/` 五卡逐字节＝`scaffold/templates/` 同名文件（Task 6 复制＋diff 断言）。
- 库文件正文禁章节号引用：新文件正文的指针一律整文件路径；节号（§N）只允许出现在文末"来源"脚注。
- 基线行不得预写结论：兼容性契约基线行保持"待实填"形态直至 Task 11 跑完 V1-V7。
- 断言层纪律：每条验证必须是 `[ 实际 = 期望 ] || { 报错; exit 1; }` 形式；`grep -c` 计行数、多文件输出 `路径:计数`，计次数用 `grep -o … | wc -l`；每类新检测器首次正式使用前先做一次**负向自测**（塞入已知假样本确认它真的报警）。
- 提交纪律：信息以 `docs:`/`feat:`/`chore:`/`test:` 开头，以 `Co-Authored-By: Claude Code <noreply@anthropic.com>` 结尾（第二个 `-m`）；`git add` 用显式路径；方法层落盘文件每任务收尾即提交。
- 常用校验在仓库根执行。仓库根绝对路径（冒烟回程用）：`E:/编成教程/赋范大模型教程/【专题课】Pi Agent 快速入门实战/Part 4. 交付 Pi 应用——从双端 Spec 到业务迁移/vibe-methods`
- superpowers 插件目录（V1 用，执行时取最高版本）：`C:/Users/jy238/.claude/plugins/cache/claude-plugins-official/superpowers/`（下称 `$SP`）。

---

### Task 1: 骨架＋scaffold-sp/AGENTS.md＋CLAUDE.md

**Files:**
- Create: `scaffold-sp/AGENTS.md`、`scaffold-sp/CLAUDE.md`、`scaffold-sp/templates/.gitkeep`

**Interfaces:**
- Produces: 三块结构 AGENTS.md（后续任务的 diff 与指针对账都以它为对象）；`scaffold-sp/templates/` 目录（Task 5/6 落文件）。

- [ ] **Step 1: 建骨架并提交既有基线**

```bash
mkdir -p scaffold-sp/templates && touch scaffold-sp/templates/.gitkeep
git add scaffold-sp && git commit -m "chore: scaffold-sp 目录骨架" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

- [ ] **Step 2: 组装 AGENTS.md 三块**

第一块＝库根 `AGENTS.md` 全文逐字复制（`cat AGENTS.md > scaffold-sp/AGENTS.md` 起步，不得有任何增删改——含宪法头部版本行）。
第二块＝从 `scaffold/AGENTS.md` 复制"参数卡（12 字段）"整节（从 `## 参数卡（12 字段）` 标题到 yaml 围栏结束，含分隔线），逐字节不改。
第三块＝设计稿 §5 代码块内"流程偏好声明"全文逐字复制（从 `## 流程偏好声明（superpowers 流程引擎适配）` 到最后一行）。

- [ ] **Step 3: 同源副本**

```bash
cp scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md && diff scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md && echo COPY_OK
```
期望输出 `COPY_OK`。

- [ ] **Step 4: 三块结构断言**

```bash
n=$(grep -c '^## ' scaffold-sp/AGENTS.md); [ "$n" -ge 5 ] || { echo "FAIL: 二级标题数 $n"; exit 1; }
grep -q '^# 项目宪法（常驻）' scaffold-sp/AGENTS.md || { echo "FAIL: 宪法块缺失"; exit 1; }
grep -q '^## 参数卡（12 字段）' scaffold-sp/AGENTS.md || { echo "FAIL: 参数卡块缺失"; exit 1; }
grep -q '^## 流程偏好声明（superpowers 流程引擎适配）' scaffold-sp/AGENTS.md || { echo "FAIL: 声明块缺失"; exit 1; }
N=$(wc -l < AGENTS.md); head -n "$N" scaffold-sp/AGENTS.md | diff - AGENTS.md >/dev/null || { echo "FAIL: 宪法块前 $N 行与库根不一致"; exit 1; }
```
末条语义：scaffold-sp/AGENTS.md 前 N 行（N＝库根 AGENTS.md 行数）与库根逐字节相同。

- [ ] **Step 5: 声明关键句断言（防抄写漂移）**

```bash
grep -q '宪法元规则二与开工范式"入口状态机"节的状态判定机制一律以' scaffold-sp/AGENTS.md || { echo "FAIL: 替代执行句缺失"; exit 1; }
grep -q '唯一写入者＝主会话' scaffold-sp/AGENTS.md || { echo "FAIL: 单写者句缺失"; exit 1; }
grep -q '完成记录行仅在 finish 时由收尾任务追加' scaffold-sp/AGENTS.md || { echo "FAIL: 完成记录行限定句缺失"; exit 1; }
grep -q 'V1-V7' scaffold-sp/AGENTS.md || { echo "FAIL: 重验清单编号错误"; exit 1; }
grep -q '有插件会话开工时比对当前插件版本' scaffold-sp/AGENTS.md || { echo "FAIL: 版本比对触发句缺失"; exit 1; }
```

- [ ] **Step 6: 提交**

```bash
git add scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md && git commit -m "feat: scaffold-sp AGENTS.md 三块结构（宪法+参数卡+流程偏好声明）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 2: 00-项目入口.md 指针版

**Files:**
- Create: `scaffold-sp/00-项目入口.md`

**Interfaces:**
- Produces: SP 模式入口模板（Task 9/10 冒烟的实例化对象；推导表的读取对象）。

- [ ] **Step 1: 写入口文件**

内容＝设计稿 §8 代码块全文逐字复制（含"当前活动计划/现行文档/库版本钉子/最后写入时间／会话工具名／superpowers 版本"行、"## 下一步"节、尾部两行引语）。

- [ ] **Step 2: 无状态字段断言＋负向自测**

```bash
grep -E '状态：(AWAITING_REQUIREMENTS|PLANNING|IMPLEMENTING|DELIVERED|PAUSED)' scaffold-sp/00-项目入口.md && { echo "FAIL: 入口含状态字段"; exit 1; } || echo NO_STATE_OK
grep -q '由 流程契约.md 推导表从持久信号推导' scaffold-sp/00-项目入口.md || { echo "FAIL: 推导指引缺失"; exit 1; }
grep -q '唯一写入者＝主会话' scaffold-sp/00-项目入口.md || { echo "FAIL: 单写者注缺失"; exit 1; }
grep -q '^## 下一步' scaffold-sp/00-项目入口.md || { echo "FAIL: 下一步节缺失"; exit 1; }
```
负向自测（验证检测器本身会报警）：临时副本塞入一行 `状态：IMPLEMENTING`，重跑第一条 grep，应命中并打印 FAIL；跑完删除副本。

- [ ] **Step 3: 提交**

```bash
git add scaffold-sp/00-项目入口.md && git commit -m "feat: scaffold-sp 入口指针索引版（无状态字段）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 3: 流程契约.md（核心条约全文）

**Files:**
- Create: `scaffold-sp/流程契约.md`

**Interfaces:**
- Consumes: 设计稿 §4/§5（解释段）/§9-§14/§16。
- Produces: SP 模式全部语义裁决的落文（Task 10 冒烟的断言对象）。

- [ ] **Step 1: 写流程契约全文**

按以下结构落文。一~八节标题固定；二、三节的表格与条款逐字取自设计稿 §4 座位分配表（新增"00-项目入口.md 写入权"行）与 §9 全部内容（替代执行条款、信号定义、判定规则、六行推导表、生命周期封闭性自查）；四~六、九节按设计稿 §10-§14、§16 降级段展开，语义不得偏离；第六节内嵌自备提示词全文。

```markdown
# 流程契约（superpowers 流程引擎 × vibe-methods 标准层）

> 术语以 docs/00-术语表.md 为准。本文件是 SP 模式的语义条约：宪法管标准，技能管流程，
> 冲突时宪法优先。本文件不放宽任何宪法义务；对宪法条文的 SP 解释仅限第三节"替代执行条款"。
> 实例化自方法库 scaffold-sp/；版本行随库 CHANGELOG 钉。

## 一、定位与优先级

- 本项目以 superpowers 为流程引擎：宪法（AGENTS.md 第一块）管标准，技能管流程，冲突时宪法优先
  （依据 using-superpowers 的用户指令优先级规则）。
- superpowers bootstrap（SessionStart 注入）是 harness 流程指令，不是项目方法文件；宪法
  "本文件是唯一常驻方法文件"中的"方法文件"指项目侧方法论文档，参数卡与流程偏好声明与宪法
  同文件落盘，不构成第二常驻文件。
- 流程偏好声明（AGENTS.md 第三块）可加严宪法义务（如把契约级修复纳入开工比对），不可放宽；
  加严走用户指令优先级，不构成宪法改动。

## 二、座位分配表

（逐字复制设计稿 §4 座位分配表，含"00-项目入口.md 写入权"行与表尾判据句：
判据：每行只有一个写入者；另一方只读或经官方扩展点注入。）

## 三、替代执行条款与阶段推导表

（逐字复制设计稿 §9 全部内容：替代执行条款、信号定义六条、判定规则两句、六行推导表、
生命周期封闭性自查段。）

## 四、自治语义与停机映射

（按设计稿 §10 全部落文：SDD 四类停机照旧；反射级停机类不可 ruling 消化；裁剪指南暂停条件
五项映射；ruling 记台账、Finish 步"Rulings I made"交用户复核；SDD 不可用走 executing-plans；
调试技能是流程、路由命中文件是标准。）

## 五、裁剪与例外通道

（按设计稿 §11 落文：用户明示跳过技能步骤时技能让位；跳过记录于计划例外项或任务卡例外节，
四要素规则/理由/风险/补偿。）

## 六、审查与异源加座（自备提示词）

- 任务审查与终审照 superpowers。
- 异源加座为按条件启用项：档位＝企业级或涉单向门变更，终审跨 harness 独立跑一遍，用下方
  自备提示词；无法安排时在计划例外节记录"异源不可得"。
- 审查建议采纳前反向三验：事实可验／与既有约束一致／代价评估。

自备异源审查提示词（发起方复制给异厂 CLI，材料由发起方填充）：

  你是独立审查者，与实现方无共享上下文，只依据下列材料审查：
  【目标】<一句话：本次变更要达成什么>
  【契约与验收】<设计稿路径或关键内容：状态机/所有权/不变量/验收样例>
  【变更范围】<git diff BASE..HEAD 的文件路径或粘贴>
  审查规则：
  1. 只报有证据的问题：每条给 文件:行、问题、为什么重要、建议修法；
  2. 分级：严重（错误/数据风险/安全）/一般（架构、缺失、测试缺口）/轻微；
  3. 实现方的自我评价不作为证据；不重述实现方结论；
  4. 结论三选一：可合并／修后可合并／阻断（附阻断条目）。
  边界：只读审查；不运行有副作用的命令；不修改任何文件。

## 七、交接

（按设计稿 §13 落文：计划内恢复靠 SDD 台账；跨会话/跨工具/污染走交接卡六字段；台账位置注
"残留"字段；交接卡随保存即提交；降级进度源条款覆盖。）

## 八、经验回流单一化

（按设计稿 §14 落文：一切教训走问题登记卡→LEDGER→PROMOTION；纯流程引擎规则才用
writing-skills 且产物在库外。）

## 九、降级（无插件会话）

- 宪法＋路由＋推导表照常工作（推导输入为文件存在性与文件内容，工具中立）。
- 执行计划以 git log＋交接卡为进度源；复选框与已删除的台账不可作进度源。
- 新工作走任务卡通道（非计划通道）。
- 插件版本不可知时按兼容性契约基线行版本执行知识层，并在入口标记待重验。

来源：scaffold-sp 设计稿 v1.2（库 superpowers/design/2026-10-14-scaffold-sp-桥接层设计稿.md）
```

- [ ] **Step 2: 结构断言**

```bash
for s in '^## 一、定位与优先级' '^## 二、座位分配表' '^## 三、替代执行条款与阶段推导表' '^## 四、自治语义与停机映射' '^## 五、裁剪与例外通道' '^## 六、审查与异源加座' '^## 七、交接' '^## 八、经验回流单一化' '^## 九、降级'; do grep -q "$s" scaffold-sp/流程契约.md || { echo "FAIL: 缺节 $s"; exit 1; }; done
[ "$(grep -c '^| ' scaffold-sp/流程契约.md)" -ge 16 ] || { echo "FAIL: 座位表行数不足"; exit 1; }
grep -q '自上而下取首个成立的行' scaffold-sp/流程契约.md || { echo "FAIL: 判定规则缺失"; exit 1; }
grep -q '你是独立审查者' scaffold-sp/流程契约.md || { echo "FAIL: 自备提示词缺失"; exit 1; }
grep -q 'git log＋交接卡为进度源' scaffold-sp/流程契约.md || { echo "FAIL: 降级进度源缺失"; exit 1; }
```

- [ ] **Step 3: 章节号引用断言（正文禁、脚注豁免）＋负向自测**

```bash
bad=$(grep -nE '（§|见 §|读 §|按 §' scaffold-sp/流程契约.md | grep -v '来源：' || true); [ -z "$bad" ] || { echo "FAIL: 正文章节号引用：$bad"; exit 1; }
```
负向自测：临时副本加一行"按 §3 执行"，重跑应报 FAIL；删除副本。

- [ ] **Step 4: 提交**

```bash
git add scaffold-sp/流程契约.md && git commit -m "feat: 流程契约——座位分配/替代执行/推导表/自治映射/自备审查提示词" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 4: 兼容性契约.md

**Files:**
- Create: `scaffold-sp/兼容性契约.md`

**Interfaces:**
- Consumes: 设计稿 §15 全部。
- Produces: I1-I9＋基线行＋V1-V7＋断裂处置（Task 11 首验后回填基线行）。

- [ ] **Step 1: 写兼容性契约全文**

结构：标题＋引语（"本文件列出桥接层依赖的全部 superpowers 接口面不变量；会话开工版本比对与升级重验的规则在此"）→"依赖不变量清单"（逐字复制设计稿 §15 的 I1-I9 四列表，含"重验映射"列）→"基线行"（逐字复制设计稿 §15 的待实填形态）→"升级重验清单"（逐字复制 V1-V7）→"断裂处置"（逐字复制）→"诚实边界"（逐字复制）→ 文末来源脚注 `来源：scaffold-sp 设计稿 v1.2（库 superpowers/design/2026-10-14-scaffold-sp-桥接层设计稿.md）`。

- [ ] **Step 2: 断言**

```bash
[ "$(grep -c '^| I[0-9]' scaffold-sp/兼容性契约.md)" -eq 9 ] || { echo "FAIL: 不变量行数≠9"; exit 1; }
[ "$(grep -cE '^- V[0-9] ' scaffold-sp/兼容性契约.md)" -eq 7 ] || { echo "FAIL: 重验步数≠7"; exit 1; }
grep -q '首验基线：superpowers 6.3.0' scaffold-sp/兼容性契约.md || { echo "FAIL: 基线行缺失"; exit 1; }
grep '首验基线' scaffold-sp/兼容性契约.md | grep -q '通过' && { echo "FAIL: 基线行预写通过"; exit 1; } || echo PENDING_OK
grep -q '契约级修复' scaffold-sp/兼容性契约.md || { echo "FAIL: 断裂处置类型标缺失"; exit 1; }
```
负向自测：临时副本把基线行改成"…首验 V1-V7 通过"，第四条检测应报 FAIL；删除副本。

- [ ] **Step 3: 提交**

```bash
git add scaffold-sp/兼容性契约.md && git commit -m "feat: 兼容性契约——I1-I9 不变量、V1-V7 重验、待实填基线行" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 5: templates/ 计划模板＋设计稿检查单

**Files:**
- Create: `scaffold-sp/templates/计划模板.md`、`scaffold-sp/templates/设计稿检查单.md`、删除 `scaffold-sp/templates/.gitkeep`

**Interfaces:**
- Produces: SP 计划与设计稿的起草模板（冒烟 Task 10/11 的使用对象）。

- [ ] **Step 1: 写计划模板**

内容＝设计稿 §6 的四反引号代码块内骨架全文逐字复制（从 `# [特性名] 实施计划` 到收尾任务最后一个勾选项；保留全部 `[特性名]` 类模板占位符与 `Task N+1: 收尾固定步骤` 编号形态）。

- [ ] **Step 2: 写设计稿检查单**

首行指针 `> 先读 docs/10-开工/开工范式.md 再填本单。`；正文＝按设计稿 §7 的十二个必答节逐一落节标题（目标与非目标／名词表／数据流矩阵／状态机与所有权／持久化不变量／决策与失败分支／契约影响面／切片与恢复／约束与授权／待证假设／跑通证据计划／未验证项），每节标题下留一行填写位 `（按风险可省略，关键排除须留理由）`；文末档位门槛段＝设计稿 §7 末段逐字。

- [ ] **Step 3: 断言**

```bash
grep -q 'REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development' scaffold-sp/templates/计划模板.md || { echo "FAIL: 承重行缺失"; exit 1; }
grep -q '^\*\*Spec:\*\* superpowers/design/' scaffold-sp/templates/计划模板.md || { echo "FAIL: Spec 指针缺失"; exit 1; }
for k in '【宪法反射，逐字】' '【路由命中】' '【档位与裁剪】' '【授权边界】' '【停机类】' '【登记纪律】' '立项检查（DoR 五问' '影响面与回滚（R2 落点）' '完成声明（本任务收尾填）' '环境四层' '收尾固定步骤（编号续接'; do grep -q "$k" scaffold-sp/templates/计划模板.md || { echo "FAIL: 缺 $k"; exit 1; }; done
grep -qE '防假通过\.md[0-9④]' scaffold-sp/templates/计划模板.md && { echo "FAIL: 章节号指针残留"; exit 1; } || echo NO_SECTION_REF
[ "$(grep -c '^## ' scaffold-sp/templates/设计稿检查单.md)" -ge 12 ] || { echo "FAIL: 检查单节数不足"; exit 1; }
```

- [ ] **Step 4: 提交**

```bash
git rm -q scaffold-sp/templates/.gitkeep && git add scaffold-sp/templates/计划模板.md scaffold-sp/templates/设计稿检查单.md && git commit -m "feat: 计划模板与设计稿检查单" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 6: 五卡同源复制＋diff 断言

**Files:**
- Create: `scaffold-sp/templates/{决策卡,任务卡,mock台账,交接卡,问题登记卡}.md`

**Interfaces:**
- Consumes: `scaffold/templates/` 五卡。
- Produces: scaffold-sp 自包含模板集（七件齐）。

- [ ] **Step 1: 复制**

```bash
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do cp "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md"; done
```

- [ ] **Step 2: diff 断言＋负向自测**

```bash
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" >/dev/null || { echo "FAIL: $f 不同源"; exit 1; }; done && echo FIVE_CARDS_SYNC
[ "$(ls scaffold-sp/templates/*.md | wc -l)" -eq 7 ] || { echo "FAIL: 模板数≠7"; exit 1; }
```
负向自测：向 `scaffold-sp/templates/交接卡.md` 临时追加一行 `x`，重跑 diff 应报 FAIL；`git checkout -- scaffold-sp/templates/交接卡.md` 还原后重跑应回 SYNC。

- [ ] **Step 3: 提交**

```bash
git add scaffold-sp/templates && git commit -m "feat: 五卡同源复制进 scaffold-sp（自包含模板集七件）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 7: README 两种流程模式＋定位行改写＋CHANGELOG 记行

**Files:**
- Modify: `README.md`（第二节改造＋第一节定位行改写）、`CHANGELOG.md`（追加一行）

**Interfaces:**
- Consumes: 设计稿 §16 第一条。
- Produces: 库级使用说明与版本记录。

- [ ] **Step 1: 改写 README 定位行**

把 README"一、这是什么"节中"工具栈"一条整行替换为：

```
- 工具栈：Claude Code、Pi Agent 与其他 CLI Agent 混用；标准层（宪法＋docs＋卡片）一切机制以
  可移植为先（AGENTS.md 文件约定、任务模板），不依赖任何一家专属的 hooks/skills；scaffold-sp/
  是显式声明的 superpowers 流程适配层，依赖面收敛于其兼容性契约的九条不变量。
```

- [ ] **Step 2: 增"两种流程模式"节**

在 README 第二节（实例化步骤）之前插入：

```markdown
## 两种流程模式（实例化前二选一）

| 模式 | 复制面 | 适用 |
|---|---|---|
| 便携流程 | scaffold/ 全部（五卡）＋库 docs/ 整棵 | Pi 及其他未用 superpowers 的工具 |
| superpowers 流程 | scaffold-sp/ 整目录（含七件模板与两契约）＋库 docs/ 整棵 | 以 superpowers 为流程引擎的会话 |

两模式共享同一宪法（逐字节相同，版本钉子一致）与同一 docs/ 知识层；宪法与知识规则不因模式而异。
SP 模式的语义裁决见实例化后的 流程契约.md；插件升级比对见 兼容性契约.md。
工程纪律：实例化即 git init＋全量首次提交；一切方法层落盘工件（设计稿/计划/卡片/台账/入口）保存后立即提交。

维护（五卡同源纪律）：五张卡片在 scaffold/templates/ 与 scaffold-sp/templates/ 双份逐字节相同，
修改任一处必须同步另一处。校验命令（库根执行）：
`for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" || exit 1; done`
```
原"二、实例化步骤"改为便携模式的落位表（内容不动），节后加一句："superpowers 流程模式的复制面与落位见上表；其余实例化规则（钉版本、自包含、回流）两模式相同。"

- [ ] **Step 3: CHANGELOG 追加行**

先读 `CHANGELOG.md` 表头列名，按既有列格式追加一行，字段：日期＝2026-10-14；版本＝现最高版本之次版本号提升（如现最高为 v1.0.x 则记 v1.1.0）；类型＝新增；变更＝"scaffold-sp 桥接层：流程契约/兼容性契约/计划模板/设计稿检查单/入口指针版/五卡同源复制"；防的具名风险＝"双方法体系管辖权未定义导致的状态双源与停车请示"；不加宪法级修复标（宪法未动）。

- [ ] **Step 4: 断言**

```bash
grep -q '两种流程模式' README.md || { echo "FAIL: 新节缺失"; exit 1; }
grep -q 'scaffold-sp/ 是显式声明的 superpowers 流程适配层' README.md || { echo "FAIL: 定位行未改写"; exit 1; }
grep -q '契约级修复\|scaffold-sp' CHANGELOG.md || { echo "FAIL: CHANGELOG 未记行"; exit 1; }
tail -1 CHANGELOG.md | grep -q '2026-10-14' || { echo "FAIL: CHANGELOG 末行日期错误"; exit 1; }
```

- [ ] **Step 5: 提交**

```bash
git add README.md CHANGELOG.md && git commit -m "docs: README 两种流程模式与定位行改写，CHANGELOG 记 scaffold-sp 版本行" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 8: 术语表补 12 条

**Files:**
- Modify: `docs/00-术语表.md`（表末追加 12 行）

**Interfaces:**
- Produces: 新术语正名（Task 9 自检的覆盖对象）。

- [ ] **Step 1: 追加 12 行**

按既有四列（正名｜一句话定义｜业界对应｜源材料别名/出处）追加：

```
| 流程契约 | SP 模式语义条约：座位分配、替代执行、推导与停机的裁决书 | — | scaffold-sp 设计稿 |
| 流程偏好声明 | AGENTS.md 内常驻的 SP 适配偏好块（路径/结构/边界触发） | user preferences | scaffold-sp 设计稿 |
| 座位分配 | 每类真相源只有一个写入者的归属表（唯一属主） | single source of truth | scaffold-sp 设计稿 |
| 活动计划 | 入口所列且其文件末尾无完成记录行的计划（集合语义） | — | scaffold-sp 设计稿 |
| 推导状态 | 由持久信号自上而下取首行判定的项目阶段 | derived state | scaffold-sp 设计稿 |
| 兼容性重验 | 插件版本与基线行不一致时跑的 V1-V7 语义存在性核对 | — | scaffold-sp 设计稿 |
| 异源加座 | 终审跨 harness 独立审查的自备提示词通道 | cross-vendor review | 裁剪指南·异源审核、scaffold-sp 设计稿 |
| 计划模板 | 内嵌宪法字段的 superpowers 计划骨架 | plan template | scaffold-sp 设计稿 |
| 设计稿检查单 | 特性级设计稿必答节清单 | design checklist | scaffold-sp 设计稿 |
| 接口面不变量 | 桥接依赖的九条可检测稳定接口（I1-I9） | interface invariant | scaffold-sp 设计稿 |
| 同源纪律 | 双份文件逐字节相同并以 diff 断言维护的规则 | — | scaffold-sp 设计稿 |
| 首验基线 | 兼容性契约中留档的首验插件版本与结论行 | baseline | scaffold-sp 设计稿 |
```

- [ ] **Step 2: 断言**

```bash
for t in 流程契约 流程偏好声明 座位分配 活动计划 推导状态 兼容性重验 异源加座 计划模板 设计稿检查单 接口面不变量 同源纪律 首验基线; do grep -q "^| $t |" docs/00-术语表.md || { echo "FAIL: 术语缺 $t"; exit 1; }; done && echo TERMS_OK
```

- [ ] **Step 3: 提交**

```bash
git add docs/00-术语表.md && git commit -m "docs: 术语表补 scaffold-sp 12 条" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 9: 全库自检（扩展）

**Files:**
- 无新增文件（本任务为断言 batteries；发现问题则回对应任务修复后重跑）

**Interfaces:**
- Consumes: Task 1-8 全部产物。

- [ ] **Step 1: 指针对账**

scaffold-sp 各文件正文引用的库内路径逐一存在：对 `scaffold-sp/` 全部 md 提取 `docs/…\.md`、`templates/…\.md`、`superpowers/(design|plans)/` 引用，去重后逐条 `[ -f ]` 核验（在实例化视角下 `templates/` 指项目根 templates/，核验时映射到 `scaffold-sp/templates/`）。

- [ ] **Step 2: 同源与宪法断言汇总重跑**

重跑 Task 1 Step 4/5、Task 2 Step 2、Task 5 Step 3、Task 6 Step 2 全部断言，全绿。

- [ ] **Step 3: 术语覆盖抽查**

`scaffold-sp/*.md` 与两模板中的关键黑话（活动计划/推导状态/座位分配/首验基线/接口面不变量/同源纪律/异源加座）逐一能在 `docs/00-术语表.md` 正名列命中。

- [ ] **Step 4: 结论记录**

把自检结果（各 batteries 通过/失败计数）写入本计划的执行记录（SDD 台账或任务报告），失败项回修后重跑至全绿。

---

### Task 10: 冒烟 A——实例化＋静态断言＋V1-V4/V6/V7 文本核对

**Files:**
- Create: 临时目录（`mktemp -d`）内实例化项目（不进库）

**Interfaces:**
- Consumes: Task 1-8 产物、superpowers 插件当前版技能文件。

- [ ] **Step 1: 实例化**

```bash
T=$(mktemp -d)/sp-smoke && mkdir -p "$T" && cd "$T" && git init -q
cp -r "<仓库根>/scaffold-sp/." .        # AGENTS/CLAUDE/入口/两契约落根，templates/ 七件随目录落 templates/
cp -r "<仓库根>/docs" .
git add -A && git commit -q -m "chore: 实例化冒烟基线"
[ -f AGENTS.md ] && [ -f 00-项目入口.md ] && [ -f 流程契约.md ] && [ "$(ls templates/*.md | wc -l)" -eq 7 ] && [ -d docs/10-开工 ] || { echo "FAIL: 落位不符"; exit 1; }
```

- [ ] **Step 2: 静态断言（§17.1）**

在 `$T` 内：宪法块逐字节＝库根 AGENTS.md（Task 1 Step 4 同法）；AGENTS.md 三块关键词齐全（Task 1 Step 5 同款 grep）；全部 `docs/…`、`templates/…` 指针可解析。

- [ ] **Step 3: 推导场景文件级断言（§17.3 文件级部分）**

在 `$T` 内构造场景目录（每场景一组入口/计划/卡片文件副本），按 流程契约.md 推导表逐场核对预期状态，覆盖八个场景：①全新（AWAITING）②有未结设计稿（PLANNING）③入口列计划且无完成记录行（IMPLEMENTING，路由行＝计划路由清单并集）④bounded 任务卡在工（IMPLEMENTING，非计划通道路由行＝便携口径）⑤卡内四元组填毕且无其他在工信号（回落 AWAITING/DELIVERED）⑥计划带完成记录行（DELIVERED）⑦交接卡残留首行标暂停（PAUSED 置顶压过③）⑧清除暂停标记后（回落③）。核对一律只读文件、不调技能——本身就是无插件降级会话的模拟，同时核对宪法元规则二经 AGENTS.md 声明替代句在这些场景下可执行、不误报冲突。结论逐场记入报告（推导表是语义规则，不是脚本；核对记录即证据）。

- [ ] **Step 4: V1-V4/V6/V7 文本核对**

```bash
SP=$(ls -d /c/Users/jy238/.claude/plugins/cache/claude-plugins-official/superpowers/*/ | sort -V | tail -1)
```
V1：`ls "$SP/skills"` 对照兼容性契约 I1 的 11 个技能名，全部存在。
V2：`grep -q "implicitly include" "$SP/skills/writing-plans/SKILL.md"` 且 `grep -qi "spec" "$SP/skills/writing-plans/SKILL.md"`。
V3：`grep -qi "user instructions" "$SP/skills/using-superpowers/SKILL.md"`。
V4：`grep -qi "preferences for" "$SP/skills/brainstorming/SKILL.md" "$SP/skills/writing-plans/SKILL.md"`。
V6：`grep -q "attention lens" "$SP/skills/subagent-driven-development/SKILL.md"` 且 `grep -q "Task" "$SP/skills/subagent-driven-development/scripts/task-brief"`。
V7：`grep -q "report-file path and report contract" "$SP/skills/subagent-driven-development/SKILL.md"` 或核对 implementer-prompt.md 报告节仍为"报告文件＋短状态"结构。
每条把命中行摘录进报告。

- [ ] **Step 5: 冒烟目录处置**

`cd <仓库根>`；临时目录保留路径记录在报告，随后删除（`rm -rf "$(dirname "$T")"`）。

---

### Task 11: 冒烟 B——迷你全流程＋V5＋基线行实填＋收尾

**Files:**
- Create: 临时项目（Task 10 同法新建）；Modify: 库 `scaffold-sp/兼容性契约.md`（基线行实填）

**Interfaces:**
- Consumes: 全部前序产物；superpowers 技能（brainstorming/writing-plans/SDD）。

- [ ] **Step 1: 迷你全流程（§17.2）**

在临时实例化项目内做一个小特性（建议：一个 20 行内的 CLI 小工具，含一个纯函数＋测试）：走 brainstorming（bounded 或 architectural 均可，产出设计稿落 `superpowers/design/`）→ 按模板写计划落 `superpowers/plans/`（两任务：功能＋收尾）→ SDD 执行 → finish。全程人工在场放行（冒烟目的为验证桥接，不为产出）。完成后核对：
- 入口无状态字段被写入；
- 计划含四反射＋路由清单＋编号收尾任务；
- 任务报告含四元组与环境四层；
- finish 后计划末尾有完成记录行、主会话已更新入口指针、推导状态＝DELIVERED；
- worktree 内宪法/参数卡/计划文件在场（git 提交纪律生效）。
逐项记入报告（这是 V5 之外的端到端证据）。

- [ ] **Step 2: V5——当前版技能生成计划兼容性**

上一步的 Plan 即 V5 样本：核对由 writing-plans 流程产出的计划含四承重节（Goal/Spec 指针/Global Constraints/Task N Files+Interfaces）与复选框语法，且与 计划模板.md 兼容（模板必答项在计划中有着落或按档位裁剪记录于例外）。若上一步计划由模板手写，则另跑一次"仅 brainstorming→writing-plans 原生生成"对照（不套模板），确认原生格式仍含四承重节。

- [ ] **Step 3: 基线行实填**

V1-V7 全部通过后，把库 `scaffold-sp/兼容性契约.md` 基线行改为：
`首验基线：superpowers <实际版本>（<日期> V1-V7 首验通过；证据见实施记录）`
若任一 V 步失败：按断裂处置记"断裂于 I#"，停机请示，不得实填"通过"。

- [ ] **Step 4: 提交实填**

```bash
git add scaffold-sp/兼容性契约.md && git commit -m "test: 兼容性契约基线行实填（V1-V7 首验）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

- [ ] **Step 5: 收尾固定步骤**

- [ ] 全计划完成声明四元组汇总（主张/直接证据/覆盖范围/未验证项，写入任务报告）
- [ ] mock 核对：`grep -rn "MOCK-PENDING:" scaffold-sp/ docs/00-术语表.md README.md` 清零（冒烟临时项目除外）
- [ ] 本计划若发生返工/脏数据/花错钱 → 问题登记卡已填并提交（复制 `scaffold/templates/问题登记卡.md` 至库根填写）
- [ ] 在本计划文件末尾追加完成记录行（日期＋终审结论＋提交范围）并提交；入口指针更新不在本任务内执行——向主会话报告待更新项
