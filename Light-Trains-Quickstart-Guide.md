# Light Trains Quickstart Guide

Welcome to our Discord server! This guide will help you understand how to get started, manage roles, and participate in scouting and running trains.

## Roles

- **Joining the Server**: After joining, wait for a staff member to assign you either the **Light** or **Chaos** role.
- **Choosing Additional Roles**: Once you have your initial role, head over to the roles channel to pick additional roles like **scouter**, **conductor**, and choose a color!

## Locations Channel

### For Conductors

1. **Check Scheduling**: Before starting, ensure you have checked the scheduling.
2. **Access Locations**: Click one of the available links.
3. **Copy or Export Routes**: Use the "Copy Routes" or "Export" button, depending on the site, to access the marks.
4. **Use Coordinates**: Echo the coordinates in the game or refer to the Plugins/Macros documentation for easier methods.
5. **Cleanup**: Once done, delete the message corresponding to the server(s) you managed.

### For Scouts

1. **Track Mobs**: Use a tracker to record mob locations. A popular option is [Bear Toolkit](https://tracker.beartoolkit.com).
2. **Post Details**: Include the link, expansion, world, and FFA status (if applicable).  
   Example: `Bear <link> :7x: Raiden 36/36 FFA`
3. **Remove Embeds**: Clean up your messages by removing any embeds after posting.
4. **Despawn Management**: Delete your message if a mob despawns.

## Scouting Trains

**Expansion Abbreviations**:
- 7 or None: **DT** (Dawntrail)
- 6 or "l": **Endwalker**
- 5: **Shadowbringers**

### Commands

- `.sc`, `.scout (world) (expansion)`: Set a world to scouting status.
- `.scend`, `.scoutend (world) (expansion)`: Mark a world as scouted.
- `.speculate (server) (l = legacy)`: View server status, mob spawn times, Sonar info (supports DT or EW only).
- `.status (server) (l = legacy)`: View a table with server times (supports DT or EW only).
- `.scoutcancel (world) (expansion)`: Cancel scouting status.

## Shouting and Running Trains

Two main commands for shouting trains: `.sh` and `.msh`.

### Command Usage

- **Expansions**:  
  - 7 or None: **DT**
  - 6 or "l": **Endwalker**
  - 5: **Shadowbringers**
  
- **Worlds**: Use the full name or just the starting letter.

**Note**: Earlier expansions must be shouted manually on train Discords; the bot does not support these.

### Shout Commands

- `.sh (world) ("message") (expansion)`: Shouts your train with a 10-minute timer, automatically setting the world to running.  
  Automatically appends:  
  `[World] Hunt train starting (in 10 minutes) at <your message>`  
  `(Conductor: Discord Nickname)`

- `.msh ("message") (expansion)`: Shouts your train with a custom message. No timer is set automatically.  
  Automatically appends:  
  `(Conductor: Discord Nickname)`

After using `.sh` or `.msh`, a preview embed will appear. If correct, react with a check mark. A doggospin emoji indicates the message is sending. Your initial message will have a check mark once sent, and the preview will be deleted.

### Running Commands

- `.run (world)`: Sets your world to running status.
- `.end (world) (time)`: Ends your train. If no time is specified, it uses the current time (GMT/Server Time).
- `.cancel (world)`: Cancels a running train.

## Handling Mistakes

- **Do Not Delete Messages**: If something goes wrong, keep the messages for troubleshooting.
- **Use Commands**: Most issues can be resolved with `.end`, `.cancel`, or `.scoutcancel`.
- **Need Help?**: If you're unsure how to fix an issue, ping the `@Staff` role for assistance.