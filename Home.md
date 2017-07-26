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
The goal of the game is to beat the AI opponent.  

#### Gameplay Mechanics
The player and the AI alternate turns.  The player has the choice of one of three options a turn. The options are to "generate", "transform", or "balance".  The player selects a starting element at the start of the game: this is the element that the player adds value to when they choose "generate" on a turn. If the player chooses transform for their turn, then they add the value of one of their five elements to the value of the element that it supports - this action resets the value of the transforming element to zero. If the player chooses to balance on their turn, then they remove value from one of the opponent's elements - the value that they remove is their current value of their element that weakens the element of the opponent. A game is won when all of the opponent's elements have a value of 0. A game is lost when all of a player's elements have a value of 0.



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
In the final version of the game - the game scene will be either a 5 x 5 grid or a 3 x 3 grid.  If 5x5, three columns: the columns on the far left, the far right, and the middle will belong to the player. The other two columns will belong to the AI opponent.  The player will only be able to manipulate elements from the middle column, but the other columns will serve as both a form of a reference and also a scoreboard.  There will be a button for "generate". If 3x3, middle column belongs to player and left and right columns belong to opponent.



[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu - title at top saying "The Elements" - "play" button and "high scores" button in middle of screen - graphic in the background with all the elements

#### Controls/Input
Player has three options per turn. They generate by hitting the generate button.  They transform by dragging the element in their middle column that they want to transform to the element beneath it.  They balance by dragging the element in their middle column to the element to the right of it. There will be a button for "advance turn", meaning they have made their choice for the turn and now the AI opponent will take their turn.

#### Classes/SKS
* Classes
  * Elements
  * Player

* Buttons

* SKS
  * loading scene
  * main menu scene
  * gameScene
  * High score page
  * settings page
    * two settings to start
      * number of columns
      * AI difficulty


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
* 2 - Build reference scene 
* 3 - Add transition and button to reference scene

##### Thursday
* 1 - fine tune AI with new win condition


##### Friday
* 1 - 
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
* 1 - Add element icons (4 hours)
* 2 - Add element animations (4 hours)

#### Tuesday
* 1 - add a main menu scene
* 2 - add a high score page
* 3 - add a settings page where you can change AI difficulty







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