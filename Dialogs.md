# Dialogs 🗣️

Dialogs are the main conversation system in Easy NPC.
They can be simple text popups, yes/no choices, or larger dialog trees with multiple entries,
conditions, and button actions.

## Placeholders 🧩

These placeholders work in dialog text:

| Placeholder  | Description |
|--------------|-------------|
| `@npc`       | NPC name    |
| `@initiator` | Player name |

Example:

`Hello @initiator, my name is @npc.`

## Scoreboard Macro 🔢

Dialog text also supports the `@score()` macro:

| Macro                     | Description                         | Example                         |
|---------------------------|-------------------------------------|---------------------------------|
| `@score(scoreboard_name)` | Shows the player's scoreboard value | `You have @score(coins) coins.` |

If the scoreboard or value does not exist, the shown value falls back to `0`.

## Text Formatting 📝

Dialog text supports the color and formatting placeholders shown below.

![Dialog Text Formatting](images/dialog/dialog_colors_and_styles.png)

Common examples:

- `<red>Warning</red>`
- `<gold><bold>Quest Complete</bold></gold>`
- `<gray>Come back later.</gray>`

## Dialog Types 💬

### Basic Dialog

Basic dialog is the fastest setup for short text.
It is best for greetings, one-step hints, and simple information screens.

![Basic Dialog Setup screen](images/dialog/basic_dialog_setup.png)
![Basic Dialog](images/dialog/basic_dialog.png)

### Yes/No Dialog

Yes/No dialog adds two buttons with separate actions.
It works well for confirmations, quests, shop prompts, or simple branching.

![Yes/No Dialog Setup screen](images/dialog/yes_no_dialog_setup.png)
![Yes/No Dialog](images/dialog/yes_no_dialog.png)

Each button can have its own action list.

![Yes Dialog Button Setup](images/dialog/yes_no_dialog_yes_button_setup.png)
![Yes Dialog Button Actions](images/dialog/yes_no_dialog_yes_button_actions.png)
![No Dialog Button Setup](images/dialog/yes_no_dialog_no_button_setup.png)
![No Dialog Button Actions](images/dialog/yes_no_dialog_no_button_actions.png)

### Advanced Dialog

Advanced dialog supports multiple entries, multiple text variations, dialog buttons, conditions, and
priorities.

If you expand a simpler dialog with extra entries or advanced button logic, it effectively becomes
an advanced dialog setup.

![Advanced Dialog Setup screen](images/dialog/advanced_dialog_setup.png)
![Advanced Dialog](images/dialog/advanced_dialog.png)

## Dialog Editor 🛠️

The advanced dialog editor lets you manage:

- entry label
- default state
- dialog text
- button list
- conditions
- priority

![Advanced Dialog Editor](images/dialog/advanced_dialog_editor.png)
![Advanced Dialog Text](images/dialog/advanced_dialog_text_editor.png)

Only one entry should normally act as the main automatic start point.

## Button Editor 🔘

Dialog buttons can trigger multiple actions in order.
This is where dialogs connect to commands, trading, and follow-up dialogs.

![Advanced Dialog Button Editor](images/dialog/advanced_dialog_button_editor.png)
![Advanced Dialog Button Editor Setup](images/dialog/advanced_dialog_button_editor_actions.png)
![Advanced Dialog Button Editor Open Dialog](images/dialog/advanced_dialog_button_editor_action_open_dialog.png)
![Advanced Dialog Button Editor Command](images/dialog/advanced_dialog_button_editor_action_command.png)

If no actions are defined, the button closes the dialog.

![Advanced Dialog Close Button](images/dialog/advanced_dialog_button_editor_close_dialog.png)
![Advanced Dialog Close Dialog Action](images/dialog/advanced_dialog_button_editor_close_dialog_action.png)

### Button Conditions 🔒

Each dialog button can have its own conditions, set via the **Conditions** button in the button
editor.
The same condition types as for [actions](Actions#conditions-) are available (item, scoreboard,
advancement,
experience, health, tag, team, game mode, ...), combined with AND logic.

