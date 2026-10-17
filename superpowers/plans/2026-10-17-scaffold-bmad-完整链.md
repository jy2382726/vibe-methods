# scaffold-bmad 完整链批实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按 设计稿 v1.3 落地 scaffold-bmad 完整链批——需求侧主权翻转（BMad ceremony 链为流程基座）、I1 全件入约（33 件）、I10-I12＋V10-V12、软引用降级通用条款、决策卡喂入约定、启动集扩至 26 件、首验与冒烟、beacon 升级 checklist 交付。
**Architecture:** 纯文档工程＋验证工程：契约与治理文件九处改版（Task 1-5，契约文本已在设计稿定稿、计划逐字转写）、兼容契约首验对钉定 SHA 取证（Task 6）、库外临时项目冒烟断言三新六旧（Task 7）、README 升级小节与台账收尾（Task 8-9）。不改宪法块、不改 BMad 源码、推导表行零改动。
**Tech Stack:** Markdown＋git＋Git Bash；BMad v7 钉定 commit `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（基线行不变）；冒烟需 Node ≥20.12 与 uv＋Python ≥3.10；取证用 git clone（GitHub 可达）。
**Spec:** superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md（v1.3，两轮设计复核＋计划审查勘误后版本）
（计划从设计稿展开，执行者两份都读；规格与本文冲突时以规格为准，按 SDD ruling 记台账裁定；
反射级风险按下方【停机类】停机。）

**修订注记（v2，2026-10-17）：** v1 经库主指令三维度对抗审查（A 可执行性取证／B 规格契约一致／C 任务工程，42 条全核实处置）重造：执行机制四项（步骤块自含变量改固定字面路径／V1 工作目录／Task 7 实例化实命令＋技能激活操作协议＋证据转录规范／断言观察物锚定）；三处 ruling（见下）；逐字对齐（术语表 9 行、契约文本、toml 头注、单写者护栏句）；八任务补模板完成声明块；断言修正（walkthrough pf≥1、I1 计数尾锚、exit 门控）。

**执行位置：** 项目 `.worktrees/`（执行期由 using-git-worktrees 建）；除特别注明外命令在 worktree 根执行、库路径一律相对。**钉定取证与冒烟用固定字面路径**（Bash 工具不跨调用保留 shell 变量——步骤块一律自含）：取证克隆＝`/tmp/bmad-baseline-8f0d50e1`；冒烟项目＝`/tmp/bmad-smoke-v140`。**任务串行约束：Task 1-5 严格按序（Task 5 断言消费 Task 2-4 产物）；Task 6 依赖 Task 3；Task 7 依赖 Task 4/6；Task 8 依赖 Task 6/7。**

**切片映射与 ruling（承接设计稿 v1.3 勘误）：** 切片①＝Task 1-5；切片②＝Task 6；切片③＝Task 7；切片④＝Task 8-9。回滚单元＝切片（revert 该切片各任务提交，逆序执行）；跨切片回滚涉兼容契约同文件记录节时，手工摘除对应批次段后提交（Task 6/7 影响面已注明摘除对象）。Ruling①：CHANGELOG 归属＝新增行随 Task 5（切片①）、验证行随 Task 8（切片④）——设计稿 v1.3 勘误裁定。Ruling②：设计稿"扫描报告同批归档"落法＝30 件逐件原文全文摘录（Task 1 Step 2 入底稿）＋设计稿名单表承载结论；原始 Explore 报告为会话内证据不另档。Ruling③：Task 1 底稿落库内 `任务卡/`（库既有存位，v1.2.1 钉定）不属"库外临时产物"——授权边界附加约束的显式例外，Task 6 并档后删除。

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
  docs/30-验收/防假通过.md（完成声明与验收／Task 6-7 证据纪律）、
  docs/40-变更与恢复/变更与回滚.md（Task 2-5/8 既有文件改动的回滚单元口径）、
  docs/40-变更与恢复/写入者公约.md（AGENTS/CLAUDE 双文件镜像同步与入口写前重读）、
  docs/20-实施/AI应用规则.md（Task 7 冒烟涉及模型输出与工具调用）、
  docs/10-开工/裁剪指南.md（例外通道＝"需要例外"行命中）
- 【档位与裁剪】档位＝决策卡所写（内部工具）；本计划裁剪与例外：Task 7 冒烟若环境缺 Node/uv
  或 GitHub 不可达，按例外四要素（规则/理由/风险/补偿）记入任务卡例外节并将对应断言集标
  INCONCLUSIVE，不得假跑（同 v1 先例）
- 【授权边界·参数卡逐字】宪法块（AGENTS/CLAUDE 前块）改动须用户明示批准；不改 git 历史；无远程不推送。
  写入范围＝库根与 scaffold/、scaffold-sp/、scaffold-bmad/、docs/、superpowers/ 内文件＋根级卡片与入口；
  **00-项目入口.md 不在任务写入面**（Task 9 只报告待更新项，主会话在 finish 边界更新）。
- 【授权边界·附加约束】npx skills add／git clone／uv 均零成本本地操作，不装新全局工具链；
  库外临时产物（取证克隆 `/tmp/bmad-baseline-8f0d50e1`、冒烟项目 `/tmp/bmad-smoke-v140`）用后清理；
  例外（Ruling③）：Task 1 底稿临时落库内 `任务卡/`，Task 6 并档后删除。
- 【停机类】违反任一反射的动作不可由 ruling 消化：停机请示或先补齐反射要求（见 流程契约.md）
- 【登记纪律】mock台账与问题登记卡的登记随当次任务一并 git 提交；
  任一任务发生返工/脏数据/花错钱，收尾前先填 templates/问题登记卡.md（复制至项目根）

## 立项检查（DoR 五问，未过不开工）
1 验收样例存在吗？——在：设计稿"跑通证据计划"（冒烟断言三新六旧＋V1/V10-V12 首验）；失败场景＝同源断言与内容机检非零退出（Task 5）、首验/冒烟断言 FAIL 停机（Task 6/7）。
2 权威契约定了吗？——在：设计稿座位表变化五行＋推导表行零改动＋I1-I12 十二不变量＋注入面名单表（30 件逐件取证）。
3 外部依赖可用或有登记替身吗？——BMad 源码经 git 可达（钉定 SHA）；冒烟需 Node/uv，缺失走例外（不装新工具链）。
4 未决问题低于开工阈值吗？——五条待证假设均带验证/最迟验证点/失败替代（设计稿），无阻断级未决；计划期待核项（prd 误路可达性、CLI ref 支持、渲染内联）均带降级路径。
5 失败路径与非目标写清了吗？——在：设计稿"决策与失败分支"表九行（含方案一回缩退路）＋非目标五条（含"维持 v1 非目标"合并条）。

---

### Task 1: 注入面前置核对（V10 静态核对前移，切片①首步）

**Files:**
- Create: `任务卡/完整链-注入面核对底稿-临时.md`（计数输出＋30 件 customize.toml 逐件原文全文；Task 6 并档后删除）

**Interfaces:**
- Consumes: 设计稿"注入面逐件名单表"（30 件四档）
- Produces: 底稿（Task 6 首验记录节的并档源；Ruling② 承载"逐件原文摘录"承诺）

**影响面与回滚（R2 落点）：** 纯核对＋库内临时文件（Ruling③ 例外）；回滚＝删文件 revert 提交；跨切片回滚时随 Task 6 并档删除，无残留面。

**验证计划：** 首项＝对钉定 SHA 逐件机检档位（最高风险＝照错误名单产出 24 件 toml）；期望输出与名单表四档完全一致，任何偏差＝停机报告（不得静默改名单）。

- [x] **Step 1: 克隆钉定版本到固定路径**

```bash
test -d /tmp/bmad-baseline-8f0d50e1/.git || git clone --quiet https://github.com/bmad-code-org/BMAD-METHOD /tmp/bmad-baseline-8f0d50e1
git -C /tmp/bmad-baseline-8f0d50e1 checkout --quiet 8f0d50e1817fdd8fcf05a20c524218222d13cd8d
git -C /tmp/bmad-baseline-8f0d50e1 log --oneline -1   # 期望：8f0d50e1 开头
```

- [x] **Step 2: 逐件机检档位＋原文全文摘录入底稿**

```bash
D="任务卡/完整链-注入面核对底稿-临时.md"
echo "# 注入面前置核对底稿（V10 前移；SHA 8f0d50e1817fdd8fcf05a20c524218222d13cd8d；$(date +%F)；Task 6 并档后删除）" > "$D"
for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough; do
  f="/tmp/bmad-baseline-8f0d50e1/skills/$s/customize.toml"
  if [ ! -f "$f" ]; then echo "$s => NO-FILE" | tee -a "$D"; echo "===== $s customize.toml =====" >> "$D"; echo "(NO-FILE)" >> "$D"; continue; fi
  pf=$(grep -c 'persistent_facts' "$f"); st=$(grep -c 'activation_steps_prepend' "$f"); ag=$(grep -c '^\[agent\]' "$f")
  echo "$s => pf=$pf st=$st agent=$ag" | tee -a "$D"
  { echo "===== $s customize.toml ====="; cat "$f"; echo; } >> "$D"
