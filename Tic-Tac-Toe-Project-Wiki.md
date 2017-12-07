# **Tic Tac Toe**


## Introduction
Our final project for ECE 287 is a Tic Tac Toe game written in VHDL and suited for an Altera DE2-115 FPGA. The monitor used to display our VGA has a resolution of 1280 x 1024 pixels and a 60Hz refresh rate. It is controlled by switches SW0 to SW17 on the Altera board. Each switch designates a single move in a single square on the tic tac toe board; switches SW17 through SW9 control player one’s moves, while switches SW8 through SW0 control player two’s moves. Player one’s moves are represented by cyan squares, and player two’s moves are represented by magenta squares. To begin the game, you press KEY(0) on the board and the white grid of the tic tac toe board appears. Once a player has won the grid changes from white to the color of the player who won and then disappears. Once the grid has disappeared, you will switch the switches used back to 0 and you are able to push KEY(0) and begin the game again. Once a player wins twice you are able to push KEY(3) for player one or KEY(2) for player two and their respective colors will take over the screen, indicating that they have won the game. 

### Design 

Code and block diagram contained on separate pages. Top level block diagram screenshots begin with a complete screenshot covering the entire schematic, followed by zoomed in pictures to see detail of each block. The VGA controller code is in a separate page and the image generator code is also in a separate page. 

As shown in the code, the VGA controller code uses a mux (this code was borrowed from our resource), while the image generator code uses mainly if statements to generate our grid, squares, switches, and buttons. The vast majority of the image generator code was written completely by us (which is highlighted in the code). 

### Contributions

We, Nicole Sherman and Emma Ostrowski, created this project. As partners, we worked on the entire project together. We made sure our schedules aligned so we were able to work on the project together, meeting outside of scheduled lab time. Our ideas came together to produce the final project. We worked through every error together to find solutions. 

In terms of duties performed, Nicole physically typed the majority of the code. She accomplished the steep task of producing over 500 lines of code for our project. 

Emma researched how to design the code and found out online how to fix the problems that we had encountered while doing so. 

And together, we collaborated and were able to explain parts of the code to each other when one of us found something confusing or troubling. We each put as much time and effort into this project as we could, which was just about equal for both of us. 

### Known Issues

**Issues**: 
1. If a switch for player 1 is equal to ‘1’ you can override the same box if the same switch for player 2 is equal to ‘1’, but not the other way around. We do not want this to happen. 

2. Nothing occurs on the screen when they players tie, or neither of the players win. You must switch all of the used switches back to 0 and begin again. 

3. Once a player wins twice and you push the corresponding button of the winning player, a screen with the players color appears but when you release the button the screen goes away instead of staying. 

**Possible Solutions:** 
1. A solution for this could possibly be to put each of the players in separate processes therefore having them run simultaneously instead of player two after player one. Or, we could also find a way to store the information in a signal or variable when player one has already had the box occupied so that player two would no longer be able to override the box. 

2. We could program so that if 9 switches are equal to '1', but is not equal to any of the winning possibilities, begin the game again. 

3. We tried to use a third variable set to '1' once the button was pushed and then use that variable as an if statement saying If(variable = 1) then do the following but it was not appearing to work. This code worked for the reset button but we are unsure why the same code did not work for the winning buttons. 

### Intellectual Property

IP: What is your IP in all of your code? Our code written from scratch is highlighted on the pages containing code. 
Merits: Jack Knoll helped us to change the clock and dimensions to display the vga screen from code we borrowed from an eewiki site (referenced below).
Austin Schaper helped us when working out issues with our button.  

## Conclusion

Creating this project was a great challenge for us, as we knew very little about VGA before starting and we relied heavily on it for the entirety of our project. We wrote over 500 lines of code, consisting of primarily if statements, which became repetitive at times. This project took longer to create than it may appear to an outside viewer. But overall, we are satisfied and proud of our work and what we accomplished in the time given. 

### References

https://eewiki.net/pages/viewpage.action?pageId=15925278 
