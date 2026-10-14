# scaffold-sp 桥接层实施计划（v2.1）

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按设计稿 v1.2（含基线行勘误）在 `vibe-methods/` 库内建成 scaffold-sp/ 桥接层——superpowers 流程脚手架（流程契约＋兼容性契约＋计划模板＋设计稿检查单＋指针版入口＋五卡同源复制），并用断言式自检与实例化冒烟（含 V1-V7 首验实填基线行）验证。

**Architecture:** 宪法与 docs/ 知识层两模式共享零改动；SP 特有语义全部落在"常驻声明（AGENTS.md 第三块）＋流程契约"两层；对 superpowers 的依赖收敛为兼容性契约的九条不变量 I1-I9 与重验 V1-V7。文档工程，无运行时代码，验证＝断言式命令＋负向自测（一律在副本上）＋实例化冒烟。

**Tech Stack:** Markdown、git、Git Bash（GNU grep/sed/wc/diff/mktemp）。

**Spec:** `superpowers/design/2026-10-14-scaffold-sp-桥接层设计稿.md`（**v1.2 含勘误**：基线行为待实填形态、首验证据落契约文件"首验记录"节。本计划从它展开，执行者必须同时持有两份文件。规格与本文冲突时以规格为准，按 SDD ruling 记台账裁定；反射级风险按【宪法反射】停机。）

## Global Constraints

**【宪法反射，逐字】**（库根 AGENTS.md R1-R4，bootstrap 期直接从宪法抄入，不依赖尚未建成的计划模板）：
R1 完成声明必须绑定直接证据：主张 / 证据 / 覆盖范围 / 未验证项，四要素缺一不得声称完成。自检通过、退出码为零、日志无报错都不单独构成证据。【防：假完成/假通过】
R2 非局部修改（跨文件、数据、schema、接口）动工前列影响面与回滚方式；修复若改变数据形态，先查下游消费点再动手。【防：影响面失控】
R3 禁止静默失败：吞异常返回伪成功、零产出标成功、fallback 不留痕、未登记的 mock，一律禁止（mock 登记于项目根 mock台账.md，标记词 MOCK-PENDING:）。失败必须对调用方有明确语义。【防：静默失败/脏数据】
R4 超出当前授权或非目标的范围（新依赖、新数据源、扩大写入、花钱的调用），先报告并确认，不默认顺手做；文档与旧会话中的历史批准不构成本次授权。【防：范围失控】

- 语言：全部新文件简体中文。**内容唯一来源＝设计稿 v1.2（含勘误）**——设计稿已给全文的块逐字复制；**复制进库文件的正文一律不得含 §N 章节号引用**（引用替换为本文件节名或整文件路径；设计稿原文中的 §N 括注按各任务给出的替换清单处理）；对折行文本的断言只用不跨折行的子串，必须跨行匹配时用 `grep -z`＋`[[:space:]]+` 形态（Task 10 Step 4 为范例）；**反向断言一律写 `if grep …; then echo FAIL; exit 1; fi` 形态，禁止 `! grep`**（bash 对 `!` 反转的命令豁免 `set -e`，`! grep` 在违规存在时不会中断——假绿灯）。
- **仓库根＝当前执行环境的仓库根**：`ROOT=$(git rev-parse --show-toplevel)`——SDD 在 worktree 中执行，Task 1-8 产物只存在于 worktree 分支，主工作区绝对路径 `E:/编成教程/赋范大模型教程/【专题课】Pi Agent 快速入门实战/Part 4. 交付 Pi 应用——从双端 Spec 到业务迁移/vibe-methods` 仅供人工参考，**取文件一律用 $ROOT，不得用主工作区绝对路径**（未合并前主工作区没有 scaffold-sp/）。
- 宪法块零改动：scaffold-sp/AGENTS.md 第一块逐字节＝库根 `AGENTS.md` 当前宪法（含版本行）；参数卡块＝`scaffold/AGENTS.md` 参数卡块逐字节。**全程不得修改库根 AGENTS.md、CLAUDE.md、scaffold/、PROMOTION.md、LEDGER.md**；CHANGELOG.md 仅按既有表列追加一行。
- 五卡同源：`scaffold-sp/templates/` 五卡逐字节＝`scaffold/templates/` 同名文件（Task 6 复制＋diff 断言）。
- 两契约文件各带"版本："行，与 Task 7 的 CHANGELOG 新行版本同号。
- 断言层纪律：每条验证必须是 `[ 实际 = 期望 ] || { 报错; exit 1; }` 形式；`grep -c` 计行数，计次数用 `grep -o … | wc -l`；多文件 `grep -q` 任一命中即过——需要"每文件都命中"时拆成多条以 && 连接。**负向自测一律在 mktemp 副本上进行**（复制→篡改→跑检测器应报警→删副本），不得篡改 tracked 文件后靠还原命令回收。
- 提交纪律：信息以 `docs:`/`feat:`/`chore:`/`test:` 开头，以 `Co-Authored-By: Claude Code <noreply@anthropic.com>` 结尾（第二个 `-m`）；`git add` 用显式路径。
- superpowers 插件目录（V1 用，执行时取最高版本）：`ls -d "$HOME/.claude/plugins/cache/claude-plugins-official/superpowers/"*/`（本机即 `C:/Users/jy238/.claude/plugins/cache/claude-plugins-official/superpowers/`）。
- 例外记录：本计划裁剪项——§17.5 异源加座冒烟为可选（Task 11 Step 6）；若不执行，须在计划文末"例外"节按四要素（规则/理由/风险/补偿）记录。

---

### Task 1: 骨架＋scaffold-sp/AGENTS.md＋CLAUDE.md

**Files:**
- Create: `scaffold-sp/AGENTS.md`、`scaffold-sp/CLAUDE.md`、`scaffold-sp/templates/.gitkeep`

**Interfaces:**
- Produces: 三块结构 AGENTS.md（后续任务 diff 与指针对账的对象）；`scaffold-sp/templates/` 目录。