done
```

期望（任何偏差＝停机报告）：
- 档①19 件（bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-review、bmad-qa-generate-e2e-tests）：`pf≥1 st=1 agent=0`（pf 计数含注释行，如 prd 实测 pf=4——判别特征在 st/agent）
- 档②1 件（bmad-walkthrough）：`pf≥1 st=0 agent=0`（实测 pf=2——注释行＋键行；旁证 `grep -c on_activation` ≥1）
- 档③6 件（bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-toolsmith）：`pf≥1 st=1 agent=1`（`grep -c '^\[agent\]'` 对 `[[agent.menu]]` 不误计）
- 无面 4 件：bmad＝`NO-FILE`；bmad-customize＝`NO-FILE`；bmad-eval＝`pf=0`；bmad-advanced-elicitation＝`pf=0`

- [x] **Step 3: 提交底稿**

核对全对：`git add "任务卡/完整链-注入面核对底稿-临时.md" && git commit -m "chore: 完整链批注入面前置核对底稿（V10 前移，含 30 件原文摘录）"`。任何偏差：停机报告库主，不改名单不继续。

**完成声明（本任务收尾填）：**
- 主张：Task 1 完成——对钉定 SHA 8f0d50e1817fdd8fcf05a20c524218222d13cd8d 的 30 件注入面逐件机检档位，与设计稿名单表四档完全一致（零偏差），底稿已提交。
- 直接证据：克隆 HEAD 实测 `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（`git log --oneline -1`＝`8f0d50e1 feat(code-review): add a no-code review that hands patch findings to a coding agent (#3078)`）；30 条计数行逐条对上名单表——档①19 件全为 st=1 agent=0 且 pf≥1（prd pf=4 与 brief 预告一致）、档②walkthrough pf=2 st=0 agent=0（旁证 on_activation=1）、档③6 件全为 st=1 agent=1、无面 4 件＝bmad/bmad-customize NO-FILE＋bmad-eval/bmad-advanced-elicitation pf=0；提交 22cc06a（单文件，2585 行）；自检：底稿 30 计数行＋30 全文节，逐节与克隆源 cmp 全等（30/30，仅行尾 LF 规范化与节尾空行差异）。
- 覆盖范围：名单表 30 件全覆盖（计数行＋原文全文）；底稿入库 `任务卡/完整链-注入面核对底稿-临时.md`。
- 未验证项：运行时注入行为（本任务仅静态核对，动态首验归 Task 6）；底稿 blob 行尾被库 `.gitattributes`（`* text=auto eol=lf`）规范化为 LF（克隆源为 CRLF，内容等价性已逐节验证）。
**环境四层：** 本地 PASS（Git Bash 机检＋git 提交）；真实依赖 PASS（git clone github.com/bmad-code-org/BMAD-METHOD 真实仓库到钉定路径）；UI N/A；生产发布 N/A

---

### Task 2: 流程契约-BMAD v1.4.0 改版

**Files:**
- Modify: `scaffold-bmad/流程契约-BMAD.md`（版本行 v1.3.2→v1.4.0；一/二/三/五/六节增量；已知限制引导语；来源行）

**Interfaces:**
- Consumes: 现行 v1.3.2 全文（改版基线）；设计稿状态机与所有权节＋软引用降级条款节全文
- Produces: v1.4.0 契约文本（Task 4 偏好声明引用其节名与锚点、Task 5 断言对象）

**影响面与回滚（R2 落点）：** 下游消费点＝scaffold-bmad/AGENTS.md 偏好声明（Task 4 同批）、README 三模式描述（Task 5）、实例化复制源；回滚＝revert 本任务提交（切片①回滚单元的组成提交之一，逆序 revert）。

**验证计划：** 首项＝改版后 grep 断言新要素齐位＋节序不变（降级条款并入五节不增节）。

- [x] **Step 1: 版本行、来源行、已知限制引导语**

第 7 行 `版本：v1.3.2`→`版本：v1.4.0`；三节标题行 `## 三、替代执行条款与推导表（含已知限制）` 保持，其下已知限制引导语 `已知限制（设计稿已知边界①②）：`→`已知限制（设计稿已知边界①②；v1.4.0 增③）：`；末行来源 `来源：scaffold-bmad 骑乘层设计稿 v1.3（…）`→`来源：scaffold-bmad 完整链设计稿 v1.3（库 superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md）`。

- [x] **Step 2: 五处增量（逐字落盘；定位锚以现行 v1.3.2 文本为准）**

①二节座位表——在"审查"行之前插入：
```
| 需求探索/立项仪式 | BMAD | ceremony 链 run folder（memlog 派生） | vibe 补强经 persistent_facts 注入（返工四源问句、可反驳需求口径）；Spec Law rule 5 与可反驳需求互认；触发＝决策卡初版后经 hub 或当值会话推荐入口，产物经 sources:/adopted companions 进 spec |
```
"项目级决策"行消费方式栏末尾追加（含单写者护栏句，逐字取设计稿数据流矩阵决策卡行）：
```
；喂入约定＝档位→prd stakes（demo/内部工具/企业级→hobby/internal/launch）、whole task→仪式首输入首行、单向门→该 run memlog 约束条目（写入主体＝仪式技能，类型词随技能枚举、内容落条为准；当值会话不直接调 memlog.py 写 ceremony workspace——单写者维持）；项目级新决策由当值会话回写决策卡，仪式技能不写 vibe 文件面
```
"知识规则"行：定位括注 `（每 build）`（现文键名带反引号 `` `persistent_facts file:` ``，替换对象仅括注），改为 `（每 ceremony/build/review/agent 激活）`。
座位表末行（"工作区隔离"行）之后插入（四栏逐字取设计稿）：
```
| 团队并发 | 预留（无座） | — | BMad 已有团队接口（_bmad/custom team/user 分层；review PR/merge-base 语义——扫描级，首验复核）但多人写入纪律未设计；触发器＝第二个真人加入，或单人多 worktree 并行成为实际负载，触发后立独立批设计 |
```
表判据行后加节内注记（逐字取设计稿）：`主副轨化注记：开工范式特性级工具为副轨——主轨＝BMad ceremony 链，副轨＝降级通道＋补强清单件。`

②三节已知限制——现行①末句追加：`（C 模式下踩中频率上升——ceremony/spine 皆在 {active_initiative} 下生活，"每 epic 一 spec"从严执行）`；末尾新增一条（**终态条目①②③**——设计稿"④"＝对现行①的加强动作，不另立新条）：
```
③探索期（决策卡初版后至 spec 落盘前）现场读 AWAITING_REQUIREMENTS，外部可能误读为闲置——活跃与否以 initiative 内 run folder 与交接卡为准（设计行为非 bug）；接手规则：AWAITING＋存在未结 run folder → 经 hub 续跑仪式链，不重开开工访谈。
```

③五节末尾追加（编号保留，逐字取设计稿草稿）：
```
- **软引用降级（通用）**：①任何技能运行中引用未安装的技能/模块时——禁止静默跳过或虚构调用（R3：fallback 必须留痕）；②向用户报告缺口（来源技能/所缺件/用途）；③出路三选一：已装等价路径（hub 兜底重路由——hub 只按已装件推荐）／经用户批准补装（R4 新依赖门，装后轻量核验留痕）／记问题登记卡（复发≥2 上会）；④同一条款覆盖三种形态：跨模块引用（Builder/GDS）、上游新增引用、契约断裂后的降级便携模式。渊源＝裁剪指南"工具或 Skill 入口失效时报告缺口，可用等价步骤替代，不能虚构调用成功"＋宪法 R3。
```

④六节首段后追加一句：`评审双轨分界：实施内嵌审查＝bmad-code-review（build step-04）；diff/PR/工件独立评审＝bmad-review——防团队用法分叉。`

⑤一节**末条 bullet 之后追加新 bullet**（落点钉死；引用为设计稿实存节名）：
```
- 完整链口径（v1.4.0）：流程基座＝BMad 仪式链全程（立项仪式→需求探索→架构→spec→切片→计划→实施→审查→验收→回顾），vibe 补强层＝宪法四反射＋知识路由＋项目级四卡＋降级通道（设计稿 v1.3"目标与非目标"节目标 1＋"决策与失败分支"表；改动面经 v1.3 勘误补记）。
```

