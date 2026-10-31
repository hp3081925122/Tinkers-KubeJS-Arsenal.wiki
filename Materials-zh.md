[English](Materials) | **中文**

# 材料

材料写在 `server_scripts` 的 `ArsenalMaterialEvents.data` 里，`/reload` 后生效。名称、颜色、贴图生成器这些外观数据会随服务端同步给客户端，不需要再写客户端脚本。

## 新建材料

```js
ArsenalMaterialEvents.data(event => {
  event.create('kubejs:mythril')
    .tier(3)
    .sortOrder(50)
    .craftable(true)
    .rarity('rare')
    .head(600, 7.5, 'minecraft:diamond', 3)
    .handle(0.1, 0.05, 0, 0)
    .binding()
    .trait('tconstruct:magnetic', 1)
    .statTrait('tconstruct:armor', 'tconstruct:revitalizing', 1)
    .color('6FD0E8')
    .fallbacks('metal')
    .luminosity(4)
    .generator('tconstruct:head', 'tconstruct:handle', 'tconstruct:binding')
    .textColor('7FE0F8')
    .name('Mythril').name('zh_cn', '秘银')
    .flavor('zh_cn', '轻如羽毛，硬如龙鳞')
    .encyclopedia('zh_cn', '秘银是一种稀有的魔法金属……')
})
```

### 基本属性

| 方法 | 说明 |
|---|---|
| `.tier(n)` | 材料等级 |
| `.sortOrder(n)` | 排序 |
| `.craftable(bool)` | 能否在部件制作台用材料物品制作 |
| `.hidden(bool)` | 是否在手册和 JEI 中隐藏 |
| `.rarity(值)` | `common` `uncommon` `rare` `epic` |

### 部件属性（共 23 种）

| 分类 | 方法 |
|---|---|
| 近战与采掘 | `.head(耐久, 挖掘速度, 挖掘等级, 攻击)` `.handle(耐久, 挖掘速度, 攻速, 攻击)` `.binding()` |
| 远程 | `.limb(耐久, 拉弓速度, 箭速, 精准)` `.grip(耐久, 精准, 攻击)` `.bowstring()` |
| 护甲 | `.platingHelmet` `.platingChestplate` `.platingLeggings` `.platingBoots`，参数都是（耐久, 护甲, 韧性, 击退抗性）；`.platingShield(耐久, 韧性, 击退抗性)`；`.maille()` `.shieldCore()` `.cuirass()` |
| 弹药 | `.arrowHead()` `.arrowShaft()` `.fletching()` |
| 史莱姆套 | `.skull(耐久, 护甲)` `.slime(耐久, 过载容量)` `.ribcage(修复量)` `.shell(修复量)` `.laces(修复量)` `.repairKit()` |

- `handle` 和 `grip` 的耐久、速度等值是**加成比例**：`0.1` 表示 +10%，`-0.2` 表示 -20%，和匠魂数据包一致。
- 挖掘等级写原版或匠魂的等级 ID，例如 `minecraft:iron`、`minecraft:diamond`、`minecraft:netherite`。
- 其他模组的属性类型用 `.stat(属性ID, {字段: 值})`；本模组注册的属性类型用 `.customStat(...)`，见 [材料属性类型](Stat-Types-zh)。

### 特性

| 方法 | 说明 |
|---|---|
| `.trait(词条[, 等级])` | 默认特性，所有部件都有 |
| `.statTrait(属性类型或分组, 词条, 等级)` | 只在某类部件上生效。分组可写 `tconstruct:melee_harvest`、`tconstruct:ranged`、`tconstruct:armor`、`tconstruct:ammo` |

某类部件一旦写了 `statTrait`，这类部件就只用这份列表，不再叠加默认特性，这是匠魂的规则。

### 外观

| 方法 | 说明 |
|---|---|
| `.color('RRGGBB')` | 材料颜色 |
| `.fallbacks(...)` | 后备贴图：`bone` `cloth` `contrast` `crystal` `metal` `metal_contrast` `primitive` `rock` `slime_metal` `slime_wood` `stick` `vine` `wood` |
| `.luminosity(0~15)` | 发光亮度 |
| `.texture(id)` | 指定贴图后缀 |
| `.generator(属性类型...)` | 为列出的属性类型按部件生成精细贴图，调色板按 `.color` 自动生成 |
| `.generator({...})` | 原样写入匠魂的生成器配置，需要 `transformer` 和 `supported_stats` |
| `.generatorPalette({'063': 'FF102030', ...})` | 自定义调色板，键是灰度值 |
| `.textColor('RRGGBB')` | 提示文字颜色 |
| `.name/.flavor/.encyclopedia([语言,] 文本)` | 名称、提示短句、手册介绍；不写语言时为英文 |

精细贴图在客户端资源加载时现场生成，不需要运行匠魂的贴图生成命令。不写 `.generator` 的材料用后备贴图按颜色着色。

## 让材料能制作

材料本身不会自动有获得方式，要配合配方（见 [配方](Recipes-zh)）：

```js
ServerEvents.recipes(event => {
  // 物品 → 材料（部件制作台用）
  event.recipes.tconstruct.material('kubejs:mythril_ingot', 'kubejs:mythril')
  // 流体 → 材料（浇铸部件用）
  event.recipes.tconstruct.material_fluid('kubejs:mythril').fluid('kubejs:molten_mythril', 90).temperature(900)
  // 材料 → 流体（熔化部件和工具）
  event.recipes.tconstruct.material_melting('kubejs:mythril', Fluid.of('kubejs:molten_mythril', 90))
})
```

## 给已有材料追加属性

```js
ArsenalMaterialEvents.data(event => {
  event.extend('tconstruct:iron')
    .customStat('kubejs:blade', 2, 0, 250)
    .statTrait('kubejs:blade', 'tconstruct:sharpness', 1)
})
```

`extend` 只追加属性，原有数据不受影响。只能用部件属性方法和 `.statTrait`；`.trait`、外观、文本、`.tier` 等方法会整体替换原材料的数据，所以在 `extend` 里调用会报错。

## 材料标签

```js
ArsenalMaterialEvents.tags(event => {
  event.create('kubejs:magic_metals')
    .add('kubejs:mythril')
    .addAll('tconstruct:cobalt', 'tconstruct:manyullyn')
    .addOptional('othermod:adamant')
    .replace(false)
})
```

标签成员只能写基础材料 ID，不能带 `#变体`。

## 材料变体（客户端）

变体只是外观不同，属性和特性跟随基础材料。写在 `client_scripts`，按 `F3+T` 生效：

```js
ArsenalMaterialEvents.assets(event => {
  event.create('kubejs:mythril#polished')
    .color('A0F0FF')
    .fallbacks('metal')
    .generator('tconstruct:head')
    .name('Polished Mythril').name('zh_cn', '抛光秘银')
})
```
