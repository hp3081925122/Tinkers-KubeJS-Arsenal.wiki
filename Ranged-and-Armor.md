**English** | [中文](Ranged-and-Armor-zh)

# Ranged and Armor

> In development, not released yet.

Bows, crossbows and armor follow the [Tools](Tools) pattern: register the item in a startup script and write stats in `ArsenalToolEvents.data`. Only the differences are listed here.

## Bows and crossbows

```js
StartupEvents.registry('item', event => {
  event.create('kubejs:short_bow', 'tinkers_kubejs_arsenal:bow')
    .part('limb', 'tconstruct:bow_limb')
    .part('grip', 'tconstruct:bow_grip')
    .part('bowstring', 'tconstruct:bowstring')
    .pullFrames('limb', 'bowstring')
    .brokenPart('limb')
    .displayName('Short Bow')

  event.create('kubejs:hand_crossbow', 'tinkers_kubejs_arsenal:crossbow')
    .part('limb', 'tconstruct:bow_limb')
    .part('body', 'tconstruct:bow_grip')
    .part('bowstring', 'tconstruct:bowstring')
    .pullFrames('limb', 'bowstring')
    .brokenPart('limb')
    .displayName('Hand Crossbow')
})

ArsenalToolEvents.data(event => {
  event.create('kubejs:short_bow')
    .baseStat('durability', 120)
    .slot('upgrades', 2).slot('abilities', 1)
})
```

| Method | Description |
|---|---|
| `.pullFrames(layers...)` | These layers have pull frame textures `<base>_1`, `_2`, `_3`, switched while drawing; other layers stay the same |
| `.brokenPart(layer)` | Broken texture `<base>_broken`. There are no broken pull frames |

- Pulling, blocking and broken models are generated. Bows get the `ranged/longbows` tag and crossbows get `ranged/crossbows`; both also get `interactable/left`.
- **A bow's `limb` layer takes two part slots** (upper and lower limb), so the short bow above is really 4 parts and must be built on the Tinker's Anvil. The crossbow has 3 parts and can be built in the Tinker Station.

## Armor sets and armor

```js
// Armor set: the worn texture layers (startup)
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
    .displayName('Bronze Chestplate')
  // Helmet, leggings and boots are the same with .slot helmet, leggings, boots
})

ArsenalToolEvents.data(event => {
  event.create('kubejs:bronze_chestplate')
    .slot('defense', 3).slot('upgrades', 2)
    .materialName(0)
})
```

### Armor sets

| Method | Description |
|---|---|
| `.materialLayer(layer, partIndex)` | A layer tinted by the material of this part |
| `.fixedLayer(layer)` | A fixed texture layer |
| `.dyedLayer(layer)` | A dyeable layer; armor in the set gets the `dyeable` tag |
| `.trim()` | Supports armor trims; armor in the set gets the `armor/trim` tag. Trims are applied in the Tinker Station; the vanilla smithing table does not accept Tinkers armor |

### Armor items

| Method | Description |
|---|---|
| `.slot(slot)` | Required: `helmet` `chestplate` `leggings` `boots` |
| `.armorSet(setId)` | The armor set |
| `.equipSound(sound)` | Equip sound |
| `.bookArmor(book)` | Also list the armor in this book's armor pages, e.g. `puny_smelting`; the Encyclopedia always lists it |

- Armor, toughness and knockback resistance come from the part materials; `.baseStat` has no effect on armor.
- All pieces of a set share one generated station layout.
- Slot tags (`armor/helmets`, etc.), `armor/worn` and book tags are added automatically.
- When worn, new materials only tint the base texture by color; there is no material-specific worn texture. This matches Tinkers' own fallback behavior.
