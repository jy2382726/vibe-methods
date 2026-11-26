# 兼容性契约（BMad v7 接口面不变量）

> 本文件列出桥接层依赖的全部 BMad 接口面不变量；会话开工版本比对与升级重验的规则在此。

版本：v1.24.0

## 依赖不变量清单

| # | 不变量（桥接层依赖的接口面） | 断裂症状 | 重验 |
|---|---|---|---|
| I1 | 三十三项存在（30 技能＋3 模块，源码树目录全名：bmad、bmad-build、bmad-build-auto、bmad-spec、bmad-ticket、bmad-code-review、bmad-retrospective、bmad-project-context、bmad-correct-course、bmad-product-brief、bmad-prfaq、bmad-forge-idea、bmad-prd、bmad-ux、bmad-brainstorming、bmad-advanced-elicitation、bmad-party-mode、bmad-deep-recon、bmad-architecture、bmad-agent-pm、bmad-agent-analyst、bmad-agent-architect、bmad-agent-ux-designer、bmad-agent-dev、bmad-review、bmad-qa-generate-e2e-tests、bmad-eval、bmad-customize、bmad-toolsmith、bmad-walkthrough；bmod-core-tools、bmod-method、bmod-toolsmith）＋各 SKILL.md description 触发语义；**机检以源码树全名为准**（口径差核销：setup absent 计数 19 vs 源码树缺席 21＋1 的差异根因随本批首验（切片②）核销，见 V1 附注，不构成版本比对依据） | 技能缺失或改名 | V1 |
| I2 | plan-template 承重节：`frozen-after-approval` 块／Boundaries(Always/Never)／I/O & Edge-Case Matrix／Tasks & Acceptance／Verification 节／frontmatter `context:` 字段 | 节消失或语义弱化 | V2 |
| I3 | `context:` 语义：实现 agent 自行加载、派发方不得预载粘贴 | 提取/粘贴语义改变 | V3 |
| I4 | AGENTS.md `bmad:context` 标记机制：splice 只动标记内，标记外保留 | 标记外内容被改写 | V4 |
| I5 | customize 三层合并（base/team/user）＋sparse 覆盖原则＋`persistent_facts` 支持 `file:` 引用＋数组 append-only | 合并规则改变或 `file:` 失效 | V5 |
| I6 | ticket 状态权威在 plan frontmatter（repo store 且 plan 存在时）；no skill moves past built；done 由人或编排者经 `tickets.py mark`，用户示意票已完成时技能代跑（v1.24.0 转述补全：原句漏编排者分支与代跑句，上游原文见 `tools/ticket-tree-rules.md`「Status」表与「No skill moves a ticket past `built`」句，首验 V6 摘录已载整句；置 `done` 决定权的 vibe 侧加严见 `流程契约-BMAD.md` 四节） | 状态权威移位或技能越权标 done | V6 |
| I7 | render 层存在（源码树 `skills/bmad/scripts/`＝render_skill.py＋resolve_customization.py；安装位 `{project-root}/_bmad/scripts/`，tickets.py 在 `_bmad/method/scripts/`；**首验对基线版本查源码树路径**）＋HALT 单行 stdout 契约 | 脚本缺失或输出契约变 | V7 |
| I8 | memlog 派生语义：`spec-{slug}.md` 由 `.memlog.md` 派生、bmad-spec 单写者 | 手改 spec 成合法操作 | V8 |
| I9 | 审查纪律：step-04 verify-before-verdict（finding 先验证再定 verdict）＋step-03 Matrix Test Audit（覆盖测试"存在但没跑＝缺失"） | 验证义务删除 | V9 |
| I10 | 宪法注入面：26 技能有 persistent_facts＋`file:` 支持（档①19 [workflow]＋档②1 钩子异名＋档③6 [agent]＝26，名单＝设计稿注入面逐件名单表＋V10 底档）；例外 4 件已声明（bmad hub／eval／customize／advanced-elicitation——经 AGENTS.md 单通道到达）。不重钉 I5 既有合并语义，只扩技能面清点 | 注入面缩水：新技能无注入面、字段改名、file: 失效 | V10 |
| I11 | 档案链派生语义：ceremony 产物 run folder 全 memlog 模式（append-only 时序→派生产物，memlog.py 单通道）＋稳定 ID（spec CAP-N、spine AD-n 不复用不重编号）。不重钉 I8 的 spec 单写者语义，只扩 run folder 档案面 | 手改派生产物成合法操作；ID 不稳致追溯断 | V11 |
| I12 | spec 吸收机制：`sources:`（全吸收清单，下游不读）／`companions:`（下游必读；adopted 只引用不改写，原技能拥有）——仪式产物→spec 合同接线面 | 吸收语义变化致仪式产物与 spec 脱钩（不引用→下游看不见；改复制→两份漂移） | V12 |

## 基线行

首验基线：master commit SHA `8f0d50e1817fdd8fcf05a20c524218222d13cd8d`（待 tag 落地替换；2026-10-16 V1-V9 首验全绿，证据见 兼容性契约-BMAD-证据归档.md 首验记录节）

