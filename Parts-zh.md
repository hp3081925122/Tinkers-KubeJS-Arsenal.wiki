[English](Parts) | **中文**

# 部件

在 `startup_scripts` 注册新的部件形状，改了要重启游戏。部件物品、铸模、配方、标签、模型和各材料的贴图都会自动生成。

```js
StartupEvents.registry('item', event => {
  event.create('kubejs:great_blade', 'tinkers_kubejs_arsenal:part')
    .statType('head')
    .cost(4)
    .casts()
    .displayName('Great Blade')
    .name('zh_cn', '巨刃')
})
```

| 方法 | 说明 |
|---|---|
| `.statType(类型)` | **必填**。用哪类材料属性，决定哪些材料能做、部件提供什么数值。可用匠魂的 `head` `handle` `binding` `limb` `grip` `bowstring` `plating_*` `maille` `skull` `arrow_head` `arrow_shaft` `fletching` 等，或 [材料属性类型](Stat-Types-zh) 注册的新类型（写完整 ID） |
| `.cost(n)` | 材料消耗，1 = 一锭，默认 1 |
| `.casts()` | 同时注册金、沙、红沙三种铸模；不写就只能在部件制作台用材料物品做 |
| `.partTexture(贴图)` | 改部件灰度底图，默认 `<命名空间>:item/part/<路径>` |
| `.name(语言, 文本)` | 其他语言名称；英文名用 KubeJS 的 `.displayName(...)`。图案名和铸模名跟着生成 |

## 自动生成的内容

| 类别 | 内容 |
|---|---|
| 物品 | 部件；写了 `.casts()` 时再加 `<路径>_cast`、`<路径>_sand_cast`、`<路径>_red_sand_cast` |
| 部件配方 | 部件制作台（空白图案，或金铸模当图案）、复合浇铸、金铸模和沙铸模浇铸 |
| 铸模配方 | 部件上浇 90 mB 熔融金得到金铸模；沙铸模和红沙铸模各有部件制作台和铸模台的做法 |
| 标签 | `tconstruct:parts`、`tconstruct:casts/gold|sand|red_sand`、`<命名空间>:casts/multi_use/<路径>`、`casts/single_use/<路径>` |
| 创造栏与 JEI | 按材料列出的部件放进匠魂"工具部件"栏，铸模放进"冶炼"栏；JEI 自动显示 |

注册好的部件可以直接用在 [工具](Tools-zh) 的 `.part(...)` 里。

## 需要的贴图

见 [贴图](Textures-zh)：部件灰度底图、部件制作台图案图标，以及三种铸模（写了 `.casts()` 才需要）。
