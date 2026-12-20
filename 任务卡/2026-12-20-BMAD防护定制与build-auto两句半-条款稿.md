# 2026-12-20 BMAD 防护定制入库与 build-auto「两句半」——条款稿

> 缘起＝库主 2026-12-20 开工提示词立批（一个库批、五批件）与同日对九项待拍板的裁定，原话与要点转录见 `决策卡.md`「BMAD 防护定制入库与 build-auto 两句半批」段；主输入卡＝agent-team `任务卡/2026-12-20-防护定制与build-auto两句半-回流材料.md`（仓外只读；五批件全文与一手证据指针），相邻权威位＝agent-team 设计稿「三条防护在 BMAD 无人值守下的落点」「库治理缺口的处置」两节；上游事实的核对对象＝task-jar 已装 BMad v7.2.1（仓外只读）。通道＝非计划通道条款稿（决策卡「库内批次流程档」①）：逐处现文／拟文，库主批准后编辑工具逐处落库。**批准前规则面零改动**。

界面先行判定＝不触及：纯文档库批，无终端用户界面；README 升级清单第 3 步是既有清单行的口径修订，不是新增操作面。

## 【轻卡】三行最小卡

- **目标**：①三条防护定制范本入库（批件一）；②build-auto「两句半」入 流程契约-BMAD 四节并登记例外四要素（批件二）；③README 升级清单第 3 步改口径（批件三）；④重验清单范围（批件四）；⑤执行记录卡例外正式化（批件五）。随批连带四件（超出提示词字面，均经库主 2026-12-20 裁定）：两句半所依赖的上游座位入约（I16、V18）、六节过期前提的连带处（兼容性契约-BMAD 诚实边界）、入口待办 1（PROMOTION 括注放宽）、决策卡编号占位续勘误。
- **影响面与回滚**：活文档 8 件（第二节 B–F 组：两份 BMAD 契约、`scaffold-bmad/AGENTS.md`、README、根 `AGENTS.md`、术语表、PROMOTION、决策卡）＋新增 3 件（A 组）＋证据归档追加 1 节（G 组）＋记账 3 件（CHANGELOG、入口、交接卡）；4 份 `AGENTS.md` 宪法块前 55 行零改动（只动根 `AGENTS.md` 第 77 行参数卡与 `scaffold-bmad/AGENTS.md` 第 67 行以下）。下游消费点见第三节（agent-team、task-jar、beacon；本库零写入）。回滚＝规则面提交 `git revert`（三件随提交新增，revert 即删）；证据归档为 append-only，追加节不删（撤销留痕）。
- **验证方式**：①逐处用编辑工具恰一命中替换（现文锚点起草时已逐条对文件计数，33 处均恰一命中，见第四节）；②三件入库：正文段与抄录源正文段 sha256 全等（三值见 A 组）、CR=0、无 BOM；③V17：三件 `--check` 报告 `ok` 为真、`errors` 与 `warnings` 为空；`--key` 解析出被替换条目恰一条、含新句、不含凑数句、条目总数不变；`bmad-review` 件内联正文与上游 `lens-adversarial.md` 逐行对账差集＝两句换一句；④V18：读上游四个文件核座位原句在场；⑤落库后旧句零命中、新句各在场一次；计数联动面「I1-I14／十四（项）不变量」在活文档零残余（「V1-V16」在兼容性契约-BMAD 基线行指「v7.2.1 重验记录」节的一处属历史事实，保留）；⑥4 份 `AGENTS.md` 前 55 行与 `ef07f50` 对应块全等；⑦README 维护检查四项通过；⑧证据归档 append-only（旧内容为新内容的逐字节前缀）；⑨`git diff --stat` 亲读。落库后 1 路独立只读审查（纯文档批默认路数）。

## 一、事实核对（起草期亲核，全部只读）

1. **覆盖锚对得上**（上游 v7.2.1 安装件）：`bmad-build/customize.toml` 与 `bmad-build-auto/customize.toml` 的 `workflow.thorough_lenses` 均含 `id = "blind-hunter"` 条目，后者另有 `review = "quick"`；`bmad-review/customize.toml` 的 `workflow.lenses` 含 `code = "adversarial"` 条目，其 instruction 只有「Load references/lens-adversarial.md」一句——范本头注对三处位置的断言属实。
2. **正文对账属实**（脚本逐行比非空行）：两件 blind-hunter——上游 9 行、范本 8 行、共有 7 行，仅上游有的＝发现下限句与零发现重查句，仅范本有的＝`Zero findings is a valid result …` 一句；adversarial——上游 `lens-adversarial.md` 14 行、范本内联 13 行、共有 12 行，差集为 `Find at least ten issues to fix or improve.` 与零发现重查句换一句。三件「其余逐字保留」属实。
3. **两句半依赖的上游座位在位**：`bmad-build-auto/plan-template.md` 有 frontmatter `deferred`、`<intent-contract>` 块、`## Review Triage Log`、`## Verification`；`step-02-plan.md` 明文本步不问不等批准，并规定调用语含 `Halt after planning.` 时在计划就绪处停下（状态 `ready-for-dev`）、重跑保留旧意图契约；`step-03-implement.md` 契约块只读；`step-04-review.md` 的 `defer` 裁决写 frontmatter `deferred`、`intent_gap` 旁存 patch 文件并阻塞；`bmad-agent-po/references/board.md` 记票行检查点 `plan_checkpoint`／`done_checkpoint` 只由无人值守运行的编排者执行。「地基票在计划就绪处呈一次」因此有上游座位，不是口头约定。
4. **同名撞车与判别依据**：v1.33.0 重钉批删除前的旧启动集 26 件含 `bmad-build`、`bmad-build-auto`、`bmad-review` 三件同名（不止 README 第 3 步括注的两件）；26 件逐件核过，内容全部只有把 `AGENTS.md` 路径注入的 `persistent_facts`（零例外）——与新范本可按内容判别。
5. **「v7 alpha 期」前提已过期**：库内 `任务卡/2026-12-06-BMAD上游v7发布与历史改写调查-报告卡.md` 记 v7.0.0 于 2026-11-29 正式发布、至 v7.2.0 四版均非预发布；六节句写于 2026-10-15 骑乘层设计稿（当时 v7 尚为 alpha），时间前提已过期。库内规则页带同一前提的共两处（流程契约-BMAD 六节、兼容性契约-BMAD 诚实边界）。
6. **编号占位**：决策卡两处把 I15+/V17+ 留给 worktree 不变量；本批占用 I15、I16、V17、V18，顺延改读 I17+/V19+（F4、F5）。
7. **V17 命令形态可用**：上游脚本 `--check` 与 `--key` 不可同用（须分两次跑），带 `--no-workspace` 可只读指定项目根、不继承外层工作区；预演读数见第四节。

