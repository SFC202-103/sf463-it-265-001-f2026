# Game Design Document

>**Game Design Document Outline**

*A game design document is a blueprint from which a game is to be built.  As such, every single detail necessary to build the game should be addressed.  The larger the team and the longer the design and development cycle, the more critical is the need.  For your purpose, the intent is to capture as much as possible of your design.  I want you to think big…bigger than what you are able to develop.  I also want you to be clear about what the software delivers and what the design entails.  My recommendation is that you define the ultimate game and then clarify what it is that you have developed.  If you are finding it too difficult to do that, you may produce too documents.*

## Overview
The game is called Forest frenzy, this turn based hexagonal board game, where you race your friends to the other side of the forest though obstacles and the royal guard, picking up items and finding others along the way 

### Game Concept
A board game where you you move on a hexagonal board in any horizontal direction and move though the board where the first to get to the opposite corner of the board wins 
### Genre
party board game 
### Target Audience
Those who want to quickly prove to there friends that they're better  
### Game Flow Summary
choose a vertices to start on then roll a die to see who goes first then the board is revealed with un-traversable parts of the board are shown along with enemies and allies and items afterwards the player rolls a 6 sided die and moves onto the board with 

### Look and Feel
it looks like a pixel art cartoony style in a fantasy setting, and feel like your trying to go though a forest as quickly as possible, so fast quick turns

## Gameplay and Mechanics
gameplay is rolling a die to move and then selecting where on the board you can move and before you move if an item was picked up you can use it to gain a lead in the game 
Mechanics : the die you roll to move and then the set items that can be used to change the board or put you ahead
Items:
walkiing stick that adds 2 to what you roll
Net if caught by a guard use a net and trap them and avoid getting caught
Bird call for 2 turns all NPCs go to the spot it was used 
Warp stone all items are re-randomized on the board


#### Game progression
You progress by moving towards the goal with whatever resource are available 
#### Mission/challenge Structure
Challeges would be to find the best path to win and enemey npcs
#### Objectives
Get to the opposite vertices' of the board and obtain Items and buff along the way

#### Play Flow
It should be a somewhat quick turn where the player interacts with the UI to either use an Item or roll the die and move 

### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.

#### Movement
Roll a 6 sided die and travel in whatever horizontal direction on the board 
#### Objects
Get to the other vertices on the board to win other things could be Items that spawn on the board and allies that can give useful buffs 

#### Actions
Rolling the die
Getting caught by the unfriendly Npcs
Interacting with the friendly NPCS (trader and Allies)
Character selection 

#### Combat
Conflict would be to avoid enemy NPCs to avoid set backs and players using items to hinder movement and/or cause conflict
#### Economy
it would be the Items and an in game trader NPC that roams the map 

#### Screen Flow
It's simple where rolling the die and Item use should be on the same panel and near each other and 

### Game Options
The concept is that it saves the game state right after every turn and as it was originally a game for game pigeon or an addon like a discord activity

### Replay and Savings
As stated before it will be after each turn 

## The Story, Setting, and Character
Setting : The forest in which the players are racing though
Story : You and your ally decide to see who is faster more clever by racing though the forest avoiding obstacles and using whatever you find on you way
Character : Dwarf, Elf, Stalwart, Paladin, Trader, King's guards 

### Game World
Fantasy middle earth 

#### Areas
Just a Forest 

### Characters
All the characters are part of the same party and 

## Levels

### Playing Levels

Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level.  Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.


### Visual System

If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?

### Control System
The player controls:
rolling the die
Item to use
character movement

### Audio, Music, Sound Effects
cartoony goofy sound effects 

## Artificial Intelligence

### Opponent and Enemy AI

The active opponent that plays against the game player and therefore requires strategic decision making.

### Non-combat and Friendly Characters
Trader: Trades an Item to the player with or without one
### Support AI

Player and Collision Detection, Path-finding.

### Target Hardware
Web build
### Development Hardware and Software (including game engine)
Unity and a thinkpad and msi laptop
### Network requirements

## Game Art
Free assets
Key assets, how they are being developed.  Intended style.

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
