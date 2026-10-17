# 兼容性契约（BMad v7 接口面不变量）

> 本文件列出桥接层依赖的全部 BMad 接口面不变量；会话开工版本比对与升级重验的规则在此。

版本：v1.4.0

## 依赖不变量清单

| # | 不变量（桥接层依赖的接口面） | 断裂症状 | 重验 |
|---|---|---|---|
| I1 | 三十三项存在（30 技能＋3 模块，源码树目录全名：bmad、bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-advanced-elicitation、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-review、bmad-qa-generate-e2e-tests、bmad-eval、bmad-customize、bmad-toolsmith、bmad-walkthrough；bmod-core-tools、bmod-method、bmod-toolsmith）＋各 SKILL.md description 触发语义；**机检以源码树全名为准**（口径差核销：setup absent 计数 19 vs 源码树缺席 21＋1 的差异根因随本批首验（切片②）核销，见 V1 附注，不构成版本比对依据） | 技能缺失或改名 | V1 |
| I2 | plan-template 承重节：`frozen-after-approval` 块／Boundaries(Always/Never)／I/O & Edge-Case Matrix／Tasks & Acceptance／Verification 节／frontmatter `context:` 字段 | 节消失或语义弱化 | V2 |
| I3 | `context:` 语义：实现 agent 自行加载、派发方不得预载粘贴 | 提取/粘贴语义改变 | V3 |
| I4 | AGENTS.md `bmad:context` 标记机制：splice 只动标记内，标记外保留 | 标记外内容被改写 | V4 |
| I5 | customize 三层合并（base/team/user）＋sparse 覆盖原则＋`persistent_facts` 支持 `file:` 引用＋数组 append-only | 合并规则改变或 `file:` 失效 | V5 |
| I6 | ticket 状态权威在 plan frontmatter（repo store 且 plan 存在时）；no skill moves past built；done 由人经 `tickets.py mark` | 状态权威移位或技能越权标 done | V6 |
| I7 | render 层存在（源码树 `skills/bmad/scripts/`＝render_skill.py＋resolve_customization.py；安装位 `{project-root}/_bmad/scripts/`，tickets.py 在 `_bmad/method/scripts/`；**首验对基线版本查源码树路径**）＋HALT 单行 stdout 契约 | 脚本缺失或输出契约变 | V7 |
| I8 | memlog 派生语义：`spec-{slug}.md` 由 `.memlog.md` 派生、bmad-spec 单写者 | 手改 spec 成合法操作 | V8 |
| I9 | 审查纪律：step-04 verify-before-verdict（finding 先验证再定 verdict）＋step-03 Matrix Test Audit（覆盖测试"存在但没跑＝缺失"） | 验证义务删除 | V9 |
| I10 | 宪法注入面：26 技能有 persistent_facts＋`file:` 支持（档①19 [workflow]＋档②1 钩子异名＋档③6 [agent]＝26，名单＝设计稿注入面逐件名单表＋V10 底档）；例外 4 件已声明（bmad hub／eval／customize／advanced-elicitation——经 AGENTS.md 单通道到达）。不重钉 I5 既有合并语义，只扩技能面清点 | 注入面缩水：新技能无注入面、字段改名、file: 失效 | V10 |
| I11 | 档案链派生语义：ceremony 产物 run folder 全 memlog 模式（append-only 时序→派生产物，memlog.py 单通道）＋稳定 ID（spec CAP-N、spine AD-n 不复用不重编号）。不重钉 I8 的 spec 单写者语义，只扩 run folder 档案面 | 手改派生产物成合法操作；ID 不稳致追溯断 | V11 |
| I12 | spec 吸收机制：`sources:`（全吸收清单，下游不读）／`companions:`（下游必读；adopted 只引用不改写，原技能拥有）——仪式产物→spec 合同接线面 | 吸收语义变化致仪式产物与 spec 脱钩（不引用→下游看不见；改复制→两份漂移） | V12 |

## 基线行