- [x] **Step 1: 建骨架并提交**

```bash
mkdir -p scaffold-sp/templates && touch scaffold-sp/templates/.gitkeep
git add scaffold-sp && git commit -m "chore: scaffold-sp 目录骨架" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

- [x] **Step 2: 组装 AGENTS.md 三块**

第一块＝库根 `AGENTS.md` 全文逐字复制（`cat AGENTS.md > scaffold-sp/AGENTS.md` 起步，不得有任何增删改——含宪法头部版本行）。
第二块＝从 `scaffold/AGENTS.md` 复制：**范围＝`---` 分隔线（含）至 yaml 围栏闭合行 ``` （含）**；不含围栏后的"当前状态与现行文档见…"尾行。以锚点定位：从 `## 参数卡（12 字段）` 标题**上方最近的一行 `---`** 开始，到该节 yaml 围栏第二道 ``` 结束。
第三块＝设计稿 §5 代码块内"流程偏好声明"全文逐字复制（从 `## 流程偏好声明（superpowers 流程引擎适配）` 到代码块末行）。

- [x] **Step 3: 同源副本**

```bash
cp scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md && diff scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md && echo COPY_OK
```
期望输出 `COPY_OK`。

- [x] **Step 4: 三块结构断言**

```bash
n=$(grep -c '^## ' scaffold-sp/AGENTS.md); [ "$n" -ge 5 ] || { echo "FAIL: 二级标题数 $n"; exit 1; }
grep -q '^# 项目宪法（常驻）' scaffold-sp/AGENTS.md || { echo "FAIL: 宪法块缺失"; exit 1; }
grep -q '^## 参数卡（12 字段）' scaffold-sp/AGENTS.md || { echo "FAIL: 参数卡块缺失"; exit 1; }
grep -q '^## 流程偏好声明（superpowers 流程引擎适配）' scaffold-sp/AGENTS.md || { echo "FAIL: 声明块缺失"; exit 1; }
N=$(wc -l < AGENTS.md); head -n "$N" scaffold-sp/AGENTS.md | diff - AGENTS.md >/dev/null || { echo "FAIL: 宪法块前 $N 行与库根不一致"; exit 1; }
```
末条语义：scaffold-sp/AGENTS.md 前 N 行（N＝库根 AGENTS.md 行数）与库根逐字节相同。

- [x] **Step 5: 声明关键句断言（子串均不跨折行）**

```bash
grep -q '宪法元规则二与开工范式"入口状态机"节的状态判定机制一律以' scaffold-sp/AGENTS.md || { echo "FAIL: 替代执行句缺失"; exit 1; }
grep -q '唯一写入者＝主会话' scaffold-sp/AGENTS.md || { echo "FAIL: 单写者句缺失"; exit 1; }
grep -q '由收尾任务追加于计划文件末尾' scaffold-sp/AGENTS.md || { echo "FAIL: 完成记录行限定句缺失"; exit 1; }
grep -q 'V1-V7' scaffold-sp/AGENTS.md || { echo "FAIL: 重验清单编号错误"; exit 1; }
grep -q '有插件会话开工时比对当前插件版本' scaffold-sp/AGENTS.md || { echo "FAIL: 版本比对触发句缺失"; exit 1; }
```

- [x] **Step 6: 提交**

```bash
git add scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md && git commit -m "feat: scaffold-sp AGENTS.md 三块结构（宪法+参数卡+流程偏好声明）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 2: 00-项目入口.md 指针版

**Files:**
- Create: `scaffold-sp/00-项目入口.md`

**Interfaces:**
- Produces: SP 模式入口模板（Task 9/10 冒烟对象；推导表读取对象；Task 11 复制到库根做 dogfooding 载体）。

- [x] **Step 1: 写入口文件**

内容＝设计稿 §8 代码块全文逐字复制（含"当前活动计划/现行文档/库版本钉子/最后写入时间／会话工具名／superpowers 版本"行、"## 下一步"节、尾部两行引语）。

- [x] **Step 2: 无状态字段断言**

```bash
grep -nE '状态：(AWAITING_REQUIREMENTS|PLANNING|IMPLEMENTING|DELIVERED|PAUSED)' scaffold-sp/00-项目入口.md && { echo "FAIL: 入口含状态字段"; exit 1; } || echo NO_STATE_OK
grep -q '由 流程契约.md 推导表从持久信号推导' scaffold-sp/00-项目入口.md || { echo "FAIL: 推导指引缺失"; exit 1; }
grep -q '唯一写入者＝主会话' scaffold-sp/00-项目入口.md || { echo "FAIL: 单写者注缺失"; exit 1; }
grep -q '^## 下一步' scaffold-sp/00-项目入口.md || { echo "FAIL: 下一步节缺失"; exit 1; }
```

- [x] **Step 3: 负向自测（副本上做）**

```bash
C=$(mktemp); cp scaffold-sp/00-项目入口.md "$C" && printf '状态：IMPLEMENTING\n' >> "$C"
grep -qE '状态：(AWAITING_REQUIREMENTS|PLANNING|IMPLEMENTING|DELIVERED|PAUSED)' "$C" && { echo "DETECTOR_OK（副本上报警如预期）"; rm -f "$C"; } || { echo "FAIL: 检测器对假样本不报警"; rm -f "$C"; exit 1; }
```

- [x] **Step 4: 提交**

```bash
git add scaffold-sp/00-项目入口.md && git commit -m "feat: scaffold-sp 入口指针索引版（无状态字段）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 3: 流程契约.md（核心条约全文）

**Files:**
- Create: `scaffold-sp/流程契约.md`

**Interfaces:**
- Consumes: 设计稿 §4/§5（解释段）/§9-§14/§16。
- Produces: SP 模式全部语义裁决的落文（Task 9/10 冒烟的断言对象）。

- [x] **Step 1: 写流程契约全文**

