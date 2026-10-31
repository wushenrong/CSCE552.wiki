# Hole Lotta Trouble

By: The Diggy Dungeoneers

Team Members: Keith Crase, Jonathan Grimes, Samuel Wu

<!-- TOC depthfrom:2 -->

- [1. Game Design Document](#1-game-design-document)
  - [1.1. Overview](#11-overview)
  - [1.2. Detailed Features and Mechanics](#12-detailed-features-and-mechanics)
    - [1.2.1. Interactions and Rules](#121-interactions-and-rules)
      - [1.2.1.1. Holes](#1211-holes)
      - [1.2.1.2. Hole Growth](#1212-hole-growth)
      - [1.2.1.3. Filling Holes](#1213-filling-holes)
      - [1.2.1.4. Items and Tools](#1214-items-and-tools)
      - [1.2.1.5. Hazards](#1215-hazards)
      - [1.2.1.6. Player Health and Respawning](#1216-player-health-and-respawning)
      - [1.2.1.7. Physics](#1217-physics)
      - [1.2.1.8. Interacting](#1218-interacting)
      - [1.2.1.9. Shop](#1219-shop)
      - [1.2.1.10. Machines](#12110-machines)
      - [1.2.1.11. Inventory](#12111-inventory)
      - [1.2.1.12. Pausing](#12112-pausing)
    - [1.2.2. Objectives](#122-objectives)
    - [1.2.3. Conflict](#123-conflict)
    - [1.2.4. Menus and Interfaces](#124-menus-and-interfaces)
      - [1.2.4.1. HUD](#1241-hud)
      - [1.2.4.2. Loading Screen](#1242-loading-screen)
      - [1.2.4.3. Main Menu](#1243-main-menu)
      - [1.2.4.4. Pause Menu](#1244-pause-menu)
      - [1.2.4.5. Settings](#1245-settings)
      - [1.2.4.6. Shop Menu](#1246-shop-menu)
      - [1.2.4.7. Machine Menu](#1247-machine-menu)
      - [1.2.4.8. Inventory Menu](#1248-inventory-menu)
      - [1.2.4.9. Lose Screen](#1249-lose-screen)
- [2. Technical Design Document](#2-technical-design-document)
  - [2.1. Game Engine](#21-game-engine)
  - [2.2. Other Software / Tools](#22-other-software--tools)
  - [2.3. Platform](#23-platform)
  - [2.4. Scenes State Diagram](#24-scenes-state-diagram)
  - [2.5. Scene List](#25-scene-list)
    - [2.5.1. Loading Screen](#251-loading-screen)
    - [2.5.2. Main Menu](#252-main-menu)
    - [2.5.3. Pause Menu](#253-pause-menu)
    - [2.5.4. Settings](#254-settings)
    - [2.5.5. Game World](#255-game-world)
    - [2.5.6. Lose Menu](#256-lose-menu)
    - [2.5.7. Shop](#257-shop)
    - [2.5.8. Machine](#258-machine)
    - [2.5.9. Inventory](#259-inventory)
  - [2.6. Game Object / Component Design](#26-game-object--component-design)
    - [2.6.1. Main](#261-main)
    - [2.6.2. Main Menu](#262-main-menu)
    - [2.6.3. Settings](#263-settings)
    - [2.6.4. Game World](#264-game-world)
  - [2.7. Game Object List](#27-game-object-list)
    - [2.7.1. GameScenes](#271-gamescenes)
    - [2.7.2. MusicPlayer](#272-musicplayer)
    - [2.7.3. MainMenu (GUI)](#273-mainmenu-gui)
    - [2.7.4. SettingsMenu (GUI)](#274-settingsmenu-gui)
    - [2.7.5. Player](#275-player)
    - [2.7.6. Camera](#276-camera)
    - [2.7.7. World](#277-world)
    - [2.7.8. Filling](#278-filling)
    - [2.7.9. Hazard](#279-hazard)
    - [2.7.10. Item](#2710-item)
    - [2.7.11. Machine](#2711-machine)
    - [2.7.12. HUD (GUI)](#2712-hud-gui)
    - [2.7.13. PauseMenu (GUI)](#2713-pausemenu-gui)
    - [2.7.14. InteractionMenu (GUI)](#2714-interactionmenu-gui)
  - [2.8. Component List and Flow Chart](#28-component-list-and-flow-chart)
    - [2.8.1. SceneManager](#281-scenemanager)
    - [2.8.2. SaveManager](#282-savemanager)
    - [2.8.3. SettingsManager](#283-settingsmanager)
    - [2.8.4. PlayerData](#284-playerdata)
    - [2.8.5. MainMenuScript](#285-mainmenuscript)
    - [2.8.6. SettingsMenuScript](#286-settingsmenuscript)
    - [2.8.7. PlayerScript](#287-playerscript)
    - [2.8.8. ToolScript](#288-toolscript)
    - [2.8.9. CharacterBody3D](#289-characterbody3d)
    - [2.8.10. RigidBody3D](#2810-rigidbody3d)
    - [2.8.11. StaticBody3D](#2811-staticbody3d)
    - [2.8.12. CollisionShape3D](#2812-collisionshape3d)
    - [2.8.13. Area3D](#2813-area3d)
    - [2.8.14. MeshInstance3D](#2814-meshinstance3d)
    - [2.8.15. AnimationPlayer](#2815-animationplayer)
    - [2.8.16. AudioStreamPlayer](#2816-audiostreamplayer)
    - [2.8.17. AudioStreamPlayer3D](#2817-audiostreamplayer3d)
    - [2.8.18. Camera3D](#2818-camera3d)
    - [2.8.19. AudioListener3D](#2819-audiolistener3d)
    - [2.8.20. DirectionalLight3D](#2820-directionallight3d)
    - [2.8.21. Input](#2821-input)
    - [2.8.22. Audio Bus](#2822-audio-bus)
    - [2.8.23. CanvasLayer](#2823-canvaslayer)
    - [2.8.24. Control](#2824-control)
    - [2.8.25. Label](#2825-label)
    - [2.8.26. TextureRect](#2826-texturerect)
    - [2.8.27. Button](#2827-button)
    - [2.8.28. HSlider](#2828-hslider)
    - [2.8.29. Transform2D](#2829-transform2d)
  - [2.9. Art List](#29-art-list)
    - [2.9.1. Visual Assets](#291-visual-assets)
      - [2.9.1.1. Player Model](#2911-player-model)
      - [2.9.1.2. World Model](#2912-world-model)
      - [2.9.1.3. Tool Models](#2913-tool-models)
      - [2.9.1.4. Hazard Models](#2914-hazard-models)
      - [2.9.1.5. Machine Models](#2915-machine-models)
      - [2.9.1.6. Filling Texture](#2916-filling-texture)
      - [2.9.1.7. Item Icons](#2917-item-icons)
      - [2.9.1.8. HUD Sprites](#2918-hud-sprites)
      - [2.9.1.9. Menu Button Sprites](#2919-menu-button-sprites)
      - [2.9.1.10. Main Menu Background](#29110-main-menu-background)
      - [2.9.1.11. Loading Screen Background](#29111-loading-screen-background)
      - [2.9.1.12. Lose Menu Background](#29112-lose-menu-background)
      - [2.9.1.13. Text Font](#29113-text-font)
    - [2.9.2. Audio Assets](#292-audio-assets)
      - [2.9.2.1. Main Menu Music](#2921-main-menu-music)
      - [2.9.2.2. Game World Music](#2922-game-world-music)
      - [2.9.2.3. Lose Menu Music](#2923-lose-menu-music)
      - [2.9.2.4. Fill Hole](#2924-fill-hole)
      - [2.9.2.5. Use Item](#2925-use-item)
      - [2.9.2.6. Player Damaged](#2926-player-damaged)
      - [2.9.2.7. Explosion](#2927-explosion)
      - [2.9.2.8. Menu Click](#2928-menu-click)
- [3. Schedule](#3-schedule)

<!-- /TOC -->

## 1. Game Design Document

### 1.1. Overview

Hole Lotta Trouble will be a 3D first-person game about a hole that refuses to stay filled. Somebody else already dug it, and now it's the player's job to fill it back in. The problem is that it keeps growing. The player hauls dirt, rubble, and anything else that will fit down into the hole, using items and machines to fill it faster than it can spread. Hazards such as explosives, flooding water, and moving objects make every trip down dangerous. If the player's health reaches 0, they respawn at the surface and have to climb back in.

Between trips, the player returns to the surface to buy better tools at the shop, feed materials into machines, and manage their inventory. Fill, haul, upgrade, repeat. Once the hole is 90% filled, the player can choose to finish the job or keep going.

Our game takes inspiration from two games. The first is A Game About Digging A Hole, which turned a simple shovel and a backyard into a full game. Our game flips its premise and asks what happens when someone has to clean up after digging. The second is Punch The Walls, whose loop of breaking material into chunks, collecting it, and processing it for upgrades inspired the hole generation.

<div align="center">
  <img width="730" height="514" alt="CapsuleArt" src="https://github.com/user-attachments/assets/3a359444-788e-49c1-bd64-8b64f80dfe34" />
  <p>Figure 1. ‘Hole Lotta Trouble’ Capsule Sketch</p>
</div>

<div align="center">
  <img width="800" alt="Reference Game 1" src="https://github.com/user-attachments/assets/f45a255d-cc6c-4cd2-9e30-05d4c9f67e25" />
  <p>Figure 2. A Game About Digging A Hole</p>
</div>

<div align="center">
  <img width="800" alt="Reference Game 2" src="https://github.com/user-attachments/assets/166f1999-fd6e-4cb2-8e92-090e26c9ab92" />
  <p>Figure 3. Punch The Walls</p>
</div>

### 1.2. Detailed Features and Mechanics

#### 1.2.1. Interactions and Rules

##### 1.2.1.1. Holes

The hole is the main play area. It is a large pit in the World that the player climbs down into and fills from the inside. The hole has a filled percentage that tracks how much of it has been filled, from 0% (empty) to 100% (completely filled). The filled percentage is shown on the HUD at all times.

##### 1.2.1.2. Hole Growth

The hole never stops growing. Over time, it widens and deepens, which lowers its filled percentage. The player has to fill the hole faster than it grows to make progress. The hole only stops growing while the game is paused. The growth rate will be tuned during balancing so that the hole stays a threat without becoming impossible to keep up with.

##### 1.2.1.3. Filling Holes

To fill the hole, the player selects an item, aims it at the hole, and presses Left Click to use it. If the item is used on the hole, the hole's filled percentage increases. Using an item anywhere else does nothing to the hole. Each item fills a different amount, so better items fill the hole faster.

##### 1.2.1.4. Items and Tools

Items are the tools and materials the player uses to fill the hole. The player selects an item, holds it in first-person view, and uses it with Left Click. Each item has its own fill amount, animation, and sound effect. The player starts with a basic tool and can buy better items from the shop. The full item list is TBD.


<div align="center">
  <img width="638" height="449" alt="Tools" src="https://github.com/user-attachments/assets/2b2adf92-065e-4611-8d8b-bcc9d5ca1261" />
  <p>Figure 4. Item Concept Sketch</p>
</div>

##### 1.2.1.5. Hazards

Hazards are dangers inside and around the hole that damage the player. Hazards include explosives, flooding water, and moving objects. Explosives and moving objects damage the player on contact and push them away, which can knock the player off ledges or deeper into the hole. Water makes the player float.

<div align="center">
  <img width="628" height="425" alt="Hazards" src="https://github.com/user-attachments/assets/67d8b3de-35dc-47f3-a3cb-67203799b45d" />
  <p>Figure 4. Hazards Concept Sketch</p>
</div>

##### 1.2.1.6. Player Health and Respawning

The player has a health value that goes down when they are damaged by a hazard. When health reaches 0, the "You Died" screen is shown. The player then respawns at the surface with full health. The hole keeps growing while the player climbs back down, so dying costs the player time.

##### 1.2.1.7. Physics

The player moves with first-person controls and is affected by several forces each frame. Gravity pulls the player down when they are not on the ground. Buoyancy pushes the player up when they are in water. Explosives and moving objects apply a force against the player when they collide. After these forces are applied, the player moves in the direction they are pressing.

##### 1.2.1.8. Interacting

The player can interact with the shop and machines when standing near them. Interacting opens a menu for that object, and interacting again or pressing the menu's close button closes it.

##### 1.2.1.9. Shop

The shop is located at the surface. When the player interacts with it, the Shop Menu opens and the player can buy new items. Bought items are added to the player's inventory. The currency used to buy items, and how the player earns it, is TBD.

##### 1.2.1.10. Machines

Machines are stations at the surface that the player can interact with. When the player interacts with a machine, the Machine Menu opens. Machines process materials into something more useful for filling the hole. The specific machines and what they produce are TBD.

##### 1.2.1.11. Inventory

The inventory holds every item the player owns. The player can open the Inventory Menu to see their items and choose which one to hold. The selected item is the one used when the player presses Left Click.

##### 1.2.1.12. Pausing

The player can pause the game at any time during gameplay. Pausing stops the hole from growing, stops all hazards, and opens the Pause Menu. Pressing Pause again or the Back button resumes the game.

#### 1.2.2. Objectives

The main objective is to fill the hole to 90% before it grows out of control. Once the hole reaches 90%, the player can choose to stop and end the game or keep filling. What happens if the player keeps going is TBD.

#### 1.2.3. Conflict

The main conflict is a race between the player and the hole. The hole grows on its own, so the player has to choose how to spend their time: filling the hole, returning to the surface for better items, or using machines. Hazards make every trip into the hole risky, and dying sends the player back to the surface while the hole keeps growing.

#### 1.2.4. Menus and Interfaces

##### 1.2.4.1. HUD

The HUD or Heads up display will show the player's health, the hole's filled percentage, and the currently selected item.

<div align="center">
  <img width="839" height="597" alt="HUD" src="https://github.com/user-attachments/assets/6cdcb546-25f5-47e5-9f02-718e047f5246" />
  <p>Figure 5. HUD Sketch</p>
</div>

##### 1.2.4.2. Loading Screen

The loading screen will show the title of the game and a loading indicator while the game loads. It moves to the Main Menu on its own once loading is finished.

<div align="center"> 
  <img width="633" height="449" alt="LoadingScreen" src="https://github.com/user-attachments/assets/9aee38c6-8e21-4133-84d4-24b10724f568" />
  <p>Figure 6. Loading Screen Sketch</p>
</div>

##### 1.2.4.3. Main Menu

The main menu will feature the title of the game and buttons to start a new game, load a saved game, open the settings menu, or quit the game.

<div align="center">
   <img width="781" height="548" alt="Main menu" src="https://github.com/user-attachments/assets/f5f7d5e4-47ca-4460-bc46-6e6eb33e30dd" />
   <p>Figure 7. Main Menu Sketch</p>
</div>

##### 1.2.4.4. Pause Menu

The pause menu will pause the game and show buttons to resume the game, open the settings menu, or save and exit to the main menu.

<div align="center">
  <img width="778" height="548" alt="PauseMenu" src="https://github.com/user-attachments/assets/98ab1911-0201-44ec-95bb-bf66837c6834" />
  <p>Figure 8. Pause Menu Sketch</p>
</div>

##### 1.2.4.5. Settings

The settings screen will feature sliders that allow the user to adjust the background music and in-game sound effects volume, and a button to go back to the menu that opened it.

<div align="center">
  <img width="837" height="595" alt="SettingsMenu" src="https://github.com/user-attachments/assets/43497ffd-5cde-47d0-bd26-19f09ff9561e" />
  <p>Figure 9. Settings Sketch</p>
</div>

##### 1.2.4.6. Shop Menu

The shop menu will show the items available to buy, their prices, and the player's current currency. Selecting an item buys it and adds it to the inventory. A button closes the menu and returns the player to the game.

<div align="center">
  <img width="840" height="592" alt="ShopMenu" src="https://github.com/user-attachments/assets/4ed0d378-6230-42a0-ab29-01a882505cc2" />
  <p>Figure 10. Shop Menu Sketch</p>
</div>

##### 1.2.4.7. Machine Menu

The machine menu will show what the machine needs as input, what it produces, and a button to run it. A button closes the menu and returns the player to the game.

<div align="center">
  <img width="800" alt="Machine Menu Sketch" src="" />
  <p>Figure 11. Machine Menu Sketch</p>
</div>

##### 1.2.4.8. Inventory Menu

The inventory menu will show every item the player owns. Selecting an item makes it the player's held item. A button closes the menu and returns the player to the game.

<div align="center">
  <img width="837" height="593" alt="Inventory" src="https://github.com/user-attachments/assets/ba4df0bd-56c2-4704-9d99-c5e14565d133" />
  <p>Figure 12. Inventory Menu Sketch</p>
</div>

##### 1.2.4.9. Lose Screen

When the player's health reaches 0, the "You Died" screen will appear with a button to respawn at the surface.

<div align="center">
  <img width="633" height="449" alt="LoadingScreen" src="https://github.com/user-attachments/assets/a7c627f7-9636-447b-b0c4-96f50f2e9e4e" />
  <p>Figure 13. Lose Screen Sketch</p>
</div>

## 2. Technical Design Document

### 2.1. Game Engine

We will be using Godot Engine 4 to create this game. This open source, multiple platform engine will allow us to build a Windows executable. It provides the 3D physics bodies, collision, animation, audio, and GUI nodes this game needs. Scripts will be written in GDScript, and the game will use the Forward+ renderer for 3D lighting.

### 2.2. Other Software / Tools

We will use GitHub for version control and to host this wiki. Diagrams are made with Lucidchart. 3D models will be made in Blender and exported as glTF files.

### 2.3. Platform

This game will be released as a Windows executable.

### 2.4. Scenes State Diagram

<div align="center">
  <img width="800" alt="Scene State Diagram" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Scene%20State%20Diagram.png" />
  <p>Figure 12. Scene State Diagram</p>
</div>

### 2.5. Scene List

#### 2.5.1. Loading Screen

<table>
  <tr>
    <th colspan="2">Scene00</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will load the game's resources and show the player that the game is loading.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Main Menu WHEN game finishes loading.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Moves to the Main Menu on its own. The player does not need to press anything.</td>
  </tr>
</table>

#### 2.5.2. Main Menu

<table>
  <tr>
    <th colspan="2">Scene01</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will provide the player with a way to start a new game, load a saved game, view settings, and quit.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game World WHEN Player presses "New Game" Button.<br>
      TO Game World WHEN Player presses "Load Game" Button.<br>
      TO Settings Menu WHEN Player presses "Settings" Button.<br>
      TO Exit WHEN Player presses "Quit Game" Button.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      GameScenes<br>
      MusicPlayer<br>
      MainMenu (GUI)
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The "Load Game" button should only be available when a save file exists.</td>
  </tr>
</table>

#### 2.5.3. Pause Menu

<table>
  <tr>
    <th colspan="2">Scene02</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will pause the game and give the player a way to resume, view settings, or save and exit.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game World WHEN Player presses "Back" Button.<br>
      TO Settings Menu WHEN Player presses "Settings" Button.<br>
      TO Main Menu WHEN Player presses "Save &amp; Exit" Button.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      PauseMenu (GUI)
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Shown on top of the Game World so the current game is not lost. The scene tree is paused while it is open.</td>
  </tr>
</table>

#### 2.5.4. Settings

<table>
  <tr>
    <th colspan="2">Scene03</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will provide the player with a way to change the music and sound effect volume.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Main Menu WHEN Player presses "Back" Button from the Main Menu.<br>
      TO Pause Menu WHEN Player presses "Back" Button from the Pause Menu.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      SettingsMenu (GUI)
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The "Back" button returns to whichever menu opened Settings. Settings are saved by the SettingsManager so they carry over between play sessions.</td>
  </tr>
</table>

#### 2.5.5. Game World

<table>
  <tr>
    <th colspan="2">Scene04</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will be the main gameplay scene, where the player fills the growing hole, avoids hazards, and uses the shop and machines.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Pause Menu WHEN Player presses "Pause".<br>
      TO Lose Menu WHEN Player health reaches 0.<br>
      TO Shop / Machine / Inventory WHEN Player interacts with a Shop, Machine, or Inventory.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      Player<br>
      Camera<br>
      World<br>
      Filling<br>
      Hazard<br>
      Item<br>
      Machine<br>
      HUD (GUI)<br>
      PauseMenu (GUI)<br>
      InteractionMenu (GUI)
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>The hole grows the entire time this scene is active, except while the game is paused.</td>
  </tr>
</table>

#### 2.5.6. Lose Menu

<table>
  <tr>
    <th colspan="2">Scene05</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will show the "You Died" screen when the player's health reaches 0.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game World WHEN Player presses "Respawn" Button.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      InteractionMenu (GUI)
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Shown through the InteractionMenu. Respawning places the player at the surface with full health.</td>
  </tr>
</table>

#### 2.5.7. Shop

<table>
  <tr>
    <th colspan="2">Scene06</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will let the player buy items with their currency.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game World WHEN Player exits the Shop.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      InteractionMenu (GUI)<br>
      Machine
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Opened through the InteractionMenu when the player interacts with the shop.</td>
  </tr>
</table>

#### 2.5.8. Machine

<table>
  <tr>
    <th colspan="2">Scene07</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will let the player run a machine to process materials.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game World WHEN Player exits the Machine.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      InteractionMenu (GUI)<br>
      Machine
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Opened through the InteractionMenu when the player interacts with a machine.</td>
  </tr>
</table>

#### 2.5.9. Inventory

<table>
  <tr>
    <th colspan="2">Scene08</th>
  </tr>
  <tr>
    <td><b>Objectives</b></td>
    <td>Will let the player view their items and choose which one to hold.</td>
  </tr>
  <tr>
    <td><b>Outgoing Transitions</b></td>
    <td>
      TO Game World WHEN Player exits the Inventory.
    </td>
  </tr>
  <tr>
    <td><b>Game Objects</b></td>
    <td>
      InteractionMenu (GUI)
    </td>
  </tr>
  <tr>
    <td><b>Comments</b></td>
    <td>Uses the inventory stored in PlayerData.</td>
  </tr>
</table>

### 2.6. Game Object / Component Design

#### 2.6.1. Main

<div align="center">
  <img width="800" alt="Main Component Design" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Main%20Scene.png" />
  <p>Figure 13. Main Component Design</p>
</div>

#### 2.6.2. Main Menu

<div align="center">
  <img width="800" alt="Main Menu Component Design" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Main%20Menu%20Scene.png" />
  <p>Figure 14. Main Menu Component Design</p>
</div>

#### 2.6.3. Settings

<div align="center">
  <img width="800" alt="Settings Component Design" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Settings%20Menu%20Scene.png" />
  <p>Figure 15. Settings Component Design</p>
</div>

#### 2.6.4. Game World

<div align="center">
  <img width="800" alt="Game World Component Design" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Game%20World%20Scene.png" />
  <p>Figure 16. Game World Component Design</p>
</div>

### 2.7. Game Object List

#### 2.7.1. GameScenes

<table>
  <tr><th colspan="3">GameScenes</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will hold the game's scenes and handle moving between them.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      n/a
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Main</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      SceneManager<br>
      SaveManager<br>
      PlayerData
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Implemented in the Main Menu scene. Tells the SceneManager to change scenes, the SaveManager to save or load the game, and PlayerData to set the inventory.</td></tr>
</table>

#### 2.7.2. MusicPlayer

<table>
  <tr><th colspan="3">MusicPlayer</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will play the background music for every scene.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      AudioStreamPlayer
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Main</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      n/a
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Single instance (autoload) so the music does not restart between scenes. Plays through the Audio Bus, whose volume is set by the SettingsManager.</td></tr>
</table>

#### 2.7.3. MainMenu (GUI)

<table>
  <tr><th colspan="3">MainMenu</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the title and the Main Menu buttons.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      CanvasLayer<br>
      Label<br>
      TextureRect<br>
      Button<br>
      Transform2D<br>
      MainMenuScript
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Main Menu</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      GameScenes
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Buttons call the MainMenuScript when pressed.</td></tr>
</table>

#### 2.7.4. SettingsMenu (GUI)

<table>
  <tr><th colspan="3">SettingsMenu</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the volume sliders and the Back button.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      CanvasLayer<br>
      Label<br>
      HSlider<br>
      Button<br>
      Transform2D<br>
      SettingsMenuScript
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Settings</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      n/a
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Sliders call the SettingsMenuScript when their value changes. The Back button calls it when pressed.</td></tr>
</table>

#### 2.7.5. Player

<table>
  <tr><th colspan="3">Player<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be the first-person character the player controls.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>player</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      CharacterBody3D<br>
      PlayerScript<br>
      Input<br>
      CollisionShape3D<br>
      Area3D<br>
      AnimationPlayer<br>
      PlayerModel<br>
      AudioStreamPlayer3D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      Camera
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Hazard<br>
      World<br>
      Filling<br>
      Item<br>
      Machine<br>
      PauseMenu (GUI)<br>
      InteractionMenu (GUI)
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>The CollisionShape3D handles physics collisions. The Area3D detects hazards, the World, and the Filling. Uses the Item through its ToolScript.</td></tr>
</table>

#### 2.7.6. Camera

<table>
  <tr><th colspan="3">Camera</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be the player's first-person view and the listener for 3D sounds.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Camera3D<br>
      AudioListener3D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Player</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      n/a
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Rotates with mouse movement for camera look.</td></tr>
</table>

#### 2.7.7. World

<table>
  <tr><th colspan="3">World</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be the terrain the hole is dug into, including the hole itself.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>world</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      RigidBody3D<br>
      CollisionShape3D<br>
      WorldModel<br>
      DirectionalLight3D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      Filling
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Player<br>
      Item
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Detected by the Player's and the Item's Area3D. Modified by the Item's ToolScript.</td></tr>
</table>

#### 2.7.8. Filling

<table>
  <tr><th colspan="3">Filling</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be the material that fills the hole.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>filling</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      StaticBody3D<br>
      CollisionShape3D<br>
      MeshInstance3D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Player<br>
      Item
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Detected by the Player's and the Item's Area3D. Grows as the hole's filled percentage increases.</td></tr>
</table>

#### 2.7.9. Hazard

<table>
  <tr><th colspan="3">Hazard<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be a danger that damages and pushes the player, such as an explosive or moving object.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>hazard</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      RigidBody3D<br>
      CollisionShape3D<br>
      HazardModel
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Player
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Detected by the Player's Area3D. The amount of damage and force depends on the hazard type.</td></tr>
</table>

#### 2.7.10. Item

<table>
  <tr><th colspan="3">Item<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be an item or tool the player uses to fill the hole.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>item</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      StaticBody3D<br>
      ToolScript<br>
      AnimationPlayer<br>
      ToolModel<br>
      Area3D<br>
      AudioStreamPlayer3D<br>
      CollisionShape3D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Player<br>
      World<br>
      Filling
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>The Area3D detects the World and the Filling and tells the ToolScript to modify the World. Plays an animation and sound effect when used.</td></tr>
</table>

#### 2.7.11. Machine

<table>
  <tr><th colspan="3">Machine<br>(Prefab)</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will be a station the player can interact with, such as a machine or the shop.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>machine</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      StaticBody3D<br>
      Area3D<br>
      CollisionShape3D<br>
      MachineModel
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Player<br>
      InteractionMenu (GUI)
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>The Area3D detects when the player is nearby. Interacting opens the InteractionMenu with the Inventory, Shop, or Machine screen.</td></tr>
</table>

#### 2.7.12. HUD (GUI)

<table>
  <tr><th colspan="3">HUD</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the player's health, the hole's filled percentage, and the selected item.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      CanvasLayer<br>
      Label<br>
      TextureRect<br>
      Transform2D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      n/a
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Always visible during gameplay.</td></tr>
</table>

#### 2.7.13. PauseMenu (GUI)

<table>
  <tr><th colspan="3">PauseMenu</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the Pause Menu buttons.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Control<br>
      Label<br>
      Button<br>
      Transform2D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Player
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>Opened by the PlayerScript. Its process mode must be set to "When Paused" so its buttons still work while the game is paused.</td></tr>
</table>

#### 2.7.14. InteractionMenu (GUI)

<table>
  <tr><th colspan="3">InteractionMenu</th></tr>
  <tr><td colspan="2"><b>Description</b></td><td>Will show the Inventory, Shop, Machine, or "You Died" screen.</td></tr>
  <tr><td colspan="2"><b>Tags</b></td><td>n/a</td></tr>
  <tr><td colspan="2"><b>Required Components</b></td><td>
      Control<br>
      Label<br>
      TextureRect<br>
      Button<br>
      Transform2D
    </td></tr>
  <tr><th colspan="3">Related Game Objects</th></tr>
  <tr><td rowspan="3"></td><td><b>Parent</b></td><td>Game World</td></tr>
  <tr><td><b>Children</b></td><td>
      n/a
    </td></tr>
  <tr><td><b>Associations</b></td><td>
      Machine<br>
      Player
    </td></tr>
  <tr><td colspan="2"><b>Comments</b></td><td>One menu is reused for every screen. Machines open it with the Inventory, Shop, or Machine screen. The PlayerScript opens it with the "You Died" screen when the player dies.</td></tr>
</table>

### 2.8. Component List and Flow Chart

#### 2.8.1. SceneManager

<table>
  <tr><th colspan="2">SceneManager</th></tr>
  <tr><td><b>Description</b></td><td>Will change between scenes and open the Settings Menu.</td></tr>
  <tr><td><b>Requires</b></td><td>GameScenes</td></tr>
  <tr><td><b>Comments</b></td><td>Single instance (autoload). Variable: settings_scene. Functions: change_scene, show_settings.</td></tr>
</table>

#### 2.8.2. SaveManager

<table>
  <tr><th colspan="2">SaveManager</th></tr>
  <tr><td><b>Description</b></td><td>Will save and load the game.</td></tr>
  <tr><td><b>Requires</b></td><td>GameScenes<br>PlayerData</td></tr>
  <tr><td><b>Comments</b></td><td>Single instance (autoload). Functions: save_game, load_game. Loading a game loads the saved inventory into PlayerData.</td></tr>
</table>

#### 2.8.3. SettingsManager

<table>
  <tr><th colspan="2">SettingsManager</th></tr>
  <tr><td><b>Description</b></td><td>Will store and change the music and sound effect volume.</td></tr>
  <tr><td><b>Requires</b></td><td>Audio Bus</td></tr>
  <tr><td><b>Comments</b></td><td>Single instance (autoload). Variables: music_volume, sfx_volume. Functions: set_music_volume, set_sfx_volume, save_settings.</td></tr>
</table>

#### 2.8.4. PlayerData

<table>
  <tr><th colspan="2">PlayerData</th></tr>
  <tr><td><b>Description</b></td><td>Will store the player's inventory and health.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Single instance (autoload). Shown as "Script" in the Main component design. Variables: inventory, health. Functions: add_item, update_health.</td></tr>
</table>

#### 2.8.5. MainMenuScript

<table>
  <tr><th colspan="2">MainMenuScript</th></tr>
  <tr><td><b>Description</b></td><td>Will handle the button presses for the Main Menu.</td></tr>
  <tr><td><b>Requires</b></td><td>Button<br>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>Functions: start_game, open_settings, quit_game.</td></tr>
</table>

#### 2.8.6. SettingsMenuScript

<table>
  <tr><th colspan="2">SettingsMenuScript</th></tr>
  <tr><td><b>Description</b></td><td>Will handle the Settings Menu sliders and button.</td></tr>
  <tr><td><b>Requires</b></td><td>HSlider<br>Button<br>CanvasLayer<br>SettingsManager</td></tr>
  <tr><td><b>Comments</b></td><td>Functions: set_music_volume, set_sfx_volume, go_back.</td></tr>
</table>

#### 2.8.7. PlayerScript

<table>
  <tr><th colspan="2">PlayerScript</th></tr>
  <tr><td><b>Description</b></td><td>Will control the player: reading input, handling the player's kinematics, using items, checking collisions, interacting with machines, taking damage, and opening the Pause Menu.</td></tr>
  <tr><td><b>Requires</b></td><td>CharacterBody3D<br>Input<br>CollisionShape3D<br>Area3D<br>AnimationPlayer<br>AudioStreamPlayer3D<br>ToolScript</td></tr>
  <tr><td><b>Comments</b></td><td>Private functions: input, process_physics. Public functions: use_item, check_collision, interact, take_damage. All kinematics (gravity, buoyancy, knockback force, and movement) are done in process_physics. Opens the Pause Menu, and opens the InteractionMenu with the "You Died" screen when the player dies.</td></tr>
</table>

<div align="center">
  <img width="800" alt="Game Logic Flowchart" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Game%20World%20Logic.png" />
  <p>Figure 17. Game Logic Flowchart</p>
</div>

<div align="center">
  <img width="800" alt="Kinematics Logic Flowchart" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Kinematics%20Logic.png" />
  <p>Figure 18. Kinematics Logic Flowchart</p>
</div>

<div align="center">
  <img width="800" alt="Interactable Menu Logic Flowchart" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Interactable%20Menu%20Logic.png" />
  <p>Figure 19. Interactable Menu Logic Flowchart</p>
</div>

<div align="center">
  <img width="800" alt="Pause Menu Logic Flowchart" src="https://raw.githubusercontent.com/wiki/wushenrong/CSCE552/Hole%20Lotta%20Trouble%20Diagrams/Pause%20Menu%20Logic.png" />
  <p>Figure 20. Pause Menu Logic Flowchart</p>
</div>

#### 2.8.8. ToolScript

<table>
  <tr><th colspan="2">ToolScript</th></tr>
  <tr><td><b>Description</b></td><td>Will run an item's effect when the player uses it.</td></tr>
  <tr><td><b>Requires</b></td><td>Area3D<br>AnimationPlayer<br>AudioStreamPlayer3D</td></tr>
  <tr><td><b>Comments</b></td><td>Function: use. Called by the PlayerScript. Modifies the World and increases the hole's filled percentage when used on the hole.</td></tr>
</table>

#### 2.8.9. CharacterBody3D

<table>
  <tr><th colspan="2">CharacterBody3D</th></tr>
  <tr><td><b>Description</b></td><td>Will move the player with code-controlled physics and handle collisions with floors and walls.</td></tr>
  <tr><td><b>Requires</b></td><td>CollisionShape3D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Movement uses move_and_slide().</td></tr>
</table>

#### 2.8.10. RigidBody3D

<table>
  <tr><th colspan="2">RigidBody3D</th></tr>
  <tr><td><b>Description</b></td><td>Will let hazards be moved by the physics engine, such as rolling or being thrown.</td></tr>
  <tr><td><b>Requires</b></td><td>CollisionShape3D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.11. StaticBody3D

<table>
  <tr><th colspan="2">StaticBody3D</th></tr>
  <tr><td><b>Description</b></td><td>Will be used for objects that do not move on their own, such as the World, Filling, Items, and Machines.</td></tr>
  <tr><td><b>Requires</b></td><td>CollisionShape3D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.12. CollisionShape3D

<table>
  <tr><th colspan="2">CollisionShape3D</th></tr>
  <tr><td><b>Description</b></td><td>Will give a physics body its shape for collisions.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Must be a child of a physics body or Area3D.</td></tr>
</table>

#### 2.8.13. Area3D

<table>
  <tr><th colspan="2">Area3D</th></tr>
  <tr><td><b>Description</b></td><td>Will detect when other bodies enter or leave an area, such as hazards near the player or the player near a machine.</td></tr>
  <tr><td><b>Requires</b></td><td>CollisionShape3D</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Uses the body_entered and body_exited signals.</td></tr>
</table>

#### 2.8.14. MeshInstance3D

<table>
  <tr><th colspan="2">MeshInstance3D</th></tr>
  <tr><td><b>Description</b></td><td>Will display a 3D mesh that is not an imported model, such as the Filling.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Imported models (PlayerModel, WorldModel, ToolModel, HazardModel, MachineModel) are listed in the Art List instead.</td></tr>
</table>

#### 2.8.15. AnimationPlayer

<table>
  <tr><th colspan="2">AnimationPlayer</th></tr>
  <tr><td><b>Description</b></td><td>Will play animations for the player and items.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.16. AudioStreamPlayer

<table>
  <tr><th colspan="2">AudioStreamPlayer</th></tr>
  <tr><td><b>Description</b></td><td>Will play non-positional audio such as music and menu sounds.</td></tr>
  <tr><td><b>Requires</b></td><td>Audio Bus</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.17. AudioStreamPlayer3D

<table>
  <tr><th colspan="2">AudioStreamPlayer3D</th></tr>
  <tr><td><b>Description</b></td><td>Will play sounds from a position in the world, such as item and hazard sounds.</td></tr>
  <tr><td><b>Requires</b></td><td>AudioListener3D<br>Audio Bus</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Shown as "AudioPlayer3D" in the component design.</td></tr>
</table>

#### 2.8.18. Camera3D

<table>
  <tr><th colspan="2">Camera3D</th></tr>
  <tr><td><b>Description</b></td><td>Will show the game from the player's first-person view.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Only one camera is active at a time.</td></tr>
</table>

#### 2.8.19. AudioListener3D

<table>
  <tr><th colspan="2">AudioListener3D</th></tr>
  <tr><td><b>Description</b></td><td>Will act as the "ear" that hears 3D sounds.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. If none is set as current, the active Camera3D is used as the listener.</td></tr>
</table>

#### 2.8.20. DirectionalLight3D

<table>
  <tr><th colspan="2">DirectionalLight3D</th></tr>
  <tr><td><b>Description</b></td><td>Will light the World like the sun.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.21. Input

<table>
  <tr><th colspan="2">Input</th></tr>
  <tr><td><b>Description</b></td><td>Will read keyboard and mouse input.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Input actions are set in the project's Input Map.</td></tr>
</table>

#### 2.8.22. Audio Bus

<table>
  <tr><th colspan="2">Audio Bus</th></tr>
  <tr><td><b>Description</b></td><td>Will group audio so music and sound effects volume can be changed separately.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Uses separate Music and SFX buses.</td></tr>
</table>

#### 2.8.23. CanvasLayer

<table>
  <tr><th colspan="2">CanvasLayer</th></tr>
  <tr><td><b>Description</b></td><td>Will draw GUI elements on a separate layer above the game so they stay fixed on screen.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Holds the HUD and all menus.</td></tr>
</table>

#### 2.8.24. Control

<table>
  <tr><th colspan="2">Control</th></tr>
  <tr><td><b>Description</b></td><td>Will be the base node for menus and GUI layouts.</td></tr>
  <tr><td><b>Requires</b></td><td>CanvasLayer</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.25. Label

<table>
  <tr><th colspan="2">Label</th></tr>
  <tr><td><b>Description</b></td><td>Will display text such as health, filled percentage, and menu titles.</td></tr>
  <tr><td><b>Requires</b></td><td>Control</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.26. TextureRect

<table>
  <tr><th colspan="2">TextureRect</th></tr>
  <tr><td><b>Description</b></td><td>Will display images in the GUI, such as icons and menu backgrounds.</td></tr>
  <tr><td><b>Requires</b></td><td>Control</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine.</td></tr>
</table>

#### 2.8.27. Button

<table>
  <tr><th colspan="2">Button</th></tr>
  <tr><td><b>Description</b></td><td>Will detect clicks and trigger actions such as New Game, Settings, Resume, and Respawn.</td></tr>
  <tr><td><b>Requires</b></td><td>Control</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Uses the pressed signal.</td></tr>
</table>

#### 2.8.28. HSlider

<table>
  <tr><th colspan="2">HSlider</th></tr>
  <tr><td><b>Description</b></td><td>Will let the player pick a value by dragging, used for volume.</td></tr>
  <tr><td><b>Requires</b></td><td>Control</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Uses the value_changed signal.</td></tr>
</table>

#### 2.8.29. Transform2D

<table>
  <tr><th colspan="2">Transform2D</th></tr>
  <tr><td><b>Description</b></td><td>Will hold the position, rotation, and scale of GUI elements.</td></tr>
  <tr><td><b>Requires</b></td><td>n/a</td></tr>
  <tr><td><b>Comments</b></td><td>Provided by the Game Engine. Built into every 2D and Control node rather than added separately.</td></tr>
</table>

### 2.9. Art List

#### 2.9.1. Visual Assets

##### 2.9.1.1. Player Model

<table>
  <tr><th colspan="2">PlayerModel</th></tr>
  <tr><td><b>Description</b></td><td>This will be the player's model, including the hands seen in first-person view.</td></tr>
  <tr><td><b>Format</b></td><td>glTF 2.0 (.gltf) with PNG textures</td></tr>
  <tr><td><b>Comments</b></td><td>Imported into Godot as a scene and added as a child node of Player. Will need idle, walk, and use item animations for the AnimationPlayer.</td></tr>
</table>

##### 2.9.1.2. World Model

<table>
  <tr><th colspan="2">WorldModel</th></tr>
  <tr><td><b>Description</b></td><td>This will be the terrain around and inside the hole.</td></tr>
  <tr><td><b>Format</b></td><td>glTF 2.0 (.gltf) with PNG textures</td></tr>
  <tr><td><b>Comments</b></td><td>Imported into Godot as a scene and added as a child node of World. The hole's shape needs to be able to grow.</td></tr>
</table>

##### 2.9.1.3. Tool Models

<table>
  <tr><th colspan="2">ToolModel</th></tr>
  <tr><td><b>Description</b></td><td>These will be the items and tools the player uses.</td></tr>
  <tr><td><b>Format</b></td><td>glTF 2.0 (.gltf) with PNG textures</td></tr>
  <tr><td><b>Comments</b></td><td>Imported into Godot as a scene and added as a child node of Item. Will need a use animation for each item.</td></tr>
</table>

##### 2.9.1.4. Hazard Models

<table>
  <tr><th colspan="2">HazardModel</th></tr>
  <tr><td><b>Description</b></td><td>These will be the explosives and moving objects.</td></tr>
  <tr><td><b>Format</b></td><td>glTF 2.0 (.gltf) with PNG textures</td></tr>
  <tr><td><b>Comments</b></td><td>Imported into Godot as a scene and added as a child node of Hazard. Should be easy to spot inside the hole.</td></tr>
</table>

##### 2.9.1.5. Machine Models

<table>
  <tr><th colspan="2">MachineModel</th></tr>
  <tr><td><b>Description</b></td><td>These will be the shop and machines at the surface.</td></tr>
  <tr><td><b>Format</b></td><td>glTF 2.0 (.gltf) with PNG textures</td></tr>
  <tr><td><b>Comments</b></td><td>Imported into Godot as a scene and added as a child node of Machine. Each machine needs a clearly different look.</td></tr>
</table>

##### 2.9.1.6. Filling Texture

<table>
  <tr><th colspan="2">FillingTexture</th></tr>
  <tr><td><b>Description</b></td><td>This will be the texture on the Filling mesh.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Applied to the Filling's MeshInstance3D. The mesh itself is built in Godot so it can grow with the filled percentage. Should look like packed dirt and rubble.</td></tr>
</table>

##### 2.9.1.7. Item Icons

<table>
  <tr><th colspan="2">ItemIcons</th></tr>
  <tr><td><b>Description</b></td><td>These will be the icons for items in the HUD, Shop Menu, and Inventory Menu.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>One icon per item.</td></tr>
</table>

##### 2.9.1.8. HUD Sprites

<table>
  <tr><th colspan="2">HUD</th></tr>
  <tr><td><b>Description</b></td><td>These will be the health bar, filled percentage display, and crosshair.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>n/a</td></tr>
</table>

##### 2.9.1.9. Menu Button Sprites

<table>
  <tr><th colspan="2">MenuButtons</th></tr>
  <tr><td><b>Description</b></td><td>These will be the buttons used in every menu.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>Will need a normal, hover, and pressed version.</td></tr>
</table>

##### 2.9.1.10. Main Menu Background

<table>
  <tr><th colspan="2">MainMenuBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background for the Main Menu.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.11. Loading Screen Background

<table>
  <tr><th colspan="2">LoadingBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background for the Loading Screen.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.12. Lose Menu Background

<table>
  <tr><th colspan="2">LoseMenuBG</th></tr>
  <tr><td><b>Description</b></td><td>This will be the background for the "You Died" screen.</td></tr>
  <tr><td><b>Format</b></td><td>PNG RGBA</td></tr>
  <tr><td><b>Comments</b></td><td>It will need to be at least 1920 x 1080 resolution.</td></tr>
</table>

##### 2.9.1.13. Text Font

<table>
  <tr><th colspan="2">Default Font</th></tr>
  <tr><td><b>Description</b></td><td>This will be the standard font used throughout the game which will be provided by the Game Engine.</td></tr>
  <tr><td><b>Format</b></td><td>TTF</td></tr>
  <tr><td><b>Comments</b></td><td>n/a</td></tr>
</table>

#### 2.9.2. Audio Assets

##### 2.9.2.1. Main Menu Music

<table>
  <tr><th colspan="2">MainTheme</th></tr>
  <tr><td><b>Description</b></td><td>This will be the theme music that plays during the main menu and settings.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 16-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should sound light and a little silly.</td></tr>
</table>

##### 2.9.2.2. Game World Music

<table>
  <tr><th colspan="2">WorldTheme</th></tr>
  <tr><td><b>Description</b></td><td>This will be the music that plays in the Game World.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 16-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should build tension without distracting the player.</td></tr>
</table>

##### 2.9.2.3. Lose Menu Music

<table>
  <tr><th colspan="2">LoseMusic</th></tr>
  <tr><td><b>Description</b></td><td>This will be the music that plays on the "You Died" screen.</td></tr>
  <tr><td><b>Type</b></td><td>Music</td></tr>
  <tr><td><b>Format</b></td><td>MP3, 48.0 kHz, 16-bit, 192kbps</td></tr>
  <tr><td><b>Comments</b></td><td>It should be short.</td></tr>
</table>

##### 2.9.2.4. Fill Hole

<table>
  <tr><th colspan="2">FillSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when the hole is filled.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 16-bit</td></tr>
  <tr><td><b>Comments</b></td><td>It should be a heavy dirt thud.</td></tr>
</table>

##### 2.9.2.5. Use Item

<table>
  <tr><th colspan="2">UseItemSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when the player uses an item.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 16-bit</td></tr>
  <tr><td><b>Comments</b></td><td>Each item can have its own version.</td></tr>
</table>

##### 2.9.2.6. Player Damaged

<table>
  <tr><th colspan="2">DamageSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when the player takes damage.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 16-bit</td></tr>
  <tr><td><b>Comments</b></td><td>n/a</td></tr>
</table>

##### 2.9.2.7. Explosion

<table>
  <tr><th colspan="2">ExplosionSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when an explosive goes off.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 16-bit</td></tr>
  <tr><td><b>Comments</b></td><td>n/a</td></tr>
</table>

##### 2.9.2.8. Menu Click

<table>
  <tr><th colspan="2">ClickSFX</th></tr>
  <tr><td><b>Description</b></td><td>This will be the sound when a menu button is pressed.</td></tr>
  <tr><td><b>Type</b></td><td>SFX</td></tr>
  <tr><td><b>Format</b></td><td>WAV, 48.0 kHz, 16-bit</td></tr>
  <tr><td><b>Comments</b></td><td>n/a</td></tr>
</table>

## 3. Schedule

<table>
  <tr>
    <th>Week</th>
    <th>Team Tasks</th>
    <th>Programming Tasks</th>
    <th>Art Tasks</th>
    <th>Testing</th>
  </tr>
  <tr>
    <td>Week00<br>10/30<br>Wiki Launch</td>
    <td>
      <ul>
        <li>Finish and Release the Wiki
          <ul>
            <li>Game Design Document</li>
            <li>Technical Design Document</li>
            <li>Schedule</li>
          </ul>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>N/A</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>N/A</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>N/A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week01<br>11/06<br>Progress Report 01</td>
    <td>
      <ul>
        <li>Submit Progress Report 01</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Set up the Godot Project</li>
        <li>Create a Test Scene for putting together and testing Prefab GO's.</li>
        <li>Main Node singletons
          <ul>
            <li>SceneManager</li>
            <li>SaveManager</li>
            <li>SettingsManager</li>
          </ul>
        </li>
        <li>First-person player controller (movement, camera look, gravity)</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Concept Art
          <ul>
            <li>Hole and terrain</li>
            <li>Items and tools</li>
            <li>Hazards</li>
            <li>Shop and machines</li>
          </ul>
        </li>
        <li>Fill Hole SFX</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Player can move, look around, and jump.</li>
        <li>Gravity only applies when the player is off the ground.</li>
        <li>SceneManager can change between test scenes.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week02<br>11/13<br>Progress Report 02</td>
    <td>
      <ul>
        <li>Submit Progress Report 02</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Hole growth system</li>
        <li>Filling the hole with items</li>
        <li>Hole filled percentage and HUD</li>
        <li>Player health and hazard damage</li>
        <li>Respawn at the surface</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Finalize Models
          <ul>
            <li>Hole and terrain</li>
            <li>Items and tools (first-person view)</li>
          </ul>
        </li>
        <li>HUD Sprites</li>
        <li>Use Item SFX</li>
        <li>Player Damaged SFX</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>The hole grows over time.</li>
        <li>Fill percentage only increases when an item is used on the hole.</li>
        <li>Hazards subtract the correct amount of health.</li>
        <li>Player respawns at the surface when health reaches 0.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week03<br>11/20<br>Proof of Concept</td>
    <td>
      <ul>
        <li>Submit Proof of Concept</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Loading Screen Scene</li>
        <li>Main Menu Scene</li>
        <li>Pause Menu Scene</li>
        <li>Settings Menu Scene</li>
        <li>Temporary Lose Menu Scene</li>
        <li>Transitions between all scenes</li>
        <li>Inventory and item switching</li>
        <li>90% filled end condition</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Main Menu Background</li>
        <li>Menu Button Sprites</li>
        <li>Main Menu Music</li>
        <li>Game World Music</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Menu Systems</li>
        <li>Player can start a new game.</li>
        <li>Player can pause and resume the game.</li>
        <li>Volume sliders change music and SFX volume.</li>
        <li>Player can switch between items.</li>
        <li>Player can fill the hole to 90% and end the game.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week04<br>11/27<br>(Thanksgiving)</td>
    <td>
      <ul>
        <li>Finalize Plans for the Final Release.</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Shop Scene</li>
        <li>Currency system</li>
        <li>Save and Load system</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Shop Model</li>
        <li>Shop Menu Sprites</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Items bought in the shop appear in the inventory.</li>
        <li>Purchases subtract the correct amount of currency.</li>
        <li>Save &amp; Exit, then Load Game, restores inventory, health, and hole progress.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week05<br>12/04</td>
    <td>
      <ul>
        <li>Feature freeze at the end of the week.</li>
        <li>Plan the Preview Video.</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Machine Scenes</li>
        <li>Final Lose Menu Scene</li>
        <li>Water and buoyancy</li>
        <li>Explosives and moving object knockback</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Machine Models</li>
        <li>Hazard Models</li>
        <li>Loading Screen and Lose Menu Backgrounds</li>
        <li>Explosion SFX</li>
        <li>Lose Menu Music</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Machines turn input materials into the correct output.</li>
        <li>Player floats in water.</li>
        <li>Explosives and moving objects push the player.</li>
        <li>Lose Menu returns the player to the Game World.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Week06<br>12/11<br>Final Release</td>
    <td>
      <ul>
        <li>Submit the Final Release (Windows Executable)</li>
        <li>Submit the Preview Video</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Fix bugs and fine tune the game.</li>
        <li>Create the Final Build (Windows Executable)</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Record and edit the Preview Video</li>
        <li>Promotional Materials</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Balance hole growth speed, item fill amounts, and hazard damage.</li>
        <li>Play a full game from the Main Menu to a filled hole.</li>
        <li>Final build runs on Windows.</li>
      </ul>
    </td>
  </tr>
</table>