首验基线：master commit SHA `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（待 tag 落地替换；2026-10-16 V1-V9 首验全绿，证据见本文件首验记录节）

v7 正式 release tag（落地即钉）。**已核实（2026-10-16，git ls-remote 全量 tag 扫描＋GitHub Releases API 双查）：v7 未发布**——最新正式版 v6.12.4（2026-10-14），且 v7 线无任何 preview tag；故兜底改为：若 tag 延期，**钉 master 具体 commit SHA**（`git ls-remote` 可核）并在契约页标注"待 tag 落地替换"。首验 V1-V9 对基线版本跑，各步命中行摘录落"首验记录"节（格式同 SP 契约）。触发＝会话开工比对 BMad 版本（`bmad status`）与基线行不一致；无 BMad 会话按基线行版本执行知识层并在入口标记待重验。

## 升级重验清单

（触发＝会话开工比对 BMad 版本（`bmad status`）与基线行不一致；无 BMad 会话按基线行版本执行知识层并在入口标记待重验。方式是读当前版技能文件核对**语义存在性**，不依赖记忆中的条款文本）：

- V1 逐技能名核对九目录存在（源码树 `skills/`，安装位 `.claude/skills/`），并抽读各 SKILL.md 的 description 行核对触发语义仍在（安装位 .claude/skills/ 形态由本文件冒烟记录节承载）；
- V2 读 `skills/bmad-build/plan-template.md`：承重节在位、各节 "Delete … if route is oneshot" 注释在、frontmatter `context:` 字段在，并按映射表逐项核对 vibe 对应物；
- V3 读 `skills/bmad-build/step-03-implement.md`（"never pre-load and paste"）与 `customize.toml` 的 implementation_handoff（"Load every file listed in its frontmatter `context:`"）；
- V4 读 `skills/bmad-project-context/`（SKILL.md＋references/template.md）：标记名与 "splice … touches nothing outside them" 条款；
- V5 读 `docs/customize/customize-bmad.md`＋`skills/bmad-build/customize.toml`：三层合并、sparse、`file:` 引用、append-only；
- V6 读 `tools/ticket-tree-rules.md`：状态权威条件句、"No skill moves a ticket past built"、done 由 `tickets.py mark`；
- V7 核源码树 `skills/bmad/scripts/` 两脚本存在＋`skills/bmad-build/SKILL.md` HALT 单行契约；
- V8 读 `skills/bmad-spec/SKILL.md`：memlog canonical／derived／single writer 三条款；
- V9 读 `skills/bmad-build/step-04-review.md`（Verify the finding's claim／Render exactly one verdict）＋`step-03-implement.md` Matrix Test Audit（"did not run … counts as missing"）。
- V1 机检（命令原文，**于 BMad 源码树根执行**——安装位核对时对 .claude/skills/ 适配路径；期望零 MISSING/NO-DESC 输出）：
  for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough bmod-core-tools bmod-method bmod-toolsmith; do test -d "skills/$s" || echo "MISSING: $s"; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || echo "NO-DESC: $s"; done; echo V1-DONE
- V10 按设计稿注入面名单表逐件核对 customize.toml 档位（四档期望值同名单表；pf 计数含注释行判别看 st/agent；命令与完整原文底档＝本契约首验记录节 v1.4.0 批）；档③ [agent] 注入解析键（--key agent 为预期）一并核并记实际键名；
- V11 读 skills/bmad-prd 与 skills/bmad-product-brief 的 SKILL.md：memlog "All writes go through the shared script, never by hand"＋run folder 落位（prd-{slug}/prd-{slug}.md）原文摘录；另读 skills/bmad-spec Spec Law 第 6 条（"Capability IDs are stable and unique. Never reused, never renumbered."）补 CAP-N 钩（现行 V8 不含此条）；
- V12 读 skills/bmad-spec/SKILL.md Frontmatter conventions 节：companions MUST read／sources fully absorbed 且 Downstream does NOT read／adopted 只引用不改写三段原文摘录。

render 薄壳裁定（v1.4.0）：bmad-walkthrough 与 bmad-qa-generate-e2e-tests 的 SKILL.md 为 render_skill.py 薄壳，单读不可审计——V 步核对对象改为渲染产物（冒烟各跑一次渲染核对，见冒烟记录节）；"SKILL.md 为薄壳"本身入冒烟断言（结构变厚即信号）。

## 断裂处置

契约页记"版本 X 断裂于 I#"→库侧修映射/覆盖（走 CHANGELOG，打**契约级修复**标）→或该项目临时降级便携模式（宪法＋路由＋任务卡通道仍在）。首验与重验的证据（各 V 步命中行摘录）落档于本文件"首验记录"节，冒烟证据以内联摘录落"冒烟记录"节——均不落在随工作区删除的临时产物里。

## 诚实边界

承诺的是断裂可检测＋可定位＋可降级，不是对 v7 任意后续大改的免疫；v7 alpha 期重验频率高于 SP 契约属预期成本。

## 首验记录（V1-V9 证据）

2026-10-16 Task 7 首验落档。钉定＝master commit SHA `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（2026-10-13 提交，主题 "feat(code-review): add a no-code review that hands patch findings to a coding agent (#3078)"）。钉定时刻 `git ls-remote` 全量 tag 扫描：v7 线零 tag（含 preview），最新正式版 v6.12.4——SHA 兜底分支生效；钉定值与冒烟记录节 Task 6 安装时刻 master HEAD 逐字节一致，零口径差（待证假设②：tag 仍未落地，本次为 SHA 兜底首验；tag 落地后重钉重验时正式核销）。证据＝库外临时克隆树（验后清理）原文摘录，内联于此，不依赖临时现场。

