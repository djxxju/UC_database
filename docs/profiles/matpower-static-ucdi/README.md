# MATPOWER静态网络 → ucdi.input 2.0.0

本profile只整理MATPOWER7.1的IEEE39、118、300三个固定来源文件。标准接口使用现有Python包0.6.0的`uc_data_interface.standard_v2`，精简视图`include_audit=False`。input.json仅有已给标准参数；issues.json记录缺失、未导出字段、原工作点异常及许可边界。配套Schema位于`schema/standard-input-2.0.schema.json`和`schema/standard-issues-2.0.schema.json`，Schema通过只证明所检查结构与约束，不证明完整UC或潮流可行性。

## 读取

Python标准库可直接读取：

```python
import json
from decimal import Decimal
from pathlib import Path
case = Path('cases/matpower_ieee39_static_v1')
document = json.loads((case / 'input.json').read_text(encoding='utf-8'), parse_float=Decimal)
data = document['data']
Pmin = [g['Pmin'] for g in data['generators']]
Pmax = [g['Pmax'] for g in data['generators']]
issues = json.loads((case / 'issues.json').read_text(encoding='utf-8'))
print(issues['status'], Pmin, Pmax)
```

使用已交付的接口包0.6.0时，`standard_v2.load_input`读取标准参数，`standard_v2.validate_input`检查已给数据；`standard_v2.build_input('.../input.json')`还会核验配套issues的input_sha256。包的本地交付不作为本次数据仓库新增内容，也不假定该包已经发布PyPI。MATLAB可用已有`load_uc_input`读取，普通`jsondecode(fileread(...))`适用于本批数值的double读取。这里的读取检查不代表COPT、Gurobi、CPLEX或UnitCommitment.jl模型适配。

## 字段、单位和行身份

|原表/列|标准字段|解释|
|---|---|---|
|baseMVA|network.base_mva|系统MVA基准|
|bus(:,BUS_I)|network.buses[].id|原母线号的字符串表示，不连续编号保持|
|bus(:,PD/QD)|loads[].p_mw / q_mvar|静态MW/MVAr负荷，正耗用、负注入；entity_ids指原母线|
|bus的其余列|network.buses[]|类型、并联、区域、电压工作点、角度、kV、区、上下限分别保留|
|gen的行号|generators[].id|gen:0开始的原表行身份，不按母线合并记录|
|gen(:,GEN_BUS)|generators[].bus_id|原母线关联|
|gen(:,PMIN/PMAX/QMIN/QMAX)|Pmin/Pmax/Qmin/Qmax|MW/MVAr出力上下界|
|gen(:,PG/QG)|p_mw/q_mvar|静态工作点；不是调度开始前UC初态|
|gen(:,GEN_STATUS)|status|设备投运标记；不转换为initial.on或must_run|
|gen的能力曲线、基准和参与因子列|generators[]对应字段|原值保留，未自动形成UC模型约束|
|gen(:,RAMP_AGC)|ramp_agc_mw_per_min|MW/min；不重命名为UC每小时RU|
|gen(:,RAMP_10/RAMP_30)|ramp_10_mw/ramp_30_mw|10/30分钟能力，单位MW|
|gen(:,RAMP_Q)|ramp_q_mvar_per_min|MVAr/min|
|branch的行号|network.branches[].id|branch:0开始，保留并行支路和变压器行|
|branch(:,F_BUS/T_BUS)|from_bus_id/to_bus_id|原端点母线|
|branch(:,BR_R/BR_X/BR_B)|r_pu/x_pu/b_pu|系统baseMVA下的标幺量|
|branch(:,RATE_A/B/C)|rating_a/b/c_mva|MVA；0表示不设该上限，不是零容量|
|branch(:,TAP)|tap_ratio_code|0为普通线路标记；不改写成源文件提供了1|
|branch的角度/状态列|shift_degree/status/angle_min_degree/angle_max_degree|角度单位degree，保留源状态|
|gencost的多项式行|costs[].coefficients.c2/c1/c0|按原高次到低次转换为具名系数；每行生产成本独立|
|gencost(:,STARTUP/SHUTDOWN)|独立category=startup/shutdown、model=fixed的cost记录|按源值保留，包括0；不是最小开停时间|

所有原表数值均已逐单元格核对，母线/端点的数值ID仅改为等值字符串。每个源gencost行生成顺序为production、startup、shutdown，element_id指同一gen行；源MODEL=2、NCOST=3转为polynomial和三个系数，三份源均属此形式。成本单位遵循MATPOWER的$/小时及事件单笔金额，$不据此认定具体币种、价格年；UC停机期间的常数项规则待核。case118的118个bus_name是显示名，当前精简接口未导出，issues逐项披露该字段与形状；原始名称仍可在固定来源查到。

## 精度、来源及验证边界

原.m文件从官方固定提交取得，原字节SHA256和Git blob SHA1均核对。MATLAB R2024a通过该版本loadcase加载、另存MAT并回读一致；随后只对这三个已固定SHA的字面量表提取原十进制数，每个数转double后与MATLAB矩阵完全相等，再交既有JSON适配器。因此正式JSON避免二进制浮点展开的长小数，并未舍入、修复或换算原数值。本轮辅助脚本不构成接口已支持任意.m文件。

每例报告区分源值映射检查通过与数据本身问题。未核潮流方程残差、AC/DC可行性、N-1、PTDF、设备工程热限或UC求解；原文件携带的工作点不称本项目参考解。未制造time、initial、UPmin/DOmin、普通RU/RD、Pstart/Pshut、备用和末端条件。无时域的静态负荷不能当成1小时或24小时场景。

IEEE39源工作点有母线31有功越上限、37无功越下限、36电压越上限；IEEE300有8个负有功负荷、3条无功工作点越下限、13个电压越限。IEEE118全部186条、IEEE300全部411条RATE_A为0，均保留并记录。静态数据异常不等同新优化问题不可行。

## 来源、许可和引用

统一来源：MATPOWER7.1，固定提交`67975794a660ea4cf5c7e59204a336c7c1fcbb30`，取得日期2026-11-30。每例provenance给出原文件URL及SHA，源文件注释保留基础参考文献、MATPOWER增加/修改的参数及转换记录；这些上游变化不归为本项目修改。

MATPOWER [LICENSE](https://github.com/MATPOWER/matpower/blob/67975794a660ea4cf5c7e59204a336c7c1fcbb30/LICENSE)明确case数据不受软件BSD许可覆盖。数据许可和再分发许可记UNVERIFIED；本包不宣称IEEE、MATPOWER或基础档案授予了未经核实的开放再分发权利。[UW档案说明](https://labs.ece.uw.edu/pstca/pg_tcaintro.htm)说明研究教育用途，但不据此扩大为明确开放数据授权。每例来源和缺口独立保留，不与既有IEEE24或其他UC条目混用。