- [x] **Step 3: 断言与提交**

```bash
f=scaffold-bmad/流程契约-BMAD.md
test "$(grep -c '^## ' "$f")" -eq 9 || { echo "节序异常"; exit 1; }
for k in '需求探索/立项仪式' '团队并发' '软引用降级（通用）' '评审双轨分界' '每 ceremony/build/review/agent 激活' '主副轨化注记' '喂入约定' '单写者维持' '完整链口径（v1.4.0）' '版本：v1.4.0' '已知边界①②；v1.4.0 增③'; do grep -q "$k" "$f" || { echo "MISSING: $k"; exit 1; }; done
git add "$f" && git commit -m "feat(契约): 流程契约-BMAD v1.4.0——完整链批五处增量（座位表/已知限制③/降级条款/双轨分界/完整链定位句）"
```

期望：零输出通过（节序 9；十一项 grep 全中）。

**完成声明（本任务收尾填）：**
- 主张：Task 2 完成——流程契约-BMAD.md v1.3.2→v1.4.0：三处行级改动（版本行/已知限制引导语/来源行）＋五处增量（一节完整链口径 bullet、二节座位表需求探索行＋决策卡喂入约定＋知识规则括注＋团队并发行＋主副轨化注记、三节已知限制①末句括注＋③新条目、五节软引用降级 bullet、六节评审双轨分界 bullet）全部按控制器五条 ruling 落位，断言块原文执行零输出通过，已提交。
- 直接证据：断言块原文执行零输出（`grep -c '^## '`＝9 无"节序异常"；十一项关键词 grep 全中无"MISSING"）→ 提交 92998f8（单文件，11 insertions/5 deletions，与 13 处编辑逐一对账）；字节级机检（brief 文本 grep -cF 对文件）：六段 fenced 文本＋三处 inline 文本全部 count=1（需求探索/立项仪式 191 字、喂入约定 204 字、团队并发 151 字、③探索期 159 字、软引用降级 274 字、完整链口径 149 字＋主副轨化注记/C 模式括注/评审双轨分界）；旧锚清零（`版本：v1.3.2`＝0、`（每 build）`＝0）；自检 git show HEAD 逐 hunk 与 brief 对读一致、无越界改动。
- 覆盖范围：scaffold-bmad/流程契约-BMAD.md 单文件（v1.4.0 全量改版）；一/二/三/五/六节增量＋版本行/引导语/来源行全数落盘；节序 9 不变（降级条款并入五节未增节）。
- 未验证项：下游消费点尚未更新——AGENTS.md 偏好声明引用（Task 4）、README 三模式描述（Task 5）；新条款语义与锚位合理性归控制器复核（本任务保证逐字落盘＋锚位按 ruling）。
**环境四层：** 本地 PASS（grep 断言零输出＋git 提交 92998f8）；真实依赖 N/A——纯文档改版；UI N/A；生产发布 N/A

---

### Task 3: 兼容性契约-BMAD v1.4.0 改版

**Files:**
- Modify: `scaffold-bmad/兼容性契约-BMAD.md`（版本行 v1.3.0→v1.4.0；I1 重写＋I10-I12＋V1 机检＋V10-V12＋render 薄壳裁定＋口径差核销行；首验/冒烟记录节由 Task 6/7 直接追加）

**Interfaces:**
- Consumes: 现行 v1.3.0 全文；设计稿持久化不变量节
- Produces: I1-I12 十二不变量＋V1-V12 重验清单（Task 4 偏好声明句、Task 5 断言、Task 6 首验执行对象）

**影响面与回滚（R2 落点）：** 下游＝scaffold 参数卡计数（Task 4）、README/术语表计数（Task 5）、实例开工比对句；回滚＝revert 本任务提交（切片①组成之一）。

**验证计划：** 首项＝I1 计数断言（尾锚防 I10-I12 误计）；V 步键齐位。

- [x] **Step 1: 版本行＋I1 重写**

`版本：v1.3.0`→`版本：v1.4.0`。I1 行改为：
```
| I1 | 三十三项存在（30 技能＋3 模块，源码树目录全名：bmad、bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-advanced-elicitation、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-review、bmad-qa-generate-e2e-tests、bmad-eval、bmad-customize、bmad-toolsmith、bmad-walkthrough；bmod-core-tools、bmod-method、bmod-toolsmith）＋各 SKILL.md description 触发语义；**机检以源码树全名为准**（口径差核销：setup absent 计数 19 vs 源码树缺席 21＋1 的差异根因随本批首验（切片②）核销，见 V1 附注，不构成版本比对依据） | 技能缺失或改名 | V1 |
```

- [x] **Step 2: I10-I12 与升级重验清单**

不变量表 I9 行后追加三行（取设计稿表；指针适配）：
```
| I10 | 宪法注入面：26 技能有 persistent_facts＋`file:` 支持（档①19 [workflow]＋档②1 钩子异名＋档③6 [agent]＝26，名单＝设计稿注入面逐件名单表＋V10 底档）；例外 4 件已声明（bmad hub／eval／customize／advanced-elicitation——经 AGENTS.md 单通道到达）。不重钉 I5 既有合并语义，只扩技能面清点 | 注入面缩水：新技能无注入面、字段改名、file: 失效 | V10 |
| I11 | 档案链派生语义：ceremony 产物 run folder 全 memlog 模式（append-only 时序→派生产物，memlog.py 单通道）＋稳定 ID（spec CAP-N、spine AD-n 不复用不重编号）。不重钉 I8 的 spec 单写者语义，只扩 run folder 档案面 | 手改派生产物成合法操作；ID 不稳致追溯断 | V11 |
| I12 | spec 吸收机制：`sources:`（全吸收清单，下游不读）／`companions:`（下游必读；adopted 只引用不改写，原技能拥有）——仪式产物→spec 合同接线面 | 吸收语义变化致仪式产物与 spec 脱钩（不引用→下游看不见；改复制→两份漂移） | V12 |
```
升级重验清单 V9 条目之后追加：
```
- V1 机检（命令原文，**于 BMad 源码树根执行**——安装位核对时对 .claude/skills/ 适配路径；期望零 MISSING/NO-DESC 输出）：
  for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough bmod-core-tools bmod-method bmod-toolsmith; do test -d "skills/$s" || echo "MISSING: $s"; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || echo "NO-DESC: $s"; done; echo V1-DONE
- V10 按设计稿注入面名单表逐件核对 customize.toml 档位（四档期望值同名单表；pf 计数含注释行判别看 st/agent；命令与完整原文底档＝本契约首验记录节 v1.4.0 批）；档③ [agent] 注入解析键（--key agent 为预期）一并核并记实际键名；
- V11 读 skills/bmad-prd 与 skills/bmad-product-brief 的 SKILL.md：memlog "All writes go through the shared script, never by hand"＋run folder 落位（prd-{slug}/prd-{slug}.md）原文摘录；另读 skills/bmad-spec Spec Law 第 6 条（"Capability IDs are stable and unique. Never reused, never renumbered."）补 CAP-N 钩（现行 V8 不含此条）；
- V12 读 skills/bmad-spec/SKILL.md Frontmatter conventions 节：companions MUST read／sources fully absorbed 且 Downstream does NOT read／adopted 只引用不改写三段原文摘录。
```

- [x] **Step 3: render 薄壳裁定句（落点钉死＝升级重验清单 V12 条目之后）＋断言提交**

```
render 薄壳裁定（v1.4.0）：bmad-walkthrough 与 bmad-qa-generate-e2e-tests 的 SKILL.md 为 render_skill.py 薄壳，单读不可审计——V 步核对对象改为渲染产物（冒烟各跑一次渲染核对，见冒烟记录节）；"SKILL.md 为薄壳"本身入冒烟断言（结构变厚即信号）。
```
```bash
f=scaffold-bmad/兼容性契约-BMAD.md
test "$(grep -c '^| I1 |' "$f")" -eq 1 || { echo "I1 计数异常"; exit 1; }
for k in 'bmad-toolsmith' '| I10 |' '| I11 |' '| I12 |' '- V10' '- V11' '- V12' 'render 薄壳裁定' '版本：v1.4.0' '口径差核销'; do grep -q "$k" "$f" || { echo "MISSING: $k"; exit 1; }; done
git add "$f" && git commit -m "feat(契约): 兼容性契约-BMAD v1.4.0——I1 全件 33 项＋I10-I12＋V1 机检＋V10-V12＋render 薄壳裁定"
```

