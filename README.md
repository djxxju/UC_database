# UC 标准化算例库

## 仓库结构与后续增加算例

```text
UC_database/
├─ cases/<case_id>/             每个算例的正式输入、来源、缺口和说明
├─ reports/<case_id>/           数据检查及逐算例哈希清单
├─ results/<case_id>/           有真实求解时的参考总表与验解摘要
├─ docs/profiles/<profile>/     共享字段、单位和模型规则
├─ schema/                     各profile格式规范
├─ scripts/                    按profile支持的共享程序
├─ templates/case/             新算例说明模板
├─ catalog.json                全库索引，每例独立profile/类别/状态
└─ README.md                   人工浏览入口
```

[新增算例入库规则](docs/contributing.md) · [说明模板](templates/case/README.md)

## 算例索引

共 15 个算例条目：12 个 UC 相关输入或模型版本，以及 3 个经典静态网络输入。RPG IEEE24 两版、RTS24与Chen2022 DAF参考输入登记为同一24节点基础电网的不同文献版本。OR-LIB 有 3 个单节点算例。邓俊2015（继承Kazarlis基础参数）统一作为一个文献家族，仅保留10/100/1000三个代表规模。按节点数、机组记录数和数据完备度排序。点击算例名称可查看来源、容量、负荷、网络、约束和校验状态。[分类规则](docs/classification.md) · [机器可读索引](catalog.json)

### 单节点

| 算例 | 机组记录 | 完备度 | 校验与结果 | 输入 |
| --- | ---: | --- | --- | --- |
| [OR-LIB 10 台](cases/ucjl_orlib_10_0_1_w_native_v1/README.md) | 10 | B | Gurobi、COPT 与独立验解完成，含 0.243366 MWh 削负荷 | [JSON](cases/ucjl_orlib_10_0_1_w_native_v1/input.json) |
| [OR-LIB 20 台](cases/orlib_20_0_1_w/README.md) | 20 | B | COPT 限时得到候选，独立验解通过 | [JSON](cases/orlib_20_0_1_w/input.json) |
| [OR-LIB 50 台](cases/orlib_50_0_1_w/README.md) | 50 | B | COPT 达到 0.01% gap 门槛，独立验解通过 | [JSON](cases/orlib_50_0_1_w/input.json) |

### 24 节点