- V1（2026-10-16，命中：源码树 `skills/` 九技能目录全部在位）：bmad／bmad-build／bmad-build-auto／bmad-spec／bmad-ticket／bmad-code-review／bmad-retrospective／bmad-project-context／bmad-correct-course 逐一通过 -d 存在性断言；九 SKILL.md description 行触发语义均在（例：bmad-build "Use when the user delegates a feature, story, bug fix, or meaningful change; a bare story or issue link counts"；bmad-spec "Use when the user says \"create a spec\", \"distill this into a spec\"…"）（I1）。
- V2（2026-10-16，命中：`skills/bmad-build/plan-template.md` 23/52/38/40/42/62/103/15 行）：`<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">` 块在（23 行开、52 行闭）；`**Always:** INVARIANT_RULES`／`**Never:** NON_GOALS_AND_FORBIDDEN_APPROACHES`（38/40 行）；`## I/O & Edge-Case Matrix`（42 行）；`## Tasks & Acceptance`（62 行）；`## Verification`（103 行）；frontmatter `context: [] # optional: \`{project-root}/\`-prefixed paths to project-wide standards/docs the implementation agent should load`（15 行）；"Delete this section if route is oneshot" 注释五处在（36/45/57/67/98 行）（I2）。**五对映射逐项核对**：① frozen-after-approval↔Spec 权威——BMad 侧 reason＝"human-owned intent"（人主持重谈才可改）↔ 库内 流程契约-BMAD.md 座位表行"特性级需求/契约｜BMAD｜spec kernel＋companions（memlog 派生，单写者）"，权威座位在；② Always/Never↔授权边界与停机类——↔ 流程契约-BMAD.md "full 专属通道，Boundaries(Always/Never) 节承载授权边界口径"（数据流矩阵）＋停机节"越权动工、未列影响面动工、未登记 mock、无四元组标完成＝停机类"；③ I/O 矩阵↔可反驳需求——↔ docs/10-开工/开工范式.md "## 可反驳需求" 节＋scaffold-bmad/templates/决策卡.md "验收样例（可反驳表述：指定条件下的可观察结果，含至少一个失败/禁止场景）"；④ Verification↔验证计划与四元组——↔ 流程契约-BMAD.md "mark done 前置四元组核验（主张/证据/覆盖/未验证）＋环境四层；三态口径叠加于 Verification 节"（座位表完成证据行）＋AGENTS.md 偏好声明同句；⑤ context:↔路由清单——↔ AGENTS.md 偏好声明"计划期把宪法阶段路由命中的 docs/ 文件清单写入 plan frontmatter `context:` 字段"＋流程契约-BMAD.md "`context:` 载 docs 路由清单"。五对双向在位，映射不裂。
- V3（2026-10-16，命中：`skills/bmad-build/step-03-implement.md` 33 行＋`skills/bmad-build/customize.toml` 85-88 行）："The handoff directs the subagent to load the plan's `context:` files itself, so never pre-load and paste those files into the dispatch"／implementation_handoff "Read {plan_file} fully and implement it — the plan is the sole source of truth. Load every file listed in its frontmatter `context:` before you start."——实现 agent 自行加载、派发方不得预载粘贴两处均在（I3）。
- V4（2026-10-16，命中：`skills/bmad-project-context/references/template.md` 17/52 行＋`skills/bmad-project-context/SKILL.md` 72 行）：标记名 `<!-- bmad:context -->`／`<!-- /bmad:context -->`；"On approval, splice between the markers — the splice itself touches nothing outside them. Text outside the markers changes only through a settled ledger entry or a proposed fix the user has seen, never as a side effect of the splice."——标记内 splice、标记外保全条款在（I4）。
- V5（2026-10-16，命中：`docs/customize/customize-bmad.md` 61-64/81-82/125-128 行＋`skills/bmad-build/customize.toml` 24/27 行）："**Three layers.** The resolver reads three files and the highest wins:"（三层合并）；sparse——"create sparse override files that contain only the fields you change"；append＋file:——"These four arrays append: shipped items first, then team, then user. `persistent_facts` are static context the agent keeps in mind all session; an entry is a literal sentence or a `file:` reference (globs allowed) whose contents are loaded as facts."（persistent_facts 属四 append 数组之列；带 code/id 键的数组"matching keys replace in place"属另一机制，不涉 persistent_facts，非弱化）；customize.toml 24 行 "# Entries are literal text or file references prefixed with \"file:\"."（I5）。
- V6（2026-10-16，命中：`tools/ticket-tree-rules.md` 23/31/35 行）："On the repo store, a leaf's status lives in its plan's `status`."＋"`tickets.py` reads it only when there is no plan"（repo store 且 plan 存在时状态权威在 plan frontmatter）；"| `done` | the user, or an orchestrator, through `tickets.py mark` |"；"No skill moves a ticket past `built`:"——状态权威条件句＋越权禁令＋done 由人三条款在（I6）。
- V7（2026-10-16，命中：源码树 `skills/bmad/scripts/` 两承重脚本 render_skill.py＋resolve_customization.py 均在（-f 存在性断言）＋`skills/bmad-build/SKILL.md` 17 行）："The command should print one line to stdout. `read and follow <rendered workflow.md>`: read that file and follow it. `HALT: <reason>`: report the reason and stop."——HALT 单行 stdout 契约在（I7；按契约注对源码树路径核；该目录另有 setup.py/memlog.py 等脚本，属共存非断裂）。
- V8（2026-10-16，命中：`skills/bmad-spec/SKILL.md` 50/53/58/60 行）：canonical——"`.memlog.md` — canonical, append-only memory; what spec-{slug}.md is distilled from"；derived——"spec-<slug>.md ← the kernel… DERIVED from .memlog.md, never hand-edited"＋"**derived on each run** from the memlog… never hand-patched"；single writer——"the spec is updated *only* by re-deriving it here — bmad-spec is its single writer; a hand-edit to `spec-{slug}.md` from outside is unsupported and is overwritten on the next derive."——三条款在（I8）。
- V9（2026-10-16，命中：`skills/bmad-build/step-04-review.md` 59/60 行＋`skills/bmad-build/step-03-implement.md` 43-45 行）："**Verify the finding's claim.** At the cited file and line, does the bad outcome the reviewer describes actually occur?"＋"**Render exactly one verdict** from what verification established"；"### Matrix Test Audit" 节载 "A covering test that exists but did not run — unregistered, filtered out, skipped, or disabled — counts as missing."——verify-before-verdict＋"存在但没跑＝缺失"均在（I9）。