## 二、逐处现文／拟文

行号仅供定位（锚点不钉行号）；落库以现文原句恰一命中为准。标〔连带〕＝超出库主提示词五批件字面的部分，均经库主 2026-12-20 裁定。

### A 组　新增 `scaffold-bmad/_bmad/custom/` 三件

拼装法：库版头注（UTF-8、LF）＋空行＋抄录源自首个 `[` 行起的正文原字节。三件正文不复制进本稿（家＝入库后的三件；抄录源在 agent-team 侧删除后即只剩库件），对账基准如下：

| # | 文件 | 抄录源 | 头注 | 正文段字节数 | 正文段 sha256 |
|---|---|---|---|---|---|
| A1 | `bmad-build-auto.toml` | agent-team `团队/BMAD定制/` 同名件（全件 1674 B，sha256 `ae83c929037da95211d972accfd9cf9af858725d3245d0536c0c608459e5f923`） | 库版 8 行 | 874 | `5e3c70b911351c3810377d58f6b778065d6305bbfb3e8417ccf2717e399c496e` |
| A2 | `bmad-build.toml` | 同上（1479 B，`b6458aff5051837fc1d130df401b1bd8fac3ffd2da281a5b12751c6a6949a67e`） | 库版 7 行 | 842 | `0933d49ac834043d31b4bd22337b52a99562a548722818f736301232d86c7d88` |
| A3 | `bmad-review.toml` | 同上（1889 B，`e78fdf4b86f072258a70184f76c3104174a5387b3d44fa766ba057e2c2f5c228`） | 库版 10 行 | 861 | `2dfec9af0fc3aef153678f70e6b4f7123f21629d937bddc7c3fa6a3a81173335` |

头注改写口径（D3）：做法说明保留；去掉抄录源头注里的行号与「临时保管位／库批落地即删本件」两行（那是对 agent-team 侧那份的描述，入库后不成立）；裁定出处以指针留痕。三件头注全文：

A1 `bmad-build-auto.toml`：

```toml
# vibe-methods 防护定制①「审查零发现合法，不许凑数」——bmad-build-auto 件（库 v1.38.0 入库）。
# 生效位置＝目标项目 _bmad/custom/：随 scaffold-bmad 实例化落入，BMad 只从该目录读定制。
# 做法：按 id 整条替换 bmad-build-auto 自带的 thorough blind-hunter 视角（安装件
# .claude/skills/bmad-build-auto/customize.toml）：删去算发现下限的那句与
# "If you have zero findings, re-check ..." 一句，换成下面 Zero findings 一句，其余逐字保留。
# 另把审查强度设为 thorough（上游默认 quick）。
# 覆盖锚与重验见 兼容性契约-BMAD.md I15、V17：上游改了对应视角，按 V17 重写本件。
# 裁定出处＝库主 2026-12-11 裁定（agent-team 决策卡「已决事项」9、21）。
```

A2 `bmad-build.toml`：

```toml
# vibe-methods 防护定制①「审查零发现合法，不许凑数」——bmad-build 件（库 v1.38.0 入库）。
# 生效位置＝目标项目 _bmad/custom/：随 scaffold-bmad 实例化落入，BMad 只从该目录读定制。
# 做法：按 id 整条替换 bmad-build 自带的 blind-hunter 视角（安装件
# .claude/skills/bmad-build/customize.toml）：删去算发现下限的那句与
# "If you have zero findings, re-check ..." 一句，换成下面 Zero findings 一句，其余逐字保留。
# 覆盖锚与重验见 兼容性契约-BMAD.md I15、V17：上游改了对应视角，按 V17 重写本件。
# 裁定出处＝库主 2026-12-11 裁定（agent-team 决策卡「已决事项」9）。
```

A3 `bmad-review.toml`：

```toml
# vibe-methods 防护定制①「审查零发现合法，不许凑数」延伸到 bmad-review 的 adversarial 视角
# （回顾技能 bmad-retrospective 第二阶段会间接调用 bmad-review；库 v1.38.0 入库）。
# 生效位置＝目标项目 _bmad/custom/：随 scaffold-bmad 实例化落入，BMad 只从该目录读定制。
# 做法：按 code 整条替换 bmad-review 自带的 adversarial 视角（安装件
# .claude/skills/bmad-review/customize.toml）。上游这一条的 instruction 只写
# 「Load references/lens-adversarial.md ...」，凑数句在那个参考文件里；所以这里把该文件全文
# 内联进来，删去「Find at least ten issues ...」与「If you have zero findings, re-check ...」
# 两句，换成 Zero findings 一句，其余逐字保留。
# 上游改了那份参考文件时，本件要跟着重写——覆盖锚与重验见 兼容性契约-BMAD.md I15、V17。
# 裁定出处＝库主 2026-12-11 裁定（agent-team 决策卡「已决事项」23）。
```

### B 组　scaffold-bmad/流程契约-BMAD.md

