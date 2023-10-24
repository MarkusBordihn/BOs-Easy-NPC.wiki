# Trading

The trading screen allows to define the trading items of the NPC.
In general there are different types of possibilities to define the trading items.

## Basic Trading

The basic trading allows to define a list of items which are available for trading.

## Advanced Trading

The advanced trading allows to define a list of items which are available for trading, but additional you can define additional conditions for each item.

## Custom Trading

The custom trading allows to define custom trading over the NBT data of the NPC.
It's using the same syntax and structure like the Villager trading or the Wandering Trader trading.

![NBT Data](examples/trading/custom_trading_nbt.png)

## Trading Resets

The basic trading and the advanced trading allows to define a reset time for the trading items.
If you want to reset the trading items on a specific time or action you can use the following command:

`/easy_npc trading reset <npc-uuid>`

## Opening the Trading Screen

The trading screen will be automatically open if there is not dialog defined for the NPC.
If you want to open the trading screen over a dialog action use the following command and set the action to `Execute as player`:

`/easy_npc trading open @npc-uuid`
