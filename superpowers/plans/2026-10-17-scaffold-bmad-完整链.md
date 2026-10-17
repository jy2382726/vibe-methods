# scaffold-bmad 完整链批实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按 设计稿 v1.2 落地 scaffold-bmad 完整链批——需求侧主权翻转（BMad ceremony 链为流程基座）、I1 全件入约（33 件）、I10-I12＋V10-V12、软引用降级通用条款、决策卡喂入约定、启动集扩至 26 件、首验与冒烟、beacon 升级 checklist 交付。
**Architecture:** 纯文档工程＋验证工程：契约与治理文件九处改版（Task 1-5，全部内容已在设计稿定稿）、兼容契约首验对钉定 SHA 取证（Task 6）、库外临时项目冒烟断言三新六旧（Task 7）、README 升级小节与台账收尾（Task 8-9）。不改宪法块、不改 BMad 源码、推导表行零改动。
**Tech Stack:** Markdown＋git＋Git Bash；BMad v7 钉定 commit `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（基线行不变）；冒烟需 Node ≥20.12 与 uv＋Python ≥3.10；取证用 git clone（GitHub 可达）或 WebFetch。
**Spec:** superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md（v1.2，两轮复核无阻塞）
（计划从设计稿展开，执行者两份都读；规格与本文冲突时以规格为准，按 SDD ruling 记台账裁定；
反射级风险按下方【停机类】停机。）

**执行位置：** 项目 `.worktrees/`（执行期由 using-git-worktrees 建）；除特别注明外命令在 worktree 根执行、库路径一律相对；涉及钉定 SHA 取证的任务以 `SHA=8f0d50e1817fdd8fcf05a20c524218222d13cd8d` 开头引用。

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
- 【授权边界·逐字】宪法块（AGENTS/CLAUDE 前块）改动须用户明示批准；不改 git 历史；无远程不推送。
  写入范围＝库根与 scaffold/、scaffold-sp/、scaffold-bmad/、docs/、superpowers/ 内文件＋根级卡片与入口；
  **00-项目入口.md 不在任务写入面**（Task 9 只报告待更新项，主会话在 finish 边界更新）；
  临时取证/冒烟产物在库外临时目录用后清理；npx skills add／git clone／uv 均零成本本地操作；
  不装新全局工具链
- 【停机类】违反任一反射的动作不可由 ruling 消化：停机请示或先补齐反射要求（见 流程契约.md）
- 【登记纪律】mock台账与问题登记卡的登记随当次任务一并 git 提交；
  任一任务发生返工/脏数据/花错钱，收尾前先填 templates/问题登记卡.md（复制至项目根）

## 立项检查（DoR 五问，未过不开工）
1 验收样例存在吗？——在：设计稿"跑通证据计划"（冒烟断言三新六旧＋V1/V10-V12 首验）；失败场景＝同源断言与内容机检非零退出（Task 5）、首验/冒烟断言 FAIL 停机（Task 6/7）。
2 权威契约定了吗？——在：设计稿座位表变化五行＋推导表行零改动＋I1-I12 十二不变量＋注入面名单表（30 件逐件取证）。
3 外部依赖可用或有登记替身吗？——BMad 源码经 git 可达（钉定 SHA）；冒烟需 Node/uv，缺失走例外（不装新工具链）。
4 未决问题低于开工阈值吗？——五条待证假设均带验证/最迟验证点/失败替代（设计稿），无阻断级未决；计划期待核项（prd 误路可达性、CLI ref 支持、渲染内联）均带降级路径。
5 失败路径与非目标写清了吗？——在：设计稿"决策与失败分支"表九行（含方案一回缩退路）＋非目标六项。

---

### Task 1: 注入面前置核对（V10 静态核对前移，切片①首步）

**Files:**
- 无库内文件改动；产出＝核对记录（进 Task 6 首验记录节的底稿，本任务先落工作区临时文件 `任务卡/完整链-注入面前置核对-临时.md`，Task 6 并档后删除）

**Interfaces:**
- Consumes: 设计稿"注入面逐件名单表"（30 件四档）
- Produces: 名单表复核结论（档位全对＝后续任务照单开工；任何不符＝停机报告，不得静默改设计稿）

**影响面与回滚（R2 落点）：** 纯核对＋临时文件；零既有文件改动；回滚＝删临时文件。

**验证计划：** 首项＝对钉定 SHA 逐件机检档位（最高风险＝照错误名单产出 24 件 toml）；期望输出与名单表四档完全一致。

- [ ] **Step 1: 克隆钉定版本到库外临时目录**

```bash
SHA=8f0d50e1817fdd8fcf05a20c524218222d13cd8d
T=$(mktemp -d)
git clone --quiet https://github.com/bmad-code-org/BMAD-METHOD "$T/bm"
git -C "$T/bm" checkout --quiet "$SHA"
```

- [ ] **Step 2: 逐件机检档位（30 技能）**

```bash
for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough; do
  f="$T/bm/skills/$s/customize.toml"
  if [ ! -f "$f" ]; then echo "$s => NO-FILE"; continue; fi
  pf=$(grep -c 'persistent_facts' "$f"); st=$(grep -c 'activation_steps_prepend' "$f"); ag=$(grep -c '^\[agent\]' "$f")
  echo "$s => pf=$pf st=$st agent=$ag"
