# Commands 📜✨

Although most settings can be configured through the user interface, several commands are available
for controlling NPCs. 🛠️ These commands can be used in dialogues, command blocks, or scripts,
allowing for more complex interactions and task automation. This also makes it possible to use NPCs
with other mods or plugins that can execute commands.

🔹 **Note**: Most commands require the NPC's UUID as the first argument.
Luckily, there's an autocomplete feature, so you don't need to memorize UUIDs - just target the NPC
to
get an autocomplete suggestion! 🤖💡

## Configuration Command ⚙️

Use `/easy_npc configure <NPC>` to open the configuration screen for a specific NPC.
This is a great way to fine-tune your NPC settings quickly! 📝

## Debug Command 🐛

The debug command toggles debug mode for NPCs, helping with troubleshooting. 🔧

➡️ See the [Debugging](Debugging.md) page for more details.

## Delete Command ❌

The delete command allows you to remove an NPC from the game:

```bash
/easy_npc delete <NPC>
```

💥 Use this carefully - it permanently deletes the NPC!

## Dialog Command 💬

Open a dialogue for a player with:

```bash
/easy_npc dialog open <NPC> <Player>
```

Open a specific dialogue entry:

```bash
/easy_npc dialog open <NPC> <Player> <DialogLabel>
```

Set a default dialogue with:

```bash
/easy_npc dialog set default <NPC> <DialogLabel>
```

➡️ Check out the [Dialogs](Dialogs.md) page for more details on creating engaging conversations.

## Equipment Command 🛡️

Equip your NPC with items using:

```bash
/easy_npc equipment set <NPC> <Slot> <Item>
```

Example: Equip a dragon head! 🐲

```bash
/easy_npc equipment set <NPC> armor.head minecraft:dragon_head
```

Or why not equip a bucket? 🪣

```bash
/easy_npc equipment set <NPC> armor.head minecraft:bucket
```

Remove an item from a slot:

```bash
/easy_npc equipment remove <NPC> <Slot>
```

Example: Remove the item from the head slot:

```bash
/easy_npc equipment remove <NPC_UUID> armor.head
```

➡️ For more details, visit the [Equipment](Equipment.md) page.

## Interact Command 🤝

Make an NPC interact with a block using:

```bash
/easy_npc interact <NPC> <Block Pos>
```

## Navigation Command 🧭

Reset NPC navigation:

```bash
/easy_npc navigation reset <NPC>
```

Set an NPC's home position:

```bash
/easy_npc navigation set home <NPC> <Block Pos>
```

Set an NPC's current position:

```bash
/easy_npc navigation set pos <NPC> <Block Pos>
```

## Name Command 🏷️

✨ **Since Version 6.x**

Manage NPC names, colors, and visibility settings.

Set NPC name:

```bash
/easy_npc name set <NPC> <Name>
```

Set name with color:

```bash
/easy_npc name set <NPC> <Name> <Color>
```

Set name with color and visibility:

```bash
/easy_npc name set <NPC> <Name> <Color> <Visibility>
```

Change name color only:

```bash
/easy_npc name color <NPC> <Color>
```

Change name visibility:

```bash
/easy_npc name visibility <NPC> <VisibilityType>
```

**Available colors:** `white`, `black`, `red`, `green`, `blue`, `yellow`, `gold`, `aqua`,
`dark_red`, etc.

**Visibility types:** `ALWAYS`, `NEVER`, `HOVER` (show only when looking at NPC)

**Examples:**

```bash
/easy_npc name set @e[type=easy_npc:humanoid,limit=1] "Merchant Bob" gold ALWAYS
/easy_npc name visibility @e[type=easy_npc:humanoid,limit=1] HOVER
```

## Objective Command 🎯

Manage NPC objectives with this command.

### Follow Objective 🐾

Make an NPC follow an entity:

```bash
/easy_npc objective <NPC> set follow entity <Entity>
```

Make an NPC follow its owner:

```bash
/easy_npc objective <NPC> set follow owner
```

Make an NPC follow a player:

```bash
/easy_npc objective <NPC> set follow player <Player>
```

Stop following:

