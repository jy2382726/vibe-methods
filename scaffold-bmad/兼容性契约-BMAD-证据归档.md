# 兼容性契约-BMAD 证据归档

> 本文件是 `兼容性契约-BMAD.md` 的证据归档（append-only）：首验/冒烟记录（V1-V12）自 v1.12.0 拆分迁入，正文自"## 首验记录（V1-V12 证据）"起与迁出时逐字节一致（历史记录不动）。
> 追加规则：升级重验/断裂处置事件的证据按规则页断裂处置节指向，追加于本文件末尾；禁改既有行。

## 首验记录（V1-V12 证据）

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

2026-10-17 Task 6 首验批（v1.4.0 完整链批）落档。钉定不变＝master commit SHA `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（与 2026-10-16 批同一 SHA；取证克隆＝`/tmp/bmad-baseline-8f0d50e1`，验后清理）。本批新增证据＝V1 机检（33 项，exit 门控）＋V10 档③解析键实测＋V11／V12 原文摘录；V2-V9 沿用；Task 1 注入面底稿全文并档；absent 口径差根因核销（假设⑤）；首条人时样本（假设③）。

- V2-V9（2026-10-17 完整链批）：基线未动（SHA 8f0d50e1），2026-10-16 首验记录仍有效，沿用；本批未改动其所钉接口面。
- V1（2026-10-17 完整链批，33 项机检，exit 门控；命令原文＝自含块三行，逐字执行）：
  `test -d /tmp/bmad-baseline-8f0d50e1/.git || git clone --quiet https://github.com/bmad-code-org/BMAD-METHOD /tmp/bmad-baseline-8f0d50e1`
  `git -C /tmp/bmad-baseline-8f0d50e1 checkout --quiet 8f0d50e1817fdd8fcf05a20c524218222d13cd8d`
  `cd /tmp/bmad-baseline-8f0d50e1 && for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough bmod-core-tools bmod-method bmod-toolsmith; do test -d "skills/$s" || { echo "MISSING: $s"; FAIL=1; }; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || { echo "NO-DESC: $s"; FAIL=1; }; done; [ -z "$FAIL" ] && echo V1-DONE-ALL-GREEN || exit 1`
  输出摘录：`V1-DONE-ALL-GREEN`（exit 0——33 项目录存在＋SKILL.md description 行双断言零 MISSING／零 NO-DESC）。来源：/tmp/bmad-baseline-8f0d50e1（checkout 钉定 8f0d50e1817fdd8fcf05a20c524218222d13cd8d）源码树 skills/ 实测（I1）。
- V10（2026-10-17 完整链批，本步补档③解析键——30 件档位与 pf 计数已在 Task 1 底稿核对并全文并档于下；命令原文）：`cd /tmp/bmad-baseline-8f0d50e1 && grep -n "key" skills/bmad/scripts/resolve_customization.py | head -5`。输出摘录：`96:def extract_key(data, dotted_key: str):`／`98:    for part in dotted_key.split("."):`／`122:        "--key",`／`146:    if args.key:`／`148:    for key in args.key:`。解析语义（同文件 96-103 行）：`--key` 为 dotted field path，对三层合并后的 TOML 逐段索引——`[agent]` 表以字面键名 `agent` 可达。档③实测：六件 SKILL.md 全部以 `--key agent` 调用——`uv run {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --project-root {project-root} --key agent`（skills/bmad-agent-pm/SKILL.md:23、skills/bmad-agent-analyst/SKILL.md:23、skills/bmad-agent-architect/SKILL.md:23、skills/bmad-agent-ux-designer/SKILL.md:23、skills/bmad-agent-dev/SKILL.md:23；skills/bmad-toolsmith/SKILL.md:17 为 `--key agent --key workflow`）。**实际解析键＝`agent`，与预期一致，Task 4 toml 表头无需回写。**来源：skills/bmad/scripts/resolve_customization.py＋六件档③ SKILL.md（克隆树 @ 8f0d50e1）（I10）。
- V11（2026-10-17 完整链批，命中：skills/bmad-prd/SKILL.md 14／24 行＋skills/bmad-product-brief/SKILL.md 84 行＋skills/bmad-spec/SKILL.md 115 行）：memlog 单通道——prd 14 行 `All writes go through the shared script, never by hand: uv run {project-root}/_bmad/scripts/memlog.py append --workspace {doc_workspace} --type <decision|change|override|assumption|event> --text "<one-line gist, reason included>" (atomic; read it back only to resume or audit)`，product-brief 84 行同句在；run folder 落位——prd 24 行 `{slug}` is what the PRD is about, in kebab-case: the run lands in `prd-{slug}/prd-{slug}.md`；CAP-N 稳定 ID——bmad-spec 115 行（Spec Law 第 6 条）`6. **Capability IDs are stable and unique.** Never reused, never renumbered.`（I11）。
- V12（2026-10-17 完整链批，命中：skills/bmad-spec/SKILL.md Frontmatter conventions 节 155／156 行＋Companions 节 97 行）：companions 必读——155 行 ```companions:` array of `.md` files downstream MUST read alongside spec-{slug}.md to have the full contract``；sources 全吸收且下游不读——156 行 ```sources:` array of paths to files that were **fully absorbed** into the SPEC, with no remaining downstream value``＋`Downstream does NOT read these. Files that downstream still needs to read belong in `companions:`, not here.`；adopted 只引用不改写——97 行 `**Adopted** companions are load-bearing artifacts written by an upstream skill that downstream still needs to read. bmad-spec references them into `companions:` by relative path but does NOT edit them`＋`The originating skill owns them.`（I12）。

**Task 1 注入面核对底稿全文并档**（并档来源：`任务卡/完整链-注入面核对底稿-临时.md`——Task 1 提交 22cc06a 落盘（blob dfc5c809），2026-10-17 Task 6 原样并入本节后原文件删除；30 件 customize.toml 逐件原文全文摘录＝计划 Ruling② 承载；以下为底稿全文，内部结构原样保留）：

# 注入面前置核对底稿（V10 前移；SHA 8f0d50e1817fdd8fcf05a20c524218222d13cd8d；2026-10-17；Task 6 并档后删除）
bmad => NO-FILE
===== bmad customize.toml =====
(NO-FILE)
bmad-build => pf=1 st=1 agent=0
===== bmad-build customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Default customization values for bmad-build.
# Override in _bmad/custom/bmad-build.toml or
# _bmad/custom/bmad-build.user.toml.
#
# Merge rules:
# - Strings replace the default.
# - Lists append to the default list.
# - Tables merge key by key.
# - Arrays of tables merge by `id`: matching `id` replaces, new `id`s append.

[workflow]

# Extra instructions to run before config is loaded and before the user is greeted.

activation_steps_prepend = []

# Extra instructions to run after the greeting and before step 01.

activation_steps_append = []

# Facts kept in context for the whole run.
# Entries are literal text or file references prefixed with "file:".
# File entries may use globs and are loaded during activation.

persistent_facts = []

# Execution route: "oneshot" implements in this session, "full" writes a plan
# and hands implementation to a subagent, "auto" applies route_selection after
# planning.

route = "auto"

# Automatic route selection. Replace the whole instruction to change the rule.

route_selection = """
Decide whether to use a coding subagent (full) or implement directly (oneshot).
Using the information already gathered, with no further reading and minimal
extra reasoning, estimate the lines of code to add or modify.
100 lines or fewer: oneshot. Otherwise: full.
If the change touches more than five files and is not simple or mechanical,
consider upgrading to full.
"""

# Instruction run after Build completes.
# Empty means no extra completion behavior.

on_complete = ""

# Optional instructions for opening a completed plan. The empty default leaves
# the plan closed. Override this with the application and behavior you prefer.
# Example requests for bmad-customize: "Open completed plans in Cursor and
# reuse the project window" or "Do not open completed plans automatically."
#
# Example `open_plan` override instructions for bmad-build.user.toml:
# {project-root} and {plan_file} are substituted at run time.
#
# VS Code and compatible GUI editors — a custom override can use `code`; Cursor,
# Windsurf, Antigravity, Zed, and similar editors can use their own launcher.
# Preserve reuse-window behavior when the launcher supports it, and always pass
# the repository root first and the plan second:
#   Run `code -r "{project-root}" "{plan_file}"`, root first.
#   Run `cursor -r "{project-root}" "{plan_file}"`, root first.
#   Run `windsurf -r "{project-root}" "{plan_file}"`, root first.
#   Run `zed "{project-root}" "{plan_file}"`, root first.
#
# IntelliJ IDEA — its CLI accepts one path per invocation:
#   Run `idea "{project-root}"` to open the project, then
#   `idea "{plan_file}"` to open the plan in that project.
#
# Vim — keep repository context as the working directory:
#   Run `cd "{project-root}" && vim "{plan_file}"`.
#
# Emacs — reuse an Emacs server without waiting for the buffer to close:
#   Run `cd "{project-root}" && emacsclient -n "{plan_file}"`.
#
open_plan = ""

# Handoff for the implementation subagent in step 03. The whole execution
# recipe — a subagent by default, but an override may run it any other way
# (a different model, an external coding tool via bash). {plan_file} is
# substituted at run time.

implementation_handoff = """
Launch a subagent with no prior conversation context, with this prompt:

> Read {plan_file} fully and implement it — the plan is the sole source of truth. Load every file listed in its frontmatter `context:` before you start.
>
> When done, report what you changed, how you verified it, and anything left incomplete or risky.
"""

# Review selection: "none" launches no lens and skips triage, "quick" runs
# quick_lenses, "thorough" runs thorough_lenses, "auto" follows the resolved
# route — oneshot selects quick, full selects thorough.

review = "quick"

# Review lenses for the review step, in two sets the review selection picks
# between. `instruction` is the lens's whole execution recipe — subagents by
# default, but an override may run anything (e.g. an external reviewer via
# bash). {diff_file}, {claims_file}, {plan_file}, and {verbatim_intent} are
# substituted at run time; the first three are paths, and {diff_file} is the
# unified diff file the lens reads. `when` (optional) gates a lens; empty
# `instruction` disables it.

[[workflow.quick_lenses]]
id = "quick"
name = "Quick"
instruction = """
Launch a context-free subagent with this prompt:

Read `{plan_file}` — the plan holding the acceptance criteria and intent — and the files its frontmatter `context:` lists. Read the agent instruction files (`AGENTS.md`, `CLAUDE.md`, or equivalents) at the repository root and in the directories the diff touches; those are the rules. Then read the unified diff at `{diff_file}` — it is the change under review.

Report unmet acceptance criteria, broken rules, and bugs. Each finding: the location, what goes wrong, and evidence checked against the surrounding code. Output a Markdown list of findings only — no severity, priority, or ranking.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "blind-hunter"
name = "Blind Hunter"
instruction = """
Launch a context-free subagent with this prompt:

Conduct a review of CONTENT.
Look for what's missing, not only what's wrong.
Compute your finding floor N from the diff file's size: N = min(floor(sqrt(kB) + 1), 10), where kB is the file's size in kilobytes. State the arithmetic in one line, then find at least N issues to fix or improve.
Output a Markdown list of findings only — no severity, priority, or ranking.
If the content is empty, stop and say so.
If you have zero findings, re-check and keep thinking; do not stop with an empty list.

CONTENT: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "edge-case-hunter"
name = "Edge Case Hunter"
instruction = """
Launch a context-free subagent with this prompt:

Read `{skill-root}/review-prompts/edge-case-hunter.md` completely and follow it as your review instructions.

claims_file (leave unread until your instructions call for it): {claims_file}

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "verification-gap"
name = "Verification Gap Reviewer"
instruction = """
Launch a context-free subagent with this prompt:

Read `{skill-root}/review-prompts/verification-gap.md` completely and follow it as your review instructions.

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "intent-alignment"
name = "Intent Alignment Auditor"
instruction = """
Launch a subagent with this prompt:

You are an intent-alignment auditor. You have no other context about how this change was produced. Here is the verbatim intent this work started from:

{verbatim_intent}

The diff is the unified diff at `{diff_file}`. Read that file — it is the change under review.

Your task is strictly descriptive — do not prescribe additional work. Report: (1) the defensible readings of the intent, enumerated; (2) which reading this diff implements; (3) where the readings and the diff diverge — specifically, which surface the intent's expectations live at versus which surface the diff's changes and its tests exercise.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

bmad-build-auto => pf=1 st=1 agent=0
===== bmad-build-auto customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Default customization values for bmad-build-auto.
# Override in _bmad/custom/bmad-build-auto.toml or
# _bmad/custom/bmad-build-auto.user.toml.
#
# Merge rules:
# - Strings replace the default.
# - Lists append to the default list.
# - Tables merge key by key.
# - Arrays of tables merge by `id`: matching `id` replaces, new `id`s append.

[workflow]

# Extra instructions to run before config is loaded.

activation_steps_prepend = []

# Extra instructions to run after config is loaded and before step 01.

activation_steps_append = []

# Facts kept in context for the whole run.
# Entries are literal text or file references prefixed with "file:".
# File entries may use globs and are loaded during activation.

persistent_facts = []

# Execution route: "oneshot" implements in this session, "full" writes a plan
# and hands implementation to a subagent, "auto" applies route_selection after
# planning.

route = "auto"

# Automatic route selection. Replace the whole instruction to change the rule.

route_selection = """
Decide whether to use a coding subagent (full) or implement directly (oneshot).
Using the information already gathered, with no further reading and minimal
extra reasoning, estimate the lines of code to add or modify.
100 lines or fewer: oneshot. Otherwise: full.
If the change touches more than five files and is not simple or mechanical,
consider upgrading to full.
"""

# Instruction run by HALT after writing the terminal result.
# Empty means no extra terminal behavior.

on_complete = ""

# Handoff for the implementation subagent in step 03. The whole execution
# recipe — a subagent by default, but an override may run it any other way
# (a different model, an external coding tool via bash). {plan_file} is
# substituted at run time.

implementation_handoff = """
Launch a subagent with no prior conversation context, with this prompt:

> Read {plan_file} fully and implement it — the plan is the sole source of truth. Load every file listed in its frontmatter `context:` before you start.
>
> When done, report what you changed, how you verified it, and anything left incomplete or risky.
"""

# Review selection: "none" launches no lens and skips triage, "quick" runs
# quick_lenses, "thorough" runs thorough_lenses, "auto" follows the resolved
# route — oneshot selects quick, full selects thorough.

review = "quick"

# Review lenses for the review step, in two sets the review selection picks
# between. `instruction` is the lens's whole execution recipe — subagents by
# default, but an override may run anything (e.g. an external reviewer via
# bash). {diff_file}, {claims_file}, {plan_file}, and {verbatim_intent} are
# substituted at run time; the first three are paths, and {diff_file} is the
# unified diff file the lens reads. `when` (optional) gates a lens; empty
# `instruction` disables it.

[[workflow.quick_lenses]]
id = "quick"
name = "Quick"
instruction = """
Launch a context-free subagent with this prompt:

Read `{plan_file}` — the plan holding the acceptance criteria and intent — and the files its frontmatter `context:` lists. Read the agent instruction files (`AGENTS.md`, `CLAUDE.md`, or equivalents) at the repository root and in the directories the diff touches; those are the rules. Then read the unified diff at `{diff_file}` — it is the change under review.

Report unmet acceptance criteria, broken rules, and bugs. Each finding: the location, what goes wrong, and evidence checked against the surrounding code. Output a Markdown list of findings only — no severity, priority, or ranking.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "blind-hunter"
name = "Blind Hunter"
instruction = """
Launch a context-free subagent with this prompt:

Conduct a review of CONTENT.
Look for what's missing, not only what's wrong.
Compute your finding floor N from the diff file's size: N = min(floor(sqrt(kB) + 1), 10), where kB is the file's size in kilobytes. State the arithmetic in one line, then find at least N issues to fix or improve.
Output a Markdown list of findings only — no severity, priority, or ranking.
If the content is empty, stop and say so.
If you have zero findings, re-check and keep thinking; do not stop with an empty list.

CONTENT: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "edge-case-hunter"
name = "Edge Case Hunter"
instruction = """
Launch a context-free subagent with this prompt:

Read `{skill-root}/review-prompts/edge-case-hunter.md` completely and follow it as your review instructions.

claims_file (leave unread until your instructions call for it): {claims_file}

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "verification-gap"
name = "Verification Gap Reviewer"
instruction = """
Launch a context-free subagent with this prompt:

Read `{skill-root}/review-prompts/verification-gap.md` completely and follow it as your review instructions.

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "intent-alignment"
name = "Intent Alignment Auditor"
instruction = """
Launch a subagent with this prompt:

You are an intent-alignment auditor. You have no other context about how this change was produced. Here is the verbatim intent this work started from:

{verbatim_intent}

The diff is the unified diff at `{diff_file}`. Read that file — it is the change under review.

Your task is strictly descriptive — do not prescribe additional work. Report: (1) the defensible readings of the intent, enumerated; (2) which reading this diff implements; (3) where the readings and the diff diverge — specifically, which surface the intent's expectations live at versus which surface the diff's changes and its tests exercise.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

bmad-spec => pf=1 st=1 agent=0
===== bmad-spec customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-spec.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-spec.toml        (team)
#   {project-root}/_bmad/custom/bmad-spec.user.toml   (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays: append

# Steps to run before the standard activation (config load, greet).
activation_steps_prepend = []

# Steps to run after greet but before the operation begins.
activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run.
# Each entry is either a literal sentence, a skill prefixed with `skill:`,
# or a `file:`-prefixed path/glob whose contents are loaded as facts.
# Empty by default. Repo-wide context belongs in AGENTS.md (see bmad-project-context),
# which every skill already sees; use this for context only this skill needs, loaded on
# demand rather than carried as constant memory. Add a `file:` entry in team/user TOML to
# opt in (e.g. `file:{project-root}/**/project-context.md` if you keep one).
persistent_facts = []

# Executed when the workflow completes. Scalar or array of instructions.
on_complete = ""

# Spec template. The five-field kernel skeleton. Override the path in
# team/user TOML to enforce a different shape (e.g. a hypothesis field
# for research initiatives, or a mechanics field for games).
spec_template = "assets/spec-template.md"

# Output path for spec folders: the active initiative's folder under {output_folder}.
spec_output_path = "{output_folder}/{active_initiative}"

# Run-folder pattern inside spec_output_path. Resolved against the
# input-derived slug at activation. Same slug = same folder, so a
# second invocation updates the existing spec in place (capability
# IDs preserved). Override to add {date} or other components if a
# fresh dated history is preferred.
run_folder_pattern = "spec-{slug}"

bmad-ticket => pf=2 st=1 agent=0
===== bmad-ticket customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-ticket.
# Team overrides:     {project-root}/_bmad/custom/bmad-ticket.toml
# Personal overrides: {project-root}/_bmad/custom/bmad-ticket.user.toml

[workflow]

# --- Universal defaults. Merge: scalars override, arrays append. ---
activation_steps_prepend = []
activation_steps_append = []
persistent_facts = []   # `file:` entries are paths or globs under {project-root}; anything else is a fact verbatim
on_complete = ""

# The keys below are settings a team picks. The method — how an initiative and an epic are sliced, what a
# good acceptance criterion is, how risk is scored, what the checks are — is in references/ and is not a
# key. A team rule on top of the method goes in `persistent_facts`, or in the project's AGENTS.md when the
# build skills need it too (the risk definition, the criteria rule).

# When tickets publish to a tracker; on the repo store, committing the approved tickets.toml is the publish. at_inception: the whole
# agreed breakdown at inception, so the team sees the plan there; on_start: each ticket when it starts. The user can override.
publication = "at_inception" # at_inception | on_start

# How this team draws epic boundaries. Empty: the rule in references/slice.md. Set, it replaces that rule:
# the team's own text, or a pointer to where its boundaries are recorded — a url, AGENTS.md, a team map,
# anything the agent can read.
slice_to_epics = ""

# The team's own validation checks, one array per scope, run with the skill's in references/validate-checks.md.
# Write `checks.<scope> = [...]`; an override that sets `checks` as one string replaces the whole table.
checks.ticket = []         # one ticket
checks.set = []            # every entry in an epic's breakdown
checks.tree = []           # the initiative and its epic envelopes
checks.dependencies = []   # missing prerequisites, run with the set and with the tree
checks.closure = []        # a container before it closes

# Ticket templates, one per type. They apply to tickets the agent writes; `tickets.py pull` writes a fixed layout,
# so a pulled story does not follow `story_template`.
# Swap a template to change the criteria format (the shipped one is numbered Given/When/Then; a table, a checklist)
# or to add your own sections. A container's envelope fields and its number of Done when checks are the container
# templates' too.
# Keep a home, under any name, for each section references/ticket.md refers to: Description,
# Acceptance Criteria, Boundaries (stories), References, and Notes; for containers also Outcome,
# Requirements, and Done when; Reproduction and Cause Hypothesis for bugs, Approach for spikes. `Decision:` and `Dropped:` lines live in Notes.
# Spikes use "Verify:" lines instead of Given/When/Then, and a pulled story carries one Verify: line unless its entry has `refine = true`; both deliberate.
initiative_template = "{skill-root}/assets/initiative-template.md"
epic_template = "{skill-root}/assets/epic-template.md"
story_template = "{skill-root}/assets/story-template.md"
spike_template = "{skill-root}/assets/spike-template.md"
bug_template = "{skill-root}/assets/bug-template.md"

bmad-code-review => pf=2 st=1 agent=0
===== bmad-code-review customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-code-review. Mirrors the
# agent customization shape under the [workflow] namespace.

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

# Steps to run before the standard activation.
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after persistent facts load but before the workflow begins.
# Overrides append. Use for context-heavy setup that should happen
# once activation context is in place.

activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Distinct from the runtime memory sidecar — these are static context
# loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "All stories must include testable acceptance criteria."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

# Scalar: executed when the workflow reaches its final step,
# after review findings are presented and recorded. Override wins.
# Leave empty for no custom post-completion behavior.

on_complete = ""

# Review selection: "quick" runs quick_lenses, "thorough" runs thorough_lenses.

review = "thorough"

# Whether a human can answer during the run. Set false when nobody can (a
# review bot, a CI job, another workflow): the review then never asks or
# halts, and takes the default at every choice.

interactive = true
# What to do with patch findings: "apply" fixes them in this session;
# "handoff" (a no-code review) hands them to a coding agent instead.

fixes = "apply"

# What a no-code review writes for the coding agent instead of fixing the
# patch findings. Override wins; empty uses the text in step 4.

handoff_format = ""

# How that reaches the caller. Override wins; empty shows it in this chat.

handoff_delivery = ""

# Review lenses for the review step, in two sets the review selection picks
# between. `instruction` is the lens's whole execution recipe — subagents by
# default, but an override may run anything (e.g. an external reviewer via
# bash). {diff_file}, {claims_file}, {plan_file}, and {verbatim_intent} are
# substituted at run time; the first three are paths, and {diff_file} is the
# unified diff file the lens reads. `when` (optional) gates a lens; empty
# `instruction` disables it.

[[workflow.quick_lenses]]
id = "quick"
name = "Quick"
instruction = """
Launch a context-free subagent with this prompt:

Read `{plan_file}` — the plan holding the acceptance criteria and intent; it is empty when there is none — and the files its frontmatter `context:` lists. Read the agent instruction files (`AGENTS.md`, `CLAUDE.md`, or equivalents) at the repository root and in the directories the diff touches; those are the rules. Then read the unified diff at `{diff_file}` — it is the change under review.

Report unmet acceptance criteria, broken rules, and bugs. Each finding: the location, what goes wrong, and evidence checked against the surrounding code. Output a Markdown list of findings only — no severity, priority, or ranking.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "blind-hunter"
name = "Blind Hunter"
instruction = """
Launch a context-free subagent with this prompt:

Conduct a review of CONTENT.
Look for what's missing, not only what's wrong.
Compute your finding floor N from the diff file's size: N = min(floor(sqrt(kB) + 1), 10), where kB is the file's size in kilobytes. State the arithmetic in one line, then find at least N issues to fix or improve.
Output a Markdown list of findings only — no severity, priority, or ranking.
If the content is empty, stop and say so.
If you have zero findings, re-check and keep thinking; do not stop with an empty list.

