# Game Engine
* **Godot 4 (3D)** - We are using Godot because it provides the tools and features we need to develop our game effectively. Its simple interface and powerful game development tools allow our team to work efficiently and bring our project to life. The game is 3D.
# Other Software / Tools
* **Git / GitHub** - Host and manage game files and assets to centralize workflow to one unified source. The Godot project lives at the root of the game repository
* **FL Studio** - Sound editing software to create music and sound effects
* **Aseprite** - Create textures, UI and HUD art (including the rat sticker)
* **Blender** - Make Models
# Executable Platforms
The game will be released as a Windows Executable. Linux builds are used for testing only.
# Scenes State Diagram

```mermaid
stateDiagram-v2
    [*] --> MainMenu
    MainMenu --> Tutorial: Start
    MainMenu --> Settings: Settings
    MainMenu --> [*]: Exit
    Settings --> MainMenu: Back
    Tutorial --> Hideout: Enter sewage pipe
    Hideout --> LeftZone: Left pipe
    Hideout --> RightZone: Right pipe
    LeftZone --> Hideout: Zone complete
    RightZone --> Hideout: Zone complete
    Hideout --> FinalZone: Final pipe (Left and Right complete)
    FinalZone --> Hideout: Cheese taken (after finale cutscene)
    Hideout --> WinScreen: Touch cheese on table
    WinScreen --> Hideout: Continue playing
```

# Scene List
All gameplay areas are one big level. The scenes below are the areas of that map and can be loaded as separate Godot scenes inside the Level_Manager.

## Main Menu - Scene 00
| **Main Menu - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - Start the game, open settings, or exit |
| **Outgoing Transitions** | - TO Tutorial WHEN Player presses "Start" button <br>- TO Settings WHEN Player presses "Settings" button <br>- TO Exit WHEN Player presses "Exit" button|
| **Comments** | This is the first scene the player should see when entering the game |

## Tutorial - Scene 01
| **Tutorial - Scene 01** | **Descriptions** |
|---|---|
| **Objective** | - Teach movement, the crosshair, the command wheel, and the first commands (Follow, Stay, Bridge, Stack) <br> - Player finds and recruits the first rats and reaches the sewage pipe |
| **Outgoing Transitions** | - TO Hideout WHEN Player enters the sewage pipe |
| **Comments** | - Internal narration (dialogue box) gives the instructions <br> - In the lab. Built by Person A |

## Rat Hideout - Scene 02
| **Rat Hideout - Scene 02** | **Descriptions** |
|---|---|
| **Objective** | - Hub that connects all zones <br> - Shows progress (rat counter x/100, zone completion) <br> - Holds the cheese trophy table |
| **Outgoing Transitions** | - TO Left Zone WHEN Player enters the left pipe <br> - TO Right Zone WHEN Player enters the right pipe <br> - TO Final Zone WHEN Player enters the final pipe (sealed until Left and Right are complete) <br> - TO Win Screen WHEN Player touches the cheese on the table |
| **Comments** | - No puzzles <br> - Recruited rats loiter here <br> - Built by Person A |

## Left Zone - Scene 03
| **Left Zone - Scene 03** | **Descriptions** |
|---|---|
| **Objective** | - Solve the lab puzzles, recruit rats, open cages <br> - Complete the zone's last puzzle to open its gate |
| **Outgoing Transitions** | - TO Rat Hideout WHEN Player completes the zone and takes a pipe back |
| **Comments** | - Can be done before or after the Right Zone <br> - Built by Person B |

## Right Zone - Scene 04
| **Right Zone - Scene 04** | **Descriptions** |
|---|---|
| **Objective** | - Solve the lab puzzles, recruit rats, open cages <br> - Complete the zone's last puzzle to open its gate |
| **Outgoing Transitions** | - TO Rat Hideout WHEN Player completes the zone and takes a pipe back |
| **Comments** | - Can be done before or after the Left Zone <br> - Built by Person C |

## Final Zone - Scene 05
| **Final Zone - Scene 05** | **Descriptions** |
|---|---|
| **Objective** | - Final lab puzzles <br> - Reach the scientist, activate Ratazord, collect the cheese |
| **Outgoing Transitions** | - TO Rat Hideout WHEN Player touches the cheese (after the finale cutscene) |
| **Comments** | - Unlocked after the Left and Right Zones <br> - Ratazord requires 99 recruited rats <br> - Built by the whole team |

