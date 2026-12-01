# 邓俊2015 含爬坡1000台24小时派生算例

| 项目 | 内容 |
| --- | --- |
| 算例 | `deng2015_uc1000_ramp_inputs_v1` |
| 文献与身份 | 基于邓俊2015补充的10机组输入；本项目按用户要求复制扩展，非作者原始1000机组文件 |
| 分类 | 系统级火电UC输入；节点信息未提供；沿用原家族完备度C及其待核边界 |
| 规模与容量 | 1000台；最大出力合计166,200 MW，最小出力合计44,000 MW |
| 负荷 | 24小时，1小时步长；峰值150,000 MW；电量2,710,000 MWh |
| 数据版本 | 10机组块完整复制100次；单机参数不缩放，负荷和备用各乘100 |
| 输入与规则 | [input.json](input.json) · [共享字段与模型规则](../../docs/profiles/deng2015-4bin-ramp-inputs/README.md) |
| 来源与待核项 | [provenance.json](provenance.json) · [issues.json](issues.json) |
| 检查与状态 | 逐项复制及输入限定检查通过；容量最小余量1,200 MW；未求解、未验解 |
| 权利 | 数据再分发许可UNVERIFIED |

保留出力上下限、初始状态与出力、在线爬坡、启停出力上限、最小开停时间、二次费用、冷热启动和10%备用。id为1至1000，source_unit_id保留基础机号1至10，copy_index标识100份机组块。完整24小时输入保留，没有网络或线路输入。

本家族只保留10、100、1000三个代表规模，避免堆积纯复制的中间倍数。1000属于项目派生，不增加新物理系统或机组类型；容量必要条件通过不证明完整UC可行，未将10台结果按倍数充作参考解。末端要求和许可仍待核实。

[数据检查](../../reports/deng2015_uc1000_ramp_inputs_v1/data_validation.json) · [独立审查](../../reports/deng2015_uc1000_ramp_inputs_v1/independent_review.json) · [哈希清单](../../reports/deng2015_uc1000_ramp_inputs_v1/checksums.sha256) · [基础字段出处](../../docs/profiles/deng2015-4bin-ramp-inputs/source_mapping.json)
