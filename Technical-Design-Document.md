# Game Engine
* **Godot** - We are using Godot because it provides the tools and features we need to develop our game effectively. Its simple interface and powerful game development tools allow our team to work efficiently and bring our project to life.
# Other Software / Tools
* **Git / GitHub** - Host and manage game files and assets to centralize workflow to one unified source
* **FL Studio** - Sound editing software to create music and sound effects
* **Aseprite** - Create and animate sprites
* **Blender** - Make Models
# Executable Platforms
The game will be released as a Windows Executable
# Scenes State Diagram


# Scene List
## Main Menu - Scene 00
| **Main Menu - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - |
| **Outgoing Transitions** | - TO Level 01 WHEN Player presses "Start" button <br>- TO Settings WHEN Player presses "Settings" button <br>- TO Exit WHEN Player presses "Exit" button|
| **Comments** | This is the first scene the player should see when entering the game |

## Level 01 Tutorial - Scene 01
| **Level 01 Tutorial - Scene 01** | **Descriptions** |
|---|---|
| **Objective** | - Tutorial level to teach controls and game mechanics <br> - **Player** will need to |
| **Outgoing Transitions** | - TO Level 02 WHEN |
| **Comments** | This scene will be similar to a Tutorial Level. It will teach the player the basic  mechanics and introduce the  |

## Settings - Scene 0
| **Settings - Scene 07** | **Descriptions** |
|---|---|
| **Objective** | - Allows the Player to change settings like volume <br> - Allows the Player to see the game controls |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button|
| **Comments** | N/A |


# Level Designs

## Level 01 Tutorial


# Game Objects / Component Diagrams
## Main Menu

# Game Object List

## Player (Prefab)
| **Player** | **Game Object** |
|---|---|
| **Group** | - Player  |
| **Required Nodes/Components** | - CharacterBody2D (Root Node) <br> - AnimatedSprite2D <br> - CollisionShape2D (To Collide with physics) <br> - Area2D (To Detect packages) <br> - AudioStreamPlayer2D|
| **Associated Game Objects** | - Package <br> - Level_Manager <br> - Hazard|
| **Comments** | - This player will be used in all Level Scenes  |

## Package (Prefab)
| **Package** | **Game Object** |
|---|---|
| **Group** | - packages  |
| **Required Nodes/Components** | - RigidBody2D (Root Node) <br> - AnimatedSprite2D <br> - CollisionShape2D(To Collide with physics) <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Player <br> - Level_Manager <br> - Hazard|
| **Comments** | - There will be many types of packages |

## Delivery_Zone (Prefab)
| **Delivery_Zone** | **Game Object** |
|---|---|
| **Group** | - Delivery_Zone  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Label <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Packages <br> - Level_Manager |
| **Comments** | - The location where the packages will be delivered <br> - The Label will display how many packages are required in the zone|

## Hazard (Prefab)
| **Hazard** | **Game Object** |
|---|---|
| **Group** | - Hazard  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Packages <br> - Level_Manager |
| **Comments** | - There are multiple hazards with differing sprite images and audio, but they all essentially do the same thing which is to manipulate the packages position |

## Pressure Plate (Prefab)
| **Pressure Plate** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Player <br> - Packages <br> - Level_Manager |
| **Comments** | - Detects if either the player or package is on top  |

## Lever (Prefab)
| **Lever** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Player <br> - Packages <br> - Level_Manager |
| **Comments** | - Can be pulled by collision by both the package and player  |


## Level_Manager
| **Level_Manager** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node (Root Node) <br> - Level_0# (The current Level) <br> - User_Interface <br> - Camera2D <br> - AudioStreamPlayer|
| **Associated Game Objects** | N/A |
| **Comments** | - This is the main node that everything will be played on - Will handle the swapping of Levels <br> - Will handle the camera movement <br> - Will handle the UI <br> - Will handle the background music |

## User_Interface
| **User_Interface** | **Game Object** |
|---|---|
| **Group** | - N/A |
| **Required Nodes/Components** | - CanvasLayer (Root Node) <br> - Main_Menu (GO) <br> - Settings_Menu (GO) <br> - Win_Menu (GO) <br> - Lose_Menu (GO) <br> - HUD (GO) |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will contain all User Interfaces of the game, like the menus |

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
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays game controls <br> - Allows the user to change the volume for sounds <br> - Has a back button to return to Main_Menu |