## Win Screen - Scene 06
| **Win Screen - Scene 06** | **Descriptions** |
|---|---|
| **Objective** | - Shows the player has completed the game |
| **Outgoing Transitions** | - TO Rat Hideout WHEN Player chooses to continue playing |
| **Comments** | - The cheese stays on the hideout table as a trophy |

## Settings - Scene 07
| **Settings - Scene 07** | **Descriptions** |
|---|---|
| **Objective** | - Allows the Player to change settings like volume <br> - Allows the Player to see the game controls |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button|
| **Comments** | N/A |


# Level Designs

## Tutorial
[image of Tutorial level layout here]

TBD. Needs one example of each of: a pressure plate (Stay), a high button (Stack), a spike gap (Bridge), a lever, a door, a cage with a key, and the command wheel.

## Left Zone
[image of Left Zone level layout here]

TBD.

## Right Zone
[image of Right Zone level layout here]

TBD.

## Final Zone
[image of Final Zone level layout here]

TBD. Ends with the scientist encounter and the Ratazord finale.

## Rat Distribution
[image of rat and cage placement map here]

There are 100 rats on the map. How many are free versus caged, and how many are in each area, is still **TBD** (suggested: about 30 free and 70 in about 10 cages, one key per cage). Constraint: 99 rats must be recruitable before the scientist, so rats must not be placed in areas the player cannot return to.


# Game Objects / Component Diagrams

## Main Menu
```mermaid
flowchart TD
    UI["User_Interface (CanvasLayer)"] --> MM["Main_Menu (Control)"]
    MM --> Title["Label (game title)"]
    MM --> Play["Button: Play"]
    MM --> Set["Button: Settings"]
    MM --> Exit["Button: Exit"]
    MM --> Music["AudioStreamPlayer (main theme)"]
```

## User_Interface
```mermaid
flowchart TD
    LM["Level_Manager (Node)"] --> Area["Current area (Node3D)"]
    LM --> UI["User_Interface (CanvasLayer)"]
    LM --> Music["AudioStreamPlayer"]
    UI --> MM["Main_Menu"]
    UI --> SM["Settings_Menu"]
    UI --> WM["Win_Menu"]
    UI --> HUD["HUD"]
    UI --> CW["Command_Wheel"]
    UI --> DB["Dialogue_Box"]
```

## Player
```mermaid
flowchart TD
    P["Player (CharacterBody3D)"] --> Mesh["MeshInstance3D (Rat King)"]
    P --> Anim["AnimationPlayer"]
    P --> Col["CollisionShape3D"]
    P --> Arm["SpringArm3D"]
    Arm --> Cam["Camera3D (third or first person)"]
    P --> Ray["RayCast3D (crosshair aim)"]
    P --> Aud["AudioStreamPlayer3D"]
```

## Rat and Rat_Manager
The Rat_Manager tracks the bank. Up to 5 rats are out at a time. Each Rat follows this state machine:

```mermaid
stateDiagram-v2
    [*] --> Idle: placed in world
    [*] --> Caged: placed in a cage
    Caged --> Banked: cage opened with a key
    Idle --> Follow: recruited, fewer than 5 out
    Idle --> Banked: recruited, 5 already out
    Banked --> Follow: a slot is free
    Follow --> Stay: Stay command
    Stay --> Follow: Follow command
    Follow --> Bridge: Bridge command
    Follow --> Stack: Stack command
    Bridge --> Follow: Follow command
    Stack --> Follow: Follow command
    Banked --> Vehicle: Vehicle command, 20 or more rats
    Banked --> Fist: Giant Fist command, 30 or more rats
    Vehicle --> Banked: ability ends
    Fist --> Banked: ability ends
    Follow --> Fainted: hazard
    Stay --> Fainted: hazard
    Bridge --> Fainted: hazard
    Stack --> Fainted: hazard
    Fainted --> Follow: after about 10 seconds
```

## Command_Wheel
```mermaid
flowchart TD
    CW["Command_Wheel (Control)"] --> BG["TextureRect (wheel background)"]
    CW --> S1["Slot: Follow"]
    CW --> S2["Slot: Stay"]
    CW --> S3["Slot: Bridge"]
    CW --> S4["Slot: Stack"]
    CW --> S5["Slot: Vehicle (20)"]
    CW --> S6["Slot: Giant Fist (30)"]
    CW --> S7["Slot: Ratazord (100)"]
    CW --> S8["Slot: ??? (locked)"]
    S5 --> L["Each slot: TextureRect icon + Label (rats required)"]
```