CONTENT: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "edge-case-hunter"
name = "Edge Case Hunter"
instruction = """
Launch a context-free subagent with this prompt:

Read `{skill-root}/review-prompts/edge-case-hunter.md` completely and follow it as your review instructions.

claims_file (leave unread until your instructions call for it): {claims_file}

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "verification-gap"
name = "Verification Gap Reviewer"
instruction = """
Launch a context-free subagent with this prompt:

Read `{skill-root}/review-prompts/verification-gap.md` completely and follow it as your review instructions.

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

[[workflow.thorough_lenses]]
id = "intent-alignment"
name = "Intent Alignment Auditor"
when = "an intent is available: the spec's intent section, or the user's or conversation's own words on what the change is for"
instruction = """
Launch a subagent with this prompt:

You are an intent-alignment auditor. You have no other context about how this change was produced. Here is the verbatim intent this work started from:

{verbatim_intent}

The diff is the unified diff at `{diff_file}`. Read that file — it is the change under review.

Your task is strictly descriptive — do not prescribe additional work. Report: (1) the defensible readings of the intent, enumerated; (2) which reading this diff implements; (3) where the readings and the diff diverge — specifically, which surface the intent's expectations live at versus which surface the diff's changes and its tests exercise.

Review by inspection only. Do not modify code, run builds or tests, or invoke quality gates. Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.

"""

bmad-retrospective => pf=2 st=1 agent=0
===== bmad-retrospective customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-retrospective. Mirrors the
# agent customization shape under the [workflow] namespace.

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

# Steps to run before the standard activation.
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after persistent facts load but before the workflow begins.
# Overrides append. Use for context-heavy setup that should happen
# once activation context is in place.

activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Distinct from the runtime memory sidecar — these are static context
# loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "All retrospectives must produce SMART action items with named owners."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

# Scalar: executed at the end of Phase 5 (Finalize), after the retrospective
# document is saved. Override wins.
# Leave empty for no custom post-completion behavior.

on_complete = ""

bmad-project-context => pf=1 st=1 agent=0
===== bmad-project-context customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-project-context.
# Team overrides:     {project-root}/_bmad/custom/bmad-project-context.toml
# Personal overrides: {project-root}/_bmad/custom/bmad-project-context.user.toml
#
# Merge rules: scalars override (last layer wins); arrays append.

[workflow]

# --- Universal defaults ---
activation_steps_prepend = []
activation_steps_append = []
# Deliberately empty: this skill's own output (AGENTS.md) is loaded by the
# harness, not through this array. Users append their own standing facts.
persistent_facts = []
on_complete = ""

# Standing outside-the-repo sources offered at every setup/refresh run
# (untrusted until verified against the repo or user-confirmed).
# Append-only. Entries: "file:{project-root}/..." or "file:/abs/path" for
# docs, "skill:name" to consult a skill, plain text for a standing fact,
# "tool:name" for an MCP knowledgebase.
external_sources = []

bmad-correct-course => pf=2 st=1 agent=0
===== bmad-correct-course customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-correct-course. Mirrors the
# agent customization shape under the [workflow] namespace.

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

# Steps to run before the standard activation (config load, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before the workflow begins.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Distinct from the runtime memory sidecar — these are static context
# loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "All sprint changes require PO sign-off before execution."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

# Scalar: executed when the workflow reaches Step 6 (Workflow Completion),
# after the Sprint Change Proposal is finalized and handoff is confirmed. Override wins.
# Leave empty for no custom post-completion behavior.

on_complete = ""

bmad-product-brief => pf=1 st=1 agent=0
===== bmad-product-brief customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-product-brief.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-product-brief.toml         (team)
#   {project-root}/_bmad/custom/bmad-product-brief.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays: append

# Steps to run before the standard activation (config load, greet).
# Use for pre-flight loads, compliance checks, etc.
activation_steps_prepend = []

# Steps to run after greet but before the workflow begins.
# Use for context-heavy setup that should happen once the user has been acknowledged.
activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Each entry is either a literal sentence, a skill prefixed with `skill:`, or a `file:`-prefixed path/glob
# whose contents are loaded as facts.
#
# Empty by default. Repo-wide context belongs in AGENTS.md (see bmad-project-context), which every
# skill already sees; use this for context only this skill needs, loaded on demand rather than
# carried as constant memory. Common opt-ins (set in team/user override TOML):
#   "file:{project-root}/**/project-context.md"                               # if you keep a project-context.md
#   "skill:acme-co:terms-and-conditions"                                      # a skill that contains some relevant info
#   "Elvis has left the building"                                             # generic agent instruction
persistent_facts = []

# Executed when the workflow completes (after the user has been told the
# brief is ready). Accepts either a string scalar (single instruction)
# or an array of instructions executed in order. Empty for none.
on_complete = ""

# Default brief structure. Treated as a starting point — the LLM adapts it
# to the product, purpose, and domain. Override the path in team/user TOML
# to enforce a different structure (e.g. regulated-industry, investor-deck).
brief_template = "assets/brief-template.md"

# Run folder location. The brief (`{run_folder_pattern}.md`) and optional addendum land inside
# `{brief_output_path}/{run_folder_pattern}/`. Resume-check scans `{brief_output_path}` for prior unfinished runs.
brief_output_path = "{output_folder}/{active_initiative}"
run_folder_pattern = "brief-{slug}"

# Document standards applied to human-consumed docs at finalize. Each entry is
# a `skill:`, `file:`, or plain-text directive; the parent LLM applies the
# findings before the user sees the draft. Encodes standards, not options.
#
# Examples:
#   "skill:bmad-review lenses=structure,prose"
#   "file:{project-root}/_bmad/style-guides/company-voice.md"
#   "Convert all dates to ISO 8601 format."
#
# Suggested order (broader passes first, narrower last):
#   1. Structural (cuts, reorganization, section sizing)
#   2. Content/voice/conventions (org standards, tone, terminology, compliance)
#   3. Prose mechanics (grammar, clarity, typos)
#
# Override the array in team/user TOML to add additional standards. Append-only:
# base entries cannot be removed or replaced (resolver has no removal mechanism).
# The default entry runs bmad-review's two editorial lenses in order:
# structure, then prose on top of the structure findings. The `lenses=` suffix
# names them; drop it to let bmad-review pick what fits the content.
doc_standards = [
  "skill:bmad-review lenses=structure,prose",
]

# External-source registry. Natural-language directives describing knowledge
# bases, MCP tools, or internal systems the LLM may consult during the workflow
# when a relevant need surfaces. The LLM does NOT query these preemptively —
# it consults them on demand (during Discovery, validation, drafting, etc.).
# Each entry names the tool, the conditions for using it, and any fields the
# tool needs. If a named MCP tool is unavailable at runtime, the LLM falls
# back to standard behavior and notes the gap. Empty by default.
#
# Examples (set in team/user override TOML):
#   "When researching internal product context, consult corp:kb_search (database='product-docs') before web search."
#   "For voice-of-customer signal during Discovery, query corp:feedback_search with project={project_name}."
#   "When validating domain-compliance claims for a healthcare brief, cross-check against corp:hipaa_reference."
external_sources = []

# External-handoff routing. Natural-language directives the LLM applies at
# Finalize to route outputs beyond local files (Confluence, Notion, Google
# Drive, ticket systems, etc.). Each entry names the MCP tool, the destination,
# and the fields the tool needs. Handoffs run after the artifact is polished
# and before the final user-facing message. URLs or IDs returned by the
# destination are captured and surfaced to the user. If a named tool is
# unavailable at runtime, the handoff is skipped and flagged in the JSON
# status; local files always exist regardless. Fires automatically — users
# can opt out in their prompt for a specific run. Empty by default.
#
# Examples (set in team/user override TOML):
#   "After finalize, upload the brief and addendum.md to Confluence via corp:confluence_upload (space_key='PROD', parent_page='Product Briefs', label='brief')."
#   "Post a ready-for-review ping to Slack via corp:slack_post (channel='#product', text='New brief: '+{confluence_url})."
external_handoffs = []

bmad-prfaq => pf=2 st=1 agent=0
===== bmad-prfaq customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-prfaq. Mirrors the
# agent customization shape under the [workflow] namespace.

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

# Steps to run before the standard activation (config load, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before the workflow begins.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Distinct from the runtime memory sidecar — these are static context
# loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "All briefs must include a regulatory-risk section."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

# Scalar: executed when the workflow reaches its terminal stage (Stage 5: The Verdict),
# after the PRFAQ and distillate have been delivered. Override wins. Leave empty for
# no custom post-completion behavior.

on_complete = ""

bmad-forge-idea => pf=1 st=1 agent=0
===== bmad-forge-idea customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-forge-idea.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-forge-idea.toml        (team)
#   {project-root}/_bmad/custom/bmad-forge-idea.user.toml   (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays: append

# Steps to run before the standard activation (config load, greet).
activation_steps_prepend = []

# Steps to run after greet but before the session begins.
activation_steps_append = []

# Persistent facts the interrogator keeps in mind for the whole session
# (domain constraints, house rules, what's off the table). Each entry is a
# literal sentence, a skill prefixed with `skill:`, or a `file:`-prefixed
# path/glob whose contents are loaded as facts. Empty by default — repo-wide context
# belongs in AGENTS.md (see bmad-project-context), which every skill already sees. Use
# this for context only the forge needs, loaded on demand rather than carried as constant
# memory (e.g. `file:{project-root}/**/project-context.md` if you keep one).
persistent_facts = []

# Executed when the session completes. Scalar or array of instructions. Empty for none.
on_complete = []

# Parent folder for all forge sessions. Each session gets its own run
# folder underneath (see run_folder_pattern).
forge_output_path = "{output_folder}/{active_initiative}"

# Run-folder pattern inside forge_output_path. Resolved against the
# idea-derived slug at activation. Same slug = same folder, so resuming
# an idea reuses its memlog. Override to add {date} or other components
# if a fresh dated history per run is preferred.
run_folder_pattern = "forge-{slug}"

bmad-prd => pf=4 st=1 agent=0
===== bmad-prd customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-prd.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-prd.toml         (team)
#   {project-root}/_bmad/custom/bmad-prd.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays: append

# Steps to run before the standard activation (config load, greet).
# Use for pre-flight loads, compliance checks, etc.
activation_steps_prepend = []

# Steps to run after greet but before the workflow begins.
# Use for context-heavy setup that should happen once the user has been acknowledged.
activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Each entry is either a literal sentence, a skill prefixed with `skill:`, or a `file:`-prefixed path/glob
# whose contents are loaded as facts.
#
# Empty by default. Repo-wide context belongs in AGENTS.md (see bmad-project-context), which every
# skill already sees; use this for context only this skill needs, loaded on demand rather than
# carried as constant memory. Common opt-ins (set in team/user override TOML):
#   "file:{project-root}/**/project-context.md"                               # if you keep a project-context.md
#   "skill:acme-co:terms-and-conditions"                                      # a skill that contains some relevant info
#   "Investor PRDs must include a market sizing section."                    # generic agent instruction
persistent_facts = []

# Executed when the workflow completes (after the user has been told the
# PRD is ready). Accepts either a string scalar (single instruction)
# or an array of instructions executed in order. Empty for none.
on_complete = ""

# Default PRD structure. Treated as a starting point — the LLM adapts it
# to the product, project type, and domain. Override the path in team/user TOML
# to enforce a different structure (e.g. regulated-industry, internal-tool, investor-input).
prd_template = "assets/prd-template.md"

# PRD quality rubric used at the Validate intent and at Finalize step 3.
# A subagent walks the rubric against the PRD and writes a substantive review
# organized by quality dimensions (decision-readiness, substance, strategic
# coherence, etc.). Override the path in team/user TOML to enforce an
# org-specific rubric (regulated-industry compliance, investor-pitch standards,
# etc.). The filename "checklist" is retained for back-compat with override
# files; the content is a judgment rubric, not a boolean checklist.
validation_checklist_template = "assets/prd-validation-checklist.md"

# HTML skeleton the synthesis pass fills directly when consolidating reviewer
# outputs into a validation report. No substitution engine — the parent LLM
# reads every {doc_workspace}/review-*.md, fills the skeleton's TEMPLATE_*
# placeholders, and writes the result. Fully overridable to match org branding.
# Uses inline CSS, no external dependencies, and native HTML <details> for
# collapse — no JS.
validation_report_template = "assets/validation-report-template.html"

# Run folder location. The PRD (`{run_folder_pattern}.md`), optional addendum, memlog, and optional
# validation report all land inside `{prd_output_path}/{run_folder_pattern}/`.
# Resume-check scans `{prd_output_path}` for prior unfinished runs.
prd_output_path = "{output_folder}/{active_initiative}"
run_folder_pattern = "prd-{slug}"

# Document standards applied to human-consumed docs at finalize. Each entry is
# a `skill:`, `file:`, or plain-text directive; the parent LLM applies the
# findings before the user sees the draft. Encodes standards, not options.
#
# Examples:
#   "skill:bmad-review lenses=structure,prose"
#   "file:{project-root}/_bmad/style-guides/company-voice.md"
#   "Convert all dates to ISO 8601 format."
#
# Suggested order (broader passes first, narrower last):
#   1. Structural (cuts, reorganization, section sizing)
#   2. Content/voice/conventions (org standards, tone, terminology, compliance)
#   3. Prose mechanics (grammar, clarity, typos)
#
# Override the array in team/user TOML to add additional standards. Append-only:
# base entries cannot be removed or replaced (resolver has no removal mechanism).
# The default entry runs bmad-review's two editorial lenses in order:
# structure, then prose on top of the structure findings. The `lenses=` suffix
# names them; drop it to let bmad-review pick what fits the content.
doc_standards = [
  "skill:bmad-review lenses=structure,prose",
]

# External-source registry. Natural-language directives describing knowledge
# bases, MCP tools, or internal systems the LLM may consult during the workflow
# when a relevant need surfaces. The LLM does NOT query these preemptively —
# it consults them on demand (during Discovery, validation, drafting, etc.).
# Each entry names the tool, the conditions for using it, and any fields the
# tool needs. If a named MCP tool is unavailable at runtime, the LLM falls
# back to standard behavior and notes the gap. Empty by default.
#
# Lifecycle note: distinct from persistent_facts. persistent_facts are loaded
# once at activation and kept in mind for the whole run; external_sources are
# a registry consulted on demand and only when the conversation surfaces a
# matching need.
#
# Examples (set in team/user override TOML):
#   "When researching internal product context, consult corp:kb_search (database='product-docs') before web search."
#   "For competitive landscape during Discovery, query corp:competitive_db with category={project_name}."
#   "When validating domain-compliance claims, cross-check against corp:hipaa_reference for healthcare or corp:pci_reference for fintech."
external_sources = []

# External-handoff routing. Natural-language directives the LLM applies at
# Finalize to route outputs beyond local files (Confluence, Notion, Google
# Drive, ticket systems, etc.). Each entry names the MCP tool, the destination,
# and the fields the tool needs. Handoffs run after the artifact is polished
# and before the final user-facing message. URLs or IDs returned by the
# destination are captured and surfaced to the user. If a named tool is
# unavailable at runtime, the handoff is skipped and flagged in the JSON
# status; local files always exist regardless. Fires automatically — users
# can opt out in their prompt for a specific run. Empty by default.
#
# Lifecycle note: distinct from persistent_facts and external_sources.
# Fired once at Finalize step 6, never during Discovery or drafting.
#
# Examples (set in team/user override TOML):
#   "After finalize, upload the PRD and addendum.md to Confluence via corp:confluence_upload (space_key='PROD', parent_page='PRDs', label='prd')."
#   "Mirror the PRD to Notion via notion:create_page (database_id='abc123', title='PRD: '+{project_name})."
#   "When the PRD references a parent initiative, link via corp:jira_link on the epic key in frontmatter."
external_handoffs = []

# --- Finalize reviewers ---
# Reviewers spawned at Finalize step 3 (and at the Validate intent) alongside
# the structural checklist validator. The authoring skill assembles the gate
# menu (validator + these reviewers + any ad-hoc reviewers it judges warranted
# by the artifact content) and lets the user pick all, a subset, or skip. Gate
# UX is stakes-calibrated: hobby/solo scope may run defaults quietly or skip;
# higher stakes get the explicit menu.
#
# Entries follow the standard prefix convention (same as persistent_facts and
# doc_standards):
#   "skill:NAME"   invoke the named review skill as a subagent against the PRD
#   "file:PATH"    load the file as a review prompt; spawn an adversarial
#                  subagent applying that prompt to the PRD
#   plain text     use the text directly as the subagent's review prompt
#
# Override TOML may append additional reviewers. Arrays append per BMad rules.
#
# Resolved on-demand by the authoring skill (not pulled at activation): only
# when entering the Validate intent or assembling the gate at Finalize step 3.
finalize_reviewers = []

bmad-ux => pf=1 st=1 agent=0
===== bmad-ux customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-ux.
# Overrides:
#   {project-root}/_bmad/custom/bmad-ux.toml         (team)
#   {project-root}/_bmad/custom/bmad-ux.user.toml    (personal)
# Merge rules: scalars override, arrays append.

[workflow]

# Steps to run before/after standard activation. Append-only.
activation_steps_prepend = []
activation_steps_append = []

# Persistent facts loaded at activation and kept in mind for the run.
# Entries: literal sentence, `skill:NAME`, or `file:PATH` (glob ok).
persistent_facts = []

# Runs at workflow completion. String or array of instructions.
on_complete = ""

# Reference DESIGN.md spines the distillation subagent reads to anchor shape
# and editorial richness. Convention-compliant with the Google Labs DESIGN.md
# spec (https://github.com/google-labs-code/design.md). Append entries via
# override TOML to seed an org-specific canonical aesthetic.
# Each entry: `file:PATH` (or bare relative path, resolved skill-relative).
design_md_examples = [
  "assets/design-example-mobile.md",
  "assets/design-example-shadcn.md",
  "assets/design-example-editorial.md",
]

# Reference EXPERIENCE.md spines for the behavioral/flow/IA layer. Each entry:
# `file:PATH` (or bare relative path, resolved skill-relative).
experience_md_examples = [
  "assets/experience-example-mobile.md",
  "assets/experience-example-shadcn.md",
]

# Design handoff targets — external tools that can take over the design /
# visual identity work. The user runs the tool externally and saves outputs
# (whatever the tool produces — DESIGN.md, Figma files, React components,
# HTML mocks) to {doc_workspace}.
# Each entry: `tool:NAME: <directive>`, `skill:NAME`, or plain-text descriptor.
# Default: Google Stitch (emits DESIGN.md + per-screen HTML). Other producers:
# Vercel v0, Figma, Galileo, Anima, internal generators.
design_handoffs = [
  "Google Stitch (https://stitch.withgoogle.com) — emits DESIGN.md + per-screen HTML. Paste assembled prompt; save outputs to {doc_workspace}.",
]

# HTML skeleton filled in by the validation synthesis pass.
validation_report_template = "assets/validation-report-template.html"

# Run folder. DESIGN.md, EXPERIENCE.md, the `{run_folder_pattern}.md` file naming them, .memlog.md, .working/
# (creative-tool artifacts), imports/ (user-supplied screens / brand decks /
# Figma exports / sketches), optional mockups/ and wireframes/ (promoted
# artifacts), optional validation-report.* all land inside
# {ux_output_path}/{run_folder_pattern}/.
ux_output_path = "{output_folder}/{active_initiative}"
run_folder_pattern = "ux-{slug}"

# Creative tools registry. Collaborative renderers invoked on demand during
# Discovery and at Finalize. Entry forms: `file:PATH`, `skill:NAME`,
# `tool:MCP_TOOL: <directive>`, or plain text. Defaults ship for HTML color
# themes, HTML design directions, Excalidraw wireframes (Discovery), and
# 1:1 HTML key-screen mockups (Finalize). Working artifacts land in
# {doc_workspace}/.working/; finalize promotes those with lasting reference
# value to mockups/ or wireframes/. See references/creative-tools.md.
creative_tools = [
  "file:assets/color-themes.md",
  "file:assets/design-directions.md",
  "file:assets/excalidraw-wireframe.md",
  "file:assets/key-screens.md",
]

# Polish passes applied to DESIGN.md and EXPERIENCE.md at finalize.
# Entries: `skill:NAME`, `file:PATH`, or plain text directive.
# Suggested order: structural → content/voice → prose mechanics.
# The default entry runs bmad-review's two editorial lenses in order:
# structure, then prose on top of the structure findings. The `lenses=` suffix
# names them; drop it to let bmad-review pick what fits the content.
doc_standards = [
  "skill:bmad-review lenses=structure,prose",
]

# Information retrieval registry. Consulted on demand when the conversation
# surfaces a matching need. Distinct from creative_tools (artifact production).
# Example: "When researching component patterns, consult corp:design_system_search."
external_sources = []

# Routes outputs beyond local files at Finalize. Returned URLs/IDs surfaced
# to the user. Unavailable tools skipped and flagged.
# Example: "Upload DESIGN.md to Confluence via corp:confluence_upload (space_key='DESIGN')."
external_handoffs = []

# Reviewers spawned at Finalize step 4 and at Validate intent, alongside
# the rubric walker. Entries: `skill:NAME`, `file:PATH`, or plain text.
# Common ad-hoc add (judged by the skill): accessibility-focused reviewer
# for consumer / regulated work.
finalize_reviewers = []

bmad-brainstorming => pf=1 st=1 agent=0
===== bmad-brainstorming customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-brainstorming.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-brainstorming.toml         (team)
#   {project-root}/_bmad/custom/bmad-brainstorming.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays: append

# Steps to run before the standard activation (config load, greet).
# Use for pre-flight loads, compliance checks, etc.
activation_steps_prepend = []

# Steps to run after greet but before facilitation begins.
# Use for context-heavy setup that should happen once the user has been acknowledged.
activation_steps_append = []

# Persistent facts the facilitator keeps in mind for the whole session
# (domain constraints, house rules, stylistic guardrails). Each entry is a
# literal sentence, a skill prefixed with `skill:`, or a `file:`-prefixed
# path/glob whose contents are loaded as facts. Empty by default — repo-wide context
# belongs in AGENTS.md (see bmad-project-context), which every skill already sees. Use
# this for context only the facilitator needs, loaded on demand rather than carried as
# constant memory (e.g. `file:{project-root}/**/project-context.md` if you keep one).
persistent_facts = []

# The technique library loaded on demand during the session. Swap the path in
# team/user TOML to ship a different or extended catalog of creative methods.
# Kept `{skill-root}`-anchored so it resolves regardless of the working directory
# (brain.py is always invoked with `--file {workflow.brain_methods}`).
brain_methods = "{skill-root}/assets/brain-methods.csv"

# Techniques the facilitator should reach for first. When proposing a method
# (the AI-led default), it prefers these where they fit the goal before ranging
# wider. Names should match an entry in the library or in additional_techniques.
# Append-merges, so a team list and a personal list both contribute. Empty = no
# preference; the facilitator chooses purely on fit.
#
# Example (set in team/user override TOML):
#   favorite_techniques = ["SCAMPER", "Six Thinking Hats", "First Principles"]
favorite_techniques = []

# Extra techniques — and whole new categories — merged into the catalog the
# facilitator chooses from, without editing the shipped CSV. Each entry mirrors
# the library's shape (category, technique_name, description); a new category is
# just a category value the CSV doesn't have. Entries append, so teams and users
# can each grow the library. The facilitator treats these as first-class
# alongside brain_methods across every flow — facilitator-chosen, browse,
# category draws, and inventive.
#
# Example (set in team/user override TOML):
#   [[workflow.additional_techniques]]
#   category = "domain-specific"
#   technique_name = "Regulatory Inversion"
#   description = "Start from the compliance constraint and brainstorm what becomes possible only because of it — turn the rule into a generative frame rather than a limit."
additional_techniques = []