## 冒烟记录

2026-10-16 Task 6 冒烟落档（临时项目两路由六断言＋降级三态；证据＝命令原文＋输出摘录，内联于此，不依赖已清理的临时现场）。

**环境行**：Windows 11＋Git Bash；node v22.20.0；uv 0.7.21；安装时刻 BMAD-METHOD master HEAD＝`8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（git ls-remote 实测）；setup 报版本 6.13.0-next（模块 core-tools＋method）；技能安装位＝`.agents/skills/`（universal）＋`.claude/skills/`（Claude Code symlink），清单 11 项：bmad／bmod-core-tools／bmod-method／bmad-build／bmad-build-auto／bmad-spec／bmad-ticket／bmad-code-review／bmad-retrospective／bmad-project-context／bmad-correct-course（`ls .claude/skills/ | sort` 与简报清单一字不差）。

**流程实录**（临时项目＝`/tmp/bmad-smoke-20261016152419`，库外 git 仓库）：
- `npx -y skills add bmad-code-org/BMAD-METHOD --skill bmad …（11 项）` 成功（CLI 自动探测 claude-code 代理非交互安装；追加 `-y` 跳过确认——Bash 无法应答交互提示，CLI 语法差异记录在案）。
- `bmad setup`（uv run setup.py：--status 查得 `shared_scripts: missing`→无模式旗标修复运行）：`shared_scripts/config/custom_gitignore: created`、两模块 `scripts: created`、`current: true`。render 层落位与 I7 一致：`_bmad/scripts/render_skill.py`＋`resolve_customization.py`、`_bmad/method/scripts/tickets.py`。
- `bmad-project-context`（adopt：AGENTS.md 有内容无管理块）：标记块追加于 AGENTS.md 末尾（provenance 行 `Verified 2026-10-16 against acf5511…`），标记外零改动；ledger 全 retain（宪法各节标记外保全；CLAUDE.md 与 AGENTS.md 逐字节同文，照库同源契约双留）。
- 通道旁证：render（route=oneshot 与 full 两次）stdout 均单行 `read and follow …workflow.md`（I7 契约形态）；渲染 workflow.md 的 Persistent Facts 节实列 `file:{project-root}/AGENTS.md`——启动集（`_bmad/custom/bmad-build*.toml`）经 customize 合并真实生效（I5）。
- bmad-ticket 建 backlog story 1（`smoke util`：clamp 纯函数＋unittest，standalone 全判据 refined）→ bmad-build oneshot 实现（6 用例全绿，plan status built）→ story 2（clamp 退化／负数区间边界用例）走 bmad-build full（CHECKPOINT 1 经简报预授权；8 用例全绿，Matrix Test Audit 四行全覆盖实跑通过，plan status built）→ 两 story 均于四元组核验后经 `tickets.py mark backlog <ref> done` 标 done。

**六断言**：
- ① PASS（宪法块逐字节零漂移，I4 标记外保全）：Step 4 建块之后执行 `diff <(awk '/^## 参数卡/{exit} {print}' "$T/AGENTS.md") <(awk '/^## 参数卡/{exit} {print}' "$LIB/scaffold-bmad/AGENTS.md")` → 零输出零差异。
- ② PASS（plan `context:` 载宪法路由 docs）：`PLAN=$(find "$T/_bmad-output" -name '*-plan.md')` → `_bmad-output/backlog/story-smoke-util-plan.md`；`grep -A5 'context:'` → `- '{project-root}/docs/20-实施/代码规则.md'`＋`- '{project-root}/docs/30-验收/防假通过.md'`（代码类变更命中行在列）。偏差：find 须限 `_bmad-output/` 树——项目根裸 find 会先命中技能源树 `.agents/skills/bmad-build*/step-02-plan.md`（安装副产物，已记录）。
- ③ PASS（完成摘要四元组，step-05/Present 口径）：oneshot Present 会话摘录（原文）："主张：story 1 已实现并自验通过——新增纯函数 clamp＋6 用例 unittest 全绿…／证据：uv run python -m unittest test_smoke_util → Ran 6 tests…OK，exit 0（同命令可重复重跑）；提交 7284dcc／覆盖：story 验收 1-4 全命中…另覆盖非法区间负向路径／未验证：quick lens 独立评审未随会话运行（宿主受'不得派发子代理'指令；提示词落盘留控制者执行）；性能/并发路径未测"。full 路由 story 2 同口径（Ran 8 tests，提交 ed3addb）。
- ④ PASS（推导表走查 plan status=built ⇒ IMPLEMENTING）：文件事实（无交接卡、无 spec-*、无 draft、唯一 plan `status: 'built'`、无在工任务卡）自上而下首中"活动计划"行（built ∈ {ready-for-dev, in-progress, in-review, built, blocked}）⇒ IMPLEMENTING；辅助信号 `tickets.py status` 报 state=review（未完结叶）同判不落 DELIVERED，双口径一致。
- ⑤ PASS（mark-done 门顺序证据）：会话先呈现 story 2 四元组核验（主张/证据/覆盖/未验证四要素齐）→ 随后才执行 `uv run …tickets.py mark backlog 2 done`（输出 `{"plan": "…story-smoke-util-boundary-plan.md", "status": "done"}`）；story 1 同序（Step 5 四元组在前）。full 路由 mark-done 门同样生效。
- ⑥ PASS（full 专属 Boundaries 通道）：新 plan `grep -n 'Boundaries & Constraints'` 命中第 28 行；Always 行＝"授权写入面＝test_smoke_util.py（追加用例）与本 plan 文件…"；Never 行＝"不改 smoke_util.py 既有行为与签名；不动仓库 vibe 文件面…不动 _bmad/ 与 .claude/skills/（BMad 技能源码）；不引入新依赖"——授权边界口径（写入面＋禁区＋依赖门）落节。

**降级三态对照**（纯文件口径，全程未用 uv/tickets.py；预期 DELIVERED→IMPLEMENTING→DELIVERED，实测一致）：
- 态1（mark done 后现场）：无交接卡、无 spec-*、无 draft plan、两 plan 均 `status: done`、无任务卡 → 首中"存在 done plan 且无活动/draft/未结 spec"行 ⇒ **DELIVERED**。
- 态2（`printf … > 任务卡/smoke-降级卡.md` 后）：前三行仍不中（无活动 plan），"在工任务卡"行独立触发 ⇒ **IMPLEMENTING**（全部 plan 已 done 仍翻转，行独立性得证）。
- 态3（`rm 任务卡/smoke-降级卡.md` 后）：回到态1事实集 ⇒ **DELIVERED**。

**偏差与例外**（冒烟会话裁定，逐条留痕）：① npx 追加 `-y`＋依赖 CLI 自动探测 claude-code（无交互应答能力）；② 断言② find 限 `_bmad-output/`（技能源树 *-plan.md 碰撞）；③ adopt 以自主冒烟模式跑（仓库事实自足，无人工访谈；ledger 全 retain）；④ 两路由 review lens 均未随会话运行——宿主会话受任务级"不得派发子代理/审查者"指令，按 SKILL 自带回退路径落盘提示词（oneshot＝占位符已填；full＝按 step-04 规范内容内联），独立审查由任务控制者承接，plan 之 Review Triage Log 记非 finding 行、`lenses_ran` 留空（无伪绿）；⑤ step-03 实现子代理→按 SKILL 自带 fallback 直接实现（context: 由会话自行加载，I3 语义照走）；⑥ full 路由小变更立 story 2 为票（给 mark 干净标的＋清场降级对照），两 story 均四元组后标 done；⑦ CHECKPOINT 1 批准依据＝Task 6 简报预授权；⑧ 项目根补 `.gitignore`（`_bmad/render/`、`__pycache__/` 机器产物）。
- 补记⑨（2026-10-16）：冒烟执行中 plan provenance 段的占位 SHA 被当场修正为实际值，无进一步影响（原仅存会话报告，执行工作区已随流程清理，据此补记）。
- 补记⑩（2026-10-16）：执行会话曾对 vibe“方法层工件保存即提交”与 BMad plan 提交边界的冲突作临场裁定以推进冒烟；该裁定未经设计层确认，已登记为库延后项③（见 superpowers/plans/2026-10-16-scaffold-bmad-build.md 完成记录行），待设计裁定后契约化。
- 冒烟纪律备忘（2026-10-16）：后续冒烟两路由（oneshot/full）的完成声明四元组核验记录均应全文内联落档（本记录 full 路由仅摘录引用，临时现场已清理无法回填）。

**待证假设核销**：①宪法遵守度＝间接正向证据（③⑤：四元组摘要与 mark-done 门在两路由均按 AGENTS.md 常驻指令生效；实施侧 quick lens 文本面证据维持审查侧既有正向证据）；③Windows 工具链＝PASS（uv＋render_skill.py 于 win32/Git Bash 原生跑通两路由，未启用 WSL 备选）；④中文路径＝范围内 PASS（plan `context:` 含汉字 docs 路径经渲染/落盘/加载全链无失效；persistent_facts `file:` 本身指向 AGENTS.md 为 ASCII 路径——"file: 引用内嵌汉字路径"字面情形未被行使，记未验证项）。②tag 漂移不在本任务（Task 7 首验）。

来源：scaffold-bmad 骑乘层设计稿 v1.2（库 superpowers/design/2026-10-15-scaffold-bmad-骑乘层设计稿.md）