## Map Connections
```mermaid
flowchart LR
    T["Tutorial"] -->|"sewage pipe"| H(("Rat Hideout"))
    H <-->|"left pipe"| L["Left Zone"]
    H <-->|"right pipe"| R["Right Zone"]
    H <-->|"final pipe, sealed until Left and Right are complete"| F["Final Zone"]
    F -->|"cheese taken"| H
```

## Command Targeting
What happens when the player uses the command wheel:

```mermaid
flowchart TD
    A["Player opens the wheel (game pauses)"] --> B["Player picks an ability"]
    B --> C{"Enough rats for this ability?"}
    C -->|No| X["Greyed out, nothing happens"]
    C -->|Yes| D{"Crosshair on a rat?"}
    D -->|Yes| E["Apply to that one rat"]
    D -->|No| F["Apply to all rats out"]
    E --> G{"Big ability?"}
    F --> G
    G -->|Yes| H["Spawn extra rats from the bank, return them when it ends"]
    G -->|No| I["Done"]
```

## Ability Unlocking
```mermaid
flowchart LR
    Bank["Rat bank (xN)"] --> Free["Follow, Stay, Bridge, Stack: always available"]
    Bank -->|"20 or more"| V["Vehicle"]
    Bank -->|"30 or more"| Fi["Giant Fist"]
    Bank -->|"99 recruited, at the scientist"| Z["Ratazord"]
```

## Trigger and Door Logic
```mermaid
flowchart LR
    P["Pressure Plate (rats only, 1 to 5 rats)"] --> D
    B["Button (player only, timed 5 to 15 seconds)"] --> D
    Lv["Lever (player only, toggle)"] --> D
    D{"Door: are all 1 to 3 connected inputs active?"}
    D -->|Yes| O["Open"]
    D -->|No| C["Closed"]
```

## Finale Sequence
```mermaid
sequenceDiagram
    actor P as Player
    participant S as Scientist
    participant RM as Rat_Manager
    participant FR as Final Rat
    participant C as Cheese
    participant H as Rat Hideout
    P->>S: Walks up to the scientist (dialogue)
    P->>RM: Picks Ratazord (needs 99 rats)
    RM->>FR: Final rat runs to the player
    FR->>RM: Joins, bank is now 100
    RM->>RM: All rats merge into Ratazord (cutscene)
    RM->>S: Knocks the scientist aside
    P->>C: Touches the cheese, finale scene ends
    C->>H: Cheese appears on the hideout table
    P->>H: Touches the cheese on the table, win screen
```

# Game Object List

## Player (Prefab)
| **Player** | **Game Object** |
|---|---|
| **Group** | - Player  |
| **Required Nodes/Components** | - CharacterBody3D (Root Node) <br> - MeshInstance3D (Rat King model) <br> - AnimationPlayer <br> - CollisionShape3D <br> - Camera rig (SpringArm3D + Camera3D, third/first person) <br> - RayCast3D (crosshair aim) <br> - AudioStreamPlayer3D|
| **Associated Game Objects** | - Rat <br> - Level_Manager <br> - Hazard <br> - Button <br> - Lever <br> - Key|
| **Comments** | - Walks upright, jumps, mouse look <br> - Toggles first-person <br> - Interacts with Buttons and Levers (Player only) <br> - Used in all Level Scenes |

## Rat (Prefab)
| **Rat** | **Game Object** |
|---|---|
| **Group** | - rats  |
| **Required Nodes/Components** | - CharacterBody3D (Root Node) <br> - MeshInstance3D <br> - AnimationPlayer <br> - CollisionShape3D <br> - NavigationAgent3D <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Player <br> - Rat_Manager <br> - Hazard <br> - Pressure Plate <br> - Cage|
| **Comments** | - States: Idle (unrecruited), Follow, Stay, Bridge, Stack, Vehicle, Fist, Fainted <br> - On a hazard it faints, poofs, and rejoins the player after about 10 seconds |

