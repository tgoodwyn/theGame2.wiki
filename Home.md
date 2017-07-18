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

#### Week 2

#### goals for week: 
* get UI polished enough to do lots of playtesting next week
* get code organized enough by end of week so its quick/easy to make changes to AI based on playtesting

schedule:
##### monday - object oriented programming, element class and player class - all day (complete)

##### tuesday - debugging and polish for first playable build
###### finish first playable build and playtest - 2 hours (complete)
###### debug opponentTransform function - 3 hours (complete, took 3 hours)
- try using player class and element class for transform conditionals in opponentTurnSelection function
###### revamp contacts and UI - 2 hours
- start with implementing user selection for starting element & then grid rearranges itself 

#### wednesday - clean up code - 3 tasks
##### continue work on player selecting starting element - 2 hours
##### add to property health of class element that if health dips below zero, its value resets to zero - 1 hour
##### add to player class two arrays: supportable elements and damageable elements - 4 hours

#### thursday - refine AI - 1 task
##### fix AI ability to attack - 4 hours

#### friday - work on icons
###### pick five icon images - 2 hours
###### shade each of these icons the color that they represent - 2 hours
###### put them in a square frame - 1 hour
###### replace the circle sprites with these framed icons - 1 hour
###### test - 1 hour

weekly tasks:

#### first playable build (complete)
AI does 2 of 3 choices a turn - transform and generate
turns taken count
high score (buggy)
generate button


##### sometimes bugs:
* opponent transforms not working?
* player able to drag to elements that don't interact and the turn passing (test) ?

##### definite bugs: 
* high score label does not record the final score

##### definite missing
* user selection of starting element
* random selection of AI's starting element
* reset button
* generate button needs polish
* tutorial text that appears/vanishes at start of game

##### efficiency improvements
* change when health drops below 0 to reset to 0 from being something inside the update function to being something that happens inside the elements class

#### make a function for randomizing opponent's starting element (complete, needs debugging)
AI picks first they just pick 1 of the 5 elements, randomly (finished)
* still needs debugging

##### make a function for randomizing opponent's turn selection (2 /3 finished)
* three choices for AI (same as player's three choices)
* rng with set of three
* if "generate" is selected - add 1 to value of AI's starting element (complete, needs debugging)
* if "transform" is selected - (complete, needs debugging) 
-- then do an rng of all the elements that the AI has values > 0 for (up to 5)
-- so for this option, there will be the first rng of 1-3, if "2" is rolled, AI will do another roll of up to 5 for which element they are going to "transform"
-- need an array that gets added to when an AI's element goes to a value greater than 0 - arrayOfAITransformableElements
-- the .count of this array is what get's rng 



##### Week 3

[goals for the week]
make the main menu scene (week 3)
add a play button
add a high score button

make the high score scene (week 3)
add a table with high scores and the names input for those high scores




#### Week 4

starting the polish
focus on art this week
add textures for each of the elementals
find graphical representations for each elements
implement textures - put pictures of elements on top of circles of corresponding colors
user testing

[goals for the week, should be finishing all core gameplay]
changes based on user testing
more user testing
apple developer account
submit to app store


#### Week 5

submitting to the App Store

read initial feedback on app store
plan marketing strategy/pitch/elevator speech


#### completed tasks
* make a button for selecting "generate" and add consequences (week 2 - 2 hours - complete - 2 hours taken)
* add "transforming" drag mechanism (week 2 - 4 hours - complete - 4 hours taken)
* add "balancing" drag mechanism (week 2 - 4 hours - complete - 2 hours taken)

[Back to top ^](#)