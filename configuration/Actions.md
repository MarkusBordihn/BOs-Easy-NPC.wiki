# Actions

Actions allows you create more interactive parts with your NPC even outside of this mod.
Some basic examples:

- `/say Hello, ...`
- `/give @initiator stone`
- `/scoreboard players add @initiator close 5`
- `/tp @initiator -28 63 399`

By default the action are locked with the user permission level.
Which mean that a standard user will not be able to use /give /tp and other related commands for higher permission levels.

## Action Options

The action options screen allows to define the following options for the action:

![Action Options screen](examples/actions/action_options.png)

With the `Execute as player` checkbox you can execute a command as the player who interacted with the NPC.
This is helpful for commands from other mods which require the player to be the executor.

With the `Debug` checkbox you can enable debug mode for the specific action.
This will produce a corresponding feedback in the log like script errors and others.

## Action Placeholders

The action text supports additional placeholders to allow more personalization for the action.

| Placeholder     | Description                         |
|-----------------|-------------------------------------|
| @npc            | Name of the NPC                     |
| @npc-uuid       | UUID of the NPC                     |
| @initiator      | Name of the initiator of the dialog |
| @initiator-uuid | UUID of the initiator of the dialog |

## NPC specific commands

It's possible to call commands which are only available for the NPC to allow more complex actions.
For example to open the trading screen over a dialog action use the following command and set the action to `Execute as player`:

`/easy_npc trading open @npc-uuid`

## Basic Actions

The basic action screen allows to define basic actions like:

- Player interacts with the NPC (without/with dialog)

![Basic Action Setup screen](examples/actions/basic_actions.png)

## Dialog Actions

The dialog action screen allows to define actions for each dialog entry like:

- Player opens dialog screen
- Player close the dialog screen
- Player select "Yes" from the "yes/no" dialog screen
- Player select "No" from the "yes/no" dialog screen

![Dialog Action Setup screen](examples/actions/dialog_actions.png)

## Distance Actions

The distance actions screen allows to define actions based of the distance of a player like:

- Player is near distance <= 16 Blocks
- Player is close distance <= 8 Blocks
- Player is very close distance <= 4 Blocks
- Player is in touch distance <= 1 Block

Every distance action will only be executed once as long the player is in range.
As soon the player is leaving the range the corresponding distance action could be re-triggered.

![Distance Action Setup screen](examples/actions/distancs_actions.png)