## Rat_Manager
| **Rat_Manager** | **Game Object** |
|---|---|
| **Group** | - rats |
| **Required Nodes/Components** | - Node (Root Node) <br> - Script tracking the rat bank, up to 5 rats out, and ability unlocks |
| **Associated Game Objects** | - Rat <br> - Player <br> - HUD <br> - Command_Wheel |
| **Comments** | - Holds the bank count (shown as xN in the HUD) <br> - Up to 5 rats follow the player <br> - Big abilities spawn extra rats from the bank and return them afterward <br> - Applies commands to the aimed-at rat, or all rats out if none is aimed at |

## Command_Wheel
| **Command_Wheel** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - TextureRect per ability <br> - Label (required rat count) |
| **Associated Game Objects** | - Rat_Manager <br> - Level_Manager |
| **Comments** | - Pauses the game while open <br> - Shows all abilities, greyed out if the player does not have enough rats |

## Hazard (Prefab)
| **Hazard** | **Game Object** |
|---|---|
| **Group** | - Hazard  |
| **Required Nodes/Components** | - Area3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Rat <br> - Player <br> - Level_Manager |
| **Comments** | - Types: Spikes, Electrified Floor (both floor hazards, ignored while a rat vehicle carries the player), Laser <br> - Faints rats <br> - Knocks back the player only |

## Pressure Plate (Prefab)
| **Pressure Plate** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - Area3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - Label3D (required rat count) <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Rat <br> - Door <br> - Level_Manager |
| **Comments** | - Needs 1 to 5 rats on it (exported value) <br> - **Only rats activate it** <br> - Active while the count is met |

## Button (Prefab)
| **Button** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - StaticBody3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - Timer <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Player <br> - Door <br> - Level_Manager |
| **Comments** | - **Player only**, pressed with the interact key <br> - Active for a set time (5 to 15 seconds, exported value), then turns off <br> - Can be mounted on walls |

## Lever (Prefab)
| **Lever** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - StaticBody3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Player <br> - Door <br> - Level_Manager |
| **Comments** | - **Player only**, toggles on and off |

## Door (Prefab)
| **Door** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - AnimatableBody3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - AnimationPlayer <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Pressure Plate <br> - Button <br> - Lever <br> - Level_Manager |
| **Comments** | - Listens to 1 to 3 triggers and opens only when all are active <br> - Wired to its triggers with colored lights and a cable <br> - Zone gates are doors opened by the zone's last puzzle |

## Breakable Wall (Prefab)
| **Breakable Wall** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - StaticBody3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Rat_Manager (Giant Fist) |
| **Comments** | - Destroyed by the Giant Fist ability |

## Cage (Prefab)
| **Cage** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - StaticBody3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - Rat (GO) children <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Player <br> - Key <br> - Rat_Manager |
| **Comments** | - Holds a group of rats <br> - Opens when the player interacts with it while holding a key (uses up one key) |

## Key (Prefab)
| **Key** | **Game Object** |
|---|---|
| **Group** | - pickups  |
| **Required Nodes/Components** | - Area3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Player <br> - HUD <br> - Cage |
| **Comments** | - One type of key <br> - Increases the HUD key counter |

## Cheese (Prefab)
| **Cheese** | **Game Object** |
|---|---|
| **Group** | - goal  |
| **Required Nodes/Components** | - Area3D (Root Node) <br> - CollisionShape3D <br> - MeshInstance3D <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Player <br> - Level_Manager |
| **Comments** | - In the Final Zone, touching it ends the finale scene <br> - In the Rat Hideout, it sits on the table. Touching it shows the win screen. It stays there as a trophy |

## Scientist
| **Scientist** | **Game Object** |
|---|---|
| **Group** | - npc |
| **Required Nodes/Components** | - Node3D (Root Node) <br> - MeshInstance3D <br> - AnimationPlayer <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Level_Manager <br> - Ratazord |
| **Comments** | - Stationary, no AI <br> - Speaks as the lab announcer through the Dialogue_Box <br> - Guards the cheese in the finale, and is knocked aside by Ratazord |

## Ratazord
| **Ratazord** | **Game Object** |
|---|---|
| **Group** | - cutscene |
| **Required Nodes/Components** | - Node3D (Root Node) <br> - MultiMeshInstance3D (the merging rats) <br> - AnimationPlayer <br> - AudioStreamPlayer3D |
| **Associated Game Objects** | - Rat_Manager <br> - Scientist <br> - Level_Manager |
| **Comments** | - Scripted finale only, not playable <br> - 100 rats merge into a mech-type rat <br> - Needs 99 recruited rats before activation |

