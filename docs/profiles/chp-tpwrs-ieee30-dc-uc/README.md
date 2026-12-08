# CHP_TPWRS IEEE30作者DC-UC输入 1.0.0

使用共享[标准输入Schema](../../../schema/standard-input-2.0.schema.json)和[问题Schema](../../../schema/standard-issues-2.0.schema.json)。本profile锁定作者仓库basic默认24期，数据和必要规则均在input；论文精确实验同版与再分发权另记，不用公开下载推定许可。

## 字段和单位

| 字段 | 含义 |
|---|---|
| time | period_count24、step_minutes60、horizon_hours24；源索引0至23，不添加日期/时区 |
| generators | 6台常规机组；Pmin/Pmax为MW，UPmin/DOmin为h；RU/RD为MW/step、step_limit，Pstart/Pshut为启停时段MW限值 |
| loads | 30个母线，每个p_mw数组完整24值；包含原值零负荷母线，未删除节点 |
| costs | 6条三段PWL生产费、6启动费、6停机费；points为总费用，$符号；生产按1h期、启停按次计 |
| network | 全部30节点、41支路及作者swing1；r/x/b的pu原值来自已核参考谱系，不移植参考tap/电压 |
| branches[].source_limit | lower=-75、upper=75、unit=MW、quantity=active_power_flow；是有功潮流界，不是rating_a_mva |
| extensions.operating_rules | 作者供需、爬坡、首末、费用、备用未启用和PTDF算法；读取不可忽略 |
| extensions.source_mapping | 保留源tg/load/bra的原行号定位，不嵌入重复原表数值 |

按Decimal读取可保留标准JSON给定的十进制精度。已有项目接口时使用standard_v2.load_input/build_input/validate_input；数据仓库不重复发布接口，不假定它已在PyPI发布。Schema/接口读回成功不证明消费者已处理source_limit，或已得到可行/最优解。

## 活动输入及边界

作者data.py含端点取loadc索引0至24，但负荷代码只消费前24条，即原loadc!A2:A25；本实例完整保留这些24期，节点值依作者rt*c1。总装机900MW与峰荷588.26MW分别登记。另一个代码入口和未选源曲线不是本profile新增样本，不自动切日或连成跨日问题。

机组变量在首期自由受Pmin/Pmax约束；逻辑和爬坡只连接相邻t和t+1，没有固定t=-1状态、出力或已持续时长。u[0]/d[0]也不强制与一个虚构前状态相连。最小开停完整窗按ton/toff，末端不足窗按剩余期数约束；不增期末固定状态、下日义务或循环边界。

供需为严格相等，没有新增切负荷变量。原reserve=0.1是声明的10%比例，但代码未启用约束；不私定其计算基数、备用产品或把它当作零需求。普通r与启停rs分别用于作者双向爬坡式，不能拿rs替代全部普通爬坡。

## 成本与网络

作者原曲线为aP²+bP+c；piece=3产生Pmin至Pmax三个等宽区间，取四个端点总费用。每段直线写成kP+h*x，费用采用最大仿射函数的非负上图；在线截距由x门控，停机生产费为0。不再叠加c为空载费。fixed分别乘u和d，生产按1h期计、事件费按次计。价格原轴$/MW和$符号照录，不推定ISO货币码或年份。

作者PTDF计算步骤为：按每条x构造节点B（非对角-1/x、端点对角累加1/x），构造diag(1/x)和from+1/to-1关联矩阵；把swing1整行和整列设为1E8，再对修改后的B求逆；PTDF=diag(1/x)×关联矩阵×该逆矩阵。不能不说明地改成另一参考节点消元/伪逆方法或增加数值舍入。本发布未计算/求解该矩阵，仅保存来源数据和算法规则。作者代码未读取baseMVA，参考谱系100MVA不作为作者明示输入填入。

潮流由PTDF乘节点发电减负荷，单位MW，再施加41条source_limit。r/b虽保留，不是当前DC求解另加的AC参数或无功约束。没有认证N-1或求解器适配；完整语义和实际执行状态见逐例检查报告。