done
```

期望（与设计稿名单表逐件对上，任何偏差＝停机报告）：
- 档①19 件（bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-review、bmad-qa-generate-e2e-tests）：`pf≥1 st=1 agent=0`
- 档②1 件（bmad-walkthrough）：`pf=1 st=0 agent=0`（另有 on_activation 系键，可加 `grep -c on_activation` 旁证＝≥1）
- 档③6 件（bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-toolsmith）：`pf≥1 st=1 agent=1`
- 无面 4 件：bmad＝`NO-FILE`；bmad-customize＝`NO-FILE`；bmad-eval＝`pf=0`；bmad-advanced-elicitation＝`pf=0`

- [ ] **Step 3: 记录结论并提交临时底稿**

核对全对：把 Step 2 输出全文写入 `任务卡/完整链-注入面前置核对-临时.md`（标注日期＋SHA＋"Task 6 并档后删除"），`git add` 该文件并提交（`chore: 完整链批注入面前置核对底稿（V10 前移）`）。任何偏差：停机报告库主，不改名单表不继续。

---

### Task 2: 流程契约-BMAD v1.4.0 改版

**Files:**
- Modify: `scaffold-bmad/流程契约-BMAD.md`（版本行 v1.3.2→v1.4.0；二/三/五/六节增量；来源行升设计稿 v1.2）

**Interfaces:**
- Consumes: 现行 v1.3.2 全文（改版基线）；设计稿状态机与所有权节＋软引用降级条款节全文
- Produces: v1.4.0 契约文本——Task 4 偏好声明句、Task 5 断言、Task 6 V 步引用其节名

**影响面与回滚（R2 落点）：** 下游消费点＝scaffold-bmad/AGENTS.md 偏好声明引用（Task 4 同批改）、README 三模式描述（Task 5）、实例化项目未来复制源；回滚＝revert 本任务提交（切片为回滚单元）。

**验证计划：** 首项＝改版后 grep 断言新要素齐位（见 Step 3）；节序断言（一至九节标题不变——降级条款并入五节不增节）。

- [ ] **Step 1: 版本行与来源行**

第 7 行 `版本：v1.3.2`→`版本：v1.4.0`；末行来源 `来源：scaffold-bmad 骑乘层设计稿 v1.3（…）`→`来源：scaffold-bmad 完整链设计稿 v1.2（库 superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md）`。

- [ ] **Step 2: 五处增量（逐字落盘）**

①二节座位表——在"审查"行之前插入新行：
```
| 需求探索/立项仪式 | BMAD | ceremony 链 run folder（memlog 派生） | vibe 补强经 persistent_facts 注入（返工四源问句、可反驳需求口径）；Spec Law rule 5 与可反驳需求互认；触发＝决策卡初版后经 hub 或当值会话推荐入口，产物经 sources:/adopted companions 进 spec |
```
"项目级决策"行消费方式栏末尾追加：`；喂入约定＝档位→prd stakes（demo/内部工具/企业级→hobby/internal/launch）、whole task→仪式首输入首行、单向门→该 run memlog 约束条目（写入主体＝仪式技能，类型词随技能枚举、内容落条为准）；项目级新决策由当值会话回写决策卡，仪式技能不写 vibe 文件面`。
"知识规则"行消费方式栏：`persistent_facts file:（每 build）`→`persistent_facts file:（每 ceremony/build/review/agent 激活）`。
座位表末尾（"工作区隔离"行之后）插入：
```
| 团队并发 | 预留（无座） | —（BMad 已有团队接口：_bmad/custom team/user 分层；review PR/merge-base 语义——扫描级，首验复核） | 触发器＝第二个真人加入，或单人多 worktree 并行成为实际负载；触发后立独立批设计多人写入纪律 |
```
表判据行后加节内注记一句：`主副轨化注记：开工范式特性级工具为副轨——主轨＝BMad ceremony 链，副轨＝降级通道（无 BMad 会话全流程可用）＋仪式补强清单（经 persistent_facts 注入）。`

②三节已知限制——现行①②不动、其①末句追加：`（C 模式下踩中频率上升——ceremony/spine 皆在 {active_initiative} 下生活，"每 epic 一 spec"从严执行）`；新增两条：
```
③探索期（决策卡初版后至 spec 落盘前）现场读 AWAITING_REQUIREMENTS，外部可能误读为闲置——活跃与否以 initiative 内 run folder 与交接卡为准（设计行为非 bug）；接手规则：AWAITING＋存在未结 run folder → 经 hub 续跑仪式链，不重开开工访谈。
④推导表行零改动为设计裁定：探索期产物不产生状态信号，避免为上游目录命名扩 glob 面（设计稿状态机节四理由）。
```

③五节末尾追加新条目（不新增节、不动节序）：
```
- **软引用降级（通用）**：任何技能运行中引用未安装的技能/模块时——禁止静默跳过或虚构调用（R3：fallback 必须留痕）；向用户报告缺口（来源技能/所缺件/用途）；出路三选一：已装等价路径（hub 兜底重路由——hub 只按已装件推荐）／经用户批准补装（R4 新依赖门，装后轻量核验留痕）／记问题登记卡（复发≥2 上会）；同一条款覆盖三种形态：跨模块引用（Builder/GDS）、上游新增引用、契约断裂后的降级便携模式。渊源＝裁剪指南"工具或 Skill 入口失效时报告缺口，可用等价步骤替代，不能虚构调用成功"＋宪法 R3。
```

④六节首段后追加一句：`评审双轨分界：实施内嵌审查＝bmad-code-review（build step-04）；diff/PR/工件独立评审＝bmad-review——防团队用法分叉。`

⑤一节定位段末尾追加一句：`完整链口径（v1.4.0）：流程基座＝BMad 仪式链全程（立项→需求→架构→spec→切片→实施→审查→验收→回顾），vibe 补强层＝宪法四反射＋知识路由＋项目级四卡＋降级通道（设计稿 v1.2 主权与让渡范围节）。`

- [ ] **Step 3: 断言与提交**

```bash
f=scaffold-bmad/流程契约-BMAD.md
grep -c '^## ' "$f"   # 期望 9（节序不变）
for k in '需求探索/立项仪式' '团队并发' '软引用降级（通用）' '评审双轨分界' '每 ceremony/build/review/agent 激活' '主副轨化注记' '喂入约定' '版本：v1.4.0'; do grep -q "$k" "$f" || echo "MISSING: $k"; done
git add "$f" && git commit -m "feat(契约): 流程契约-BMAD v1.4.0——完整链批五处增量（座位表/已知限制/降级条款/双轨分界/完整链定位）"
```

期望：`9`；八项 grep 无 MISSING 输出。

---

### Task 3: 兼容性契约-BMAD v1.4.0 改版

**Files:**
- Modify: `scaffold-bmad/兼容性契约-BMAD.md`（版本行 v1.3.0→v1.4.0；I1 重写＋I10-I12＋V1 机检＋V10-V12＋render 薄壳裁定＋口径差核销行；首验/冒烟记录节新批留空位由 Task 6/7 填）

**Interfaces:**
- Consumes: 现行 v1.3.0 全文；设计稿持久化不变量节
- Produces: I1-I12 十二不变量＋V1-V12 重验清单——Task 4 偏好声明句、Task 5 断言、Task 6 首验执行对象

**影响面与回滚（R2 落点）：** 下游＝scaffold 参数卡计数（Task 4）、README/术语表计数（Task 5）、实例开工比对句；回滚＝revert 本任务提交。

**验证计划：** 首项＝I1 逐件名单与 Task 1 核对结论一致性断言；V 步计数断言（V1-V12）。

- [ ] **Step 1: 版本行＋I1 重写**

`版本：v1.3.0`→`版本：v1.4.0`。I1 行改为：
```
| I1 | 三十三项存在（30 技能＋3 模块，源码树目录全名：bmad、bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-advanced-elicitation、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-review、bmad-qa-generate-e2e-tests、bmad-eval、bmad-customize、bmad-toolsmith、bmad-walkthrough；bmod-core-tools、bmod-method、bmod-toolsmith）＋各 SKILL.md description 触发语义；**机检以源码树全名为准**（口径差核销：setup absent 计数 19 vs 源码树缺席 21＋1 的差异根因随下次首验核销，不构成版本比对依据） | 技能缺失或改名 | V1 |
```

- [ ] **Step 2: I10-I12 与升级重验清单**

不变量表 I9 行后追加三行（逐字取设计稿持久化不变量节 I10-I12 表）：
```
| I10 | 宪法注入面：26 技能有 persistent_facts＋`file:` 支持（档①19 [workflow]＋档②1 钩子异名＋档③6 [agent]＝26，名单表见设计稿数据流矩阵节/本契约 V10）；例外 4 件已声明（bmad hub／eval／customize／advanced-elicitation——经 AGENTS.md 单通道到达）。不重钉 I5 既有合并语义，只扩技能面清点 | 注入面缩水：新技能无注入面、字段改名、file: 失效 | V10 |
| I11 | 档案链派生语义：ceremony 产物 run folder 全 memlog 模式（append-only 时序→派生产物，memlog.py 单通道）＋稳定 ID（spec CAP-N、spine AD-n 不复用不重编号）。不重钉 I8 的 spec 单写者语义，只扩 run folder 档案面 | 手改派生产物成合法操作；ID 不稳致追溯断 | V11 |
| I12 | spec 吸收机制：`sources:`（全吸收清单，下游不读）／`companions:`（下游必读；adopted 只引用不改写，原技能拥有）——仪式产物→spec 合同接线面 | 吸收语义变化致仪式产物与 spec 脱钩 | V12 |
```
升级重验清单 V9 后追加（V1 整条替换为机检版）：
```
- V1 机检（命令原文，对钉定版本的源码树或安装位执行；期望零 MISSING/NO-DESC 输出）：
  for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough bmod-core-tools bmod-method bmod-toolsmith; do test -d "skills/$s" || echo "MISSING: $s"; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || echo "NO-DESC: $s"; done; echo V1-DONE
