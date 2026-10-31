[English](Events-and-Utilities) | **中文**

# 事件与工具速查

本页列出本模组提供给 KubeJS 的全部事件和全局工具类，只写签名和要点；详细用法见每行链接的页面。

## 全局名字

| 名字 | 类型 | 可用脚本 |
|---|---|---|
| `ArsenalMaterialEvents` | 事件组 | 按事件区分，见下表 |
| `ArsenalModifierEvents` | 事件组 | server |
| `ArsenalToolEvents` | 事件组 | 按事件区分，见下表 |
| `ArsenalTool` | 工具类：查询词条、读写工具数据 | 任意 |
| `ArsenalRecipes` | 工具类：金属批量配方 | server（配方事件内） |
| `ArsenalFluids` | 常量：流体用量 | 任意 |

## 事件总表

“按 ID 监听”表示第一个参数写词条 ID，只有带该词条的工具、护甲或弹射物才会触发。

| 事件 | 脚本 | 按 ID 监听 | 何时触发 | 修改后生效 | 详见 |
|---|---|---|---|---|---|
| `ArsenalMaterialEvents.statTypes` | startup | 否 | 启动时 | 重启游戏 | [材料属性类型](Stat-Types-zh) |
| `ArsenalMaterialEvents.data` | server | 否 | 加载数据时 | `/reload` | [材料](Materials-zh)、[材料属性类型](Stat-Types-zh)、[材料三围与公式](Material-Properties-zh) |
| `ArsenalMaterialEvents.tags` | server | 否 | 加载数据时 | `/reload` | [材料 · 材料标签](Materials-zh) |
| `ArsenalMaterialEvents.assets` | client | 否 | 生成客户端资源时 | `F3+T` | [材料 · 材料变体](Materials-zh) |
| `ArsenalToolEvents.armorSets` | startup | 否 | 启动时 | 重启游戏 | [弓弩与护甲 · 护甲套](Ranged-and-Armor-zh) |
| `ArsenalToolEvents.data` | server | 否 | 加载数据时 | `/reload` | [工具](Tools-zh)、[弓弩与护甲](Ranged-and-Armor-zh) |
| `ArsenalToolEvents.stats` | server | 否 | 任意匠魂工具重算属性时 | `/kubejs reload server_scripts` | [词条 · 全局工具属性](Modifiers-zh) |
| `ArsenalModifierEvents.data` | server | 否 | 加载数据时 | `/reload` | [词条](Modifiers-zh) |
| `ArsenalModifierEvents.meleeDamage` | server | 是 | 计算近战伤害时 | `/kubejs reload server_scripts` | [词条 · 词条事件](Modifiers-zh) |
| `ArsenalModifierEvents.afterMeleeHit` | server | 是 | 近战命中后 | 同上 | 同上 |
| `ArsenalModifierEvents.projectileHit` | server | 是 | 弹射物命中实体时 | 同上 | 同上 |
| `ArsenalModifierEvents.blockBreak` | server | 是 | 挖掉方块后 | 同上 | 同上 |
| `ArsenalModifierEvents.hurt` | server | 是 | 穿戴者受伤、护甲减伤前 | 同上 | 同上 |
| `ArsenalModifierEvents.damage` | server | 是 | 穿戴者受伤、护甲减伤后 | 同上 | 同上 |
| `ArsenalModifierEvents.toolStats` | server | 是 | 工具重算属性时 | 同上（已有工具需重算） | 同上 |
| `ArsenalModifierEvents.attributes` | server | 是 | 工具重算属性时 | 同上（已有工具需重算） | 同上 |

- 只改了事件里的逻辑时，用 `/kubejs reload server_scripts`，不要用 `/reload`（会让 JEI 全量重建）。
- `toolStats`、`attributes`、`ArsenalToolEvents.stats` 的结果会存进工具。已有工具要在重算后才更新：加词条、修理，或调用 `ArsenalTool.rebuild(item)`。

## 数据事件的入口

这些事件只负责“创建定义”，后面的链式方法见各自页面。

| 事件 | 入口方法 |
|---|---|
| `ArsenalMaterialEvents.statTypes` | `event.create(id)` |
| `ArsenalMaterialEvents.data` | `event.create(id)` 新建材料；`event.extend(id)` 给已有材料追加属性；`event.statFormula(属性类型)` 写属性公式；`event.partFormula(部件物品)` 写部件公式 |
| `ArsenalMaterialEvents.tags` | `event.create(id)`，再 `.add(material)` / `.addAll(...)` / `.addOptional(material)` / `.replace(true)` |
| `ArsenalMaterialEvents.assets` | `event.create(id)` |
| `ArsenalToolEvents.armorSets` | `event.create(id)` |
| `ArsenalToolEvents.data` | `event.create(id)` |
| `ArsenalModifierEvents.data` | `event.create(id)` |

## 词条事件字段

所有词条事件都有 `modifier`（词条 ID）、`level`、`effectiveLevel`。除 `projectileHit` 外，还都有 `tool`。