| # | 位置 | 现文 | 拟文 |
|---|---|---|---|
| B1 | 版本行 | `版本：v1.37.0` | `版本：v1.38.0` |
| B2 | 二节座位表「任务定义」行 | `另建执行记录卡承载执行期证据（三节替代执行）；起草核对习惯见十节）` | `另建执行记录卡承载执行期证据（三节替代执行；`bmad-build-auto` 票例外见三节）；起草核对习惯见十节）` |
| B3 | 三节「任务卡的替代执行」段，句「卡不参与阶段识别。」之后、「例外四要素」之前 | （无；插入点锚＝`卡不参与阶段识别。例外四要素（规则／理由／风险／补偿）按偏离时期记：`） | 插入：`` `bmad-build-auto` 票例外（v1.38.0）：不建执行记录卡——建造运行一次跑完，执行期没有当值会话维护一张卡；本票的验证轮次与失败片段由 plan 的 Verification 节与 Review Triage Log 承载（上游座位见兼容性契约-BMAD I16），编排者台账逐票记一行补位。例外四要素——规则＝本段一票一卡；理由＝上述运行形态；风险＝库侧「一票一卡」读数在这类票上没有；补偿＝上游自带座位＋编排者台账行。 `` |
| B4a | 四节首条 | `报告缺口；bmad-build-auto 票不适用；三态口径叠加于 Verification 节；` | ``报告缺口；`bmad-build-auto` 票的落位见本节「`bmad-build-auto` 票的治理」条；三态口径叠加于 Verification 节；`` |
| B4b | 四节首条 | `本票各层轮次台账落执行记录卡（三节）；外部依赖层` | ``本票各层轮次台账落执行记录卡（三节；`bmad-build-auto` 票落 Verification 节）；外部依赖层`` |
| B5 | 四节「冻结块批准权威」的 build-auto 行 | ``- **`bmad-build-auto`**：使用 `<intent-contract>`，**不适用本节**；如需治理另批。`` | ``- **`bmad-build-auto`**：使用 `<intent-contract>`，**不适用本节**；意图批准权威与置 done 落位见本节末「`bmad-build-auto` 票的治理」条。`` |
| B6 | 四节末，「Never/冻结条款验收现场突破三要件」整段之后、`## 五、裁剪与例外` 之前 | （无；新增一条） | 新增，全文见下 |
| B7〔连带〕 | 六节 | `- 宪法 lens 属 v2（v7 alpha 期不加 customize lens；届时每项覆盖先进不变量清单再落）。` | `- 宪法 lens 属 v2；对上游既有审查视角的覆盖件，先入兼容性契约-BMAD 不变量清单（现有三件见 I15）再落。` |
| B8 | 十节末「来源」行句末 | `v1.33.0 重钉＝superpowers/design/2026-12-07-BMAD-v721重钉批-设计稿.md`（句末） | 同句句末追加 `；v1.38.0 防护定制入约与 `bmad-build-auto` 票治理＝任务卡/2026-12-20-BMAD防护定制与build-auto两句半-条款稿.md` |

B6 新增条目全文：

```markdown
**`bmad-build-auto` 票的治理（v1.38.0）**：无人值守建造的 step-02 不设人工批准停点（上游规定本步不问不等），意图批准与置 done 改按下列两条；所依赖的上游座位见兼容性契约-BMAD I16：

- **意图批准权威**：票据树经用户批准即意图批准——`<intent-contract>` 在建造运行内只读。被用户点名（或切片时标 `plan_checkpoint`）的地基票另在计划就绪处呈用户一次：编排者以 `Halt after planning.` 调用，建造在计划就绪处停下（状态 `ready-for-dev`），用户看过后再续建。
- **置 done 落位三步**（三步齐备才可置 done）：①**写**——建造方会话（运行 `bmad-build-auto` 的会话）把完成声明四元组写进本票 plan 的 Verification 节并提交；②**核**——置 done 前编排者核验该节四元组与命令证据在位、frontmatter `deferred` 里仍成立的项与票面缺口已归具名票并在 plan 留 ref、三态口径已写入 Verification 节（归票与三态由点票收尾会话补齐，无具名票时经 Sofia（bmad-agent-po）立新票；点票收尾会话＝建造运行之外、负责收尾的会话）；③**置**——用户验收通过后，由该点票收尾会话经 `tickets.py mark` 置 done（脚本无法运行时照上文处置）。本票各层轮次台账落 Verification 节，执行记录卡例外见三节。
```

不动：二节座位表「完成证据」行（「mark done 落位见四节」指针仍对）与「审查」行的「宪法 lens 属 v2」短语（未翻案）。

### C 组　scaffold-bmad/兼容性契约-BMAD.md

| # | 位置 | 现文 | 拟文 |
|---|---|---|---|
| C1 | 版本行 | `版本：v1.36.0` | `版本：v1.38.0` |
| C2 | 不变量表 I14 行之后 | （无；插入点锚＝I14 行末 `阶段识别读到错位的文件信号 \| V14 \|`） | 新增 I15、I16 两行，全文见下 |
| C3 | 基线行 | `撤销依据与实例复验读数见该文件「注入面撤销记录」节。开工比对以本行为准。` | `撤销依据与实例复验读数见该文件「注入面撤销记录」节；I15、I16 的首验读数见该文件「防护定制与 build-auto 治理入约记录」节。开工比对以本行为准。` |
| C4 | 升级重验清单 V16 条之后 | （无；插入点锚＝V16 条句末 `核工作树内 `AGENTS.md` 存在且入库跟踪。`） | 新增 V17、V18 两条，全文见下 |
| C5 | 校准注记 2 末句 | `` `bmad-build-auto` 的 `intent-contract` 不在本节范围。`` | `` `bmad-build-auto` 的 `intent-contract` 不在本节范围（其治理见 流程契约-BMAD.md 四节「`bmad-build-auto` 票的治理」条，上游座位见 I16）。`` |
| C6〔连带〕 | 诚实边界 | `不是对 v7 任意后续大改的免疫；v7 alpha 期重验频率高于 SP 契约属预期成本。` | `不是对 v7 任意后续大改的免疫；上游迭代快于 superpowers，重验频率高于 SP 契约属预期成本。` |

C2 新增两行全文（表格行，竖线为表格分隔符）：

