# 兼容性契约（BMad v7 接口面不变量）

> 本文件列出桥接层依赖的全部 BMad 接口面不变量；会话开工版本比对与升级重验的规则在此。

版本：v1.33.0

## 依赖不变量清单

| # | 不变量（桥接层依赖的接口面） | 断裂症状 | 重验 |
|---|---|---|---|
| I1 | 三十一项存在（契约集＝安装集，装了就在约里）：core-tools 12、method 14、toolsmith 3、founder 1、creative 1；其中可调用技能 28、模块记录 3。源码树路径一层 `skills/<模块>/<技能>/SKILL.md`，安装位平铺 `.claude/skills/<技能>/`。名单——core-tools：bmad、bmad-customize、bmad-facilitate、bmad-review、bmad-brainstorming、bmad-deep-recon、bmad-forge-idea、bmad-advanced-elicitation、bmad-party-mode、bmad-ingest、bmad-shard-pro、bmod-core-tools；method：bmad-project-context、bmad-agent-po、bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-build、bmad-build-auto、bmad-code-review、bmad-qa-generate-e2e-tests、bmad-retrospective、bmad-walkthrough、bmod-method；toolsmith：bmad-toolsmith、bmad-eval、bmod-toolsmith；founder：bmad-founder-agent-advisor；creative：bmad-creative-agent-director。另含各 SKILL.md description 触发语义；**机检以源码树路径为准** | 技能缺失、改名或路径换代 | V1 |
| I2 | plan-template 承重节：`frozen-after-approval` 块／Boundaries(Always/Never)／I/O & Edge-Case Matrix／Tasks & Acceptance／Verification 节／frontmatter `context:` 字段；v7.2.x 增量（Intent 节逐字追溯行、边界矩阵编号列）的映射见 流程契约-BMAD.md 十节 | 节消失或语义弱化 | V2 |
| I3 | `context:` 语义：实现 agent 自行加载、派发方不得预载粘贴；评审方同样直接加载〖N13〗 | 提取/粘贴语义改变 | V3 |
| I4 | AGENTS.md `bmad:context` 标记机制：splice 只动标记内，标记外保留 | 标记外内容被改写 | V4 |
| I5 | customize 五层合并（低到高：技能自带 `customize.toml`、`rules.toml`、`<skill>.toml`、`rules.user.toml`、`<skill>.user.toml`〖C1〗〖C2〗）＋sparse 覆盖原则＋`persistent_facts` 支持 `file:` 引用＋数组合并（表递归合并、带 code/id 的表数组按键替换或追加、其余数组追加〖C3〗〖C4〗） | 合并规则改变或 `file:` 失效 | V5 |
| I6 | ticket 状态权威在 plan frontmatter；no skill moves a ticket past `built`〖T2〗；done 由人或编排者经 `tickets.py mark`〖T3〗；`mark` 只写 plan、不把关〖G3〗——四元组前置核验是唯一的事前门。置 `done` 决定权的 vibe 侧加严见 流程契约-BMAD.md 四节 | 状态权威移位或技能越权标 done | V6 |
| I7 | render 层：源码树 `skills/core-tools/bmad/scripts/`（render_skill.py、resolve_customization.py、config_utils.py 等），安装位 `{project-root}/_bmad/scripts/`，票据与规格脚本在 `_bmad/method/scripts/`；输出契约＝成功打印本技能工作流全文〖D1〗，失败单行 `HALT: <reason>` 并退出 1〖D2〗〖N8〗；薄壳技能 8 件 | 脚本缺失或输出契约变 | V7 |
| I8 | 派生行单写者：容器票的派生行由 Sofia（bmad-agent-po）的 SPEC 从 memlog 与来源重渲染，SPEC 是唯一写者〖S1〗 | 手改派生成合法操作 | V8 |
| I9 | 审查纪律：step-04 verify-before-verdict（finding 先验证再定 verdict〖B2〗、每条只出一个裁决〖B3〗）＋step-03 Matrix Test Audit（覆盖测试「存在但没跑＝缺失」〖B1〗）；step-04 不调用 bmad-code-review | 验证义务删除 | V9 |
| I10 | 宪法注入面：`_bmad/custom/rules.toml` 两条跨技能规则（`match = "bmad-*"`，workflow 与 agent 两表面各把 `persistent_facts` 指向 `file:{project-root}/AGENTS.md`；库件＝`scaffold-bmad/_bmad-custom-启动集/rules.toml`）。钉法四则：①载荷表必须嵌在规则条目内，写作 `[rules.workflow]`／`[rules.agent]`〖N50〗——顶层出现其他键，整个文件被拒〖N51〗；②声明注入键的技能 24 件全部覆盖，不含 7 件＝bmad、bmad-customize、bmad-shard-pro（无技能自带定制文件，只有 AGENTS.md 单通道）、bmad-eval（有定制文件而无该键）与三个模块记录（不可调用）；③校验门＝逐技能 `--check` 的 errors 为空；告警只许 `unmatched-rule-key`，且恰为允许名单 10 件——bmad-creative-agent-director、bmad-founder-agent-advisor、bmad-agent-analyst、bmad-agent-architect、bmad-agent-dev、bmad-agent-pm、bmad-agent-po、bmad-agent-ux-designer、bmad-eval、bmad-toolsmith（全部出自 workflow 表规则）；④名册对账兜底——每个技能要么解析结果含该注入项、要么在上列 7 件里。能保证的：规则文件写错、引用文件缺失〖N10〗、带任一配置块的新技能漏覆盖，这三类配置级错误可由校验报出。不能保证的：不带配置块或目录名不匹配 `bmad-*` 的新技能被静默跳过（靠④兜）；「模型是否真读到内容」不在保证之内（A3 未验） | 注入静默失效：规则文件被拒、新技能无注入面、`file:` 失效 | V10 |
| I11 | 追溯：上游 ID 逐字保留、不复用不重编号〖S3〗；`tickets.py trace` 为确定性覆盖审计〖N29〗；`tickets.py` 退出语义——成功 0、树畸形 1、存储拒绝 2〖S9〗 | ID 不稳致追溯断 | V11 |
| I12 | 吸收机制：容器票的 `sources:`（收编的探索产物，下游不读）／`companions:`（下游必读；只引用不改写，原技能拥有） | 吸收语义变化致规划产物与容器票脱钩 | V12 |
| I13 | 退役名不复用：退役登记件 `retired.toml` 五件（`skills/core-tools/bmod-core-tools/`、`skills/method/bmod-method/`、`skills/toolsmith/bmod-toolsmith/`、`skills/founder/bmad-founder-agent-advisor/`、`skills/creative/bmad-creative-agent-director/` 各一；`renamed` 改名表的 `from` 与 `removed` 除名表〖S6〗，v7.2.1 并集 98 个名）；库内现行消费面不引用退役名 | 退役名被重新启用，或库内新旧名混用 | V13 |
| I14 | 票据树布局：树＝`{output_folder}/{active_initiative}`〖N35〗；每个容器（program／initiative／epic）自带 `<type>-<slug>.md`〖N34〗，切片表在其 `tickets/` 下；预承诺的探索运行散落在 `{output_folder}/`〖N30〗，建容器时收编——推导表-BMAD 的输入形态保证 | 推导表读到错位的文件信号 | V14 |

