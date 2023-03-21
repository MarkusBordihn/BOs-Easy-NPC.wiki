# NPC Skins

The NPC skins can be configured with the corresponding config screen.

## Default Skins

The default skins provides a list of default (built-in) skins for the NPCs.
Select a skin from the list to use it for the NPC.

![Default Skin](../examples/skins/default_skin.png)

## Player Skins

The player skins allows to use the skin of a player for the NPC.
This option is only available for humanoids NPCs.

Just enter the name of the player and click on the "Add" button to add the corresponding skin.
Please keep in mind that the skin of the player could change and so the skin of the NPC could change too.

![Player Skin](../examples/skins/player_skin.png)

## Remote URL Skins

The remote URL skins allows to use a remote URL for the skin of the NPC.
This option is available for all NPC types.

First you need to get the image URL of the skin image which could require to click on a additional button like "Image Link" or "Direct Link" to get the corresponding URL.

![Remote URL Image Link](../examples/skins/remote_url_image_link.png)

The URL should have a format similar like this: `https://www.example.org/uploads/skins/2019/06/09/kaworru-13064517.png?v538`

Copy and paste this URL it into the corresponding field in the config screen and click on the "Add" button to add the corresponding skin.

![Remote URL Skin](../examples/skins/remote_url_skin.png)

After the skin is processed you should see the corresponding skin in the config screen.
Easy NPC use a local cache to store the downloaded skins to reduce the load on the remote server.

## Custom Skins

Custom skins allows you to use locally stored skins for the NPCs.
Inside your Minecraft config folder you will find a folder called `easy_npc/skins` with a subfolder for each NPC type.

![Custom Skin Folder](../examples/skins/custom_skin_folder.png)

Place the corresponding skin into the correct subfolder and click on the `Reload Custom Textures` button to reload the skins.

Please keep in mind that all players on a server need to have the same skins in the same folder to see the correct skin for the NPCs.

![Custom Skin](../examples/skins/custom_skin.png)

Custom skins are ideal to use them with a mod pack to use and provide easily custom skin for the NPCs.