按以下结构落文。一~九节标题固定。**§N 替换清单（复制设计稿内容时逐点执行，替换后正文不得残留任何 §N）**：
- §4 座位表内"（§9 推导表：…）"→"（推导表，见本文件三节）"；"经 §5 声明替代执行"→"经流程偏好声明替代执行"；"内嵌（§6）"→"内嵌于计划模板"；"自备提示词（§12）"→"（自备提示词，见本文件六节）"；"（§13）"→"（见本文件七节）"；"（§14）"→"（见本文件八节）"；"（§2.2 扩展点）"→"（官方扩展点）"；座位表"四边界更新（§5/§8）"→"（四边界见流程偏好声明）"。
- §9 信号定义末条"见 §16"→"见本文件九节"。
- 各节"按设计稿 §10/§11/§12/§13/§14/§16 落文"是**给执行者的指示**，不得写入成品文件。

```markdown
# 流程契约（superpowers 流程引擎 × vibe-methods 标准层）

> 术语以 docs/00-术语表.md 为准。本文件是 SP 模式的语义条约：宪法管标准，技能管流程，
> 冲突时宪法优先。本文件不放宽任何宪法义务；对宪法条文的 SP 解释仅限第三节"替代执行条款"。
> 实例化自方法库 scaffold-sp/。

版本：与库 CHANGELOG 最新行同号（Task 7 落定后校正）。

## 一、定位与优先级

- 本项目以 superpowers 为流程引擎：宪法（AGENTS.md 第一块）管标准，技能管流程，冲突时宪法优先
  （依据 using-superpowers 的用户指令优先级规则）。
- superpowers bootstrap（SessionStart 注入）是 harness 流程指令，不是项目方法文件；宪法
  "本文件是唯一常驻方法文件"中的"方法文件"指项目侧方法论文档，参数卡与流程偏好声明与宪法
  同文件落盘，不构成第二常驻文件。
- 流程偏好声明（AGENTS.md 第三块）可加严宪法义务（如把契约级修复纳入开工比对），不可放宽；
  加严走用户指令优先级，不构成宪法改动。

## 二、座位分配表

（复制设计稿 §4 座位分配表全部行＋表尾判据句，按替换清单把 §N 括注改为本文件节名引用。）

## 三、替代执行条款与阶段推导表

（复制设计稿 §9 全部内容：替代执行条款、信号定义六条、判定规则两句、六行推导表、生命周期
封闭性自查段；按替换清单处理"见 §16"。）

## 四、自治语义与停机映射

（按设计稿 §10 落文：SDD 四类停机照旧；反射级停机类不可 ruling 消化；裁剪指南暂停条件五项
映射；ruling 记台账、Finish 步"Rulings I made"交用户复核；SDD 不可用走 executing-plans；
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

- [x] **Step 2: 结构断言**

```bash
for s in '^## 一、定位与优先级' '^## 二、座位分配表' '^## 三、替代执行条款与阶段推导表' '^## 四、自治语义与停机映射' '^## 五、裁剪与例外通道' '^## 六、审查与异源加座' '^## 七、交接' '^## 八、经验回流单一化' '^## 九、降级'; do grep -q "$s" scaffold-sp/流程契约.md || { echo "FAIL: 缺节 $s"; exit 1; }; done
[ "$(grep -c '^| ' scaffold-sp/流程契约.md)" -ge 16 ] || { echo "FAIL: 座位表行数不足"; exit 1; }
grep -q '自上而下取首个成立的行' scaffold-sp/流程契约.md || { echo "FAIL: 判定规则缺失"; exit 1; }
grep -q '你是独立审查者' scaffold-sp/流程契约.md || { echo "FAIL: 自备提示词缺失"; exit 1; }
grep -q 'git log＋交接卡为进度源' scaffold-sp/流程契约.md || { echo "FAIL: 降级进度源缺失"; exit 1; }
grep -q '^版本：' scaffold-sp/流程契约.md || { echo "FAIL: 版本行缺失"; exit 1; }
```

- [x] **Step 3: 章节号引用断言（全文 §N，脚注豁免）＋负向自测**

```bash
bad=$(grep -nE '§[0-9]' scaffold-sp/流程契约.md | grep -v '来源：' || true); [ -z "$bad" ] || { echo "FAIL: 正文章节号引用：$bad"; exit 1; }
C=$(mktemp); cp scaffold-sp/流程契约.md "$C" && printf '测试行：按 §3 执行\n' >> "$C"
grep -nE '§[0-9]' "$C" | grep -qv '来源：' && { echo "DETECTOR_OK"; rm -f "$C"; } || { echo "FAIL: 检测器不报警"; rm -f "$C"; exit 1; }
```

- [x] **Step 4: 提交**

```bash
git add scaffold-sp/流程契约.md && git commit -m "feat: 流程契约——座位分配/替代执行/推导表/自治映射/自备审查提示词" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 4: 兼容性契约.md

**Files:**
- Create: `scaffold-sp/兼容性契约.md`

**Interfaces:**
- Consumes: 设计稿 §15 全部（含勘误后基线行）。
- Produces: I1-I9＋基线行＋V1-V7＋断裂处置＋首验记录节（Task 10 写证据、Task 11 实填）。

- [x] **Step 1: 写兼容性契约全文**

结构：标题＋引语（"本文件列出桥接层依赖的全部 superpowers 接口面不变量；会话开工版本比对与升级重验的规则在此"）→ `版本：与库 CHANGELOG 最新行同号（Task 7 落定后校正）` →"依赖不变量清单"（复制设计稿 §15 的 I1-I9 四列表含"重验映射"列）→"基线行"（复制勘误后形态：`首验基线：superpowers 6.3.0（待实填：首验日期＋结论为通过或断裂于 I#）`）→"升级重验清单"（**把设计稿 §15 的 V1-V7 箭头流改排为七行 `- V1 …` 列表**，每步文字逐字）→"断裂处置"（复制勘误后形态，含"首验与重验的证据落档于本文件'首验记录'节"）→"诚实边界"（复制）→ 文末 `## 首验记录（V1-V7 证据）` 空节（Task 10 填）→ 来源脚注 `来源：scaffold-sp 设计稿 v1.2（库 superpowers/design/2026-10-14-scaffold-sp-桥接层设计稿.md）`。