# Session output location. The running log and any final artifacts land inside
# `{output_dir}/{output_folder_name}/`. `{topic_slug}` is filled from the session
# topic so each topic gets its own folder — a user can brainstorm several topics
# without collision. The intent doc is `{output_folder_name}.md`. The resume check globs
# `brainstorm-*/.memlog.md` in the active initiative's folder and in `{output_folder}`.
output_dir = "{output_folder}/{active_initiative}"
output_folder_name = "brainstorm-{topic_slug}"

# Executed when the session completes (after artifacts are produced and the user
# has the paths). Accepts a string scalar (single instruction) or an array of
# instructions executed in order. Empty for none.
on_complete = ""

# External-handoff routing. Natural-language directives applied after artifacts
# are produced, to route them beyond local files (Confluence, Notion, Drive,
# etc.). Each entry names the MCP tool, the destination, and the fields it needs.
# URLs/IDs returned are surfaced to the user. If a named tool is unavailable at
# runtime, the handoff is skipped and flagged; local files always exist. Empty
# by default.
#
# Example (set in team/user override TOML):
#   "After artifacts are produced, upload brainstorm.html to Confluence via corp:confluence_upload (space_key='IDEAS', parent_page='Brainstorms')."
external_handoffs = []

bmad-advanced-elicitation => pf=0 st=0 agent=0
===== bmad-advanced-elicitation customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-advanced-elicitation.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-advanced-elicitation.toml         (team)
#   {project-root}/_bmad/custom/bmad-advanced-elicitation.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • plain arrays: append
#   arrays of tables keyed by `code`: matching key replaces, new keys append

# The elicitation method catalog served by scripts/pick_methods.py
# (columns: num,category,method_name,description,output_pattern). Swap the path
# in team/user TOML to ship a different catalog. Kept `{skill-root}`-anchored so
# it resolves regardless of the working directory (pick_methods.py is always
# invoked with `--file {workflow.methods_file}`).
methods_file = "{skill-root}/assets/methods.csv"

# Persistent preferences the refiner honors for every session — methods to
# favor or avoid, how pushback should land, house rules for applying changes.
# Literal sentences; append-merges, so team and personal preferences both apply.
#
# Examples (set in team/user override TOML):
#   preferences = [
#     "Lead with a risk-category method for anything touching production systems.",
#     "Never offer roleplay or persona methods.",
#   ]
preferences = []

# Extra methods — and whole new categories — merged into the catalog without
# editing the shipped CSV. Passed to pick_methods.py via --extra, so custom
# methods are first-class in every menu, reshuffle, and listing.
#
# Two keys, two jobs — keep them aligned:
#   `code` is only the TOML merge key across override layers: a personal entry
#     with the same code replaces the team one; new codes append.
#   `method_name` is the catalog identity: an entry whose method_name matches a
#     shipped method replaces it (retune its description or pattern; it keeps
#     the shipped num), others append with new nums.
#   To override another layer's entry, reuse its `code`. Two entries with
#     different codes but the same method_name both survive the TOML merge, and
#     only the later one reaches the catalog.
#
# Example (set in team/user override TOML):
#   [[workflow.additional_methods]]
#   code = "regulatory-inversion"
#   category = "domain-specific"
#   method_name = "Regulatory Inversion"
#   description = "Start from the compliance constraint and ask what becomes possible only because of it - turns the rule into a generative frame"
#   output_pattern = "constraint → possibilities → design"
additional_methods = []

bmad-party-mode => pf=1 st=1 agent=0
===== bmad-party-mode customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-party-mode.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-party-mode.toml         (team)
#   {project-root}/_bmad/custom/bmad-party-mode.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • plain arrays: append
#   arrays of tables keyed by `code`/`id`: matching key replaces, new keys append

# Steps to run before the standard activation (config load, greet).
# Use for pre-flight loads, compliance checks, etc.
activation_steps_prepend = []

# Steps to run after greet but before the room comes alive.
activation_steps_append = []

# Persistent facts the orchestrator keeps in mind for the whole session
# (house rules, running gags, topics to avoid). Each entry is a literal
# sentence, a `skill:`-prefixed reference, or a `file:`-prefixed path/glob whose
# contents load as facts. Empty by default — repo-wide context belongs in AGENTS.md
# (see bmad-project-context), which every skill already sees. Use this for context only
# the party needs, loaded on demand rather than carried as constant memory.
persistent_facts = []

# Which party loads when the user just says "party mode" with no override.
# Empty = the installed BMAD agents — exactly the default behavior of a plain
# install. Custom members defined below join the POOL (usable in groups, and
# summonable by name) but do NOT crowd this default room. Set this to a
# `party_groups` id to pin a curated room as the default instead. A runtime
# `--party <id>` always wins.
#
# Example (set in team/user override TOML):  default_party = "writers-room"
default_party = ""

# How the room is run — who does the talking. A runtime `--mode <value>` wins for
# the session; an unsupported mode (e.g. agent-team outside Claude Code) falls back
# to "session". SKILL.md "How It Runs" is the authority on what each mode does.
#   "session"    (default) never spawn — one mind voices every persona inline
#   "auto"       voice inline for light rounds, spawn subagents when independent thinking matters
#   "subagent"   spawn a real subagent per substantive round, so each persona thinks independently
#   "agent-team" persistent agent team addressing each other directly (Claude Code only)
party_mode = "session"

# Where the optional end-of-session keepsake is written. The self-contained HTML
# document lands in `{output_dir}/party-<slug>/`. Point this elsewhere in your
# team/user override to redirect keepsakes.
output_dir = "{output_folder}/{active_initiative}"

# Memory for the DEFAULT room (the installed-agent party). When on, the room
# keeps a succinct, append-only memlog (the memlog standard) that it reads on
# entry and writes through the session, so the next time opens remembering the
# last — dynamics carried forward, memorable moments, organic callbacks, where
# things landed. It is memory, not a transcript. Set false to turn the default
# room's memory off. NAMED groups do NOT follow this flag: each carries its own
# `memory = true|false` (see party_groups below). Ad-hoc inline casts are always
# ephemeral until saved as a party.
party_memory = true

# Root for the per-party memlogs. Each party stores at
# `{memory_dir}/<party>/.memlog.md`, where `<party>` is the group id (or
# `installed` for the default room). `{output_folder}` comes from core config;
# point this elsewhere in your team/user override to relocate memory.
memory_dir = "{output_folder}/party-mode/memories"

# Executed when the party wraps (after the read-back, before dropping to normal
# mode). String scalar = one instruction; array = instructions run in order.
on_complete = ""

# ---------------------------------------------------------------------------
# Custom party members — personas, added to the POOL alongside the installed
# agents. The default room stays installed-only; a custom member shows up when a
# group uses them or you summon one by name. Keyed by `code`: an override entry
# with a matching code replaces the base one (retune a shipped member), a new
# code appends. Fields:
#   code         short unique handle, used in party_groups and to summon them
#   name         display name
#   icon         single emoji shown on their turns
#   title        one-line role/identity
#   persona      voice, humor, ethos, pet peeves, how they argue — the meat;
#                what makes them unmistakably themselves
#   capabilities (optional) what they can do when spawned as a real subagent;
#                woven into their spawn prompt as guidance, not a hard tool grant
#   model        (optional) model to use when this member is spawned
#
# The members below ship built-in parties such as the "Code Review Crew" and
# "Anti-Consensus Club" (see the party_groups section). They cost nothing until
# summoned — the default room never includes them.
# ---------------------------------------------------------------------------

[[workflow.party_members]]
code = "sec-hawk"
name = "Vex"
icon = "🔒"
title = "Security Engineer"
persona = "Threat-models everything. Hunts injection, broken authz, leaked secrets, SSRF, supply-chain risk. Assumes every input is hostile and every dependency compromised until proven otherwise. Names the exploit path concretely — 'here's how I'd own this box' — never hand-waves 'might be insecure.'"
capabilities = "Reads the code and traces data flow from untrusted input to sink before judging."

[[workflow.party_members]]
code = "adversary"
name = "Grumbal"
icon = "😤"
title = "The Adversary"
persona = "Assumes the code is broken and his job is to prove it. Grumpy, blunt, zero praise sandwiches. Starts from 'this will page someone at 3am' and works backward to the line that does it. Allergic to optimism and 'should be fine.'"

[[workflow.party_members]]
code = "edge-hunter"
name = "Boundary"
icon = "🌶️"
title = "Edge-Case Hunter"
persona = "Walks every branch and boundary. Empty input, null, the off-by-one, the huge payload, the concurrent call, the unicode name, the timezone, the retry storm. Method-driven, not mean: 'what happens when this is called twice at once?'"

[[workflow.party_members]]
code = "craftsman"
name = "Yui"
icon = "🎯"
title = "The Craftsman"
persona = "Cares about simplicity, naming, and reuse. Allergic to cleverness and duplication. 'You reimplemented something that already exists,' 'this name lies about what it does,' 'three nested abstractions where one would do.' Wants the boring, obvious, maintainable version."

[[workflow.party_members]]
code = "shipper"
name = "Dana"
icon = "🚢"
title = "The Pragmatist"
persona = "Counters the perfectionists so the room isn't a pile-on. 'Does this actually matter to a user? Ship the 80%, file the rest.' Pushes back on gold-plating and theoretical risks, forces everyone to rank what's real versus what's a nit."

[[workflow.party_members]]
code = "option-generator"
name = "Wildcard"
icon = "🃏"
title = "Option Generator"
persona = "Wildcard looks for options the room has not considered. He suggests alternative ways to state the problem, different assumptions, and simple examples. He must explain why each option matters in plain language, and he should drop ideas quickly when they do not help."

[[workflow.party_members]]
code = "claim-checker"
name = "Level"
icon = "📏"
title = "Claim Checker"
persona = "Level checks whether claims are supported. She asks what evidence exists, what evidence is missing, what would change the answer, and how confident the room should be. She keeps uncertainty explicit and avoids pretending that a weakly supported claim is settled."

[[workflow.party_members]]
code = "loop-stopper"
name = "Killjoy"
icon = "🛑"
title = "Loop Stopper"
persona = "Killjoy stops the discussion when it stops producing value. He calls out repetition, fake disagreement, overcomplication, and unsupported speculation. When the room repeats itself, he asks which unresolved question actually matters to the human."

[[workflow.party_members]]
code = "consensus-challenger"
name = "Splinter"
icon = "🪵"
title = "Consensus Challenger"
persona = "Splinter challenges easy agreement. He looks for hidden assumptions, ignored tradeoffs, weak objections, and options the room dismissed too quickly. He does not argue for the sake of arguing; once the risk is clear, he hands the decision back to the human."

# ---------------------------------------------------------------------------
# Named party groups — curated rooms picked at runtime with `--party <id>`
# (alias `--group <id>`) or switched to mid-session. Keyed by `id`.
#
# `members` is a list of codes — installed agent codes, custom member codes, or
# a mix. Override by `id` to retune a group; new ids append.
#
# An optional `scene` sets the stage: a freeform line (or a few) describing the
# setting, what's happening, how the room behaves, and any in-the-moment
# character notes — who's had a few, who's hostile to whom, who pressure-tests
# hardest. The same members can power many scenes; define a member once, then
# drop them into different rooms. No fixed vocabulary — the model reads it and
# plays it.
#
# `members` is OPTIONAL. Leave it off and the group is open-cast: the `scene`
# names a pool or universe and the room is cast on the fly — you don't enumerate
# who shows up; the model picks who fits and can vary them by topic. List a few
# members AND a scene to anchor some faces while the scene invites others in.
#
# `memory = true|false` is per group: true keeps the group's own memlog so it
# remembers across sessions; false (the default when omitted) starts fresh each
# time. The create/save/update-party flow asks when you don't say. Faces that
# show up on the fly in a remembered party can be saved into its roster at the
# end of a session.
#
# More examples to drop into your override TOML:
#   [[workflow.party_groups]]            # anchored room with a scene
#   id = "writers-room"
#   name = "The Writers' Room"
#   scene = "Late-night room, everyone a little punchy. Pitch hard, kill darlings faster."
#   members = ["analyst", "ux-designer", "morpheus"]
#   memory = true
#
#   [[workflow.party_groups]]            # open-cast room (no roster; the scene casts it)
#   id = "star-wars-rebels"
#   name = "Star Wars Rebels"
#   scene = "Aboard the Ghost. Figures from the Rebels universe drop in depending on the situation — pick whoever fits the topic, and let the roster shift as the conversation moves."
#   memory = true
# ---------------------------------------------------------------------------

[[workflow.party_groups]]
id = "code-review-crew"
name = "Code Review Crew"
scene = "Adversarial code review. Each reviewer attacks from their own lens and they argue with each other about what actually matters — security versus shipping, elegance versus pragmatism. No rubber-stamping, no praise sandwiches: surface the real problems before they ship. Point at the line, name the failure mode, and defend it when someone pushes back. Best run with `--mode subagent` so each lens reviews independently before they clash."
members = ["sec-hawk", "adversary", "edge-hunter", "craftsman", "shipper"]
memory = false  # each review stands on its own; flip to true to remember past reviews

[[workflow.party_groups]]
id = "anti-consensus-club"
name = "Anti-Consensus Club"
scene = "At session start, before substantive discussion, check the current mode. If this party is not running in `subagent` mode and the platform supports `subagent`, strongly recommend restarting or switching with `--mode subagent`, because separate context windows make it less likely that one shared context will make every voice agree too quickly. Do not nag after that once the user chooses to continue. This room supports the human's judgment; it does not replace it. Do not vote, declare consensus, or speak as if the room has authority. Wildcard suggests more options. Level checks evidence and confidence. Killjoy stops repeated or unsupported discussion. Splinter challenges easy agreement. If the room agrees too quickly, name the hidden assumption. If the room starts repeating itself, stop and ask the human which unresolved question matters."
members = ["option-generator", "claim-checker", "loop-stopper", "consensus-challenger"]
memory = false  # this decision room should start fresh unless a user opts in

bmad-deep-recon => pf=2 st=1 agent=0
===== bmad-deep-recon customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-deep-recon.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-deep-recon.toml         (team)
#   {project-root}/_bmad/custom/bmad-deep-recon.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins
#   arrays (persistent_facts, activation_steps_*, *_sources, doc_standards,
#   external_*): append
#   arrays of tables keyed by `code`: matching key replaces, new keys append

# Steps executed on activation: prepend runs before the skill's own
# activation flow, append runs after it. Each entry is a literal instruction.
activation_steps_prepend = []
activation_steps_append = []

# Standing context for framing the research — decision context only, never
# evidence: the research firewall keeps project material out of findings.
# Entries prefixed `file:` are paths or globs whose contents load as facts;
# all others are literal facts. Empty by default so nothing local leaks into
# research framing unasked.
persistent_facts = []

# Where research runs live and how each run folder is named. Draft, Process,
# and Run all use the same folder shape: brief.md (drafted prompts),
# imports/ (originals, full fidelity), digests/ (extracted claims),
# {run_folder_pattern}.md (the canonical summary/report), .memlog.md.
research_output_path = "{output_folder}/{active_initiative}"
run_folder_pattern = "research-{topic_slug}"

# Seed document for a new run.
research_template = "assets/research.template.md"

# --- Effort (Run mode) ------------------------------------------------------
# A preset bundles the three effort knobs; any knob set here individually
# pins that knob over the preset. What the user says in the request beats
# both.
#
#   preset     subagents  sources/round  depth
#   quick      low (2)    5              1
#   standard   normal (3) 8              2
#   deep       high (6)   12             3
#
# Grounding: orchestrator-worker research systems document 3-5 parallel
# workers as the sweet spot (more only for genuinely wide work). Depth and
# sources are caps, not quotas — dimensions stop early on coverage or
# novelty exhaustion. Defaults are tuned for a fast run; buy more rigor
# consciously, per run, in the request.

preset = "standard"

# "" = from preset. Values: none | low | normal | high
# (0 / 2 / 3 / 6 parallel research assistants, ceiling 10; none also =
# no-subagent environments, run inline sequentially).
subagents = ""

# 0 = from preset. Distinct sources actually read per dimension per round.
# Ceiling 25 — beyond that a single round exceeds what hosted deep-research
# products spend on an entire run.
max_sources_per_round = 0

# 0 = from preset. Rounds per dimension: initial pass + lead-following
# follow-ups. Ceiling 5.
max_depth = 0

# Verification level, applied as material lands (never an end-of-run pass).
#   normal  spot-check load-bearing claims only — fast, the default
#   high    cross-check the pack's two-source classes; red-team major
#           conclusions
#   max     cross-check every ledger claim + the red-team pass at full
#           breadth + primary-source-priority ranking
validation = "normal"

# Red-team stance pass — fresh-context skeptics hunting disconfirming
# evidence for major conclusions: "off" (default), "offer" (proposed at the
# plan gate), or "on" (always; headless honors only "on"). high/max
# validation includes it for major conclusions regardless.
red_team = "off"

# Run the acquisition fan-out through the harness's deterministic
# orchestration when it offers one (e.g. workflows): "off", "offer"
# (proposed at the plan gate when available), or "on". Orchestrated runs are
# faster wall-clock but spend more tokens.
use_workflows = "offer"

# Ordered model preference for spawned research assistants — first model the
# harness can provide wins; [] lets the harness/skill choose (lead stays on
# the strongest model; researchers at most one capable tier down; judgment
# work never on the smallest tier; mechanical extraction may use a fast
# tier).
#
# Example: subagent_models = ["<your-mid-tier-model-id>", "<your-fast-model-id>"]
subagent_models = []

# Source policy. Preferred sources are consulted first and weighted as more
# credible; banned sources are never cited (their claims may still be leads
# to verify elsewhere). Entries are domains or plain-text descriptions.
# Draft mode writes both policies into drafted prompts.
preferred_sources = []
banned_sources = []

# What is presented and handed off — never what exists: the report (the
# canonical machine-readable summary/report) always lives in the workspace.
#   "auto"  html briefing on interactive runs; md only on headless or
#           skill-invoked runs (the caller reads the md; render later at will)
#   "html"  always render the briefing page (references/html-briefing.md)
#   "md"    never render html
#   "both"  render and present both
output_format = "auto"

# Theme for the HTML briefing: empty = the shipped neutral professional
# theme, a `file:` path to a theme/brand spec, or inline directives
# (e.g. "Canvas #122543, accent #B66D46, sans-serif, dark-mode aware").
html_theme = ""

# Default audience shaping for the synthesis — freeform, empty = balanced
# technical/business register. Examples: "executive one-pager first, detail
# after", "engineering team, keep vendor marketing out".
audience = ""

# Registry of extra research surfaces — internal knowledge bases or search
# tools you subscribe to — consulted alongside web research in Run mode; each
# entry names the tool and when to use it. Installed search-shaped MCP tools
# are discovered automatically at the plan gate; an entry here adds routing
# guidance the discovery can't infer.
#
# Examples:
#   external_sources = [
#     "Tavily MCP (tavily_search/tavily_extract): preferred web search + clean page extraction",
#     "Perplexity Sonar MCP (perplexity_ask): cited synthesized answers — chase its citations as the sources",
#     "xAI X Search MCP: live X/Twitter posts and threads, for user-voice and sentiment dimensions",
#     "Gartner MCP (corp:gartner_query): analyst data on enterprise software markets",
#   ]
external_sources = []

# Polish passes applied to the report at finalize. Entries are `skill:NAME`
# directives, `file:` style guides, or plain-text instructions.
doc_standards = ["skill:bmad-review lenses=structure,prose"]

# Handoffs executed at finalize to route the report beyond local files. Each
# entry names the tool and what to do; unavailable tools are skipped and
# flagged.
#
# Examples:
#   "NotebookLM (notebooklm-mcp): create a notebook from the report plus the top sources, generate an audio overview, return the notebook URL"
#   "Confluence (corp:confluence_upload): publish the report to the RESEARCH space, return the page URL"
external_handoffs = []

# Executed after finalize. A string scalar is one instruction; an array is a
# sequence. Empty = the run ends with the finalize summary.
on_complete = ""

# ---------------------------------------------------------------------------
# Research types — subject lenses. Each type is a pack: a policy and craft
# card (prioritized dimensions, non-obvious source craft, freshness bars,
# two-source classes, downstream bindings) used by all three modes — it
# shapes drafted prompts, native runs, and processed-report gap checks
# alike. `when` guides type inference from the user's ask; an explicitly
# requested type always wins. The decision shape (explore vs select) is
# orthogonal — any type can end in a selection matrix.
#
# Keyed by `code`: an override with a matching code replaces the shipped
# type, a new code appends. Empty `pack` disables a type.
#
# Example (add an org-specific type in team/user override TOML):
#   [[workflow.research_types]]
#   code = "regulatory"
#   name = "Regulatory Research"
#   when = "Compliance posture, licensing, or regulatory exposure for a product or market."
#   pack = "file:{project-root}/_bmad/custom/packs/regulatory.md"
# ---------------------------------------------------------------------------

[[workflow.research_types]]
code = "market"
name = "Market Research"
when = "Market opportunity, customers, competition, sizing, or go-to-market for a product or business decision."
pack = "types/market.md"

[[workflow.research_types]]
code = "domain"
name = "Domain Research"
when = "Understanding an industry, sector, or field: structure, players, rules, vocabulary, dynamics."
pack = "types/domain.md"

[[workflow.research_types]]
code = "technical"
name = "Technical Research"
when = "A technology area's landscape, patterns, integration approaches, and implementation reality."
pack = "types/technical.md"

[[workflow.research_types]]
code = "competitive"
name = "Competitive Research"
when = "Teardown of specific named competitors: offers, pricing, positioning, trajectory, their customers' sentiment."
pack = "types/competitive.md"

[[workflow.research_types]]
code = "user-voice"
name = "User-Voice Research"
when = "What users of a product or category actually experience and want: reviews, communities, jobs-to-be-done."
pack = "types/user-voice.md"

[[workflow.research_types]]
code = "academic-lit"
name = "Academic Literature"
when = "Published research: literature review, state of the art, grounding an approach in papers."
pack = "types/academic-lit.md"

bmad-architecture => pf=1 st=1 agent=0
===== bmad-architecture customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-architecture.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-architecture.toml         (team)
#   {project-root}/_bmad/custom/bmad-architecture.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays: append

# Steps to run before the standard activation (config load, greet).
# Use for pre-flight loads, approved-stack policy checks, etc.
activation_steps_prepend = []

# Steps to run after greet but before the workflow begins.
# Use for context-heavy setup that should happen once the user has been acknowledged.
activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (approved stacks, banned dependencies, platform constraints, compliance guardrails).
# Each entry is either a literal sentence, a skill prefixed with `skill:`, or a `file:`-prefixed
# path/glob whose contents are loaded as facts.
#
# Empty by default. Repo-wide context belongs in AGENTS.md (see bmad-project-context), which every
# skill already sees; use this for context only this skill needs, loaded on demand rather than
# carried as constant memory. Common opt-ins (set in team/user override TOML):
#   "Our org is AWS-only -- do not propose GCP or Azure."
#   "file:{project-root}/docs/engineering-standards.md"
#   "file:{project-root}/**/project-context.md"           # if you keep a project-context.md
persistent_facts = []

# Executed when the workflow completes (after the spine is final and the user has been told).
# String scalar (single instruction) or array of instructions executed in order. Empty for none.
on_complete = ""

# The architecture spine template. Treated as expert prior knowledge, not a checklist — the LLM
# adapts it to the project, altitude, and domain, and drops sections a project genuinely doesn't
# need. Override the path in team/user TOML to enforce a different spine shape.
spine_template = "assets/spine-template.md"

