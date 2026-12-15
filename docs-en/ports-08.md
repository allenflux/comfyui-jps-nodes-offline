# JPS Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Text Prompt Combo (JPS)](#node-71) | `Text Prompt Combo (JPS)` | 2 / 0 | `STRING` |
| [Time Seed (JPS)](#node-72) | `Time Seed (JPS)` | 1 / 0 | `INT` |

<a name="node-71"></a>

### Text Prompt Combo (JPS)

Workflow ID `Text Prompt Combo (JPS)` · Menu `JPS Nodes/Text`

![Text Prompt Combo (JPS) · wiring diagram](../docs-cn/art/node-071.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pos` | `STRING` | Text |
| Required | `neg` | `STRING` | Text |
| Output 1 | `pos` | `STRING` | Text |
| Output 2 | `neg` | `STRING` | Text |

<a name="node-72"></a>

### Time Seed (JPS)

Workflow ID `Time Seed (JPS)` · Menu `JPS Nodes/Text`

![Time Seed (JPS) · wiring diagram](../docs-cn/art/node-072.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `fixed_seed` | `INT` | Integer |
| Output 1 | `seed` | `INT` | Integer |

[Node index](nodes.md) · [Previous](ports-07.md)