- [x] **Step 2: 断言**

```bash
[ "$(grep -c '^| I[0-9]' scaffold-sp/兼容性契约.md)" -eq 9 ] || { echo "FAIL: 不变量行数≠9"; exit 1; }
[ "$(grep -cE '^- V[0-9] ' scaffold-sp/兼容性契约.md)" -eq 7 ] || { echo "FAIL: 重验步数≠7"; exit 1; }
grep '首验基线' scaffold-sp/兼容性契约.md | grep -q '待实填' || { echo "FAIL: 基线行非待实填形态"; exit 1; }
grep '首验基线' scaffold-sp/兼容性契约.md | grep -q '首验通过' && { echo "FAIL: 基线行预写结论"; exit 1; } || echo PENDING_OK
grep -q '^## 首验记录' scaffold-sp/兼容性契约.md || { echo "FAIL: 首验记录节缺失"; exit 1; }
grep -q '^版本：' scaffold-sp/兼容性契约.md || { echo "FAIL: 版本行缺失"; exit 1; }
grep -q '契约级修复' scaffold-sp/兼容性契约.md || { echo "FAIL: 断裂处置类型标缺失"; exit 1; }
```

- [x] **Step 3: 章节号断言（同 Task 3 Step 3 正则，脚注豁免）＋负向自测**

```bash
bad=$(grep -nE '§[0-9]' scaffold-sp/兼容性契约.md | grep -v '来源：' || true); [ -z "$bad" ] || { echo "FAIL: 正文章节号引用：$bad"; exit 1; }
C=$(mktemp); cp scaffold-sp/兼容性契约.md "$C" && printf '测试：见 §15\n' >> "$C"
grep -nE '§[0-9]' "$C" | grep -qv '来源：' && { echo "DETECTOR_OK"; rm -f "$C"; } || { echo "FAIL: 检测器不报警"; rm -f "$C"; exit 1; }
```
基线行"预写结论"检测的负向自测（完整命令）：

```bash
C=$(mktemp); sed 's/^首验基线：.*/首验基线：superpowers 6.3.0（2099-01-01 V1-V7 首验通过）/' scaffold-sp/兼容性契约.md > "$C"
grep '首验基线' "$C" | grep -q '首验通过' && { echo "DETECTOR_OK"; rm -f "$C"; } || { echo "FAIL: 检测器不报警"; rm -f "$C"; exit 1; }
```

- [x] **Step 4: 提交**

```bash
git add scaffold-sp/兼容性契约.md && git commit -m "feat: 兼容性契约——I1-I9 不变量、V1-V7 重验、待实填基线行、首验记录节" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 5: templates/ 计划模板＋设计稿检查单

**Files:**
- Create: `scaffold-sp/templates/计划模板.md`、`scaffold-sp/templates/设计稿检查单.md`、删除 `scaffold-sp/templates/.gitkeep`

**Interfaces:**
- Produces: SP 计划与设计稿的起草模板（Task 10/11 冒烟的使用对象）。

- [x] **Step 1: 写计划模板**

内容＝设计稿 §6 四反引号代码块内骨架全文逐字复制，**边界＝从 `# [特性名] 实施计划` 起至骨架末行"在 finish 边界于主工作区更新入口）"止（含该行及其缩进续行）**；保留全部 `[特性名]` 类模板占位符与 `Task N+1: 收尾固定步骤` 编号形态。

- [x] **Step 2: 写设计稿检查单**

首行指针 `> 先读 docs/10-开工/开工范式.md 再填本单。`；正文＝按设计稿 §7 的十二个必答节逐一落节标题（目标与非目标／名词表／数据流矩阵／状态机与所有权／持久化不变量／决策与失败分支／契约影响面／切片与恢复／约束与授权／待证假设／跑通证据计划／未验证项），每节标题下留一行填写位 `（按风险可省略，关键排除须留理由）`；文末档位门槛段＝设计稿 §7 末段逐字。

- [x] **Step 3: 断言＋负向自测**

```bash
grep -q 'REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development' scaffold-sp/templates/计划模板.md || { echo "FAIL: 承重行缺失"; exit 1; }
grep -q '^\*\*Spec:\*\* superpowers/design/' scaffold-sp/templates/计划模板.md || { echo "FAIL: Spec 指针缺失"; exit 1; }
for k in '【宪法反射，逐字】' '【路由命中】' '【档位与裁剪】' '【授权边界】' '【停机类】' '【登记纪律】' '立项检查（DoR 五问' '影响面与回滚（R2 落点）' '完成声明（本任务收尾填）' '环境四层' '收尾固定步骤（编号续接' '在 finish 边界于主工作区更新入口'; do grep -q "$k" scaffold-sp/templates/计划模板.md || { echo "FAIL: 缺 $k"; exit 1; }; done
grep -qE '\.md[0-9①-⑳]' scaffold-sp/templates/计划模板.md && { echo "FAIL: 章节号指针残留"; exit 1; } || echo NO_SECTION_REF
[ "$(grep -c '^## ' scaffold-sp/templates/设计稿检查单.md)" -ge 12 ] || { echo "FAIL: 检查单节数不足"; exit 1; }
C=$(mktemp); { cat scaffold-sp/templates/计划模板.md; printf '测试：见 防假通过.md②\n'; } > "$C"
grep -qE '\.md[0-9①-⑳]' "$C" && { echo "DETECTOR_OK"; rm -f "$C"; } || { echo "FAIL: 检测器不报警"; rm -f "$C"; exit 1; }
```

- [x] **Step 4: 提交**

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

- [x] **Step 1: 复制**

