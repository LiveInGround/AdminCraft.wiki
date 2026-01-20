The `/tempban` command is used to temporarily exclude a player from the server during the specified time, preventing him from joining the it.

# Syntax
The correct syntax for the command is the following:

`/tempban <player> <duration> <(reason)>`

## Arguments
- `<player>` (mandatory): a single player to ban from the server. An offline player can be selected since AdminCraft 1.1.0.
- `<duration>` (mandatory): the duration of the sanction, under the duration format.
- `<(reason)>` (facultative): the reason of the ban, can contains spaces.

# History
Once the command is performed successfully, the sanction is stored into the player's sanction history as a `TEMPBAN` sanction.

# Changelogs
- v1.0.0: Added `/tempban`