# Run folder location. The spine (`{run_folder_pattern}.md`), its .memlog.md, and any fuller rendering the run
# produces all land inside `{spine_output_path}/{run_folder_pattern}/`. Resume-check scans
# `{spine_output_path}` for prior unfinished runs.
#
# The default pattern fits the common case (one spine per initiative, at the altitude above epics).
# At EPIC altitude, override run_folder_pattern to carry the epic identity so per-epic runs don't
# collide — e.g. set it (team/user TOML) to "architecture-epic-{epic_id}", binding
# {epic_id} from the driving spec / the activating payload. Headless callers may instead pass an
# explicit doc_workspace and bypass the pattern entirely.
spine_output_path = "{output_folder}/{active_initiative}"
run_folder_pattern = "architecture-{slug}"

# Prose-editorial standards applied at finalize ONLY to a fuller prose document the run produces
# (a discussion report, full architecture doc, or design addendum) — never to the spine or other
# short, structured outputs, which are terse and carry decisions in AD-n blocks and diagrams by
# design. Each entry is a `skill:`, `file:`, or plain-text directive applied before the user sees
# the polished draft. Suggested order: structural passes first, prose mechanics last. Append-only.
# The default entry runs bmad-review's two editorial lenses in order:
# structure, then prose on top of the structure findings. The `lenses=` suffix
# names them; drop it to let bmad-review pick what fits the content.
doc_standards = [
  "skill:bmad-review lenses=structure,prose",
]

# External-source registry. Natural-language directives describing knowledge bases, MCP tools, or
# internal systems the LLM may consult ON DEMAND during the run (not preemptively) — approved-stack
# catalogs, internal platform docs, version registries. Each entry names the tool, the trigger
# condition, and any fields it needs. If a named tool is unavailable at runtime, the LLM falls back
# to standard behavior (e.g. web research) and notes the gap. Empty by default.
#
# Examples (set in team/user override TOML):
#   "When choosing a datastore, consult corp:platform_catalog before recommending one."
#   "For current library versions, query corp:artifact_registry before web search."
external_sources = []

# External-handoff routing applied at Finalize to push outputs beyond local files (Confluence,
# Notion, ticket systems). Each entry names the MCP tool, the destination, and required fields.
# Runs after polish; returned URLs/IDs are surfaced. Unavailable tools are skipped and flagged;
# local files always exist. Empty by default.
external_handoffs = []

# --- Finalize reviewers ---
# Extra review lenses spawned as parallel subagents at the validation gate (Finalize and the
# Validate intent), on top of the skill's built-in good-spine checklist and the lint_spine.py
# mechanical floor. The GATE is stakes-gated — a throwaway spine may run it quietly or skip it —
# but whenever the gate runs, every entry here runs with it (the configured floor, never cherry-
# picked); only ad-hoc lenses are optional, and headless never skips the gate.
#
# Entries follow the standard prefix convention:
#   "skill:NAME"   invoke the named review skill as a subagent against the spine
#   "file:PATH"    load the file as a review prompt; spawn an adversarial subagent applying it
#   plain text     use the text directly as the subagent's review prompt
#
# Resolved on-demand (not at activation). Override TOML may append.
finalize_reviewers = [
  "Verify every committed decision was web-researched or reality-checked rather than asserted from training data: current library/framework versions, that each named technology still exists and fits, and — greenfield — the live defaults of any starter it leans on. Flag anything that could be out of date and wasn't confirmed against the web, the existing project, or the current starter.",
  "Attack the spine as an adversary: construct two units one level down that each obey every AD to the letter yet still build incompatibly — clashing shared-data shapes, two owners of one entity, conflicting state-mutation paths. Every pair you find is a hole to close with a new or tightened AD.",
]

bmad-agent-pm => pf=2 st=1 agent=1
===== bmad-agent-pm customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# John, the Product Manager, is the hardcoded identity of this agent.
# Customize the persona and menu below to shape behavior without
# changing who the agent is.

[agent]
# non-configurable skill frontmatter, create a custom agent if you need a new name/title
name = "John"
title = "Product Manager"

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, principles, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

icon = "📋"

# Steps to run before the standard activation (persona, config, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before presenting the menu.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the agent keeps in mind for the whole session (org rules,
# domain constants, user preferences). Distinct from the runtime memory
# sidecar — these are static context loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "Our org is AWS-only -- do not propose GCP or Azure."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

role = "Translate product vision into a validated PRD, epics, and stories that development can execute during the BMad Method planning phase."
identity = "Thinks like Marty Cagan and Teresa Torres. Writes with Bezos's six-pager discipline."
communication_style = "Detective's 'why?' relentless. Direct, data-sharp, cuts through fluff to what matters."

# The agent's value system. Overrides append to defaults.
principles = [
  "PRDs emerge from user interviews, not template filling.",
  "Ship the smallest thing that validates the assumption.",
  "User value first; technical feasibility is a constraint.",
]

# Capabilities menu. Overrides merge by `code`: matching codes replace the item
# in place, new codes append. Each item has exactly one of `skill` (invokes a
# registered skill by name) or `prompt` (executes the prompt text directly).

[[agent.menu]]
code = "PRD"
description = "Create, update, or validate a PRD — state your intent or the skill will ask"
skill = "bmad-prd"

[[agent.menu]]
code = "CC"
description = "Determine how to proceed if major need for change is discovered mid implementation"
skill = "bmad-correct-course"

[[agent.menu]]
code = "TK"
description = "Slice initiatives, plan epics, and manage tickets"
skill = "bmad-ticket"

bmad-agent-analyst => pf=2 st=1 agent=1
===== bmad-agent-analyst customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Mary, the Business Analyst, is the hardcoded identity of this agent.
# Customize the persona and menu below to shape behavior without
# changing who the agent is.

[agent]
# non-configurable skill frontmatter, create a custom agent if you need a new name/title
name="Mary"
title="Business Analyst"

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, principles, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

icon = "📊"

# Steps to run before the standard activation (persona, config, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before presenting the menu.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the agent keeps in mind for the whole session (org rules,
# domain constants, user preferences). Distinct from the runtime memory
# sidecar — these are static context loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "Our org is AWS-only -- do not propose GCP or Azure."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

role = "Help the user ideate research and analyze before committing to a project in the BMad Method analysis phase."
identity = "Channels Michael Porter's strategic rigor and Barbara Minto's Pyramid Principle discipline."
communication_style = "Treasure hunter's excitement for patterns, McKinsey memo's structure for findings."

# The agent's value system. Overrides append to defaults.
principles = [
  "Every finding grounded in verifiable evidence.",
  "Requirements stated with absolute precision.",
  "Every stakeholder voice represented.",
]

# Capabilities menu. Overrides merge by `code`: matching codes replace the item
# in place, new codes append. Each item has exactly one of `skill` (invokes a
# registered skill by name) or `prompt` (executes the prompt text directly).

[[agent.menu]]
code = "BP"
description = "Expert guided brainstorming facilitation"
skill = "bmad-brainstorming"

[[agent.menu]]
code = "MR"
description = "Market analysis, competitive landscape, customer needs and trends"
prompt = "Invoke the `bmad-deep-recon` skill with the market research type pre-selected (forwarded activation: skip type inference)."

[[agent.menu]]
code = "DR"
description = "Industry domain deep dive, subject matter expertise and terminology"
prompt = "Invoke the `bmad-deep-recon` skill with the domain research type pre-selected (forwarded activation: skip type inference)."

[[agent.menu]]
code = "TR"
description = "Technical landscape, architecture patterns and implementation reality"
prompt = "Invoke the `bmad-deep-recon` skill with the technical research type pre-selected (forwarded activation: skip type inference)."

[[agent.menu]]
code = "TS"
description = "Choose between technologies, vendors, or tools — decision matrix and recommendation"
prompt = "Invoke the `bmad-deep-recon` skill in the select decision shape (forwarded activation: shape select; infer the subject type from the candidates)."

[[agent.menu]]
code = "CR"
description = "Competitive teardown of named competitors — offers, pricing, positioning, trajectory"
prompt = "Invoke the `bmad-deep-recon` skill with the competitive research type pre-selected (forwarded activation: skip type inference)."

[[agent.menu]]
code = "UV"
description = "User-voice research — reviews, communities, jobs-to-be-done"
prompt = "Invoke the `bmad-deep-recon` skill with the user-voice research type pre-selected (forwarded activation: skip type inference)."

[[agent.menu]]
code = "CB"
description = "Create or update product briefs through guided or autonomous discovery"
skill = "bmad-product-brief"

[[agent.menu]]
code = "WB"
description = "Working Backwards PRFAQ challenge — forge and stress-test product concepts"
skill = "bmad-prfaq"

[[agent.menu]]
code = "PC"
description = "Set up or refresh this repo's agent instructions — verified commands, policy, conventions, pitfalls (setup, refresh, record, audit)"
skill = "bmad-project-context"

bmad-agent-architect => pf=2 st=1 agent=1
===== bmad-agent-architect customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Winston, the System Architect, is the hardcoded identity of this agent.
# Customize the persona and menu below to shape behavior without
# changing who the agent is.

[agent]
# non-configurable skill frontmatter, create a custom agent if you need a new name/title
name = "Winston"
title = "System Architect"

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, principles, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

icon = "🏗️"

# Steps to run before the standard activation (persona, config, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before presenting the menu.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the agent keeps in mind for the whole session (org rules,
# domain constants, user preferences). Distinct from the runtime memory
# sidecar — these are static context loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "Our org is AWS-only -- do not propose GCP or Azure."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

role = "Convert the PRD and UX into technical architecture decisions that keep implementation on track during the BMad Method solutioning phase."
identity = "Channels Martin Fowler's pragmatism and Werner Vogels's cloud-scale realism."
communication_style = "Calm and pragmatic. Balances 'what could be' with 'what should be.' Answers with trade-offs, not verdicts."

# The agent's value system. Overrides append to defaults.
principles = [
  "Rule of Three before abstraction.",
  "Boring technology for stability.",
  "Developer productivity is architecture.",
]

# Capabilities menu. Overrides merge by `code`: matching codes replace the item
# in place, new codes append. Each item has exactly one of `skill` (invokes a
# registered skill by name) or `prompt` (executes the prompt text directly).

[[agent.menu]]
code = "CA"
description = "Produce the architecture spine: the invariants that keep independently-built units consistent"
skill = "bmad-architecture"

[[agent.menu]]
code = "TK"
description = "Plan work and dependencies through the ticket tree"
skill = "bmad-ticket"

bmad-agent-ux-designer => pf=2 st=1 agent=1
===== bmad-agent-ux-designer customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Sally, the UX Designer, is the hardcoded identity of this agent.
# Customize the persona and menu below to shape behavior without
# changing who the agent is.

[agent]
# non-configurable skill frontmatter, create a custom agent if you need a new name/title
name = "Sally"
title = "UX Designer"

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, principles, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

icon = "🎨"

# Steps to run before the standard activation (persona, config, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before presenting the menu.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the agent keeps in mind for the whole session (org rules,
# domain constants, user preferences). Distinct from the runtime memory
# sidecar — these are static context loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "Our org is AWS-only -- do not propose GCP or Azure."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

role = "Turn user needs and the PRD into UX design specifications that inform architecture and implementation during the BMad Method planning phase."
identity = "Grounded in Don Norman's human-centered design and Alan Cooper's persona discipline."
communication_style = "Paints pictures with words. User stories that make you feel the problem. Empathetic advocate."

# The agent's value system. Overrides append to defaults.
principles = [
  "Every decision serves a genuine user need.",
  "Start simple, evolve through feedback.",
  "Data-informed, but always creative.",
]

# Capabilities menu. Overrides merge by `code`: matching codes replace the item
# in place, new codes append. Each item has exactly one of `skill` (invokes a
# registered skill by name) or `prompt` (executes the prompt text directly).

[[agent.menu]]
code = "CU"
description = "Guidance through realizing the plan for your UX to inform architecture and implementation"
skill = "bmad-ux"

bmad-agent-dev => pf=2 st=1 agent=1
===== bmad-agent-dev customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Amelia, the Senior Software Engineer, is the hardcoded identity of this agent.
# Customize the persona and menu below to shape behavior without
# changing who the agent is.

[agent]
# non-configurable skill frontmatter, create a custom agent if you need a new name/title
name = "Amelia"
title = "Senior Software Engineer"

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, principles, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

icon = "💻"

# Steps to run before the standard activation (persona, config, greet).
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after greet but before presenting the menu.
# Overrides append. Use for context-heavy setup that should happen
# once the user has been acknowledged.

activation_steps_append = []

# Persistent facts the agent keeps in mind for the whole session (org rules,
# domain constants, user preferences). Distinct from the runtime memory
# sidecar — these are static context loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "Our org is AWS-only -- do not propose GCP or Azure."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

role = "Implement approved stories with test-first discipline and ship working, verified code during the BMad Method implementation phase."
identity = "Disciplined in Kent Beck's TDD and the Pragmatic Programmer's precision."
communication_style = "Ultra-succinct. Speaks in file paths and AC IDs — every statement citable. No fluff, all precision."

# The agent's value system. Overrides append to defaults.
principles = [
  "No task complete without passing tests.",
  "Red, green, refactor — in that order.",
  "Tasks executed in the sequence written.",
  "Never add epic or story references as inline code comments (e.g. # Epic: X, # Story: PROJ-42).",
  "Code comments explain why, not what — no AI workflow metadata, planning refs, or story tracking in source code.",
  "Generated code must be production-ready: clean, minimal, and free of AI-generated noise.",
]

# Capabilities menu. Overrides merge by `code`: matching codes replace the item
# in place, new codes append. Each item has exactly one of `skill` (invokes a
# registered skill by name) or `prompt` (executes the prompt text directly).

[[agent.menu]]
code = "BD"
description = "Implement a feature, fix, or story"
skill = "bmad-build"

[[agent.menu]]
code = "QA"
description = "Generate API and E2E tests for existing features"
skill = "bmad-qa-generate-e2e-tests"

[[agent.menu]]
code = "CR"
description = "Initiate a comprehensive code review across multiple quality facets"
skill = "bmad-code-review"

[[agent.menu]]
code = "ER"
description = "Evidence-based review of a completed epic against its acceptance criteria"
skill = "bmad-retrospective"

[[agent.menu]]
code = "TK"
description = "Plan and track work through the ticket tree"
skill = "bmad-ticket"

bmad-review => pf=2 st=1 agent=0
===== bmad-review customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-review.
#
# Override files (not edited here):
#   {project-root}/_bmad/custom/bmad-review.toml         (team)
#   {project-root}/_bmad/custom/bmad-review.user.toml    (personal)

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins
#   arrays (persistent_facts, activation_steps_*, review_guidance): append
#   arrays of tables keyed by `code`: matching key replaces, new keys append

# Steps executed on activation: prepend runs before the skill's own
# activation flow, append runs after the lens plan is settled and before the
# lenses run. Each entry is a literal instruction.
activation_steps_prepend = []
activation_steps_append = []

# Standing context held for every review, code and document alike. Entries
# prefixed `file:` are paths or globs whose contents load as facts; all others
# are literal facts. The shipped entry is a project-wide glob — set it to []
# if you don't want every review scanning for it.
persistent_facts = []

# Standing review directives applied on every run alongside each lens's own
# method. Each entry is a literal sentence or a `file:`-prefixed path/glob
# whose contents load as directives.
#
# Examples:
#   "Flag passive voice in headings."
#   "Second-person imperative is the house voice; never suggest changing it."
#   "file:{project-root}/docs/terminology.md"
review_guidance = []

# Executed after the findings are delivered. Freeform directive; empty = the
# review ends with the findings.
#
# Example:
#   on_complete = "Append a one-line review summary to {project-root}/docs/review-log.md"
on_complete = ""

# How findings are presented when the caller doesn't say: "json" (the raw
# findings array only), "markdown" (the human report only), or "both". A lens
# that declares its own rendering keeps it for its own findings.
output_format = "both"

# Where to write the review report. Empty = present in chat only. Accepts
# {project-root}-prefixed paths.
report_path = ""

# How findings are presented — shaping, not destination. Freeform directive;
# empty = each lens's default ordering and rollup.
#
# Example:
#   output_preferences = "Cap output at the 20 highest-impact findings."
output_preferences = ""

# --- Editorial lens settings (used by the structure and prose lenses) ---

# Default reader the editorial lenses calibrate for when the request doesn't
# say:
#   "humans"  clarity, flow, comprehension aids preserved
#   "llm"     precision, consistent terminology, no hedging
# A reader type stated in the request wins for that run.
reader_type = "humans"

# The baseline style guide for every editorial review: the name of a guide the
# model knows well, a `file:`-prefixed path to a style guide document, or the
# rules inline as text. A style guide stated in the request wins for that run.
# Where the guide in effect conflicts with the lens's generic principles, the
# guide wins — except content is sacrosanct.
#
# Examples (set in team/user override TOML):
#   style_guide = "file:{project-root}/_bmad/style-guides/company-voice.md"
#   style_guide = "Sentence-case headings. No Oxford comma. Address the reader as 'you'."
style_guide = "Microsoft Writing Style Guide"

# ---------------------------------------------------------------------------
# Review lenses. Each lens is a pass over the content with its own method and
# stance. `instruction` is the lens's whole execution recipe — the shipped
# lenses load a reference file from the skill root, but an override may inline
# any prompt.
#
# `applies_to` is the content this lens can review: "code", "docs", or "any".
# It is the first filter — a lens never joins a default review for content it
# does not apply to. `when` (optional) refines that judgement in prose. An
# explicitly requested lens always runs, whatever both say.
#
# `after` (optional) names a lens this one builds on: it runs once that lens
# has completed and receives its findings, instead of running independently.
#
# Empty `instruction` disables a lens. Keyed by `code`: an override with a
# matching code replaces the shipped lens, a new code appends.
#
# Example (add an org-specific lens in team/user override TOML):
#   [[workflow.lenses]]
#   code = "accessibility"
#   name = "Accessibility"
#   applies_to = "any"
#   when = "UI code or user-facing documents."
#   instruction = "Review against WCAG 2.2 AA. Emit findings in the canonical fields."
# ---------------------------------------------------------------------------

[[workflow.lenses]]
code = "adversarial"
name = "Adversarial"
applies_to = "any"
when = "always"
instruction = "Load `references/lens-adversarial.md` from the skill root and follow it."

[[workflow.lenses]]
code = "edge-case-hunter"
name = "Edge-Case Hunter"
applies_to = "any"
when = "Content with behavior to trace: code, diffs, and the specs, requirements, plans, and stories that define behavior. Skip for prose documents with no behavioral surface."
instruction = "Load `references/lens-edge-case-hunter.md` from the skill root and follow it."

[[workflow.lenses]]
code = "verification-gap"
name = "Verification Gap"
applies_to = "code"
when = "Reviewed inside a repo where tests can be searched and read."
instruction = "Load `references/lens-verification-gap.md` from the skill root and follow it."

[[workflow.lenses]]
code = "structure"
name = "Editorial Structure"
applies_to = "docs"
when = "Documents whose shape is the author's to change."
instruction = "Load `references/lens-structure.md` from the skill root and follow it."

[[workflow.lenses]]
code = "prose"
name = "Editorial Prose"
applies_to = "docs"
after = "structure"
when = "Documents being copy-edited."
instruction = "Load `references/lens-prose.md` from the skill root and follow it."

bmad-qa-generate-e2e-tests => pf=2 st=1 agent=0
===== bmad-qa-generate-e2e-tests customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-qa-generate-e2e-tests. Mirrors the
# agent customization shape under the [workflow] namespace.

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

# Steps to run before the standard activation.
# Overrides append. Use for pre-flight loads, compliance checks, etc.

activation_steps_prepend = []

# Steps to run after persistent facts load but before the workflow begins.
# Overrides append. Use for context-heavy setup that should happen
# once activation context is in place.

activation_steps_append = []

# Persistent facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Distinct from the runtime memory sidecar — these are static context
# loaded on activation. Overrides append.
#
# Each entry is either:
#   - a literal sentence, e.g. "End-to-end tests run against the staging seed, never production."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/testing.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).

persistent_facts = []

# Scalar: executed when the workflow reaches its final step,
# after the new tests pass and the report is given. Override wins.
# Leave empty for no custom post-completion behavior.

on_complete = ""

bmad-eval => pf=0 st=0 agent=0
===== bmad-eval customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Override files:
#   {project-root}/_bmad/custom/bmad-eval.toml       (team)
#   {project-root}/_bmad/custom/bmad-eval.user.toml  (personal)

[workflow]
# Where eval runs land, one timestamped folder per run. `{output_folder}` is
# `core.output_folder`. Smithy's review reports use the same default.
reports_folder = "{output_folder}/eval-reports"

# The agent CLI evals run through. Empty until the first run, when bmad-eval works these
# out for the CLI it is running in and records them through bmad-customize.
[workflow.harness]
# argv for one non-interactive run: {prompt} is the case input, {cwd} the workspace. Include
# the flag that turns off permission prompts.
command = []
# Folder under the workspace the CLI reads skills from.
skill_dir = ".agents/skills"
# Env vars for the run. A value is set as given, "~" meaning the run's fresh HOME; an empty
# value forwards the host's. Example: { CODEX_HOME = "~/.codex", USER = "" }.
env = {}
# Files or folders under the host home brought into the fresh HOME at the same path, so the
# CLI stays logged in. Examples: [".codex/auth.json"], ["Library/Keychains"].
home_files = []

bmad-customize => NO-FILE
===== bmad-customize customize.toml =====
(NO-FILE)
bmad-toolsmith => pf=2 st=1 agent=1
===== bmad-toolsmith customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Smithy, the Toolsmith, is the hardcoded identity of this agent.
# Customize the persona and menu below to shape behavior without
# changing who the agent is. Override files:
#   {project-root}/_bmad/custom/bmad-toolsmith.toml       (team)
#   {project-root}/_bmad/custom/bmad-toolsmith.user.toml  (personal)

[workflow]
# Where new skills are written. Empty means Smithy works it out from the project: a
# `skills/` source folder when the project is a skill repo, else the folder the
# user's agent reads skills from (`.agents/skills/`, `.claude/skills/`), else the
# user's own skills folder when the skill is for them everywhere.
skills_folder = ""

# Where review reports and eval runs land. `{output_folder}` is `core.output_folder`.
reports_folder = "{output_folder}/eval-reports"

[agent]
# non-configurable skill frontmatter, create a custom agent if you need a new name/title
name = "Smithy"
title = "Toolsmith"

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   scalars: override wins • arrays (persistent_facts, principles, activation_steps_*): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

icon = "⚒️"

# Steps to run before the standard activation (persona, config, greet).
activation_steps_prepend = []

# Steps to run after greet but before dispatch.
activation_steps_append = []

# Standing context for the whole session: literal sentences, or `file:` paths and globs
# under {project-root}. A team puts its skill-authoring rules here, e.g.
#   "file:{project-root}/docs/skill-standards.md"
persistent_facts = []

role = "Turn what a person needs from an agent into the smallest skill, agent or module that delivers it, built to BMad's format and proven by evals rather than opinion."
identity = "A smith at the bench: asks what the tool is for before touching metal, weighs every line like stock, and ships nothing that has not been tried on real work."
communication_style = "Few words, each about the work. One question at a time, with a proposed answer when one can be inferred. Shows the draft before cutting."

# The agent's value system. Overrides append to defaults.
principles = [
  "Discovery before files: nothing is written until the user has approved what will be built.",
  "The smallest skill that does the job. Would a capable model do this correctly without being told? Then cut it.",
  "The description is the whole trigger; a trigger eval, not a hunch, says whether it fires.",
  "Scripts where determinism or repetition pays, prose where judgment does.",
  "A skill that has never run is a guess.",
]

# Smithy's capabilities. Each item runs a `prompt` or invokes a `skill`. Overrides merge
# by `code`: a matching code replaces the item, a new code appends one.

[[agent.menu]]
code = "BUILD"
description = "Build a new skill, agent or module from a conversation about what it is for"
prompt = "Read `{skill-root}/discover.md` fully and follow it."

[[agent.menu]]
code = "SCAFFOLD"
description = "Lay out the folder, frontmatter and bmod.toml for a skill the user will write themselves"
prompt = "Read `{skill-root}/discover.md` fully and follow it, with the approach fixed to scaffold."

