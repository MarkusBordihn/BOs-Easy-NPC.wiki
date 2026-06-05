# Easy NPC Test Guide 🧪

This guide helps you test the main Easy NPC features in a structured way.
It is written for testers, pack authors, and developers who want a reliable checklist.

## Step 1: Spawn a Test NPC

![Spawn NPC](images/npc/spawn_eggs.png)

1. Launch a clean test world.
2. Switch to Creative Mode.
3. Spawn at least one standard NPC, usually a `Humanoid NPC`.
4. If you test integrations, also spawn the relevant integration NPCs such as a Cobblemon NPC.

## Step 2: Open the NPC Editor

![Easy NPC Wand](images/items/easy_npc_wand.png)

1. Take the Easy NPC wand.
2. Right-click the NPC while sneaking.
3. Confirm that the main configuration screen opens.

![Configuration screen](images/configuration/main_configuration.png)

## Step 3: Check Basic Persistence

For each category:

1. Change a value
2. Save if needed
3. Reopen the screen
4. Reload the world if useful
5. Confirm the value still matches

## Step 4: Appearance Tests 🎨

Check at least:

- [Types](Types)
- [Skins](Skins)
- [CustomModels](CustomModels)
- [Equipment](Equipment)
- [Pose](Pose)
- [Position](Position)
- [Rotation](Rotation)
- [Scaling](Scaling)

Important checks:

- player skins render correctly
- custom skins reload correctly
- player heads render correctly in the head slot
- equipment visibility toggles behave correctly
- model changes do not break equipment, names, or hitbox feel

## Step 5: Interaction Tests 💬

Check at least:

- [Dialogs](Dialogs)
- [Trading](Trading)
- [Actions](Actions)
- [Objectives](Objectives)
- [Attributes](Attributes)

Important checks:

- default dialog opens correctly
- yes/no and advanced dialog buttons trigger the expected actions
- `On Interaction`, distance, dialog, and `On Trade` actions work
- per-offer trade actions only trigger for the intended trade
- remaining trade uses are shown correctly
- reset button and timed trade reset work

## Step 6: Presets and Commands 🧰

Check:

- [Preset](Preset)
- [Commands](Commands)
- [Permissions](Permissions)

Important checks:

- preset import/export still works
- `.npc.snbt` presets load correctly
- blocked features are removed or reduced when server rules require it
- debug commands use the correct names:
    - `/easy_npc debug core true`
    - `/easy_npc debug npc <NPC>`
    - `/easy_npc debug config true`
- if a name, skin, or scale change looks wrong on a server, compare the NPC state before and after
  the change with `/easy_npc debug npc <NPC>`

## Step 7: Resource Pack and Texture Checks 🖼️

If you test client customization, verify that overrides work for:

- dialog textures from [Dialogs](Dialogs)
- config screen backgrounds listed on [User Documentation](User-Documentation)

Important checks:

- resource pack overrides load without modifying the mod jar
- small, medium, and large dialog scenes all use the correct replacement texture

## Step 8: Integration Checks 🔌

If the relevant mods are installed, test:

- [ModIntegration](ModIntegration)

Important checks:

- Cobblemon NPC species selection updates correctly
- Epic Fight compatibility still works for supported NPCs
- action-based integrations open the correct third-party screens

## Recommended Final Checklist

- [User Documentation](User-Documentation)
- [Actions](Actions)
- [Dialogs](Dialogs)
- [Trading](Trading)
- [Equipment](Equipment)
- [Types](Types)
- [Preset](Preset)
- [Permissions](Permissions)
- [Debugging](Debugging)

## Reporting

When you find a bug, include:

- exact version and loader
- steps to reproduce
- the affected NPC type
- related preset or command if relevant
- `latest.log` or `debug.log` if useful
