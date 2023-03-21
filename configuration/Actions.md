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

![Action Options screen](../examples/actions/action_options.png)

With the `Execute as player` checkbox you can execute a command as the player who interacted with the NPC.
This is helpful for commands from other mods which require the player to be the executor.

With the `Debug` checkbox you can enable debug mode for the specific action.
This will produce a corresponding feedback in the log like script errors and others.

## Action Placeholders

The action text supports additional placeholders to allow more personalization for the action.

| Placeholder | Description                         |
| ----------- | ----------------------------------- |
| @npc        | Name of the NPC                     |
| @initiator  | Name of the initiator of the dialog |

## Basic Actions

The basic action screen allows to define basic actions like:

- Player interacts with the NPC (without/with dialog)

![Basic Action Setup screen](../examples/actions/basic_actions.png)

## Dialog Actions

The dialog action screen allows to define actions for each dialog entry like:

- Player opens dialog screen
- Player close the dialog screen
- Player select "Yes" from the "yes/no" dialog screen
- Player select "No" from the "yes/no" dialog screen

![Dialog Action Setup screen](../examples/actions/dialog_actions.png)
