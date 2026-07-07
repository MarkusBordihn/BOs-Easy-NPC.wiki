# Mod Integration 🔌

Easy NPC supports several useful mod integrations.
This page focuses on the built-in behavior that players, map makers, and modpack authors can use in
practice.

## Armourer's Workshop 🎭

Armourer's Workshop can be used to style NPCs with custom visuals.
This works best with humanoid-style NPCs.

![Armourer's Workshop](images/mod_integration/armourers_workshop_wand_of_style.png)

## Cobblemon ⚔️

Easy NPC includes built-in Cobblemon support.
When Cobblemon is installed, a Cobblemon NPC type becomes available and can be configured like
other NPCs.

### Cobblemon NPC 🐾

Choose the Cobblemon NPC type and then select a species in the model configuration.

![Cobblemon NPC setup](images/mod_integration/cobblemon_npc_setup.png)

Some species, especially large or heavily animated ones, may show small visual glitches because the
Cobblemon renderer has different assumptions than the normal Easy NPC pipeline.

### Common Cobblemon Actions

Examples used in dialog buttons or interaction actions:

- `/openstarterscreen @initiator`
- `/healpokemon @initiator`
- `/openpc` with `Execute as player`

![Cobblemon starter setup](images/mod_integration/cobblemon_yes_no_dialog_setup.png)
![Cobblemon starter dialog](images/mod_integration/cobblemon_yes_no_dialog.png)
![Cobblemon PC setup](images/mod_integration/cobblemon_open_pc_setup.png)
![Cobblemon PC](images/mod_integration/cobblemon_open_pc.png)

## Easy Model Entities 🧩

Easy NPC includes
built-in [Easy Model Entities](https://github.com/MarkusBordihn/BOs-Easy-Model-Entities) support.
When Easy Model Entities is installed, an Easy Model NPC type becomes available and can be
configured like other NPCs.

### Easy Model NPC 🧱

Spawn the Easy Model NPC with its spawn egg and then select a model profile in the model
configuration. The list includes all active entity profiles, including profiles added by data
packs. The search field filters by namespace and profile name.

After a `/reload` with changed data packs, the profile list updates automatically.

### Pose Support 🕺

Unlike Doppler and Cobblemon NPCs, Easy Model NPCs support the custom pose editor.
Enable `Experimental Features` in the main configuration screen to access the pose editor, which
allows per-part rotation, position, scale and visibility adjustments. Model parts are matched by
their canonical names (for example `head`, `body`, `left_arm`, `front_left_leg`, `tail`); parts
with custom names keep their automatic animation.

### Dedicated Servers 🌐

Entity profiles are loaded server-side from data packs. The model selection list is synced to the
client when the model configuration screen is opened, so no client-side data packs are required.
Clients still need the Easy Model Entities mod (and any resource packs providing models and
textures) to render the models.

## Epic Fight 🏹

Easy NPC includes built-in Epic Fight support when the mod is present.
This allows compatible NPCs to use Epic Fight combat behavior and animations.

![Easy NPC with Epic Fight](images/mod_integration/easy_npc_epic_fight.png)

## Daily Rewards 🎁

Daily Rewards can be opened through an action, usually with:

`/DailyRewards claim`

Use `Execute as player` for that kind of integration command.

![Daily Rewards](images/mod_integration/daily_rewards.png)

## Simple Quests 📘

Simple Quests can also be connected through action commands, for example:

- `/simplequests show`
- `/simplequests accept easy_npc:kill_example`

![Simple Quests](images/mod_integration/simple_quests.png)

## Carry On 🚫

Easy NPC entities should normally be blocked from pickup by Carry On.
If needed, extend the Carry On blacklist manually:

```toml
[blacklist]
forbiddenEntities = ["...", "easy_npc:*"]
```
