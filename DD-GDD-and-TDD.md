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

#### 2.5.2. Settings

#### 2.5.3. Game Board

#### 2.5.4. Reward Selection

#### 2.5.5. Lose Screen

### 2.6. Game Object / Component Design

#### 2.6.1. Main Menu

#### 2.6.2. Settings

#### 2.6.3. Game Board

### 2.7. Game Object List

#### 2.7.1. Board
- Description:
- Tags:
- Required Components: 
- Related Game Objects:
- Comments: 
#### 2.7.2. Cards
- Description:
- Tags:
- Required Components: 
- Related Game Objects:
- Comments: 
#### 2.7.3. Board Modifier Aura
- Description:
- Tags:
- Required Components: 
- Related Game Objects:
- Comments: 
#### 2.7.4. Card Modifier Aura
- Description:
- Tags:
- Required Components: 
- Related Game Objects:
- Comments: 
#### 2.7.5. Deck
- Description:
- Tags:
- Required Components: 
- Related Game Objects:
- Comments: 
#### 2.7.6. Boss
- Description:
- Tags:
- Required Components: 
- Related Game Objects:
- Comments: 
#### 2.7.7. Main Menu Manager
- Description: Will handle button presses for the Main Menu and transition the player to the appropriate screne.
- Tags: Scene Manager
- Required Components: Main Menu Scene Manager
- Related Game Objects: GUI Buttons, Dungeon Dive, Settings
- Comments: 

#### 2.7.8. Lose Menu Manager
- Description: Will display the player's results when they fail to meet the point quota and will handle navigation back to the Main Menu.
- Tags: 
- Required Components:
- Comments:

#### 2.7.9. Settings Menu Manager
- Description:
- Tags: 
- Required Components:
- Comments:

### 2.8. Component List and Flow Chart

## 3. Schedule