## Level_Manager
| **Level_Manager** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node (Root Node) <br> - Level_0# (The current area) <br> - User_Interface <br> - AudioStreamPlayer|
| **Associated Game Objects** | N/A |
| **Comments** | - This is the main node that everything will be played on <br> - Will handle moving between areas (pipes) <br> - Will handle the UI <br> - Will handle the background music <br> - Tracks zone completion for sealing and unsealing the final pipe |

## User_Interface
| **User_Interface** | **Game Object** |
|---|---|
| **Group** | - N/A |
| **Required Nodes/Components** | - CanvasLayer (Root Node) <br> - Main_Menu (GO) <br> - Settings_Menu (GO) <br> - Win_Menu (GO) <br> - HUD (GO) <br> - Command_Wheel (GO) <br> - Dialogue_Box (GO) |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will contain all User Interfaces of the game, like the menus <br> - No Lose menu, because nothing in the game can end the run |

## Main_Menu
| **Main_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays a Play Button, Settings Button, and Exit Button |

## Settings_Menu
| **Settings_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - HSlider (volume) <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays game controls <br> - Allows the user to change the volume for sounds <br> - Has a back button to return to Main_Menu |

## HUD
| **HUD** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - TextureRect (rat sticker) <br> - Label (rat multiplier, e.g. x20) <br> - Label (key counter) <br> - TextureRect (crosshair) |
| **Associated Game Objects** | - Rat_Manager <br> - Player <br> - Level_Manager |
| **Comments** | - Rat sticker is a photo-realistic image with an xN multiplier <br> - Shows the key counter and the crosshair |

## Dialogue_Box
| **Dialogue_Box** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - NinePatchRect (banner) <br> - TextureRect (speaker headshot, bottom-left, overlaps the banner) <br> - Label (speaker name tag, top-left of the banner) <br> - RichTextLabel (line of text) <br> - AudioStreamPlayer |
| **Associated Game Objects** | - Level_Manager <br> - Player <br> - Scientist |
| **Comments** | - Persona 3 Reload-inspired: wide banner at the bottom of the screen, large headshot overlapping the banner on the left, name tag, and text <br> - No advance arrow. Advance with a key press <br> - Text can appear one letter at a time with a blip sound <br> - Speakers are the Rat King (internal narration) and the Scientist (announcer) <br> - Triggered by scripted points in each area and in the finale <br> - Does not pause the game, except during the finale |

## Win_Menu
| **Win_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - Shown when the player touches the cheese on the hideout table <br> - Has a button to keep playing |

## Level 01 (Tutorial)
| **Level 01** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node3D (Root Node) <br> - Player (GO) <br> - Rat (GO) <br> - Pressure Plate, Button, Lever, Door (GO) <br> - Hazard (GO) <br> - GridMap or MeshInstance3D level geometry <br> - NavigationRegion3D |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - The other areas (Rat Hideout, Left, Right, Final) use the same structure |



# Node/Component List

| **CharacterBody3D** | **Node** |
|---|---|
| **Description** | - Handles movement and collisions with the level <br> - Root node for the Player and Rat Game Objects |
| **Comments** | - Provided by Godot |

| **StaticBody3D / AnimatableBody3D** | **Node** |
|---|---|
| **Description** | - Solid objects in the level <br> - Used for buttons, levers, walls, cages, and moving doors |
| **Comments** | - Provided by Godot |

| **MeshInstance3D** | **Node** |
|---|---|
| **Description** | - Displays a 3D model (low-poly models made in Blender) |
| **Comments** | - Provided by Godot |

| **MultiMeshInstance3D** | **Node** |
|---|---|
| **Description** | - Draws many copies of a mesh cheaply <br> - Used for the large crowd of rats in the Ratazord sequence |
| **Comments** | - Provided by Godot |

| **AnimationPlayer** | **Node** |
|---|---|
| **Description** | - Plays animations for models, doors, and the finale cutscene |
| **Comments** | - Provided by Godot |

| **CollisionShape3D** | **Node** |
|---|---|
| **Description** | - Defines collision boundaries and allows objects to interact with the environment with engine physics |
| **Comments** | - Provided by Godot |

| **Area3D** | **Node** |
|---|---|
| **Description** | - Detects bodies entering or exiting <br> - Used for pressure plates, hazards, key pickups, and the cheese |
| **Comments** | - Provided by Godot |

