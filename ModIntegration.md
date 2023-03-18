# 🗣 Easy NPC - Mod integration

## CarryOn

I added a basic block list for the CarryOn mod to exclude the NPC from being picked up.
If this is not working, please use the CarryOn config `carryon-server.toml` to add the NPCs to the block list instead.

```toml
[blacklist]
  ...
  #Entities that cannot be picked up
  forbiddenEntities = [..., "easy_npc:*"]
  ...
```

## Simple Quests

You can use the [Simple Quests](https://www.curseforge.com/minecraft/mc-mods/simple-quests) mod to create quests for the Easy NPCs.
The quests could be triggered over the action configuration screen of the Easy NPC.
