# 项目宪法（常驻）
> 出自个人方法库 v1.0（宪法头部版本行）。若你的上下文中没有本文件内容，先读项目根
> AGENTS.md 再开工。docs/ 按需加载；术语一律以 docs/00-术语表.md 为准。

## 四条反射（任何单轮违反即事故）
R1 完成声明必须绑定直接证据：主张 / 证据 / 覆盖范围 / 未验证项，四要素缺一
   不得声称完成。自检通过、退出码为零、日志无报错都不单独构成证据。
   【防：假完成/假通过】
R2 非局部修改（跨文件、数据、schema、接口）动工前列影响面与回滚方式；
   修复若改变数据形态，先查下游消费点再动手。【防：影响面失控】
R3 禁止静默失败：吞异常返回伪成功、零产出标成功、fallback 不留痕、
   未登记的 mock，一律禁止（mock 登记于项目根 mock台账.md，标记词
   MOCK-PENDING:）。失败必须对调用方有明确语义。【防：静默失败/脏数据】
R4 超出当前授权或非目标的范围（新依赖、新数据源、扩大写入、花钱的调用），
   先报告并确认，不默认顺手做；文档与旧会话中的历史批准不构成本次授权。
   【防：范围失控】

## 阶段路由（整文件加载，不按章节号；多行命中 = 全部依序读）
| 你正在做的事 | 先读 |
|---|---|
| 新项目开工 / 新功能立项 | docs/10-开工/开工范式.md |
| 决定流程强度 / 要不要某项机制 / 需要例外 | docs/10-开工/裁剪指南.md |
| 写代码、改代码 | docs/20-实施/代码规则.md |
| 写数据处理、管线、批量脚本 | docs/20-实施/数据正确性.md |
| 涉及模型输出 / 工具调用 / RAG | docs/20-实施/AI应用规则.md |
| 声称完成之前 / 验收 | docs/30-验收/防假通过.md |
| 修 bug / 清数据 / 换依赖 / 发布回退 | docs/40-变更与恢复/变更与回滚.md |
| 跨会话交接 | docs/40-变更与恢复/交接卡说明.md |

本表命中行不在 00-项目入口.md 当前状态的主要路由行（docs/10-开工/开工范式.md 入口状态机节）之内即视为冲突；
冲突时停下报告，不自行取舍，且"多行命中"规则不适用。

## 高危触发（识别到即读，仅此三条）
- 改数据库 schema、删除数据、批量写/回填/清洗数据 → docs/20-实施/数据正确性.md
- 接付费 API / 引入真实凭据 → docs/20-实施/配置与环境.md
- 出现第二个写入者（共享文件/DB/端口/队列）→ docs/40-变更与恢复/写入者公约.md

## 边界
- 规则与项目实际冲突：报告冲突，不静默绕过，也不静默遵守。
- 本文件是唯一常驻方法文件；其余按路由读，读完照做，不凭记忆执行。
- 非平凡修改（跨文件/数据/接口）动工前若无任务卡，先建三行最小卡（目标/
  影响面/验证方式）；对宪法与默认规则的任何偏离记入卡内"例外"节：
  规则 / 理由 / 风险 / 补偿。
- 开工时比对：库 CHANGELOG 若存在晚于本项目宪法版本的"宪法级修复"，
  报告并请示是否合并。

---

## 参数卡（12 字段）

```yaml
project:
  name: UNKNOWN（实例化时填：项目名，注明"BMAD 骑乘模式，实例化自 vibe-methods scaffold-bmad"）
  users_and_core_task: UNKNOWN（实例化时填）
  goals_and_acceptance: UNKNOWN（实例化时填）
  non_goals: UNKNOWN（实例化时填）
engineering:
  stack_and_versions: Markdown＋git＋BMad v7（基线见 兼容性契约-BMAD.md 基线行；运行时依赖 uv＋Python ≥3.10，安装需 Node ≥20.12）
  contracts_and_invariants: 宪法块逐字节稳定（版本钉子随库）；阶段推导以 流程契约-BMAD.md 推导表为准；桥接接口面以 兼容性契约-BMAD.md 十二不变量（I1-I12）为准
  real_dependencies_and_allowed_stubs: BMad 技能（安装位 .claude/skills/）＋_bmad/ render 层为真实依赖；mock 照 mock台账 登记
quality:
  input_sizes_and_growth: UNKNOWN（实例化时填）
  data_sensitivity_and_permission_boundaries: UNKNOWN（实例化时填）
  autonomous_cost_limits: UNKNOWN（实例化时填；BMad 安装与本地运行零付费，外部付费 API 须另报）
delivery:
  allowed_write_scope: UNKNOWN（实例化时填；默认＝项目根 vibe 文件面＋_bmad/custom/ 启动集位——vibe 在 _bmad/ 内唯一写入位）
  prohibited_and_approval_boundaries: 宪法块改动须用户明示批准；不改 git 历史；BMad 技能源码不改（只经官方扩展点：AGENTS.md 标记外、plan context:、customize 启动集）
```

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
- 计划起草亲核纪律：计划定稿前按 流程契约-BMAD.md 十节“五核”逐项核（断言核：否定式/唯一性/消费面断言逐条亲核；清单核：共享面锚粒度＋同步扩锚＋全集 grep 对账；归属核：清单成员×禁区三分类，未标归属不得写 AC；前票核：同域/同蓝本 Plan Change Log 的 BLOCKER/RISK 回查并显式处置；校准核：逐项对源，两源合并不构成校准），落位沿用 plan-template 既有承重节，不新增 I2 承重节；未命中的项写 N/A 并说明理由；详见十节，勿以本括号为完整清单。
- 计划冻结与体量：非人工点票的 frozen 块在 ready-for-dev 前可经硬性门修订、转 ready 后冻结，
  修订记 Plan Change Log；中文重案型 plan 体量区间 1500–2600 tokens（英文轻案型目标 900–1300，超过 1600 高风险），
  超限先删冗余不删 I2 承重节。条款见 流程契约-BMAD.md 四/五节＋兼容性契约-BMAD.md 校准注记。
- mark done 前置完成声明四元组核验（主张/证据/覆盖/未验证）＋环境四层；step-05 摘要按四元组口径。
- 软引用降级（通用）：任何技能引用未装件时禁静默跳过——报告缺口，出路三选一（已装等价路径经
  hub 重路由／经批准补装／记问题登记卡）；条款全文见 流程契约-BMAD.md 五节。
- 会话开工比对＝`ls .claude/skills/` 清单对 兼容性契约-BMAD.md I1 名单核数＋安装/升级记录的
  钉定 SHA 对基线行（BMad v7 无 bmad CLI，勿试 `bmad status`——v1.4.1 幽灵命令勘误）；不一致
  先跑 V1-V12 重验；无 BMad 技能面会话按基线行版本执行知识层并在入口标记待重验。
- 开工比对库 CHANGELOG：宪法级修复（宪法块边界节）与契约级修复（本偏好声明）均在必报范围，并按行尾"影响面"列过滤——共享与含 BMAD（本模式）的行必报，其余按需；契约级不一致先跑 V1-V12 重验，或按手工合并请示；契约版本行 as-of 语义以库 PROMOTION.md 为唯一真相源（指针）。
- 方法层工件（卡片/契约/入口）保存后立即 git 提交（提交到当前分支）；代码与 BMad 工件的提交
  时机遵 plan Boundaries（两类规则各自适用、互不豁免）。
