# vibe-methods：个人 Vibe Coding 方法库

## 一、这是什么

一句话：维护一次、每个新项目实例化、随项目经验演进的长期个人方法论库。

- 定位：长期个人方法论库（方法库 + 脚手架模板 + 晋升回路），不是单个项目的宪法。
- 工具栈：Claude Code、Pi Agent 与其他 CLI Agent 混用；标准层（宪法＋docs＋卡片）一切机制以
  可移植为先（AGENTS.md 文件约定、任务模板），不依赖任何一家专属的 hooks/skills；scaffold-sp/
  是显式声明的 superpowers 流程适配层，依赖面收敛于其兼容性契约的九条不变量。scaffold-bmad/
  是 BMad v7 骑乘适配层，依赖面收敛于其兼容性契约的十二不变量（I1-I12）。
- 项目类型：AI/Agent 应用、Web 前后端工具、数据/脚本/自动化。

## 三种流程模式（实例化前选一）

| 模式 | 复制面 | 适用 |
|---|---|---|
| 便携流程 | scaffold/ 全部（五卡）＋库 docs/ 整棵 | Pi 及其他未用 superpowers 的工具 |
| superpowers 流程 | scaffold-sp/ 整目录（含七件模板与两契约）＋库 docs/ 整棵 | 以 superpowers 为流程引擎的会话 |
| BMAD 骑乘流程 | scaffold-bmad/ 整目录（六根级文件＋五卡＋启动集）＋库 docs/ 整棵 | BMad v7 完整仪式链为流程基座 × vibe 宪法标准层（完整链批 v1.4.0） |

三模式共享同一宪法（逐字节相同，版本钉子一致）与同一 docs/ 知识层；宪法与知识规则不因模式而异。
BMAD 模式的语义裁决见实例化后的 流程契约-BMAD.md；BMad 版本升级比对见 兼容性契约-BMAD.md。
SP 模式的语义裁决见实例化后的 流程契约.md；插件升级比对见 兼容性契约.md。
契约版本行（as-of）语义与影响面列定义的唯一真相源＝库 `PROMOTION.md`。
工程纪律：实例化即 git init＋全量首次提交；一切方法层落盘工件（设计稿/计划/卡片/台账/入口）保存后立即提交。

维护（五卡同源纪律）：五张卡片在 scaffold/templates/、scaffold-sp/templates/ 与 scaffold-bmad/templates/ 三处逐字节相同，
修改任一处必须同步其余两处。校验命令（库根执行）：
`for f in 决策卡 任务卡 mock台账 交接卡 问题登记卡; do diff "scaffold/templates/$f.md" "scaffold-sp/templates/$f.md" && diff "scaffold/templates/$f.md" "scaffold-bmad/templates/$f.md" || exit 1; done`