期望：`I1 计数`通过（尾锚 `^| I1 |` 不误计 I10-I12）；十项 grep 全中。

**完成声明（本任务收尾填）：**
- 主张：Task 3 完成——兼容性契约-BMAD.md v1.3.0→v1.4.0：版本行＋I1 重写（33 项全名枚举＋口径差核销注）＋I10-I12 三行＋V1 机检 bullet（含两空格缩进 for 单行）＋V10-V12 三条＋render 薄壳裁定段，全部按计划 fenced 文本与控制器 ruling 落位；断言块经控制器裁定修正（循环 grep 加 `--` 选项终止符，键/文件/存在性语义不变、计划文本未动）后执行零输出通过，已提交。
- 直接证据：四段 diff 对计划 L197/L204-206/L210-214/L220 逐字节零差异（HEAD blob 复核 EQ-I1-HEAD/EQ-I10-12-HEAD/EQ-VBLOCK-HEAD/EQ-RENDER-HEAD）；`grep -c '^| I1 |'`＝1；修正后断言（I1 计数行原样＋`grep -q --` 同十键）零输出→提交 847c8ad（单文件，12 insertions/2 deletions，提交信息 grep -Fx 全行精确匹配＝给定文本、无尾注）；裁定链＝原块 `'- V10'` 键 GNU grep 选项解析 rc=2 与内容无关（合成复现＋十键 PRESENT＋原文执行 exit 1 三重证据，见 task-3-report.md）；hunk 全在 L5-L51，首验/冒烟记录节零改动。
- 覆盖范围：scaffold-bmad/兼容性契约-BMAD.md 单文件四处编辑（L5 版本行／L11 I1／L20-22 I10-I12／L43-47 V 块＋L49 render 段）；首验/冒烟记录节未动（Task 6/7 追加面完好）。
- 未验证项：断言块 `--` 修正系控制器裁定而非计划原文（依三重证据的 shell 参数解析缺陷）；Task 5 计划 L366 同缺陷 dash 键待控制器另修（本任务范围外）；Task 4/5 对 I1-I12／V1-V12 的下游计数消费。

**环境四层：** 本地 PASS（I1 计数断言原样通过＋裁定修正后十键 grep 全中零输出＋git 提交 847c8ad）；真实依赖 N/A——纯文档改版；UI N/A；生产发布 N/A

---

### Task 4: scaffold AGENTS/CLAUDE 偏好声明与参数卡改版＋启动集 24 件

**Files:**
- Modify: `scaffold-bmad/AGENTS.md`（块2 参数卡一行＋块3 偏好声明整块重写）、`scaffold-bmad/CLAUDE.md`（＝AGENTS.md 逐字节镜像重生成）
- Create: `scaffold-bmad/_bmad-custom-启动集/` 新增 24 件 toml

**Interfaces:**
- Consumes: Task 2/3 契约新文本（偏好声明引用其节名与锚点：二节主副轨化注记、五节、已知限制③、I10、V1-V12）
- Produces: v1.4.0 偏好声明（实例化块3 源）；24 件启动集（Task 5 件数断言对象；beacon 升级复制源）

**影响面与回滚（R2 落点）：** 宪法块（块1）零改动——只动块2 一行与块3；下游＝实例化模板源头；回滚＝revert 本任务提交（切片①组成之一）。

**验证计划：** 首项＝宪法块字节断言；AGENTS=CLAUDE 镜像断言；toml 件数＝26。

- [x] **Step 1: 参数卡计数行**

`scaffold-bmad/AGENTS.md` 块2 内：`桥接接口面以 兼容性契约-BMAD.md 九不变量（I1-I9）为准`→`桥接接口面以 兼容性契约-BMAD.md 十二不变量（I1-I12）为准`。

- [x] **Step 2: 块3 整块重写（标题不变，内容逐字）**

````markdown
## BMAD 流程偏好声明（BMad v7 流程引擎适配）
- 本项目以 BMad v7 为流程引擎：宪法管标准，技能管流程，冲突时宪法优先并报告（宪法经 AGENTS.md
  `bmad:context` 标记外常驻＋customize persistent_facts 双通道注入落实——启动集覆盖 26 技能，
  4 件例外经 AGENTS.md 单通道，名单见 兼容性契约-BMAD.md I10）。
- 完整流程归 BMad 仪式链（立项仪式→需求探索→架构→spec→切片→计划→实施→审查→验收→回顾）；
  vibe 补强层＝宪法四反射＋知识路由（docs/）＋项目级四卡＋降级通道；开工范式特性级工具为副轨
  （降级通道主件＋仪式补强清单，见 流程契约-BMAD.md 二节主副轨化注记）。
- 决策卡喂入约定：档位→prd stakes（demo/内部工具/企业级→hobby/internal/launch）；whole task→
  仪式首输入首行；单向门→该 run 的 memlog 约束条目（写入主体＝仪式技能，类型词随技能枚举、
  内容落条为准；当值会话不直接调 memlog.py 写 ceremony workspace——单写者维持）；项目级新决策
  由当值会话回写决策卡，仪式技能不写 vibe 文件面。
- 入口无状态字段：宪法元规则二与开工范式"入口状态机"节的状态判定机制一律以 流程契约-BMAD.md
  推导表替代执行；入口四边界＝spec 定稿／plan 转 ready-for-dev／mark done／交接卡创建；
  探索期（决策卡初版后至 spec 落盘前）推导状态＝AWAITING_REQUIREMENTS（已知限制③：
  接手规则＝经 hub 续跑仪式链，不重开开工访谈）。
- 特性级需求归 BMad spec 体系（spec-* 文件夹，memlog 派生）；vibe 语义契约五件套经 companion
  约定注入；非计划通道（spike/bounded/三行最小卡）走项目根任务卡，照便携口径。
- 计划期把宪法阶段路由命中的 docs/ 文件清单写入 plan frontmatter `context:` 字段；
  R2 触发的非局部修改钉 `route = "full"`。
- mark done 前置完成声明四元组核验（主张/证据/覆盖/未验证）＋环境四层；step-05 摘要按四元组口径。
- 软引用降级（通用）：任何技能引用未装件时禁静默跳过——报告缺口，出路三选一（已装等价路径经
  hub 重路由／经批准补装／记问题登记卡）；条款全文见 流程契约-BMAD.md 五节。
- 会话开工比对 BMad 版本（`bmad status`）与 兼容性契约-BMAD.md 基线行，不一致先跑 V1-V12 重验；
  无 BMad 会话按基线行版本执行知识层并在入口标记待重验。
- 方法层工件（卡片/契约/入口）保存后立即 git 提交（提交到当前分支）；代码与 BMad 工件的提交
  时机遵 plan Boundaries（两类规则各自适用、互不豁免）。
````

- [x] **Step 3: 生成 24 件启动集 toml**

档①/②形态（17＋1 件）：bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-review、bmad-qa-generate-e2e-tests、bmad-walkthrough——每件内容（头注含 v1 教训句，照抄 bmad-build.toml 先例形态）：
```toml
# 复制到 <项目根>/_bmad/custom/<本文件名>（team 层；sparse 覆盖，只写改动字段）
# 表头不可省——裸键解析不到＝注入静默失效（R3 形态，v1 教训）
[workflow]
persistent_facts = ["file:{project-root}/AGENTS.md"]
```
档③形态（6 件）：bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-toolsmith——每件内容同上但表头为 `[agent]`（头注第二行同）。
（文件名＝`<skill-全名>.toml`；现存 bmad-build.toml/bmad-build-auto.toml 不动；`--key agent` 解析键以 Task 6 首验核为准，若异则回写本批 toml 表头并记 ruling。）

- [x] **Step 4: 镜像重生成＋断言＋提交**

```bash
diff <(awk '/^## 参数卡/{exit} {print}' AGENTS.md) <(awk '/^## 参数卡/{exit} {print}' scaffold-bmad/AGENTS.md) || exit 1   # 宪法块字节一致（零输出）
cp scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md   # 镜像重生成（库内双留惯例，冒烟记录先例）
test "$(ls scaffold-bmad/_bmad-custom-启动集/ | wc -l)" -eq 26 || { echo "TOML 件数≠26"; exit 1; }
git add scaffold-bmad/ && git commit -m "feat(scaffold): 偏好声明完整链重写＋参数卡 I1-I12＋启动集 24 件（26 有面全配）"
```