```text
| I15 | 防护定制三件（库 `scaffold-bmad/_bmad/custom/` 随实例化落入项目 `_bmad/custom/`；审查零发现合法、不许凑数）的覆盖锚：`skills/method/bmad-build` 与 `skills/method/bmad-build-auto` 自带 `workflow.thorough_lenses` 的 `id = "blind-hunter"` 条目（按 id 整条替换）、`bmad-build-auto` 的 `workflow.review` 键、`skills/core-tools/bmad-review` 自带 `workflow.lenses` 的 `code = "adversarial"` 条目（按 code 整条替换，instruction 内联 `references/lens-adversarial.md` 全文）；被删的上游凑数句三种（发现下限句、`Find at least ten issues` 句、零发现重查句） | 覆盖键失配致替换变追加或静默无效；内联正文落后上游；凑数句回流而无人发现 | V17 |
| I16 | `bmad-build-auto` 治理条款（流程契约-BMAD.md 四节「`bmad-build-auto` 票的治理」条）所依赖的上游座位：`skills/method/bmad-build-auto/plan-template.md` 的 `<intent-contract>` 块（建造运行内只读）、`## Verification` 节、`## Review Triage Log` 节与 frontmatter `deferred` 清单（step-04 `defer` 裁决的落位）；step-02 不设人工批准停点与 `Halt after planning.` 调用语（计划就绪处停下、状态 `ready-for-dev`）、重跑保留旧 `<intent-contract>`；`intent_gap` 旁存 patch 文件并阻塞；票行检查点 `plan_checkpoint`／`done_checkpoint` 只由无人值守运行的编排者执行 | 无人值守票的意图批准、四元组或延期项失去落位 | V18 |
```

C4 新增两条全文：

```text
- V17 防护定制三件（I15；库侧重钉时跑，对象＝库 `scaffold-bmad/_bmad/custom/` 三件对当前版上游）：①静态读——`skills/method/bmad-build/customize.toml` 与 `skills/method/bmad-build-auto/customize.toml` 的 `workflow.thorough_lenses` 仍含 `id = "blind-hunter"` 条目、后者仍有 `workflow.review` 键，`skills/core-tools/bmad-review/customize.toml` 的 `workflow.lenses` 仍含 `code = "adversarial"` 条目；三件 instruction 与上游当前版对应视角逐行对账（adversarial 对 `skills/core-tools/bmad-review/references/lens-adversarial.md`），差集只许是被删的凑数句与新增的 `Zero findings is a valid result` 一句，多出任何别的差即按上游改写三件；②动态跑——装了当前版上游的沙箱项目根内放三件，逐件跑 `uv run "{project-root}/_bmad/scripts/resolve_customization.py" --skill "<技能根>/<技能>" --project-root "{project-root}" --no-workspace --check`，报告 `ok` 为真、`errors` 与 `warnings` 为空；再不带 `--check`（两者不可同用）以 `--key workflow.thorough_lenses`（build、build-auto；build-auto 另加 `--key workflow.review`）或 `--key workflow.lenses`（review）解析，被替换条目恰一条、含上述新句、不含凑数句，条目总数与上游相同（替换未变成追加）；
- V18 读 `skills/method/bmad-build-auto/` 与 `skills/method/bmad-agent-po/references/board.md`（I16）：`plan-template.md` 的 frontmatter `deferred` 字段、`<intent-contract>` 块、`## Review Triage Log` 节与 `## Verification` 节在位；`step-02-plan.md` 本步不问不等批准句（"No human interaction"）与计划后暂停句（"Halt after planning."）在；`step-03-implement.md` 契约块只读句在（"read-only. Do not modify"）；`step-04-review.md` 的 `defer` 写 frontmatter `deferred` 与 `intent_gap` 旁存 patch 文件两句在；`board.md` 检查点只由无人值守编排者执行句在（"Only an unattended run's orchestrator honors"）；
```

不动：基线行「正式重验 V1–V16 的读数见…「v7.2.1 重验记录」节」句（历史事实）；升级重验清单引言（V17 动态步与 V15 同属「库侧重钉时跑」）；「证据归档拆分」节对本页内容的枚举。

### D 组　scaffold-bmad/AGENTS.md（宪法块前 55 行不动）

| # | 位置 | 现文 | 拟文 |
|---|---|---|---|
| D1 | 参数卡 `contracts_and_invariants` | `桥接接口面以 兼容性契约-BMAD.md 十四不变量（I1-I14）为准` | `桥接接口面以 兼容性契约-BMAD.md 十六不变量（I1-I16）为准` |
| D2 | 参数卡 `allowed_write_scope` | `默认＝项目根 vibe 文件面，_bmad/ 内不设 vibe 写入位；项目经批准的定制件在实例化时自填）` | `默认＝项目根 vibe 文件面，_bmad/ 内不设 vibe 写入位（库发防护定制三件除外，见 兼容性契约-BMAD.md I15）；项目经批准的定制件在实例化时自填）` |
| D3 | 块 3「计划通道票」句 | `动工时另建执行记录卡承载执行期证据与执行期例外（三节；起草期例外记 Plan Change Log）。` | ``动工时另建执行记录卡承载执行期证据与执行期例外（三节；起草期例外记 Plan Change Log；`bmad-build-auto` 票不建，见三节例外）。`` |
| D4 | 块 3「mark done 前置…」条 | ``由 build 运行之外的当值会话经 `tickets.py mark` 执行（流程契约-BMAD 四节）。`` | ``由 build 运行之外的当值会话经 `tickets.py mark` 执行（流程契约-BMAD 四节；`bmad-build-auto` 票的意图批准权威与置 done 落位见该节「`bmad-build-auto` 票的治理」条）。`` |

### E 组　README.md

| # | 位置 | 现文 | 拟文 |
|---|---|---|---|
| E1 | 「一、这是什么」 | `依赖面收敛于其兼容性契约的十四不变量（I1-I14）。` | `依赖面收敛于其兼容性契约的十六不变量（I1-I16）。` |
| E2 | 三种流程模式表 BMAD 行 | ``scaffold-bmad/ 整目录（六根级文件）＋scaffold/templates/（五卡并入项目 `templates/`）`` | ``scaffold-bmad/ 整目录（六根级文件＋`_bmad/custom/` 防护定制三件）＋scaffold/templates/（五卡并入项目 `templates/`）`` |
| E3 | 落位表 BMAD 条 | ``- BMAD 骑乘模式：scaffold-bmad/ 整目录 → 项目根，再复制 `scaffold/templates/` 至项目 `templates/`；`` | ``- BMAD 骑乘模式：scaffold-bmad/ 整目录 → 项目根（其中 `_bmad/custom/` 防护定制三件落入项目同名位置并入库跟踪），再复制 `scaffold/templates/` 至项目 `templates/`；`` |
| E4 | 升级清单第 2 步 | `块2 参数卡计数行改 I1-I14、` | `块2 参数卡计数行改 I1-I16、` |
| E5 | 升级清单第 3 步中段（自「实例」起至该步分号止） | ``实例 `_bmad/custom/rules.toml` 与更早的旧启动集 26 件（含既有 bmad-build/bmad-build-auto 两件）在本步一次删除；宪法到达只认 AGENTS.md 宿主原生加载（依据与读数＝兼容性契约-BMAD-证据归档.md「注入面撤销记录」节）；`` | 见下 |
| E6 | 升级清单第 9 步 | ``→旧启动集与 `rules.toml` 一并删除（第 3 步）→验证：`` | ``→旧启动集与 `rules.toml` 一并删除（第 3 步；库防护定制三件不删、删后照第 3 步复制）→验证：`` |

E5 拟文全文：

```markdown
实例 `_bmad/custom/rules.toml` 与更早的旧启动集 26 件在本步删除（旧启动集件的内容只有把 `AGENTS.md` 路径注入各技能的 `persistent_facts`）；宪法到达只认 AGENTS.md 宿主原生加载（依据与读数＝兼容性契约-BMAD-证据归档.md「注入面撤销记录」节）。**库防护定制三件不删**（v1.38.0 起：`bmad-build.toml`、`bmad-build-auto.toml`、`bmad-review.toml`，审查零发现合法、不许凑数；覆盖锚与重验见 兼容性契约-BMAD.md I15、V17）——三件与旧启动集同名，判别＝与库 `scaffold-bmad/_bmad/custom/` 同名件逐字节相同即库件，保留；其余同名件照旧删除。删除后从库 `scaffold-bmad/_bmad/custom/` 复制三件至 `_bmad/custom/`（已有且与库件相同的跳过）并入库跟踪；
```

不动：README 维护检查四项（三件是单一源，无第二副本，不设同源检查）。

### F 组　其他活文档与记账

| # | 位置 | 现文 | 拟文 |
|---|---|---|---|
| F1 | 根 `AGENTS.md` 第 77 行（参数卡，非宪法块） | `十四不变量（I1-I14，重钉批 v1.33.0 起；I10 注入面于 v1.36.0 撤销、编号保留）` | `十六不变量（I1-I16，重钉批 v1.33.0 起；I10 注入面于 v1.36.0 撤销、编号保留；I15、I16 自 v1.38.0 起）` |
| F2 | `docs/00-术语表.md`「兼容性契约-BMAD」行 | `BMAD 桥接依赖的十四项接口不变量（I1-I14）＋基线行＋V1-V16 重验` | `BMAD 桥接依赖的十六项接口不变量（I1-I16）＋基线行＋V1-V18 重验` |
| F3〔待办 1〕 | `PROMOTION.md` 晋升判据第 5 步 | `类型含"（契约级）"的行（修复或新增）称契约级行` | `类型含"（契约级）"的行（修复、新增或修剪）称契约级行` |
| F4〔连带〕 | `决策卡.md`「已决事项」首段勘误句 | `顺延改读 I15+/V17+）` | `顺延改读 I15+/V17+；2026-12-20 续勘误：I15、I16 与 V17、V18 已被防护定制入约与 build-auto 治理批占用，顺延改读 I17+/V19+）` |
| F5〔连带〕 | `决策卡.md`「BMAD v7.2.0 重钉批」段 | `随重钉批后移为 I15+/V17+；借鉴项去向待裁` | `随重钉批后移为 I15+/V17+（2026-12-20 续勘误：I15、I16 与 V17、V18 已被占用，读作 I17+/V19+）；借鉴项去向待裁` |

F4、F5 同文件两处同改，符合变更与回滚「勘误与翻案完成面」的「裁决台账类载体须同步失效注记、不许同文件两说并存」。

### G 组　证据归档追加（append-only，文件末尾追加一节）

`## 防护定制与 build-auto 治理入约记录（v1.38.0，2026-12-20）`，节内七段：

