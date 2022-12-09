# Breakout_Final

## High level description
Breakout is a game where layers of bricks spawn in the top third of the screen and the goal is to destroy them all by repeatedly bouncing a ball off of a paddle into the bricks

## Background Information
When playing this game the trajectory of the ball off the paddle is determined by where on the paddle it was hit. So if the ball made contact with the far right side of the paddle the ball would then bounce at a sharp right angle.

## Description of Design
For the description of the code I'm going to go through each of the modules and the components of each like a web

### Top Level Module (BreakoutControl.v)
-To start we register our 4 inputs as **Left**, **Right**, **Strt**, and **rst**. And our outputs as all of the VGA outputs from the supplied VGA module <br />

-The wires for all of the collisions that interlock in between the module instantiations 

-Parameters to determine starting position of blocks

-This module has a FSM that splits the game into 1 of 4 different states (**Start**, **Play**, **Win**, or **Lose**) depending on where the ball is and how many  blocks are hit<br />

-It also has a piece of code that cuts the 50Mhz clock to a 25Mhz clock for the VGA module.<br />

-It contains a loop that cycles through all of the pixels of the screen using the 25Mhz clock

-Finally it instantiates all of the _block_, _VGA_, _ball movement_, _paddle movement_, and _60hz clock _modules 

### Block Module (Block.v)
-inputs **60hz clock**, **rst**, **start**, **ball coordinates**, **starting coordinates**. <br />

-outputs hitx signal(whether the block was hit or not), topbotcol (signals a collision on the top or bottom on the block), and a LRcol (signals a collision on the left or right side of the block)

-There is a FSM in this module that has the states of **Start**, **init**, **display**, **hit**, **tb**, and **lr**

* Start
   - This is the starting state when the rst button is pressed
* init
   - This initializes outputs to  "<= 1'b0" to make sure they are off
* display
   - This state repeats until it detects that the ball coords are withing the boundary of the block and sets next state to either **lr** or **tb**
* lr
   - This sets **LRcol** and **hitx** to 1'b1 and moves to **hit** state
* tb
   - This sets **topbotcol** and **hitx** to 1'b1 and moves to **hit** state
* hit
   - This sets **hitx** to 1'b1, **topbotcol**, and **LRcol** to 1'b0 continuously. It also loops through this state until rst is pushed.

### 60hz Clock (Counter.v)
-This module gets inputs 50Mhz clock and rst
-This module outputs clk60 (a 60hz clock)

-For this module I created a counter like the example in class where I start by registering a 26 bit variable named tick. I then divide 50million by 60 to figure out how many 50Mhz clk cycles are needed for 1/60th of a second. After getting that number I just had tick increase by one every clock cycle and until the desired number was reached, then set the clk60 output to 1'b1 and tick back to 0. This process is repeated to generate a 60hz clock which makes the game playable for the human eye.

### Paddle Movement (Paddlemove.v)
-This module is used for moving the paddle and letting the ball movement module know what kind of collision is detected from the paddle. 
-inputs **rst**, 50Mhz clock, 60hz clock, **Left**, **Right**, **start**, and ball coords
-outputs **padx**, **pady**, **Padcol**, and **PadAng**
-Parameters 

-This module contains an FSM that contains that states, **Start**, **Wait**, **MoveL**, and **MoveR**

* Start
   - This state repeats until the start button is pressed
* Wait
   - This state as the paddle appear where it is until the left or right button is pressed then it will set the next state to MoveL or MoveR or loop through the Wait state. This also detects where the ball is located and sends a signal to the ball movement module depending on the section of the paddle that the ball hit
* MoveL
   - This state moves the paddle left in increments of 1 pixel as long as the left button is held down and will stop if it hits the left screen edge
* MoveR
   - This state moves the paddle right in increments of 1 pixel as long as the right button is held down and will stop if it hits the right screen edge

### Ball Movement (Ballmove.v)
-This module gets signals based off of where the ball is and will change its trajectory based off of what collision signal is detected
-inputs rst, 50Mhz clock, 60hz clock, start, all block collisions, and paddle collisions
-outputs ball coordinates and whether the player has lost the game due to missing the ball(L)

-There is a FSM with the states Start, Startpos, Startmove, Move, SwitchL, SwitchR, SwitchY, Padcol, and Done

* Start
   - immediately goes to Startpos and sets ball coordinates to starting position
* Startpos
   - loops itself until start button is pressed then changes states to Startmove
* Startmove
   - changes next state to Move and sets the ball movement to go straight down
* Move 
   - this will loop through Move and increment the ball x and y position by the determined values based off of the most recent collision detected
   - if top or bottom block or ceiling collisions are detected it will go to the Switchy state and change the trajectory accordingly.
   - if left or right block collisions are detected it will go to the Swtichx state and change the trajectory as needed
   - if padcol is detected then Padcol is the next state
   - the UD and LR registers are what tell the move state what direction the ball needs to go with a section of if else functions
* Switchy
   - this state detects if the ball is going up or down based on UD and flips it
* SwitchL
   - this state detects if the ball is contacting at a sharp angle or a 45degree angle and flips the LR to what it needs to be
* SwitchR
   - this state is similar to the SwitchL but it is just with the right side
* Padcol
   - has a case statement that is dependent on the padAng bus signal that is from the paddlemov, this signal will tell the case what the new LR trajectory of the ball needs to be
* Done
   - this will loop through itself and continuously send L <= 1'b1; if the ball passes the bottom of the screen to signal that the user has lost

### Display Module (Display.v)
-inputs x and y positions of everything, clk, rst, and all of the hit wires of the blocks
-outputs and a 3bit color signal that goes to the VGA module

-This module uses the loop in the top level module that loops through all of the pixels on the screen to detect what pixel is going to be displayed and then the display module compares that pixel to the coordinates of all other components in the game and will output the appropriate color if something is supposed to be displayed and will have a default background color if not

-There is a FSM that has Start, xypos, black, colour, white, Win, and Loss

* Start
   - loop itself until start button is pressed
* xypos
   - detects the pixel that is needs the color signal to be set and compares it to the locations of all the components and will send the next state to whatever color state you want for that particular component, but it will default to a color if nothing is detected. If the pixel is where a block should be but the hit signal for that block is on, then the pixel will display the default color.
* For black, colour, white, Win, and Loss
   - the black, colour, and white cases just set the color output to a particular color
   - the Win and Loss cases will display the entire screen as a color to show the user whether they have won or lost

### VGA Module (vga_adapter.v)
- I DID NOT WRITE ANY OF THE VGA MODULE CODE
- I obtained this code from Lukas Tackett ([tacketle@miamioh.edu](mailto:tacketle@miamioh.edu)) via email who claimed to have received it from Chris Lallo ([Lalloct@miamioh.edu](mailto:Lalloct@miamioh.edu))

## Video of a Working Example 
https://youtu.be/wZkH2jibl4Q 