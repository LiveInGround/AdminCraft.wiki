The `/tempmute` command is used to temporarily prevent a player from sending message into the chat, and from using the configured commands.

# Syntax
The correct syntax for the command is the following:

`/tempmute <player> <duration> <(reason)>`

## Arguments
- `<player>` (mandatory): a single player to mute. An offline player can be selected since AdminCraft 1.1.0.
- `<duration>` (mandatory): the duration of the sanction, under the duration format.
- `<(reason)>` (facultative): the reason of the mute, can contains spaces.

# History
Once the command is performed successfully, the sanction is stored into the player's sanction history as a `TEMPMUTE` sanction.

# Changelogs
- v1.0.0: Added `/tempmute`