```bash
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do cp "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md"; done
```

- [x] **Step 2: diff 断言＋负向自测（副本上）**

```bash
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" >/dev/null || { echo "FAIL: $f 不同源"; exit 1; }; done && echo FIVE_CARDS_SYNC
[ "$(ls scaffold-sp/templates/*.md | wc -l)" -eq 7 ] || { echo "FAIL: 模板数≠7"; exit 1; }
C=$(mktemp); { cat scaffold-sp/templates/交接卡.md; printf 'x\n'; } > "$C"
diff scaffold/templates/交接卡.md "$C" >/dev/null && { echo "FAIL: 检测器对污染副本不报警"; rm -f "$C"; exit 1; } || { echo "DETECTOR_OK"; rm -f "$C"; }
```

- [x] **Step 3: 提交**

```bash
git add scaffold-sp/templates && git commit -m "feat: 五卡同源复制进 scaffold-sp（自包含模板集七件）" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 7: README 两种流程模式＋定位行改写＋CHANGELOG 记行

**Files:**
- Modify: `README.md`（第二节改造＋定位行改写）、`CHANGELOG.md`（追加一行）

**Interfaces:**
- Consumes: 设计稿 §16 第一条；Task 3/4 的契约版本行。
- Produces: 库级使用说明与版本记录；两契约版本行的版本号在此定稿。

- [x] **Step 1: 改写 README 定位行**

把 README"一、这是什么"节中"工具栈"一条整行替换为（可保留折行）：

```
- 工具栈：Claude Code、Pi Agent 与其他 CLI Agent 混用；标准层（宪法＋docs＋卡片）一切机制以
  可移植为先（AGENTS.md 文件约定、任务模板），不依赖任何一家专属的 hooks/skills；scaffold-sp/
  是显式声明的 superpowers 流程适配层，依赖面收敛于其兼容性契约的九条不变量。
```

- [x] **Step 2: 增"两种流程模式"节**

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

- [x] **Step 3: CHANGELOG 追加行＋类型标口径**

先读 `CHANGELOG.md` 表头列名，按既有列格式追加一行，字段：日期＝2026-10-14；版本＝现最高版本之次版本号提升，**沿用表内既有段式**（实测现为两段式 v1.0，则记 v1.1；若未来表内已是三段式则按三段式提升）；类型＝新增；变更＝"scaffold-sp 桥接层：流程契约/兼容性契约/计划模板/设计稿检查单/入口指针版/五卡同源复制"；防的具名风险＝"双方法体系管辖权未定义导致的状态双源与停车请示"；不加宪法级修复标（宪法未动）。类型词汇表自本行起增加"契约级修复"备选值（首条契约级修复行启用，口径见设计稿 §15/§19）。

- [x] **Step 4: 断言（含版本行一致性）**

```bash
grep -q '两种流程模式' README.md || { echo "FAIL: 新节缺失"; exit 1; }
grep -q '是显式声明的 superpowers 流程适配层' README.md || { echo "FAIL: 定位行未改写"; exit 1; }
grep -q 'scaffold-sp' CHANGELOG.md || { echo "FAIL: CHANGELOG 未记行"; exit 1; }
V=$(grep -oE 'v[0-9]+(\.[0-9]+)+' CHANGELOG.md | tail -1); [ -n "$V" ] || { echo "FAIL: 版本号未提取到"; exit 1; }
grep -q "^版本：.*$V" scaffold-sp/流程契约.md || { echo "FAIL: 流程契约版本行≠$V"; exit 1; }
grep -q "^版本：.*$V" scaffold-sp/兼容性契约.md || { echo "FAIL: 兼容性契约版本行≠$V"; exit 1; }
```
（若 Step 3 的版本号与 Task 3/4 占位的"与库 CHANGELOG 最新行同号"不一致，先改两契约版本行为 $V 再跑断言，并随本任务提交。）

- [x] **Step 5: 提交**

```bash
git add README.md CHANGELOG.md scaffold-sp/流程契约.md scaffold-sp/兼容性契约.md && git commit -m "docs: README 两种流程模式与定位行改写，CHANGELOG 记 scaffold-sp 版本行" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 8: 术语表补 12 条

**Files:**
- Modify: `docs/00-术语表.md`（表末追加 12 行）

**Interfaces:**
- Produces: 新术语正名（Task 9 自检的覆盖对象）。

- [x] **Step 1: 追加 12 行**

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

- [x] **Step 2: 断言**

```bash
for t in 流程契约 流程偏好声明 座位分配 活动计划 推导状态 兼容性重验 异源加座 计划模板 设计稿检查单 接口面不变量 同源纪律 首验基线; do grep -q "^| $t |" docs/00-术语表.md || { echo "FAIL: 术语缺 $t"; exit 1; }; done && echo TERMS_OK
```

- [x] **Step 3: 提交**