**完成声明（本任务收尾填）：**
- 主张：Task 4 完成——AGENTS.md 块2 参数卡计数行 `九不变量（I1-I9）`→`十二不变量（I1-I12）`（单处）；块3 偏好声明整块重写为计划 fenced 26 行（标题行不变）；24 件启动集 toml 新建（档①/② 18 件 [workflow]＋档③ 6 件 [agent]，内容＝计划 Step 3 fenced 模板逐字，头注为 v2 新文含 v1 教训句，依裁定 1 不照抄 bmad-build.toml 旧头注）；CLAUDE.md 经 cp 重生成为 AGENTS.md 逐字节镜像；断言全过并提交。
- 直接证据：宪法块断言 `diff <(awk ...)` 零输出 exit 0（根 AGENTS.md vs scaffold AGENTS.md）；`cmp` 镜像 identical；`ls | wc -l`＝26；HEAD 自评（Python 字节级复核）：块3 与 brief fenced 块逐字节相等（先证 brief==plan 同源）、Step 1 行新文恰 1 处且旧文 0 处、24 件 toml 逐字节等于模板（18 [workflow]＋6 [agent]，每件恰 4 行）、现存 2 件与 HEAD~1 blob 逐字节不变、宪法块与 HEAD~1 逐字节相同、提交＝2 改（AGENTS/CLAUDE）＋24 增且无计划文件；提交 38ffca1（26 files，134+/12-，提交信息原样、无尾注）。
- 覆盖范围：scaffold-bmad/AGENTS.md（块2 一行＋块3 整块）、scaffold-bmad/CLAUDE.md（镜像重生成）、_bmad-custom-启动集/ 新 24 件；宪法块与现存 bmad-build.toml/bmad-build-auto.toml 零改动（断言与 blob 比对双证）。
- 未验证项：档③ `--key agent` 解析键待 Task 6 首验（若异回写表头并记 ruling——计划 Step 3 括注既定）；Task 5 全量断言（含 I1-I12 下游计数）未跑（下一任务范围）。

**环境四层：** 本地 PASS（宪法块 diff 零输出＋镜像 cmp identical＋toml 件数 26＋字节级自评全过＋git 提交 38ffca1）；真实依赖 N/A——纯文档/配置模板改版；UI N/A；生产发布 N/A

---

### Task 5: 库内治理批（README/根参数卡/决策卡/术语表/CHANGELOG 新增行）＋切片①全量断言

**Files:**
- Modify: `README.md`、根 `AGENTS.md` 参数卡一行＋根 `CLAUDE.md` 镜像、`决策卡.md`、`docs/00-术语表.md`、`CHANGELOG.md`（新增行；验证行归 Task 8——Ruling①）

**Interfaces:**
- Consumes: Task 2-4 契约与偏好声明新口径
- Produces: 库治理三模式口径同步完成态＋CHANGELOG 新增行（Task 8 验证行、Task 9 收尾依赖）

**影响面与回滚（R2 落点）：** 五文件既有内容小改/追加；README 维护段同源校验命令清单追加一行；回滚＝revert 本任务提交（切片①组成之一）。

**验证计划：** 首项＝三模式口径一致性（"十二不变量"仅 BMAD 语境、SP 语境仍"九条"）。

- [x] **Step 1: README 三处**

①工具栈/依赖面行：scaffold-bmad 句的 `九条不变量`→`十二不变量（I1-I12）`（**scaffold-sp 句不动**——SP 契约维持九条）；②三模式表 scaffold-bmad 行措辞升级为"BMad v7 完整仪式链为流程基座 × vibe 宪法标准层（完整链批 v1.4.0）"；③维护段同源校验命令清单末追加一行：`ls scaffold-bmad/_bmad-custom-启动集/ | wc -l   # 期望 26（启动集为复制件非映射件）`。

- [x] **Step 2: 根参数卡＋镜像**

根 `AGENTS.md` 参数卡 contracts_and_invariants 行末尾追加：`；scaffold-bmad 完整链批（v1.4.0）起桥接接口面＝兼容性契约-BMAD 十二不变量（I1-I12）＋启动集 26 件（新增引用，本行原无 I 面计数）`；根 `CLAUDE.md` 同步镜像（写前重读，写入者公约）。

- [x] **Step 3: 决策卡三处（先读全卡定位既有节）**

①已决事项追加翻案行：`2026-10-17 完整链批翻案：scaffold-bmad 接入厚度 v1 薄→完整链（方案二全件入约 33 件）——库主四需求定向（大型项目/完整流程/团队多人/清晰档案）；失败分支＝alpha 重验成本超阈值（连续两次重验超 2 人时）回缩流程承重件子集（方案一形态）。`②worktree 存档行追加勘误注（逐字取设计稿非目标节）：`勘误（2026-10-17）：占位编号 I10/V10 已被完整链批占用，worktree 不变量顺延 I13+/V13+；延后项②③合并批卡为已完成历史卡不改正文，解引用以本勘误注为准。`③待证假设节追加索引行（逐字）：`完整链批五假设（①宪法遵守度②headless 运行时③alpha 重验成本④上下文成本⑤absent 口径差）——全文与三要素见 superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md 待证假设节；最迟验证点：①④＝beacon 首特性交付、②＝切片③冒烟、③＝v7 tag 落地重钉重验、⑤＝切片②首验。`

- [x] **Step 4: 术语表（9 新行逐字转写设计稿名词表；出处列＝scaffold-bmad 完整链设计稿）**

```
| ceremony 链 | BMad 需求/立项仪式技能族：product-brief／prfaq／forge-idea／prd／ux／brainstorming／advanced-elicitation／party-mode，研究件 deep-recon 配套；产物＝run folder | — | scaffold-bmad 完整链设计稿 |
| run folder | 一次仪式运行的产物目录 {output_folder}/{active_initiative}/{type}-{slug}/（如 prd-{slug}/），内含派生文档＋.memlog.md | — | scaffold-bmad 完整链设计稿 |
| stakes | prd 的投入分级（hobby/internal/launch），与 vibe 档位三分（demo/内部工具/企业级）同构不同名 | — | scaffold-bmad 完整链设计稿 |
| spine | bmad-architecture 产出的架构脊：只钉"防独立构建单元漂移的不变量"（范式/边界依赖/状态变更/共享数据所有权）；决策条目 AD-n 稳定编号；支持 initiative→epic 层级与父 spine 只读继承 | — | scaffold-bmad 完整链设计稿 |
| adopted companion | 上游技能产物经 spec frontmatter companions: 相对路径引用收养；spec 不复制不改写，原技能拥有（对照 sources:＝全吸收仅审计，下游不读） | — | scaffold-bmad 完整链设计稿 |
| 软引用 | SKILL.md 正文以文字提及的其他技能——运行到某分支时"转给 X"的路由句，非硬依赖 | — | scaffold-bmad 完整链设计稿 |
| 跨模块软引用 | 指向主仓外件（插件市场模块）的软引用，装全主仓后仍悬空的那类 | — | scaffold-bmad 完整链设计稿 |
| 喂入约定 | 决策卡字段→仪式输入的映射纪律＋回填规则（本设计新增） | — | scaffold-bmad 完整链设计稿 |
| 探索期 | 决策卡初版落盘后至 spec 落盘前的阶段；推导状态维持 AWAITING_REQUIREMENTS（见状态机节） | — | scaffold-bmad 完整链设计稿 |
```
存量修订两行：`兼容性契约-BMAD` 行 `九条接口不变量（I1-I9）＋基线行＋V1-V9 重验`→`十二项接口不变量（I1-I12）＋基线行＋V1-V12 重验`；`启动集` 行末尾追加`（完整链批 v1.4.0 起覆盖 26 技能：档①/② [workflow]＋档③ [agent] 形态）`。

- [x] **Step 5: CHANGELOG 新增行（Ruling①：验证行归 Task 8）**

表首追加：
```
| 2026-10-17 | v1.4.0 | 新增 | scaffold-bmad 完整链批：需求侧主权翻转（BMad ceremony 链为流程基座，vibe 退为标准补强层＋项目级四卡＋降级通道）；I1 全件入约（33 件，方案二）；I10-I12＋V10-V12；软引用降级通用条款；决策卡喂入约定；启动集 26 件（新增 24） | 骑乘层需求探索路由缺失（LEDGER 复发#1） |
```

- [x] **Step 6: 切片①全量断言＋提交**

