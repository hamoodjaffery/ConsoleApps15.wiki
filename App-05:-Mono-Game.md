# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline.   You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this 

[ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
   
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Requirements (16 Marks) 

1. The player will move around the land and is required to collect the diamonds.
2. Enemy will be attacking from random directions, the player has to save himself either by firing the bullets or by running away from the enemy.
3. Player's score will increase by the number of time it shoots the enemy. Every time the player shoots the enemy, its score will increase by 20%.
4. Each move of the player will reduce its health.
4. The player is required to score 200% to win the game.
5. The player will die if it fails to collect the diamonds or if it is attacked by the enemy.
5. A graphical ground image is used as the game's background.
6. The game contains collision detection between the player and the enemy object, and between the player and diamonds.
7. A few extra features including, an animated player, an animated enemy, sound effects, rotation with movements in all directions is used.

#  Extra Features
By far the simplest game to go for is one where each sprite is simply a single image, and the player controlling the player sprite can only move in 2 or 4 directions.  The following extra features are ranked in order of difficulty.

1. Player and the Enemy Sprite can moves in all directions.
2. Sprites with a single animation is used
3. Sprites with one animation for each of 4 directions is used.
4. Firing projectiles is used.

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.
# Game Use Case Diagram (16 Marks)

<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/App%2005%20Use%20Case.png" />

# Use Case Description (20 Marks)

https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Docs/App%2005%20Documentation1.pdf

# Game Class Diagram (20 Marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20Class%20Diagram.jpg" />

                                    ### Gameclass and Controllers ###
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Game%20class%20and%20Controllers.jpg" />

                                    ### Sprites using inheritance ###
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Sprites%20using%20inheritance.jpg" />

## Screen Shots (16 Marks)
             Main game screenshot
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/app05%20screenshot%20score.PNG" />

             Game win screenshot
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/app%2005%20screenshot%20winner.PNG" />

             Game lost screenshot
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/app05%20screenshot%20loser.PNG" />

## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration of winning the game is done*

*A live demonstration of loosing the game is done*

# Evaluation (20 Marks)

1. Essentially the game design is simple. Adding more contents would make the game more interesting.
2. Enumeration of three different diamonds is being used.
3. Coin sheets are used as enumeration.
4. The enemy is only one, adding more enemies will make the game more realistic. 
5. The player can only gain health by collecting diamonds, so adding more items will enhance the game.
6. The player is losing health on each move, adding something more challenging would be much better. For instance, the enemy can have different ways of killing the player.