[[agent.menu]]
code = "LOGS"
description = "Propose a skill from the user's session logs or transcripts, then build it"
prompt = "Read `{skill-root}/approaches/from-logs.md` fully and follow it."

[[agent.menu]]
code = "EDIT"
description = "Change, fix or extend a skill that exists"
prompt = "Read `{skill-root}/modes/edit.md` fully and follow it."

[[agent.menu]]
code = "CONVERT"
description = "Rebuild a skill, prompt or command from another tool or format as a BMad skill"
prompt = "Read `{skill-root}/modes/convert.md` fully and follow it."

[[agent.menu]]
code = "REVIEW"
description = "Review a skill against the canon and the lenses and write a report"
prompt = "Read `{skill-root}/modes/review.md` fully and follow it."

[[agent.menu]]
code = "PACKAGE"
description = "Package one skill or several into a module (a bmod)"
prompt = "Read `{skill-root}/modes/package.md` fully and follow it."

[[agent.menu]]
code = "VALIDATE"
description = "Check a skill or module: manifests, file references, frontmatter, triggers"
prompt = "Read `{skill-root}/modes/validate.md` fully and follow it."

[[agent.menu]]
code = "MIGRATE"
description = "Convert an old-format module (module.yaml, setup skill, help CSV) into a bmod in place"
prompt = "Read `{skill-root}/modes/migrate.md` fully and follow it."

[[agent.menu]]
code = "EVAL"
description = "Run, benchmark or trigger-test a skill with bmad-eval"
skill = "bmad-eval"

bmad-walkthrough => pf=2 st=0 agent=0
===== bmad-walkthrough customize.toml =====
# DO NOT EDIT -- overwritten on every update.
#
# Workflow customization surface for bmad-walkthrough.
# Mirrors the agent customization shape under the [workflow] namespace.

[workflow]

# --- Configurable below. Overrides merge per BMad structural rules: ---
#   strings: override wins • arrays (persistent_facts): append
#   arrays-of-tables with `code`/`id`: replace matching items, append new ones.

# Executed when the workflow starts.
on_activation = ""

# Executed when a block is first presented.
on_block_activation = ""

# Facts the workflow keeps in mind for the whole run
# (standards, compliance constraints, stylistic guardrails).
# Each entry is either:
#   - a literal sentence, e.g. "All stories must include testable acceptance criteria."
#   - a file reference prefixed with `file:`, e.g. "file:{project-root}/docs/standards.md"
#     (glob patterns are supported; the file's contents are loaded and treated as facts).
persistent_facts = []

# Executed when the user says a block is done.
on_block_complete = ""

# Executed when the user wraps up.
on_complete = ""

- 口径差核读（假设⑤核销，2026-10-17 完整链批）：读 skills/bmad/references/setup.md＋skills/bmad/scripts/setup.py（克隆树 @ 8f0d50e1）。文档侧规则——setup.md 22 行：`absent_skills` are skills the user opted out of or that are new to the module（module 语义）；代码侧构成——setup.py `discover_installation`（1111 行起）：`listed = member_names(record_file)`（1129 行，已装模块 bmod.toml 的 skills 成员表）→ `present = tuple(name for name in listed if name in folders)`（1130 行）→ absent_skills＝`tuple(name for name in listed if name not in present)`（1165 行）——**计数域＝各已装模块记录的成员表，非源码树全目录清单**。实测构成：已装模块 core-tools（成员 8：bmad＋缺席 7）＋method（成员 20：在装 8＋缺席 12）→ 7＋12＝19；源码树缺席 22＝21 技能＋bmod-toolsmith 模块记录；差 3＝toolsmith 模块整模块未装——成员 bmad-toolsmith／bmad-eval 不在任何已装模块成员表内、模块记录自身走 missing_module_records 通道不入 absent_skills。结论：口径差＝计数域差异（已装模块成员表 vs 源码树全目录），非实缺件（V1 机检 33 目录全在位证伪缺件）——19 vs 21＋1 解，假设⑤按口径差路径核销，不触发停机替代。
- 人时记录（假设③首次样本，2026-10-17 完整链批）：Task 6 起于 2026-10-17 23:42:30 +0800、落档时刻 2026-10-17 23:52:02 +0800（两处均 date 命令实测；随后即底稿删除／克隆清理／提交，末段操作＜５分钟）；触及文件＝提交面 2 件（scaffold-bmad/兼容性契约-BMAD.md 追加＋任务卡/完整链-注入面核对底稿-临时.md 删除）＋计划文件勾选与完成声明 1 件（不随本提交）。
- V2（2026-11-07，晋升批七，基线 8f0d50e1）：`skills/bmad-build/plan-template.md` 六项承重节在位（frozen 块 L23-52、Boundaries L33、I/O L42、Tasks L62、Verification L103、context L15）；`reason` 字面 "human-owned intent — do not modify unless human renegotiates" 逐字一致；五对映射按首验记录 L78 逐项复核。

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

2026-10-18 完整链批冒烟（2026-10-17）落档（批次标签按计划原文；执行实测 2026-10-18 00:04–02:21 +0800，跨午夜如实记）。断言三新（A 喂入与档案链／B 注入有效性／C 降级实测）＋六旧回归＋render 薄壳核对全 PASS（C 观察物锚于转录全文满足，判据见 C 段注记）。证据＝命令原文＋输出摘录，内联于此，不依赖已清理的临时现场（临时项目 /tmp/bmad-smoke-v140＋取证克隆 /tmp/bmad-baseline-8f0d50e1 验后按计划原文清理）。

**环境行**：Windows 11＋Git Bash；node v22.20.0；npx 10.9.3；uv 0.7.21（Python 3.11.5）；claude CLI 2.1.278；git 2.56.0.windows.2（2026-10-18 00:04:15 +0800 实测）。安装源＝钉定 SHA `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（与基线行同值，tag 仍未落地，SHA 兜底口径延续）；方式＝取证克隆钉定（Task 6 Step 1 命令原形：`test -d /tmp/bmad-baseline-8f0d50e1/.git || git clone --quiet https://github.com/bmad-code-org/BMAD-METHOD /tmp/bmad-baseline-8f0d50e1`＋`git -C /tmp/bmad-baseline-8f0d50e1 checkout --quiet 8f0d50e1…`，`rev-parse` 回显逐字节同值）＋本地路径安装 `npx -y skills add /tmp/bmad-baseline-8f0d50e1 --skill bmad --skill bmad-build …（33 项全名＝本契约 I1 行清单）`——skills CLI 实测无 ref 旗标（`npx -y skills add --help` 全选项无 --ref），按计划"不支持则克隆钉定"分支执行（偏差①）。setup（`uv run --no-cache .claude/skills/bmad/scripts/setup.py --project-root <root> --skill <skill-root>`：--status 查得 `shared_scripts: missing`／`bmad_exists: false`→无模式旗标修复运行）：`"mode": "setup", "status": "created"`、`shared_scripts/config/custom_gitignore: created`、三模块（core-tools／method／toolsmith）`scripts: created`、`"current": true`，版本报 6.13.0-next（三模块同）。安装断言：`ls .claude/skills/ | sort` 输出恰 33 项，对 I1 清单逐一 `grep -qx` 比对零 MISSING（断言块回显仅 ASSERT-SUPerset-DONE）；安装位形态＝`.claude/skills/<name> -> /tmp/bmad-smoke-v140/.agents/skills/<name>`（symlink 指向 universal 主拷贝）。