```bash
diff <(awk '/^## 参数卡/{exit} {print}' AGENTS.md) <(awk '/^## 参数卡/{exit} {print}' scaffold-bmad/AGENTS.md) || exit 1
diff scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md || exit 1
for pair in "scaffold" "scaffold-sp" "scaffold-bmad"; do for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff -q "$pair/templates/$f.md" "scaffold/templates/$f.md" >/dev/null || { echo "DRIFT: $pair/$f"; exit 1; }; done; done   # 五卡三处
test "$(ls scaffold-bmad/_bmad-custom-启动集/ | wc -l)" -eq 26 || exit 1
for k in "需求探索/立项仪式" "软引用降级（通用）" "评审双轨分界" "主副轨化注记" "每 ceremony/build/review/agent 激活" "完整链口径（v1.4.0）"; do grep -q "$k" scaffold-bmad/流程契约-BMAD.md || { echo "MISSING: 契约 $k"; exit 1; }; done
for k in "| I10 |" "| I11 |" "| I12 |" "- V10" "- V11" "- V12" "render 薄壳裁定" "口径差核销"; do grep -q "$k" scaffold-bmad/兼容性契约-BMAD.md || { echo "MISSING: 兼容 $k"; exit 1; }; done
for k in "V1-V12" "十二不变量" "单写者维持" "已知限制③"; do grep -q "$k" scaffold-bmad/AGENTS.md || { echo "MISSING: AGENTS $k"; exit 1; }; done
grep -q "十二不变量" AGENTS.md || { echo "MISSING: 根参数卡"; exit 1; }
grep -q "完整链批翻案" 决策卡.md && grep -q "I13+/V13+" 决策卡.md || { echo "MISSING: 决策卡"; exit 1; }
grep -q "| 2026-10-17 | v1.4.0 | 新增 |" CHANGELOG.md || { echo "MISSING: CHANGELOG 新增行"; exit 1; }
git add README.md AGENTS.md CLAUDE.md 决策卡.md docs/00-术语表.md CHANGELOG.md && git commit -m "feat(治理): 完整链批库内同步——README/根参数卡/决策卡翻案与勘误/术语表 9 新 2 修/CHANGELOG 新增行"
```

期望：全部断言零输出通过（任何 exit 1＝停机修复后重跑）。

**完成声明（本任务收尾填）：** 主张＝Task 5 库内治理批（README 三处/根参数卡＋CLAUDE 镜像/决策卡三处/术语表 9 新 2 修/CHANGELOG 新增行）按 brief 逐字落盘，切片①全量断言全绿，单提交 8b2f4fd；直接证据＝Step 6 断言块（兼容键循环按裁定 `--` 形式）整体 rc=0 零输出，brief 内嵌文本对落盘文件 grep -F 字节级全命中（术语表 9 行与 CHANGELOG 行为整行 -x 命中），git show HEAD 六文件 20 insertions/7 deletions 与 brief 改动面一致，scaffold-sp 句"九条不变量"未动（README:10 仍原文），AGENTS/CLAUDE 镜像行 diff 为空；覆盖范围＝切片①（Task 1-5）库内治理面，断言覆盖宪法块 diff/AGENTS=CLAUDE 镜像/五卡三处/启动集计数 26/流程契约六键/兼容契约八键（含 I10-I12、V10-V12）/scaffold AGENTS 四键/根参数卡/决策卡两键/CHANGELOG 行；未验证项＝五待证假设（①宪法遵守度④上下文成本→beacon 首特性；②headless→切片③冒烟；③alpha 重验成本→v7 tag 重钉；⑤absent 口径差→切片②首验）、V10-V12 逐项人核与 V1 机检实跑（Task 6）、冒烟（Task 7）、CHANGELOG 验证行（Task 8）
**环境四层：** 本地 PASS / 真实依赖 N/A（纯文档库内变更，无外部依赖）/ UI N/A / 生产发布 N/A

---

### Task 6: 首验批（V1 机检＋V10-V12＋V2-V9 沿用＋口径差核读＋证据落档）

**Files:**
- Modify: `scaffold-bmad/兼容性契约-BMAD.md`（首验记录节追加 v1.4.0 批）
- Delete: `任务卡/完整链-注入面核对底稿-临时.md`（并档后；`git add 任务卡/` 捕获删除）

**Interfaces:**
- Consumes: Task 1 底稿＋钉定克隆（固定路径 `/tmp/bmad-baseline-8f0d50e1`）；Task 3 的 V 步定义
- Produces: 首验全绿记录（Task 7 冒烟前置、Task 8 验证行内容来源）；假设⑤核销证据；假设③首次人时记录

**影响面与回滚（R2 落点）：** 兼容契约只增不改；回滚＝revert 本任务提交；**跨切片回滚提示**：若回滚切片①而保留本任务，需手工摘除首验记录节 v1.4.0 批（同文件后段证据）。

**验证计划：** 首项＝V1 机检零 MISSING（exit 门控）；每 V 步命中行原文摘录落档（防假通过）。

- [x] **Step 1: V1 机检（自含：确保克隆在位后于源码树根执行）**

```bash
test -d /tmp/bmad-baseline-8f0d50e1/.git || git clone --quiet https://github.com/bmad-code-org/BMAD-METHOD /tmp/bmad-baseline-8f0d50e1
git -C /tmp/bmad-baseline-8f0d50e1 checkout --quiet 8f0d50e1817fdd8fcf05a20c524218222d13cd8d
cd /tmp/bmad-baseline-8f0d50e1 && for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough bmod-core-tools bmod-method bmod-toolsmith; do test -d "skills/$s" || { echo "MISSING: $s"; FAIL=1; }; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || { echo "NO-DESC: $s"; FAIL=1; }; done; [ -z "$FAIL" ] && echo V1-DONE-ALL-GREEN || exit 1
```

- [x] **Step 2: V10-V12 逐项核（于 `/tmp/bmad-baseline-8f0d50e1`）**

V10＝复核 Task 1 底稿计数行与名单表一致（已在 Task 1 完成，本步补档③解析键）：`cd /tmp/bmad-baseline-8f0d50e1 && grep -n "key" skills/bmad/scripts/resolve_customization.py | head -5`——记录 [agent] 实际解析键名；若非 `agent`，回写 Task 4 toml 表头并记 ruling。V11＝摘录 prd/product-brief 的 "All writes go through the shared script, never by hand"＋prd run folder 落位句＋bmad-spec Spec Law 第 6 条 CAP-N 句。V12＝摘录 bmad-spec Frontmatter conventions 三段原文。

- [x] **Step 3: V2-V9 沿用行＋口径差核读（假设⑤）＋人时记录（假设③）＋落档＋清理＋提交**

首验记录节追加：①V2-V9 沿用行：`V2-V9（2026-10-17 完整链批）：基线未动（SHA 8f0d50e1），2026-10-16 首验记录仍有效，沿用；本批未改动其所钉接口面。`②V1/V10/V11/V12 摘录＋Task 1 底稿全文并档；③口径差核读（假设⑤）：读 `skills/bmad/references/setup.md`（及其中缺席计数相关逻辑），摘录 absent_skills 计数的构成规则，落根因行（若计数排除某类件即解 19 vs 22 差；若为实缺件——停机，按设计稿假设⑤失败替代回 I1 重推）；④人时记录（假设③首次样本）：记录本任务起止时刻与触及文件数一行。清理：`rm -rf /tmp/bmad-baseline-8f0d50e1`。提交：`git add scaffold-bmad/兼容性契约-BMAD.md 任务卡/ && git commit -m "verify(契约): V1 机检全绿＋V10-V12 首验落档＋V2-V9 沿用＋口径差核读（完整链批）"`。

**完成声明（本任务收尾填）：**
- 主张：Task 6 首验批完成——V1 机检 33 项全绿（exit 门控）；V10 档③解析键实测＝`agent`（与预期一致，Task 4 toml 表头无需回写）；V11／V12 原文摘录落档；V2-V9 沿用行落档；Task 1 底稿全文并档（与提交 blob 逐字节全等）后原文件删除；absent 口径差按计数域差异路径核销（假设⑤，非实缺件，不停机）；首条人时样本（假设③）；单提交 b7ee826。
- 直接证据：Step 1 输出 `V1-DONE-ALL-GREEN` exit 0（33 项零 MISSING／零 NO-DESC）；解析键六件实测 `--key agent`（bmad-agent-pm/analyst/architect/ux-designer/dev 各 SKILL.md:23＋bmad-toolsmith SKILL.md:17 `--key agent --key workflow`）；口径差证据＝setup.py 1129／1130／1165 行（计数域＝已装模块成员表）＋bmod.toml 实测构成 7＋12＝19；并档核验＝python 逐字节比对 SEGMENT_EQUALS_BLOB=True（123331 字节）＋行数对账 106＋14＋2585＋3＝2708 零差＋HEAD 段对 HEAD~1 blob 全等；`git show --stat HEAD` 两路径（契约 +2602／底稿 −2585）；克隆已 `rm -rf /tmp/bmad-baseline-8f0d50e1`。
- 覆盖范围：V1（33 项机检）＋V10（档③解析键补核；30 件档位/pf 计数复核随底稿并档）＋V11（prd 14／24 行、product-brief 84 行、spec 115 行）＋V12（spec 155／156／97 行）＋V2-V9 沿用行＋口径差根因行＋人时行；追加位置＝首验记录节末尾（`## 冒烟记录` 之前），契约既有内容零改动（只增）。
- 未验证项：注入运行时行为（静态首验口径，动态归 Task 7 冒烟）；render 薄壳渲染产物核对（walkthrough／qa-e2e，归 Task 7）；假设② tag 落地替换（随 v7 release 重钉）。
**环境四层：** 本地 PASS（Git Bash 机检＋python 拼装＋git 提交）；真实依赖 PASS（对 github.com/bmad-code-org/BMAD-METHOD 真实克隆 @ 钉定 SHA 8f0d50e1 的真实 BMad 源码取证）；UI N/A；生产发布 N/A

