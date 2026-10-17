# 跨项目问题总账
条目由各项目"问题登记卡"在库复核时誊入；晋升判据（复发≥2 或单次代价超阈值）在此计数。

| 日期 | 项目 | 现象 | 根因 | 修复 | 代价 | 证据 | 复发# |
|---|---|---|---|---|---|---|---|
| 2026-10-14 | vibe-methods 库（scaffold-sp 实施计划） | 设计稿 v1.2 推导表 DELIVERED 行不可达：冒烟八场景 2/8 MISMATCH（⑤b/⑥ 期望 DELIVERED 实推 AWAITING） | v1.2"DELIVERED 改残留行"重写把 AWAITING 行置于其上，首行裁定下触发条件形式矛盾（U∧¬U），与自查段及场景⑥验收冲突 | 流程契约.md 两行换位（DELIVERED 上移至 AWAITING 之上，行文本零改动，commit 824c9cb）＋设计稿 §22 勘误行（用户追认） | 一轮修复循环＋终审独立封闭性复证 | 修复前后 6/8→8/8；BATTERY_ALL_GREEN；冒烟 B 推导状态＝DELIVERED 实弹通过 | 1 |
| 2026-10-14 | vibe-methods 库（scaffold-sp 合并） | 合并后终态验证组[1] 字节断言在 \r 上失败（blob 无误，纯磁盘态） | 系统级 autocrlf=true 把合并新物化文件抹成 CRLF，与库原有 LF 磁盘态混合 | 局部 autocrlf=false＋18 文件剥 CR；.gitattributes（* text=auto eol=lf）永久钉 LF | 定位恢复一轮（分类器否决全树 reset，改逐文件法） | git diff 全空；MERGED_VERIFY_ALL_GREEN；file 实测全树 LF | 1 |
| 2026-10-17 | beacon-agent-hub（scaffold-bmad 首实例，组合范式试验场） | 开工访谈产出决策卡初版后，用户要在 bmad-spec 前深化需求，骑乘层无明确路由：bmad-spec 只蒸馏不引导且软引用仪式技能未装；vibe 开工范式有工具但落点未声明；补装则双轨重叠未裁定——用户中止试验上库讨论 | 骑乘层把需求侧收敛于 vibe 标准层（设计意图），三处未闭合：①座位表无"需求探索"座位（九技能面排除 BMad 需求仪式技能却未声明 vibe 承接座位/触发时机/产物落点）；②bmad-spec 软引用缺装技能无降级路由（"suggest bmad-prd"落空即无路）；③入口状态机 PLANNING 产出被推导表替代后，决策卡与 spec kernel 间深化路径未约定 | 项目侧临时裁定=vibe 访谈深化后喂 spec；库侧未修复，候选方向：a) 座位表补"需求探索"行 b) 裁定补装仪式技能并理顺双轨 c) 补缺装软引用降级路由（完整五字段见项目根 问题登记卡.md） | 首项目试验中断于需求阶段；需求深化方式悬置，停 AWAITING_REQUIREMENTS 待库裁定 | 会话实录 2026-10-16/17 用户原话两段；bmad-spec SKILL.md L76/L28 软引用未装技能；absent_skills 19 项；兼容性契约 I1；设计稿"选九技能＋两模块记录" | 1 |
