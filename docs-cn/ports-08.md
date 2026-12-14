# JPS Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Text Prompt Combo (JPS)](#node-71) | `Text Prompt Combo (JPS)` | 2 / 0 | `STRING` |
| [Time Seed (JPS)](#node-72) | `Time Seed (JPS)` | 1 / 0 | `INT` |

<a name="node-71"></a>

### Text Prompt Combo (JPS)

工作流标识 `Text Prompt Combo (JPS)`　·　菜单 `JPS Nodes/Text`

![Text Prompt Combo (JPS) · 接线图](art/node-071.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pos` | `STRING` | 文本 |
| 必填 | `neg` | `STRING` | 文本 |
| 输出 1 | `pos` | `STRING` | 文本 |
| 输出 2 | `neg` | `STRING` | 文本 |

<a name="node-72"></a>

### Time Seed (JPS)

工作流标识 `Time Seed (JPS)`　·　菜单 `JPS Nodes/Text`

![Time Seed (JPS) · 接线图](art/node-072.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `fixed_seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)
