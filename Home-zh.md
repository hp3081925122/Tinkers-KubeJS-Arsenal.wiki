[English](Home) | **中文**

# Tinkers KubeJS Arsenal

用 KubeJS 脚本扩展匠魂（Tinkers' Construct）的附属模组，适用于 Minecraft 1.20.1 Forge。

不写 Java，只用 KubeJS 脚本就能做到：

- 编写全部 66 种匠魂配方（冶炼、浇铸、合金、部件、工匠站、词条、斩首等），统一用链式写法；
- 定义新材料：属性、特性、颜色、精细贴图，修改后 `/reload` 即可生效；
- 注册新的材料属性类型、新部件形状（自动生成铸模和配方）、新模块化工具；
- 定义新词条，并按词条监听近战、命中、挖掘、受击等事件；
- 注册弓、弩、护甲和护甲套。

## 前置

| 模组 | 说明 |
|---|---|
| Minecraft Forge 1.20.1 | 必需 |
| Tinkers' Construct（含 Mantle） | 必需 |
| HPTlib | 必需 |
| KubeJS 2001.6.x（含 Rhino、Architectury） | 必需 |
| ProbeJS | 可选，提供脚本补全 |

## 页面导航

| 页面 | 内容 |
|---|---|
| [快速开始](Getting-Started-zh) | 脚本放哪、各类脚本何时生效、一个完整小例子 |
| [配方](Recipes-zh) | 66 种匠魂配方的写法、金属批量配方 |
| [材料](Materials-zh) | 新材料、给已有材料追加属性、材料标签、外观与变体 |
| [材料属性类型](Stat-Types-zh) | 注册新的材料属性类型 |
| [材料三围与公式](Material-Properties-zh) | 硬度、密度、韧性，按属性公式在 `/reload` 时自动算出材料数值 |
| [部件](Parts-zh) | 注册新部件形状 |
| [工具](Tools-zh) | 注册新工具和剑，设置数值、范围挖掘、手册页 |
| [弓弩与护甲](Ranged-and-Armor-zh) | 弓、弩、护甲、护甲套 |
| [词条](Modifiers-zh) | 新词条、词条事件、全局工具属性、`ArsenalTool` 查询 |
| [事件与工具速查](Events-and-Utilities-zh) | 全部事件与全局工具类一览 |
| [贴图](Textures-zh) | 需要画哪些贴图、放在哪里 |
| [常见问题](FAQ-zh) | 限制与排错 |

## 链接

- 源码：<https://github.com/hp3081925122/Tinkers-KubeJS-Arsenal>
- 问题反馈：<https://github.com/hp3081925122/Tinkers-KubeJS-Arsenal/issues>
