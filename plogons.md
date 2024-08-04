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

- **A-Rank DT:**  
  `AddCombatant 03.*(?i)(Queen Hawk|Nechuciho|The Raintriller|Pkuucha|Rrax Yity'a|Starcrier|Yehehetoaua'pyo|Keheniheyamewi|Heshuala|Urna Variabilis|Sally The Sweeper|Cat's Eye):00:5A:0\d{1,4}:.*`
  
- **S-Rank EW:**  
  `<Trigger R="AddCombatant 03.*(?i)(Ophioneus|Narrow-Rift|Armstrong|Ruminator|Ker):00:5A:0\d{1,4}:.*" SD="S rank, $1" ST="3" CR="F" C="Endwalker Hunt" T="F" TN="" Ta="F" />`
  
- **SS-Rank Add EW:**  
  `<Trigger R="AddCombatant 03.*(?i)(Ker Shroud):00:5A:0\d{1,4}:.*" SD="SS rank add, $1" ST="3" CR="F" C="Endwalker Hunt" T="F" TN="" Ta="F" />`
  
- **A-Rank EW:**  
  `<Trigger R="AddCombatant 03.*(?i)(Hulder|Storsie|Yilan|Sugriva|Minerva|Aegeiros|Mousse Princess|Lunatender Queen|Arch-Eta|Fan Ail|Gurangatch|Petalodus):00:5A:0\d{1,4}:.*" SD="A rank, $1" ST="3" CR="F" C="Endwalker Hunt" T="F" TN="" Ta="F" />`
  
- **B-Rank EW:**  
  `<Trigger R="AddCombatant 03.*(?i)(Iravati|Vajrakumara|Genesis Rock|Daphnia Magna|Ü-u-ü-u|Green Archon|Warmonger|Emperor's Rose|Level Cheater|Oskh Rhei|Yumcax|Shockmaw):00:5A:0\d{1,4}:.*" SD="B Rank, $1" ST="3" CR="F" C="Endwalker Hunt" T="F" TN="" Ta="F" />`
  
- **Special Fate EW:**  
  `<Trigger R="AddCombatant 03.*(?i)(Daivadipa|Chi):00:5A:0\d{1,4}:.*" SD="Special Fate, $1" ST="3" CR="F" C="Endwalker Hunt" T="F" TN="" Ta="F" />`

**Usage:**  
Copy-paste the desired trigger in the bar and click add. ![Image](https://i.imgur.com/0AxWJnQ.png)

---

## Installation

1. Ensure Dalamud is installed within your FFXIV client.
2. Use the in-game `/xlplugins` command to install your desired plugin.
3. Check the commands and other resources provided in each plugin's repository to integrate them into your hunting setup.

## Contact

For further assistance, please reach out in our #tech channel, where some of the tool developers are available to help.