| **RayCast3D** | **Node** |
|---|---|
| **Description** | - Fires a ray from the center of the screen to find the rat under the crosshair |
| **Comments** | - Provided by Godot |

| **NavigationAgent3D / NavigationRegion3D** | **Node** |
|---|---|
| **Description** | - Lets rats path to the player and to commanded positions |
| **Comments** | - Provided by Godot |

| **SpringArm3D / Camera3D** | **Node** |
|---|---|
| **Description** | - Third-person over-the-shoulder camera that follows the Player <br> - Can switch to first-person with a key |
| **Comments** | - Provided by Godot |

| **Timer** | **Node** |
|---|---|
| **Description** | - Button active time <br> - Fainted rat rejoin delay (about 10 seconds) |
| **Comments** | - Provided by Godot |

| **Node** | **Node** |
|---|---|
| **Description** | - Base Node that's used to organize game objects <br> Root Node for Level_Manager and Rat_Manager |
| **Comments** | - Provided by Godot |

| **Node3D** | **Node** |
|---|---|
| **Description** | - A 3D Base Node with position, rotation, and scale that's used to organize game objects. <br> Root Node for each Level |
| **Comments** | - Provided by Godot |

| **GridMap** | **Node** |
|---|---|
| **Description** | - Can be used to build the lab levels from tiles <br> - Used by each Level (optional) |
| **Comments** | - Provided by Godot |

| **CanvasLayer** | **Node** |
|---|---|
| **Description** | - Puts all UI in front of the level <br> - Root node for User_Interface  |
| **Comments** | - Provided by Godot |

| **Control** | **Node** |
|---|---|
| **Description** | - Base node for UI panels <br> - Root node for all Menus, the HUD and the Command_Wheel  |
| **Comments** | - Provided by Godot |

| **Button** | **Node** |
|---|---|
| **Description** | - Clickable UI Element <br> - Used to press Play, Exit, Back... etc |
| **Comments** | - Provided by Godot |

| **Label / Label3D** | **Node** |
|---|---|
| **Description** | - Displays text <br> - Used in the User_Interface Game Objects and for the rat count on pressure plates |
| **Comments** | - Provided by Godot |

| **TextureRect** | **Node** |
|---|---|
| **Description** | - Displays an image in the UI <br> - Used for the HUD rat sticker, crosshair, and wheel icons |
| **Comments** | - Provided by Godot |

| **AudioStreamPlayer** | **Node** |
|---|---|
| **Description** | - Plays non-positional audio <br> - Used for background music and menu SFX |
| **Comments** | - Provided by Godot |

| **AudioStreamPlayer3D** | **Node** |
|---|---|
| **Description** | - Plays positional audio <br> - Used for in-game SFX  |
| **Comments** | - Provided by Godot |

# Art List

## Visual Assets
All 3D models are low-poly and made in Blender (exported as glTF/.glb for Godot). Textures, UI and HUD art are made in Aseprite. The only exception is the HUD rat sticker, which is a photo-realistic image.

### Characters

| Rat King | Details |
|---|---|
| **Description** | The player. A mutant rat that walks upright on two feet, wearing a suit and sunglasses |
| **Format** | Blender Model file (rigged) |
| **Animated Sequences** | Idle, walk, run, jump, land, press button / pull lever, open cage, knockback ("ow") from a hazard, command gesture, victory pose |
| **Comments** | Needs a first-person arms/hands view or a hidden head for the first-person camera. He will look like Tim Cheese AI brainrot except he will have a crown. |
| **Concept Art** | <img width="233" height="304" alt="image" src="https://github.com/user-attachments/assets/a83c2ba2-340b-4fd5-aa18-13b7825d4995" /> |

| Rat | Details |
|---|---|
| **Description** | The squad rat. Low-poly lab rat, shown in the world, in cages, and in the HUD as a photo-real sticker |
| **Format** | Blender Model file (rigged) |
| **Animated Sequences** | Idle, run, sit (Stay), recruited cheer, Bridge pose, Stack pose, Vehicle carry pose, Fist form and punch, faint, poof (disappear), rejoin (appear), Ratazord merge |
| **Comments** | There are up to 100 rats in the map, so keep the model very low-poly. Several color variants make the crowd look varied. Needs to work with `MultiMeshInstance3D` for the Ratazord finale |
| **Concept Art** | <img width="283" height="217" alt="image" src="https://github.com/user-attachments/assets/921e460f-9ee5-4102-bd94-522b120fa8ea" /> |

