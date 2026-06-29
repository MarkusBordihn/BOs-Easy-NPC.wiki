# Consumable Items

Consumable items are generic Easy NPC items for quests, checks, trades, dialog logic, and small
server workflows. They are intentionally simple: the same base item can become a named key, coin,
token, voucher, or quest marker by adding custom item data.

## Available Items

The current consumable items are:

- `easy_npc:npc_coin` - generic coin or currency item
- `easy_npc:npc_key` - generic key or access item
- `easy_npc:npc_red_token` - generic red token or marker item

Their textures are stored under:

```text
assets/easy_npc/textures/item/consumable/
```

Resource packs can replace these PNG files without changing presets, dialogs, or trades.

## Custom Item Data

Consumable items support three root-level item tags:

- `Name` - custom visible item name
- `Color` - optional Minecraft text color for the custom name
- `Description` - custom tooltip line

Example:

```mcfunction
/give @p easy_npc:npc_coin{Name:"Welcome Coin",Color:"gold",Description:"A small token for your first visit today."} 1
```

If no custom data is present, the item uses the normal translated item name and tooltip from the
language files.

## Name Colors

`Color` uses Minecraft chat formatting color names. Useful examples:

- `gold`
- `yellow`
- `red`
- `green`
- `aqua`
- `blue`
- `light_purple`
- `white`
- `gray`

Formatting values such as bold or italic are ignored here; only actual colors are applied.

## Conditions

Consumable items are useful with item conditions. Use `CustomData` when the check should match a
specific custom version of the item.

Example condition data:

```snbt
{
  Count:1,
  CustomData:'{Name:"Welcome Coin",Color:"gold"}',
  Name:"easy_npc:npc_coin",
  Type:"HAS_ITEM_IN_INVENTORY"
}
```

The custom data check is a subset match. This means the condition above still matches an item that
also has a `Description` tag.

## Trading

Consumable items can be used directly in custom trade data.

Example trade input:

```snbt
buy:{Count:1b,id:"easy_npc:npc_coin",tag:{Name:"Welcome Coin",Color:"gold"}}
```

Example trade output:

```snbt
sell:{Count:1b,id:"easy_npc:npc_key",tag:{Name:"Ledger Key",Color:"yellow",Description:"A key for a small surprise chest."}}
```

This makes it possible to create NPC-specific currencies, daily rewards, quest keys, and unlock
tokens without adding a new item class for every variation.

## Preset Example

The default preset `villager/welcome_coin_trader.npc.snbt` shows a complete consumable-item
workflow:

- gives a daily `Welcome Coin`
- uses a dialog condition to react to the coin
- trades the coin for custom tokens and keys
- trades multiple keys for a small surprise chest