1. **裁定与出处**：指针——库 `决策卡.md`「BMAD 防护定制入库与 build-auto 两句半批」段、本稿、agent-team 回流材料卡与其设计稿两节（仓外取证件，非库内一手证据）。
2. **翻案注记（dated）**：「安装器安全扫描记录」节「处置口径」与「库侧注记」两条的“实例裁定、库只登记／新实例是否沿用由实例自定”口径自 v1.38.0 起翻案——库发范本三件、随实例化带入；「注入面撤销记录」节「实例迁移做法」一句的“旧启动集 26 件…一次删除”口径自 v1.38.0 起加三件保护与同名件判别（README 升级清单第 3 步）。
3. **范本登记**：A 组三值（正文段字节数与 sha256）＋抄录源指针。
4. **上游锚点读数（v7.2.1，静态）**：三处覆盖键所在文件、三处凑数句原句、`review = "quick"` 默认值；逐行对账读数（9／8／7 与 14／13／12）。
5. **V17 首验读数**：表（步｜命令｜读数｜三态）——对象＝落库后的库件三件，于落库当日实跑（命令形态同 V17 条②，上游脚本取 task-jar 已装 v7.2.1 件、系统 Python 直跑并禁写字节码；草稿根＝系统临时目录空项目壳）。
6. **V18 首验读数**：命中文件与原句摘录（对 task-jar 已装 v7.2.1 件只读取回）。
7. **实效层证据指针（不入库复制）**：agent-team 回流材料卡批件一所列四条（解析层 `--check` 三件、建造审查六票裁定、回顾三镜发现数、B10 deny 硬拦实测）——读数真伪未回实例仓复核。

### H 组　记账（落库同批）

CHANGELOG.md 表首新行两行（同版本成组，主行在上）：