| Scientist | Details |
|---|---|
| **Description** | The scientist running the experiment. Guards the cheese in the finale. Also seen earlier through a window or on a monitor |
| **Format** | Blender Model file (rigged) |
| **Animated Sequences** | Idle, talking gesture, surprised reaction, knocked aside by Ratazord |
| **Comments** | Does not move around or fight |
| **Concept Art** | [image of Scientist concept art here] |

| Ratazord | Details |
|---|---|
| **Description** | Giant mech-type rat formed by all the rats merging together |
| **Format** | Blender Model file (rigged) plus the merging crowd of Rat models |
| **Animated Sequences** | Rats run together, merge into the mech, roar or pose, shove the scientist aside |
| **Comments** | Finale cutscene only. Not playable |
| **Concept Art** | [image of Ratazord concept art here] |

### Interactables and Pickups

| Asset | Description | Format | Animated Sequences | Concept Art |
|---|---|---|---|---|
| **Pressure Plate** | Floor plate with a number decal and fill dots that show how many rats are needed | Blender Model file | Press down, release, dots filling | [image of pressure plate here] |
| **Button** | Wall-mountable button with a timer glow | Blender Model file | Press, active glow draining, reset | [image of button here] |
| **Lever** | Player-only toggle | Blender Model file | Flip on, flip off | [image of lever here] |
| **Door / Gate** | Wired door. Variants: lab door, zone gate | Blender Model file | Open, close, flash when triggered | [image of doors and gates here] |
| **Wiring** | Color-matched cable and lights from a trigger to its door | Blender Model file, plus emissive texture | Light on, light draining, pulse | [image of wiring here] |
| **Breakable Wall** | Visibly cracked wall that Giant Fist breaks | Blender Model file, plus broken version or debris | Break apart | [image of breakable wall here] |
| **Cage** | Metal cage holding a group of rats | Blender Model file | Idle shake, open, door swings | [image of cage here] |
| **Key** | The one type of key | Blender Model file | Idle spin, pickup | [image of key here] |
| **Cheese** | The goal. Used in the Final Zone and on the Rat Hideout table | Blender Model file | Idle glow and spin |<img width="288" height="260" alt="image" src="https://github.com/user-attachments/assets/eae500ac-a037-4c5a-905b-cd004bbf23e5" />|
| **Rat Car (Vehicle)** | The rats carrying the player. Reuses the Rat model | Uses Rat animations | Carry loop | [image of Vehicle here] |

### Hazards

| Asset | Description | Format | Animated Sequences | Concept Art |
|---|---|---|---|---|
| **Spikes** | Floor spike pit. Floor hazard | Blender Model file | Idle, optional pop-up | [image of spikes here] |
| **Electrified Floor** | Floor panels with sparks. Floor hazard | Blender Model file, plus emissive texture | Spark loop | [image of electrified floor here] |
| **Laser** | Emitter and beam. Not stopped by the Vehicle | Blender Model file, plus beam material | Beam hum, on/off | [image of laser here] |

### Environment