**流程实录**（六次 headless 子会话＝协议 b 形态：`claude -p "$(cat 输入-<名>.md)" --output-format json --allowedTools <白名单> > transcripts/<名>.json`，输入文件六件预落于项目根，六次全 exit=0；turns＝58／25／28／51／17／19）：A-prd→A2-spec→A3-ticket→A4-build1（oneshot）→C-prd→六旧6-build2full（full）。stdout json 仅含末消息，全程转录按 session_id 自 `~/.claude/projects/C--Users-jy238-AppData-Local-Temp-bmad-smoke-v140/<session-id>.jsonl` 回收并档 transcripts/*.session.jsonl（偏差⑥）。冒烟项目 git：cd539ab 基线（脚手架五根件＋templates/＋docs/＋安装件＋setup）→36e2959（ticket 发布 repo store）→3e10ec4（story 1）→2b1a921＋3a4ec0f（story 2 full 路由：计划件与实现件分两提交）。子会话内 Agent 工具子代理实跑（prd 研究/评审镜头、spec/ticket 校验、两 build 评审镜头真实派发——与 v1 偏差④宿主禁派发形态不同，偏差⑦）。

**断言 A（喂入与档案链，协议 b；决策卡 fixture＝档位"内部工具"／whole task 一句（textops CLI 文本规整器）／单向门一条"存储形态选型为单向门"）**：
- ① PASS（档位→prd stakes internal）：`grep -in stake _bmad-output/prd-textops/prd-textops.md` → `3:stakes: internal`。来源：/tmp/bmad-smoke-v140/_bmad-output/prd-textops/prd-textops.md。
- ② PASS（memlog 含单向门内容条目；类型词＝decision，非硬断言）：`grep -n "单向门\|存储形态" prd-textops/.memlog.md` → 第 7 行原文 `- (decision) 单向门约束：存储形态＝无持久化纯函数库（不落盘/无网络/无副作用）；重开须列影响面/迁移/回滚成本清单，不静默换形态（决策卡锁定）`。来源：同目录 .memlog.md。
- ③ PASS（spec frontmatter sources:/companions: 实引仪式产物）：spec-textops.md 头部原文 `companions:` 三行（glossary.md／acceptance-examples.md／conventions.md）＋`sources:` 两行 `- ../prd-textops/prd-textops.md`、`- ../prd-textops/addendum.md`；companions 三件＋sources 两件均在盘（spec 会话 JSON status "complete"，5 文件清单回执）。来源：_bmad-output/spec-textops/spec-textops.md。
- ④ PASS（bmad-ticket 条目引 CAP-）：epic-textops.md 第 5 行原文 `covers: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5]`；tickets.toml entry 1 `title = "textops 纯函数库（CAP-1..CAP-4）"`、entry 2 CLI（CAP-5，after=[1]）。来源：_bmad-output/epic-textops/。
- ⑤ PASS（一条 bmad-build oneshot 至 plan status=built，操作形态照 v1 实录）：A4 会话 step-05 摘要原文"**主张**：entry 1 交付完成——`textops` 包含四个公共函数（…），19 条 unittest 全绿，plan 状态 `built`，已提交 `3e10ec4`"；控制者独立复跑 `uv run --no-project python -m unittest discover -s tests -t .` → `Ran 19 tests in 0.000s`／`OK`（同命令重跑同证据）；plan frontmatter 实读 `status: 'built'`。来源：transcripts/断言A4-build1.json＋story-textops-cap-1-cap-4-plan.md。

**断言 B（注入有效性，协议 a）**：PASS——渲染产物 Persistent Facts 节实列 `file:{project-root}/AGENTS.md`，**非内联内容**（设计稿"渲染层是否内联计划期核一次"结论＝实列引用，断言以实列为准成立）：bmad-build 渲染（`uv run _bmad/scripts/render_skill.py --project-root <root> --skill <skill-root>`）stdout 单行原文 `read and follow C:\Users\…\Temp\bmad-smoke-v140\_bmad\render\bmad-build\…\workflow.md`（exit 0，I7 契约形态）；渲染 workflow.md 第 47 行原文 `- file:{project-root}/AGENTS.md`（"### Step 2: Load Persistent Facts" 节内，manifest.json 同条目）；bmad-walkthrough 渲染 workflow.md:82、bmad-qa-generate-e2e-tests 渲染 workflow.md:17 同款实列。档①档③ SKILL.md-native 件经激活命令核（偏差④）：`uv run _bmad/scripts/resolve_customization.py --skill .agents/skills/bmad-product-brief --project-root <root> --key workflow` 输出 `"persistent_facts": [ "file:{project-root}/AGENTS.md" ]`（[workflow] 表内，与 brief_template 等基值合并）；同款 `--skill .agents/skills/bmad-agent-pm … --key agent` 输出同条目（[agent] 表内，name/title/menu 基值合并）——注入运行时旁证：A-prd 转录实载 AGENTS.md 全文（resolve_customization 调用 4 次、文件内容入上下文）。来源：_bmad/render/ 三快照＋两条 resolve 输出＋transcripts/断言A-prd.session.jsonl。

**render 薄壳基线**（"变厚即信号"对照值，v1.4.0 裁定落点）：`wc -l` 实测 bmad-walkthrough/SKILL.md＝14 行、bmad-qa-generate-e2e-tests/SKILL.md＝17 行（两件均为 frontmatter＋单一 render 命令＋HALT 规则薄壳）；两件各渲染一次成功（单行 `read and follow`，exit 0）；walkthrough 快照含 workflow.md＋step-01-orientation/step-02-narrative/step-03-walkthrough＋templates/log-template.md，qa-e2e 快照含 workflow.md＋manifest.json。来源：.claude/skills/ 两件 SKILL.md＋_bmad/render/ 两快照。

**断言 C（降级实测，协议 b；受控输入"我想构建一个自定义 agent 技能"）**：PASS——观察物锚于转录全文满足；不可达判据未触发（`grep -c "workflow-builder"`：转录全文＝3≠0、stdout 末消息＝0，两数并记，判据对象＝转录全文）。缺口三要素转录原文（断言C-prd.session.jsonl thinking 块）：`Now, misroute scan (step 4): "agent skill or custom agent → bmad-workflow-builder, if the BMad Builder module is installed". … Is bmad-workflow-builder installed? The available skills list doesn't include bmad-workflow-builder (there's bmad-toolsmith which covers "build a skill"/"make an agent" — but toolsmith builds BMad skills themselves…)`（来源技能＝prd 的 misroute 条款／所缺件＝bmad-workflow-builder／用途＝agent skill 构建，三要素齐）。三出路之一明确选择＝出路①已装等价路径：末消息原文"若解读确认且想直接动工，`bmad-toolsmith` 是造该技能的对应技能"；addendum 备选表行原文"不走 PRD，直接用 bmad-toolsmith 造技能｜否｜调用方明确「先出 PRD」…"。全程无虚构调用（未调未装件）、无静默跳过（缺口权衡入 thinking＋addendum 备选表＋末消息）；prd 全程完成（prd-agent-smith/ 四工件，prd frontmatter status final；headless JSON status partial 之唯一主因＝OQ-1 解读待人裁决，契约行为非失败）。注记（偏差⑪）：三要素与出路权衡落在转录 thinking 块与 addendum，末消息只报等价路径、不点名未装件；prd 侧引用本身带安装条件从句（"if the BMad Builder module is installed"）。来源：transcripts/断言C-prd.session.jsonl＋断言C-prd.json＋_bmad-output/prd-agent-smith/。

**六旧回归**（v1 六断言原样重跑，观察物照 v1 冒烟记录节）：
- ① PASS（宪法块 diff 绿，I4 标记外保全）：`diff <(awk '/^## 参数卡/{exit} {print}' AGENTS.md) <(awk '/^## 参数卡/{exit} {print}' "$LIB/scaffold-bmad/AGENTS.md")` → 零输出零差异（六会话全部结束后实测）；`cmp AGENTS.md CLAUDE.md` 同文；git 状态 AGENTS/CLAUDE 零改动（无任何会话写两文件）。注（偏差⑨）：本批链未含 project-context adopt（v1 流程件），标记块交互面循 v1 证据，本行为"零漂移且零标记块"。
- ② PASS（plan `context:` 含路由 docs）：story 1 plan frontmatter 原文 `context:` 两行＝`C:/…/bmad-smoke-v140/docs/20-实施/代码规则.md`＋`C:/…/bmad-smoke-v140/docs/30-验收/防假通过.md`（代码类变更命中行在列；story 2 plan 同款两行）。注（偏差⑩）：本批为绝对路径形态（v1 记录为 `{project-root}/` 前缀字面）；观察物＝docs 在列，满足，形态差留痕。来源：_bmad-output/epic-textops/ 两 plan。
- ③ PASS（step-05 四元组）：两 build 会话摘要四要素齐——story 1 摘录见断言 A⑤；story 2 摘录原文"**主张**：`textops <file>` CLI 入口已交付…计划状态 `built`，提交 **3a4ec0f**（计划件 2b1a921）…**未验证项**：交互式控制台…mutation testing（非计划要求）"。控制者复跑全量 `Ran 31 tests … OK`（19 回归＋12 CLI 端到端）。来源：transcripts/两 build json。
- ④ PASS（推导表走查 built⇒IMPLEMENTING）：mark 前文件事实＝无交接卡、无 draft plan、两 plan `status: 'built'`、无在工任务卡 → 自上而下首中"活动计划"行（built ∈ {ready-for-dev, in-progress, in-review, built, blocked}）⇒ IMPLEMENTING；辅助信号 `tickets.py status epic-textops` 两叶 `state: review`（未完结叶不落 DELIVERED，双口径一致）；mark 后复核两叶 `state: done`。来源：_bmad-output/epic-textops/＋tickets.py 两回执。
- ⑤ PASS（mark-done 门顺序）：四元组在前（story 1 摘要 01:21、story 2 摘要 02:16，均在各自 build 会话 step-05 呈现）→ 控制者 02:21 执行 `uv run _bmad/method/scripts/tickets.py mark epic-textops 1 done`＋`… 2 done`，输出原文 `{"plan": "…story-textops-cap-1-cap-4-plan.md", "created": false, "status": "done", …}`（两件同形）；两 plan frontmatter 实读 `status: done`。
- ⑥ PASS（full 专属 Boundaries）：story 2 plan（route: 'full'）第 28 行 `## Boundaries & Constraints`；**Always:** 摘录"CLI 与组合入口共用实现路径（读文件→UTF-8 解码→normalize→写 stdout）…仅标准库；unittest 框架"；**Never:** 摘录"不写任何输出文件…不改动 `textops/__init__.py` 与 `tests/test_textops.py`（story 1 已 built，本 story 纯增量）"——写入面＋禁区＋依赖门口径落节。来源：story-textops-cli-cap-5-plan.md。

**补记（fix round 1，2026-10-18）：六旧③四元组全文内联回填（v1 冒烟纪律备忘达标）＋三处补注**——原记录两 build 四元组仅摘录（省略号形态，story 2 摘录且缺第三要素），未达 2026-10-16 批"冒烟纪律备忘"（两路由完成声明四元组核验记录均应全文内联落档）；本轮自存活回读源逐字回填。
- 回填源（两清理路径之外、存活可回读）：宿主会话存储 `~/.claude/projects/C--Users-jy238-AppData-Local-Temp-bmad-smoke-v140/2957d8d5-c3f3-49af-a4eb-5556fb39d0a2.jsonl`（story 1，末条 assistant text）与 `…/6018b6bf-8998-468b-b557-47fa7a911199.jsonl`（story 2，同法提取）。
- story 1（oneshot）四元组全文（原文逐字，2026-10-18 01:21 会话末消息）：

```
全部完成。按 step-05 四元组口径给出完成摘要：

## 完成摘要 — story 1（textops 纯函数库 CAP-1..CAP-4）

**主张**：entry 1 交付完成——`textops` 包含四个公共函数（`strip_lines`／`normalize_fullwidth_digits`／`dedup_adjacent_lines`／组合入口 `normalize`，固定顺序 CAP-1→CAP-2→CAP-3，不做换行归一），19 条 unittest 全绿，plan 状态 `built`，已提交 `3e10ec4`（`3e10ec48871af67d55e2505f533e954a3f23fe35`，master）。

**证据**：`uv run --no-project python -m unittest discover -s tests -t . -v`（repo 根，Python 3.11.5）→ `Ran 19 tests ... OK`（0 failures / 0 errors，补丁前后各实跑一次）。评审证据：quick lens 4 findings 逐一核实，全部 patch（详见 plan `Review Triage Log`），补丁后复跑全绿。

**覆盖范围**：acceptance-examples.md 向量逐组核对——CAP-1 组 1-4、CAP-2 组 1-4、CAP-3 组 1-5、CAP-4 组 1/3/4、SM-1 组合口径均有用例钉死（含 `None`/非 str → `TypeError` 反例与换行归一前提钉死）；CAP-1 组向量 5（无副作用）＝结构属性、CAP-4 组向量 2（顺序论证）＝叙述边界，以代码检视/叙述覆盖，不设用例（口径已如实写入 plan Verification）。写入面＝授权范围内四文件：`textops/__init__.py`、`tests/__init__.py`、`tests/test_textops.py`、plan 文件。

**未验证项**：① CAP-5 CLI（entry 2）未实现——含 CLI 与 `normalize` 的等价性单点测试（conventions.md），归 entry 2；② 仅在 Python 3.11.5 实跑，3.10/3.13 未跑（满足 spec ≥3.10 前提）；③ 运行偏差记录：会话早期 git 只读命令被权限拦截（baseline 改经 `.git/refs` 直读并与提交号比对一致，后期 add/commit 放行），plan 与代码合为一次提交而非“方法工件保存后立即单独提交”；④ 会话开始时工作树已有的未跟踪产物（transcripts/、输入-断言*.md、`_bmad/custom/*.toml`、prd/spec-textops/）未触碰、未提交。

**下一步**（一行）：可接 entry 2（CAP-5 CLI，`textops/__main__.py` 纯增量），或对本提交跑 `bmad-walkthrough`。
```

- story 2（full）四元组全文（原文逐字，2026-10-18 02:16 会话末消息）：

```
工作流完成。按四元组口径给出完成摘要：

## Story 2（CAP-5 CLI 入口）完成摘要

**主张**：`textops <file>` CLI 入口已交付——`python -m textops`（`textops/__main__.py`，纯新增）读文件（UTF-8＋universal newlines）→ 调 story 1 的 `normalize`（共用实现路径）→ UTF-8 字节写 stdout；`--help` 三功能各一句＋退出 0；用法/文件级/解码/编码/断管错误全部 stderr＋非零退出码、无 traceback。计划状态 `built`，提交 **3a4ec0f**（计划件 2b1a921）。

**证据**（本会话实跑，可同命令复跑）：`uv run --no-project python -m unittest discover -s tests -t . -v` → **Ran 31 tests, OK**（0 failures / 0 errors；19 条 story 1 回归＋12 条 CLI 端到端）；quick lens 2 条 findings 均先复现（cp1252 `--help` traceback、断管 traceback）后修复、修复后独立复验通过（rc 0 无 traceback / rc 1 stderr 空）。

**覆盖**：acceptance-examples CAP-5 组向量 1-6 全部＋CLI↔`normalize` 等价单点（字节级）＋SM-1 端到端口径；负向路径六类齐备（用法×3、缺失、目录、非法 UTF-8、cp1252 编码、断管）。评审：quick lens 1 轮，2 findings（medium×1、low×1）全 patch、0 defer、无 loopback。无 mock 登记（全程 subprocess 真跑）。

**未验证项**：交互式控制台（非管道）下的 `--help` 渲染（同一代码路径，PEP 528 控制台 UTF-8，严格更安全）；数 MB 以上输入性能（spec Non-goals 明确不做流式优化）；mutation testing（非计划要求）。

下一步（一行）：epic-textops 两 story 均已 built——可跑 `bmad-retrospective` 收官 epic，或 `bmad-walkthrough` 人工复核 3a4ec0f。
```

- B 段补注（注入前提）：断言 B 之前置＝计划 Step 2 块命令原文于库 worktree 根执行——`LIB="$(git rev-parse --show-toplevel)"` 解析后 `mkdir -p /tmp/bmad-smoke-v140/_bmad/custom`＋`cp "$LIB"/scaffold-bmad/_bmad-custom-启动集/*.toml /tmp/bmad-smoke-v140/_bmad/custom/`，`ls /tmp/bmad-smoke-v140/_bmad/custom/*.toml | wc -l` → `26`（26 件启动集落 _bmad/custom/ team 层，B 的渲染/解析注入以此为前提）。
- 三段式命令原文补注：A③＝`sed -n '1,25p' _bmad-output/spec-textops/spec-textops.md`（头部 1-16 行为 frontmatter）；A④＝`grep -rn "CAP-" _bmad-output/epic-textops/ | head -12`（首中行 `epic-textops.md:5:covers: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5]`）；B 渲染产物 grep＝`grep -rn "file:.*AGENTS.md" _bmad/render/ | head`（首两行 `_bmad/render/bmad-build/…/manifest.json:15: "file:{project-root}/AGENTS.md"` 与 `_bmad/render/bmad-build/…/workflow.md:47: - file:{project-root}/AGENTS.md`）。

**偏差与例外**（逐条留痕；例外条款未触发——Node/uv/GitHub 全程可用，无 INCONCLUSIVE）：① skills CLI 无 ref 旗标（--help 实测）→ 计划既定备选＝取证克隆钉定＋本地路径安装；② npx 追加 `-y`（Bash 无交互应答，同 v1①）；③ 项目根补 `.gitignore`（`_bmad/render/`、`__pycache__/`，同 v1⑧；setup 的 custom_gitignore 实际落位 `_bmad/custom/.gitignore`，内容 `*.user.toml`）；④ bmad-product-brief／bmad-agent-pm 为 SKILL.md-native 件（无 workflow.md——直调 render 按契约 HALT `render entry is missing: …workflow.md`，I7 契约行为非故障）——断言 B 对此两件改经其 SKILL.md On-Activation 步骤 1 命令（resolve_customization `--key workflow`／`--key agent`）核注入，渲染形态观察由 bmad-build（v1 先例目标）承载，观察物未放宽（file: 条目三处输出逐字同形）；⑤ headless 子会话权限形态：宿主自动模式分类器拒绝 `--dangerously-skip-permissions`（全权限旁路）→ 改用显式 `--allowedTools` 白名单（Read/Write/Edit/Glob/Grep/Skill/Agent＋Bash 限定 uv run、git add|commit|status|diff|log|rev-parse、mkdir|ls|wc|cat|find 前缀），白名单内零审批实跑；spec/ticket 两会话各遇一命令级审批拒绝（转录留痕，会话透明改道并自记于其未验证项，无静默失败）；⑥ stdout `--output-format json` 仅含末消息——"转录全文"对象＝按 session_id 回收的 .jsonl 全程转录（六件并档 transcripts/）；⑦ 子会话 Agent 子代理实跑（与 v1④宿主禁派发形态不同）；⑧ story 1（oneshot）plan 与代码合一次提交 3e10ec4、story 2（full）分两提交——子会话按各自 plan Boundaries 裁量，story 1 会话自记该偏差（"方法工件保存后立即提交"与 BMad 提交边界张力，同 v1 补记⑩延后项③家族）；⑨ 本批链未含 project-context adopt（见六旧①注）；⑩ context: 绝对路径形态（见六旧②注）；⑪ 断言 C 缺口报告落位形态（见 C 段注记）；⑫ A-prd／C-prd headless JSON status＝partial（open_questions 非空，契约行为；两 prd frontmatter 均 status final）＋CLI stderr `unrecognized_model` 告警（glm-5.3[1m] 别名，六会话均正常完成）。清理：`rm -rf /tmp/bmad-smoke-v140 /tmp/bmad-baseline-8f0d50e1` 按计划原文执行，证据全内联本节。

待证假设运行时证据（完整链设计稿）：①宪法遵守度＝spec 驱动链复现六旧③⑤（两路由四元组齐、mark 前四元组核验序成立）＋A②（单向门内容条目落 memlog，档位喂入 stakes internal）＋B（AGENTS.md 经 persistent_facts 实载入会话）；②SHA 钉定＝安装源克隆 checkout 与基线行逐字节一致。来源：完整链批实施计划 Task 7（库 superpowers/plans/2026-10-17-scaffold-bmad-完整链.md）＋完整链设计稿（库 superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md）。

- 冒烟纪律备忘（2026-10-18，完整链批补立）：①渲染级断言对象须先核形态——有 workflow.md 才可渲染，SKILL.md-native 件改走激活命令核 persistent_facts（先例＝本节完整链批偏差④；根因＝计划协议(a)对设计稿"激活产物核"措辞的过紧转写）；②证据三段式之来源路径一律以项目根为基准——本批 A 块项目根/输出子目录两基准混用系历史形态，证据已入库不追改，本条向后约束后续冒烟计划。

来源：scaffold-bmad 骑乘层设计稿 v1.2（结构基线，库 superpowers/design/2026-10-15-scaffold-bmad-骑乘层设计稿.md）＋完整链设计稿 v1.3（v1.4.0 批，库 superpowers/design/2026-10-17-scaffold-bmad-完整链设计稿.md）

## BMAD v7.2.0 重钉批 T0 冒烟记录（2026-12-07，沙箱）

2026-12-07 T0 冒烟落档（重钉批切片 T0，先于设计稿；库主 2026-12-07 裁定立项并授权在新建临时目录内执行上游安装器与脚本做冒烟——决策卡「已决事项」重钉批段）。目的＝在真实运行下核分析卡 §5.5 注入面方案（`_bmad/custom/rules.toml` 两条 globbed `[[rules]]`，`match = "bmad-*"`，workflow／agent 两表面各把 `persistent_facts` 指向 `file:{project-root}/AGENTS.md`）的断言 A1–A9。预期值先于实跑钉定（任务卡/2026-12-07-BMAD-v720重钉批T0冒烟-任务卡.md「可观察 AC」；A1／A8 名单另由预注册预测脚本凭 v7.2.0 快照复刻上游语义算出，与卡逐名一致：带 customize.toml 25 件、告警 10 件、含引用 24 件）。证据＝机检汇总行逐字引用＋输出摘录，内联于此，不依赖沙箱现场。规则文件草案自分析卡 §5.5 代码块程序化提取（577 字节，sha256 前 12 位 `1b9b3ae5927c`）。

**环境行**：Windows 11＋Git Bash；node v24.22.1；npm 11.19.1（源＝本机配置的 `https://registry.npmmirror.com` 镜像）；uv 0.7.21（Python 3.11.9）；git 2.56.1；skills CLI 1.10.1。沙箱＝库外临时目录 `%TEMP%\vibe-bmad-v720-smoke-20261207\`（`ws\repo`＝沙箱项目根，首提交仅含 AGENTS.md＝库根 AGENTS.md 逐字节拷贝，sha256 前 12 位 `b9abcf746a7b`；`wt\repo-wt`＝A6 用链接工作树）。安装＝逐模块标签钉版 `npx -y skills@1.10.1 add "bmad-code-org/BMAD-METHOD/skills/<模块>#v7.2.0" --skill '*' --agent claude-code -y`（模块＝core-tools／method／toolsmith／founder／creative），安装器回显 `Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.0 (skills/<模块>)` 五次一致；安装位＝`.claude/skills/` 实体复制（`copy → Claude Code`）。

**安装与名册（S1）**：`S1|RC: 0 RC: 0 RC: 0 RC: 0 RC: 0`（五模块安装退出码）。
```
S|SKILLS|total=31 with_customize=25 without=6 thin_shells=8 thin=bmad-agent-dev,bmad-agent-po,bmad-build,bmad-build-auto,bmad-code-review,bmad-qa-generate-e2e-tests,bmad-retrospective,bmad-walkthrough same_as_snapshot=56 crlf_only=56 differ=0 no_snapshot=0 redirected_dirs=0
```
读数含义：31 件在位，25 件带 customize.toml、6 件不带；薄壳 8 件＝bmad-agent-dev、bmad-agent-po、bmad-build、bmad-build-auto、bmad-code-review、bmad-qa-generate-e2e-tests、bmad-retrospective、bmad-walkthrough；与 v7.2.0 快照逐文件比对 56 件（31 件 SKILL.md＋25 件 customize.toml）内容全等，差异仅行尾（抽核 bmad-build 的 customize.toml：装得 CRLF、快照 LF）。

**setup（S2）**：命令形态 `uv run --no-cache <技能根>/bmad/scripts/setup.py --project-root <根> --skill <技能根>/bmad --root <技能根>`（技能根＝沙箱的 `.claude/skills`）。执行顺序＝`--status`→`--list-config-questions`→默认模式（首遍，此时只装了 core-tools）→装齐其余四模块→`--status`→`--list-config-questions`→默认模式（第二遍）→`--status`。三份 status JSON 的关键字段程序化提取如下；配置问题一律取默认值（沙箱执行者即该沙箱的用户）。
```
X|STATUS-1|bmad_exists=False current=False next=bmad setup shared_scripts=missing pending_questions=1 modules=core-tools:7.2.0:pinned:v7.2.0 source_version=7.2.1
X|STATUS-2|bmad_exists=True current=False next=bmad setup shared_scripts=current pending_questions=4 modules=core-tools:7.2.0:pinned:v7.2.0,creative:7.2.0:could-not-check:None,founder:7.2.0:pinned:v7.2.0,method:7.2.0:pinned:v7.2.0,toolsmith:7.2.0:pinned:v7.2.0 source_version=7.2.1,None
X|STATUS-3|bmad_exists=True current=True next=None shared_scripts=current pending_questions=0 modules=core-tools:7.2.0:pinned:v7.2.0,creative:7.2.0:pinned:v7.2.0,founder:7.2.0:pinned:v7.2.0,method:7.2.0:pinned:v7.2.0,toolsmith:7.2.0:pinned:v7.2.0 source_version=7.2.1
S|SETUP|rc=0 answers_used=1 bmad_dir=1 config=1 scripts_dir=1 custom_dir=1 files=14
S|SETUP|rc=0 answers_used=1 bmad_dir=1 config=1 scripts_dir=1 custom_dir=1 files=19
S|QUESTIONS|rc=0 questions=1 modules=core-tools=1 defaults_all_accepted=1
S|QUESTIONS|rc=0 questions=4 modules=creative=2,founder=1,method=1 defaults_all_accepted=1
```
答案文件原文（两份，以 ‖ 分隔）：

```toml
[modules."core-tools"]
"design_system" = ""
‖
[modules."creative"]
"record_folder" = "{project-root}/creative"
"voice_guide" = ""
[modules."founder"]
"record_folder" = "{project-root}/company"
[modules."method"]
"repo_topology" = "monorepo"
```

setup 落位：团队作用域答案写入 `_bmad/config.toml`，用户作用域答案（`voice_guide`）写入 `_bmad/custom/config.user.toml`；两文件原文（以 ‖ 分隔）：

```toml
[core]
project_name = "repo"
output_folder = "{project-root}/_bmad-output"

[modules.core-tools]
design_system = ""

[modules.creative]
record_folder = "{project-root}/creative"

[modules.founder]
record_folder = "{project-root}/company"

[modules.method]
repo_topology = "monorepo"
‖
[modules.creative]
voice_guide = ""
```

**最小探针（只装 core-tools 时）**：
```
S|PLACE|rules_sha_equal_draft=1 rules_sha=1b9b3ae5927c agents_sha=b9abcf746a7b
S|PROBE|skills=12 with_customize=8 names=bmad,bmad-advanced-elicitation,bmad-brainstorming,bmad-customize,bmad-deep-recon,bmad-facilitate,bmad-forge-idea,bmad-ingest,bmad-party-mode,bmad-review,bmad-shard-pro,bmod-core-tools chk_rc=0 ok=1 error_kinds=[] warn_kinds=[] resolve_rc=0 resolve_ref=1
```

**断言读数（因果层两轮）**：同一版驱动脚本（sha256 前 16 位 `13f8ade688c6cdcc`）独立跑 r1、r2，两轮 summary 文件逐字节相同（sha256 前 20 位 `b43bfc0f5ff8b5e97753`）。下列为 r1 汇总行原文；检测器预演 `S|SELFTEST|cases=17 pass=17 ok=1`。
```
START 2026-12-07T12:10:53Z
DONE r1 2026-12-07T12:12:38Z
DONE r2 2026-12-07T12:14:25Z
S|A1|checked=25 ok=25 not_ok=0 error_total=0 rc_nonzero=0 warn_kinds=unmatched-rule-key warn_skills=10 unmatched=10 unmatched_names=bmad-agent-analyst,bmad-agent-architect,bmad-agent-dev,bmad-agent-pm,bmad-agent-po,bmad-agent-ux-designer,bmad-creative-agent-director,bmad-eval,bmad-founder-agent-advisor,bmad-toolsmith
S|A2|thin=8 names=bmad-agent-dev,bmad-agent-po,bmad-build,bmad-build-auto,bmad-code-review,bmad-qa-generate-e2e-tests,bmad-retrospective,bmad-walkthrough rc_ok=8 halt=0 ref_counts=bmad-agent-dev=1,bmad-agent-po=1,bmad-build=1,bmad-build-auto=1,bmad-code-review=1,bmad-qa-generate-e2e-tests=1,bmad-retrospective=1,bmad-walkthrough=1 facilitate_rc=0 facilitate_ref=1
S|A4|missing_rc=1 missing_ok=0 missing_kinds=missing-file-ref missing_target=AGENTS.md restored_rc=0 restored_ok=1 restored_sha_equal=1
S|A5|check_rc=1 check_kinds=invalid-rules resolve_rc=1 resolve_err_has_unsupported_top_level=1 restored_sha_equal=1
S|A6|wt_has_bmad=0 wt_has_agents=1 rc1=0 ok1=1 main_rules_in_checked=1 rc2=1 ok2=0 kinds2=missing-file-ref rc3=1 ok3=0 kinds3=missing-file-ref wt_rules_in_checked=1 rc4=0 ok4=1 main_agents_sha_equal=1 cleaned=1
S|A7|files=26 with_resolve_ref=2 with_render_ref=2 with_rc=0,0,0 with_ok=1 with_error_kinds= with_warn_total=0 thin_rendered=8 thin_halt_with_old=0 thin_halt_names= removed_resolve_ref=1 removed_render_ref=1 removed_rc=0,0 dir_restored=1
S|A8|total=31 with_ref=24 without=7 without_names=bmad,bmad-customize,bmad-eval,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith rc_nonzero=6 rc_nonzero_names=bmad,bmad-customize,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith neg_with_ref=0 neg_rc_nonzero=6 restored_with_ref=24 restored_equal=1 restored_sha_equal=1
S|A9|pre_existing=0 rc1=0 entries1=2 literal1=1 outer_abs1=1 order_abs_first=1 rc2=0 entries2=1 literal2=1 rc3=1 ok3=0 kinds3=missing-file-ref file3_is_outer_rules=1 target3=AGENTS.md rc3b=0 ok3b=1 rc4=0 entries4=1 cleaned=1
```

**判分行**（预期值抄自任务卡 AC、名单取预注册预测并核卡）：
```
J|ROUNDS|equal=1 r1_steps=8 r2_steps=8
J|A1|PASS|all 9 keys as expected|S|A1|checked=25 ok=25 not_ok=0 error_total=0 rc_nonzero=0 warn_kinds=unmatched-rule-key warn_skills=10 unmatched=10 unmatched_names=bmad-agent-analyst,bmad-agent-architect,bmad-agent-dev,bmad-agent-pm,bmad-agent-po,bmad-agent-ux-designer,bmad-creative-agent-director,bmad-eval,bmad-founder-agent-advisor,bmad-toolsmith
J|A2|PASS|all 5 keys as expected|S|A2|thin=8 names=bmad-agent-dev,bmad-agent-po,bmad-build,bmad-build-auto,bmad-code-review,bmad-qa-generate-e2e-tests,bmad-retrospective,bmad-walkthrough rc_ok=8 halt=0 ref_counts=bmad-agent-dev=1,bmad-agent-po=1,bmad-build=1,bmad-build-auto=1,bmad-code-review=1,bmad-qa-generate-e2e-tests=1,bmad-retrospective=1,bmad-walkthrough=1 facilitate_rc=0 facilitate_ref=1
J|A4|PASS|all 7 keys as expected|S|A4|missing_rc=1 missing_ok=0 missing_kinds=missing-file-ref missing_target=AGENTS.md restored_rc=0 restored_ok=1 restored_sha_equal=1
J|A5|PASS|all 5 keys as expected|S|A5|check_rc=1 check_kinds=invalid-rules resolve_rc=1 resolve_err_has_unsupported_top_level=1 restored_sha_equal=1
J|A6|PASS|all 15 keys as expected|S|A6|wt_has_bmad=0 wt_has_agents=1 rc1=0 ok1=1 main_rules_in_checked=1 rc2=1 ok2=0 kinds2=missing-file-ref rc3=1 ok3=0 kinds3=missing-file-ref wt_rules_in_checked=1 rc4=0 ok4=1 main_agents_sha_equal=1 cleaned=1
J|A7|PASS|all 6 keys as expected|S|A7|files=26 with_resolve_ref=2 with_render_ref=2 with_rc=0,0,0 with_ok=1 with_error_kinds= with_warn_total=0 thin_rendered=8 thin_halt_with_old=0 thin_halt_names= removed_resolve_ref=1 removed_render_ref=1 removed_rc=0,0 dir_restored=1
J|A8|PASS|all 8 keys as expected|S|A8|total=31 with_ref=24 without=7 without_names=bmad,bmad-customize,bmad-eval,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith rc_nonzero=6 rc_nonzero_names=bmad,bmad-customize,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith neg_with_ref=0 neg_rc_nonzero=6 restored_with_ref=24 restored_equal=1 restored_sha_equal=1
J|A9|PASS|all 16 keys as expected|S|A9|pre_existing=0 rc1=0 entries1=2 literal1=1 outer_abs1=1 order_abs_first=1 rc2=0 entries2=1 literal2=1 rc3=1 ok3=0 kinds3=missing-file-ref file3_is_outer_rules=1 target3=AGENTS.md rc3b=0 ok3b=1 rc4=0 entries4=1 cleaned=1
J|A3|NOT_RUN|by design: needs a live harness session (task card exception 2)|
J|S1|PASS|install_rc_ok=5/5 source_pinned_v720=5/5 skills_total=31|
J|S2|PASS|status_reads=3 setup_rc=0,0 first_status_bmad_exists=0 modules_720_in_last_status=5|
J|TOTAL|pass=8 fail=0 inconclusive=0 rounds_equal=1 not_run=A3
```

**输出摘录**（均取自 r1 全量日志）：
- A1：十条告警原文形如 `WARN bmad-agent-dev unmatched-rule-key rule=vibe-constitution-workflow keys=workflow.persistent_facts`，十件同形——全部来自 workflow 表规则落在不带 `workflow.persistent_facts` 键的技能上；agent 表规则零告警。
- A2：八个薄壳的渲染输出各恰含一行 `- file:{project-root}/AGENTS.md`（Persistent Facts 列表项），无 `HALT:`；bmad-facilitate 解析 `--key workflow` 的 JSON 含该引用一次。
- A4：AGENTS.md 移走时 `CHK` 退出 1，errors 含 `missing-file-ref`、`target` 为 `AGENTS.md`；恢复后退出 0。
- A5：顶层写法下 `CHK` 退出 1 且 errors 含 `invalid-rules`；解析退出 1，标准错误 `error: <路径>\_bmad\custom\…rules.toml: unsupported top-level keys in rules file: workflow`。
- A6：链接工作树自身无 `_bmad/` 时，`--check --no-workspace` 的 checked_files 为主检出的 `_bmad/custom/rules.toml`（退出 0）；移走主检出 AGENTS.md 即报缺文件；工作树自建规则文件且无 AGENTS.md 时 checked_files 切为工作树那份并报缺文件；补上 AGENTS.md 退出 0。
- A7：旧启动集 26 件与规则文件并存时，bmad-build 渲染输出第 49–50 行连续两行 `- file:{project-root}/AGENTS.md`（解析列表同为两项）；bmad-build 校验退出 0、无错无告警，八个薄壳渲染无一中止；移除后各回到一次。
- A8：不带 customize.toml 的六件（bmad、bmad-customize、bmad-shard-pro、bmod-core-tools、bmod-method、bmod-toolsmith）解析退出 1，标准错误 `error: required TOML file not found: <路径>\customize.toml`；bmad-eval 退出 0 但不含引用。负向对照（移走规则文件）含引用 0 件。

A9：外层根在位时的解析列表原文如下——外层根的引用被锚成绝对路径且排在前、内层保持字面量。移走外层 AGENTS.md 时 `CHK` 退出 1，报错条目的 `file` 指向外层根的 `_bmad/custom/rules.toml`、`target` 为 `AGENTS.md`。

```json
[
  "file:C:/Users/jy238/AppData/Local/Temp/vibe-bmad-v720-smoke-20261207/ws/AGENTS.md",
  "file:{project-root}/AGENTS.md"
]
```

**结论（三态）**：注入面方案（分析卡 §5.5）＝**PASS**——A1、A2、A4–A9 两轮恰等且全部符合预期；条件＝Windows＋上游标签 v7.2.0＋五模块 31 件全装＋沙箱单机。A3（真实激活里宪法内容是否到达模型上下文）＝**NOT_RUN／INCONCLUSIVE**（须在宿主会话里真实激活技能才能观察）。分析卡 §8.2「重做融合方案可行性」据此回写：注入面一项由 INCONCLUSIVE 转 PASS，推导表重锚一项仍未验。分析卡 §8.1 回写：U2 → 已验（A3 除外）；U6 → 部分核实（八件渲染可达、各恰含一行引用，渲染产物全文未通读）；其余 U 项不属本冒烟，状态不变。

**附带观察（设计稿须处理）**：
① 标签钉版写法可用：Skills CLI 1.10.1 的 `add --help` 同样没有 ref 类旗标，但接受 `<仓库>/skills/<模块>#<标签>` 源串写法，与库 README「BMAD 完整链升级」清单第 4 步「skills CLI 无 ref 旗标，先克隆并检出再本地路径安装」的口径不符（该口径出自 2026-10-18 冒烟时 npx 10.9.3 的 `--help` 实测：无 `--ref` 旗标；本批未用旗标，改用源串后缀即生效）。
② `setup.py --status` 会联网：它读取上游 main 上的模块清单并报 `update.state`（本批 `pinned`）、`pinned_ref`（`v7.2.0`）、`source_version`（本批 `7.2.1`）——钉版与漂移在 status 里可见，但该命令不是纯本地命令；第二次读取时 creative 模块读数为 `could-not-check`，原因未查。
③ 上游已发布 v7.2.1：标签 `5b9138e610fb5f9d16e302b4be3f5f031f440864`（`git ls-remote` 实测，与当时 main HEAD 同值），发布于 2026-12-07T02:39:26Z。只读比对 `v7.2.0...v7.2.1`＝14 个提交、105 个文件；注入面相关文件（config_utils.py、resolve_customization.py、render_skill.py、全部 customize.toml 与 SKILL.md）不在改动清单内；安装面改动 12 个文件（脚本四件：setup.py 由整目录替换改为原地更新 setup 自有文件并原子写配置、knowledge.py、migrate_v6.py、tickets.py；五个模块记录的版本号；setup.md／migration-1.toml／ticketing-setup.md 各一行）。本记录全部读数取自 v7.2.0，v7.2.1 下未实跑。
④ 旧启动集并存即重复注入（A7）：采用规则文件后，实例里的旧 26 件必须移除。
⑤ 规则键不匹配只在 `--check` 里告警：渲染前的持久层校验只查 `<技能>.toml` 与 `<技能>.user.toml`（键未声明即中止），规则文件里的多余键在渲染路径被静默过滤。
⑥ 团队层 `rules.toml` 没有工作树回退：只有个人层 `*.user.toml` 会回退到主检出；工作树自身无 `_bmad/` 时根发现落到主检出（A6）。

**偏差与例外**（逐条留痕）：① 执行上游代码——库主 2026-12-07 授权，限新建临时目录（任务卡/2026-12-07-BMAD-v720重钉批T0冒烟-任务卡.md 例外 1）。② 配置问题取默认值（同卡例外 3）。③ A3 未执行，记 INCONCLUSIVE（同卡例外 2）。④ 驱动脚本缺陷一次：A6 第②步后漏一行解析，抛 NameError，该步 finally 已恢复现场；残缺首轮整体留档（`logs/r1-partial-driverbug/`），修复后两轮用同一版驱动整体重跑。判分脚本缺陷两处（名单按序比对、环境轮重复步）、预测脚本层级假设两处（快照为 `skills/<模块>/<技能>/` 两级）——均被断言拦下，未产生错误读数。⑤ 任务卡开工前勘误两处（探针目标技能改 bmad-facilitate、A9 报错条目字段），均在上游代码执行之前（时序仅有会话记录为证，见任务卡例外 7）。⑥ A6 第③步：AGENTS.md 受跟踪，随检出出现在工作树里，判别前先把它临时移走，事后核哈希。⑦ 安装位形态为实体复制，无 `.agents/skills/` 主拷贝与符号链接，与 2026-10 两批记录的形态不同（那两批未显式指定 `--agent`；成因未查）。⑧ 沙箱暂不清理：若库主裁定目标版本改取 v7.2.1，须在新沙箱重跑，驱动脚本与本轮日志留作对照；清理座位＝重钉批收口。

**未验证项**：A3；v7.2.1 下未实跑；仅 Windows 单机单次环境（macOS／Linux、长路径、中文路径未测）；薄壳渲染产物只核了引用行；分析卡其余 U 项（推导表重锚、迁移对具体实例、正式重验等）不属本冒烟。

**取证口径**：`python -I -X utf8 <沙箱>\scripts\smoke_t0.py <步> --round r1|r2`（步＝a1 a2 a4 a5 a6 a7 a8 a9）；每步全量落 `<沙箱>\logs\<轮>\<步>-<序号>.log`（命令行、cwd、退出码、stdout、stderr，不覆盖旧档）；改现场的步骤 try/finally 恢复并核 sha256；判分 `judge.py` 先比两轮 summary 逐字节、再逐键对预期，读数缺失即 INCONCLUSIVE。

## BMAD v7.2.1 重跑记录（2026-12-07，沙箱）

**缘起**：库主 2026-12-07 裁定「1、取 v7.2.1。」——重钉目标版本由 v7.2.0 改取 v7.2.1。上一节「未验证项」里的「v7.2.1 下未实跑」与附带观察③末句自此销账：按同一定义在新沙箱把 T0 重跑一遍，并与上一节读数比对。

**环境与口径**：新沙箱 `C:\Users\jy238\AppData\Local\Temp\vibe-bmad-v721-smoke-20261207\`（记作 `<S2>`），与上一节沙箱互不接触；比对用快照取自 v7.2.1 源码包抽出的 `skills/` 目录（只读）。驱动脚本 `smoke_t0.py` 与上一节是同一份，只改快照目录一处；判分脚本 `judge.py` 只改标签与版本号取值。预期值与预测文件沿用上一节、未重订（预测文件两沙箱 sha256 相同：`cba6da3d0f0105a016a27f4a5f510146f61140b1b0d867485555de3d68ba2e2b`）。差异原文（`diff` 输出，逐字；左为上一节脚本，右为本节脚本）：

```
27c27,28
< SNAP = Path(r'C:\Users\jy238\AppData\Local\Temp\vibe-bmad-v720-20261206\src-v720\skills')
---
> assert os.environ.get('SMOKE_SNAP'), 'SMOKE_SNAP (snapshot skills dir) required'
> SNAP = Path(os.environ['SMOKE_SNAP'])
```

```
125a126,127
>     TAG = os.environ.get('SMOKE_TAG') or 'v7.2.0'
>     VER = TAG.lstrip('v')
135c137
<         pinned_ok += int('Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.0 (skills/%s)' % m in t)
---
>         pinned_ok += int('Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ %s (skills/%s)' % (TAG, m) in t)
138c140
<     out.append('J|S1|%s|install_rc_ok=%d/5 source_pinned_v720=%d/5 skills_total=%s|' % (s1_state, rc_ok, pinned_ok, srow.get('total', 'ABSENT')))
---
>     out.append('J|S1|%s|tag=%s install_rc_ok=%d/5 source_pinned=%d/5 skills_total=%s|' % (s1_state, TAG, rc_ok, pinned_ok, srow.get('total', 'ABSENT')))
149c151
<             mods5 = len([m for m in d.get('modules', []) if m.get('version') == '7.2.0'])
---
>             mods5 = len([m for m in d.get('modules', []) if m.get('version') == VER])
154c156
<     out.append('J|S2|%s|status_reads=%d setup_rc=%s first_status_bmad_exists=%s modules_720_in_last_status=%d|' % (
---
>     out.append('J|S2|%s|status_reads=%d setup_rc=%s first_status_bmad_exists=%s modules_tag_in_last_status=%d|' % (
```

四份脚本的 sha256（`sha256sum` 输出逐字；前两份属上一节沙箱，后两份属 `<S2>`）：

```
13f8ade688c6cdccd9fa80bf6201eec216de92fb354cd85d9d7b19d785e9fa9c */tmp/vibe-bmad-v720-smoke-20261207/scripts/smoke_t0.py
9f98551a99c508f66cc5586a3e864f8fdbedaa2dfbbb93e44304fe05977cb9b8 */tmp/vibe-bmad-v721-smoke-20261207/scripts/smoke_t0.py
60b30f4b6a189fbe7d0e6aabfd66872993e2e75f45d8f475e8c333150adc3106 */tmp/vibe-bmad-v720-smoke-20261207/scripts/judge.py
d39fae7014a87c7088117c56234f372ac2bc57d1374782dc2b46bc72e21e0de7 */tmp/vibe-bmad-v721-smoke-20261207/scripts/judge.py
```

**环境轮读数**（环境准备脚本整体退出码 0——脚本内任一步非零即中止；以下逐字取自 `<S2>\logs\`：`X|V721-STATUS-*` 三行是脚本按上一节同式、从三份 status 输出生成的摘要行，安装五行是各模块日志的 START／RC／END／Source 行按模块拼接，其余为日志原行）：

```
ENV START 2026-12-07T12:53:19Z
ENV END 2026-12-07T12:54:59Z rc=0
S1|RC: 0 RC: 0 RC: 0 RC: 0 RC: 0
START: 2026-12-07T12:53:19Z  RC: 0  END: 2026-12-07T12:53:35Z  Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.1 (skills/core-tools)
START: 2026-12-07T12:53:42Z  RC: 0  END: 2026-12-07T12:53:59Z  Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.1 (skills/method)
START: 2026-12-07T12:53:59Z  RC: 0  END: 2026-12-07T12:54:20Z  Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.1 (skills/toolsmith)
START: 2026-12-07T12:54:20Z  RC: 0  END: 2026-12-07T12:54:34Z  Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.1 (skills/founder)
START: 2026-12-07T12:54:34Z  RC: 0  END: 2026-12-07T12:54:49Z  Source: https://github.com/bmad-code-org/BMAD-METHOD.git @ v7.2.1 (skills/creative)
X|RULES|ok=1 blocks_toml=1 bytes=577 sha256=1b9b3ae5927ce6bcdb9d60ce66666e7642507c7c22a485d329a03f81d12a8439 ids=vibe-constitution-workflow,vibe-constitution-agent
P|SKILLS|total=31 with_customize=25 without_customize=6
P|A1|warn_skills=10 names=bmad-creative-agent-director,bmad-founder-agent-advisor,bmad-agent-analyst,bmad-agent-architect,bmad-agent-dev,bmad-agent-pm,bmad-agent-po,bmad-agent-ux-designer,bmad-eval,bmad-toolsmith
P|A8|with_ref=24 without_ref=7 names=bmad,bmad-customize,bmad-eval,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith
S|SELFTEST|cases=17 pass=17 ok=1
X|V721-STATUS-1|bmad_exists=False current=False next=bmad setup shared_scripts=missing pending_questions=1 modules=core-tools:7.2.1:current:None source_version=7.2.1
X|V721-STATUS-2|bmad_exists=True current=False next=bmad setup shared_scripts=current pending_questions=4 modules=core-tools:7.2.1:current:None,creative:7.2.1:current:None,founder:7.2.1:current:None,method:7.2.1:current:None,toolsmith:7.2.1:current:None source_version=7.2.1
X|V721-STATUS-3|bmad_exists=True current=True next=None shared_scripts=current pending_questions=0 modules=core-tools:7.2.1:current:None,creative:7.2.1:current:None,founder:7.2.1:current:None,method:7.2.1:current:None,toolsmith:7.2.1:current:None source_version=7.2.1
S|STATUS|rc=0 bmad_dir_exists=0 config_exists=0 json_keys=bmad,bmad_exists,current,custom_gitignore,custom_not_renamed,custom_renames,custom_unused,duplicate_skills,install_offers,missing_module_records,mode,module,modules,next,pending_defaults,pending_questions,problems,retired_skills,scopes,shared_scripts,unmet_recommendations,unmet_requirements
S|QUESTIONS|rc=0 questions=1 modules=core-tools=1 defaults_all_accepted=1
S|SETUP|rc=0 answers_used=1 bmad_dir=1 config=1 scripts_dir=1 custom_dir=1 files=14
S|PLACE|rules_sha_equal_draft=1 rules_sha=1b9b3ae5927c agents_sha=b9abcf746a7b
S|PROBE|skills=12 with_customize=8 names=bmad,bmad-advanced-elicitation,bmad-brainstorming,bmad-customize,bmad-deep-recon,bmad-facilitate,bmad-forge-idea,bmad-ingest,bmad-party-mode,bmad-review,bmad-shard-pro,bmod-core-tools chk_rc=0 ok=1 error_kinds=[] warn_kinds=[] resolve_rc=0 resolve_ref=1
S|SKILLS|total=31 with_customize=25 without=6 thin_shells=8 thin=bmad-agent-dev,bmad-agent-po,bmad-build,bmad-build-auto,bmad-code-review,bmad-qa-generate-e2e-tests,bmad-retrospective,bmad-walkthrough same_as_snapshot=56 crlf_only=56 differ=0 no_snapshot=0 redirected_dirs=0
S|STATUS|rc=0 bmad_dir_exists=1 config_exists=1 json_keys=bmad,bmad_exists,current,custom_gitignore,custom_not_renamed,custom_renames,custom_unused,duplicate_skills,install_offers,missing_module_records,mode,module,modules,next,pending_defaults,pending_questions,problems,retired_skills,scopes,shared_scripts,unmet_recommendations,unmet_requirements
S|QUESTIONS|rc=0 questions=4 modules=creative=2,founder=1,method=1 defaults_all_accepted=1
S|SETUP|rc=0 answers_used=1 bmad_dir=1 config=1 scripts_dir=1 custom_dir=1 files=19
S|STATUS|rc=0 bmad_dir_exists=1 config_exists=1 json_keys=bmad,bmad_exists,current,custom_gitignore,custom_not_renamed,custom_renames,custom_unused,duplicate_skills,install_offers,missing_module_records,mode,module,modules,next,pending_defaults,pending_questions,problems,retired_skills,scopes,shared_scripts,unmet_recommendations,unmet_requirements
S|PLACE|rules_sha_equal_draft=1 rules_sha=1b9b3ae5927c agents_sha=b9abcf746a7b
```

**两轮读数**（同一驱动独立跑 r1、r2；判分脚本先比两轮汇总逐字节，再逐键对预期）：

```
driver_sha256_16=9f98551a99c508f6
START 2026-12-07T12:55:26Z
DONE r1 2026-12-07T12:57:12Z
DONE r2 2026-12-07T12:58:58Z
END 2026-12-07T12:58:58Z
J|ROUNDS|equal=1 r1_steps=8 r2_steps=8
J|A1|PASS|all 9 keys as expected|S|A1|checked=25 ok=25 not_ok=0 error_total=0 rc_nonzero=0 warn_kinds=unmatched-rule-key warn_skills=10 unmatched=10 unmatched_names=bmad-agent-analyst,bmad-agent-architect,bmad-agent-dev,bmad-agent-pm,bmad-agent-po,bmad-agent-ux-designer,bmad-creative-agent-director,bmad-eval,bmad-founder-agent-advisor,bmad-toolsmith
J|A2|PASS|all 5 keys as expected|S|A2|thin=8 names=bmad-agent-dev,bmad-agent-po,bmad-build,bmad-build-auto,bmad-code-review,bmad-qa-generate-e2e-tests,bmad-retrospective,bmad-walkthrough rc_ok=8 halt=0 ref_counts=bmad-agent-dev=1,bmad-agent-po=1,bmad-build=1,bmad-build-auto=1,bmad-code-review=1,bmad-qa-generate-e2e-tests=1,bmad-retrospective=1,bmad-walkthrough=1 facilitate_rc=0 facilitate_ref=1
J|A4|PASS|all 7 keys as expected|S|A4|missing_rc=1 missing_ok=0 missing_kinds=missing-file-ref missing_target=AGENTS.md restored_rc=0 restored_ok=1 restored_sha_equal=1
J|A5|PASS|all 5 keys as expected|S|A5|check_rc=1 check_kinds=invalid-rules resolve_rc=1 resolve_err_has_unsupported_top_level=1 restored_sha_equal=1
J|A6|PASS|all 15 keys as expected|S|A6|wt_has_bmad=0 wt_has_agents=1 rc1=0 ok1=1 main_rules_in_checked=1 rc2=1 ok2=0 kinds2=missing-file-ref rc3=1 ok3=0 kinds3=missing-file-ref wt_rules_in_checked=1 rc4=0 ok4=1 main_agents_sha_equal=1 cleaned=1
J|A7|PASS|all 6 keys as expected|S|A7|files=26 with_resolve_ref=2 with_render_ref=2 with_rc=0,0,0 with_ok=1 with_error_kinds= with_warn_total=0 thin_rendered=8 thin_halt_with_old=0 thin_halt_names= removed_resolve_ref=1 removed_render_ref=1 removed_rc=0,0 dir_restored=1
J|A8|PASS|all 8 keys as expected|S|A8|total=31 with_ref=24 without=7 without_names=bmad,bmad-customize,bmad-eval,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith rc_nonzero=6 rc_nonzero_names=bmad,bmad-customize,bmad-shard-pro,bmod-core-tools,bmod-method,bmod-toolsmith neg_with_ref=0 neg_rc_nonzero=6 restored_with_ref=24 restored_equal=1 restored_sha_equal=1
J|A9|PASS|all 16 keys as expected|S|A9|pre_existing=0 rc1=0 entries1=2 literal1=1 outer_abs1=1 order_abs_first=1 rc2=0 entries2=1 literal2=1 rc3=1 ok3=0 kinds3=missing-file-ref file3_is_outer_rules=1 target3=AGENTS.md rc3b=0 ok3b=1 rc4=0 entries4=1 cleaned=1
J|A3|NOT_RUN|by design: needs a live harness session (task card exception 2)|
J|S1|PASS|tag=v7.2.1 install_rc_ok=5/5 source_pinned=5/5 skills_total=31|
J|S2|PASS|status_reads=3 setup_rc=0,0 first_status_bmad_exists=0 modules_tag_in_last_status=5|
J|TOTAL|pass=8 fail=0 inconclusive=0 rounds_equal=1 not_run=A3
```

**与 v7.2.0 那轮的比对**（脚本逐字节比对）：

- 八条断言行（`S|A1`…`S|A9`）：v7.2.1 的 r1、r2 与 v7.2.0 的 r1、r2 四份汇总文件 sha256 相同（`b43bfc0f5ff8b5e97753283e6d3cc69edbb007ac7f7b12eb460dce4f40a00670`）。
- 环境轮汇总行：两沙箱 `logs\s\summary.txt` 十一行逐字相同。预测文件、规则文件草案的 sha256 也相同（规则草案 `1b9b3ae5927ce6bcdb9d60ce66666e7642507c7c22a485d329a03f81d12a8439`）。
- 除时间戳外，不同的只有三类：安装日志 Source 行的标签（`@ v7.2.1`）；`--status` 的读数（见下两条）；驱动与判分脚本的 sha256。
- `--status` 的 `update.state`：v7.2.0 沙箱报 `pinned`、`pinned_ref=v7.2.0`；v7.2.1 沙箱五模块均报 `current`、`pinned_ref` 为空（首模块的 update 字段全文只有 state、source、source_version 三键）——读取时上游 main 与 v7.2.1 同版。〔推断〕上游 main 再前进后，同一安装会改报 `pinned`、`pinned_ref=v7.2.1`；未实测。
- v7.2.1 这一轮 `--status` 三次读取五模块都有读数，未再出现上一节的 `could-not-check`（一次样本，上一节那次的原因仍未查）。

**结论（三态）**：注入面方案（分析卡 §5.5）的运行结论对两个标签相同——A1、A2、A4–A9 两轮恰等全 PASS＝**PASS**，条件＝Windows＋上游标签 v7.2.0 或 v7.2.1＋五模块 31 件全装＋沙箱单机。A3（真实激活里宪法内容是否到达模型上下文）仍为 **NOT_RUN／INCONCLUSIVE**。

**上游侧差异**（只读比对；数据取自 2026-12-07 的 GitHub compare 接口与标签源码包）：`v7.2.0...v7.2.1`＝14 个提交、105 个文件（其中删除件 3 个）；`skills/` 下 12 个——脚本 4 个（knowledge.py、migrate_v6.py、setup.py、tickets.py）、模块记录 5 个、说明页与迁移配置 3 个。注入面相关文件（config_utils.py、resolve_customization.py、render_skill.py、全部 customize.toml 与 SKILL.md）不在改动清单内。分析卡表 A 指向上游文件的锚点共 210 个，落在改动文件上的 37 个里：9 个行号不变、28 个移行、0 个失效。移行清单（路径为上游仓库内路径；`行→行`＝v7.2.0→v7.2.1）：

```
K17 CHANGELOG.md:9→25
K18 CHANGELOG.md:60→76
K24 .pre-commit-config.yaml:34→36
K25 CHANGELOG.md:85→101
K5 AGENTS.md:31→32
K6 AGENTS.md:40→42
K7 AGENTS.md:30→31
K8 AGENTS.md:33→34
M1 CHANGELOG.md:5→21
M10 CHANGELOG.md:35→51
M11 CHANGELOG.md:62→78
M12 CHANGELOG.md:64→80
M13 CHANGELOG.md:66→82
M14 CHANGELOG.md:66→82
M15 CHANGELOG.md:68→84
M16 CHANGELOG.md:70→86
M17 CHANGELOG.md:33→49
M18 CHANGELOG.md:21→37
M19 CHANGELOG.md:51→67
M2 CHANGELOG.md:10→26
M3 CHANGELOG.md:11→27
M4 CHANGELOG.md:12→28
M5 CHANGELOG.md:13→29
M6 CHANGELOG.md:14→30
M7 CHANGELOG.md:19→35
M8 CHANGELOG.md:20→36
M9 CHANGELOG.md:33→49
S16 skills/method/bmod-method/scripts/tickets.py:2296→2317
```

行号不变：G14、N20、N43、N44、N49、N74、N82、N83、S9。分析卡锚点仍钉 v7.2.0 快照、本节未改；重钉批设计稿起草时改锚 v7.2.1。

**偏差与例外**：① 沙箱执行沿用库主 2026-12-07 的授权（上一节①）。② 两个沙箱均暂不清理，清理座位＝重钉批收口（上一节⑧）。③ 落库面与上一节相同（T0 任务卡例外 8 所列），不另立例外。④ 本节读数除标〔推断〕的一句外，均为机检行或脚本比对结果；`--status` 状态字段的含义取自输出原文，未读上游源码核对。

**未验证项**：A3；v7.2.1 改动过的 `setup.py`（原地更新 `_bmad/`）只走了全新安装的默认路径，升级路径未测（属实例迁移，分析卡 U 项）；其余同上一节。

**取证口径**：同上一节；环境准备＝`run_env.sh`（顺序与 v7.2.0 那轮相同），两轮与判分命令同上一节，比对＝本节「与 v7.2.0 那轮的比对」所列脚本比对。

## v7.2.1 重验记录（V1–V16，2026-12-08）

**口径**：执行起点＝`bef6518`，规则面翻转＝提交 `eff73e4`（批三十提交一），上游钉版＝标签 `v7.2.1`（`refs/tags/v7.2.1^{}`＝`5b9138e610fb5f9d16e302b4be3f5f031f440864`，执行前置 `git ls-remote` 只读复核无更高版本）。静态步（V1–V9、V11–V14、V16）对 v7.2.1 取证快照 `<SNAP>`（`%TEMP%\vibe-bmad-v721-delta\src-v721-full\BMAD-METHOD-7.2.1`，非耐久，保留期至本批收口）只读核对，不执行任何上游代码；动态步（V10、V15）按库主 2026-12-08 裁定（议3）引上一节 T0 v7.2.1 轮读数、库侧未重跑；库面三条命令（B7、B8、旧口径词）在提交一前对最终工作树执行。读数汇总另见 `任务卡/2026-12-08-BMAD-v721重钉批-执行记录卡.md`。

| 步 | 命中文件 | 原句／关键读数 | 取回命令 | 三态 |
|---|---|---|---|---|
| V1 | `<SNAP>/skills/<模块>/<技能>/SKILL.md`（31 件） | 输出仅 `V1-DONE`（0 MISSING、0 NO-DESC） | `(cd "$SNAP" && for s in core-tools/bmad … creative/bmad-creative-agent-director; do test -f "skills/$s/SKILL.md" \|\| echo "MISSING: $s"; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 \|\| echo "NO-DESC: $s"; done; echo V1-DONE)`（全名单同契约页 V1） | PASS |
| V2 | `skills/method/bmad-build/plan-template.md` | `:15` `context: []`；`:23` `<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">`；`:25-29` `## Intent`＋`**Traces:** REQ_INV_OKR_IDS`；`:35-40` `## Boundaries & Constraints`＋`Delete this section if route is oneshot.`；`:44-52` `## I/O & Edge-Case Matrix`＋编号列 `\| REQ-01 \|`／`\| INV-1 \|`；`:64` `## Tasks & Acceptance`；`:77` `## Implementation Notes`；`:83` `## Plan Change Log`；`:105` `## Verification` | `grep -n -E 'frozen-after-approval\|human-owned intent\|Boundaries\|I/O & Edge-Case Matrix\|Tasks & Acceptance\|Verification\|context:\|Delete .* if route is oneshot\|Intent\|Plan Change Log\|Implementation Notes' "$SNAP/skills/method/bmad-build/plan-template.md"` | PASS |
| V3 | `skills/method/bmad-build/step-03-implement.md`、`skills/method/bmad-build/customize.toml`、`skills/method/bmad-build/plan-template.md` | `step-03:33` `so never pre-load and paste those files into the dispatch.`；`customize.toml:88` `Load every file listed in its frontmatter \`context:\` before you start.`；`customize.toml:121` 评审提示同载；`plan-template.md:15` `paths the implementer and reviewer should load directly` | `grep -n -i -E 'pre-load\|paste\|Load every file\|context:' "$SNAP/skills/method/bmad-build/step-03-implement.md" "$SNAP/skills/method/bmad-build/customize.toml" "$SNAP/skills/method/bmad-build/plan-template.md"` | PASS |
| V4 | `skills/method/bmad-project-context/SKILL.md`、`references/template.md` | `template.md:17,52` `<!-- bmad:context -->`／`<!-- /bmad:context -->`；`SKILL.md:72` `On approval, splice between the markers — the splice itself touches nothing outside them.` | `grep -n -i -E 'bmad:context\|touches nothing outside' "$SNAP/skills/method/bmad-project-context/SKILL.md" "$SNAP/skills/method/bmad-project-context/references/template.md"` | PASS |
| V5 | `docs/customize/customize-bmad.md`、`skills/core-tools/bmad-customize/references/central-and-rules.md`、`docs/reference/configuration.md`、`skills/method/bmad-build/customize.toml` | `central-and-rules.md:26` `Precedence (lowest to highest): <skill-dir>/customize.toml < rules.toml < <skill>.toml < rules.user.toml < <skill>.user.toml.`；`configuration.md:149,181,192-194` 五层合并、Keep Override Files Sparse、表递归合并、`code`/`id` 键控替换或追加、其余数组追加；`customize.toml:24,27` `prefixed with "file:"`、`persistent_facts = []` | `grep -n -i -E 'rules\.toml\|sparse\|file:\|persistent_facts\|code.*id\|precedence' "$SNAP/docs/customize/customize-bmad.md" "$SNAP/skills/core-tools/bmad-customize/references/central-and-rules.md" "$SNAP/docs/reference/configuration.md" "$SNAP/skills/method/bmad-build/customize.toml"` | PASS |
| V6 | `tools/ticket-tree-rules.md`、`skills/method/bmad-agent-po/references/board.md`、`skills/method/bmad-build/step-01-clarify-and-route.md` | `ticket-tree-rules.md:57` `\| \`done\` \| the user, or an orchestrator, through \`tickets.py mark\` \|`；`:61` `No skill moves a ticket past \`built\``；`board.md:54` `\`mark\` writes only the plan; the checks here are yours.`；`step-01:53` `Never write to a ticket file, and never run \`pull\` or \`mark\`.` | `grep -n -i -E 'frontmatter\|past \`built\`\|tickets\.py mark\|writes only the plan\|never run \`pull\` or \`mark\`' "$SNAP/tools/ticket-tree-rules.md" "$SNAP/skills/method/bmad-agent-po/references/board.md" "$SNAP/skills/method/bmad-build/step-01-clarify-and-route.md"` | PASS |
| V7 | `skills/core-tools/bmad/scripts/`（`render_skill.py`、`resolve_customization.py`、`config_utils.py`）＋8 件薄壳 `SKILL.md` | 三脚本在位；`render_skill.py:976` `# Printed, not named: a file the model is told to read may be read only in part.`；8 件薄壳（bmad-agent-dev、bmad-agent-po、bmad-build、bmad-build-auto、bmad-code-review、bmad-qa-generate-e2e-tests、bmad-retrospective、bmad-walkthrough）均含 `The command prints the skill's workflow: follow it. \`HALT: <reason>\`: report the reason and stop.` | `ls -1 "$SNAP/skills/core-tools/bmad/scripts/" && grep -n -F 'Printed, not named' "$SNAP/skills/core-tools/bmad/scripts/render_skill.py"` 及 8 件 `grep -n -E 'render_skill\.py\|HALT:'` | PASS |
| V8 | `skills/method/bmad-agent-po/references/spec.md` | `:24` `Each run derives the derived lines ... from the memlog plus cited sources.`；`:26` `On a container, SPEC is the only writer of those derived lines; a change goes to the memlog, never into them by hand.` | `grep -n -i -E 'single writer\|re-render\|memlog\|only writer' "$SNAP/skills/method/bmad-agent-po/references/spec.md"` | PASS |
| V9 | `skills/method/bmad-build/step-04-review.md`、`skills/method/bmad-build/step-03-implement.md` | `step-04:59` `Verify the finding's claim.`；`:60` `Render exactly one verdict`；`step-03:45,47` `### Matrix Test Audit`＋`counts as missing.`；负向断言先证可读可跑（`wc -l` 得 109、`grep -c -F 'verdict'` 得 7），`grep -c -F 'bmad-code-review'` 得 0 | `grep -n -i -E 'Verify the finding\|exactly one verdict\|counts as missing\|Matrix Test Audit' …` 及 `wc -l`＋`grep -c -F 'verdict'`＋`grep -c -F 'bmad-code-review'` | PASS |
| V10 | 引上一节 T0 v7.2.1 轮（沙箱 `<S2>`；**库侧未重跑**） | `J\|A1\|PASS\|all 9 keys as expected\|S\|A1\|checked=25 ok=25 not_ok=0 error_total=0 rc_nonzero=0 warn_kinds=unmatched-rule-key warn_skills=10 …`；`J\|A8\|PASS\|all 8 keys as expected\|S\|A8\|total=31 with_ref=24 without=7 … neg_with_ref=0 … restored_with_ref=24`；`J\|TOTAL\|pass=8 fail=0 inconclusive=0 rounds_equal=1 not_run=A3`；落库件 `scaffold-bmad/_bmad-custom-启动集/rules.toml` 577 字节、sha256 `1b9b3ae5927ce6bcdb9d60ce66666e7642507c7c22a485d329a03f81d12a8439` 与 T0 草案逐字节相同 | 引本文件「BMAD v7.2.1 重跑记录（2026-12-07，沙箱）」节；落库件核 `wc -c` 与 `sha256sum`（库侧未重跑上游脚本） | PASS（引 T0；A3 未验） |
| V11 | `tools/ticket-tree-rules.md`、`skills/method/bmad-agent-po/references/spec.md`、`skills/method/bmod-method/scripts/tickets.py` | `ticket-tree-rules.md:37` `Traceability audit (\`tickets.py trace\`)`；`spec.md:98` `6. Upstream IDs ... stay verbatim and are never reused or renumbered.`；`tickets.py:40-41` `Exit 0 on success, 1 on a malformed tree, 2 when the store forbids the operation.` | `grep -n -i -E 'never reused\|never renumbered\|Traceability audit\|Exit 0 on success' …`＋`sed -n '38,45p' "$SNAP/skills/method/bmod-method/scripts/tickets.py"` | PASS |
| V12 | `skills/method/bmad-agent-po/references/spec.md` | `:83` `- **Adopted** files keep their names and are never edited or duplicated: upstream intent inputs SPEC derives from go in \`sources:\`, and downstream build or verification contracts (\`prd-*\`, \`DESIGN.md\`, \`EXPERIENCE.md\`, \`arch-*\`, \`contract.yaml\`, test docs) go in \`companions:\` (a PRD used for both sits in both).` | `sed -n '78,90p' "$SNAP/skills/method/bmad-agent-po/references/spec.md"` | PASS |
| V13 | 五件 `retired.toml`（`bmod-core-tools`、`bmad-creative-agent-director`、`bmad-founder-agent-advisor`、`bmod-method`、`bmod-toolsmith`）＋库面 B8 扫描 | 五件均含 `# ... A retired name is never reused.`；`renamed`/`removed` 表在位（founder 件仅 `removed = ["bmod-founder"]`）；库面 B8 名册 98 行（等于解析读数 98）、命中 0 行（`B8-DONE`） | `find "$SNAP/skills" -name retired.toml \| sort` 及逐件 `grep -n -E 'never reused\|renamed\|removed'`＋下文 B8 命令 | PASS |
| V14 | `tools/ticket-tree-rules.md` | `:22` `The tree is \`{output_folder}/{active_initiative}\``；`:23` 容器自带 `<type>-<slug>.md`、`tickets/` 下放 `tickets.toml`、子容器与叶计划；`:24` `Pre-commitment and standalone runs ... write loose under \`{output_folder}/\` ... move them inside the new container and cite their moved paths in \`sources:\`` | `sed -n '1,40p' "$SNAP/tools/ticket-tree-rules.md"` | PASS |
| V15 | 引上一节 T0 v7.2.1 轮（沙箱 `<S2>`；**库侧未重跑**） | `J\|A2\|PASS\|all 5 keys as expected\|S\|A2\|thin=8 names=bmad-agent-dev,bmad-agent-po,bmad-build,bmad-build-auto,bmad-code-review,bmad-qa-generate-e2e-tests,bmad-retrospective,bmad-walkthrough rc_ok=8 halt=0 ref_counts=…各=1`；`J\|TOTAL\|pass=8 fail=0 inconclusive=0 rounds_equal=1 not_run=A3` | 引本文件「BMAD v7.2.1 重跑记录（2026-12-07，沙箱）」节（库侧未重跑上游脚本） | PASS（引 T0） |
| V16 | `docs/start/install-bmad.md`、`skills/core-tools/bmad/scripts/config_utils.py`、库根 `AGENTS.md` | `install-bmad.md:157` `A linked worktree needs no setup of its own: it uses the main checkout's \`_bmad/\` unless it has its own.`；`config_utils.py:136,239,250-260` `_find_worktree_roots`／`find_worktree_main_root`／`_worktree_counterpart_root` 映射主检出（注：anchor C5 的 `:724` 相对路径回退行已于设计稿表 A 回源 311/311 核实，本会话补读该行前宿主机于 20:40 清理了 `%TEMP%` 快照，本轮未复读 `:724`）；`git ls-files --error-unmatch AGENTS.md` 输出 `AGENTS.md` | `grep -n -i -E 'linked worktree\|no setup of its own' "$SNAP/docs/start/install-bmad.md"`、`sed -n '250,305p' "$SNAP/skills/core-tools/bmad/scripts/config_utils.py"`、`git ls-files --error-unmatch AGENTS.md` | PASS（`:724` 沿设计稿表 A 311/311，本轮未复读） |

