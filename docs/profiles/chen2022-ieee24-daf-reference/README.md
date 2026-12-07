# Chen2022 IEEE24 DAF参考输入 1.0.0

标准输入使用共享[ucdi.input 2.0.0 Schema](../../../schema/standard-input-2.0.schema.json)与[问题文件Schema](../../../schema/standard-issues-2.0.schema.json)。本profile只对应作者`NCUC_Model/UC_original.m`的日前DAF参考输入；没有运行CPO预测训练或求解。再分发权利单独记为UNVERIFIED，详见逐例来源记录，不以公开下载或软件许可推定数据授权。

## 字段、单位和时间轴

| 字段 | 含义 |
|---|---|
| `time.period_count=24`、`step_minutes=60` | 每sample独立24期、每期1h；不是105216h连续问题 |
| `time.samples` | 4384条原顺序轨迹：自然日d对应4d-3至4d，偏移分钟0/15/30/45；日期为风光源标签，负荷按同行索引对齐，时区未明 |
| `generators[0:32]` | 原ID1—32常规机组；Pmin/Pmax、UPmin/DOmin、RU/RD、Pstart/Pshut及备用容量 |
| `generators[32:37]` | 2光伏、3风电；`Pmax`为可弃用的DAF可用功率，MW，轴`sample,period` |
| `loads[0].p_mw` | MW；轴`sample,period,bus`，形状4384×24×17；`entity_ids`锁定节点顺序 |
| `reserves[].requirement_mw` | MW；轴`sample,period`，总上备用及最小旋转备用分别存储，需连同源耦合公式解释 |
| `costs` | 32条两段PWL生产成本、32启动及32停机费用；货币USD，源零值保留 |
| `network` | 24节点、38条各自保留ID的物理支路、作者容量与电气参数；PTDF按源程序舍入4位，参考节点13 |
| `extensions.source_mapping` / `operating_rules` | 源列/缩放和初末/备用/切负荷规则；这些是模型解释所需输入 |

原代码负荷先×0.22，再按17节点权重分配；光伏取SPG第15、16列，风电取WPG第4、9、10列（MATLAB 1起编号），均×0.39。活动PWL端点是Pmin、中点、Pmax及原二次函数在该点的总成本，已含c0；原二次系数不再重复分发和计费，可从固定源恢复。

## 读取大数组

采用现有接口的`kind=ndarray, dtype=f8`编码：小端float64、C顺序、Base64；形状与轴明示，不舍入。标准库即可读出一条完整负荷样本：

```python
import base64, json, struct
from pathlib import Path
from decimal import Decimal

path = Path('cases/chen2022_ieee24_daf_reference_v1/input.json')
doc = json.loads(path.read_text(encoding='utf-8'), parse_float=Decimal)
node = doc['data']['loads'][0]['p_mw']
assert node['shape'] == [4384, 24, 17] and node['dtype'] == 'f8'
raw = base64.b64decode(node['data'], validate=True)
sample_index = 0  # Python从0起；源sample ID从1起
load_values = struct.unpack_from('<408d', raw, sample_index * 408 * 8)
# 每24小时样本按period再bus排列；node顺序见entity_ids
print(doc['data']['time']['samples'][sample_index], sum(load_values))
```

已持有项目接口包时可用`standard_v2.load_input/build_input/validate_input`及`standard.numeric_array.decode_array`。数据仓库不重复发布接口程序，也不假定它已发布到PyPI。现有发电机bulk校验未传axes，会出现5条轴告警；声明轴及全部值已由独立核查补验，见逐例报告。

## 保留源模型边界

`SU1-SD1=I1`隐含I0=0，但不据此补初始已停时间或P0。普通爬坡从第2期开始；最小开停滚动窗从对应最小时间开始，未新增期末延拓或跨sample条件。`L_s>=0`且`L_s<=0`禁止切负荷。

令`R_h`为旋转备用、`R_c`为源式中的另一备用变量。原式为`R_c=R_h+(1-I)*nonspin_cap`，总约束再含`sum(R_h)+sum(R_c)`；保留该原式，不替换为独立冷热备用之和。总需求为`0.10*sum(load)+0.05*sum(DAF)`，旋转最少20%；成本另含`0.0001*sum(R_h)+0.0001*sum(R_c)`。其余容量和耦合见输入`operating_rules`，不能忽略扩展规则而宣称恢复全部作者模型。

不使用本profile以外的RUM/训练特征/历史结果/预生成矩阵。它们可在上游取得，但不改变本例为DAF参考输入及`solve_status=not_run`的身份。