| 事件 | 字段 | 可写 |
|---|---|---|
| `meleeDamage` | `attacker` `player` `target` `livingTarget` `hand` `slot` `projectile` `critical` `fullyCharged` `extraAttack` `baseDamage` `damage` | `damage` |
| `afterMeleeHit` | 同 `meleeDamage`；`damage` 为实际造成的伤害 | 无 |
| `projectileHit` | `projectile` `hitEntity` `attacker` `target` `blocked` `modifiers` | 无 |
| `blockBreak` | `world` `pos` `state` `entity` `player`，方法 `isAOE()` `canHarvest()` `isEffective()` | 无 |
| `hurt` / `damage` | `entity` `slot` `source` `directDamage` `damage` | `damage` |
| `toolStats` | `itemId`，方法 `get(stat)` `add(stat, value)` `percent(stat, factor)` `multiply(stat, factor)` `multiplyAll(stat, factor)` `hasTag(tag)` `modifierLevel(id)` | 通过方法 |
| `attributes` | `slot`，方法 `add(attribute, amount, operation)`，`operation` 为 `'addition'` `'multiply_base'` `'multiply_total'` | 通过方法 |

- `player`、`livingTarget`、`projectile`（近战事件）、`attacker`、`target`（`projectileHit`）可能为 `null`。
- `hurt`、`damage` 对每件带该词条的护甲各触发一次。
- `ArsenalToolEvents.stats` 的字段和方法与 `toolStats` 相同，但它不属于任何词条，`modifier` 为 `null`，`level` 为 0。

最短示例：

```js
// 弹射物命中：给目标点燃
ArsenalModifierEvents.projectileHit('kubejs:flame_tip', event => {
  if (event.target && !event.blocked) event.target.setSecondsOnFire(2 * event.level)
})

// 挖掘后：范围挖掘的附带方块不触发
ArsenalModifierEvents.blockBreak('kubejs:prospector', event => {
  if (!event.isAOE() && event.player) event.player.giveExperiencePoints(event.level)
})

// 护甲减伤后：最低保留 1 点伤害
ArsenalModifierEvents.damage('kubejs:bulwark', event => {
  event.damage = Math.max(1, event.damage - event.level)
})

// 工具属性：每级 +5% 耐久
ArsenalModifierEvents.toolStats('kubejs:sturdy', event => {
  event.percent('tconstruct:durability', 0.05 * event.level)
})

// 属性：穿戴时每级 +1 生命上限
ArsenalModifierEvents.attributes('kubejs:vital', event => {
  event.add('minecraft:generic.max_health', event.level, 'addition')
})
```

## ArsenalTool

非匠魂工具传进去不会报错：查询返回 0 或 `false`，写入不做任何事。

| 方法 | 返回 | 说明 |
|---|---|---|
| `isTool(item)` | 布尔 | 是否为匠魂可改造工具（`tconstruct:modifiable` 标签） |
| `modifierLevel(item, id)` | 整数 | 工具上该词条的等级 |
| `hasModifier(item, id)` | 布尔 | 等级大于 0 |
| `armorModifierLevel(entity, id)` | 整数 | 头、胸、腿、脚四件护甲上该词条的等级之和 |
| `projectileModifierLevel(projectile, id)` | 整数 | 弹射物上该词条的等级 |
| `getInt(item, key)` / `setInt(item, key, value)` | 整数 / 无 | 读写工具持久数据，`key` 写成 `'命名空间:路径'` |
| `getFloat(item, key)` / `setFloat(item, key, value)` | 小数 / 无 | 同上，小数 |
| `rebuild(item)` | 无 | 按当前脚本重算工具属性 |

## ArsenalRecipes

在 `ServerEvents.recipes` 里调用：

```js
ArsenalRecipes.metal(event, { name, fluid, temperature, ores, byproducts })
```

| 选项 | 必需 | 说明 |
|---|---|---|
| `name` | 是 | 金属名，对应 `forge:ingots/<name>` 等标签 |
| `fluid` | 是 | 流体 ID 或 `'#流体标签'` |
| `temperature` | 否 | 省略时取流体温度；流体标签为空时必须填写 |
| `ores` | 否 | 默认 `true`；`false` 时不生成粗矿、矿石的熔化配方 |
| `byproducts` | 否 | 矿石熔化副产物列表，每项 `{ fluid, amount = 90, rate = 'metal', requires }`；取第一个 `requires` 物品标签非空（或未写 `requires`）的一项 |

对应标签为空的配方会跳过；匠魂已自带的同名配方也会跳过，并写入日志。详见[配方 · 金属批量配方](Recipes-zh)。

## ArsenalFluids

单位为 mB。

| 常量 | 常量 | 常量 |
|---|---|---|
| `INGOT` | `NUGGET` | `METAL_BLOCK` |
| `GEM` | `GEM_SHARD` | `LARGE_GEM_BLOCK` |
| `SMALL_GEM_BLOCK` | `BRICK` | `BRICK_BLOCK` |
| `GLASS_BLOCK` | `GLASS_PANE` | `SLIMEBALL` |
| `SLIME_CONGEALED` | `SLIME_BLOCK` | `SLIME_DROP` |
| `ICHOR_BYPRODUCT` | `ICHOR_BLAZING_BLOOD` | `BOWL` |
| `BOTTLE` | `SIP` | `LANTERN_CAPACITY` |