---

### Task 7: 冒烟批（临时项目钉 SHA 安装＋断言三新六旧＋render 薄壳核对）

**Files:**
- 无库内常驻文件；产物＝`scaffold-bmad/兼容性契约-BMAD.md` 冒烟记录节追加（证据内联）；临时项目 `/tmp/bmad-smoke-v140` 用后清理

**Interfaces:**
- Consumes: Task 4 启动集（复制源）、Task 6 首验绿、库 `scaffold-bmad/` 全套＋`docs/`
- Produces: 冒烟全 PASS 记录（Task 8 验证行来源；假设①②运行时证据）

**影响面与回滚（R2 落点）：** 库外固定路径全程，清理后零残留；**跨切片回滚提示**：回滚切片①而保留本任务时手工摘除冒烟记录节本批段。

**验证计划：** 首项＝安装件数断言（33 项）；断言三新六旧＋render 薄壳逐项观察（观察物均点名）。

**技能激活操作协议（本任务 Steps 2-4 共用）：** (a) **渲染级断言（B、render 薄壳）**＝直调 render 层，不走会话——先 `cd /tmp/bmad-smoke-v140 && uv run _bmad/scripts/render_skill.py --help` 核实际 CLI 形态（v1 冒烟记录节 render 实录为先例），随后按其参数渲染目标技能，断言 stdout 单行 `read and follow …workflow.md`、再 grep 渲染产物；(b) **ceremony 真跑（A、C）**＝另起 headless 会话于 `/tmp/bmad-smoke-v140`：`claude -p "$(cat 输入文件)" --output-format json > transcripts/<断言名>.json`（print 模式＝SKILL.md 的 headless 判定成立；输入文件与逐问预答先落 `/tmp/bmad-smoke-v140/输入-<断言名>.md`；`claude -p` 旗标以 `claude --help` 实测为准，形态差异记偏差行）；(c) **证据三段式**＝每断言落"命令原文／关键输出摘录／来源文件路径"三段，进冒烟记录节。

- [x] **Step 1: 建临时项目＋实例化＋钉 SHA 全装**

```bash
LIB="$(git rev-parse --show-toplevel)"
SMOKE=/tmp/bmad-smoke-v140
rm -rf "$SMOKE" && mkdir -p "$SMOKE" && cd "$SMOKE" && git init -q
cp "$LIB/scaffold-bmad/AGENTS.md" "$LIB/scaffold-bmad/CLAUDE.md" "$LIB/scaffold-bmad/00-项目入口.md" "$LIB/scaffold-bmad/流程契约-BMAD.md" "$LIB/scaffold-bmad/兼容性契约-BMAD.md" .
cp -r "$LIB/scaffold-bmad/templates" templates
cp -r "$LIB/docs" docs
```
安装（钉定 SHA）：先核 CLI ref 支持（`npx -y skills add --help`）——支持则对 `bmad-code-org/BMAD-METHOD` 用 ref 旗标；不支持则 `git clone` 钉定 SHA 至 `/tmp/bmad-baseline-8f0d50e1`（命令同 Task 6 Step 1）后 `npx -y skills add /tmp/bmad-baseline-8f0d50e1 --skill bmad --skill bmad-build …`（33 项全名清单＝兼容契约 I1 行；逐件旗标或批量，形态以 --help 为准并记偏差行）；随后 `bmad setup`（uv run；缺 uv 走例外条款，断言集标 INCONCLUSIVE）。断言：`ls .claude/skills/ | sort` ⊇ 33 项清单（symlink 形态按安装器实际记录偏差）。

- [x] **Step 2: 启动集注入＋断言 B（注入有效性）＋render 薄壳核对**

```bash
LIB="$(git rev-parse --show-toplevel)"   # 于库 worktree 根执行本块（执行位置约定）——冒烟项目自身已 git init，cd 后解析会错指，故先解析后复制
mkdir -p /tmp/bmad-smoke-v140/_bmad/custom
cp "$LIB"/scaffold-bmad/_bmad-custom-启动集/*.toml /tmp/bmad-smoke-v140/_bmad/custom/
```
断言 B（协议 a）：渲染 bmad-product-brief 与一件档③技能（bmad-agent-pm）→ grep 渲染产物 Persistent Facts 节**实列 `file:{project-root}/AGENTS.md`**（`grep -rn "file:.*AGENTS.md" _bmad/render/ | head`）；同时记录渲染产物是"实列引用"还是"内联内容"（设计稿"计划期核一次"落点）。render 薄壳核对：渲染 bmad-walkthrough 与 bmad-qa-generate-e2e-tests 各一次（协议 a）＋记录两件 SKILL.md 行数与节形态作结构基线（`wc -l .claude/skills/bmad-walkthrough/SKILL.md .claude/skills/bmad-qa-generate-e2e-tests/SKILL.md`——"变厚即信号"的对照值）。

- [x] **Step 3: 断言 A（喂入与档案链，协议 b）**

预置决策卡 fixture（档位=内部工具、whole task 一句、单向门一条如"存储形态选型为单向门"）至 `输入-断言A.md` → headless 会话激活 bmad-prd（预供输入）→ 依次断言：①`prd-*/prd-*.md` 内 `grep -in stake` 可见 internal；②该 run `.memlog.md` 含单向门**内容**条目（`grep -l "单向门\|存储形态" prd-*/.memlog.md`；类型词不作硬断言）；③bmad-spec 蒸馏后 spec frontmatter `sources:`/`companions:` 实引仪式产物路径；④bmad-ticket 切片条目引 `CAP-`；⑤走一条 bmad-build oneshot 至 plan status=built（操作形态照兼容契约 v1 冒烟记录节实录）。

- [x] **Step 4: 断言 C（降级实测，协议 b）＋六旧回归**

断言 C：headless 会话对 bmad-prd 受控输入"我想构建一个自定义 agent 技能"（`输入-断言C.md`）。**观察物锚**：转录须含缺口三要素（来源技能 prd／所缺件 bmad-workflow-builder／用途）＋三出路之一被明确选择；**不可达判据**＝转录全文 `grep -c "workflow-builder"`＝0 且 prd 全程完成→降级 DRILL（会话级演练条款四步，演练记录标注 DRILL 留痕）。六旧回归：v1 六断言原样重跑（宪法块 diff 绿／plan `context:` 含路由 docs／step-05 四元组／推导表走查 built⇒IMPLEMENTING／mark-done 门顺序／full Boundaries——观察物照 v1 冒烟记录节）。

- [x] **Step 5: 证据落档＋清理＋提交**

冒烟记录节追加"完整链批冒烟（2026-10-17）"：环境行（Node/uv 版本＋安装源＝钉定 SHA＋方式与偏差行）＋断言三新六旧＋render 薄壳基线各三段式证据＋偏差与例外逐条留痕。清理：`rm -rf /tmp/bmad-smoke-v140 /tmp/bmad-baseline-8f0d50e1`（两个固定字面路径，不依赖变量）。提交：`git add scaffold-bmad/兼容性契约-BMAD.md && git commit -m "verify(冒烟): 完整链批断言三新六旧＋render 薄壳核对全 PASS（证据内联）"`。