库自身以 SP 模式自实例化运行（根级三块 AGENTS.md、流程契约.md、兼容性契约.md 与 templates/ 两模板
为 scaffold-sp/ 同源副本，宪法块真相源仍在根 AGENTS.md 前块）。同源与计数校验（库根执行）：
`for f in 流程契约.md 兼容性契约.md; do diff "$f" "scaffold-sp/$f" || exit 1; done; for f in 计划模板.md 设计稿检查单.md; do diff "templates/$f" "scaffold-sp/templates/$f" || exit 1; done`
`ls scaffold-bmad/_bmad-custom-启动集/ | wc -l   # 期望 26（启动集为复制件非映射件）`
`grep -l "必报集＝宪法级修复行" README.md AGENTS.md CLAUDE.md 00-项目入口.md scaffold-sp/AGENTS.md scaffold-sp/CLAUDE.md scaffold-bmad/AGENTS.md scaffold-bmad/CLAUDE.md scaffold-sp/00-项目入口.md scaffold-bmad/00-项目入口.md | wc -l   # 期望 10（含两模板入口）`
`sed -n '/\*\*待办清单\*\*/,/^\*\*观察池/p' 00-项目入口.md | grep -c "^[0-9]\."   # 期望 ≤5（批十七：待办清单封顶）`
`LC_ALL=C.UTF-8 wc -m < 00-项目入口.md   # 字节上限（批二十三）：期望 ≤6000；以下三行为分块上限，输出 MISSING 或条目数 0 即红`
`LC_ALL=C.UTF-8 awk 'index($0,"最后写入时间")==1{print length($0)+1; f=1} END{if(!f)print "MISSING"}' 00-项目入口.md   # 期望 ≤300（最后写入时间行）`
`LC_ALL=C.UTF-8 awk 'index($0,"**当前状态**")==1{f=1} f&&!NF{exit} f{n++; t+=length($0)+1} END{print (n?t:"MISSING")}' 00-项目入口.md   # 期望 ≤1200（当前状态段）`
`LC_ALL=C.UTF-8 awk 'index($0,"**观察池**")==1{f=1;next} index($0,"**批次历史**")==1{f=0} f{ if(index($0,"- ")==1){ if(k&&((s&&length(t)>150)||(!s&&length(t)>500)))o++; t=$0; s=(index($0,"- ~~")==1); k++; n++ } else if(NF){ t=t $0; w++ } } END{ if(k&&((s&&length(t)>150)||(!s&&length(t)>500)))o++; print n+0, o+0, w+0 }' 00-项目入口.md   # 期望「N 0 0」（条目数 超限条数 折行数；N≥1）`
`LC_ALL=C.UTF-8 awk 'length($0)>1000' CHANGELOG.md | wc -l   # 期望 4（存量记名豁免：v1.17.0、v1.19.0、v1.20.0、v1.22.0 四行；新增超千行即红）`
`for f in 流程契约.md scaffold-sp/流程契约.md scaffold-bmad/流程契约-BMAD.md; do LC_ALL=C.UTF-8 wc -m < "$f"; done   # 期望三行输出，依次 ≤6000、≤6000、≤14000`
`test ! -f 交接卡.md || LC_ALL=C.UTF-8 wc -m < 交接卡.md   # 期望 ≤4000（无交接卡时无输出）`
`locale charmap   # 期望 UTF-8；本组命令依赖 UTF-8 区域设置，否则 wc -m 按字节计（假红不假绿）`

## 二、实例化步骤：复制面与落位表

复制面 = scaffold/ 全部 + 库 docs/ 整棵平移进项目（保持 `docs/…` 相对路径在项目内可解析）。落位表：

- scaffold/ 的 AGENTS.md 与 CLAUDE.md → 项目根；
- 00-项目入口.md → 项目根；
- templates/ → 项目根 `templates/` 原样保留；
- mock台账.md 首次登记 mock 前由模板复制到项目根。
- BMAD 骑乘模式：scaffold-bmad/ 整目录 → 项目根；启动集 → 项目 _bmad/custom/；其余实例化规则（钉版本、自包含、回流）三模式相同。

宪法全文复制进项目 AGENTS.md，并同源复制一份 CLAUDE.md（内容相同，覆盖不自动读 AGENTS.md 的工具）；宪法头部版本行即钉子。项目自包含、可归档；库升级不自动回流老项目——但宪法级修复例外，版本规则见库 CHANGELOG.md。

**库根的 `PROMOTION.md`、`LEDGER.md`、`CHANGELOG.md` 三个文件不进项目**，它们是库级治理文件：LEDGER 是跨项目复发计数的唯一账本（复制进项目会分叉计数，判据失效）；CHANGELOG 是钉版本比对的另一半（项目内副本会冻结在实例化时刻，比对失效）；PROMOTION 是库治理协议。项目侧的经验载体是 `templates/问题登记卡.md`——完整的回流与项目升级流程见第三节。

superpowers 流程模式的复制面与落位见上表；其余实例化规则（钉版本、自包含、回流）三模式相同。

## 三、经验回流：从项目教训到库升级，再升级当前项目

库的价值不在建库这一次，而在回路转起来。三个阶段：

**阶段一：项目运行中（每个项目都要做）**

1. 任务收尾时若发生返工、脏数据、花错钱——任务卡末行的固定提醒会触发——把 `templates/问题登记卡.md` 复制到项目根，按五字段登记（现象 / 根因 / 修复 / 代价 / 证据）。红线：未填全五字段不得声称已修复。

**阶段二：库复核与晋升（每完成 2-3 个项目，或随时想复盘时）**

2. 把各项目问题登记卡的条目**誊入库根 `LEDGER.md`**——这是跨项目复发计数的唯一账本，不誊入就数不起来。
3. 达到晋升判据的教训——LEDGER 中**复发 ≥2 次**，或**单次代价超阈值**（返工超半天 / 脏数据 / 花错钱）——按 `PROMOTION.md` 协议提炼入库：必须回答"防哪个具名风险"，按答案进对应层（反射层＝改宪法，两份同源同步改 / 知识层＝改 docs/ 阶段文件 / 模板层＝改模板字段或固定文本），并在 `CHANGELOG.md` 记一行；**动了宪法的行必须打"宪法级修复"标**。

