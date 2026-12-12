# Tuncer 与 Kocuk 的 IEEE14 交流机组组合输入

已登记为一个独立研究算例，采用 Tuncer 与 Kocuk 作者附件的类型表和展开规则，底库固定为 PGLib-OPF v21.07。作者实验所用底库的精确版本待核。

| 项目 | 内容 |
|---|---|
| 来源与类别 | Tuncer、Kocuk，IEEE Transactions on Power Systems (2023)，作者公开配套规则的 PGLib IEEE14 典型工况整理版 |
| 网络 | 14节点、20条支路。网络固定使用 PGLib-OPF v21.07 |
| 电源 | 5条记录，其中节点1、2可提供有功，合计399 MW。节点3、6、8为同步调相机，有功上限为0 |
| 负荷 | 24个一小时时段，每个节点同时有有功、无功序列；系统有功范围 156.802 至 253.482 MW |
| 运行规则 | 保存上下爬坡、最小开停时间、在线固定费、启动费和生产成本。日边界按论文24→1循环 |
| 版本与缺口 | 作者附件给定设备类型和曲线，无需重新随机分配。负荷曲线编号按附件。实际历史网络提交、备用数值及再分发权待核 |
| 校验 | 接口回读和两份 Schema 通过，未执行优化求解 |

[标准输入](input.json) · [问题清单](issues.json) · [来源及原件哈希](provenance.json) · [检查记录](../../reports/tuncer_kocuk_ieee14_pglib_typ_v1/data_validation.json) · [论文](https://doi.org/10.1109/TPWRS.2022.3206136)

节点1属于第1类，作者规则给出最小开停时间各2小时，上下爬坡各170 MW/h。负荷是将每个节点的静态有功、无功分别乘以作者逐小时系数得到。负无功保留原符号。保留典型工况，另附的 API、SAD 工况不计入本例。


[逐机组及逐字段完整性](属性完整性.md) · [字段规则](../../docs/profiles/tuncer-kocuk-ieee14-acuc/README.md) · [哈希清单](../../reports/tuncer_kocuk_ieee14_pglib_typ_v1/checksums.sha256)
