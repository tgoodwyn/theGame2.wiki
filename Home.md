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
The player and the AI alternate turns.  The player has the choice of one of three options a turn. The options are to "generate", "transform", or "balance".  The player selects a starting element at the start of the game - if they choose "generate", they add a value of 1 to that element's value. If they choose transform, then they transform any one of the five elements into its supported element. If they choose balance, they subtract the value of one of their elements from the value of the opponent's element that that element weakens. A game is won when all of the opponent's elements have a value of 0.  a game is lost when all of a player's elements have a value of 0.

A player can set a high score by having the greatest differential between the player's total score (the values of all their elements combined) and the opponent's total score (the values of all their elements combined).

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
In the final version of the game - the game scene will be a 5 x 5 grid.  Three columns: the columns on the far left, the far right, and the middle will belong to the player. The other two columns will belong to the AI opponent.  The player will only be able to manipulate elements from the middle column, but the other columns will serve as both a form of a reference and also a scoreboard.  There will be a button for "generate". There will also be a tally of the differential between the player's total score and the opponent's total score. 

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

##### completed tasks for this version of the game
* make a button for selecting "generate" and add consequences (week 2 - 2 hours - complete - 2 hours taken)
* add "transforming" drag mechanism (week 2 - 4 hours - complete - 4 hours taken)
* add "balancing" drag mechanism (week 2 - 4 hours - complete - 2 hours taken)

#### Week 2

##### goals for week: 
* get UI polished enough to do lots of playtesting next week
* get code organized enough by end of week so its quick/easy to make changes to AI based on playtesting

schedule:
##### monday - object oriented programming, element class and player class - all day (complete)

##### tuesday - debugging and polish for first playable build
###### finish first playable build and playtest - 2 hours (complete)
###### debug opponentTransform function - 3 hours (complete, took 3 hours)
- try using player class and element class for transform conditionals in opponentTurnSelection function


##### wednesday - clean up code - 3 tasks
1 - fix AI ability to attack - 4 hours (complete - 3 hours taken)
2 - add to player class two arrays: supportable elements and damageable elements - 4 hours (complete, combined with task 1)
3 - add to property health of class element that if health dips below zero, its value resets to zero - 1 hour (complete)
4 - replace circles with squares
5 - add additional columns


##### thursday -
1 - change generate button to an add button at top of screen (3 hours)
2 - add animations that appear on bottom of screen when an event occurs (full day) 

##### friday - 
1 - finish animations on bottom (4 hours)
2 - implement user selection of starting element (3 hours)

##### next week: 
1 - finish user selection of starting element
2 - implement rules for AI selection of starting element
3 - implement button for selecting whether the player wants to go first or second


#### Week 3
##### weekly goals:
* make the main menu scene (week 3)
* add a play button
  * goes to gameScene
* add a "high score" button that goes to a high score scene
  * add a table with high scores and the names input for those high scores


#### Week 4
##### weekly goals:
* starting the polish
* focus on art this week
* add textures for each of the elementals
* find graphical representations for each elements
* implement textures - put pictures of elements on top of circles of corresponding colors
* user testing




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