| 算例 | 机组记录 | 完备度 | 校验与结果 | 输入 |
| --- | ---: | --- | --- | --- |
| [RPG Lab IEEE24 原模型](cases/rpglab_ieee24_native_v1/README.md) | 15 | C | 1,800 个独立 24 小时样本，已求解并独立验解 | [机组](cases/rpglab_ieee24_native_v1/generators.json) · [负荷](cases/rpglab_ieee24_native_v1/demand_wide.csv.gz) |
| [openTEPES RTS24](cases/opentepes_rts24_full_inputs_v1/README.md) | 33 | C | 8,736 原始小时输入校验完成，模型与求解未运行 | [原件恢复](cases/opentepes_rts24_full_inputs_v1/README.md#恢复原件)算例太大，先暂停 |
| [RPG Lab IEEE24 旧 33 记录版](cases/rpglab_ieee24_legacy33_inputs_v1/README.md) | 33 | D | 1,500 行负荷已逐值核对，旧时段映射待核，未求解 | [机组](cases/rpglab_ieee24_legacy33_inputs_v1/generators.csv) · [负荷](cases/rpglab_ieee24_legacy33_inputs_v1/demand.csv.gz) |
| [Chen2022 IEEE24 日前参考输入](cases/chen2022_ieee24_daf_reference_v1/README.md) | 37（32常规+5新能源） | C | 4,384条独立24小时轨迹，源值/接口检查通过，未求解 | [JSON](cases/chen2022_ieee24_daf_reference_v1/input.json) · [问题](cases/chen2022_ieee24_daf_reference_v1/issues.json) |

### 30 节点

| 算例 | 机组记录 | 完备度 | 校验与结果 | 输入 |
| --- | ---: | --- | --- | --- |
| [CHP_TPWRS IEEE30作者公开版](cases/chp_tpwrs_ieee30_public_inputs_v1/README.md) | 6 | B | 作者basic24期，源值/接口检查通过，未求解；MW线限按profile读取 | [JSON](cases/chp_tpwrs_ieee30_public_inputs_v1/input.json) · [问题](cases/chp_tpwrs_ieee30_public_inputs_v1/issues.json) |

### 39 节点文献机组组合输入

| 算例 | 机组记录 | 完备度 | 校验与结果 | 输入 |
|---|---|---|---|---|
| [Mena2022 均值负荷](cases/mena2022_ieee39_mean_load_v1/README.md) | 10 常规＋1 风电场 | C | 基本属性已整理，未求解 | [JSON](cases/mena2022_ieee39_mean_load_v1/input.json) |

### 39／118／300 节点（静态网络输入）

这三例来自 MATPOWER 7.1，采用现有接口 `ucdi.input 2.0.0`。保留原网络、机组记录、静态负荷和成本；未提供完整多时段 UC 所需的时域、逐时负荷、最小开停机时间和初始连续历史，未补造参数或运行求解。[共享字段与读取说明](docs/profiles/matpower-static-ucdi/README.md)

| 算例 | 节点 | 机组记录 | 支路 | 校验与状态 | 输入与问题 |
| --- | ---: | ---: | ---: | --- | --- |
| [IEEE 39](cases/matpower_ieee39_static_v1/README.md) | 39 | 10 | 46 | 源值映射及独审通过；原工作点越限保留，`with_issues` | [JSON](cases/matpower_ieee39_static_v1/input.json) · [问题](cases/matpower_ieee39_static_v1/issues.json) |
| [IEEE 118](cases/matpower_ieee118_static_v1/README.md) | 118 | 54 | 186 | 源值映射及独审通过；线路热限未给，`with_issues` | [JSON](cases/matpower_ieee118_static_v1/input.json) · [问题](cases/matpower_ieee118_static_v1/issues.json) |
| [IEEE 300](cases/matpower_ieee300_static_v1/README.md) | 300 | 69 | 411 | 源值映射及独审通过；原工作点越限、负负荷及未给热限保留，`with_issues` | [JSON](cases/matpower_ieee300_static_v1/input.json) · [问题](cases/matpower_ieee300_static_v1/issues.json) |

三例共 18,024 个源数表单元格逐值核对；独立审查通过，未验证潮流或 UC 求解可行性。IEEE 118／300 的 RATE_A 为 0，按原格式表示不设该上限，不是零输送容量。来源与哈希见每例 provenance.json，原工作点、UC 缺参及未导出显示名见 issues.json。数据再分发许可仍为 `UNVERIFIED`，不将 MATPOWER 软件 BSD 许可套用于算例数据。

### 节点信息未提供

| 算例 | 机组记录 | 完备度 | 校验与结果 | 输入 |
| --- | ---: | --- | --- | --- |
| [邓俊2015 含爬坡10台](cases/deng2015_uc10_ramp_inputs_v1/README.md) | 10 | C | 文献补充及规模展开，24小时输入已校验，未求解 | [JSON](cases/deng2015_uc10_ramp_inputs_v1/input.json) |
| [邓俊2015 含爬坡100台](cases/deng2015_uc100_ramp_inputs_v1/README.md) | 100 | C | 文献补充及规模展开，24小时输入已校验，未求解 | [JSON](cases/deng2015_uc100_ramp_inputs_v1/input.json) |
| [邓俊2015 含爬坡1000台（项目派生）](cases/deng2015_uc1000_ramp_inputs_v1/README.md) | 1000 | C | 10台块复制100次，24小时输入已校验，未求解 | [JSON](cases/deng2015_uc1000_ramp_inputs_v1/input.json) |

按导师建议，仅保留10、100、1000机组；1000为用户授权的复制派生，单机参数不缩放。纯复制中间规模不重复堆积，不增加基础物理系统计数。邓俊三个代表规模共享[字段与规则](docs/profiles/deng2015-4bin-ramp-inputs/README.md)。第三方数据再分发许可仍为`UNVERIFIED`，见[来源与权利](docs/profiles/deng2015-4bin-ramp-inputs/THIRD_PARTY_NOTICES.md)。

## 下载原始输入或按需生成 MATLAB 文件

OR-LIB 各行的 **JSON** 链接打开正式输入，可在 GitHub 文件页下载。需要 MATLAB 文件时，运行 [转换工具](docs/matlab-export.md)，选中已下载的 JSON，再选择另存位置。工具从同一份输入生成本地 `.mat`，仓库只维护正式输入。当前转换入口支持上表三份 OR-LIB 单节点 24 小时 JSON。

IEEE 39／118／300 可通过上表 JSON 链接下载标准输入，并同时查看配套问题文件；其协议及 Python／MATLAB 读取方法见[静态网络接口说明](docs/profiles/matpower-static-ucdi/README.md)。上述 OR-LIB 转换工具的支持范围不据此扩展到这三例。

## RPG Lab IEEE24 原模型算例 v1

[输入与使用说明](cases/rpglab_ieee24_native_v1/README.md) · [目录索引](catalog.json) · [参考结果](results/rpglab_ieee24_native_v1/reference_results.csv) · [校验摘要](results/rpglab_ieee24_native_v1/verification.json)

24节点、15条机组记录、38条物理线路、1800个独立24小时样本。三份核心输入数值与固定来源一致；保留作者B-θ模型、备用、爬坡和循环边界。65项数据检查通过，1800样本均达到所设相对gap0.01%并通过独立候选验算。不是N-1、作者PTDF或AI标签复现。缺口见issues；费用币种/价格年尚未确认。

本次仅提供标准化数据、必要规则/来源/缺口、校验摘要、参考结果总表及共享工具。原件缓存、逐次LP/日志、完整变量与工作材料不随本次发布重复上传。

命名规则：case_id采用`来源_系统_模型或变体_v主版本`，本例为`rpglab_ieee24_native_v1`。每例放cases/<case_id>/，参考结果放results/<case_id>/；共享工具和规则全库各一份。样本ID与源TXT行号一致。正式文件名固定，不拼接临时日期或批次号；运行时间和批次留在来源/验解记录。

### 读取与复算

读取JSON/CSV.gz只需Python标准库。需要恢复原件、重新数据校验或建模时，在仓库目录执行（恢复需联网，求解需另行安装有效COPT）：

```text
python -m pip install -r requirements-ieee24.txt
python scripts/build_ieee24.py --fetch-source --output-root reproduce_ieee24
python scripts/validate_ieee24.py --root reproduce_ieee24
python scripts/solve_ieee24.py --case-dir reproduce_ieee24/cases/rpglab_ieee24_native_v1 --sample-id 1 --time-limit 300 --relative-gap 0.0001 --threads 1
```

恢复工具按记录的固定版本URL和哈希取得五份源文件。重建写到独立reproduce_ieee24目录，不覆盖本次正式输入/结果；重新运行产生新记录，不改写已公布的参考结论。第三条命令只做数据检查，第四条才启动求解。

本例原数据许可为CC BY 4.0（上游README），论文引用与原件SHA-256在provenance中。按原许可署名，来源未明处继续披露；不授予原作者未授予的权利。

## openTEPES RTS24 数据概览

24节点、33条机组记录、38条物理支路，完整8,736个原始小时。数据含节点负荷、线路拓扑、电气参数、出力与库存资料，固定源码采用DC B-θ潮流规则。机组类型、容量、并联线路和爬坡/备用/冷热启动缺口见[RTS24基础信息与约束要素](cases/opentepes_rts24_full_inputs_v1/README.md#基础信息2026-11-21更新)。当前为全量输入校验版，模型执行和求解状态为not_run。