```bash
git add docs/00-术语表.md && git commit -m "docs: 术语表补 scaffold-sp 12 条" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 9: 全库自检（断言电池，内联自足）

**Files:**
- 无新增文件（发现问题回对应任务修复后重跑）

**Interfaces:**
- Consumes: Task 1-8 全部产物（本任务内联全部待重跑断言，简报自足，无需回读其他任务节）。

- [x] **Step 1: 指针对账**

```bash
grep -rhoE 'docs/[^\`|)（）　；""，。 ]*\.md' scaffold-sp/*.md scaffold-sp/templates/*.md | sort -u | while read -r p; do [ -f "$p" ] || { echo "FAIL: 悬空指针 $p"; exit 1; }; done && echo DOCS_PTR_OK
grep -rhoE 'templates/[^\`|)（）　；""，。 ]*\.md' scaffold-sp/*.md | sort -u | while read -r p; do [ -f "scaffold-sp/$p" ] || { echo "FAIL: 悬空指针 $p"; exit 1; }; done && echo TPL_PTR_OK
```

- [x] **Step 2: 断言电池（核心断言重放，带组标签定位）**

```bash
set -e
echo "[1/7] Task 1 三块结构"
n=$(grep -c '^## ' scaffold-sp/AGENTS.md); [ "$n" -ge 5 ]
diff scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md >/dev/null
N=$(wc -l < AGENTS.md); head -n "$N" scaffold-sp/AGENTS.md | diff - AGENTS.md >/dev/null
grep -q '^# 项目宪法（常驻）' scaffold-sp/AGENTS.md
grep -q '^## 参数卡（12 字段）' scaffold-sp/AGENTS.md
grep -q '^## 流程偏好声明（superpowers 流程引擎适配）' scaffold-sp/AGENTS.md
for k in '宪法元规则二与开工范式"入口状态机"节的状态判定机制一律以' '唯一写入者＝主会话' '由收尾任务追加于计划文件末尾' 'V1-V7' '有插件会话开工时比对当前插件版本'; do grep -q "$k" scaffold-sp/AGENTS.md; done
echo "[2/7] Task 2 入口"
if grep -qE '状态：(AWAITING_REQUIREMENTS|PLANNING|IMPLEMENTING|DELIVERED|PAUSED)' scaffold-sp/00-项目入口.md; then echo "FAIL: 入口含状态字段"; exit 1; fi
for k in '由 流程契约.md 推导表从持久信号推导' '唯一写入者＝主会话'; do grep -q "$k" scaffold-sp/00-项目入口.md; done
grep -q '^## 下一步' scaffold-sp/00-项目入口.md
echo "[3/7] Task 3 流程契约"
for s in '^## 一、定位与优先级' '^## 二、座位分配表' '^## 三、替代执行条款与阶段推导表' '^## 四、自治语义与停机映射' '^## 五、裁剪与例外通道' '^## 六、审查与异源加座' '^## 七、交接' '^## 八、经验回流单一化' '^## 九、降级'; do grep -q "$s" scaffold-sp/流程契约.md; done
[ "$(grep -c '^| ' scaffold-sp/流程契约.md)" -ge 16 ]
for k in '自上而下取首个成立的行' '你是独立审查者' 'git log＋交接卡为进度源'; do grep -q "$k" scaffold-sp/流程契约.md; done
grep -q '^版本：' scaffold-sp/流程契约.md
echo "[4/7] Task 4 兼容性契约"
[ "$(grep -c '^| I[0-9]' scaffold-sp/兼容性契约.md)" -eq 9 ]
[ "$(grep -cE '^- V[0-9] ' scaffold-sp/兼容性契约.md)" -eq 7 ]
grep '首验基线' scaffold-sp/兼容性契约.md | grep -q '待实填'
if grep '首验基线' scaffold-sp/兼容性契约.md | grep -q '首验通过'; then echo "FAIL: 基线行预写结论"; exit 1; fi
grep -q '^## 首验记录' scaffold-sp/兼容性契约.md
grep -q '^版本：' scaffold-sp/兼容性契约.md
grep -q '契约级修复' scaffold-sp/兼容性契约.md
echo "[5/7] 章节号（两契约＋模板）"
if [ -n "$(grep -nE '§[0-9]' scaffold-sp/流程契约.md scaffold-sp/兼容性契约.md | grep -v '来源：' || true)" ]; then echo "FAIL: 正文章节号引用"; exit 1; fi
if grep -qE '\.md[0-9①-⑳]' scaffold-sp/templates/计划模板.md; then echo "FAIL: 章节号指针残留"; exit 1; fi
echo "[6/7] Task 5/6 模板与五卡"
grep -q 'REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development' scaffold-sp/templates/计划模板.md
grep -q '^\*\*Spec:\*\* superpowers/design/' scaffold-sp/templates/计划模板.md
for k in '【宪法反射，逐字】' '【路由命中】' '【档位与裁剪】' '【授权边界】' '【停机类】' '【登记纪律】' '立项检查（DoR 五问' '影响面与回滚（R2 落点）' '完成声明（本任务收尾填）' '环境四层' '收尾固定步骤（编号续接' '在 finish 边界于主工作区更新入口'; do grep -q "$k" scaffold-sp/templates/计划模板.md; done
[ "$(grep -c '^## ' scaffold-sp/templates/设计稿检查单.md)" -ge 12 ]
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" >/dev/null; done
[ "$(ls scaffold-sp/templates/*.md | wc -l)" -eq 7 ]
echo "[7/7] Task 8 术语"
for t in 流程契约 流程偏好声明 座位分配 活动计划 推导状态 兼容性重验 异源加座 计划模板 设计稿检查单 接口面不变量 同源纪律 首验基线; do grep -q "^| $t |" docs/00-术语表.md; done
echo BATTERY_ALL_GREEN
```
（组标签定位失败组——中断时最后打印的 `[N/7]` 即失败组，回对应任务重跑该 Step 逐步缩小。**反向断言一律 `if grep …; then echo FAIL; exit 1; fi` 形态**：bash 对 `!` 反转的命令豁免 `set -e`，`! grep` 在违规存在时不会中断——这是 v2.1 修复的假绿灯缺陷，禁止回退到该写法。Task 7 的 README/CHANGELOG 断言依赖本任务执行时位于库/worktree 根，未纳入电池。）

- [x] **Step 3: 术语覆盖抽查**

`scaffold-sp/*.md` 与两模板中的关键黑话（活动计划/推导状态/座位分配/首验基线/接口面不变量/同源纪律/异源加座/首验记录）逐一能在 `docs/00-术语表.md` 正名列或本文件节名命中，结果记入任务报告。

- [x] **Step 4: 结论记录**

把电池通过/失败计数写入任务报告（报告文件路径由控制器派发时给出）；失败项回修对应任务后重跑至 `BATTERY_ALL_GREEN`。

---

### Task 10: 冒烟 A——实例化＋静态断言＋八场景推导核对＋V1-V4/V6/V7 文本核对

**Files:**
- Create: 临时目录内实例化项目（不进库）；Modify: `scaffold-sp/兼容性契约.md`（首验记录节追加 V 步证据）

**Interfaces:**
- Consumes: Task 1-9 产物（以 `$ROOT` 取）；superpowers 插件当前版技能文件。

- [x] **Step 1: 实例化（路径经文件传递，防跨步丢失）**

```bash
ROOT=$(git rev-parse --show-toplevel)
T=$(mktemp -d)/sp-smoke && mkdir -p "$T" && cd "$T" && git init -q
cp -r "$ROOT/scaffold-sp/." . && cp -r "$ROOT/docs" .
git add -A && git commit -q -m "chore: 实例化冒烟基线"
[ -f AGENTS.md ] && [ -f 00-项目入口.md ] && [ -f 流程契约.md ] && [ -f 兼容性契约.md ] && [ "$(ls templates/*.md | wc -l)" -eq 7 ] && [ -d docs/10-开工 ] || { echo "FAIL: 落位不符"; exit 1; }
printf '%s\n' "$T" "$ROOT" > /tmp/sp-smoke-path.txt && echo "SMOKE_DIR_RECORDED: $T (root: $ROOT)"
```

- [x] **Step 2: 静态断言（§17.1）**

在冒烟项目内（`T=$(sed -n 1p /tmp/sp-smoke-path.txt) && cd "$T"`；库根一律取 `ROOT=$(sed -n 2p /tmp/sp-smoke-path.txt)`，下同）：宪法块前 N 行逐字节＝`$ROOT/AGENTS.md`（Task 1 Step 4 同法）；AGENTS.md 三块关键句（Task 1 Step 5 同款 grep，对象换 `$T/AGENTS.md`）；全部 `docs/…`、`templates/…` 指针可解析。

- [x] **Step 3: 推导场景文件级断言（八场景，§17.3）**

在冒烟项目内（`T=$(sed -n 1p /tmp/sp-smoke-path.txt) && cd "$T"`）构造场景目录（每场景一组入口/计划/卡片文件副本），按 流程契约.md 推导表逐场核对：①全新（AWAITING）②旧计划带完成记录行＋新未结设计稿（PLANNING——行序在 DELIVERED 之上）③入口列计划且无完成记录行（IMPLEMENTING，路由行＝计划路由清单并集）④bounded 任务卡在工（IMPLEMENTING，非计划通道路由行＝便携口径）⑤卡内四元组填毕且无其他在工信号（回落 AWAITING/DELIVERED）⑥计划带完成记录行（DELIVERED）⑦交接卡残留首行标暂停（PAUSED 置顶压过③）⑧清除暂停标记后（回落③）。核对一律只读文件、不调技能——本身就是无插件降级会话的模拟，同时核对宪法元规则二经 AGENTS.md 声明替代句在各场景可执行、不误报冲突。结论逐场记入任务报告。

- [x] **Step 4: V1-V4/V6/V7 文本核对（断言跨折行安全）**

```bash
T=$(sed -n 1p /tmp/sp-smoke-path.txt) && ROOT=$(sed -n 2p /tmp/sp-smoke-path.txt) && cd "$T"
SP=$(ls -d "$HOME"/.claude/plugins/cache/claude-plugins-official/superpowers/*/ | sort -V | tail -1)
for s in brainstorming writing-plans executing-plans subagent-driven-development test-driven-development systematic-debugging requesting-code-review receiving-code-review verification-before-completion using-git-worktrees finishing-a-development-branch; do [ -d "$SP/skills/$s" ] || { echo "FAIL: V1 技能缺 $s"; exit 1; }; done && echo V1_OK
grep -zqE 'implicitly[[:space:]]+include' "$SP/skills/writing-plans/SKILL.md" || { echo "FAIL: V2"; exit 1; }
grep -zqi 'user instructions' "$SP/skills/using-superpowers/SKILL.md" || { echo "FAIL: V3"; exit 1; }
grep -qi 'preferences for' "$SP/skills/brainstorming/SKILL.md" && grep -qi 'preferences for' "$SP/skills/writing-plans/SKILL.md" || { echo "FAIL: V4"; exit 1; }
grep -zqE 'attention[[:space:]]+lens' "$SP/skills/subagent-driven-development/SKILL.md" || { echo "FAIL: V6a"; exit 1; }
grep -q 'Task' "$SP/skills/subagent-driven-development/scripts/task-brief" || { echo "FAIL: V6b"; exit 1; }
grep -zqE 'report-file[[:space:]]+path[[:space:]]+and[[:space:]]+report[[:space:]]+contract' "$SP/skills/subagent-driven-development/SKILL.md" || grep -q 'Status:' "$SP/skills/subagent-driven-development/implementer-prompt.md" || { echo "FAIL: V7"; exit 1; }
echo V_TEXT_OK
```
（`grep -z` 把整个文件当一行匹配，`[[:space:]]+` 覆盖换行——插件原文 "implicitly⏎include"、"attention⏎  lens" 均为折行形态。）每条把命中行摘录（`grep -A1 -n` 取证）追加到 `$ROOT/scaffold-sp/兼容性契约.md` 的"## 首验记录（V1-V7 证据）"节下，注明 V 步与命中文件。

- [x] **Step 5: 冒烟目录处置（守卫式删除）**

```bash
cd "$(sed -n 2p /tmp/sp-smoke-path.txt)"
[ -s /tmp/sp-smoke-path.txt ] && P="$(sed -n 1p /tmp/sp-smoke-path.txt)" || P=""
[ -n "$P" ] && [ -d "$P" ] && rm -rf -- "$(dirname "$P")" && rm -f /tmp/sp-smoke-path.txt && echo SMOKE_CLEANED || echo "WARN: 冒烟路径缺失，按任务报告中的字面量路径手工清理"
```
（`dirname ""`＝"."，故必须先判非空；$P 同时要求目录存在。）

- [x] **Step 6: 提交首验记录**

```bash
git add scaffold-sp/兼容性契约.md && git commit -m "test: 兼容性契约首验记录节追加 V 文本核对证据" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