v7 正式 release tag（落地即钉）。**已核实（2026-10-16，git ls-remote 全量 tag 扫描＋GitHub Releases API 双查）：v7 未发布**——最新正式版 v6.12.4（2026-10-14），且 v7 线无任何 preview tag；故兜底改为：若 tag 延期，**钉 master 具体 commit SHA**（`git ls-remote` 可核）并在契约页标注"待 tag 落地替换"。首验 V1-V9 对基线版本跑，各步命中行摘录落 兼容性契约-BMAD-证据归档.md "首验记录"节（格式同 SP 契约）。触发＝会话开工比对不一致——比对法（v1.4.1 勘误：BMad v7 无 bmad CLI，原 `bmad status` 为幽灵命令）＝`ls .claude/skills/` 清单对 I1 名单核数＋安装/升级记录的钉定 SHA 对基线行；无 BMad 技能面会话按基线行版本执行知识层并在入口标记待重验。

## 升级重验清单

（触发与比对法见基线行节 v1.4.1 勘误句——技能清单对 I1 名单核数＋钉定 SHA 对基线行；无 BMad 技能面会话按基线行版本执行知识层并在入口标记待重验。方式是读当前版技能文件核对**语义存在性**，不依赖记忆中的条款文本）：

- V2 读 `skills/bmad-build/plan-template.md`：承重节在位、各节 "Delete … if route is oneshot" 注释在、frontmatter `context:` 字段在，并按映射表逐项核对 vibe 对应物；任务卡的替代执行（流程契约-BMAD 三节）所依赖的 Intent、Plan Change Log、Implementation Notes 节同核在位。冻结块批准权威口径见本文件校准注记 2。
- V3 读 `skills/bmad-build/step-03-implement.md`（"never pre-load and paste"）与 `customize.toml` 的 implementation_handoff（"Load every file listed in its frontmatter `context:`"）；
- V4 读 `skills/bmad-project-context/`（SKILL.md＋references/template.md）：标记名与 "splice … touches nothing outside them" 条款；
- V5 读 `docs/customize/customize-bmad.md`＋`skills/bmad-build/customize.toml`：三层合并、sparse、`file:` 引用、append-only；
- V6 读 `tools/ticket-tree-rules.md`：状态权威条件句、"No skill moves a ticket past built"、done 由人或编排者经 `tickets.py mark`（"the user, or an orchestrator"）与"用户示意后技能代跑 mark"句（"the skill runs `mark` for them"），以及 `skills/bmad-build/step-01-clarify-and-route.md` 的 build 自身禁令句（"never run `pull` or `mark`"）；
- V7 核源码树 `skills/bmad/scripts/` 两脚本存在＋`skills/bmad-build/SKILL.md` HALT 单行契约；
- V8 读 `skills/bmad-spec/SKILL.md`：memlog canonical／derived／single writer 三条款；
- V9 读 `skills/bmad-build/step-04-review.md`（Verify the finding's claim／Render exactly one verdict）＋`step-03-implement.md` Matrix Test Audit（"did not run … counts as missing"）。并核 step-04 仍不调用 bmad-code-review（流程契约-BMAD 六节评审工具分界的依据）。
- V1 机检（命令原文，**于 BMad 源码树根执行**——安装位核对时对 .claude/skills/ 适配路径；期望零 MISSING/NO-DESC 输出）：
  for s in bmad bmad-build bmad-build-auto bmad-spec bmad-ticket bmad-code-review bmad-retrospective bmad-project-context bmad-correct-course bmad-product-brief bmad-prfaq bmad-forge-idea bmad-prd bmad-ux bmad-brainstorming bmad-advanced-elicitation bmad-party-mode bmad-deep-recon bmad-architecture bmad-agent-pm bmad-agent-analyst bmad-agent-architect bmad-agent-ux-designer bmad-agent-dev bmad-review bmad-qa-generate-e2e-tests bmad-eval bmad-customize bmad-toolsmith bmad-walkthrough bmod-core-tools bmod-method bmod-toolsmith; do test -d "skills/$s" || echo "MISSING: $s"; grep -m1 "^description:" "skills/$s/SKILL.md" >/dev/null 2>&1 || echo "NO-DESC: $s"; done; echo V1-DONE
- V10 按设计稿注入面名单表逐件核对 customize.toml 档位（四档期望值同名单表；pf 计数含注释行判别看 st/agent；命令与完整原文底档＝兼容性契约-BMAD-证据归档.md 首验记录节 v1.4.0 批）；档③ [agent] 注入解析键（--key agent 为预期）一并核并记实际键名；
- V11 读 skills/bmad-prd 与 skills/bmad-product-brief 的 SKILL.md：memlog "All writes go through the shared script, never by hand"＋run folder 落位（prd-{slug}/prd-{slug}.md）原文摘录；另读 skills/bmad-spec Spec Law 第 6 条（"Capability IDs are stable and unique. Never reused, never renumbered."）补 CAP-N 钩（现行 V8 不含此条）；
- V12 读 skills/bmad-spec/SKILL.md Frontmatter conventions 节：companions MUST read／sources fully absorbed 且 Downstream does NOT read／adopted 只引用不改写三段原文摘录。

render 薄壳裁定（v1.4.0）：bmad-walkthrough 与 bmad-qa-generate-e2e-tests 的 SKILL.md 为 render_skill.py 薄壳，单读不可审计——V 步核对对象改为渲染产物（冒烟各跑一次渲染核对，见 兼容性契约-BMAD-证据归档.md 冒烟记录节）；"SKILL.md 为薄壳"本身入冒烟断言（结构变厚即信号）。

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