## 基线行

基线：上游 BMad v7.2.1（标签 `v7.2.1`＝提交 `5b9138e610fb5f9d16e302b4be3f5f031f440864`；标签与提交 SHA 双记、**以提交 SHA 为准**——上游 main 在 v7.1.0→v7.2.0 之间被改写过历史，标签可被移动而 SHA 不可）。取证日 2026-12-07。T0 冒烟（注入面断言 A1、A2、A4–A9）两轮恰等全 PASS，A3 未执行——读数见 兼容性契约-BMAD-证据归档.md「BMAD v7.2.0 重钉批 T0 冒烟记录」与「BMAD v7.2.1 重跑记录」两节；正式重验 V1–V16 见该文件「v7.2.1 重验记录」节。开工比对以本行为准。

上一基线：master commit `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（2026-10-16 V1–V9 首验全绿，完整链批至重钉批期间有效；该提交只经旧线系可达；历史证据见证据归档「首验记录」节）。

比对法：①名册——`ls .claude/skills/` 对 I1 名单核数（安装位平铺 31 个技能目录）；②钉版——项目根 `skills-lock.json` 的 31 条记录 `commit` 全等本基线行 SHA、`ref` 全等 `v7.2.1`（安装器写的本地凭证，离线可核；该文件须入库跟踪）；③可选的联网复核——`setup.py --status` 读上游 main 的模块清单并报 `update.state`：上游 main 领先时报 `pinned` 与 `pinned_ref`，同版时报 `current`，读不到时报 `could-not-check`（三种读数均为实测；字段含义取自输出原文，未读上游源码核对）——③任何读数都不替代①②。①②任一不符先跑 V1–V16 重验；无 BMad 技能面会话按基线行版本执行知识层并在入口标记待重验。

## 升级重验清单

（触发与比对法见基线行节。方式是读当前版技能文件核对**语义存在性**，不依赖记忆中的条款文本。路径为上游源码树内路径；原句与行号见 任务卡/2026-12-07-BMAD-v720升级全技能分析与重做融合方案-报告卡.md 表 A——该表是库内取证件，实例项目不必随带。动态步须执行上游脚本：库侧重验引 T0 冒烟读数，实例首验在项目内实跑。）

- V1 机检（命令原文，**于 BMad 源码树根执行**——安装位核对时改核 `.claude/skills/` 下平铺目录数得 31；期望零 MISSING/NO-DESC 输出）：
  `for s in core-tools/bmad core-tools/bmad-customize core-tools/bmad-facilitate core-tools/bmad-review core-tools/bmad-brainstorming core-tools/bmad-deep-recon core-tools/bmad-forge-idea core-tools/bmad-advanced-elicitation core-tools/bmad-party-mode core-tools/bmad-ingest core-tools/bmad-shard-pro core-tools/bmod-core-tools method/bmad-project-context method/bmad-agent-po method/bmad-agent-pm method/bmad-agent-analyst method/bmad-agent-architect method/bmad-agent-ux-designer method/bmad-agent-dev method/bmad-build method/bmad-build-auto method/bmad-code-review method/bmad-qa-generate-e2e-tests method/bmad-retrospective method/bmad-walkthrough method/bmod-method toolsmith/bmad-toolsmith toolsmith/bmad-eval toolsmith/bmod-toolsmith founder/bmad-founder-agent-advisor creative/bmad-creative-agent-director; do test -f "skills/$s/SKILL.md" || echo "MISSING: $s"; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || echo "NO-DESC: $s"; done; echo V1-DONE`
- V2 读 `skills/method/bmad-build/plan-template.md`：承重节在位、各节 "Delete … if route is oneshot" 注释在、frontmatter `context:` 字段在、`frozen-after-approval` 块在〖P5〗；v7.2.x 增量同核——Intent 节逐字追溯行〖N14〗、边界矩阵编号列〖N32〗；按映射表逐项核对 vibe 对应物（流程契约-BMAD 十节）。任务卡的替代执行所依赖的 Intent、Plan Change Log、Implementation Notes 节同核在位。冻结块批准权威口径见本文件校准注记 2。
- V3 读 `skills/method/bmad-build/step-03-implement.md`（"never pre-load and paste"）与 `skills/method/bmad-build/customize.toml` 的 handoff 提示（"Load every file listed in its frontmatter `context:`"〖N5〗）；并核计划模板注释——`context:` 由实现者与评审者共同加载〖N13〗；
- V4 读 `skills/method/bmad-project-context/`（SKILL.md＋references/template.md）：标记名与 "touches nothing outside them" 条款〖X1〗；
- V5 读 `docs/customize/customize-bmad.md`＋`skills/core-tools/bmad-customize/references/central-and-rules.md`＋`skills/method/bmad-build/customize.toml`：五层合并次序、sparse、`file:` 引用、数组合并；
- V6 读 `tools/ticket-tree-rules.md`：状态权威条件句、"No skill moves a ticket past `built`"〖T2〗、done 由人或编排者经 `tickets.py mark`〖T3〗；`skills/method/bmad-agent-po/references/board.md`（"`mark` writes only the plan"〖G3〗）；`skills/method/bmad-build/step-01-clarify-and-route.md` 的 build 自身禁令句（"never run `pull` or `mark`"〖B4〗）；
- V7 核源码树 `skills/core-tools/bmad/scripts/` 两脚本存在；8 个薄壳 SKILL.md 的输出契约句〖N8〗；渲染器源码注记（"Printed, not named"〖D1〗）。薄壳 8 件＝bmad-agent-dev、bmad-agent-po、bmad-build、bmad-build-auto、bmad-code-review、bmad-qa-generate-e2e-tests、bmad-retrospective、bmad-walkthrough；
- V8 读 `skills/method/bmad-agent-po/references/spec.md`：SPEC 自 memlog 与来源重渲染、唯一写者条款〖S1〗；
- V9 读 `skills/method/bmad-build/step-04-review.md`（Verify the finding's claim／Render exactly one verdict）＋`step-03-implement.md` Matrix Test Audit（"counts as missing"〖B1〗）。并核 step-04 对 bmad-code-review 零提及（流程契约-BMAD 六节评审工具分界的依据；负向断言）。
- V10 按 I10 四则逐条核。命令形态：`uv run "{project-root}/_bmad/scripts/resolve_customization.py" --project-root "{project-root}" --skill "<技能根>/<技能>" --check`——errors 为空、告警恰为允许名单；不带 `--check` 再解析一次——含注入项 24 件、不含恰为 I10 所列 7 件；负向对照——临时移走规则文件后含注入项为 0 件，恢复后回到 24。（两脚本的参数表本批已对 v7.2.1 源码核过，命令只在其列。）
- V11 读 `tools/ticket-tree-rules.md` 追溯节〖N29〗＋`skills/method/bmad-agent-po/references/spec.md`（ID 逐字保留、不复用不重编号〖S3〗）＋`skills/method/bmod-method/scripts/tickets.py` 退出语义句〖S9〗；
- V12 读 `skills/method/bmad-agent-po/references/spec.md`：`companions:` 下游必读且只引用不改写、`sources:` 收编且下游不读〖S12〗；
- V13 读五件 `retired.toml`（路径见 I13）：`renamed`／`removed` 两表在位（founder 件只有 `removed`）、"A retired name is never reused" 句在〖S6〗；库内旧名扫描零命中（B8，名册＝五件并集，行数须等于取证快照的解析读数）。
- V14 读 `tools/ticket-tree-rules.md`：树位置、容器自带文件、切片表在 `tickets/` 下、独立运行散落四句〖N35〗〖N34〗〖N30〗；
- V15 薄壳渲染产物：8 个薄壳各渲染一次（`uv run "{project-root}/_bmad/scripts/render_skill.py" --project-root "{project-root}" --skill "<技能根>/<技能>" --require-version 2`），产物含 `file:{project-root}/AGENTS.md` 恰一次、不以 `HALT:` 起。
- V16 工作树前提：读 `docs/start/install-bmad.md`（"A linked worktree needs no setup of its own"〖J3〗）与 `skills/core-tools/bmad/scripts/config_utils.py`（越出项目根的相对路径回退主检出〖C5〗）；核工作树内 `AGENTS.md` 存在且入库跟踪。

## 校准注记（v1.10.0）

### 1. plan 体量：观测值

plan 体量自 v1.23.0 起只作观测，不设区间与门槛：v1.10.0、v1.18.0、v1.19.0 三批区间规则未改变计划体量（beacon 133 份计划中 33 份超旧上限，2026-11-25 实测；库自身批二十二计划 78141 字符按旧规为黄档），按修剪处理，前史见 git 历史与 CHANGELOG v1.23.0 修剪行。保留口径：plan 头记 wc -m 值（命令：wc -m < plan 文件，须在 plan 体内量字段声明计数法）；字段权威时点＝批准定稿时（转 ready-for-dev／人工批准；起草期含门修订，修订后重钉合法；人工点票重谈放行视同新批准时点，复测重钉记 Plan Change Log），此后追加（mark done／完成记录行）不计入、不回写；值或声明缺＝红，收尾终检＝字段在位断言。BMad plan-template 自带的 tokens 提示照上游原文，本节不修改 BMad 源码的区间字面值；体量超出该提示时先删冗余，不删 I2 承重节；不得以“代行 Keep”替代门审。

### 2. 冻结块批准权威的 I2 映射口径

I2 承重节清单不变：`frozen-after-approval` 块仍在，V2 核对对象不变。非人工点票的批准权威解释归 vibe 侧（`流程契约-BMAD.md` 四节“冻结块批准权威”子节）；人工点票的 `reason` 字面照 BMad 原文。V2 重验时除承重节存在性外，顺带核对 `reason` 字面仍为 `human-owned intent — do not modify unless human renegotiates`、语义未变；若 BMad 改为门批准语义，按断裂处置重新映射。V2 是漂移检测，不是对 vibe 覆盖的验证；`bmad-build-auto` 的 `intent-contract` 不在本节范围。

## 断裂处置

契约页记"版本 X 断裂于 I#"→库侧修映射/覆盖（走 CHANGELOG，打**契约级修复**标）→或该项目临时降级便携模式（宪法＋路由＋任务卡通道仍在）。首验与重验的证据（各 V 步命中行摘录）落档于 兼容性契约-BMAD-证据归档.md "首验记录"节，冒烟证据以内联摘录落该文件"冒烟记录"节——均不落在随工作区删除的临时产物里。

## 诚实边界

承诺的是断裂可检测＋可定位＋可降级，不是对 v7 任意后续大改的免疫；v7 alpha 期重验频率高于 SP 契约属预期成本。


## 证据归档拆分（v1.12.0）

本页为规则页：仅载不变量清单、基线行、升级重验清单、校准注记、断裂处置、诚实边界。首验/冒烟证据自 v1.12.0 起外置至同目录 `兼容性契约-BMAD-证据归档.md`（append-only，行内容与拆分时逐字节一致）；本页各处证据落档指向已改指该文件。背景：库接入面分析实证证据内联占 95.8%、整读税 45 万字符级（任务卡 2026-11-07-SP-BMAD接入面体量与token实证分析-报告卡.md C3；批八设计稿 Q4 后备方案落地）。