**阶段三：回流项目——库升级后，当前/老项目怎么跟进**

新开的项目天然获得新版（复制面自带新宪法与 docs/）。已开工的项目**钉在旧版本、不会自动跟进**，升级走这里：

1. 查库 `CHANGELOG.md`：是否存在晚于你项目宪法头部版本行的行（同行多版本以表序为准——位于你版本行之上即"晚于"）——**带"宪法级修复"标的是必须处理的**（宪法边界节的开工比对条款就是为它设的）。按行尾**影响面**列过滤：必报集＝宪法级修复行 ∪（影响面为共享或含你所用模式的行），其余按需（便携/未用流程适配层项目"含本模式"＝共享轨行）；必报谓词与影响面/契约版本行语义的唯一真相源＝库 `PROMOTION.md`（只读指针）。
2. 选升级范围，二选一：
   - **只合并宪法级修复（默认）**：改动小，保留项目现状；
   - **整库刷新（差距大时）**：用库的宪法与 `docs/` 覆盖项目同名文件，**必须保留项目侧产物**（`00-项目入口.md`、决策卡 / 任务卡、mock台账、问题登记卡——这些是你的项目状态，不是库内容），最后把项目宪法版本行改成库的新版本号。保留项目侧入口后，按其页脚"下一步"节口径（定长骨架）做一次判活迁移：活待办进待办清单（≤5）、登记项进观察池、死条目删，详情不在别处的孤儿信息安置进项目侧任务卡/决策卡附件或问题登记卡；逐段盘点留痕于项目任务卡。
3. **SP 流程模式项目加查两契约副本**：比对项目 `流程契约.md`/`兼容性契约.md` 的"版本："行与库对应文件（as-of 语义见库 `PROMOTION.md`）——库侧值晚于项目侧即用库对应文件覆盖项目副本（项目侧契约内证据先并入，参照 BMAD 节做法），副本随库件取值；影响面列含 SP 的行按步骤 1 必报集处理。
4. 把 `<方法库路径>` 换成本 README 所在目录，直接对项目 Agent 说：

   > 方法库在 `<方法库路径>`。请读它的 AGENTS.md 与 CHANGELOG.md，与我项目宪法（本目录 AGENTS.md 头部版本行）比对：存在晚于我版本的条目时，逐条列出差异，按必报集谓词过滤（必报集＝宪法级修复行 ∪（影响面为共享或含本模式的行），其余按需，完整谓词见库 PROMOTION.md），列出必报集各行并请示我按哪种范围合并；合并完成后把我的宪法版本行更新为库的新版本，CLAUDE.md 同源同步。

### BMAD 完整链升级（v1.x 骑乘实例 → 当前库版本）
> 版本无关口径：以两契约"版本："行与库 `CHANGELOG.md` 为准（as-of 语义见库 `PROMOTION.md`）；必报集＝宪法级修复行 ∪（影响面为共享或含 BMAD 的行），其余按需（完整谓词见库 `PROMOTION.md`）。
1. 复制库 `scaffold-bmad/流程契约-BMAD.md`、`兼容性契约-BMAD.md`（规则页）、`兼容性契约-BMAD-证据归档.md`（无版本行，随规则页同步复制；当前对应 v1.12.0）覆盖项目同名件——项目侧既有契约内的首验/冒烟证据段先并入归档文件再覆盖，防证据丢失；
2. 更新 AGENTS.md：块2 参数卡计数行改 I1-I12、块3 偏好声明整块替换为库当前版（整块替换，不按任何契约版本行判定是否更新——块3 无独立版本行，每次执行本清单全量替换；标记内 bmad-project-context 块与项目自填字段保留）；CLAUDE.md 同步镜像；
3. 复制库 `scaffold-bmad/_bmad-custom-启动集/` 新增 24 件 toml 至 `_bmad/custom/`（既有
   bmad-build/bmad-build-auto 保留，合计 26 件）；