```text
| 2026-12-20 | v1.38.0 | 新增（契约级） | 这版把三条审查防护定制范本收进库，新实例化自带，升级不再误删。BMAD 防护定制入库与 build-auto 两句半批（库主 2026-12-20 立批与裁定，原话见决策卡「BMAD 防护定制入库与 build-auto 两句半批」段；先测后回库，实效证据指针见 agent-team 回流材料卡）：三件定制入库于 `scaffold-bmad/_bmad/custom/`——`bmad-build-auto.toml`（审查强度设 thorough 并替换 blind-hunter 视角）、`bmad-build.toml`（同款替换）、`bmad-review.toml`（替换 adversarial 视角、内联上游参考文件），审查零发现合法、不许凑数，正文与抄录源逐字节一致、头注改库版；随实例化落入项目 `_bmad/custom/`。覆盖锚入约＝兼容性契约-BMAD I15 与重验 V17（上游改了对应视角即按 V17 改写三件）；README 升级清单第 3 步加同名件判别与三件保护。契约版本行：兼容性契约-BMAD 钉 v1.38.0。细目见 `任务卡/2026-12-20-BMAD防护定制与build-auto两句半-条款稿.md` | 上游换代后定制覆盖件静默失效、审查凑数句回流；库升级清单把防护定制当旧残留无声删除 | 组合（共享+BMAD） |
| 2026-12-20 | v1.38.0 | 修订（契约级） | 同批另两件：无人值守建造票有了明文治理，一句过期前提清掉。①流程契约-BMAD 四节新增「bmad-build-auto 票的治理」条——意图批准权威＝票据树经用户批准；置 done 落位三步＝建造方会话写四元组进 Verification 节、编排者核验（四元组与命令证据、延期项归具名票、三态口径）、用户验收后由建造运行之外的点票收尾会话置 done；三节登记其执行记录卡例外（四要素随条文），原两句「不适用」改指针句；所依赖的上游座位入约＝I16 与重验 V18。②六节「v7 alpha 期不加 customize lens」的时间前提自 v7 正式发布日起已过期，与兼容性契约-BMAD 诚实边界的同款前提一并改为不带时间前提的常设条件。连带：scaffold-bmad 参数卡写入位加三件除外短语；不变量与重验计数改 I1-I16／V1-V18（五处）；决策卡编号占位续勘误（顺延读 I17+/V19+）；PROMOTION 对契约级行的括注补「修剪」。契约版本行：流程契约-BMAD、兼容性契约-BMAD 钉 v1.38.0。细目见同上一张条款稿 | 无人值守票在没有意图批准或四元组核验下被置 done；过期前提误导读者以为库里不该有定制覆盖件 | 组合（共享+BMAD） |
```

入口 `00-项目入口.md`：当前状态段整体替换为本批收口语（指针）；待办清单第 1 条（PROMOTION 括注）删行办结、呈批期登记的待批准件条删行；观察池新增一条——

```text
- 防护定制与 build-auto 治理生效验证（规则生效验证形·2026-12-20 登记；指针＝CHANGELOG v1.38.0 记行）：规则锚＝兼容性契约-BMAD I15／I16 与 V17／V18、README 升级清单第 3 步、流程契约-BMAD 四节「bmad-build-auto 票的治理」条；到期触发＝下一次上游重钉、任一 BMAD 实例执行升级清单第 3 步、任一实例首张 build-auto 票置 done，先到者；回看动作＝核 V17 是否照跑并拦住失效、实例三件是否保住、置 done 前三步是否照做。
```

观察池由 6 条增至 7 条（上限 8）。交接卡 `交接卡.md`：收口时按座位表整体重写（最后可信版本、须载项见第三节）。

## 三、下游消费点与移交清单（本库零写入）

1. **agent-team**：临时保管位 `团队/BMAD定制/` 三件自本批落库起可删——由库主回 agent-team 会话执行，不在本批；团队层与 build-auto 两句半、执行记录卡例外有关的写法（派活说明、团队配置）可改引库条文（流程契约-BMAD 四节）；观察池销账由 agent-team 会话做。另请转达：回流材料卡批件二的实测注写「见批件四」，批件四为重验清单，疑为指针笔误（团队侧文件，本库不改）。
2. **task-jar**：下次按 README「BMAD 完整链升级」清单同步 v1.38.0——现有三件是抄录源头注版、与库件不逐字节相同，第 3 步会将其判为「其余同名件」删除后以库件覆盖；升级后冒烟脚本「库批落地前不执行第 3 步」的限制即可解除。
3. **beacon 等旧基线 BMAD 实例**：下次同步叠加 v1.38.0（交接卡「精确下一步」同步）。

## 四、预演读数（起草期，2026-12-20）

对象＝按 A 组拼装法生成的三个候选项（尚未入库）；草稿根＝系统临时目录下的空项目壳（`_bmad/custom/` 放三件）；上游脚本＝task-jar 已装 `_bmad/scripts/resolve_customization.py`（v7.2.1），系统 Python 3.11 直跑、禁写字节码（脚本自身也禁写），加 `--no-workspace`。task-jar、agent-team 与本库规则面零写入。目录为非耐久工作件，读数以本节为准。

- **现文锚点**：第二节 33 处现文锚点逐条对目标文件计数，全部恰一命中（0 不合）。
- **候选项**：A1 1680 B（头注 8 行）、A2 1556 B（7 行）、A3 1872 B（10 行）；正文段与抄录源逐字节全等（三值同 A 组表）、CR=0、无 BOM。
- **`--check` 三件**：退出码均 0；报告 `ok: true`、`errors: []`、`warnings: []`、`checked_files` 恰为本件（各 1 件）。
- **`--key` 解析**：build-auto——`workflow.review = "thorough"`，`workflow.thorough_lenses` 四条（blind-hunter、edge-case-hunter、verification-gap、intent-alignment）；build——同四条；review——`workflow.lenses` 五条（adversarial、edge-case-hunter、verification-gap、structure、prose）。三件被替换条目各恰一条，instruction 含 `Zero findings is a valid result` 句、不含三种凑数句；条目总数与上游相同，即替换未变成追加。
- **stderr**：`--check` 三件零行；`--key` 的 build 与 build-auto 各一行“setup: … scripts … missing or out of date. Offer to run `bmad setup`.”——空项目壳没有 `_bmad/method/scripts/` 所致，属预期，真实实例与重钉沙箱不出现。

正式首验读数于落库后对库件重跑，落证据归档（G 组第 5、6 段）。

## 五、先答后加（宪法总纲取舍三）

| 新增内容 | 防的不可补偿后果 | 每批成本 |
|---|---|---|
| I15、V17 | 上一代启动集的死法重演：上游换代后覆盖件静默失效、审查凑数句回流而无人发现 | 库侧重钉时多跑三条命令（两次调用）、多读两个文件；实例零成本 |
| I16、V18 | 无人值守票在没有意图批准或四元组核验的情况下被置 done，事后无人发现 | 库侧重钉时多读五个文件的关键句 |
| 四节新条目与三节例外句 | 同上；另消除原「不适用」一句的射程歧义 | 条文约 9 行；按票执行的动作与实测做法相同、不新增动作 |
| README 第 3 步三句 | 库升级清单把防护定制当旧残留无声删除 | 执行者多一次文件比对 |
| 观察池一条 | 无（是前四项的失效条件登记） | 到期回看一次 |

## 六、落地记录（2026-12-20）

