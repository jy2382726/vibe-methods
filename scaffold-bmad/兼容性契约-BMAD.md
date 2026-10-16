# 兼容性契约（BMad v7 接口面不变量）

> 本文件列出桥接层依赖的全部 BMad 接口面不变量；会话开工版本比对与升级重验的规则在此。

版本：v1.3.0

## 依赖不变量清单

| # | 不变量（桥接层依赖的接口面） | 断裂症状 | 重验 |
|---|---|---|---|
| I1 | 九技能存在（bmad／bmad-build／bmad-build-auto／bmad-spec／bmad-ticket／bmad-code-review／bmad-retrospective／bmad-project-context／bmad-correct-course）＋SKILL.md description 触发语义 | 技能缺失或改名 | V1 |
| I2 | plan-template 承重节：`frozen-after-approval` 块／Boundaries(Always/Never)／I/O & Edge-Case Matrix／Tasks & Acceptance／Verification 节／frontmatter `context:` 字段 | 节消失或语义弱化 | V2 |
| I3 | `context:` 语义：实现 agent 自行加载、派发方不得预载粘贴 | 提取/粘贴语义改变 | V3 |
| I4 | AGENTS.md `bmad:context` 标记机制：splice 只动标记内，标记外保留 | 标记外内容被改写 | V4 |
| I5 | customize 三层合并（base/team/user）＋sparse 覆盖原则＋`persistent_facts` 支持 `file:` 引用＋数组 append-only | 合并规则改变或 `file:` 失效 | V5 |
| I6 | ticket 状态权威在 plan frontmatter（repo store 且 plan 存在时）；no skill moves past built；done 由人经 `tickets.py mark` | 状态权威移位或技能越权标 done | V6 |
| I7 | render 层存在（源码树 `skills/bmad/scripts/`＝render_skill.py＋resolve_customization.py；安装位 `{project-root}/_bmad/scripts/`，tickets.py 在 `_bmad/method/scripts/`；**首验对基线版本查源码树路径**）＋HALT 单行 stdout 契约 | 脚本缺失或输出契约变 | V7 |
| I8 | memlog 派生语义：`spec-{slug}.md` 由 `.memlog.md` 派生、bmad-spec 单写者 | 手改 spec 成合法操作 | V8 |
| I9 | 审查纪律：step-04 verify-before-verdict（finding 先验证再定 verdict）＋step-03 Matrix Test Audit（覆盖测试"存在但没跑＝缺失"） | 验证义务删除 | V9 |

## 基线行

首验基线：（待钉——tag 落地即钉；延期钉 master commit SHA，2026-10-16 双查证实无 preview tag 线）

v7 正式 release tag（落地即钉）。**已核实（2026-10-16，git ls-remote 全量 tag 扫描＋GitHub Releases API 双查）：v7 未发布**——最新正式版 v6.12.4（2026-10-14），且 v7 线无任何 preview tag；故兜底改为：若 tag 延期，**钉 master 具体 commit SHA**（`git ls-remote` 可核）并在契约页标注"待 tag 落地替换"。首验 V1-V9 对基线版本跑，各步命中行摘录落"首验记录"节（格式同 SP 契约）。触发＝会话开工比对 BMad 版本（`bmad status`）与基线行不一致；无 BMad 会话按基线行版本执行知识层并在入口标记待重验。

## 升级重验清单

（触发＝会话开工比对 BMad 版本（`bmad status`）与基线行不一致；无 BMad 会话按基线行版本执行知识层并在入口标记待重验。方式是读当前版技能文件核对**语义存在性**，不依赖记忆中的条款文本）：

- V1 逐技能名核对九目录存在（源码树 `skills/`，安装位 `.claude/skills/`），并抽读各 SKILL.md 的 description 行核对触发语义仍在；
- V2 读 `skills/bmad-build/plan-template.md`：承重节在位、各节 "Delete … if route is oneshot" 注释在、frontmatter `context:` 字段在，并按映射表逐项核对 vibe 对应物；
- V3 读 `skills/bmad-build/step-03-implement.md`（"never pre-load and paste"）与 `customize.toml` 的 implementation_handoff（"Load every file listed in its frontmatter `context:`"）；
- V4 读 `skills/bmad-project-context/`（SKILL.md＋references/template.md）：标记名与 "splice … touches nothing outside them" 条款；
- V5 读 `docs/customize/customize-bmad.md`＋`skills/bmad-build/customize.toml`：三层合并、sparse、`file:` 引用、append-only；
- V6 读 `tools/ticket-tree-rules.md`：状态权威条件句、"No skill moves a ticket past built"、done 由 `tickets.py mark`；
- V7 核源码树 `skills/bmad/scripts/` 两脚本存在＋`skills/bmad-build/SKILL.md` HALT 单行契约；
- V8 读 `skills/bmad-spec/SKILL.md`：memlog canonical／derived／single writer 三条款；
- V9 读 `skills/bmad-build/step-04-review.md`（Verify the finding's claim／Render exactly one verdict）＋`step-03-implement.md` Matrix Test Audit（"did not run … counts as missing"）。

## 断裂处置

契约页记"版本 X 断裂于 I#"→库侧修映射/覆盖（走 CHANGELOG，打**契约级修复**标）→或该项目临时降级便携模式（宪法＋路由＋任务卡通道仍在）。首验与重验的证据（各 V 步命中行摘录）落档于本文件"首验记录"节，冒烟证据以内联摘录落"冒烟记录"节——均不落在随工作区删除的临时产物里。

## 诚实边界

承诺的是断裂可检测＋可定位＋可降级，不是对 v7 任意后续大改的免疫；v7 alpha 期重验频率高于 SP 契约属预期成本。

## 首验记录（V1-V9 证据）

（空节——v7 正式 tag 未落地、基线未钉，首验未执行；实施计划 Task 7 落档：对基线版本跑 V1-V9，各步命中行摘录落本节。）

## 冒烟记录

（空节——冒烟未跑；实施计划 Task 6 落档：证据以内联摘录落本节，不落随临时项目清理删除的产物。）

来源：scaffold-bmad 骑乘层设计稿 v1.2（库 superpowers/design/2026-10-15-scaffold-bmad-骑乘层设计稿.md）