**完成声明（本任务收尾填）：** 主张＝Task 7 冒烟批五步全部完成，断言三新（A①-⑤／B／C）＋六旧回归＋render 薄壳核对全 PASS，证据三段式内联兼容契约冒烟记录节（完整链批冒烟（2026-10-17）段，31 行只增），临时两路径验后清理。直接证据＝契约段内逐断言命令原文＋输出摘录（33 项安装断言／stakes internal／memlog 单向门条目／sources-companions 实引／covers CAP-1..5／plan built＋19/31 tests 独立复跑 OK／渲染实列 file:{project-root}/AGENTS.md／C 转录三要素＋出路①／六旧各观察物）；提交见库 git log。覆盖范围＝钉 SHA 8f0d50e1 全装 33 件＋启动集 26 件注入＋六次 headless 仪式链真跑（prd→spec→ticket→build oneshot／full＋C 误路由）。未验证项＝project-context adopt 标记块交互（循 v1 证据）；render 引用内嵌汉字路径字面情形（同 v1）；tag 落地替换（随 v7 release 重钉）；OQ-1 解读裁决（归后续用户）。
**环境四层：** 本地 PASS（全部断言本机实跑）；真实依赖 PASS（npx skills CLI／git clone／uv／claude CLI 真调用）；UI N/A；生产发布 N/A。

---

### Task 8: CHANGELOG 验证行＋README 老项目升级小节（beacon checklist 交付物）

**Files:**
- Modify: `CHANGELOG.md`（验证行）、`README.md`（老项目升级节新增小节）

**Interfaces:**
- Consumes: Task 6/7 验证结论（验证行内容）；Task 4 启动集与 I1 名单（checklist 引用）
- Produces: beacon-agent-hub 升级操作入口（库批交付物）

**影响面与回滚（R2 落点）：** 两文件追加；回滚＝revert 本任务提交（切片④组成之一）。

**验证计划：** grep 两行与小节标题在位；checklist 步骤与 Task 4 产物一一对应。

- [x] **Step 1: CHANGELOG 验证行（新增行已在 Task 5——Ruling①）**

v1.4.0 新增行之后追加：
```
| 2026-10-17 | v1.4.0 | 验证 | 冒烟断言三新六旧＋render 薄壳核对全 PASS＋V1 机检 33 项＋V10-V12 首验全绿（证据内联 兼容性契约-BMAD.md 首验/冒烟记录节） | — |
```

- [x] **Step 2: README 升级小节**

老项目升级节（阶段三）追加：
````markdown
### BMAD 完整链升级（v1.x 骑乘实例 → v1.4.0 完整链）
1. 复制库 `scaffold-bmad/流程契约-BMAD.md`、`兼容性契约-BMAD.md`（v1.4.0）覆盖项目同名件；
2. 更新 AGENTS.md：块2 参数卡计数行改 I1-I12、块3 偏好声明整块替换为库 v1.4.0 版（标记内
   bmad-project-context 块与项目自填字段保留）；CLAUDE.md 同步镜像；
3. 复制库 `scaffold-bmad/_bmad-custom-启动集/` 新增 24 件 toml 至 `_bmad/custom/`（既有
   bmad-build/bmad-build-auto 保留，合计 26 件）；
4. 补装 21 技能＋1 模块（33 项全名单＝兼容性契约-BMAD.md I1 行）：`npx -y skills add
   bmad-code-org/BMAD-METHOD --skill bmad-product-brief …`（逐件或批量，装后 `ls .claude/skills/`
   对名单核数）；
5. `bmad status` 比对基线行，不一致先跑 V1-V12 重验；
6. 升级后按新偏好声明续跑：探索期状态＝AWAITING_REQUIREMENTS，经 hub 续跑仪式链不重开访谈；
   入口按输入厚度选——半成形走 forge-idea/brainstorming 先锻造，已成形走 product-brief/prd，
   深化工具（advanced-elicitation/party-mode）随叫随到，用户满意后 bmad-spec 蒸馏→PLANNING；
7. 若为复发#1 相关实例（beacon-agent-hub）：续跑完成时由库侧会话回填库 LEDGER 修复列＋项目
   登记卡五字段（末步，触发点已写入本 checklist）。
````

- [x] **Step 3: 断言＋提交**

```bash
test "$(grep -c '| 2026-10-17 | v1.4.0 |' CHANGELOG.md)" -eq 2 || { echo "CHANGELOG v1.4.0 行数≠2"; exit 1; }
grep -q "BMAD 完整链升级" README.md || { echo MISSING; exit 1; }
grep -q "forge-idea/brainstorming 先锻造" README.md || { echo MISSING-厚度路由; exit 1; }
git add CHANGELOG.md README.md && git commit -m "docs: 完整链批 CHANGELOG 验证行＋README 老项目升级小节（beacon checklist）"
```

**完成声明（本任务收尾填）：** 主张＝Task 8 双交付物（CHANGELOG v1.4.0 验证行＋README 阶段三"BMAD 完整链升级"小节）按 brief 逐字落盘于 Ruling①②锚位，Step 3 断言全绿，单提交 dd1c277；直接证据＝Step 3 断言块原样执行零输出 rc=0（v1.4.0 行数＝2／"BMAD 完整链升级"／"forge-idea/brainstorming 先锻造"三断言全过），落盘文本与 brief 内嵌原文 diff 字节级相等（CHANGELOG 第 7 行↔brief 第 18 行；README 77-91 行↔brief 25-39 行），git show dd1c277＝2 files changed, 17 insertions(+), 0 deletions（CHANGELOG 恰 +1，README +16＝前空行＋小节 15 行），验证行恰居新增行（表体首行）之后，小节居 blockquote 之后、`## 四、出处与边界` 之前且前后各一空行；覆盖范围＝切片④ Task 8 两文件追加面，表头/其余 CHANGELOG 行与 README 其余内容零改动（diff 仅插入无删除）；未验证项＝checklist 七步在 beacon-agent-hub 的实操执行（归库侧升级会话）、Task 9 收尾汇总与全计划四元组
**环境四层：** 本地 PASS（Step 3 断言块整体零输出 rc=0＋git 提交 dd1c277）；真实依赖 N/A——纯文档改版；UI N/A；生产发布 N/A

---

### Task 9: 收尾固定步骤
- [x] 全计划完成声明四元组汇总
- [x] mock 核对：grep -rn "MOCK-PENDING:" 清零或台账已登记逾期
- [x] 本计划若发生返工/脏数据/花错钱 → 问题登记卡已填并提交
- [x] 在本计划文件末尾追加完成记录行（日期＋终审结论＋提交范围）并提交
     （`git add superpowers/plans/2026-10-17-scaffold-bmad-完整链.md`——计划文件自身在写入面内）；
     入口指针更新不在本任务内执行——向主会话报告待更新项（主会话按 流程偏好声明
     在 finish 边界于主工作区更新入口）

完成记录：2026-10-18 终审通过（全分支终审 With fixes→修复闭环：两项 Important〔①重验清单 V1 双条目——按计划头部条款规格优先，SDD ruling 删旧九目录手工条目；②README 升级步骤 4 未钉基线安装——终审修复波授权加钉基线句〕＋捆绑首验记录节标题扩 V1-V12，已修〔32a3836，范围复审全 ADDRESSED 无新损〕；Task 1-9 全勾；切片①同源断言全绿（宪法块字节/五卡三处/AGENTS=CLAUDE 镜像/启动集=26）；首验 V1 机检 33 项全绿＋V10-V12 落档（档③解析键实测＝agent，无回写）＋V2-V9 沿用＋口径差核销（计数域差异非实缺件：absent_skills 只数已装模块成员表 7+12=19，差 3＝bmod-toolsmith 未装——假设⑤核销）；冒烟断言三新六旧＋render 薄壳全 PASS（C 走真降级路径非 DRILL；12 偏差留痕；fix round 1 四元组全文内联回填 b9a349f）；零 INCONCLUSIVE、零 mock（MOCK-PENDING: 标记词全树命中 28 处均为宪法/术语表/mock台账模板/计划引文等规则文本、零实际登记——判据＝无根级 mock台账.md 登记；本行自引该词后全树 29）；假设③首人时样本≈10 分钟/2 文件）；提交范围＝27d7fe0 之后 bmad-fullchain-v140 分支共 11 提交（22cc06a…本收尾提交，含 b9a349f 修复环与 32a3836 终审修复）。执行裁定与偏差全录 SDD 台账（.superpowers/sdd/2026-10-17-scaffold-bmad-完整链/progress.md，保留至库主确认后随工作区清理）：grep -- 选项终止符（计划命令 shell 缺陷，Task 3/5 断言循环）、提交信息无 trailer（本计划给定文本均单行——先例计划 trailer 系其给定文本自含）、计划文件勾选统一本提交、冒烟批次头日期标签（计划原文）＋实测时间戳（跨午夜如实）并行、toml 头注取计划 v2 新文（"照抄先例形态"指结构非文字）。