---

### Task 11: 冒烟 B——迷你全流程＋V5＋基线行实填＋收尾（主会话执行）

**Files:**
- Create: 临时项目（同 Task 10 Step 1 法，路径写 /tmp/sp-smoke2-path.txt）；库根 `00-项目入口.md`（从 `scaffold-sp/00-项目入口.md` 复制）；Modify: 库 `scaffold-sp/兼容性契约.md`（基线行实填）

**Interfaces:**
- Consumes: 全部前序产物；superpowers 技能（brainstorming/writing-plans/SDD）。

**执行角色**：本任务由**主会话（控制器）亲自执行，不派发子代理**——迷你流程需要人机交互放行，且入口指针的单写者是主会话本人；文件级断言部分（Step 4）可另派。

- [x] **Step 1: 迷你全流程（§17.2，demo 档位＋architectural 路径）**

在临时实例化项目内做一个小特性（建议：20 行内 CLI 小工具，一个纯函数＋测试）：**demo 档位、brainstorming 走 architectural 路径**——brainstorming 产出设计稿落 `superpowers/design/`，设计稿必答节按 `templates/设计稿检查单.md` 过一遍（bounded 会豁免检查单，故必须走 architectural）；按 `templates/计划模板.md` 写计划落 `superpowers/plans/`（两任务：功能＋编号收尾任务）；SDD 执行；finish。人工放行点由主会话在场操作（分节确认、执行方式选择、finish 菜单）。完成后核对并逐项记录：
- 入口无状态字段被写入；
- 计划含四反射＋路由清单＋编号收尾任务；
- 设计稿含检查单必答节（至少目标与非目标/状态机与所有权/验收样例）；
- 任务报告含四元组与环境四层；
- 若特性涉及 mock：台账有登记且随任务提交（无 mock 则记录 N/A）；
- finish 后计划末尾有完成记录行、主会话已在主工作区更新入口指针、推导状态＝DELIVERED；
- worktree 内宪法/参数卡/计划文件在场（git 提交纪律生效）。

