# IEEE 300：MATPOWER 7.1 静态网络输入

节点 300；机组记录 69；支路 411；有功负荷代数和 23525.85 MW。保留原顺序、原编号、零值和负值；机组记录不等同全部为火电。来源为MATPOWER发布版本，不称IEEE统一UC格式或未经修改的最初原始系统。

输入采用现有接口ucdi.input 2.0.0：input.json保存标准参数；issues.json保存缺失、来源异常和许可问题；provenance.json保存固定提交、来源SHA和转换证据。字段及读取方法见[共享说明](../../docs/profiles/matpower-static-ucdi/README.md)。

这是静态潮流/OPF输入，未给多时段UC所需的逐时负荷、最小开停机时间、初始历史、备用需求和末端规则；未补24小时、未复制Pg为UC初始功率、未将设备status变为初始开机状态。源成本多项式、固定启停费用和单位均按接口保留；$仅是原格式符号。

RATE_A/B/C=0表示不设该上限，不是零输送能力；TAP=0是普通线路标志。RAMP_AGC单位MW/min，RAMP_10/30是MW，不转换成普通UC爬坡。118和300的RATE_A全为0，工程热限未知。原静态工作点异常见issues与[检查报告](../../reports/matpower_ieee300_static_v1/data_validation.json)，未擅改数据。

本轮逐值核对11175个源数表单元格；每个源数值转换到double均与MATLAB loadcase/MAT回读一致，正式JSON保留源十进制数值。Schema、引用关联和配套issues哈希检查通过；不代表已验证潮流方程、求解可行性或最优性。未运行潮流、OPF、UC或独立验解，不提供参考解。

来源：[固定版本case300.m](https://raw.githubusercontent.com/MATPOWER/matpower/67975794a660ea4cf5c7e59204a336c7c1fcbb30/data/case300.m)。源SHA256：`2f79960409dccb9a47cb9de7c9c1173e6991875465f99b65b042d7c10197e12f`。原文件的注释包含MATPOWER对基础系统参数的补充/转换记录，应随引用保留其版本区别。

数据许可及再分发许可：UNVERIFIED。[MATPOWER LICENSE](https://github.com/MATPOWER/matpower/blob/67975794a660ea4cf5c7e59204a336c7c1fcbb30/LICENSE)明确将case文件排除在软件BSD之外；本包不把BSD声明成数据许可，也不授予未核实的权利。来源原件与MAT仅留本地缓存，不重复纳入正式库。
