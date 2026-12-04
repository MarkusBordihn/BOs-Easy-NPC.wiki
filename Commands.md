# Commands 📜

Most NPC settings can be changed through the UI, but Easy NPC also exposes server commands under
`/easy_npc`.

Commands that target an NPC use the Easy NPC argument type. In practice this means you can use a
supported target selector and usually get suggestions for nearby or targeted NPCs.

## Config UI Commands 🛠️

These commands are available when the Config UI module is installed:

```mcfunction
/easy_npc configure <NPC>
/easy_npc debug config <true|false>
/easy_npc debug config loglevel <OFF|ERROR|WARN|INFO|DEBUG|TRACE>
/easy_npc preset_browser
```

`configure` opens the main configuration screen for the selected NPC.

## Core Debug and Maintenance 🧰

```mcfunction
/easy_npc debug core <true|false>
/easy_npc debug core loglevel <OFF|ERROR|WARN|INFO|DEBUG|TRACE>
/easy_npc debug npc <NPC>
/easy_npc delete <NPC>
/easy_npc despawn <NPC>
/easy_npc respawn <NPC>
/easy_npc reload <NPC>
```

`debug npc` dumps the current server-side state for one NPC and is useful for troubleshooting name,
skin, and scaling sync issues.
`debug core loglevel` and `debug config loglevel` set how much Easy NPC writes to the log, for
example
`WARN` to keep the server log quiet. The level resets to the default on the next restart.
`delete` removes the NPC permanently. `despawn` removes it from the world but keeps its saved data.
`respawn` restores a saved NPC. `reload` refreshes the selected NPC from its current data.

## Information Commands ℹ️

```mcfunction
/easy_npc info <NPC>
/easy_npc list
/easy_npc list owner [player]
/easy_npc list type <entity_type>
/easy_npc list dimension <dimension>
/easy_npc list identifier <custom_identifier>
/easy_npc list namespace <namespace>
/easy_npc stats
/easy_npc teleport <npc_uuid>
```

`info` shows saved metadata for one NPC. `list` and `stats` work on the stored NPC index and are
useful for administration. `teleport` moves you to the NPC, or to its last saved position if its
chunk is not loaded. Owners can only teleport to their own NPCs, game masters to all NPCs.

## Dialog Commands 💬

```mcfunction
/easy_npc dialog open <NPC> <player>
/easy_npc dialog open <NPC> <player> <dialog_uuid_or_label>
/easy_npc dialog open_conditional <NPC> <player> <dialog_uuid_or_label>
/easy_npc dialog set priority <NPC> <dialog_uuid_or_label> <priority>
/easy_npc dialog close <player>
```

`open` always opens the dialog, regardless of the conditions defined on it.
`open_conditional` opens the dialog only if all of its conditions are met for the player; otherwise
nothing is opened. This is useful for execution limits (e.g. "max 3 per day") or item/score gates.

More details are documented on [Dialogs](Dialogs).

## Equipment, Name and Owner 🛡️

```mcfunction
/easy_npc equipment set <NPC> <slot> <item>
/easy_npc equipment remove <NPC> <slot>
/easy_npc name set <NPC> <name> [color] [visibility]
/easy_npc name color <NPC> <color>
/easy_npc name visibility <NPC> <visibility>
/easy_npc name clear <NPC>
/easy_npc owner set <NPC> <player>
/easy_npc owner get <NPC>
/easy_npc owner remove <NPC>
```

`visibility` uses the supported name visibility values from the command suggestions.

## Navigation, Pose and Model Editing 🎭

```mcfunction
/easy_npc navigation set home <NPC> <position>
/easy_npc navigation set pos <NPC> <position>
/easy_npc navigation reset <NPC>
/easy_npc pose reset <NPC>
/easy_npc pose set <pose_id> <NPC> [position]
/easy_npc rotate <NPC> <yaw>
/easy_npc rotate <NPC> <model_part> <x> <y> <z>
/easy_npc position <NPC> <model_part> <x> <y> <z>
/easy_npc scale <NPC> <model_part> <scale>
/easy_npc scale <NPC> <model_part> <x> <y> <z>
```

`rotate`, `position`, and `scale` work on model parts supported by the selected NPC model.

## Objectives and Interaction 🎯

```mcfunction
/easy_npc objective <NPC> list ...
/easy_npc objective <NPC> set ...
/easy_npc objective <NPC> set owner_shoulder [startDistance] [cooldownTicks] [onlyOutOfCombat]
/easy_npc objective <NPC> set attack type <attack_type> [<attack_type> ...]
/easy_npc objective <NPC> remove ...
/easy_npc objective <NPC> priority <objective> <priority>
/easy_npc objective <NPC> clear_target
/easy_npc interact block <NPC> <block_pos>
/easy_npc shoulder enable <NPC>
/easy_npc shoulder disable <NPC>
/easy_npc shoulder sit <NPC> <player>
/easy_npc shoulder dismount <player> [left|right] [cooldownTicks]
/easy_npc shoulder info <player>
```