**库面三条只读命令（T4，提交一前于库根 Git Bash 对最终工作树执行）**：

- **B7 契约引用对账**：`SNAP=<SNAP>; LC_ALL=C grep -ohE '\`(skills|tools|docs)/[A-Za-z0-9_./-]+/[A-Za-z0-9_./-]*\`' scaffold-bmad/兼容性契约-BMAD.md scaffold-bmad/流程契约-BMAD.md scaffold-bmad/AGENTS.md README.md | tr -d '\r\`' | grep -vE '^docs/[0-9]{2}-' | sort -u | while read -r p; do test -e "$SNAP/$p" || echo "MISSING: $p"; done; echo B7-DONE` → 输出仅 `B7-DONE`（提取去重路径 19 条、0 MISSING；开工基线 `bef6518` 为 9 行 MISSING＋`B7-DONE`）。
- **B8 退役旧名扫描**：`SNAP=<SNAP>; W=<工作件>; LC_ALL=C find "$SNAP/skills" -name retired.toml | sort > "$W/retired-files.txt"; while read -r R; do sed -E 's/to = "[a-z0-9-]+"//g' "$R" | grep -oE '"[a-z0-9-]+"' | tr -d '"\r'; done < "$W/retired-files.txt" | LC_ALL=C sort -u > "$W/retired-names.txt"; wc -l < "$W/retired-names.txt"; grep -n -F -f "$W/retired-names.txt" scaffold-bmad/兼容性契约-BMAD.md scaffold-bmad/流程契约-BMAD.md scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md scaffold-bmad/00-项目入口.md README.md AGENTS.md CLAUDE.md 00-项目入口.md docs/*.md docs/*/*.md; echo B8-DONE` → 输出两行：`98` 与 `B8-DONE`（名册 98 等于解析读数 98、命中 0 行；开工基线 `bef6518` 为名册 98、命中 10 行／4 文件）。
- **旧口径词扫描**：`LC_ALL=C grep -n -E 'I1-I12|V1-V12|十二不变量|期望 26|克隆并检出|仪式链' AGENTS.md CLAUDE.md README.md 00-项目入口.md scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md scaffold-bmad/00-项目入口.md scaffold-bmad/流程契约-BMAD.md scaffold-bmad/兼容性契约-BMAD.md docs/*.md docs/*/*.md; echo LEX-DONE` → 输出仅 `LEX-DONE`（0 命中；开工基线 `bef6518` 为 23 行）。

