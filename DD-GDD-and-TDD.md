# Dungeon Dive

By: Keith Crase, Jonathan Grimes, Samuel Wu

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
    - [2.5.2. Settings](#252-settings)
    - [2.5.3. Game Board](#253-game-board)
    - [2.5.4. Reward Selection](#254-reward-selection)
    - [2.5.5. Lose Screen](#255-lose-screen)
  - [2.6. Game Object / Component Design](#26-game-object--component-design)
    - [2.6.1. Main Menu](#261-main-menu)
    - [2.6.2. Settings](#262-settings)
    - [2.6.3. Game Board](#263-game-board)
  - [2.7. Game Object List](#27-game-object-list)
    - [2.7.1. Board](#271-board)
    - [2.7.2. Cards](#272-cards)
    - [2.7.3. Board Modifier Aura](#273-board-modifier-aura)
    - [2.7.4. Card Modifier Aura](#274-card-modifier-aura)
    - [2.7.5. Deck](#275-deck)
    - [2.7.6. Boss](#276-boss)
    - [2.7.7. Main Menu Manager](#277-main-menu-manager)
    - [2.7.8. Lose Menu Manager](#278-lose-menu-manager)
    - [2.7.9. Settings Menu Manager](#279-settings-menu-manager)
  - [2.8. Component List and Flow Chart](#28-component-list-and-flow-chart)
- [3. Schedule](#3-schedule)

<!-- /TOC -->

## 1. Game Design Document

### 1.1. Overview

Dungeon Dive will be an exciting 2D poker squares rogue-like where the player uses cards from a standard 52 card deck to fill out a randomized 5-by-5 board to beat levels and compete for a high score. There are several randomized elements to force player strategy and adaptation like card power-ups, board modifiers, and boss effects. This game will play similar to Balatro and Slay the Spire with card powers and deck management.

### 1.2. Detailed Features and Mechanics

#### 1.2.1. Interactions and Rules

##### 1.2.1.1. Board

The board will be a 5-by-5 area with 25 tiles where users play cards from their hand and form poker hands. The board can have modifiers for rows, columns, or individual tiles.

<div align="center">
  <img width="194" height="208" alt="image" src="https://github.com/user-attachments/assets/68e4ac89-848b-4e4c-b9ab-bc0578e80cbb" />
  <p>Figure 1. Board Design</p>
</div>

##### 1.2.1.2. Tiles

Tiles are the areas on the board where the cards in a player's hand can be played. After modifiers are applied, a tile's score is taken into account for the row and column it is in. All tiles must be used in a round and only cards can be played in a tile.

##### 1.2.1.3. Reward Modifiers

Reward Modifiers grant positive bonuses to tiles, allowing the player to score much higher than a traditional game of poker square.

##### 1.2.1.4. Boss Tile Modifiers

Boss Tile Modifiers are negative effects that inhibit or reduce the player's ability to score along the affected tiles.

##### 1.2.1.5. Scoring and Points

#### 1.2.2. Objectives

The main objective in the game will be to play out each round of poker square until the player is unable to successfully meet the point quota required to advance to the next round. Each progressive round will have a higher point quota the player must meet.

#### 1.2.3. Conflict

The player will need to carefully modify their deck with Reward Modifiers so they can continue to clear each successive round. Boss rounds will pose an extra challenge and can severely punish certain strategies.

#### 1.2.4. Menus and Interfaces

##### 1.2.4.1. HUD

The HUD or Heads up display will show all the important information such as current player reward modifiers, deck, board/tiles, current wave number, the round's point goal, the current points, the settings button, as well as a description for the next boss.

##### 1.2.4.2. Main Menu
The main menu will feature the title of the game and buttons to start the game, go to the rules of the game, go to the game settings menu, or exit the program.

##### 1.2.4.3. Settings
The settings screen will feature sliders that allow the user to adjust in-game sound effects and the background music.

##### 1.2.4.4. Reward Selection
This screen will appear after a successful round and will allow the player to choose one of three randomized Reward Modifiers to modify their deck. Each reward option will have a hover that aids in visualizing how tiles are modified.

##### 1.2.4.5. Lose Screen
When a player fails to meet the point quota to progress to the next round, they are presented with a screen with this information, the current round, their highest score amongst their rounds, and a button to return to the title screen.

## 2. Technical Design Document

### 2.1. Game Engine

We will be using Godot Engine to create this game. This open source, multiple platform engine will allow us to build a Windows executable. In addition, it also provides most of the necessary functionalities in the way of managers, game objects, and components.

### 2.2. Other Software / Tools

### 2.3. Platform

This game will be released as a Windows executable.

### 2.4. Scenes State Diagram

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
      Canvas<br>
      Event System<br>
      Audio Manager
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The "Continue" button should only be available when a saved run exists. The Audio Manager is created here and persists between scenes.</td>
  </tr>
</table>

#### 2.5.2 Pause Menu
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
      UI Manager<br>
      Canvas<br>
      Event System<br>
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
      Audio Manager<br>
      Canvas<br>
      Event System<br>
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
      Game Manager<br>
      Round Manager<br>
      Deck Manager<br>
      Board Manager<br>
      Score Manager<br>
      Boss Manager<br>
      Modifier Manager<br>
      UI Manager<br>
      Board<br>
      Board Tile<br>
      Card<br>
      Line Result Indicator<br>
      Joker Slot Area<br>
      Joker<br>
      Next Card Preview<br>
      Boss Display<br>
      Score Popup<br>
      HUD<br>
      Canvas<br>
      Event System<br>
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
    <td>Will let the player choose a reward, such as a card modifier, board modifier, or joker, after beating a level.</td>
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
      Shop Manager<br>
      Shop Panel (GUI)<br>
      Shop Item<br>
      Modifier Manager<br>
      Deck Manager<br>
      Canvas<br>
      Event System<br>
      Main Camera
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The chosen reward is added to the player's deck or joker slots and carries into the next level. The Game Manager and Deck Manager must persist between scenes (DontDestroyOnLoad) so run data is kept.</td>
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
      Game Over (GUI)<br>
      Canvas<br>
      Event System<br>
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

#### 2.6.2. Settings

#### 2.6.3. Game Board

### 2.7. Game Object List

#### 2.7.1 Main Camera

<table>
  <tr><th colspan="3">Main Camera</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Renders the game board, cards, and GUI.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>MainCamera</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Camera<br>
      Audio Listener
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Canvas
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Orthographic camera sized so the full 5x5 board, joker area, and next card preview fit on screen.</td></tr>
</table>

#### 2.7.2 Event System

<table>
  <tr><th colspan="3">Event System</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Handles mouse and touch input for the GUI and card placement.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Event System<br>
      Standalone Input Module
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Canvas
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Required by Unity for GUI buttons to receive clicks.</td></tr>
</table>

#### 2.7.3 Game Manager

<table>
  <tr><th colspan="3">Game Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will control the overall run: current ante, money, and changing between the round, shop, and boss phases.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>GameController</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Game Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Round Manager<br>
      Deck Manager<br>
      Boss Manager<br>
      Shop Manager<br>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Single instance. Holds run data that carries over between rounds.</td></tr>
</table>

#### 2.7.4 Round Manager

<table>
  <tr><th colspan="3">Round Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will run a single round: draw a card, wait for the player to place it, and repeat until the board is full.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Round Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Deck Manager<br>
      Board Manager<br>
      Score Manager<br>
      Boss Manager<br>
      Game Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>The round ends when all 25 tiles are filled. The final score is compared against the boss/round target score.</td></tr>
</table>

#### 2.7.5 Deck Manager

<table>
  <tr><th colspan="3">Deck Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will hold the player's deck and handle shuffling, drawing, and discarding cards.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Deck Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Card<br>
      Next Card Preview<br>
      Round Manager<br>
      Shop Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>The deck persists across rounds so card modifiers bought in the shop stay on their cards.</td></tr>
</table>

#### 2.7.6 Board Manager

<table>
  <tr><th colspan="3">Board Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will track the 5x5 grid and which tiles are filled.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Board Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Board<br>
      Board Tile<br>
      Score Manager<br>
      Round Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Returns the 5 rows and 5 columns as 10 poker hands for scoring.</td></tr>
</table>

#### 2.7.7 Score Manager

<table>
  <tr><th colspan="3">Score Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will evaluate each 5-card hand and calculate the score.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Hand Evaluator (Script)<br>
      Score Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Board Manager<br>
      Joker Slot Area<br>
      Boss Manager<br>
      Line Result Indicator<br>
      Score Popup
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Score is chips × mult. Card modifiers are applied first, then jokers in slot order. Base chips and mult per hand type come from HandTypeData ScriptableObjects.</td></tr>
</table>

#### 2.7.8 Boss Manager

<table>
  <tr><th colspan="3">Boss Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will select the boss for the round and apply its rule.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Boss Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Boss Display<br>
      Board Manager<br>
      Score Manager<br>
      Game Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Boss rules (e.g. a locked tile or a suit that scores 0) are stored as BossData ScriptableObjects.</td></tr>
</table>

#### 2.7.9 Shop Manager

<table>
  <tr><th colspan="3">Shop Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will generate shop items between rounds and handle buying and selling.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Shop Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Shop Item<br>
      Shop Panel<br>
      Deck Manager<br>
      Joker Slot Area<br>
      Game Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Spends and refunds money stored in the Game Manager.</td></tr>
</table>

#### 2.7.10 UI Manager

<table>
  <tr><th colspan="3">UI Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will update the HUD and open and close GUI panels.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      UI Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Canvas<br>
      HUD<br>
      Pause<br>
      Shop Panel<br>
      Round Won<br>
      Game Over
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Other managers call the UI Manager instead of changing GUI elements directly.</td></tr>
</table>

#### 2.7.11 Audio Manager

<table>
  <tr><th colspan="3">Audio Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will play sound effects and music.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Audio Source<br>
      Audio Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Game Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Uses DontDestroyOnLoad so music continues between scenes.</td></tr>
</table>

#### 2.7.12 Board

<table>
  <tr><th colspan="3">Board<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent the 5x5 game board.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Board Layout (Script)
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

#### 2.7.13 Board Tile

<table>
  <tr><th colspan="3">Board Tile<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent one of the 25 spots where a card can be placed.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>Tile</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Sprite<br>
      Collider<br>
      Board Tile (Script)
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

#### 2.7.14 Card

<table>
  <tr><th colspan="3">Card<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent a playing card.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>Card</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Sprite<br>
      Collider<br>
      Card (Script)<br>
      Card Drag (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Next Card Preview / Board Tile</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Deck Manager<br>
      Score Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Rank, suit, and sprite come from CardData. Modifiers come from CardModifierData ScriptableObjects.</td></tr>
</table>

#### 2.7.15 Line Result Indicator

<table>
  <tr><th colspan="3">Line Result Indicator<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the hand type and score for one row or column after scoring.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Label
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

#### 2.7.16  Next Card Preview

<table>
  <tr><th colspan="3">Next Card Preview<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the card the player is currently placing and the number of cards left in the deck.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Sprite<br>
      GUI Label<br>
      Next Card Preview (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      Card
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Deck Manager<br>
      Round Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Receives a new card from the Deck Manager after each placement.</td></tr>
</table>

#### 2.7.17 Boss Display

<table>
  <tr><th colspan="3">Boss Display<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the current boss name, icon, target score, and rule.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Image<br>
      GUI Label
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

#### 2.7.18 Shop Item

<table>
  <tr><th colspan="3">Shop Item<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will represent an item for sale in the shop.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Image<br>
      GUI Label<br>
      GUI Button<br>
      Shop Item (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Shop Panel</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Shop Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Used for jokers, card modifiers, and card packs.</td></tr>
</table>

#### 2.7.19 Score Popup

<table>
  <tr><th colspan="3">Score Popup<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show floating text such as "+50 Chips" or "×2 Mult" during scoring.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Label<br>
      Score Popup (Script)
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

#### 2.7.20 Canvas (GUI)

<table>
  <tr><th colspan="3">Canvas</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be the Game Object providing GUI functionality.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Canvas<br>
      Rectangle Transform<br>
      Canvas Scaler<br>
      Graphic Raycaster
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      HUD<br>
      Pause<br>
      Shop Panel<br>
      Round Won<br>
      Game Over<br>
      Boss Display
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Main Camera<br>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>This provides the GUI elements of the game.</td></tr>
</table>

#### 2.7.21 HUD (GUI)

<table>
  <tr><th colspan="3">HUD</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will display the current score, target score, money, round, and deck count.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Label<br>
      GUI Image
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Visible during rounds.</td></tr>
</table>

#### 2.7.22 Pause (GUI)

<table>
  <tr><th colspan="3">Pause</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will act as the pause menu when the player pauses the game.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      GUI Image<br>
      GUI Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Sets the time scale to 0 so the game loop will not update.</td></tr>
</table>

#### 2.7.23 Shop Panel (GUI)

<table>
  <tr><th colspan="3">Shop Panel</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will display the shop between rounds.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Image<br>
      GUI Label<br>
      GUI Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      Shop Item
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Shop Manager<br>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Contains a button to continue to the next round.</td></tr>
</table>

### 2.7.24 Round Won (GUI)

<table>
  <tr><th colspan="3">Round Won</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will display the round results when the player reaches the target score.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Image<br>
      GUI Label<br>
      GUI Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Game Manager<br>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Shows the final score and money earned. The continue button opens the shop.</td></tr>
</table>

#### 2.7.25 Game Over (GUI)

<table>
  <tr><th colspan="3">Game Over</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will display when the player's final score is below the target score.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Rect Transform<br>
      GUI Image<br>
      GUI Label<br>
      GUI Button
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Canvas</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Game Manager<br>
      UI Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Contains buttons to retry or return to Scene01 (Main Menu).</td></tr>
</table>

#### 2.7.26 Modifier Manager

<table>
  <tr><th colspan="3">Modifier Manager</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will track all active card and board modifier auras and apply, update, and remove them.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Transform<br>
      Modifier Manager (Script)
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>n/a</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Card<br>
      Board<br>
      Board Tile<br>
      Joker<br>
      Score Manager<br>
      Shop Manager<br>
      Deck Manager
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Modifier effects are stored as ScriptableObjects. The Score Manager asks the Modifier Manager for active modifiers during scoring.</td></tr>
</table>

### 2.8. Component List and Flow Chart

## 3. Schedule
