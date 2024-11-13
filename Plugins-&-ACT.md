# FFXIV Hunt Plugins

This page describes the main Dalamud plugins and additional tools designed to enhance your FFXIV hunting experience. Each plugin offers unique features to streamline hunt tracking and collaboration.

## Plugins

### Scout Helper

**Description:**  
A Dalamud plugin for interacting with hunt scout trackers.

**Features:**

- Integrates with Bear Toolkit, Siren Hunts, and Turtle Scouter.
- Automatically pulls scouted marks from the Hunt Helper train recorder.
- Supports collaborative scouting with Turtle Scouter.

**Usage:**

- Use commands like `/scouth` or `/sch` to access the plugin and select sites to export to after recording marks with Hunt Helper.

[Scout Helper GitHub Page](https://github.com/dit-zy/scout-helper)

---

### Hunt Helper

**Description:**  
A plugin that provides additional features for organizing and tracking hunting information.

**Features:**

- Automatically records hunting marks using Train Recorder.
- Provides an interface for managing Hunt Trains, including flags and teleports.
- Accurate in-game live scouting maps and toast notifications.

**Usage:**

- `/hh` - Opens the main map window.
- `/hht` - Displays the hunt train window.
- `/hhr` - Opens spawn position recording.
- `/hhc` - Accesses the counter window.
- `/hhn` - Gets the next mob in the train with a flag for teleport.
- `/hh1` and `/hh2` - Opens map with preset sizes.

[Hunt Helper GitHub Page](https://github.com/img02/HuntHelper)

---

### FFXIV Coord Importer

**Description:**  
A plugin for importing and managing coordinates from scouting tools within FFXIV.

**Features:**

- Import coordinates directly into the game.
- Manage and organize imported locations for efficient use.

**Usage:**

- Use `/ci` to open the dialog box.
- Paste coordinates from supported sources.
- Click 'Import' to have the coordinates written to echo chat with a map link.

[FFXIV Coord Importer GitHub Page](https://github.com/zw3lf/ffxiv-coord-importer)

---

### Sonar

**Description:**  
Automatically send and receive hunt & fate relays.

**Features:**

- Relay your found hunt marks to Light Trains, Centurio Hunts, and other servers automatically.
- Receive relays from other players when they find hunt marks, directly to your in-game chat.

**Usage:**

- Use `/sonar` and `/sonarcfg` in-game after installing to customize and activate the plugin.

[Sonar Discord](https://discord.gg/K7y24Rr)

---

### ACT Triggers

**Description:**  
Be notified in-game when you stumble upon various marks, using only ACT and not any plugins.

**Triggers:**

- **A Realm Reborn**
[Triggers for A Realm Reborn](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/act-tracker/ffxiv-hunt-arr.xml)

- **Heavensward**
[Triggers for Heavensward](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/act-tracker/ffxiv-hunt-hw.xml)

- **Stormblood**
[Triggers for Stormblood](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/act-tracker/ffxiv-hunt-sb.xml)

- **Shadowbringers**
[Triggers for Shadowbringers](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/act-tracker/ffxiv-hunt-shb.xml)

- **Endwalker**
[Triggers for Endwalker](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/act-tracker/ffxiv-hunt-ew.xml)

- **Dawntrail**
[Triggers for Dawntrail](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/act-tracker/ffxiv-hunt-dt.xml)

**Usage:**  

- Copy the URL of the tracker you want to add.
- Open Advanced Combat Tracker (ACT) and go to the **Options** section.  
  ![ACT Opening](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/images/act_start.png?v13-11-2024)
- Navigate to the **XML Config Subscriptions** tab on the left side.  
  ![ACT XML Config Subscriptions](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/images/act_xml-sub.png?v13-11-2024)
- Paste the previously copied link into the **URL** field (1).
- Click the **Add/Edit** button (2) to add the tracker to the subscription list.  
  ![ACT Add Subscription](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/images/act_add-sub.png?v13-11-2024)
- As the final step, click the **Check Now** button (1) and confirm with **Yes** (2) to add the tracker.  
  ![ACT Add Subscription 2](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/images/act_add-sub-2.png?v13-11-2024)
- To verify everything is working correctly, go to the **Custom Triggers** (1) tab.
- Any tracker that is green (2) is activated and will notify you if you are near a Hunt.  
  ![ACT Custom Triggers](https://raw.githubusercontent.com/Light-Trains/Documentation/refs/heads/main/files/images/act_custom-triggers.png?v13-11-2024)

---

## Installation

1. Ensure Dalamud is installed within your FFXIV client.
2. Use the in-game `/xlplugins` command to install your desired plugin.
3. Check the commands and other resources provided in each plugin's repository to integrate them into your hunting setup.

## Contact

For further assistance, please reach out in our #tech channel, where some of the tool developers are available to help.