[English](Ranged-and-Armor) | **中文**

# 弓弩与护甲

> 开发中，尚未发布。

弓、弩、护甲沿用 [工具](Tools-zh) 的写法：在启动脚本注册物品，在 `ArsenalToolEvents.data` 写数值。下面只列出不同的地方。

## 弓与弩

```js
StartupEvents.registry('item', event => {
  event.create('kubejs:short_bow', 'tinkers_kubejs_arsenal:bow')
    .part('limb', 'tconstruct:bow_limb')
    .part('grip', 'tconstruct:bow_grip')
    .part('bowstring', 'tconstruct:bowstring')
    .pullFrames('limb', 'bowstring')
    .brokenPart('limb')
    .name('zh_cn', '短弓')

  event.create('kubejs:hand_crossbow', 'tinkers_kubejs_arsenal:crossbow')
    .part('limb', 'tconstruct:bow_limb')
    .part('body', 'tconstruct:bow_grip')
    .part('bowstring', 'tconstruct:bowstring')
    .pullFrames('limb', 'bowstring')
    .brokenPart('limb')
    .name('zh_cn', '手弩')
})

ArsenalToolEvents.data(event => {
  event.create('kubejs:short_bow')
    .baseStat('durability', 120)
    .slot('upgrades', 2).slot('abilities', 1)
})
```

| 方法 | 说明 |
|---|---|
| `.pullFrames(图层名...)` | 这些图层有拉弓帧贴图 `<底图>_1`、`_2`、`_3`，拉弓时依次切换；没列出的图层不变 |
| `.brokenPart(图层名)` | 损坏贴图 `<底图>_broken`。弓弩没有拉弓状态的损坏帧 |

- 自动生成拉弓模型、格挡模型、损坏模型，自动加 `ranged/longbows`（弓）或 `ranged/crossbows`（弩）和 `interactable/left` 标签。
- **弓的 `limb` 图层占两个部件位**（上下两片弓臂），所以上面的短弓实际是 4 个部件，只能在匠魂砧上组装。弩是 3 个部件，工匠站就能组装。

## 护甲套与护甲

```js
// 护甲套：定义穿戴贴图的图层（startup）
ArsenalToolEvents.armorSets(event => {
  event.create('kubejs:bronze')
    .materialLayer('plating', 0)
    .materialLayer('maille', 1)
    .dyedLayer('dye')
    .trim()
})

StartupEvents.registry('item', event => {
  event.create('kubejs:bronze_chestplate', 'tinkers_kubejs_arsenal:armor')
    .slot('chestplate')
    .armorSet('kubejs:bronze')
    .part('plating', 'tconstruct:chestplate_plating')
    .part('maille', 'tconstruct:maille')
    .equipSound('minecraft:item.armor.equip_iron')
    .bookArmor('puny_smelting')
    .name('zh_cn', '青铜胸甲')
  // 头盔、护腿、靴子同理，.slot 分别为 helmet、leggings、boots
})

ArsenalToolEvents.data(event => {
  event.create('kubejs:bronze_chestplate')
    .slot('defense', 3).slot('upgrades', 2)
    .materialName(0)
})
```

### 护甲套

| 方法 | 说明 |
|---|---|
| `.materialLayer(图层名, 部件序号)` | 按第几个部件的材料着色的图层 |
| `.fixedLayer(图层名)` | 固定贴图图层 |
| `.dyedLayer(图层名)` | 可染色图层；声明后护甲自动加 `dyeable` 标签 |
| `.trim()` | 支持锻造纹饰；声明后自动加 `armor/trim` 标签。纹饰要在工匠站加，原版锻造台不接受匠魂护甲 |

### 护甲物品

| 方法 | 说明 |
|---|---|
| `.slot(部位)` | 必填：`helmet` `chestplate` `leggings` `boots` |
| `.armorSet(套ID)` | 所属护甲套 |
| `.equipSound(音效)` | 穿戴音效 |
| `.bookArmor(手册名)` | 额外收录到哪本手册的护甲页，例如 `puny_smelting`；《工匠大百科》总是收录 |

- 护甲的防御、韧性、击退抗性来自部件材料，`.baseStat` 对护甲不生效。
- 同一套的所有件共用一个工作台布局，自动生成。
- 自动加部位标签（`armor/helmets` 等）、`armor/worn` 和手册标签。
- 穿戴时，新材料只按颜色给底图着色，没有专门的材质纹理，这和匠魂自身的回退逻辑一致。
