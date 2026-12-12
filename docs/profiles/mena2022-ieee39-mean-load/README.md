# IEEE39 均值负荷研究输入

采用 ucdi.input 2.0.0。Pmin、Pmax、Pstart、Pshut 以 MW 计，UPmin、DOmin 以小时计。支路容量沿用 MATPOWER 的 MVA。节点负荷以 MW 计，时间步长1小时。loads 仅包含39条节点曲线；系统均值与标准差存放于扩展。启停及成本的字段来源见逐例 provenance.json。

普通爬坡和启动成本保留表列原值，单位疑义存入 issues.json。成本分项包含变动运维、在线固定和有原值的爬坡费用。热耗、排放因子、风电装机及其他论文参数见 extensions.literature_parameters。第5页列出的失供惩罚为9000 USD/MWh，风电变动运维费为0 USD/MWh。首时段在线计启动，普通爬坡从第二时段开始。未取得的参数不补零。

算例整理数据再分发许可待核。论文与网络的具体版本及权利状态见逐例来源记录。