## HUD
| **HUD** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Label <br> - TextureProgressBar |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the HUD displaying the level objectives as well as the kicking meters |


## Level 01
| **Level 01** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node2D (Root Node) <br> - Player (GO) <br> - Package (GO) <br> - Delivery_Zone (GO) <br> - Hazard (GO) <br> - TileMap / TileMapLayer |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - Levels get increasingly difficult as the level increases <br> - Move on to next level when all packages delivered |



# Node/Component List

| **CharacterBody2D** | **Node** |
|---|---|
| **Description** | - Handles player movement and collisions with the level <br> - Will be used as the root node for the Player Game Object |
| **Comments** | - Provided by Godot |

| **RigidBody2D** | **Node** |
|---|---|
| **Description** | - Gives package physics <br> - Will be used as the root node for the Package Game Object |
| **Comments** | - Provided by Godot |

| **AnimatedSprite2D** | **Node** |
|---|---|
| **Description** | - Responsible for handling our animations for Game Objects |
| **Comments** | - Provided by Godot |

| **Sprite2D** | **Node** |
|---|---|
| **Description** | - Displays a 2D image <br> - Used for Delivery Zone |
| **Comments** | - Provided by Godot |

| **CollisionShape2D** | **Node** |
|---|---|
| **Description** | - Defines the character's collision boundaries and allows it to interact with other objects and the environment with engine physics |
| **Comments** | - Provided by Godot |

| **Area2D** | **Node** |
|---|---|
| **Description** | - Will be used to detect physics bodies entering or exiting. <br> - When the package is in kicking range <br> - When the package is in the delivery zone |
| **Comments** | - Provided by Godot |

| **Camera2D** | **Node** |
|---|---|
| **Description** | - Allows the player to view the game by following game objects in the scene <br> - Camera will follow the Player Game Object <br> - When Player kicks a package, while the package is in the air the camera will follow the package <br> - When package touches the ground, the camera will smoothly go back to following the player |
| **Comments** | - Provided by Godot |

| **Node** | **Node** |
|---|---|
| **Description** | - Base Node that's used to organize game objects <br> Root Node for Level_Manager |
| **Comments** | - Provided by Godot |

| **Node2D** | **Node** |
|---|---|
| **Description** | - A 2D Base Node with position, rotation, and scale that's used to organize game objects. <br> Root Node for each Level |
| **Comments** | - Provided by Godot |

| **TileMapLayer** | **Node** |
|---|---|
| **Description** | - Will be used to draw the levels <br> - Used by each Level |
| **Comments** | - Provided by Godot |

| **CanvasLayer** | **Node** |
|---|---|
| **Description** | - Puts all UI in front of the level <br> - Root node for User_Interface  |
| **Comments** | - Provided by Godot |

| **Control** | **Node** |
|---|---|
| **Description** | - Base node for UI panels <br> - Root node for all Menus and HUD  |
| **Comments** | - Provided by Godot |

| **Button** | **Node** |
|---|---|
| **Description** | - Clickable UI Element <br> - Used to press Play, Exit, Back... etc |
| **Comments** | - Provided by Godot |

| **Label** | **Node** |
|---|---|
| **Description** | - Displays text <br> - Used in all User_Interface Game Objects |
| **Comments** | - Provided by Godot |

| **TextureProgressBar (Subject to change)** | **Node** | 
|---|---|
| **Description** | - Displays a progress bar <br> - Used for kick-power |
| **Comments** | - Provided by Godot |

| **AudioStreamPlayer** | **Node** |
|---|---|
| **Description** | - Plays non-positional audio <br> - Used for background music and menu SFX |
| **Comments** | - Provided by Godot |

| **AudioStreamPlayer2D** | **Node** |
|---|---|
| **Description** | - Plays positional audio <br> - Used for in-game SFX  |
| **Comments** | - Provided by Godot |

# Art List

## Visual Assets

| TBD... | Details |
|---|---|
| **Description** | TBD... |
| **Format** | <Blender Model file> |
| **Animated Sequences** | TBD... |
| **Comments** | TBD... |
| **Concept Art** |  |

## Audio Assets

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
