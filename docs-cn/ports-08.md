# ComfyUI\_JPS-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Text Prompt Combo (JPS)](#node-71) | `Text Prompt Combo (JPS)` | 2 / 0 | `STRING` |
| [Time Seed (JPS)](#node-72) | `Time Seed (JPS)` | 1 / 0 | `INT` |

<a name="node-71"></a>

### Text Prompt Combo (JPS)

工作流标识 `Text Prompt Combo (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["Text Prompt Combo (JPS)"]
    A["pos · STRING<br/>neg · STRING"] -->|必填| N
    N -->|输出| Z["pos · STRING<br/>neg · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pos` | `STRING` | 文本 |
| 必填 | `neg` | `STRING` | 文本 |
| 输出 1 | `pos` | `STRING` | 文本 |
| 输出 2 | `neg` | `STRING` | 文本 |

<a name="node-72"></a>

### Time Seed (JPS)

工作流标识 `Time Seed (JPS)`　·　菜单 `JPS Nodes/Text`

```mermaid
flowchart LR
    N["Time Seed (JPS)"]
    A["fixed_seed · INT"] -->|必填| N
    N -->|输出| Z["seed · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `fixed_seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)
