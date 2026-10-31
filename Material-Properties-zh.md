[English](Material-Properties) | **中文**

# 材料三围与属性公式

> 开发中：此功能尚未包含在已发布版本里，需要 HPTlib 1.1.0 或更高版本。

用法分两步：
1. 给材料填三个数：**硬度**（hardness）、**密度**（density）、**韧性**（toughness）。
2. 给每种属性类型写一次线性公式，比如在 `head` 上写"每点硬度 +1 攻击"。

执行 `/reload` 时，所有填了三围的材料都会自动算出该属性类型的数值和特性。

算出来的结果就是普通的匠魂数据。部件提示框、手册、JEI、组装和修理都照常工作，游戏运行时也不会额外计算。

计算由 **HPTlib** 完成，所以不装 KubeJS、只用数据包也能接入这套体系，写法见[数据包格式](#数据包格式)。本模组负责提供 KubeJS 写法。

## 材料三围

```js
ArsenalMaterialEvents.data(event => {
  // 新材料：硬度、密度、韧性
  event.create('kubejs:mythril')
    .properties(4, 5, 9)
    .color('#7FD4FF')

  // 已有材料用对象写法；可以加自定义键，在公式里引用
  event.extend('tconstruct:iron')
    .properties({ hardness: 6, density: 7, toughness: 5 })
    .excludeFormula('limb')
})
```

| 方法 | 作用 |
|---|---|
| `.properties(硬度, 密度, 韧性)` | 填写三围 |
| `.properties({ ... })` | 按名字填写；额外的键作为自定义属性 |
| `.excludeFormula(...属性类型)` | 这些属性类型不按公式生成 |
| `.replaceStats()` | 替换模式：丢弃手写属性，只用公式结果（见下方说明） |

没填的属性按 0 计算。

## 属性公式

```js
ArsenalMaterialEvents.data(event => {
  event.statFormula('head')
    .field('melee_attack', { hardness: 1 })
    .field('durability', { base: 100, toughness: 50 }, 'nearest')
    .field('mining_speed', { base: 2, hardness: 0.5, density: -0.2, min: 1 })
    .tiers({ hardness: 1 }, [[0, 'minecraft:wood'], [3, 'minecraft:stone'], [6, 'minecraft:iron'], [9, 'minecraft:diamond']])
    .trait('tconstruct:reinforced', { toughness: 0.25 }, 5)
})
```

三围为 4 / 5 / 9 的材料，按上面的公式算出：

| 字段 | 结果 |
|---|---|
| `melee_attack` | 4 |
| `durability` | 550 |
| `mining_speed` | 3 |
| 挖掘等级 | `minecraft:stone` |
| 特性 | 强化 II |

| 方法 | 作用 |
|---|---|
| `event.statFormula(属性类型)` | 给某个属性类型写公式。不写命名空间时默认 `tconstruct:`。内置属性类型和脚本注册的属性类型都可以用 |
| `.field(字段, 系数)` | 数值字段 = `base` + Σ(系数 × 三围) |
| `.field(字段, 系数, 取整)` | 同上，再按 `none`、`nearest`、`floor`、`ceil` 取整 |
| `.levels(字段, 系数, [[阈值, 值], ...])` | 非数值字段：先算分数，再取不超过分数的最高一档 |
| `.tiers(系数, 档位)` | 等同于 `.levels('mining_tier', ...)`，档位值填挖掘等级 ID |
| `.trait(词条, 系数)` | 特性等级 = 分数向下取整；小于 1 不添加 |
| `.trait(词条, 系数, 上限)` | 同上，并限制最高等级 |

系数对象的键：

| 键 | 作用 |
|---|---|
| `hardness`、`density`、`toughness`、自定义键 | 对应属性的倍率 |
| `base` | 常数项 |
| `min`、`max` | 限制结果范围 |
| `round` | 取整方式，同 `.field` 的第三个参数 |

耐久这类整数字段应写 `'nearest'`。

内置属性类型的字段名：

| 属性类型 | 字段 |
|---|---|
| `head` | `durability`、`melee_attack`、`mining_speed`、`mining_tier` |
| `handle` | `durability`、`melee_damage`、`melee_speed`、`mining_speed` |
| `limb` | `durability`、`accuracy`、`draw_speed`、`velocity` |
| `grip` | `durability`、`accuracy`、`melee_damage` |
| `plating_*` | `durability`、`armor`、`toughness`、`knockback_resistance` |

脚本注册的属性类型，字段名就是[材料属性类型](Stat-Types-zh)里 `.field(name, ...)` 中的名字。

## 部件公式

属性公式是按属性类型生效的：镐头和宽斧头都用 `head` 的公式，算出来一样。部件公式在此基础上，为某一个具体的部件，按它所用材料的三围额外加成。匠魂原版的部件也可以写。

```js
ArsenalMaterialEvents.data(event => {
  event.partFormula('tconstruct:pick_head')
    .stat('attack_damage', { hardness: 0.5 })
    .stat('mining_speed', 'percent', { density: -0.02, min: -0.5 })
    .trait('tconstruct:lustrous', { hardness: 0.2 }, 2)
})
```

| 方法 | 作用 |
|---|---|
| `event.partFormula(部件物品)` | 给某个部件物品写公式 |
| `.stat(工具属性, 系数)` | 把算出的值加到工具属性上 |
| `.stat(工具属性, 运算方式, 系数)` | 运算方式为 `base`、`add`、`percent` 或 `multiply`，含义与[材料属性类型](Stat-Types-zh)的字段一致 |
| `.trait(词条, 系数)` / `.trait(词条, 系数, 上限)` | 给工具添加特性；等级为分数向下取整，小于 1 时不添加 |

- **部件倍率**：算出的值会乘上工具定义中该部件的倍率，和材料属性的处理方式相同。
- **生效条件**：
  - 部件所用的材料没有三围时，不加成；
  - 只对按部件定义的工具生效。
- **显示**：组装好的工具和工匠站预览里能看到加成。部件物品的提示框里（按部件倍率 1 显示）：加成的词条和材料词条列在一起，同一个词条合并为两者等级之和；属性加成在按住 Shift 时显示，与已有属性相同的直接显示合并后的数值，开启高级提示框（F3+H）时显示原值并在括号里显示加成。三围本身不在游戏里显示。
- **已有工具**：已经做好的工具，要在重新加载时才会重算，比如重新进入世界或区块重新加载。

## 规则

- **生成范围**：凡是填了三围的材料，对每个写了公式的属性类型都会生成数据（被 `exclude` 排除的除外）。也就是说，填了三围的材料能做所有"属性类型有公式"的部件。
- **手写优先**：材料的属性里已经手写的字段保持不变，公式只补没写的字段。例如材料已写 `melee_attack`，公式就不会改它。
- **替换模式**：用了 `.replaceStats()` 的材料反过来：凡是有公式且没被排除的属性类型，丢弃该材料的手写属性（包括其他数据包写的），只用公式的结果。特性和部件加成不受影响，仍在原有基础上叠加。
- **特性合并**：公式算出的特性会加在该材料原有的特性上，默认特性不会丢。已有同一个词条时，两者等级相加（部件公式的特性也是相加）。
- **整份手写**：想给某个材料完全手写某个属性类型，就写全该类型的所有字段，再用 `.excludeFormula(...)` 排除它。
- **属性类型本身不能用数据包定义**：客户端读取材料数值时需要它，所以必须在启动时注册。请使用内置属性类型，或在[材料属性类型](Stat-Types-zh)里注册。

## 数据包格式

上面的 KubeJS 方法只是生成下面这些文件，所以用数据包写，结果完全相同。

**材料三围**写在匠魂的材料属性文件里，路径为 `data/<命名空间>/tinkering/materials/stats/<路径>.json`，与 `stats` 并列的 `properties` 字段。只写 `properties` 不写 `stats` 也可以；多个数据包会按优先级逐键合并，给已有材料加三围不会覆盖它原有的属性：

```json
{
  "properties": {
    "hardness": 4,
    "density": 5,
    "toughness": 9,
    "exclude": ["tconstruct:limb"]
  },
  "stats": {
    "tconstruct:head": { "melee_attack": 10 }
  }
}
```

`properties` 里写 `"replace": true` 即替换模式，对应 KubeJS 的 `.replaceStats()`。

**属性公式**按属性类型 ID 命名，路径为 `data/<命名空间>/tinkering/stat_formulas/<路径>.json`，例如 `data/tconstruct/tinkering/stat_formulas/head.json`：

```json
{
  "fields": {
    "melee_attack": { "hardness": 1 },
    "durability": { "base": 100, "toughness": 50, "round": "nearest" },
    "mining_tier": {
      "score": { "hardness": 1 },
      "levels": [[0, "minecraft:wood"], [6, "minecraft:iron"], [9, "minecraft:diamond"]]
    }
  },
  "traits": [
    { "modifier": "tconstruct:reinforced", "level": { "toughness": 0.25 }, "max": 5 }
  ]
}
```

**部件公式**按部件物品 ID 命名，路径为 `data/<命名空间>/tinkering/part_formulas/<路径>.json`，例如 `data/tconstruct/tinkering/part_formulas/pick_head.json`：

```json
{
  "stats": [
    { "stat": "tconstruct:attack_damage", "op": "add", "value": { "hardness": 0.5 } },
    { "stat": "tconstruct:mining_speed", "op": "percent", "value": { "density": -0.02, "min": -0.5 } }
  ],
  "traits": [
    { "modifier": "tconstruct:lustrous", "level": { "hardness": 0.2 }, "max": 2 }
  ]
}
```

同一路径的文件，高优先级数据包会整份覆盖低优先级的。
