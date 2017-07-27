Welcome to the theGame2 wiki!


## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of the game is to build a complete world before the AI opponent does. The elemental ingredients required for a world are: 1 earth, 2 water, 3 wood, 4 fire, 5 metal.

#### Gameplay Mechanics
The player and the AI alternate turns.  The player has the choice of one of three options a turn. The options are to "generate", "transform", or "balance".  The player selects a starting element at the start of the game: this is the element that the player adds value to when they choose "generate" on a turn. If the player chooses transform for their turn, then they add the value of one of their five elements to the value of the element that it supports - this action resets the value of the transforming element to zero. If the player chooses to balance on their turn, then they remove value from one of the opponent's elements - the value that they remove is their current value of their element that weakens the element of the opponent. A game is won when the player's elements have values greater than or equal to the ingredient requirements for a complete world. A game is lost if the AI does this before the player.



Supporting interactions:

wood -> fire
fire -> earth
earth -> metal
metal -> water
water -> wood

Damaging interactions:
wood -> earth
fire -> metal
earth -> water 
metal -> wood 
water -> fire 

#### Level Design
The game will start asking the player "Can you build a world in 100 turns?" - and if they do this in 100 turns, then they will next be challenged to do it in fewer number of turns than they did the first time - rounded down to the nearest multiple of 10. (So if they do it in 76 turns, they will be challenged to do it next in 70 turns).



[Back to top ^](#)

---

### Technical

#### Scenes
* loading scene - gives some flavor/background to the game, has "play" button that takes player to the element selection scene
* element selection scene
* game scene
* reference scene - two pentagons representing the two cycles, generation and destruction


#### Controls/Input
Player has three options per turn. They generate by hitting the generate button.  They transform by dragging the element in their middle column that they want to transform to the element beneath it.  They balance by dragging the element in their middle column to the element to the right of it. There will be a button for "advance turn", meaning they have made their choice for the turn and now the AI opponent will take their turn.

#### Classes/SKS
* Classes
  * Elements
  * Player

* Buttons

* SKS
  * loading scene
  * element selection scene
  * gameScene
  * referenceScene


[Back to top ^](#)

---

### MVP Milestones


#### Week 1
_planing your game_
* see previous design documents

##### completed tasks 
* make a button for selecting "generate" and add consequences (week 2 - 2 hours - complete - 2 hours taken)
* add "transforming" drag mechanism (week 2 - 4 hours - complete - 4 hours taken)
* add "balancing" drag mechanism (week 2 - 4 hours - complete - 2 hours taken)

#### Week 2


schedule:
##### monday - 
* add classes (all day)
  * element class (complete)
  * player class (complete)

##### tuesday -
* finish first playable build and playtest - 2 hours (complete)
* debug opponentTransform function - 3 hours (complete, took 3 hours)
* work on opponentBalance function - 4 hours (incomplete - completed on Wednesday)

##### wednesday -
* 1 - fix AI ability to balance - 4 hours (complete - 3 hours taken)
* 2 - add to opponentTurn function two arrays: supportable elements and damageable elements - 4 hours (complete, combined with task 1)
* 3 - add to property health of class element that if health dips below zero, its value resets to zero - 1 hour (complete, added to update method instead)
* 4 - update UI 
  * add third column (complete)
  * change generate button to an add button at top of screen (complete)
  * replace circles with squares (1 hour + 3 hour to code connections & update classes)
 


##### thursday -
* 1 - add animations that appear on bottom of screen when an event occurs (half day)
* 2 - implement user selection of starting element (3 hours)

##### friday - 
* 1 - finish tasks from thursday (4 hours)
* 2 - playtest and update AI (3 hours)

##### next week: 
* 1 - finish user selection of starting element
* 2 - implement rules for AI selection of starting element
* 3 - implement button for selecting whether the player wants to go first or second


#### Week 3
##### weekly goals:

##### Monday 
* 1 - change UI to landscape (complete)

##### Tuesday
* 1 - write AI testing program (complete)
* 2 - fine tune landscape UI (complete)

##### Wednesday
* 1 - add new win condition / label at top (complete)
* 2 - Build reference scene (complete)
* 3 - clean up opening scene (complete)
* 3 - Add transition and button to reference scene (incomplete)

##### Thursday
* 1 - build new game(complete)
* 2 - create number threshold
* 3 - add "world event" for when it crosses number threshold (purely aesthetic, does not change numbers)


##### Friday
* 1 - start work on art
* 2 - playtesting


#### Week 4
##### weekly goals:
* starting the polish
* focus on art this week
* add textures for each of the elementals
* find graphical representations for each elements
* implement textures - put pictures of elements on top of circles of corresponding colors
* user testing

#### Monday
* 1 - Add element icons 

#### Tuesday
* 1 - add loading scene

#### Wednesday/Thursday
* 1 - element animations


#### Week 5
##### weekly goals
* changes based on user testing
* more user testing
* apple developer account
* submit to app store
* submitting to the App Store

read initial feedback on app store
plan marketing strategy/pitch/elevator speech




[Back to top ^](#)