批准与读法见 `决策卡.md`「批准（2026-12-20…）」段。

**提交**（`git show --stat` 已亲读，文件清单与行数见提交本身）：批准记录 `01ed3f9`；规则面 `ad413ab`（13 个文件，+158／−26：改动 10 件＋新增 3 件）；入口 `d6e6dfa`。起草期另三笔：决策卡裁定段 `5b52a7a`、本稿 `58fd6ae`、入口呈批登记 `a66c3d7`。审查记录 `ed55493`；审查后补丁 `39c8855`（3 个文件各 1 行；规则面最后变更）。

**逐处读数**（落库提交的工作树上跑；核对脚本＝仓外非耐久工作件，全量输出另存系统临时目录）：

- 第二节 27 对替换与插入点（B–F 组）：旧句 0 命中、新句各在场 1 次。核对脚本首版读数 `不合项总数 = 1 ；逐处对数 = 27`——该 1 项系把插入点锚 `## 五、裁剪与例外` 误列入“旧句应为 0”清单（标题本应保留），属脚本口径；结构检查另证 B6 新条目位于「Never/冻结条款验收现场突破三要件」段之后、`## 五` 之前。
- 新增件结构：I15、I16 两行各恰一行、竖线数各 5，位于 I14 行与「## 基线行」之间；V17、V18 两条位于 V16 与「## 校准注记」之间；四节新条目的「意图批准权威」「置 done 落位三步」两行各在场 1 次。
- A 组三件：正文段与 A 组三值（字节数与 sha256）全等、与抄录源正文逐字节全等、与预演候选项逐字节相同；暂存 blob 与工作文件一致；已入库跟踪（`git ls-files scaffold-bmad/_bmad` 输出三行）。
- V17、V18 首验读数落 证据归档「防护定制与 build-auto 治理入约记录」节（机检汇总行逐字抄录；因果层两轮恰等，`DIFF-AB rc=0 行数=0`）。V17① 静态对账的汇总脚本首版对 `bmad-review` 件判 False，系脚本凑数句关键词表漏列 `Find at least ten issues` 一句；逐行读差集原文后修正口径，三处差集均为两句换一句。

**共同检查**（同一工作树）：

- 4 份 `AGENTS.md` 前 55 行对 `ef07f50` 同文件逐行全等，哈希前 12 位均 `53c4a0aeec74`；宪法块版本钉子仍为 v1.34.0。块外改动只在根 `AGENTS.md`（参数卡一行）与 `scaffold-bmad/AGENTS.md`（参数卡两字段与块 3 两句）。
- README 维护检查四项通过：SP 两契约与两模板同源 diff 无输出（退出码 0）；入口待办 1 条（上限 5）；观察池活跃 7 条（上限 8）；`locale charmap` 为 UTF-8。
- 计数联动与过期前提残余（活文档面，不含证据归档与历史工件）：`I1-I14`、`十四不变量`、`十四项`、`V1-V16` 零命中；`V1–V16` 两处均属历史事实或历史注记（兼容性契约-BMAD 基线行指「v7.2.1 重验记录」节、决策卡重钉批注记）；`v7 alpha 期` 与 `customize lens` 各仅 决策卡本批裁定段 1 处（对被清理句的带日期转录）；`库只登记` 两处为“本库只登记回归位／移交”的无关子串。（2026-12-20 审查后勘正：本条检索面未含 CHANGELOG——表首第二行（本批 v1.38.0）对被清理句的引录各含 `v7 alpha 期`、`customize lens` 1 处，历史行零命中；“各仅 决策卡本批裁定段 1 处”只在不含 CHANGELOG 的检索面内成立。）
- 落库提交 13 个文件回车符 0、无 BOM、末尾有换行。
- 证据归档 append-only：落库前内容是现行内容的逐字节前缀，追加 31 行，新节标题 1 个（位于追加段首）。
- CHANGELOG 表首两行列数各 6。
- 审查后补丁（`39c8855`）后复验：README 第 3 步新句在场 1 次、旧句 0 命中，第 3 步首尾完整、第 9 步括注未受影响；PROMOTION 新括注在场 1 次、旧括注 0 命中；CHANGELOG 表首两行各 6 列、版本与类型未变；三件库件、两份 BMAD 契约、证据归档、根与 `scaffold-bmad` 两份 `AGENTS.md`、术语表对 `ad413ab` 逐字节零变化（V17／V18 的验证对象未变，首验读数沿用）；4 份宪法块对 `ef07f50` 仍全等；README 维护检查四项通过；三个文件回车符 0、无 BOM、末尾有换行。复验脚本首跑 25 项报 1 条不合，系脚本把 CHANGELOG「类型」列当版本号比对（列号写错），直接读出两行文本确认无误（`问题登记卡.md` 2026-12-20 行⑤）。

**完成声明四元组**

- 主张：本稿第二节 A–H 按批准拟文落库，库版本 v1.38.0（CHANGELOG 表首两行）；独立审查提出的重要 1 项与轻微 3 项全部处置——轻微 2 项直接改记账件，重要 1 项与括注一项按库主裁定以补丁落库（下一节「审查后补丁」）；入口、决策卡、问题登记卡记账同批。
- 证据：上列逐处读数、共同检查与补丁后复验；V17／V18 首验读数＝证据归档同名节；独立审查结论与席位独立复算见下一节。
- 覆盖范围：规则面提交 `ad413ab`、审查后补丁 `39c8855` 与入口提交的全部改动文件；库自身入口与交接卡。
- 未验证项：（1）实例侧——新实例是否自带三件、task-jar 等既有实例执行升级清单第 3 步后三件是否保住、build-auto 票是否照四节置 done（到期触发见入口观察池「防护定制与 build-auto 治理生效验证」条）；（2）V17 所用上游脚本与技能件取自 task-jar 已装副本（`skills-lock.json` 全等基线），未对库侧沙箱重装复跑；（3）证据归档新增节里转自仓外的实效读数，未回实例仓复核真伪；（4）独立审查未核范围照录（下一节）；审查后补丁未送复审，当值复验见上。

## 七、独立审查记录（2026-12-20；1 路）

