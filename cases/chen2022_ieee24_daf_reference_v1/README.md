# Chen2022 IEEE24 日前参考UC输入

| 项目 | 内容 |
|---|---|
| 来源 | Chen、Yang、Liu、Wu，IEEE TPWRS 2022，DOI [10.1109/TPWRS.2021.3128485](https://doi.org/10.1109/TPWRS.2021.3128485)；[作者数据仓库](https://github.com/asxadf/Closed_Loop_NCUC_Dataset) |
| 分类 | `UC_original`的DAF日前参考输入；网络UC输入版，完备度C，非论文CPO训练结果复现 |
| 规模/容量 | 24节点、32常规机组+5新能源资源（2光伏、3风电）、38支路；常规Pmax合计3405 MW、Pmin合计1036 MW |
| 时间/负荷 | 2018—2020年1096自然日，每日4条独立24小时轨迹，共4384条；17节点负荷按作者MAT及代码缩放/分配 |
| 版本 | `chen2022_ieee24_daf_reference_v1`；`chen2022-ieee24-daf-reference/1.0.0`；协议`ucdi.input 2.0.0` |
| 输入/规则 | [input.json](input.json)、[问题与适用边界](issues.json)、[字段和模型规则](../../docs/profiles/chen2022-ieee24-daf-reference/README.md) |
| 来源/问题 | [固定提交、原文件SHA与精简记录](provenance.json)；作者MAT与ACT Excel有64555处差异，本例遵照代码使用MAT；不自动替换 |
| 检查/状态 | [检查摘要](../../reports/chen2022_ieee24_daf_reference_v1/data_validation.json)、[哈希清单](../../reports/chen2022_ieee24_daf_reference_v1/checksums.sha256)；`with_issues`，未求解、未独立验解 |
| 权利 | 上游未见明确再分发许可证，状态`UNVERIFIED`；引用和源URL保留，不对第三方数据新增授权 |

机组有最小出力、普通和启停爬坡、最小开停机时间及两类备用容量。活动生产成本保留作者三个总成本端点构成的两段割线，启停费用另列，不重复添加c0。网络保留作者38条容量和PTDF规则，未认证N-1。

每条轨迹独立调度，不将相邻轨迹连成长时域。首期启停式、最小时间窗口与期末处理遵照作者可见代码；未补造初始已停时长。备用保留作者特殊耦合，不能仅凭需求数组换成常规模型；该参考profile禁止切负荷。全部规则在输入`extensions.operating_rules`与共享说明中明示，未训练H或用DAF冒充CPO最终预测。

本例仅分发一份标准输入、来源/问题说明和检查摘要。不重复上传原MAT/Excel/PDF、原变量JSON、RUM实测轨迹、训练特征、历史结果、脚本备份或运行日志。全部4384条DAF输入轨迹未截断；本地原件与完整转换材料保留。

读取请使用[共享说明](../../docs/profiles/chen2022-ieee24-daf-reference/README.md)。数据检查通过不代表可行、最优或已适配任一求解器。