- V10 按设计稿注入面名单表逐件核对 customize.toml 档位（四档期望值同名单表；命令同 Task 1 Step 2）；档③ [agent] 注入解析键（--key agent 为预期）一并核；
- V11 抽读 skills/bmad-prd 与 skills/bmad-product-brief 的 SKILL.md：memlog append-only＋"All writes go through the shared script"＋run folder 落位（prd-{slug}/prd-{slug}.md）；skills/bmad-spec 的 CAP-N 不复用条款已在 V8 覆盖、不重复核；
- V12 读 skills/bmad-spec/SKILL.md Frontmatter conventions 节：companions MUST read／sources fully absorbed 且 Downstream does NOT read／adopted 只引用不改写三段原文。
```

- [ ] **Step 3: render 薄壳裁定句＋断言提交**

在"诚实边界"节后（或 V9 条目后适当位置）追加：
```
render 薄壳裁定（v1.4.0）：bmad-walkthrough 与 bmad-qa-generate-e2e-tests 的 SKILL.md 为 render_skill.py 薄壳，单读不可审计——V 步核对对象改为渲染产物（冒烟各跑一次渲染核对）；"SKILL.md 为薄壳"本身入冒烟断言（结构变厚即信号）。
```
```bash
f=scaffold-bmad/兼容性契约-BMAD.md
grep -c '^| I1' "$f"  # 期望 1
for k in 'bmad-toolsmith' 'I10' 'I11' 'I12' 'V10' 'V11' 'V12' 'render 薄壳裁定' '版本：v1.4.0' '口径差核销'; do grep -q "$k" "$f" || echo "MISSING: $k"; done
git add "$f" && git commit -m "feat(契约): 兼容性契约-BMAD v1.4.0——I1 全件 33 项＋I10-I12＋V1 机检＋V10-V12＋render 薄壳裁定"
```

期望：`1`；十项 grep 无 MISSING。

---

### Task 4: scaffold AGENTS/CLAUDE 偏好声明与参数卡改版＋启动集 24 件

**Files:**
- Modify: `scaffold-bmad/AGENTS.md`（块2 参数卡一行＋块3 偏好声明整块重写）、`scaffold-bmad/CLAUDE.md`（＝AGENTS.md 逐字节镜像重生成）
- Create: `scaffold-bmad/_bmad-custom-启动集/` 新增 24 件 toml（名单见 Step 3）

**Interfaces:**
- Consumes: Task 2/3 契约新文本（偏好声明引用其节名）；现行块3 七条
- Produces: v1.4.0 偏好声明（实例化项目的块3 源）；24 件启动集（Task 5 件数断言对象；beacon 升级复制源）

**影响面与回滚（R2 落点）：** 宪法块（块1）零改动——重写只动块2 一行与块3；下游＝实例化模板源头；回滚＝revert 本任务提交。

**验证计划：** 首项＝宪法块字节断言（重写后块1 仍与根 AGENTS.md 逐字节一致）；AGENTS=CLAUDE 镜像断言；toml 件数＝26（含现存 2）。

- [ ] **Step 1: 参数卡计数行**

`scaffold-bmad/AGENTS.md` 块2 内：`桥接接口面以 兼容性契约-BMAD.md 九不变量（I1-I9）为准`→`桥接接口面以 兼容性契约-BMAD.md 十二不变量（I1-I12）为准`。

- [ ] **Step 2: 块3 整块重写（标题不变，内容如下逐字）**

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
  内容落条为准）；项目级新决策由当值会话回写决策卡，仪式技能不写 vibe 文件面。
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

- [ ] **Step 3: 生成 24 件启动集 toml**

档①/②形态（17＋1 件）：bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-review、bmad-qa-generate-e2e-tests、bmad-walkthrough——每件内容：
```toml
# 复制到 <项目根>/_bmad/custom/<本文件名>（team 层；sparse 覆盖，只写改动字段）
[workflow]
persistent_facts = ["file:{project-root}/AGENTS.md"]
```
档③形态（6 件）：bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-toolsmith——每件内容：
```toml
# 复制到 <项目根>/_bmad/custom/<本文件名>（team 层；sparse 覆盖，只写改动字段）
[agent]
persistent_facts = ["file:{project-root}/AGENTS.md"]
```
（文件名＝`<skill-全名>.toml`；现存 bmad-build.toml/bmad-build-auto.toml 不动。）

- [ ] **Step 4: 镜像重生成＋断言＋提交**

```bash
awk '/^## 参数卡/{exit} {print}' AGENTS.md > /tmp/const-ref
awk '/^## 参数卡/{exit} {print}' scaffold-bmad/AGENTS.md > /tmp/const-bmad
diff /tmp/const-ref /tmp/const-bmad   # 期望零输出（宪法块字节一致）
cp scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md   # 镜像重生成（同源契约）
ls scaffold-bmad/_bmad-custom-启动集/ | wc -l   # 期望 26
git add scaffold-bmad/ && git commit -m "feat(scaffold): 偏好声明完整链重写＋参数卡 I1-I12＋启动集 24 件（26 有面全配）"
```

---

### Task 5: 库内治理批（README/根参数卡/决策卡/术语表）＋切片①全量断言

**Files:**
- Modify: `README.md`、根 `AGENTS.md` 参数卡一行＋根 `CLAUDE.md` 镜像、`决策卡.md`、`docs/00-术语表.md`

**Interfaces:**
- Consumes: Task 2-4 契约与偏好声明新口径
- Produces: 库治理三模式口径同步完成态（Task 9 收尾与入口更新依赖）

**影响面与回滚（R2 落点）：** 四文件既有内容小改；下游＝README 机检断言清单（若其维护段列有同源命令，本任务不改断言命令本身，只改被断言对象的口径行——README 维护段如有需要同步的命令清单，随本任务同批）；回滚＝revert 本任务提交。

**验证计划：** 首项＝三模式口径一致性 grep（"十二不变量"仅出现于 BMAD 语境、SP 语境仍"九条"）。

- [ ] **Step 1: README 三处**

①工具栈/依赖面行：scaffold-bmad 句的 `九条不变量`→`十二不变量（I1-I12）`（**scaffold-sp 句不动**——SP 契约维持九条）；②三模式表 scaffold-bmad 行措辞升级为"BMad v7 完整仪式链为流程基座 × vibe 宪法标准层（完整链批 v1.4.0）"；③维护段如有"BMAD 契约为映射不复制"表述处补一句"完整链批起 I1-I12＋启动集 26 件（启动集是复制件非映射件，机检件数＝26）"。

- [ ] **Step 2: 根参数卡＋镜像**

根 `AGENTS.md` 参数卡 contracts_and_invariants 行末尾追加：`；scaffold-bmad 完整链批（v1.4.0）起桥接接口面＝兼容性契约-BMAD 十二不变量（I1-I12）＋启动集 26 件（新增引用）`；根 `CLAUDE.md` 同步镜像（写前重读，写入者公约）。

- [ ] **Step 3: 决策卡三处（先读全卡定位既有节）**

①已决事项追加翻案行：`2026-10-17 完整链批翻案：scaffold-bmad 接入厚度 v1 薄→完整链（方案二全件入约 33 件）——库主四需求定向（大型项目/完整流程/团队多人/清晰档案）；失败分支＝alpha 重验成本超阈值（连续两次重验超 2 人时）回缩流程承重件子集（方案一形态）。`②worktree 存档行追加勘误注：`勘误（2026-10-17）：占位编号 I10/V10 已被完整链批占用，worktree 不变量顺延 I13+/V13+；延后项②③合并批卡为历史卡不改正文，解引用以本注为准。`③待证假设节（若有）追加设计稿五条假设的索引行（全文在设计稿，卡片只记指针与最迟验证点）。

- [ ] **Step 4: 术语表**

末尾追加 9 行（"业界对应/出处"列出处＝scaffold-bmad 完整链设计稿）：
```
| ceremony 链 | BMad 需求/立项仪式技能族（product-brief/prfaq/forge-idea/prd/ux/brainstorming/advanced-elicitation/party-mode＋deep-recon），产物＝run folder | — | scaffold-bmad 完整链设计稿 |
| run folder | 一次仪式运行的产物目录 {output_folder}/{active_initiative}/{type}-{slug}/，内含派生文档＋.memlog.md | — | scaffold-bmad 完整链设计稿 |
| stakes | prd 的投入分级（hobby/internal/launch），与 vibe 档位三分同构不同名 | — | scaffold-bmad 完整链设计稿 |
| spine | bmad-architecture 产出的架构脊：只钉防独立构建单元漂移的不变量；决策条目 AD-n 稳定编号 | — | scaffold-bmad 完整链设计稿 |
| adopted companion | 上游技能产物经 spec frontmatter companions: 相对路径引用收养；spec 不复制不改写，原技能拥有 | — | scaffold-bmad 完整链设计稿 |
| 软引用 | SKILL.md 正文以文字提及的其他技能（运行到分支时"转给 X"的路由句），非硬依赖 | — | scaffold-bmad 完整链设计稿 |
| 跨模块软引用 | 指向主仓外件（插件市场模块）的软引用，装全主仓后仍悬空 | — | scaffold-bmad 完整链设计稿 |
| 喂入约定 | 决策卡字段→仪式输入的映射纪律＋回填规则 | — | scaffold-bmad 完整链设计稿 |
| 探索期 | 决策卡初版落盘后至 spec 落盘前的阶段；推导状态维持 AWAITING_REQUIREMENTS | — | scaffold-bmad 完整链设计稿 |
```
存量修订两行：`兼容性契约-BMAD` 行 `九条接口不变量（I1-I9）＋基线行＋V1-V9 重验`→`十二项接口不变量（I1-I12）＋基线行＋V1-V12 重验`；`启动集` 行末尾追加`（完整链批 v1.4.0 起覆盖 26 技能：档①/② [workflow]＋档③ [agent] 形态）`。

- [ ] **Step 5: 切片①全量断言＋提交**

```bash
diff <(awk '/^## 参数卡/{exit} {print}' AGENTS.md) <(awk '/^## 参数卡/{exit} {print}' scaffold-bmad/AGENTS.md)   # 零输出
diff scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md   # 零输出
for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff -q "scaffold/templates/$f.md" "scaffold-bmad/templates/$f.md" || echo "DRIFT: $f"; done   # 全静默
test "$(ls scaffold-bmad/_bmad-custom-启动集/ | wc -l)" -eq 26 && echo TOML-26-OK
for k in "需求探索/立项仪式" "软引用降级（通用）" "评审双轨分界"; do grep -q "$k" scaffold-bmad/流程契约-BMAD.md || echo "MISSING: 契约 $k"; done
for k in "I10" "I12" "V12" "render 薄壳裁定"; do grep -q "$k" scaffold-bmad/兼容性契约-BMAD.md || echo "MISSING: 兼容 $k"; done
grep -q "V1-V12" scaffold-bmad/AGENTS.md || echo "MISSING: 偏好声明 V1-V12"
grep -q "十二不变量" scaffold-bmad/AGENTS.md || echo "MISSING: 参数卡计数"
git add README.md AGENTS.md CLAUDE.md 决策卡.md docs/00-术语表.md && git commit -m "feat(治理): 完整链批库内同步——README/根参数卡/决策卡翻案与勘误/术语表 9 新 2 修"
```

期望：五个 diff 全零输出、TOML-26-OK、全部 grep 无 MISSING、五卡 diff 静默。

---

### Task 6: 首验批（V1 机检＋V10-V12＋V2-V9 沿用＋证据落档）

**Files:**
- Modify: `scaffold-bmad/兼容性契约-BMAD.md`（首验记录节追加 v1.4.0 批：V1/V10-V12 摘录＋V2-V9 沿用行＋注入面前置核对底稿并档）
- Delete: `任务卡/完整链-注入面前置核对-临时.md`（并档后）

**Interfaces:**
- Consumes: Task 1 底稿＋钉定 SHA 克隆；Task 3 的 V 步定义
- Produces: 首验全绿记录——Task 7 冒烟的前置（I 面已验）、Task 8 CHANGELOG 验证行的内容来源

**影响面与回滚（R2 落点）：** 兼容契约只增不改（首验记录节追加）；回滚＝revert 本任务提交。

**验证计划：** 首项＝V1 机检零 MISSING（最高风险＝I1 名单与上游脱钩）；每 V 步命中行摘录落档（防假通过：摘录原文非结论转述）。

- [ ] **Step 1: 克隆钉定版本并跑 V1 机检**

（克隆命令同 Task 1 Step 1；对 `$T/bm` 跑 Task 3 Step 2 内嵌的 V1 for 循环。）期望：仅输出 `V1-DONE`，零 MISSING/NO-DESC。

- [ ] **Step 2: V10-V12 逐项核**

V10＝Task 1 Step 2 输出对名单表（已前置，本步补档③解析键核对：`grep -n 'key' $T/bm/skills/bmad/scripts/resolve_customization.py | head` 确认 [agent] 键解析路径，记录实际键名——若非 `agent` 记 ruling 并回写设计稿措辞）；V11＝抽读 prd/product-brief SKILL.md 摘录 "All writes go through the shared script" 与 run folder 落位句；V12＝摘录 bmad-spec Frontmatter conventions 三段原文（companions MUST read／sources fully absorbed／adopted 只引用不改写）。

- [ ] **Step 3: V2-V9 沿用行＋落档＋提交**

首验记录节追加（V2-V9 一行）：`V2-V9（2026-10-17 完整链批）：基线未动（SHA 8f0d50e1），2026-10-16 首验记录仍有效，沿用；本批未改动其所钉接口面。`＋V1/V10/V11/V12 各步命中行摘录（原文内联）＋注入面前置核对底稿全文并档。删除临时底稿文件。`git add scaffold-bmad/兼容性契约-BMAD.md 任务卡/ && git commit -m "verify(契约): V1 机检全绿＋V10-V12 首验落档＋V2-V9 沿用行（完整链批）"`。

---

### Task 7: 冒烟批（临时项目钉 SHA 安装＋断言三新六旧）

**Files:**
- 无库内常驻文件；产物＝`scaffold-bmad/兼容性契约-BMAD.md` 冒烟记录节追加（证据内联）；临时项目用后清理

**Interfaces:**
- Consumes: Task 4 启动集（复制源）、Task 6 首验绿、库 `scaffold-bmad/` 全套
- Produces: 冒烟全 PASS 记录——Task 8 CHANGELOG 验证行来源；假设①②的运行时证据

**影响面与回滚（R2 落点）：** 库外临时目录全程；清理后零残留；回滚＝不适用（无库内状态变更，证据已内联）。

**验证计划：** 首项＝安装件数断言（33 项全装）；断言三新六旧逐项 grep/行为观察（观察物均在设计稿点名）。

- [ ] **Step 1: 建临时项目＋实例化＋钉 SHA 全装**

```bash
S=$(mktemp -d)/smoke && mkdir -p "$S" && cd "$S" && git init -q
cp -r <库根>/scaffold-bmad/{AGENTS.md,CLAUDE.md,docs,templates,流程契约-BMAD.md,兼容性契约-BMAD.md,00-项目入口.md} . 2>/dev/null || true   # 按 README 实例化节执行，docs/ 等从库 docs/ 复制
```
安装：先核 skills CLI 指定 ref 支持（`npx -y skills add --help`）——支持则 `--ref <SHA>`；不支持则克隆钉定 SHA 到本地后 `npx -y skills add <本地路径> --skill bmad …（33 项全名清单＝Task 3 I1 行）`；随后 `bmad setup`（uv run；缺 uv 走例外条款，断言集标 INCONCLUSIVE）。断言：`ls .claude/skills/ | sort` 与 33 项清单一致（＋两 symlink 形态按安装器实际，记录偏差）。

- [ ] **Step 2: 启动集注入＋断言 B（注入有效性）**

```bash
cp <库根>/scaffold-bmad/_bmad-custom-启动集/*.toml _bmad/custom/
```
激活任一档① ceremony 技能（如 bmad-product-brief，headless/预供输入）与一件档③技能（bmad-agent-pm）→ 断言：渲染产物（`_bmad/render/` 下 workflow.md）Persistent Facts 节**实列 `file:{project-root}/AGENTS.md`**（`grep -rn "file:.*AGENTS.md" _bmad/render/ | head`）；agent 件激活产物同核（档③旁证）。

- [ ] **Step 3: 断言 A（喂入与档案链）**

预置决策卡 fixture（档位=内部工具、whole task 一句、单向门一条，如"存储形态选型为单向门"）→ 激活 bmad-prd（headless 预供输入：决策卡路径＋一句话诉求）→ 依次断言：①`prd-*/prd-*.md` 内 `grep -in stake` 可见 internal；②该 run `.memlog.md` 含单向门**内容**条目（`grep -l "单向门\|存储形态" prd-*/.memlog.md`，类型词不作硬断言）；③bmad-spec 蒸馏后 spec frontmatter `sources:`/`companions:` 实引仪式产物路径；④bmad-ticket 切片条目引 `CAP-`。→ 走一条 bmad-build oneshot 至 built（复用 v1 冒烟形态）。

- [ ] **Step 4: 断言 C（降级实测）＋六旧回归**

断言 C：对 bmad-prd 受控输入"我想构建一个自定义 agent 技能"→ 预核其误路分支可达（SKILL.md 路由表实引 bmad-workflow-builder 条件句）；断言会话走"报告缺口＋三出路"、无静默跳过无虚构调用（会话记录留痕摘录）；不可达则降级为会话级演练（模拟撞缺件走条款四步，演练记录留痕并标注 DRILL）。六旧回归：v1 冒烟六断言原样重跑（宪法块 diff 绿／plan context: 含路由 docs／step-05 四元组／推导表走查 built⇒IMPLEMENTING／mark-done 门顺序／full Boundaries）。

- [ ] **Step 5: 证据落档＋清理＋提交**

冒烟记录节追加"完整链批冒烟（2026-10-17）"：环境行（Node/uv 版本＋安装源＝钉定 SHA＋方式）、断言三新六旧各观察物原文/命令输出摘录、偏差与例外逐条留痕。清理：`cd <库根> && rm -rf "$S"`（含克隆临时目录）。`git add scaffold-bmad/兼容性契约-BMAD.md && git commit -m "verify(冒烟): 完整链批断言三新六旧全 PASS（证据内联）"`。

---

### Task 8: CHANGELOG 两行＋README 老项目升级小节（beacon checklist 交付物）

**Files:**
- Modify: `CHANGELOG.md`（v1.4.0 新增＋验证两行）、`README.md`（老项目升级节新增小节）

**Interfaces:**
- Consumes: Task 6/7 验证结论（验证行内容）；Task 4 启动集与 I1 名单（checklist 引用）
- Produces: beacon-agent-hub 升级的操作入口（库批交付物）

**影响面与回滚（R2 落点）：** 两文件追加；回滚＝revert 本任务提交。

**验证计划：** grep 两行与小节标题在位；checklist 步骤与 Task 4 产物一一对应（24 件/33 项名单引用非复制）。

- [ ] **Step 1: CHANGELOG 两行**

表首追加：
```
| 2026-10-17 | v1.4.0 | 新增 | scaffold-bmad 完整链批：需求侧主权翻转（BMad ceremony 链为流程基座，vibe 退为标准补强层＋项目级四卡＋降级通道）；I1 全件入约（33 件，方案二）；I10-I12＋V10-V12；软引用降级通用条款；决策卡喂入约定；启动集 26 件（新增 24） | 骑乘层需求探索路由缺失（LEDGER 复发#1） |
| 2026-10-17 | v1.4.0 | 验证 | 冒烟断言三新六旧全 PASS＋V1 机检 33 项＋V10-V12 首验全绿（证据内联 兼容性契约-BMAD.md 首验/冒烟记录节） | — |
```

- [ ] **Step 2: README 升级小节**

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
7. 若为复发#1 相关实例（beacon-agent-hub）：续跑完成时由库侧会话回填库 LEDGER 修复列＋项目
   登记卡五字段（末步，触发点已写入本 checklist）。
````

- [ ] **Step 3: 断言＋提交**

```bash
grep -c "v1.4.0" CHANGELOG.md   # 期望 ≥2
grep -q "BMAD 完整链升级" README.md || echo MISSING
git add CHANGELOG.md README.md && git commit -m "docs: 完整链批 CHANGELOG v1.4.0 两行＋README 老项目升级小节（beacon checklist）"
```

---

### Task 9: 收尾固定步骤
- [ ] 全计划完成声明四元组汇总
- [ ] mock 核对：grep -rn "MOCK-PENDING:" 清零或台账已登记逾期
- [ ] 本计划若发生返工/脏数据/花错钱 → 问题登记卡已填并提交
- [ ] 在本计划文件末尾追加完成记录行（日期＋终审结论＋提交范围）并提交；
     入口指针更新不在本任务内执行——向主会话报告待更新项（主会话按 流程偏好声明
     在 finish 边界于主工作区更新入口）