- 席位：全新上下文、只读。对象＝规则面提交 `ad413ab` 的全量改动、入口提交 `d6e6dfa`、CHANGELOG 表首两行、4 份宪法块；批准基线＝本稿第二节。席位首跑因账户套餐余额不足在起步时中断、无任何产出；库主切换套餐后同一席位从头完整跑一遍。席位回报开工与收工 HEAD 同为 `9b280be`，工作区仅未跟踪文案一行、全程零改动。
- 结论：修后可收口——无严重项、无越界改动、无漏落错落。
- 席位独立复算（不采信本稿自述）：三件正文段 sha256 三值与本稿 A 组全等、与抄录源正文逐字节相同，头注 8／7／10 行逐行全等；4 份 `AGENTS.md` 前 55 行哈希同 `53c4a0aeec74…`、对 `ef07f50` 零改动，块外改动只在根 `AGENTS.md` 第 77 行与 `scaffold-bmad/AGENTS.md` 四处；B–F 组 30 行逐处核对（26 处替换＋B3 插入段＋3 处新增全文）逐字全等；I15／I16、V17／V18、B6 的位置与结构无误，新句各恰一次；临时壳内复跑 `--check`×3 与 `--key`×3、静态对账 9／8／7 与 14／13／12，读数与证据归档 V17 读数表逐项吻合；I15／I16 所列覆盖锚与上游座位对已装件逐一坐实；V17 条②命令形态与上游脚本参数一致（`--check` 与 `--key` 代码级互斥）；四节治理条、三节例外句、两份指针句、块 3 两句、I16／V18 对同一事实表述一致，「谁做、谁核、何时」读得出唯一答案；证据归档 append-only、翻案注记点名到位、读数表算术自洽。
- 重要 1（README 升级清单第 3 步同名件判别法）：与库件同名但不逐字节相同的件一律删除，本步又无备份或先 diff 的前置（第 9 步迁移路径有备份，第 3 步独立执行时没有）；实例若曾在库发三件上叠过自己的定制，会连同旧件一起被静默删除、不可恢复。起草期当值已自查到同一处并挂呈。处置待库主裁，见本节末。
- 轻微 2（PROMOTION 契约级行括注未含「修订」，而本批 CHANGELOG 第二行类型即「修订（契约级）」，全表首例）：按「类型含“（契约级）”」的含规则仍自洽，只是括注举例与自家用例未对齐。处置待库主裁，见本节末。
- 轻微 3（落地记录残余扫描的读数陈述漏计 CHANGELOG）——已办：落地记录该条加 dated 勘正。
- 轻微 4（CHANGELOG 第二行短语「原两句「不适用」改指针句」不精确：「冻结块批准权威」的 build-auto 行保留「不适用本节」，换成指针句的是「如需治理另批」）——已办：改为「原「票不适用」与「如需治理另批」两句改指针句」；本稿 H 组批准拟文不回改，字面差异以本节为准。
- 席位未核范围（照录）：归档「两轮恰等」未复现（席位只做单轮复跑，各项读数吻合）；归档中 agent-team 侧实效读数未回实例仓复核真伪；实例侧实效（新实例是否自带三件、task-jar 执行第 3 步后三件是否保住、build-auto 票是否照三步置 done）属观察池到期触发；agent-team 侧只读核了三件抄录源，其回流材料卡与决策卡未逐字审；本稿「33 处现文锚点」的自述计数口径未逐项对账（席位对 B–F 组 30 行逐处实核，计数可自洽）；库主未跟踪文案按边界禁读。
- 过程中断（照实留痕）：席位首跑在起步时因账户套餐余额不足失败（状态 failed、无产出），库主切换套餐后由当值向同一席位发消息续跑；恢复前当值核过 HEAD 与工作区未动。

**待裁三项**（超出库主已批准拟文的规则面改动与账本写入，当值不自行处置）：

1. 重要 1 的修法——README 第 3 步是否加句。
2. 轻微 2 的修法——PROMOTION 括注是否补「修订」，或改本批 CHANGELOG 第二行的类型词。
3. 本批自纠的检查脚本小错（`问题登记卡.md` 2026-12-20 行，LEDGER 行57 同族）是否誊入 LEDGER 计复发。

**裁定与处置**（2026-12-20，库主逐项选定会话建议；转录见 `决策卡.md`「审查后三项」段）：

1. 重要 1——取「删前备份并报告」：README 第 3 步在「其余同名件照旧删除」之后加备份与报告句（全文见下）。
2. 轻微 2——取「括注补『修订』」：PROMOTION 括注改「（修复、新增、修订或修剪）」。
3. 取「只登记不计复发」：`问题登记卡.md` 2026-12-20 行加注，未誊入 LEDGER。

**审查后补丁**（提交 `39c8855`；3 个文件各 1 行，只动措辞、不改约束语义；README 与 PROMOTION 无版本行，契约版本行不重钉；本稿第二节批准拟文不回改，字面差异以本节为准）：

- `README.md` 第 3 步：「其余同名件照旧删除。删除后从库」改「其余同名件照旧删除：删除前先备份 `_bmad/custom/`（备份不入库），被删的、与库件不同的同名件逐件写进升级报告——实例曾在这些文件上加过自己定制的，凭备份找回。删除后从库」。
- `PROMOTION.md`：「（修复、新增或修剪）」改「（修复、新增、修订或修剪）」。
- `CHANGELOG.md` 第二行两处：轻微 4 的短语（见上）；「PROMOTION 对契约级行的括注补「修剪」」改「…补「修剪」「修订」」。
- 补丁未送复审，当值复验读数见「落地记录」节「审查后补丁后复验」。

## 八、例外

无。

过程观察（照实留痕，非例外）：本批自纠的检查脚本小错八起（预演首轮拼装脚本语法错误致对着空目录检查、静态对账关键词表漏列、落库核对把插入点锚误列旧句、收口期断言判据写错、复验脚本取错 CHANGELOG 列号、收口末一条空断言恒报 OK、最终树核对把合法出现两次的句子的期望次数写成 1、复验脚本一条断言的判定式取反），均当轮拦下、零错误结果；逐起经过见 `问题登记卡.md` 2026-12-20 行。其中首起的教训＝汇总脚本以退出码作读数而不先断言样本，重跑版先断言「候选项文件数＝3」与「`checked_files` 含本件」才采信（防假通过③「0 命中／0 样本先核脚本与检索范围」的既有要求）。库主裁定只登记、不誊入 LEDGER、不计复发（`决策卡.md`「审查后三项」段③）。