```bash
/easy_npc objective <NPC> remove follow entity
/easy_npc objective <NPC> remove follow owner
/easy_npc objective <NPC> remove follow player
```

List current follow objectives:

```bash
/easy_npc objective <NPC> list follow
```

➡️ More info on [Objectives](Objectives.md).

## Owner Command 🏠

Manage the owner of an NPC.

Set an owner:

```bash
/easy_npc owner set <NPC> <Player>
```

Remove an owner:

```bash
/easy_npc owner remove <NPC>
```

List the owner:

```bash
/easy_npc owner get <NPC>
```

## Preset Command 🗂️

Import or export NPC presets easily.

➡️ More info on [Presets](Presets.md).

## Reload Command 🔄

✨ **Since Version 6.x**

Reload an NPC to refresh its configuration and data:

```bash
/easy_npc reload <NPC>
```

This command forces the NPC to reload its data, which can be useful for:

- Applying configuration changes
- Fixing rendering issues
- Refreshing NPC state

## Renderer Command 🎨

Set custom models for NPCs.

Use this to set a custom model:

```bash
/easy_npc render set entity <NPC> <EntityType>
```

Example: Render an NPC as a spider 🕷️:

```bash
/easy_npc render set entity <NPC> "minecraft:spider"
```

Revert to the default model:

```bash
/easy_npc render set type <NPC> DEFAULT
```

➡️ Visit [Custom Models](CustomModels.md) for more info.

## Respawn Command ♻️

Respawn an NPC with:

```bash
/easy_npc respawn <NPC>
```

## Scale Command 📏

✨ **Since Version 6.x**

Scale the entire NPC or individual body parts.

**Scale uniformly (all axes):**

```bash
/easy_npc scale <NPC> <ModelPart> <Scale>
```

**Scale with individual axis values:**

```bash
/easy_npc scale <NPC> <ModelPart> <X> <Y> <Z>
```

**Examples:**

Scale the entire NPC to 2x size:

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] root 2.0
```

Make the head larger:

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] head 1.5
```

Make arms longer (Y-axis):

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] left_arm 1.0 1.5 1.0
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] right_arm 1.0 1.5 1.0
```

**Available model parts:** `root`, `head`, `body`, `left_arm`, `right_arm`, `left_leg`, `right_leg`,
and more depending on the NPC model.

➡️ More info on [Scaling](Scaling.md).

## Sound Command 🔊

✨ **Since Version 6.x**

Set a default sound for an NPC:

```bash
/easy_npc sound set <NPC> <Sound Type> <ResourceLocation>
```

**Available sound types:** `HURT`, `DEATH`, `AMBIENT`, `STEP`

Example: Set a hurt sound:

```bash
/easy_npc sound set <NPC> HURT minecraft:entity.zombie.hurt
```

Example: Set ambient sound:

```bash
/easy_npc sound set <NPC> AMBIENT minecraft:entity.villager.ambient
```

## Spawner Command 🌟

✨ **Since Version 6.x**

Configure spawner block parameters:

```bash
/easy_npc spawner set <BlockPos> <Parameter> <Value>
```

**Available parameters:**

- `Delay` - Time between spawn attempts (ticks)
- `MinSpawnDelay` - Minimum delay before next spawn
- `MaxSpawnDelay` - Maximum delay before next spawn
- `SpawnCount` - Number of NPCs per activation
- `MaxNearbyEntities` - Maximum nearby entities allowed
- `RequiredPlayerRange` - Player detection range
- `SpawnRange` - Area around spawner for spawning

**Examples:**

```bash
/easy_npc spawner set ~0 ~-1 ~0 Delay 1200
/easy_npc spawner set ~0 ~-1 ~0 SpawnCount 2
/easy_npc spawner set ~0 ~-1 ~0 RequiredPlayerRange 32
```

➡️ More info on [Spawner](Spawner.md).

## Trading Command 💰

Manage NPC trading.

Reset trading offers:

```bash
/easy_npc trading reset <NPC>
```

Open the trading screen:

```bash
/easy_npc trading open <NPC> <Player>
```

➡️ For more on trading, see [Trading](Trading.md).

These commands help you take full control of your NPCs and create a richer gameplay experience! 🚀
