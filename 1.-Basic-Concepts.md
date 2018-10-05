# Zones
These are arbitrary block groups of the grid, blocks can be in multiple zones at the same time.
## Format
Add a line to a block's Custom Data:

`zones=zone1;zone2;zone3`

Zone names may contain any character except semi-colons.
## Why not just use normal block groups?
I originally planned to, but since it's currently not possible to hide Block Groups from the UI.
It's also cumbersome to add/remove blocks from an existing group, I found the Custom Data attribute to be far more flexible and easier to use.

# Functions
These are tags which instruct the Grid on how to treat the block in any given scenario.

By default the script will ignore any blocks which have no assigned function, with the exception of Light Blocks.
When a Light Block isn't assigned the `warnlight` function, it will be turned off when a state changes the attributes of other lights in the zone.

## Supported Functions
- `airlock`: Applies to **Doors**.
  - When a decompression state is detected, this door will be closed and disabled.
- `security`: Applies to **Doors**
  - When an intruder or battle stations state is detected, these doors will be closed.
- `siren`: Applies to **Sound Blocks**
  - When a state is detected which supports it, these blocks will play an appropriate sound.
- `doorsign`: Applies to **LCD Displays**
  - These are the corner/flat LCD panels normally placed above doors. When an alert state is detected, a short text representation will be displayed.
- `battle`: Applies to **LCD Displays**
  - These are large graphical displays which will have their content replaced with a warning graphic only during a Battle Stations state.
- `warnsign`: Applies to **LCD Displays**
  - Similar to `battle` but also displays a graphic during any state which supports it.
- `warnlight`: Applies to **Lights**
  - These lights will remain active during an alert state, and their color and blink patterns will adjust to match the most severe state.
- `lowpower`: Applies to any **Lights**, **Assemblers** and **Refineries**
  - These blocks will remain active during a low-power state, all others will be temporarily disabled.

# State Priorities
These are flags assigned to a block to announce to the block styler what condition the current block is in.
Each tick, all blocks in a zone are given styles depending on that zones test conditions and then styles are applied in order of priority.

## Pre-defined States
1. Self-Destruct
- If the `destruct` command is issued to the Ship State Manager, it will apply this state to every block with a function on the current grid, as well as all lights.
2. Decompression
- The block is in a zone which contains an Air Vent which cannot pressurize the atmosphere. This indicates a hull breach.
This state is not tested for in worlds where Air Tightness is disabled.
3. Intruder Alert
- The block is in a zone which contains has a sensor or turret which has detected a hostile entity.
4. Battle Stations
- If the `battle` command is issued to the Ship State Manager, it will apply this state to every block with a function on the current grid, as well as all lights.
5. Low Power
- Activated if the average remaining power in all discharging batteries on the current Grid drops below 10%.
- Has no effect if there are no batteries present.