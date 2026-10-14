# 跨项目问题总账
条目由各项目"问题登记卡"在库复核时誊入；晋升判据（复发≥2 或单次代价超阈值）在此计数。

| 日期 | 项目 | 现象 | 根因 | 修复 | 代价 | 证据 | 复发# |
|---|---|---|---|---|---|---|---|
| 2026-10-14 | vibe-methods 库（scaffold-sp 实施计划） | 设计稿 v1.2 推导表 DELIVERED 行不可达：冒烟八场景 2/8 MISMATCH（⑤b/⑥ 期望 DELIVERED 实推 AWAITING） | v1.2"DELIVERED 改残留行"重写把 AWAITING 行置于其上，首行裁定下触发条件形式矛盾（U∧¬U），与自查段及场景⑥验收冲突 | 流程契约.md 两行换位（DELIVERED 上移至 AWAITING 之上，行文本零改动，commit 824c9cb）＋设计稿 §22 勘误行（用户追认） | 一轮修复循环＋终审独立封闭性复证 | 修复前后 6/8→8/8；BATTERY_ALL_GREEN；冒烟 B 推导状态＝DELIVERED 实弹通过 | 1 |
| 2026-10-14 | vibe-methods 库（scaffold-sp 合并） | 合并后终态验证组[1] 字节断言在 \r 上失败（blob 无误，纯磁盘态） | 系统级 autocrlf=true 把合并新物化文件抹成 CRLF，与库原有 LF 磁盘态混合 | 局部 autocrlf=false＋18 文件剥 CR；.gitattributes（* text=auto eol=lf）永久钉 LF | 定位恢复一轮（分类器否决全树 reset，改逐文件法） | git diff 全空；MERGED_VERIFY_ALL_GREEN；file 实测全树 LF | 1 |
