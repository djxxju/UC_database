# IEEE 300 静态网络算例（MATPOWER 7.1）

| 项目 | 内容 |
| --- | --- |
| 算例 | `matpower_ieee300_static_v1` |
| 来源 | MATPOWER 7.1发布版；固定提交及原始引用见[来源记录](provenance.json) |
| 分类 | 静态潮流/最优潮流网络输入；UC调度时域未提供 |
| 规模与容量 | 300节点、69条机组记录、411条支路；最大有功出力合计32,678.435 MW |
| 负荷 | 静态有功负荷代数和23,525.85 MW；无逐时负荷及调度时长 |
| 网络与限额 | 原节点、端点、并行支路和变压器行保留；共411条支路未给RATE_A上限（源值0） |
| 数据版本 | 保留源参数与原顺序，按现有接口ucdi.input 2.0.0整理 |
| 输入与规则 | [input.json](input.json) · [共享字段与读取方法](../../docs/profiles/matpower-static-ucdi/README.md) |
| 来源与待核项 | [provenance.json](provenance.json) · [issues.json](issues.json) |
| 检查与状态 | 源值映射、结构和独立审查通过；with_issues；未求解、未验解 |
| 权利 | 数据再分发许可UNVERIFIED，不套用MATPOWER的软件BSD许可 |

**本例注意：**原有8处负有功负荷表示净注入，保留原符号；3条无功工作点和13处电压越限见issues。411条支路RATE_A均为0，工程热限尚未知。

**UC适用边界：**未给完整多时段UC所需的逐时负荷、最小开停时间、初始连续历史和备用需求。静态Pg及设备status保持原含义，没有补成UC初态，也没有补24小时。成本和启停费用按原值保留。

**读取与校验：**参数在input.json的data下，缺参和异常集中查看issues.json。数据检查通过不证明潮流或UC可行；本项目未运行本例潮流、OPF或UC。来源版本、完整SHA及精度记录放在provenance和报告中。

[数据检查](../../reports/matpower_ieee300_static_v1/data_validation.json) · [独立审查](../../reports/matpower_ieee300_static_v1/independent_review.json) · [哈希清单](../../reports/matpower_ieee300_static_v1/checksums.sha256)
