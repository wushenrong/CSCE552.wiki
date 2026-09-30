# Dungeon Dive

By: The Diggy Dungeoneers

Team Members: Keith Crase, Jonathan Grimes, Samuel Wu

<!-- TOC depthfrom:2 -->

- [1. Game Design Document](#1-game-design-document)
  - [1.1. Overview](#11-overview)
  - [1.2. Detailed Features and Mechanics](#12-detailed-features-and-mechanics)
    - [1.2.1. Interactions and Rules](#121-interactions-and-rules)
      - [1.2.1.1. Board](#1211-board)
      - [1.2.1.2. Tiles](#1212-tiles)
      - [1.2.1.3. Reward Modifiers](#1213-reward-modifiers)
      - [1.2.1.4. Boss Tile Modifiers](#1214-boss-tile-modifiers)
      - [1.2.1.5. Scoring and Points](#1215-scoring-and-points)
    - [1.2.2. Objectives](#122-objectives)
    - [1.2.3. Conflict](#123-conflict)
    - [1.2.4. Menus and Interfaces](#124-menus-and-interfaces)
      - [1.2.4.1. HUD](#1241-hud)
      - [1.2.4.2. Main Menu](#1242-main-menu)
      - [1.2.4.3. Settings](#1243-settings)
      - [1.2.4.4. Reward Selection](#1244-reward-selection)
      - [1.2.4.5. Lose Screen](#1245-lose-screen)
- [2. Technical Design Document](#2-technical-design-document)
  - [2.1. Game Engine](#21-game-engine)
  - [2.2. Other Software / Tools](#22-other-software--tools)
  - [2.3. Platform](#23-platform)
  - [2.4. Scenes State Diagram](#24-scenes-state-diagram)
  - [2.5. Scene List](#25-scene-list)
    - [2.5.1. Main Menu](#251-main-menu)
    - [2.5.2. Pause Menu](#252-pause-menu)
    - [2.5.3. Settings](#253-settings)
    - [2.5.4. Game Board](#254-game-board)
    - [2.5.5. Reward Selection](#255-reward-selection)
    - [2.5.6. Lose Screen](#256-lose-screen)
  - [2.6. Game Object / Component Design](#26-game-object--component-design)
    - [2.6.1. Main Menu](#261-main-menu)
    - [2.6.2. Settings](#262-settings)
    - [2.6.3. Game Board](#263-game-board)
  - [2.7. Game Object List](#27-game-object-list)
    - [2.7.1. Main Camera](#271-main-camera)
    - [2.7.2. Level Manager](#272-level-manager)
    - [2.7.3. Board](#273-board)
    - [2.7.4. Board Tile](#274-board-tile)
    - [2.7.5. Card](#275-card)
    - [2.7.6. Line Result Indicator](#276-line-result-indicator)
    - [2.7.7. Boss Display](#277-boss-display)
    - [2.7.8. Score Popup](#278-score-popup)
    - [2.7.9. Canvas (GUI)](#279-canvas-gui)
    - [2.7.10. Pause (GUI)](#2710-pause-gui)
    - [2.7.11. Lose Menu (GUI)](#2711-lose-menu-gui)
  - [2.8. Component List and Flow Chart](#28-component-list-and-flow-chart)
    - [2.8.1. UserInput](#281-userinput)
    - [2.8.2. MainMenuManager](#282-mainmenumanager)
    - [2.8.3. SettingsManager](#283-settingsmanager)
    - [2.8.4. LevelManager](#284-levelmanager)
    - [2.8.5. RewardsManager](#285-rewardsmanager)
    - [2.8.6. PauseManager](#286-pausemanager)
    - [2.8.7. RewardModifier](#287-rewardmodifier)
    - [2.8.8. BossModifier](#288-bossmodifier)
    - [2.8.9. Sprite2D (Provided)](#289-sprite2d-provided)
    - [2.8.10. AnimatedSprite2D (Provided)](#2810-animatedsprite2d-provided)
    - [2.8.11. Transform2D (Provided)](#2811-transform2d-provided)
    - [2.8.12. Camera2D (Provided)](#2812-camera2d-provided)
    - [2.8.13. AudioListener2D (Provided)](#2813-audiolistener2d-provided)
    - [2.8.14. AudioStreamProvider (Provided)](#2814-audiostreamprovider-provided)
    - [2.8.15. CanvasLayer (Provided)](#2815-canvaslayer-provided)
    - [2.8.16. Label (Provided)](#2816-label-provided)
    - [2.8.17. Image (Provided)](#2817-image-provided)
    - [2.8.18. Button (Provided)](#2818-button-provided)
  - [2.9. Art List](#29-art-list)
    - [2.9.1. Visual Assets](#291-visual-assets)
      - [2.9.1.1. Player Sprite](#2911-player-sprite)
      - [2.9.1.2. Card Sprites](#2912-card-sprites)
      - [2.9.1.3. Board Sprite](#2913-board-sprite)
      - [2.9.1.4. Tile Sprites](#2914-tile-sprites)
      - [2.9.1.5. Modifier Sprites](#2915-modifier-sprites)
      - [2.9.1.6. Boss Sprites](#2916-boss-sprites)
      - [2.9.1.7. Boss Tile Modifier Sprites](#2917-boss-tile-modifier-sprites)
      - [2.9.1.8. HUD Sprites](#2918-hud-sprites)
      - [2.9.1.9. Menu Button Sprites](#2919-menu-button-sprites)
      - [2.9.1.10. Game Board Background Sprite](#29110-game-board-background-sprite)
      - [2.9.1.11. Main Menu Background Sprite](#29111-main-menu-background-sprite)
      - [2.9.1.12. Rewards Background Sprite](#29112-rewards-background-sprite)
      - [2.9.1.13. Lose Menu Background Sprite](#29113-lose-menu-background-sprite)
      - [2.9.1.14. Text Font](#29114-text-font)
    - [2.9.2. Audio Assets](#292-audio-assets)
      - [2.9.2.1. Main Menu Music](#2921-main-menu-music)
      - [2.9.2.2. Game Board Music](#2922-game-board-music)
      - [2.9.2.3. Boss Music](#2923-boss-music)
      - [2.9.2.4. Lose Menu Music](#2924-lose-menu-music)
      - [2.9.2.5. Card Draw](#2925-card-draw)
      - [2.9.2.6. Card Place](#2926-card-place)
      - [2.9.2.7. Scoring](#2927-scoring)
- [3. Schedule](#3-schedule)

<!-- /TOC -->

## 1. Game Design Document

### 1.1. Overview

Dungeon Dive will be an exciting 2D poker squares rogue-like where the player uses cards from a standard 52 card deck to fill out a randomized 5-by-5 board to beat levels and compete for a high score. There are several randomized elements to force player strategy and adaptation like card power-ups, board modifiers, and boss effects. This game will play similar to Balatro and Slay the Spire with card powers and deck management.

<div align="center">
  <img width="597" height="335" alt="image" src="https://github.com/user-attachments/assets/4747915c-7945-4541-870a-dce016150562" />
  <p>Figure 1. Balatro</p>
</div>

<div align="center">
  <img width="600" height="280" alt="image" src="https://github.com/user-attachments/assets/45630660-2d76-4d1e-a161-82b7625d2ece" />
  <p>Figure 2. Slay the Spire</p>
</div>

### 1.2. Detailed Features and Mechanics

#### 1.2.1. Interactions and Rules

##### 1.2.1.1. Board

The board will be a 5-by-5 area with 25 tiles where users play cards from their hand and form poker hands. The board can have modifiers for rows, columns, or individual tiles.

<div align="center">
  <img width="194" height="208" alt="image" src="https://github.com/user-attachments/assets/68e4ac89-848b-4e4c-b9ab-bc0578e80cbb" />
  <p>Figure 3. Board Design</p>
</div>

##### 1.2.1.2. Tiles

Tiles are the areas on the board where the cards in a player's hand can be played. After modifiers are applied, a tile's score is taken into account for the row and column it is in. All tiles must be used in a round and only cards can be played in a tile.

##### 1.2.1.3. Reward Modifiers

Reward Modifiers grant positive bonuses to tiles, allowing the player to score much higher than a traditional game of poker square.

<div align="center">
  <img width="194" height="208" alt="Reward Modifier Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/reward_modifier_sketch.png" />
  <p>Figure 4. Reward Modifier Example.</p>
</div>

<div align="center">
  <img width="400" alt="Boss Hover Example Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/boss_HOVER_example_sketch.png" />
  <p>Figure 5. Boss Hover Example.</p>
</div>

##### 1.2.1.4. Boss Tile Modifiers

Boss Tile Modifiers are negative effects that inhibit or reduce the player's ability to score along the affected tiles.

<div align="center">
  <img width="400" alt="Boss Example Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/boss_example_sketch.png" />
  <p>Figure 6. Boss Example.</p>
</div>

<div align="center">
  <img width="400" alt="Boss Hover Example Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/boss_HOVER_example_sketch.png" />
  <p>Figure 7. Boss Hover Example.</p>
</div>

##### 1.2.1.5. Scoring and Points

Points are determined using ‘poker hand’ point tallying applied to columns and rows.

#### 1.2.2. Objectives

The main objective in the game will be to play out each round of poker square until the player is unable to successfully meet the point quota required to advance to the next round. Each progressive round will have a higher point quota the player must meet.

#### 1.2.3. Conflict

The player will need to carefully modify their deck with Reward Modifiers so they can continue to clear each successive round. Boss rounds will pose an extra challenge and can severely punish certain strategies.

#### 1.2.4. Menus and Interfaces

##### 1.2.4.1. HUD

The HUD or Heads up display will show all the important information such as current player reward modifiers, deck, board/tiles, current wave number, the round's point goal, the current points, the settings button, as well as a description for the next boss.

<div align="center">
  <img width="400" alt="Dungeon Dive Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/dungeon_dive_sketch.png" />
  <p>Figure 8. Dungeon Dive Sketch.</p>
</div>

##### 1.2.4.2. Main Menu

The main menu will feature the title of the game and buttons to start the game, go to the rules of the game, go to the game settings menu, or exit the program.

<div align="center">
<img width="400" alt="Main Menu Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/main_menu_sketch.png" />
<p>Figure 9. Main Menu Sketch.</p>
</div>

##### 1.2.4.3. Settings

The settings screen will feature sliders that allow the user to adjust in-game sound effects and the background music.

<div align="center">
<img width="400" alt="Settings Scene Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/setting_scene_sketch.png" />
<p>Figure 10. Settings Scene Sketch.</p>
</div>

##### 1.2.4.4. Reward Selection

This screen will appear after a successful round and will allow the player to choose one of three randomized Reward Modifiers to modify their deck. Each reward option will have a hover that aids in visualizing how tiles are modified.

<div align="center">
<img width="400" alt="Reward Modifier Hover Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/reward_modifierHOVER_sketch.png" />
<p>Figure 11. Reward Modifier Hover Example.</p>
</div>

##### 1.2.4.5. Lose Screen

When a player fails to meet the point quota to progress to the next round, they are presented with a screen with this information, the current round, their highest score amongst their rounds, and a button to return to the title screen.

<div align="center">
  <img width="400" alt="Loss Scene Sketch" src="https://github.com/wushenrong/CSCE552/blob/main/dungeon_dive/sketches/loss_scene_sketch.png" />
  <p>Figure 12. Loss Scene Sketch.</p>
</div>

## 2. Technical Design Document

### 2.1. Game Engine

We will be using Godot Engine to create this game. This open source, multiple platform engine will allow us to build a Windows executable. In addition, it also provides most of the necessary functionalities in the way of managers, game objects, and components.

### 2.2. Other Software / Tools

### 2.3. Platform

This game will be released as a Windows executable.

### 2.4. Scenes State Diagram

<div align="center">
  <img width="1225" height="980" alt="Scenes State Diagram" src="https://github.com/user-attachments/assets/b20d1ad3-ae96-49b0-9376-e5733901f853" />
  <p>Figure 13: Scene State Diagram</p>
</div>

### 2.5. Scene List

#### 2.5.1. Main Menu

<table>
  <tr>
    <th colspan="2">Scene01</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will provide the player with a way to start a new run, continue a saved run, view settings, and exit.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game Board WHEN Player presses "New Game" Button.<br>
      TO Game Board WHEN Player presses "Continue" Button.<br>
      TO Settings Menu WHEN Player presses "Settings" Button.<br>
      TO Exit WHEN Player presses "Exit" Button.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Main Menu Manager<br>
      Main Camera<br>
      Canvas
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The "Continue" button should only be available when a saved run exists.</td>
  </tr>
</table>

#### 2.5.2. Pause Menu

<table>
  <tr>
    <th colspan="2">Scene02</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will pause the current run and give the player a way to resume, view settings, or exit.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game Board WHEN Player presses "Back" Button.<br>
      TO Settings Menu WHEN Player presses "Settings" Button.<br>
      TO Exit WHEN Player presses "Exit" Button.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Pause (GUI)<br>
      Canvas<br>
      Main Camera
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Sets the time scale to 0 while open. Should be loaded on top of the Game Board so the current board and run data are not lost.</td>
  </tr>
</table>

#### 2.5.3. Settings

<table>
  <tr>
    <th colspan="2">Scene03</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will provide the player with a way to change game settings such as music and sound effect volume.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Pause Menu WHEN Player presses "Back" Button during a run.<br>
      TO Main Menu WHEN Player presses "Back" Button at the main menu.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Settings Menu Manager<br>
      Canvas<br>
      Main Camera
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The "Back" button returns to whichever menu opened Settings: the Pause Menu during a run, or the Main Menu otherwise.</td>
  </tr>
</table>

#### 2.5.4. Game Board

<table>
  <tr>
    <th colspan="2">Scene04</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will be the main gameplay scene, where the player places cards on the 25-tile board to build poker hands in each row and column and meet the point quota.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Pause Menu WHEN Player presses "Pause" Button.<br>
      TO Reward WHEN level is beaten.<br>
      TO Lose Menu WHEN Player fails to beat the level.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Level Manager<br>
      Board<br>
      Board Tile<br>
      Card<br>
      Line Result Indicator<br>
      Boss Display<br>
      Score Popup<br>
      Canvas<br>
      Main Camera
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The level is scored once all 25 tiles are filled. The level is beaten if the final score meets or exceeds the point quota. On boss levels, the Boss Manager applies the boss rule before cards are placed.</td>
  </tr>
</table>

#### 2.5.5. Reward Selection

<table>
  <tr>
    <th colspan="2">Scene05</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will let the player choose a reward, such as a card modifier after beating a level.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game Board WHEN Player chooses reward.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Reward Manager<br>
      Canvas<br>
      Main Camera
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The chosen reward is added to the player's deck slots and carries into the next level. The Level Manager must persist between scenes (DontDestroyOnLoad) so run data is kept.</td>
  </tr>
</table>

#### 2.5.6. Lose Screen

<table>
  <tr>
    <th colspan="2">Scene06</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will display the player's results when they fail to meet the point quota and return them to the Main Menu.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Main Menu WHEN Player presses "Main Menu" Button.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Lose Menu Manager<br>
      Lose Menu (GUI)<br>
      Canvas<br>
      Main Camera
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Shows the final score, the point total, and the level reached. Ends the current run.</td>
  </tr>
</table>

### 2.6. Game Object / Component Design

#### 2.6.1. Main Menu

<div align="center">
  <img width="1520" height="939" alt="Main Menu Component Design" src="https://github.com/user-attachments/assets/b9155ab6-97f3-4ed1-a407-795e9ac58ee8" />
  <p>Figure 14: Main Menu Component Design</p>
</div>

#### 2.6.2. Settings

<div align="center">
  <img width="1940" height="939" alt="Settings Component Design" src="https://github.com/user-attachments/assets/d1b2ce1e-7ca6-454f-b20d-b32b2da9e6ef" />
  <p>Figure 15: Settings Component Design</p>
</div>

#### 2.6.3. Game Board

<div align="center">
  <img width="920" height="710" alt="image" src="https://github.com/user-attachments/assets/53d06b0a-7947-4263-9bf3-14910b7bf30c" />
  <p>Figure 16: Game BoardDesign</p>
</div>

### 2.7. Game Object List

#### 2.7.1. Main Camera

<table>
  <tr><th colspan="3">Main Camera</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Renders the game board, cards, and GUI.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>MainCamera</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Camera2D<br>
      AudioListener2D<br>
      AudioStreamPlayer
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Canvas
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Orthographic camera sized so the full 5x5 board and next card preview fit on screen.</td></tr>
</table>

#### 2.7.2. Level Manager

<table>
  <tr><th colspan="3">Level Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will control the overall run: current ante, money, and changing between the round and boss phases.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>GameController</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Level Manager<br>
      Rewards Manager<br>
      Pause Game
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      n/a
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Single instance. Holds run data that carries over between rounds.</td></tr>
</table>

#### 2.7.3. Board

<table>
  <tr><th colspan="3">Board<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent the 5x5 game board.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      Board Tile (x25)<br>
      Line Result Indicator (x10)
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Board Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Spawns the 25 tiles and 10 line result indicators when the scene loads.</td></tr>
</table>

#### 2.7.4. Board Tile

<table>
  <tr><th colspan="3">Board Tile<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent one of the 25 spots where a card can be placed.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>Tile</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D<br>
      Sprite2D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Board</td></tr>
  <tr><td><b>Children</b></td><td>
      Card (once placed)
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Board Manager<br>
      Boss Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Stores its row and column index. Can be locked or changed by a boss rule.</td></tr>
</table>

#### 2.7.5. Card

<table>
  <tr><th colspan="3">Card<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent a playing card.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>Card</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D<br>
      Sprite2D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      n/a
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Rank, suit, and sprite come from CardData. Modifiers come from CardModifierData ScriptableObjects.</td></tr>
</table>

#### 2.7.6. Line Result Indicator

<table>
  <tr><th colspan="3">Line Result Indicator<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the hand type and score for one row or column after scoring.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D<br>
      Label
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Board</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Score Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>There are 10 instances: one at the end of each row and each column.</td></tr>
</table>

#### 2.7.7. Boss Display

<table>
  <tr><th colspan="3">Boss Display<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the current boss name, icon, target score, and rule.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D<br>
      Image<br>
      Label
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Boss Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Updated at the start of each boss round.</td></tr>
</table>

#### 2.7.8. Score Popup

<table>
  <tr><th colspan="3">Score Popup<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show floating text such as "+50 Chips" or "×2 Mult" during scoring.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D<br>
      Label
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Score Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Destroys itself after a short animation.</td></tr>
</table>

#### 2.7.9. Canvas (GUI)

<table>
  <tr><th colspan="3">Canvas</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be the Game Object providing GUI functionality.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      CanvasLayer<br>
      Transform2D<br>
      Label<br>
      Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      Pause Menu<br>
      Lose Menu<br>
      Rewards Menu<br>
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Main Camera<br>
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>This provides the GUI elements of the game.</td></tr>
</table>

#### 2.7.10. Pause (GUI)

<table>
  <tr><th colspan="3">Pause</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will act as the pause menu when the player pauses the game.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Image<br>
      Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Sets the time scale to 0 so the game loop will not update.</td></tr>
</table>

#### 2.7.11. Lose Menu (GUI)

<table>
  <tr><th colspan="3">Lose Menu</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will display when the player's final score is below the target score.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform2D<br>
      Image<br>
      Label<br>
      Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Level Manager<br>
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Contains button to return to Scene01 (Main Menu).</td></tr>
</table>

### 2.8. Component List and Flow Chart

#### 2.8.1. UserInput

<table>
  <tr><th colspan="2">UserInput</th></tr>
  <tr><td><b>Description</b></td><td>Will handle mouse input from the player for selecting cards, placing them on tiles, and pressing buttons.</td></tr>
  <tr><td><b>Requires</b></td><td>Camera2D<br>InputEvent</td></tr>
  <tr><td><b>Comments</b></td><td>Uses the Input and InputEvent system provided by the Game Engine. Input actions are set in the project's Input Map.</td></tr>
</table>

<div align="center">
  <img width="1387" height="1515" alt="UserInput Flowchart" src="https://github.com/user-attachments/assets/db67e666-4c18-47ff-9c94-466d2d69b405" />
  <p>Figure 16: UserInput Flowchart</p>
</div>

#### 2.8.2. MainMenuManager

<table>
  <tr><th colspan="2">MainMenuManager</th></tr>
  <tr><td><b>Description</b></td><td>Will handle the button presses for the Main Menu and move the player to the Game Board, Settings Menu, or exit the game.</td></tr>
  <tr><td><b>Requires</b></td><td>Button<br>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>The "Continue" button is only enabled when a saved run exists.</td></tr>
</table>

#### 2.8.3. SettingsManager

<table>
  <tr><th colspan="2">SettingsManager</th></tr>
  <tr><td><b>Description</b></td><td>Will handle the button presses for the Settings Menu and let the player change settings such as music and sound effect volume.</td></tr>
  <tr><td><b>Requires</b></td><td>Button<br>Label<br>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>The "Back" button returns to whichever menu opened Settings. Settings are saved so they carry over between play sessions.</td></tr>
</table>

#### 2.8.4. LevelManager

<table>
  <tr><th colspan="2">LevelManager</th></tr>
  <tr><td><b>Description</b></td><td>Will control a level on the Game Board: drawing cards, tracking placed cards, scoring the 5 rows and 5 columns, and checking the score against the point quota.</td></tr>
  <tr><td><b>Requires</b></td><td>UserInput<br>RewardModifier<br>BossModifier<br>Label</td></tr>
  <tr><td><b>Comments</b></td><td>Scoring happens once all 25 tiles are filled. Sends the player to the Rewards scene if the point quota is met, or the Lose Menu if it is not.</td></tr>
</table>

<div align="center">
  <img width="940" height="1465" alt="LevelManager Flowchart" src="https://github.com/user-attachments/assets/4eca341b-9098-4cf3-b4f2-8d321cd0fa17" />
  <p>Figure 16: LevelManager Flowchart</p>
</div>

#### 2.8.5. RewardsManager

<table>
  <tr><th colspan="2">RewardsManager</th></tr>
  <tr><td><b>Description</b></td><td>Will display the reward choices after a level is beaten and handle the player's selection.</td></tr>
  <tr><td><b>Requires</b></td><td>RewardModifier<br>Button<br>Label<br>Image</td></tr>
  <tr><td><b>Comments</b></td><td>The chosen reward is added to the player's run and carries into the next level. Returns the player to the Game Board after a reward is chosen.</td></tr>
</table>

#### 2.8.6. PauseManager

<table>
  <tr><th colspan="2">PauseManager</th></tr>
  <tr><td><b>Description</b></td><td>Will pause the game by pausing the scene tree, stopping the game loop. Unpausing resumes it. It will also show and hide the Pause Menu, which lets the player resume, open settings, or exit.</td></tr>
  <tr><td><b>Requires</b></td><td>Button<br>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>The Pause Menu's process mode must be set to "When Paused" so its buttons still work while the rest of the game is paused.</td></tr>
</table>

<div align="center">
  <img width="910" height="880" alt="PauseManager Flowchart" src="https://github.com/user-attachments/assets/e21293cb-e74d-4b73-841f-275933f12b29" />
  <p>Figure 16: PauseManager Flowchart</p>
</div>

#### 2.8.7. RewardModifier

<table>
  <tr><th colspan="2">RewardModifier</th></tr>
  <tr><td><b>Description</b></td><td>Will apply a card or board modifier effect during scoring, such as bonus points or a score multiplier.</td></tr>
  <tr><td><b>Requires</b></td><td>LevelManager<br>Sprite2D</td></tr>
  <tr><td><b>Comments</b></td><td>Each modifier's name, description, and effect are stored as a Resource so new modifiers can be created without writing new code.</td></tr>
</table>

#### 2.8.8. BossModifier

<table>
  <tr><th colspan="2">BossModifier</th></tr>
  <tr><td><b>Description</b></td><td>Will apply a boss tile rule to the board on boss levels, such as locking a tile or stopping a suit from scoring.</td></tr>
  <tr><td><b>Requires</b></td><td>LevelManager<br>Sprite2D</td></tr>
  <tr><td><b>Comments</b></td><td>Stored as a Resource like RewardModifier. Applied at the start of a boss level before any cards are placed.</td></tr>
</table>

#### 2.8.9. Sprite2D (Provided)

<table>
  <tr><th colspan="2">Sprite2D</th></tr>
  <tr><td><b>Description</b></td><td>Will display a 2D image for cards, tiles, the board, and modifiers.</td></tr>
  <tr><td><b>Requires</b></td><td>Transform2D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. The image is assigned in its "Texture" property.</td></tr>
</table>

#### 2.8.10. AnimatedSprite2D (Provided)

<table>
  <tr><th colspan="2">AnimatedSprite2D</th></tr>
  <tr><td><b>Description</b></td><td>Will display frame-by-frame animations, such as card effects or modifier auras.</td></tr>
  <tr><td><b>Requires</b></td><td>Transform2D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Animations are stored in a SpriteFrames resource.</td></tr>
</table>

#### 2.8.11. Transform2D (Provided)

<table>
  <tr><th colspan="2">Transform2D</th></tr>
  <tr><td><b>Description</b></td><td>Will be responsible for containing data related to position, rotation, and scale.</td></tr>
  <tr><td><b>Requires</b></td><td>N/A</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Built into every 2D node rather than added separately.</td></tr>
</table>

#### 2.8.12. Camera2D (Provided)

<table>
  <tr><th colspan="2">Camera2D</th></tr>
  <tr><td><b>Description</b></td><td>Will control which part of the 2D scene is shown on screen.</td></tr>
  <tr><td><b>Requires</b></td><td>Transform2D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Only one camera is active at a time. Sized so the full board fits on screen.</td></tr>
</table>

#### 2.8.13. AudioListener2D (Provided)

<table>
  <tr><th colspan="2">AudioListener2D</th></tr>
  <tr><td><b>Description</b></td><td>Will act as the "ear" that hears 2D sounds in the scene.</td></tr>
  <tr><td><b>Requires</b></td><td>Transform2D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. If none is set as current, the Game Engine uses the active Camera2D as the listener.</td></tr>
</table>

#### 2.8.14. AudioStreamProvider (Provided)

<table>
  <tr><th colspan="2">AudioStreamProvider</th></tr>
  <tr><td><b>Description</b></td><td>Will play audio files such as music and sound effects within the game.</td></tr>
  <tr><td><b>Requires</b></td><td>Audio File (AudioStream)<br>AudioListener2D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine as the AudioStreamPlayer (music and GUI sounds) and AudioStreamPlayer2D (positional sounds) nodes.</td></tr>
</table>

#### 2.8.15. CanvasLayer (Provided)

<table>
  <tr><th colspan="2">CanvasLayer</th></tr>
  <tr><td><b>Description</b></td><td>Will draw GUI elements on a separate layer above the game so they stay fixed on screen.</td></tr>
  <tr><td><b>Requires</b></td><td>N/A</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Holds the HUD and all menus.</td></tr>
</table>

#### 2.8.16. Label (Provided)

<table>
  <tr><th colspan="2">Label</th></tr>
  <tr><td><b>Description</b></td><td>Will display text such as the score, point quota, cards remaining, and menu titles.</td></tr>
  <tr><td><b>Requires</b></td><td>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.17. Image (Provided)

<table>
  <tr><th colspan="2">Image</th></tr>
  <tr><td><b>Description</b></td><td>Will display images in the GUI, such as menu backgrounds and icons.</td></tr>
  <tr><td><b>Requires</b></td><td>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine as the TextureRect node.</td></tr>
</table>

#### 2.8.18. Button (Provided)

<table>
  <tr><th colspan="2">Button</th></tr>
  <tr><td><b>Description</b></td><td>Will detect clicks and trigger actions such as New Game, Settings, Resume, and Exit.</td></tr>
  <tr><td><b>Requires</b></td><td>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Its "pressed" signal is connected to the manager scripts.</td></tr>
</table>

### 2.9. Art List

#### 2.9.1. Visual Assets

##### 2.9.1.1. Player Sprite

<table>
  <tr><th colspan="2">Player</th></tr>
  <tr><td><b>Description</b></td><td>This will be the character that represents the player.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>N/A</td></tr>
</table>

##### 2.9.1.2. Card Sprites

<table>
  <tr><th colspan="2">Cards</th></tr>
  <tr><td><b>Description</b></td><td>These will be the 52 playing card faces and a card back.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>All cards will be the same size so they fit the board tiles. Each rank and suit must be easy to read at a glance.</td></tr>
</table>

##### 2.9.1.3. Board Sprite

<table>
  <tr><th colspan="2">Board</th></tr>
  <tr><td><b>Description</b></td><td>This will be the 5x5 game board that the tiles sit on.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need space around the edges for the row and column scores.</td></tr>
</table>

##### 2.9.1.4. Tile Sprites

<table>
  <tr><th colspan="2">Tiles</th></tr>
  <tr><td><b>Description</b></td><td>These will be the 25 spots on the board where cards are placed.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Will need an empty, highlighted (when a card can be placed), and locked version.</td></tr>
</table>

##### 2.9.1.5. Modifier Sprites

<table>
  <tr><th colspan="2">RewardModifiers</th></tr>
  <tr><td><b>Description</b></td><td>These will be the icons for the card and board reward modifiers.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Each modifier will need its own icon so the player can tell them apart.</td></tr>
</table>

##### 2.9.1.6. Boss Sprites

<table>
  <tr><th colspan="2">Bosses</th></tr>
  <tr><td><b>Description</b></td><td>These will be the portraits that represent each boss.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Shown on the Game Board during boss levels.</td></tr>
</table>

##### 2.9.1.7. Boss Tile Modifier Sprites

<table>
  <tr><th colspan="2">BossTileModifiers</th></tr>
  <tr><td><b>Description</b></td><td>These will be the overlays that show which tiles are affected by a boss rule.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Must be clearly visible on top of both empty tiles and placed cards.</td></tr>
</table>

##### 2.9.1.8. HUD Sprites

<table>
  <tr><th colspan="2">HUD</th></tr>
  <tr><td><b>Description</b></td><td>These will be the panels behind the score, point quota, and cards remaining.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>N/A</td></tr>
</table>

##### 2.9.1.9. Menu Button Sprites

<table>
  <tr><th colspan="2">MenuButtons</th></tr>
  <tr><td><b>Description</b></td><td>These will be the buttons used in every menu.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Will need a normal, hover, and pressed version.</td></tr>
</table>

##### 2.9.1.10. Game Board Background Sprite

<table>
  <tr><th colspan="2">GameBoardBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background behind the board to help separate it from the play area.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.11. Main Menu Background Sprite

<table>
  <tr><th colspan="2">MainMenuBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background for the Main Menu.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.12. Rewards Background Sprite

<table>
  <tr><th colspan="2">RewardsBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background for the Rewards scene.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.13. Lose Menu Background Sprite

<table>
  <tr><th colspan="2">LoseMenuBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background for the Lose Menu.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.14. Text Font

<table>
  <tr><th colspan="2">Default Font (Provided)</th></tr>
  <tr><td><b>Description</b></td><td>This will be the standard font used throughout the game which will be provided by the Game Engine.</td></tr>
  <tr><td><b>Format</b></td><td>TTF</td></tr>
  <tr><td><b>Comments</b></td><td>N/A</td></tr>
</table>

#### 2.9.2. Audio Assets

##### 2.9.2.1. Main Menu Music

<table>
  <tr><th colspan="2">MainTheme</th></tr>
  <tr><td><b>Description</b></td><td>This will be the theme music that plays during the main menu and settings.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should sound relaxed, like a card table or casino lounge.</td></tr>
</table>

##### 2.9.2.2. Game Board Music

<table>
  <tr><th colspan="2">LevelTheme</th></tr>
  <tr><td><b>Description</b></td><td>This will be the theme song that plays during normal levels.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be calm enough that the player can focus on placing cards.</td></tr>
</table>

##### 2.9.2.3. Boss Music

<table>
  <tr><th colspan="2">BossTheme</th></tr>
  <tr><td><b>Description</b></td><td>This will be the theme song that plays during boss levels.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be more intense than the LevelTheme.</td></tr>
</table>

##### 2.9.2.4. Lose Menu Music

<table>
  <tr><th colspan="2">LoseMusic</th></tr>
  <tr><td><b>Description</b></td><td>This will be the theme song that plays over the Lose Menu.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be short and somber.</td></tr>
</table>

##### 2.9.2.5. Card Draw

<table>
  <tr><th colspan="2">CardDrawSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when a card is drawn from the deck.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be a quick card slide.</td></tr>
</table>

##### 2.9.2.6. Card Place

<table>
  <tr><th colspan="2">CardPlaceSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when a card is placed on a tile.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be a soft snap or tap.</td></tr>
</table>

##### 2.9.2.7. Scoring

<table>
  <tr><th colspan="2">ScoreSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when a row or column is scored.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 24-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be a "ding" or chip clink that rises in pitch for better hands.</td></tr>
</table>

## 3. Schedule

<table>
  <tr>
    <th>Week</th>
    <th>Team Tasks</th>
    <th>Programming Tasks</th>
    <th>Art Tasks</th>
    <th>Testing TODO</th>
  </tr>
  <tr>
    <td>Week00</td>
    <td>
      <ul>
        <li>Finish and Submit the Game Design Document</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Set up the Godot Project</li>
        <li>Create a Test Scene for putting together and testing Prefab GO’s.</li>
        <li>Game Board Scene
          <ul>
            <li>5x5 board layout</li>
            <li>Deck draw and shuffle system</li>
            <li>Card placement on empty tiles</li>
          </ul>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Concept Art
          <ul>
            <li>Player Sprite</li>
            <li>Board Sprite</li>
            <li>Tile Sprites</li>
            <li>Modifier Sprites</li>
            <li>Card Sprites</li>
          </ul>
        </li>
        <li>Card Draw SFX</li>
        <li>Card Place SFX</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Cards are drawn from the deck correctly.</li>
        <li>Cards can be placed on empty tiles.</li>
        <li>Cards cannot be placed on occupied tiles.</li>
        <li>Board is full after 25 cards are placed.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week01</td>
    <td>
      <ul>
        <li>Weekly Update 01</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Poker hand evaluation for rows and columns</li>
        <li>Scoring system (chips and mult)</li>
        <li>Point quota check when the board is full</li>
        <li>HUD for score, point quota, and cards remaining</li>
        <li>Reward modifier system (card and board modifiers)</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Finalize Sprites
          <ul>
            <li>Card Sprites</li>
            <li>Board Sprite</li>
            <li>Tile Sprites</li>
            <li>Modifier Sprites</li>
          </ul>
        </li>
        <li>Game Board Background Sprite</li>
        <li>HUD Sprites</li>
        <li>Scoring SFX</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Each poker hand is identified correctly.</li>
        <li>Row and column scores are calculated correctly.</li>
        <li>Score and point quota are displayed correctly.</li>
        <li>Reward modifiers apply the correct effects in the correct order.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week02<br>PROOF OF CONCEPT</td>
    <td>
      <ul>
        <li>Submit Proof of Concept</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Main Menu Scene</li>
        <li>Pause Menu Scene</li>
        <li>Settings Menu Scene</li>
        <li>Temporary Rewards and Lose Menu Scenes</li>
        <li>Transitions between all scenes</li>
        <li>Level progression and increasing point quota</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Main Menu Background Sprite</li>
        <li>Menu Button Sprites</li>
        <li>Main Menu Music</li>
        <li>Game Board Music</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Menu Systems</li>
        <li>Player can start a new game.</li>
        <li>Player can pause and resume the game.</li>
        <li>Player can beat a level.</li>
        <li>Player can lose a level.</li>
        <li>Point quota increases each level.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week03</td>
    <td>
      <ul>
        <li>Post Proof of Concept Meeting.</li>
        <li>Finalize Plans for the Final Release.</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Boss levels and boss tile modifiers</li>
        <li>Rewards Scene</li>
        <li>Lose Menu Scene</li>
        <li>Save and Continue system</li>
        <li>Settings (volume controls)</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Boss Sprites</li>
        <li>Boss Tile Modifier Sprites</li>
        <li>Rewards and Lose Menu Background Sprites</li>
        <li>Boss Music</li>
        <li>Lose Menu Music</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Boss tile modifiers apply correctly.</li>
        <li>Chosen rewards carry into the next level.</li>
        <li>Continue loads the saved run.</li>
        <li>Settings changes are saved and applied.</li>
        <li>Lose Menu returns the player to the Main Menu.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week04<br>FINAL RELEASE</td>
    <td>
      <ul>
        <li>Submit the Final Releases
          <ul>
            <li>Windows Executable</li>
            <li>Web GL Build</li>
          </ul>
        </li>
        <li>Submit the Postmortem</li>
        <li>Submit the Game Trailer</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Fix bugs and fine tune the game.</li>
        <li>Create the Final Builds
          <ul>
            <li>Windows Executable</li>
            <li>Web GL Build</li>
          </ul>
        </li>
        <li>Finish Post-Mortem</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Game Trailer</li>
        <li>Promotional Materials</li>
        <li>Finish Post-Mortem</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Balance point quotas, reward modifiers, and bosses.</li>
        <li>Play a full run from the Main Menu to the Lose Menu.</li>
        <li>Final builds run on Windows and in the browser.</li>
      </ul>
    </td>
  </tr>
</table>