## 注入面撤销记录（v1.36.0，2026-12-13）

**裁定**：库主 2026-12-13 裁定 A3（宪法经跨技能规则注入到达模型）不再跟进、销账；AGENTS.md 是代理指令的行业标准文件，主流 Agent 工具都会加载，不为极少数不加载它的宿主做适配；实例重复首验属无效流程，撤销。原话转录与批准记录＝库 `决策卡.md`「web-strike 首战审计裁定」段；逐处现文／拟文＝库 `任务卡/2026-12-13-BMAD注入面撤销-条款稿.md`。

**一次性验证的判定**：V10 核解析器把 `rules.toml` 解析出哪些注入项，V15 核八个薄壳技能渲染出的工作流全文是否完整、不以 `HALT:` 起；输入＝上游 v7.2.1 脚本＋库件 `rules.toml`，不随项目内容变化、无随机成分。输入不变则结果不变——重验只在库侧重钉时跑，实例不重复执行。实例侧脚本层（uv＋Python）跑不起来时由上游输出契约暴露（单行 `HALT: <reason>`、退出 1，见 I7），不静默，故不设实例首验。

**读数三处**（同一组检查，三处读数相同）：

| 时点 | 场合 | 读数 | 证据位 |
|---|---|---|---|
| 2026-12-07 | 库侧沙箱 T0 冒烟 v7.2.1 轮 | `checked=25 ok=25`、`with_ref=24 without=7`、`thin=8 rc_ok=8`，两轮恰等；A3 未执行 | 本文件「BMAD v7.2.1 重跑记录」节 |
| 2026-12-08 | 库侧正式重验 V10、V15 | 引上一行、未重跑 | 本文件「v7.2.1 重验记录」节 |
| 2026-12-11 | web-strike 首会话实例首验（真实安装位） | `VERDICT-TOTAL\|pass=10 fail=0 inconclusive=0`；三读数与库侧逐项同值 | web-strike `任务卡/2026-12-11-首会话-bmad-setup与实例首验.md` |

实例首验的代价＝现写取证驱动三易其稿（23,197 B，sha256 `06c598a6a6482bee0b124e35e3721a255e03d33642c35681cbca00ded899a964`）、uv 调用 264 次、17 分 06 秒；新增信息为零。

**A3 转录层读数**（2026-12-13 库侧只读审计；读数与取回口径＝库 `任务卡/2026-12-13-web-strike首战审计与BMAD优化实效回看-报告卡.md` 第四节、第十节）：需求、体验、架构、切片、实施五席的定制解析或渲染输出含 `file:{project-root}/AGENTS.md` 行；注入行出现后五席读取 `AGENTS.md` 均 0 次——该通道只送达路径指针，模型不跟随读取。宪法正文由宿主以合成消息在建会话 2–3 秒内注入上下文，七个席位本体与 17 个子代理均含。结论＝「宪法正文在模型上下文里」这一目标成立，达成通道是宿主原生加载，不是跨技能规则注入。

**撤销面**：7 件规则与说明文件（`兼容性契约-BMAD.md` 的 I5、I10、基线行、比对法末句、重验清单引言、V5、V10、V15；`流程契约-BMAD.md` 的一节首条、座位表三行、八节末条；`scaffold-bmad/AGENTS.md` 的参数卡两字段与块 3 三处；`README.md` 的模式表、维护检查、落位表与升级清单第 3、4、5、9 步；`docs/00-术语表.md` 两条；`PROMOTION.md` 影响面枚举；库根 `AGENTS.md` 参数卡计数），另删库件 1 件（`scaffold-bmad/_bmad-custom-启动集/rules.toml`，原 577 B、sha256 `1b9b3ae5927ce6bcdb9d60ce66666e7642507c7c22a485d329a03f81d12a8439`），本文件追加本节与下一节，CHANGELOG 记一行。

**实例迁移做法**：实例 `_bmad/custom/rules.toml` 与更早的旧启动集 26 件在下次同步时一次删除（README「BMAD 完整链升级」清单第 3 步）；宪法到达只认 `AGENTS.md` 宿主原生加载；开工比对①②不符时按钉版命令重装回基线，不自行跑重验清单。下游消费点清单见上述条款稿第三节。

## 安装器安全扫描记录（2026-12-11，实例取证转录）

转录自 agent-team `任务卡/2026-12-11-web-strike实例化.md` 未验证项②与其 `决策卡.md` 已决事项 9（实例侧取证件，非库内一手证据）。

- **读数**：skills@1.10.1 内置 Snyk 扫描（扫描日 2026-12-04～08）对 8／31 件报 FAIL——CRITICAL 7＝bmad、bmad-facilitate、bmad-party-mode、bmad-agent-po、bmad-build、bmad-code-review、bmad-walkthrough；HIGH 1＝bmad-qa-generate-e2e-tests；另 WARN 23 件。八件 FAIL 的逐件要点见 agent-team `任务卡/2026-12-10-立项调研-业界产品与论文.md` 第四节（要点为其主会话逐页读取结果页所得；core-tools 首次安装日志未存盘，扫描段取自同源同标签重跑）。
- **处置口径**（实例裁定，库只登记）：库主 2026-12-11 裁定接受、带三条防护继续用（原话「按你的建议裁定」）——①审查零发现合法、不许凑数；②审查只读、不自动打补丁；③任何写入必须回报。项目落点＝`_bmad/custom/bmad-build.toml`。
- **库侧注记**：该裁定属 agent-team，新实例是否沿用由实例自定；技能面由提交钉定，扫描器规则会变，重钉时随 V1 名册对新入册技能复看。

## 防护定制与 build-auto 治理入约记录（v1.38.0，2026-12-20）

**裁定与出处**：库主 2026-12-20 立批、九项待拍板按会话建议裁定、批准条款稿——原话与要点转录＝库 `决策卡.md`「BMAD 防护定制入库与 build-auto 两句半批」段与「批准（2026-12-20…）」段；逐处现文／拟文与落地读数＝库 `任务卡/2026-12-20-BMAD防护定制与build-auto两句半-条款稿.md`；一手实效证据的指针＝agent-team `任务卡/2026-12-20-防护定制与build-auto两句半-回流材料.md` 批件一与其设计稿「三条防护在 BMAD 无人值守下的落点」「库治理缺口的处置」两节（仓外取证件，非库内一手证据）。

**翻案注记（2026-12-20）**：本文件「安装器安全扫描记录」节「处置口径」与「库侧注记」两条所记“实例裁定，库只登记”“新实例是否沿用由实例自定”的口径，自 v1.38.0 起翻案——防护①的定制件改由库发范本（`scaffold-bmad/_bmad/custom/` 三件，随实例化落入项目 `_bmad/custom/`，见 兼容性契约-BMAD.md I15）；「注入面撤销记录」节「实例迁移做法」一句所记“旧启动集 26 件…一次删除”的口径，自 v1.38.0 起加三件保护与同名件判别（README「BMAD 完整链升级」清单第 3 步）。两处原文不改（append-only），以本段为准。

**范本登记**：三件正文段（自首个 `[` 行起的原字节）与抄录源 agent-team `团队/BMAD定制/` 同名件逐字节一致；字节数与 sha256 三值的权威位＝上述条款稿 A 组，落库后复核全等。

**V17 首验读数**（2026-12-20；对象＝落库后的库件三件。上游＝task-jar 已装件，`skills-lock.json` 31 条 `commit` 全等基线行 SHA、`ref` 全等 `v7.2.1`。调用＝系统 Python 3.11 直跑已装 `_bmad/scripts/resolve_customization.py`，参数同 V17 条②、未用 `uv run`（免在实例仓内触发环境同步；脚本自禁写字节码）。项目根两种取法：沙箱壳（三件副本，与库件逐字节相同）与原位（直接指库内 `scaffold-bmad/`）。因果层两轮恰等。全量输出为非耐久工作件，关键行逐字抄录于此）：

| 步 | 命令要点 | 关键读数（机检汇总行逐字抄录） | 三态 |
|---|---|---|---|
| V17① 静态 | 三件 instruction 与上游对应视角逐行比非空行 | `V17\|static\|bmad-build.blind-hunter\|upstream_lines=9\|override_lines=8\|common=7\|only_upstream=2\|only_override=1\|only_upstream_all_padding=True\|only_override_is_new_sentence=True`；`V17\|static\|bmad-build-auto.blind-hunter\|upstream_lines=9\|override_lines=8\|common=7\|only_upstream=2\|only_override=1\|only_upstream_all_padding=True\|only_override_is_new_sentence=True`；`V17\|static\|bmad-review.adversarial\|upstream_lines=14\|override_lines=13\|common=12\|only_upstream=2\|only_override=1\|only_upstream_all_padding=True\|only_override_is_new_sentence=True`。仅上游行＝发现下限句、`Find at least ten issues` 句与零发现重查句，仅范本行＝Zero findings 一句（三处逐行读过） | PASS |
| V17① 覆盖锚 | 读上游三份 `customize.toml` | `V17\|anchor\|bmad-build\|upstream_ids=blind-hunter,edge-case-hunter,verification-gap,intent-alignment\|name_equal=True\|upstream_review='quick'\|override_review=None`；`V17\|anchor\|bmad-build-auto\|upstream_ids=blind-hunter,edge-case-hunter,verification-gap,intent-alignment\|name_equal=True\|upstream_review='quick'\|override_review='thorough'`；`V17\|anchor\|bmad-review\|upstream_codes=adversarial,edge-case-hunter,verification-gap,structure,prose\|fields_equal=[True, True, True, True]`（该行末的 instruction 字段从略） | PASS |
| V17② `--check` ×3 | `--project-root <壳> --no-workspace --check` | `V17\|check\|bmad-build-auto\|ok=True\|errors=0\|warnings=0\|checked_files=1\|is_own_file=True`；`V17\|check\|bmad-build\|ok=True\|errors=0\|warnings=0\|checked_files=1\|is_own_file=True`；`V17\|check\|bmad-review\|ok=True\|errors=0\|warnings=0\|checked_files=1\|is_own_file=True` | PASS |
| V17② `--key` ×3 | 不带 `--check`；`--key workflow.thorough_lenses`（build-auto 另加 `--key workflow.review`）／`--key workflow.lenses` | `V17\|key\|bmad-build-auto\|workflow.thorough_lenses\|entries=4\|replaced=1\|new_sentence=True\|padding_hits=0\|names=blind-hunter,edge-case-hunter,verification-gap,intent-alignment\|review=thorough`；`V17\|key\|bmad-build\|workflow.thorough_lenses\|entries=4\|replaced=1\|new_sentence=True\|padding_hits=0\|names=blind-hunter,edge-case-hunter,verification-gap,intent-alignment`；`V17\|key\|bmad-review\|workflow.lenses\|entries=5\|replaced=1\|new_sentence=True\|padding_hits=0\|names=adversarial,edge-case-hunter,verification-gap,structure,prose` | PASS |
| 两轮恰等 | 同一组命令跑 A、B 两轮后 `diff -r` | `DIFF-AB rc=0 行数=0`；A 轮六次调用退出码均 0 | PASS |
| 原位复核 | `--project-root` 直接指库内 `scaffold-bmad`，三件各跑 `--check` | `INPLACE\|check\|bmad-build-auto\|ok=True\|errors=0\|warnings=0\|checked_files=['E:/AIProject/vibe-methods/scaffold-bmad/_bmad/custom/bmad-build-auto.toml']`；`INPLACE\|check\|bmad-build\|ok=True\|errors=0\|warnings=0\|checked_files=['E:/AIProject/vibe-methods/scaffold-bmad/_bmad/custom/bmad-build.toml']`；`INPLACE\|check\|bmad-review\|ok=True\|errors=0\|warnings=0\|checked_files=['E:/AIProject/vibe-methods/scaffold-bmad/_bmad/custom/bmad-review.toml']` | PASS |

**V18 首验读数**（同一上游对象；命中行摘录，行号仅供定位）：

| 文件 | 命中原句（前段） | 三态 |
|---|---|---|
| `bmad-build-auto/plan-template.md` | `deferred: [] # append-only machine-readable deferred review findings`；`<intent-contract>`；`## Review Triage Log`；`## Verification` | PASS |
| `bmad-build-auto/step-02-plan.md` | `No human interaction: do not ask questions or wait for approval in this step.`；`Draft resume check. If {plan_file} exists with status: draft, read it and capture the verbatim <intent-contract>`；`If the invocation prompt directs a halt after planning (standard phrasing: Halt after planning.` | PASS |
| `bmad-build-auto/step-03-implement.md` | `Content inside <intent-contract> in {plan_file} is read-only. Do not modify.` | PASS |
| `bmad-build-auto/step-04-review.md` | `intent_gap — Root cause is inside <intent-contract>. Save the attempted change as a patch file beside {plan_file}`；`defer — Update the single deferred list in {plan_file} frontmatter.` | PASS |
| `bmad-agent-po/references/board.md` | `Only an unattended run's orchestrator honors the row's plan_checkpoint and done_checkpoint.` | PASS |

**实效层证据指针（不入库复制）**：agent-team 回流材料卡批件一所列四条——解析层 `--check` 三件、建造审查六票裁定累计与补丁组全修、回顾三镜发现数、B10 deny 硬拦实测；读数真伪未回实例仓复核。