| Asset | Description | Format | Comments | Concept Art |
|---|---|---|---|---|
| **Lab tile kit** | White tiles for floors, walls, ceilings, corners, doorways, windows | Blender Model files | Used with GridMap | [image of lab tile kit here] |
| **Lab props** | Tables, shelves, test chambers, cameras, monitors, vents, lights | Blender Model files | Fills the zones | [image of lab props here] |
| **Sewage pipe** | The pipe at the end of the Tutorial and the pipes in the hub that lead to each zone | Blender Model files | The final pipe has a sealed version | [image of sewage pipes here] |
| **Rat Hideout set** | The hub: nest decor, junk furniture, the cheese trophy table | Blender Model files | Different look from the clean lab | [image of Rat Hideout here] |
| **Zone themes** | Props that make the Left, Right, and Final Zones feel different | Blender Model files | TBD per zone | [image of each zone's look here] |
| **Textures** | Tile, metal, concrete, pipe, and cage textures | PNG from Aseprite | Keep a shared palette | [image of palette and textures here] |

### UI / HUD

| Asset | Description | Format | Concept Art |
|---|---|---|---|
| **Rat sticker** | Photo-realistic rat image with the xN multiplier | PNG | [image of rat sticker here] |
| **Key icon** | Key counter icon | PNG | [image of key icon here] |
| **Crosshair** | Center crosshair, plus a highlighted state when aimed at a rat | PNG | [image of crosshair here] |
| **Command wheel** | Wheel background, 8 ability icons (Follow, Stay, Bridge, Stack, Vehicle, Giant Fist, Ratazord, "???"), greyed-out and selected states, required rat count labels | PNG | [image of command wheel art here] |
| **Interact prompt** | "Press E" prompt for buttons, levers, cages | PNG | [image of interact prompt here] |
| **Main Menu** | Background, game logo, Play, Settings, Exit buttons | PNG | [image of main menu here] |
| **Settings Menu** | Background, volume sliders, controls list, Back button | PNG | [image of settings menu here] |
| **Win Screen** | Win message and Continue button | PNG | [image of win screen here] |
| **Dialogue box** | Banner inspired by Persona 3 Reload (banner color and style TBD), and name tag | PNG (9-slice) | [image of dialogue box here] |
| **Speaker headshots** | Large stylized bust-style headshots for the Rat King and the Scientist with an outline and a flat color backing, like Persona. Variants for expressions (neutral, surprised, smug) | PNG | [image of Rat King and Scientist headshots here] |

### Visual Effects

| Effect | Description | Format | Concept Art |
|---|---|---|---|
| **Poof** | Cloud when a rat faints and when it rejoins | Godot particles | [image of poof effect here] |
| **Sparks** | Electrified floor sparks | Godot particles | [image of sparks here] |
| **Laser beam** | Laser glow | Godot material | [image of laser beam here] |
| **Wall break** | Debris when the Giant Fist breaks a wall | Godot particles | [image of wall break effect here] |
| **Wire glow** | Light on, light draining, and trigger flash on doors | Emissive material | [image of wire glow here] |
| **Ratazord merge** | Glow as the rats combine | Godot particles | [image of merge effect here] |
| **Command wheel pause** | Dim or blur overlay when the wheel is open | Godot shader | [image of wheel pause overlay here] |

## Audio Assets

### Music

| Main theme | Details |
|---|---|
| **Description** | Main theme that plays during the main menu and settings |
| **Type** | Music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | TBD... |
| **Concept Art** |  |

| Level Theme | Details |
|---|---|
| **Description** | The basic level theme. |
| **Type** | music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | TBD... |
| **Concept Art** | TBD... |

| Rat Hideout Theme | Details |
|---|---|
| **Description** | Calmer, warmer track for the rat hideout, so it feels like a safe place compared to the lab |
| **Type** | Music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | Loops |
| **Concept Art** | N/A |

| Finale Theme | Details |
|---|---|
| **Description** | Builds up during the scientist encounter and peaks when Ratazord forms |
| **Type** | Music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | Plays in the Final Zone finale only |
| **Concept Art** | N/A |

| Win Jingle | Details |
|---|---|
| **Description** | Short celebration when the player touches the cheese on the hideout table |
| **Type** | Music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | Plays once with the win screen |
| **Concept Art** | N/A |

### Sound Effects
All sound effects are made in FL Studio. Format: WAV, 44.1 kHz, 16-bit.

| Group | Sounds |
|---|---|
| **Rat King** | Footsteps, jump, land, interact, knockback ("ow") |
| **Rats** | Squeaks (recruited, Follow, Stay), footsteps, faint, poof, rejoin, cage rattle |
| **Commands** | Wheel open, wheel close, hover and select, locked ability buzz, Bridge forming, Stack forming, Vehicle on and off, Giant Fist form and punch, Ratazord merge, stomp, shove |
| **Interactables** | Pressure plate press and release, button press, timer ticking in the last 3 seconds, lever flip, door open and close, cage open, key pickup, wall break |
| **Hazards** | Spikes, electric zap, laser hum |
| **Environment** | Lab ambience, hideout ambience, pipe travel |
| **UI** | Button hover, button click, menu back, win |

### Voice

| Voice | Details |
|---|---|
| **Description** | The Rat King's self-narration (tutorial instructions and comments on the surroundings) and the scientist's announcer lines |
| **Type** | Voice, or text-only (dialogue box) if there's no time to record |
| **Format** | WAV, 44.1 kHz, 16-bit |
| **Comments** | Line list is TBD. Needs the dialogue box either way, with a text blip sound |
| **Concept Art** | N/A |
