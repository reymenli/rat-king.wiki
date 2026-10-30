# Overview

Rat King is a 3D puzzle-adventure with squad-commands and action RTS game. You're the Rat King and you have more brain cells than the average rat. You watch as your rat brothers and sisters disappear one by one on the daily. You with your massive intellect gather and command your fellow rats in order to escape from the "Lab". As you continue to go through each level, you find out more and more of what's actually happening and what your existence. 

This game will play similar to Portal 2 with the levels and lab theme, Llamalandia with it's squad-command and animal collecting mechanics, and the hit game Cheesecape by Yuppixx that brought us the Rat concept.

<img width="550" height="412" alt="image" src="https://github.com/user-attachments/assets/28b9e4e4-3090-4732-931d-64da04a4efca" />

[Portal](https://store.steampowered.com/app/400/Portal/)

<img width="856" height="563" alt="image" src="https://github.com/user-attachments/assets/717a39be-4041-4290-8ffc-f4dbfc3366b5" />

[Llamalandia](https://store.steampowered.com/app/2470990/Llamalandia/)


<img width="856" height="563" alt="image" src="https://github.com/user-attachments/assets/5d362d9e-5a83-4f2e-b079-17a7d05aaeae" />

[Cheescape](https://play.unity.com/en/games/fb477482-03fb-43ec-9aa2-a21ded7249bb/webgl-builds)


**Setting:** "Sterile Testing Environments unbeknownst to the rats." They are literally lab rats in a lab. They are being tested on without knowing it, which leads to the "disappearance" of rats.

**Rating target:** E. Rats never "die". They faint and then poof away (see Conflict).

**Art style:** Low-poly, stylized sterile lab (white tiles, bright colors on interactables). The HUD rat sticker is a photo-realistic image.

**Scope:** The full game ships by 12/11/26. One big map made of several areas, built by a team of three.

# Detailed Features and Mechanics

## Interactions and Rules
### Movement 
The player can move left, right, forwards, backwards, and jump. The player can rotate via mouse movements and player movement is based off where the player is facing. Certain commands like the "Rat Car" allows for unique car-like movement. 

The Rat King is a mutant rat that walks upright on two feet.

**Camera:** Third-person over-the-shoulder, similar to GTA V. A center crosshair is used to aim at rats. The mouse moves the camera. A key toggles first-person perspective.

### Commands
<img width="945" height="654" alt="image" src="https://github.com/user-attachments/assets/0357a95d-e507-4b64-97b0-b7da805d4a87" />

Image of command wheel with all abilities - Will look cleaner in actual build

Commands are chosen from a **radial command wheel**. The game **pauses** while the wheel is open. All abilities are visible on the wheel, and any ability the player does not have enough rats for is greyed out.

**Rats out vs. rat bank:** Up to **5 rats** physically follow the Rat King at a time. The HUD "xN" is the total **bank** of recruited rats. Big abilities temporarily spawn extra rats from the bank, then return them to it when the ability ends.

**Targeting:** A command used while the crosshair is on a rat applies to that one rat. A command used with no rat under the crosshair applies to all rats currently out. (Example: aim and use Stay on two different rats to hold down two pressure plates.)

| Ability | Rats Required | What it does |
|---|---|---|
| **Follow** | 0 | Selected rats follow the Rat King. Also the universal "release": it cancels Stay, Bridge and Stack |
| **Stay** | 0 | Selected rats stay put (useful for pressure plates) |
| **Bridge** | 0 | Rats form a bridge so the player can walk across a gap (for example over spikes). Fixed length |
| **Stack** | 0 | Rats stack on top of each other so the player can reach higher places, such as a high button. Fixed height |
| **Vehicle** ("Rat Car") | 20 | Rats carry the player like a hoverboard. Faster than walking and not hurt by floor hazards. Cannot fly or climb |
| **Giant Fist** | 30 | Aim at a breakable wall. The rats come together to form a fist and break it. Short scripted animation, then the rats return to the bank |
| **Ratazord** | 100 | Unlocked at the finale. The rats combine into a giant mech-type rat (see Story) |
| **TBD** | - | Locked "???" slot on the wheel |

<img width="329" height="366" alt="image" src="https://github.com/user-attachments/assets/f96df030-5ea7-44ac-a502-49db30908f16" />

Image of Rat "Stay" command on a pressure plate

<img width="999" height="502" alt="image" src="https://github.com/user-attachments/assets/c1b997d2-b812-458f-978c-82868f76b7d5" />

Image of Rat "Bridge" command across spikes / hazards

<img width="294" height="504" alt="image" src="https://github.com/user-attachments/assets/a186b006-9cfc-4590-bece-86d051da5ad0" />

Image of Rat "Stack" command to reach a high button

The Bridge and Stack abilities are always free. Vehicle, Giant Fist and Ratazord are gated by the number of rats recruited.

### Levels

The game is **one big level** made of connected areas. Every area is in the lab except the rat hideout.

1. **Tutorial** (lab). Teaches movement, the crosshair, and the commands. It ends at a sewage pipe.
2. **Rat Hideout** (hub). The player enters through the sewage pipe. Pipes lead back into the lab to the three zones. Recruited rats loiter here. The hub shows progress, and the final pipe stays sealed until the Left and Right zones are done. The cheese trophy table is here.
3. **Left Zone** (lab).
4. **Right Zone** (lab). Left and Right can be done in either order.
5. **Final Zone** (lab). Unlocked after Left and Right are complete. Ends at the scientist and the cheese.

After the final zone, the player returns to the hideout with the cheese.

**Interactables**

| Object | Used with | Behavior |
|---|---|---|
| **Pressure Plate** | Stay | Needs a set number of rats (1 to 5) standing on it, like an iron pressure plate in Minecraft. The requirement is shown on the plate. **Rats only. The player cannot activate it** |
| **Button** | Stack (when high on a wall) | Can be placed on walls. Activates for a set number of seconds (5 to 15, set per button), then turns off. **Player only** |
| **Lever** | None | A toggle (on/off). **Player only** |
| **Door / Gate** | None | Opens from one to three inputs (all must be active). Zone gates open from that zone's last puzzle |
| **Breakable Wall** | Giant Fist | Visibly cracked wall |
| **Cage** | Key | Holds a group of recruitable rats. Needs a key to open |
| **Key** | None | One type of key. Used up when opening a cage. A key counter is shown in the HUD |
| **Cheese** | None | Goal item |

**Wiring:** Every trigger is connected to its door by visible color-matched lights and a short cable. The door flashes when its trigger activates. While a button's timer runs, the wiring light drains.

**Recruiting rats:** Idle rats in the world join when the player aims at them and uses Follow. Rats locked in cages join when the cage is opened with a key. There are **100 rats** placed across the map, many of them grouped in cages.

## Objectives
Find and recruit all the rats, solve the lab puzzles in each zone, reach the scientist guarding the cheese, take the cheese, and bring it back to the rat hideout.

The player needs to have recruited **99 rats** (every rat except the last one, who is behind the scientist) to use Ratazord. The player can go back through the open map for missed rats. The hub shows an x/100 counter.

**Ending:**

1. The player finds the scientist guarding the cheese, with the final rat behind him.
2. The player activates Ratazord from the wheel.
3. The final rat runs over and becomes the 100th rat. The rats merge into Ratazord and knock the scientist out of the way (in-engine scripted cutscene).
4. The player touches the cheese. The scene ends.
5. The cheese appears on a table in the rat hideout. Touching it triggers the **win screen**.
6. The cheese stays on the table as a trophy so players can keep playing.

### Conflict
**Hazards:** Spikes, electrified floor, and lasers. A rat that touches a hazard **faints and poofs away**. About **10 seconds** later it rejoins the Rat King. The HUD rat count does not drop during this. Floor hazards (spikes, electrified floor) are crossed safely with the Vehicle. Lasers are not.

The Rat King cannot faint. If the King touches a hazard, they get a knockback and an "ow" animation. There is no reset or game-over.

The scientist is not a fighter. There is no combat in the game.

## Menus and Interfaces
### HUD

- A sticker-like, rat image with a multiplier next to it, for example **x20** if the player has recruited 20 rats.
- A **key counter**.
- A center **crosshair**.
- Command wheel (opened with a held key, pauses the game).
- **Dialogue box** (see below).


<img width="720" height="520" alt="HUD" src="https://github.com/user-attachments/assets/63d6a174-223b-42b8-98e3-d7eb7ddfdd43" />

Minimalistic HUD Design
White space is the game

<img width="720" height="520" alt="HUD (1)" src="https://github.com/user-attachments/assets/8aab2824-2ca4-4fef-bb8a-d72315c2b7a7" />

HUD with crowd-control command wheel
White space is the game


#### Dialogue Box

All story lines appear in a Persona 3 Reload-inspired dialogue box. 
Layout:
- A wide banner across the bottom of the screen. The game world stays visible behind it. 
- A large, stylized **headshot of the speaker** (the Rat King or the Scientist) sits at the bottom-left, overlapping the banner.
- A small **name tag** sits on the top-left corner of the banner, next to the headshot.
- The **line of text** is white and sits inside the banner.
- There is no advance arrow. The player presses a key to advance.

The Rat King's lines are translated to English and can be both internal narrations or speaking to fellow rats. The Scientist's lines are heard through the lab (announcer). The headshot changes with the speaker and their expression.

<img width="720" height="520" alt="image" src="https://github.com/user-attachments/assets/67ad2646-8c49-4760-8450-b97fb318c8a3" />

[Persona 3 Example](https://store.steampowered.com/app/2161700/Persona_3_Reload/)

<img width="720" height="500" alt="HUD (2)" src="https://github.com/user-attachments/assets/0c10b23c-7577-4ba6-8501-5f46e655f649" />

"Not the actual Rat King design, only used for reference. White space is the game"


### Main Menu

<img width="720" height="500" alt="HUD (3)" src="https://github.com/user-attachments/assets/5b272992-627f-4718-9cd8-99ea8e408947" />

Image of main menu mockup
Play, Settings, and Exit buttons.

### Settings

<img width="720" height="500" alt="HUD (4)" src="https://github.com/user-attachments/assets/6a8ad3a1-de95-4e58-8916-5cc5493f905e" />

Image of settings menu mockup

Volume and a list of the game controls. Back button to return to the Main Menu.

### Win Screen

<img width="720" height="500" alt="HUD (5)" src="https://github.com/user-attachments/assets/ef62e7b6-1ed9-44fa-81c8-82ef65d0215f" />

Image of win screen mockup here. White space is the game

Shown when the player touches the cheese on the hideout table. The player can then continue playing.

## Characters and Story
### Story

**The Rat King** (the player) is a mutant rat with a developed brain who narrates their own thoughts. This internal narration gives the tutorial instructions and comments on the surroundings. It is shown in the dialogue box with the Rat King's headshot and name.

**The Scientist** runs the experiment. They act as the lab announcer, speaking about the experiment on the rat. Their lines are shown in the dialogue box with the Scientist's headshot and name. They are only glimpsed before the end, for example through a window or on a monitor, and guard the cheese in the finale.

**The truth** (revealed in the finale): the Rat King already ate the cheese. The cheese is what turned them into a mutant rat, which is why the scientist is guarding it. Earlier narration only hints at this.

Story is delivered only through the Rat King's internal narration, the Scientist's lines, and a cutscene for the finale.