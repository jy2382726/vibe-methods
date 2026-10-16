# mock 台账
规则：允许 mock，禁止不登记的 mock。逾期未接真自动升为阻断项。
统一标记词：MOCK-PENDING:（代码内注释必须含此词）
| 登记日 | 位置(文件:行) | 用途 | 真实消费点 | 截止阶段 |
|---|---|---|---|---|
汇总命令：grep -rn "MOCK-PENDING:" . | grep -v mock台账