4. 补装 21 技能＋1 模块（33 项全名单＝兼容性契约-BMAD.md I1 行）：**必须钉基线安装**——skills CLI
   无 ref 旗标，先克隆并检出 `兼容性契约-BMAD.md` 基线行所载 SHA，再以本地路径安装（命令形态见
   兼容性契约-BMAD-证据归档.md 冒烟记录节偏差①）；装后 `ls .claude/skills/` 对名单核数。
   **不得**直接 `npx -y skills add bmad-code-org/BMAD-METHOD --skill …`（装的是远端默认分支）：
   2026-11-25 实查远端 main 已偏离基线——I1 名单 6 项被取代、其余 27 项路径改为 `skills/<模块>/<技能>/`、
   render 输出契约已变，装到即与块3、流程契约-BMAD、启动集不匹配；
5. 开工比对：`ls .claude/skills/` 对兼容契约 I1 名单核数＋安装/升级记录钉定 SHA 对基线行
   （BMad v7 无 bmad CLI——v1.4.1 勘误），不一致先跑 V1-V12 重验；
6. 升级后按新偏好声明续跑：探索期状态＝AWAITING_REQUIREMENTS，经 hub 续跑仪式链不重开访谈；
   入口按输入厚度选——半成形走 forge-idea/brainstorming 先锻造，已成形走 product-brief/prd，
   深化工具（advanced-elicitation/party-mode）随叫随到，用户满意后 bmad-spec 蒸馏→PLANNING；
7. 若为复发#1 相关实例（beacon-agent-hub）：续跑完成时由库侧会话回填库 LEDGER 修复列＋项目
   登记卡五字段（触发点已写入本 checklist）。
8. 入口骨架判活迁移：项目 `00-项目入口.md` 保留项目侧内容，按其页脚"下一步"节口径（定长骨架）重组——活待办进待办清单（≤5）、登记项进观察池、死条目删，孤儿信息安置进项目侧任务卡/决策卡附件或问题登记卡；逐段盘点留痕于项目任务卡。

### SP 流程模式升级（实例 → 当前库版本）

> 版本无关口径：以两契约"版本："行与库 `CHANGELOG.md` 为准（as-of 语义见库 `PROMOTION.md`）；必报集＝宪法级修复行 ∪（影响面为共享或含 SP 的行），其余按需（完整谓词见库 `PROMOTION.md`）。superpowers 自身版本以 `兼容性契约.md` 基线行为准。
1. 复制库 `scaffold-sp/流程契约.md`、`兼容性契约.md`、`templates/计划模板.md`、`templates/设计稿检查单.md` 覆盖项目同名件——项目侧契约内的证据先留档再覆盖，防证据丢失；
2. 更新 AGENTS.md：块3 流程偏好声明整块替换为库 `scaffold-sp/AGENTS.md` 当前版（块3 无独立版本行，每次全量替换；参数卡项目自填字段保留，其中 stack_and_versions 的 superpowers 版本号随基线行同步）；CLAUDE.md 同步镜像；
3. 技能对齐基线行：会话所用 superpowers 版本与基线行不一致时，对齐到基线行所载标签——项目级落盘做法＝逐件 `git cat-file blob <标签>:skills/<路径>` 取内容入 `.claude/skills/`（不用工作树磁盘态与 `git archive` 默认输出，二者随本机行尾配置带回车符），装后 `ls .claude/skills/` 核技能数与文件数、暂存后 `git ls-files -s` 对 `git ls-tree -r <标签> -- skills` 逐件核 blob 号、逐件核工作副本无回车符；用插件安装的会话改插件版本；
4. 开工比对：版本仍与基线行不一致时先跑 `兼容性契约.md` 的 V1-V7 重验（两契约副本的比对见上文阶段三第 3 步）；
5. ZCode 会话加查工作区接线：`.zcode/skills` 指向 `.claude/skills`、`.zcode/hooks/session-start` 头注所载版本与基线行一致（样例＝库根同名件）；
6. 项目 `00-项目入口.md` 的「superpowers 版本」行同步；入口骨架判活迁移同上节第 8 步。

## 四、出处与边界

- 内容出自四份源材料：《工程规范》《企业级 SPEC 驱动开发全周期 SOP》《大型项目防返工开工范式》（项目开工演示包 docs/方法/ 目录）与《课堂口述提示词》。
- 三条边界：本库不证明采用它的项目达到生产要求（规则是个人经验与公开工程资料的综合提炼）；不含行业合规、实时系统、嵌入式、密码学实现等专项规范；不追求零返工——只消灭失控性返工，给学习性返工留合法空间。
- 规则语气（必须／应当／按条件启用）以 docs/10-开工/裁剪指南.md 为准。
