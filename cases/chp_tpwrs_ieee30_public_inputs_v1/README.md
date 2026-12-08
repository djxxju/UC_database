# CHP_TPWRS IEEE30作者公开版UC输入

| 项目 | 内容 |
|---|---|
| 来源 | [作者数据仓库](https://github.com/yangxiaoee/CHP_TPWRS)，固定提交5a7e79048e63b8d236be150b58f36890c798f156；关联肖杨、丁涛等[TPWRS研究](https://doi.org/10.1109/TPWRS.2025.3648362)，不保证为论文精确表格实验同版 |
| 分类 | 作者basic默认DC网络UC输入；完备度B：明确简化范围内参数与规则齐备，非求解或结果复现版 |
| 规模/容量 | 30母线、6台机组、41支路；Pmax合计900MW、Pmin合计360MW |
| 时间/负荷 | 1个完整24期实例，每期1h；30节点全部720个MW值，默认日峰荷588.26MW |
| 版本 | chp_tpwrs_ieee30_public_inputs_v1；chp-tpwrs-ieee30-dc-uc/1.0.0；ucdi.input2.0.0 |
| 输入/规则 | [input.json](input.json)、[问题和使用边界](issues.json)、[字段与模型规则](../../docs/profiles/chp-tpwrs-ieee30-dc-uc/README.md) |
| 来源/恢复 | [固定版本URL、原始SHA及内部文件定位](provenance.json)；不重复上传原包、工作簿或作者程序 |
| 检查/状态 | [数据检查摘要](../../reports/chp_tpwrs_ieee30_public_inputs_v1/data_validation.json)、[哈希清单](../../reports/chp_tpwrs_ieee30_public_inputs_v1/checksums.sha256)；with_issues，未建模、未求解、未独立验解 |
| 权利 | 上游未明确数据再分发许可证，UNVERIFIED；保留引用和出处，不替第三方数据授予开放许可 |

机组出力、双向正常/启停爬坡、最小开停时长和成本沿作者代码。生产费由原二次函数按三等分区间作割线，在线截距由状态门控；启停费用各按同一fixed计，不另叠加空载费。首期不与虚构的前状态链接，末端最小开停义务截断到本窗口，不增加全停初态或周期边界。

原表明确给10%备用比例，但所选活动实现没有备用约束。输入保留这个声明与未启用状态，不把它写成显式零备用，也不新增一套备用需求。系统采用严格功率平衡，不新添切负荷变量。

41条线路均保留双向±75MW有功限额，位置为branches[].source_limit，不能换成MVA额定值。PTDF必须遵照作者参考母线行列设1E8后求逆的算法；不擅改slack处理、添基准或舍入。既有接口可保留source_limit，但未专门消费其MW语义，读取方须按profile处理，不宣称已适配任何求解器或N-1。

本例发布范围是作者basic的完整24期。原8737负荷系数、8736价格行、另一个代码入口、原表/token/公式缓存及作者结果仍在本地完整材料和固定上游包中，可按来源恢复；它们未被截成或冒充一条8737期连续UC。本次不分发这些非所声明实例的审计/实验材料，也不改变当前24期的任何物理数值。
