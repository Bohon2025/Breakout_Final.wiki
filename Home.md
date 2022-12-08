# Breakout_Final

## High level description
Breakout is a game where layers of bricks spawn in the top third of the screen and the goal is to destroy them all by repeatedly bouncing a ball off of a paddle into the bricks

## Background Information
When playing this game the trajectory of the ball off the paddle is determined by where on the paddle it was hit. So if the ball made contact with the far right side of the paddle the ball would then bounce at a sharp right angle.

## Description of Design
For the description of the code I'm going to go through each of the modules and the components of each like a web

### Top Level Module (Breakout_Control)
-To start we register our 4 inputs as Left, Right, Strt, and rst. And our outputs as all of the VGA outputs from the supplied VGA module <br />

-The wires for all of the collisions that interlock in between the module instantiations 

-This module has a FSM that splits the game into 1 of 4 different states (Start, Play, Win, or Lose) depending on where the ball is and how many  blocks are hit<br />

-It also has a piece of code that cuts the 50Mhz clock to a 25Mhz clock for the VGA module.<br />

-Finally it instantiates all of the block, VGA, ball movement, paddle movement, and 60hz clock modules 

### Block Module (Block)
-This module intakes the 50Mhz clock, 



## Video
https://youtu.be/wZkH2jibl4Q 