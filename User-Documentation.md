# User Documentation 🌍

Easy NPC lets you build configurable NPCs directly in game for maps, quests, servers, and modpacks.
This page is the best starting point if you want to know what the mod can do and where each feature
is documented.

## Getting Started

For most setups you will want the full Bundle, or Core + Config UI. See [Installation](Installation)
if you still need to set up the mod.

Open the main NPC screen with the Easy NPC wand, by right-clicking an NPC while sneaking, or with:

```mcfunction
/easy_npc configure <NPC>
```

![Configuration screen](images/configuration/main_configuration.png)

The main screen shows the NPC UUID, type, owner, home position, health, and the available editor
sections.

## Start with a Preset 🎁

The quickest way to learn a feature is to import a ready-made NPC and look at how it is built. See
[Default Presets](Default-Presets) for the full list and what each one demonstrates.

## Appearance 🎨

Use these pages when you want to change how an NPC looks:

- [Types](Types) - Standard, Doppler, raw, Cobblemon, and Easy Model NPCs
- [Skins](Skins) - Default, player, remote, and custom skins
- [CustomModels](CustomModels) - Custom rendering and model replacement
- [Equipment](Equipment) - Armor, held items, and player heads
- [Pose](Pose) - Built-in and custom poses
- [Position](Position) - Model part offsets
- [Rotation](Rotation) - Body and model-part rotation
- [Scaling](Scaling) - Full-model and per-part scaling

## Interactions 💬

Use these pages when the NPC should do something:

- [Dialogs](Dialogs) - Basic, yes/no, and advanced dialogs with priorities and conditions
- [Trading](Trading) - None, basic, advanced, and custom trading setups
- [Consumable Items](Consumable-Items) - Custom coins, keys, tokens, and item checks
- [Actions](Actions) - Commands, dialog actions, distance actions, scoreboard actions, and trade
  actions
- [Objectives](Objectives) - Follow, attack, look, and related behavior
- [Attributes](Attributes) - Base and combat-related stats
- [Factions](Factions) - Faction registry, hostility, and faction-based combat
- [Progression](Progression) - XP and level-based progression

## Presets, Commands, and Server Setup 🧰

- [Preset](Preset) - Import, export, and preset formats
- [Default Presets](Default-Presets) - The presets shipped with the mod
- [Commands](Commands) - Server commands and maintenance commands
- [Permissions](Permissions) - Feature access, command levels, and security rules
- [Configuration Files](Configuration-Files) - All `config/easy_npc` files and their settings
- [Spawner](Spawner) - The five spawner blocks and their settings
- [Delete](Delete) - Safe removal notes and links
- [Backup](Backup) - Automatic backup behavior

## Integrations and Special Cases 🔌

- [ModIntegration](ModIntegration) - Built-in mod support and examples
- [Translations](Translations) - Translate names, buttons, and dialog text
- [Debugging](Debugging) - Logs, debug commands, and issue reports
- [Upgrading](Upgrading) - Important notes for major version changes

## Resource Pack Notes 🖼️

Some UI textures can be replaced with a normal resource pack.

- Dialog textures are documented on [Dialogs](Dialogs)
- Config screen backgrounds can be overridden from:
  - `assets/easy_npc_config_ui/textures/gui/config_screen/background.png`
  - `assets/easy_npc_config_ui/textures/gui/config_screen/background_small.png`
