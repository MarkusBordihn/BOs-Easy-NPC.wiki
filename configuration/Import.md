# Import

The import screen allows to import an NPC from a file, this is useful if you want to use an NPC from another world or if you want to use an NPC from another player.

## Format

The import format is the same as the export format, so you can use the export format to create your own NPCs.
It's using the NBT format to store the NPC data, so you can also use external tools to create or modify your own NPCs.

## Commands

You could also use the command `/npc preset import <ResourceLocation>` to import an NPC world file.
Please keep in mind that only exported presets to the world file could be imported, so you can't import any local files over this command.

The command imports the NPC to the defined location and will not duplicate the NPC if it already exists.

## Default Import

![Default Import](examples/import/default_import.png)

The default import allows to import some example NPCs, this is useful if you want to quickly add some NPCs to your world.
They will be extended over time, so check back later for more examples.
These presets are also useful to have basic NCPs for testing.

The default import screen overwrites the existing NPC, so it will not use the stored position of the NPC.

## World Import

![World Import](examples/import/world_import.png)

The world import allows to import an NPC from a world file, this is useful if you want to use an NPC from another world or if you want to use an NPC from another player.

You could also use the command `/npc preset import` to import an NPC from a world file over a script or command block.
This is useful if you want to import an NPC from a world file without using the import screen or any existing NPC.

The world import screen overwrites the existing NPC, so it will not use the stored position of the NPC.

## Custom Import

![Custom Import](examples/import/custom_import.png)

The custom import allows to import an NPC from a local file, this is useful if you want to share an NPC with other players or if you want to use an NPC from another player.

The custom import screen overwrites the existing NPC, so it will not use the stored position of the NPC.