The exact subcommands for objectives depend on the objective type. See [Objectives](Objectives).
`priority` accepts the objective id, for built-in types also in lowercase, e.g. `follow_owner`.
`set attack type` sets exactly the listed attack types, e.g. `melee bow`, and removes all others.
`melee` and `zombie` cannot be combined. Bow, crossbow and gun attacks only shoot while the NPC
holds the matching weapon; otherwise it fights in melee. `smart` lets the NPC pick one of the other
listed attack types per target, e.g. `melee bow smart`, and cannot be set alone.
`set owner_shoulder` fails while "Sit on Shoulder" is disabled; `shoulder enable` turns it on.
`clear_target` drops the current target and last attacker, e.g. from a "COMMAND" action with
`@npc-uuid`, so the NPC picks its next target again from its attack objectives.
`shoulder dismount` without a side frees both shoulders, `cooldownTicks` delays the next remount.
Players without admin rights can only use `dismount` and `info` for themselves.

## Factions 🚩

```mcfunction
/easy_npc faction create <name>
/easy_npc faction delete <name>
/easy_npc faction list
/easy_npc faction color <name> <color>
/easy_npc faction hostile add <faction> <hostile_faction>
/easy_npc faction hostile remove <faction> <hostile_faction>
/easy_npc faction hostile list <faction>
/easy_npc faction set <NPC> <faction>
/easy_npc faction get <NPC>
/easy_npc faction clear <NPC>
```

Hostile relations are directed. See [Factions](Factions) for the full setup guide.

## Presets 🗂️

```mcfunction
/easy_npc preset export local <NPC> [name]
/easy_npc preset export custom <NPC> [name]
/easy_npc preset export world <NPC> [name]
/easy_npc preset import custom <preset> [position] [uuid]
/easy_npc preset import data <preset> [position] [uuid]
/easy_npc preset import default <preset> [position] [uuid]
/easy_npc preset import world <preset> [position] [uuid]
/easy_npc preset import_new custom <preset> [position]
/easy_npc preset import_new data <preset> [position]
/easy_npc preset import_new default <preset> [position]
/easy_npc preset import_new world <preset> [position]
/easy_npc preset import_with_owner custom <preset> <player> <position>
/easy_npc preset import_with_owner data <preset> <player> <position>
/easy_npc preset import_with_owner default <preset> <player> <position>
/easy_npc preset import_with_owner world <preset> <player> <position>
```

`/easy_npc preset import local` is not supported on the server side. Local presets are handled
through the client UI instead.

More details are documented on [Preset](Preset).

## Rendering and Skins 🎨

```mcfunction
/easy_npc render set type <NPC> <render_type>
/easy_npc render set model <NPC> <entity_type>
/easy_npc render set species <NPC> <species_id>
/easy_npc skin set variant <NPC> <variant>
/easy_npc skin set custom <NPC> <name>
/easy_npc skin layer <NPC>
/easy_npc skin layer <NPC> enable
/easy_npc skin layer <NPC> disable
/easy_npc reload skins
/easy_npc boss_bar <NPC> show|hide
/easy_npc boss_bar <NPC> color <color>
/easy_npc boss_bar <NPC> style <style>
/easy_npc boss_bar <NPC> range <1-128>
/easy_npc boss_bar <NPC> auto_hide <0-600>
/easy_npc boss_bar <NPC> info
```

`render set model` changes the rendered entity model and is only supported for Doppler NPCs.
`render set species` is only supported for Cobblemon NPCs.
`skin set custom` takes the file name of a custom skin without `.png` or its UUID.
`reload skins` reads the server skins again and needs permission level 2.
`boss_bar auto_hide` hides the boss bar after the given seconds, `0` keeps it visible. It shows
again when the NPC fights or the player comes back into range.

More details are documented on [CustomModels](CustomModels) and [Skins](Skins).

## Progression, Sound and Trading 📈

```mcfunction
/easy_npc progression get <NPC>
/easy_npc progression set <NPC> level <level>
/easy_npc progression set <NPC> xp <xp>
/easy_npc progression add <NPC> xp <xp>
/easy_npc progression scaling <NPC> <true|false>
/easy_npc sound set <NPC> <sound_type> <resource_location>
/easy_npc trading open <NPC> [player]
/easy_npc trading reset <NPC>
```

More details are documented on [Progression](Progression), [Trading](Trading),
and [Dialogs](Dialogs).

## Spawning and Spawners 🌟

```mcfunction
/easy_npc spawn <uuid>
/easy_npc spawn <uuid> <position>
/easy_npc revive <uuid> [position]
/easy_npc spawner set <block_pos> <parameter> <value>
```

`spawn` refuses killed NPCs, `revive` brings them back with full health.

Supported spawner parameters are:

- `Delay`
- `MinSpawnDelay`
- `MaxSpawnDelay`
- `SpawnCount`
- `MaxNearbyEntities`
- `RequiredPlayerRange`
- `SpawnRange`

## Test Command 🧪

```mcfunction
/easy_npc test spawn raw_npc ...
/easy_npc test spawn standard_npc ...
/easy_npc test spawn custom_npc ...
```

This command is intended for development and testing.