When a button's conditions are not met, the button is **disabled** and shown with a small lock icon;
hovering it explains that the requirements are not yet met.
The lock updates live for conditions the client can check itself (held/inventory items, XP level,
health), so a "buy" button unlocks the moment the player has enough and re-locks after spending.
The server always re-validates the conditions when the button is pressed, so a locked button can
never be triggered.

Execution limits are tracked on the server, so a button that has reached its limit
(e.g. "max 3 per day") is also shown as locked: the reached state is synced when the dialog opens,
and the button relocks on the next interaction after the final allowed click.

This makes shop-style buttons straightforward, for example:

- `Buy 1 for 2 gold` — requires 2 `minecraft:gold_ingot` in the inventory
- `Buy 10 for 1 diamond` — requires 1 `minecraft:diamond` in the inventory

Pair the condition with a matching action (e.g. a command that removes the cost and gives the item)
so the purchase actually happens when the button is pressed.

## Default Dialog 🏠

Easy NPC automatically prefers entries such as:

- `default`
- `start`
- `main`

You can also mark an entry as default in the editor.

![Advanced dialog default selection](images/dialog/advanced_dialog_editor_make_default.png)

## Labels, Priority, and Conditions 🎯

Dialogs can be filtered and ordered with:

- conditions (all types listed under [Actions › Conditions](Actions#conditions-), including item
  conditions with a
  quantity, scoreboard, advancement, experience level, player health, tag, team and game mode)
- priority values

A dialog is only shown when **all** of its conditions match. This is useful when the same NPC should
react differently depending on player progress.

> Note: dialog conditions decide which dialog is **shown**, while button conditions (see
> [Button Conditions](#button-conditions-)) decide whether an individual button inside a dialog is
> **enabled**.

Examples:

- first visit greeting
- quest-ready dialog
- fallback small talk
- hidden dialog only opened by action or command

Current default priority groups in the code are:

- `Critical (100)`
- `High (10)`
- `Normal (5)`
- `Low (1)`
- `Fallback (0)`
- `Manual Only (-1)`

Labels such as `default`, `start`, or `welcome` are treated as high-priority defaults by the
current code.
Labels such as `main`, `help`, or `question` default to normal priority.
Labels such as `bye`, `idle`, or `thanks` default to low priority.

Dialogs with priority `Manual Only` are never selected automatically and must be opened through an
action or command.

## Dialog Commands 📜

Open the current default dialog:

```mcfunction
/easy_npc dialog open <NPC> <player>
```

Open a specific dialog by label:

```mcfunction
/easy_npc dialog open <NPC> <player> <dialog_uuid_or_label>
```

Set a dialog priority:

```mcfunction
/easy_npc dialog set priority <NPC> <dialog_uuid_or_label> <priority>
```

## Dialog Textures and Resource Packs 🖼️

The dialog screen uses normal texture assets and can be changed with a standard resource pack.
The current background textures are:

- `assets/easy_npc/textures/gui/dialog/scene_small.png`
- `assets/easy_npc/textures/gui/dialog/scene_medium.png`
- `assets/easy_npc/textures/gui/dialog/scene_large.png`

The dialog navigation and close buttons also use normal textures:

- `assets/easy_npc/textures/gui/navigation_button.png`
- `assets/easy_npc/textures/gui/close_button.png`

To change the look, place files with the same paths inside your resource pack and let them override
the originals.
You do not need to modify the mod jar.

![Dialog texture resource pack example](images/dialog/dialog_texture_resource_pack.png)

Config UI backgrounds can be overridden in the same way with:

- `assets/easy_npc_config_ui/textures/gui/config_screen/background.png`
- `assets/easy_npc_config_ui/textures/gui/config_screen/background_small.png`

## Example Presets 🎁

- `easy_npc:give_dirt_or_stone_to_player`
- `easy_npc:professor_quiz`

![Yes/No Dialog Preset](images/dialog/yes_no_dialog_preset.png)
![Advanced Dialog Preset](images/dialog/advanced_dialog_preset.png)
