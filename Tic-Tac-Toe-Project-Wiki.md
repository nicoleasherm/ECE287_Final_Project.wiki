# **Tic Tac Toe**


## Introduction
Our final project for ECE 287 is a Tic Tac Toe game written in VHDL and suited for an Altera DE2-115 FPGA. The monitor used to display our VGA has a resolution of 1280 x 1024 pixels and a 60Hz refresh rate. It is controlled by switches SW0 to SW17 on the Altera board. Each switch designates a single move in a single square on the tic tac toe board; switches SW17 through SW9 control player one’s moves, while switches SW8 through SW0 control player two’s moves. Player one’s moves are represented by cyan squares, and player two’s moves are represented by magenta squares. The tic tac toe board is white until a player wins. When a player wins, the board changes its color to the color of the winning player. 


### Design 

Explain your design - Include a top level block diagram 

Separate hardware blocks into different sections (or pages)


### Contributions

We, Nicole Sherman and Emma Ostrowski, created this project. As partners, we worked on the entire project together. We made sure our schedules aligned so we were able to work on the project together, meeting outside of scheduled lab time. Our ideas came together to produce the final project. We worked through every error together to find solutions. 

In terms of duties performed, Nicole physically typed the majority of the code. She accomplished the steep task of producing over 500 lines of code for our project. 

Emma researched how to design the code and found out online how to fix the problems that we had encountered while doing so. 

And together, we collaborated and were able to explain parts of the code to each other when one of us found something confusing or troubling.  


### Known Issues (if any)

**Issues**: Highlight any known issues you may have or bugs that you were unable to resolve 
If a switch for player 1 is equal to ‘1’ you can override the same box if the same switch for player 2 is equal to ‘1’, but not the other way around. We do not want this to happen. A solution for this could possibly be to put each of the players in separate processes therefore having them run simultaneously instead of player two after player one, or we could also find a way to store the information when player one has already had the box occupied so player two would no longer be able to override the box. 

**Possible Solutions:** For each of the issues, try to identify a possible solution
May be linked to the use of a single process so perhaps using more than one process so that the processes run parallel to each other will stop this problem


## Intellectual Property

IP: What is your IP in all of your code? Highlight the code that you have written from scratch
Merits: Identify code/help you received from another student in the class. Mention the student's first and last name. 


## Conclusion

Creating this project was a great challenge for us, as we knew very little about VGA before starting and we relied heavily on it for the entirety of our project. We wrote over 500 lines of code, consisting of primarily if statements, which became repetitive at times. This project took longer to create than it may appear to an outside viewer. But overall, we are satisfied and proud of our work and what we accomplished in the time given. 


### References

https://eewiki.net/pages/viewpage.action?pageId=15925278 
