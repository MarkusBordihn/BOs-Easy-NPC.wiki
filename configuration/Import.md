# Import

The import screen allows to import an NPC from a file, this is useful if you want to use an NPC from another world or if you want to use an NPC from another player.

## Format

The import format is the same as the export format, so you can use the export format to create your own NPCs.
It's using the NBT format to store the NPC data, so you can also use external tools to create or modify your own NPCs.

## Commands

You could also use the command `/easy_npc preset import <ResourceLocation>` to import an NPC world file.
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

You could also use the command `/easy_npc preset import` to import an NPC from a world file over a script or command block.
This is useful if you want to import an NPC from a world file without using the import screen or any existing NPC.

The world import screen overwrites the existing NPC, so it will not use the stored position of the NPC.

### Import to specific position

Its possible to provide additional positions for the import, this is useful if you want to import an NPC to a specific location.

You could use the command `/easy_npc preset import <ResourceLocation> <x> <y> <z>` to import an NPC world file to a specific location in the world. If you don't provide any position, the NPC will be imported to the current location or the stored location of the NPC.

### Import as new NPC

Its possible to import an NPC as new NPC, this is useful if you want to import an NPC from a world file without overwriting an existing NPC or if you want to have multiple NPCs with the same preset.

You could use the command `/easy_npc preset import_new <ResourceLocation> <x> <y> <z>` to import an NPC world file as new NPC. If you don't provide any position, the NPC will be imported to the current location or the stored location of the NPC.

### Import as new NPC with specific UUID

If you want to import an NPC with a specific UUID, you could use the command `/easy_npc preset import_new <ResourceLocation> <x> <y> <z> <UUID>` to import an NPC world file as new NPC with a specific UUID.

This is useful if you want to reference an NPC from a script or command block and you want to make sure that the NPC has a specific UUID instead of a random generated UUID.

## Custom Import

![Custom Import](examples/import/custom_import.png)

The custom import allows to import an NPC from a local file, this is useful if you want to share an NPC with other players or if you want to use an NPC from another player.

The custom import screen overwrites the existing NPC, so it will not use the stored position of the NPC.