- [x] **Step 2: V5——当前版技能生成计划兼容性**

上一步的 Plan 即 V5 样本：核对四承重节（Goal/Spec 指针/Global Constraints/Task N Files+Interfaces）与复选框语法在，且与 计划模板.md 兼容（模板必答项有着落或按档位裁剪记录于例外）。若计划纯由模板手写，则另跑一次"仅 brainstorming→writing-plans 原生生成"小计划对照（不套模板），确认原生格式仍含四承重节。证据同 Task 10 Step 4 法落 兼容性契约.md 首验记录节。

- [x] **Step 3: 基线行实填＋库根入口实例化**

V1-V7 全部通过后：
(a) 把库 `scaffold-sp/兼容性契约.md` 基线行改为 `首验基线：superpowers <实际版本>（YYYY-MM-DD V1-V7 首验通过；证据见本文件首验记录节）`；任一 V 步失败则按断裂处置记"断裂于 I#"并停机请示，不得实填"通过"。
(b) `cp scaffold-sp/00-项目入口.md 00-项目入口.md`——库根实例化入口（dogfooding 载体：本计划的"当前活动计划"指针由主会话指向本计划文件，finish 边界更新）。

- [x] **Step 4: 提交实填与入口**

```bash
git add scaffold-sp/兼容性契约.md 00-项目入口.md && git commit -m "test: 基线行实填（V1-V7 首验通过）与库根入口实例化" -m "Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

- [x] **Step 5: 临时项目清理（守卫式，同 Task 10 Step 5）**

按 `/tmp/sp-smoke2-path.txt` 守卫删除。

- [x] **Step 6: 异源加座走通一次（可选，§17.5）**

用流程契约六节的自备提示词，对迷你特性的 diff 跨 harness 独立跑一遍（异厂 CLI，只交目标/契约/diff），把结论（可合并/修后可合并/阻断＋反向三验记录）追加到兼容性契约首验记录节。不执行则在本计划文末"例外"节记录四要素。

- [x] **Step 7: 收尾固定步骤**

- [x] 全计划完成声明四元组汇总（主张/直接证据/覆盖范围/未验证项，写入任务报告）
- [x] mock 核对：`grep -rn "MOCK-PENDING:" scaffold-sp/ docs/00-术语表.md README.md 00-项目入口.md` 清零（冒烟临时项目除外）
- [x] 本计划若发生返工/脏数据/花错钱 → 问题登记卡已填并提交（复制 `scaffold/templates/问题登记卡.md` 至库根填写）
- [x] 在本计划文件末尾追加完成记录行（日期＋终审结论＋提交范围）并提交；库根 00-项目入口.md 指针由主会话在本步更新（本计划完成，指针清空或指向下一计划）

## 例外（偏离记录：规则/理由/风险/补偿）

- Task 11 Step 6 异源加座冒烟裁剪：规则＝§17.5 终审跨 harness 独立跑一遍（自备提示词）；理由＝本机当前无可供脚本化调用的异厂 CLI（设计稿 §19 明定跨 harness 调用由用户发起、不内置自动化），且冒烟对象（迷你特性 diff）已随临时项目按 Step 5 守卫清理；风险＝自备提示词与记录格式未实弹走通，首次真实使用或暴露格式问题；补偿＝提示词与反向三验规则已固化于 流程契约.md 六节，首次按条件启用（企业级/单向门）时照契约执行并回填经验。

完成记录：2026-10-14 终审通过（全分支审查 Ready to merge：零 Critical/零 Important，五条 minor 均收尾期或未来批次项；Task 1-11 全勾，BATTERY_ALL_GREEN，V1-V7 首验通过基线行已实填）；提交范围＝b2a3e7e 之后 worktree-scaffold-sp-build 分支 12＋3 提交（bdfe28f…3edbeda 及收尾三提交，见 git log）。
