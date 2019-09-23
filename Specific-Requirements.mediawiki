3. Specific Requirements This section contains all of the functional and quality requirements of the system. It gives a detailed description of the system and all its features.
3.1 External Interface Requirements This section provides a detailed description of all inputs into and outputs from the system.

3.1.1 User Interface
Upon opening the app the user will be presented with iconographic representations of each game. The most recently played game will be in the front. These will be displayed in a pseudo-3D carousel style, where the currently selected game is in front, and other games are seemingly slightly deeper into the screen. Pressing on the carousel and moving left or right will spin the carousel to bring the desired game to the forefront. Clicking on the game at the forefront of the carousel will launch the forefront game. Clicking on the sides of the carousel, or dragging the carousel, will rotate the carousel. Depending on Player’s preference of touch screen or button controls, rotation of carousel menu shall be locked to those settings only.

Below the carousel will be a button for launching the gauntlet mode. Upon launch of Gauntlet Mode, all games shall be set to random, and before you play the game, you are given the option to choose your difficulty and once said difficulty is set, the game mode will launch upon selection.
Below those will be checkboxes for turning on or off the music and SFX across the entire app, there will be further controls for controlling music and SFX for each individual game, rather than across the whole app.
Each game will have its own method of user interface with game-specific features and game modes, but all will include a menu allowing for modifying relevant features of that game, turning on and off the music and sound fx of that game only, and returning to the main menu. 

*Upon development, we will be implementing the usage of a doubly (or circular) linked list for the carousel game list to keep the game from reaching the end of the list itself. Options shall be done using a menu function, simple or complex, and creating sublevels of each menu that will be transverse into the game menu. Each game mode shall have a smaller version of the menu options, but shall be given limited options that will only affect that game only. 

*(Edited on 09/20/19 by Gerardo at 11:00PM. Comment suggestion by Adrian)

3.2 The Games. This section will describe each of the individual games

3.2.1 Tetris - Gerardo - Created by Soviet Russian Software Engineer, Alexey Pajitnov, this iconic and classic game has you drop sets of tetrominoes into a stack, and clearing rows of tetrominoes to reset the empty stack based on what rows were cleared off. 

3.2.1.1 Menu
*Sound Fx On/Off
*Music On/Off
*Order set of Teterminos On/Off (Research)
*Palette Swap

3.2.2 Puzzle Bobble - Gerardo - Created by Taito Corp., a subsidiary of Square Enix, this game is based on matching tiles. It holds immense popularity on the mobile market. Game consists of mascots, dinosaurs, Bub and Bob, whose original mission was to save their girlfriends from the antagonist, “Baron Von Blubba.” (1)

3.2.2.1 Menu
*Sound Fx On/Off
*Music On/Off
*Reticle Pointer On/Off
*Skip Level

3.2.3 Chess - Quinton - This is a game where one player is playing against a computer and set to defeat said computer by killing or trapping the King. In the game, there are 16 pieces for each side, 8 pawns, 2 rooks, 2 knights, 2 bishops, a queen and a king. In the classic game of chess, there are two colors black and white. The board is 8 x 8. 

3.2.3.1 Menu
*Sound Fx On\Off
*Music On\Off
*Color Choice
*Ai or Just Easy, Medium, or Hard Difficulty

3.2.4 Checkers - Quinton - Player is playing against a computer. The board is 8 x 8 and there are 12 pieces for each player. The classic colors are red and black. The basics for this game is to jump over the opponent's pieces, capturing them, and be the only player left on the board. When a player gets to the opposite end side of the board, the player's piece gets to turn into a king. In doing this, the player piece can move forward or backward on the board. The goal of the game is to be the one with only your game pieces on the board.  

3.2.4.1 Menu
*Sound Fx On\Off
*Music On\Off
*Color Choice
*Difficulty i.e. Easy, Medium, or Hard.... or just an Ai

3.2.5 Snake - Marc - Player is presented with a constantly moving snake on the screen. The snake will speed up over time (optional). Two buttons at the bottom of the screen will allow the player to turn the snake left or right (from the snake’s perspective). The player’s score will slowly deplete over time. Food pellets will appear randomly on the screen. Colliding with these pellets will increase the player’s score as well as the length of the snake. Colliding with any portion of the snake or (optionally) the walls will end the game. The goal is to achieve the highest score possible.

3.2.5.1 Menu
*Sound Fx On\Off
*Music On\Off
*Wall Collision On\Off
*Speed Up On\Off

3.2.6 Sudoku - Marc - Sudoku is a number based puzzle game. The screen consists of 81 boxes (9 x 9) divided up into 3x3 sections. Within each row, column and section only one of each digit 1-9 can appear. The puzzle will start with a small number of boxes filled. The more boxes filled in at the beginning, the easier the solution will be to find. The puzzle is solved when all boxes have been successfully filled in. The numbers 1 - 9 will appear above the grid. Selecting a number then a grid box will fill in that number in that location. A hint button will appear below the grid. Pressing this will fill in a valid number. The app will produce random games by filling in sections 0, 4, and 8 with a random series of the nine numbers. Then each subsequent box will be populated by removing all numbers currently in the same row and column from the list of nine numbers, then randomly select from the remaining numbers. Once the puzzle is completely filled, a small number of digits (based on difficulty) will be selected to be displayed as a starting point. An algorithm will then ensure the puzzle is solvable before presenting it to the player. That same algorithm will also be used to implement the hint system.

3.2.6.1 Menu
*Sound Fx On\Off
*Music On\Off
*Allow Notes On\Off
**Allows for entering multiple numbers in each box to make educated guesses
*Highlight Errors On\Off
**Automatically highlight conflicts within rows, columns, or sections.

3.2.7 Picross - Robert - Picross is a number based puzzle game. The screen consists of (N x M) squares, where N and M are usually equal, with higher difficulties having higher values for N and M. A subset of all the squares in the grid should be filled, where depending on the game mode, the result should be some form of pixel art. Puzzles should be solvable with logic alone, and one should not have to rely on things like symmetry. Each row and column has a series of one or more numbers next to it, indicating how many squares should be filled in and in what order. Where 4 9 3 means, after some leading squares that shouldn’t be filled in (minimum 0), you fill in 4 squares, then there is a gap of at least 1 square that shouldn’t be filled, followed by 9 squares that should be filled, followed by another gap where at least 1 square should not be filled, followed by 3 that should be filled, followed by squares that shouldn’t be filled (minimum 0). As you fill in more squares, the puzzles should be easier to solve and narrow down what the next move should be. The more 0s and larger numbers at the margins of the puzzle, the easier the puzzle is to begin. The puzzle is solved when all the boxes that should be filled are filled. You may also mark boxes that shouldn’t be filled, this is not mandatory to win but may be done for posterity and clarity.
*Premade puzzles
*Randomized puzzles
*Most recent personal high scores per puzzle
*An AI that will run before the player gets to view the puzzle, to test if a puzzle is solvable (for randomized puzzles), and hints can be drawn from once the puzzle is given to the player.

3.2.7.1 Menu
*Sound Fx On\Off
*Music On\Off
*Undo and Redo
*Allow Notes On\Off
*Touch controls where you touch buttons to switch between filling in or marking, and then click directly on the puzzle to make changes.
*Button controls where rather than clicking directly on the puzzle, you click left right up down to move your cursor, and you touch buttons to fill in or mark.
*A cursor mode that's 3 by 3 rather than a single square, where you still only mark the middle square of the cursor, but if there are assumptions that can easily be made about the adjacent squares, it auto-fills them.
*A hints button to draw from the AI.
*Check for mistakes.
*The option to zoom in, which will be useful for larger puzzles especially in touch mode.

3.2.8 Minesweeper - Robert - Minesweeper is a number based puzzle game. The screen consists of (N x M) squares, where N and M are usually equal, with higher difficulties having higher values for N and M. A subset of all the squares in the grid are “mines”, which should not be filled. The user may click on squares to reveal them, and the first square clicked should be a space that does not contain a number, procedurally generating a puzzle around where the user chose to start the puzzle. Every bubble of one or more empty spaces is bordered by one space with a number in it, including diagonally adjacent spaces. Clicking on an empty space will reveal these bubbles and all these bordering spaces automatically. Numbers in a space can range from 1 to 8, where the number indicates how many spaces around them are actually mines. The puzzle is solved when all the mines are marked. The game is lost if the user reveals a mine. Revealing all the squares is not a mandatory win condition.

3.2.8.1 Menu
*Sound Fx On\Off
*Music On\Off
*Allow Notes On\Off
*Touch controls where you touch buttons to switch between filling in or marking, and then click directly on the puzzle to make changes.
*Button controls where rather than clicking directly on the puzzle, you click left right up down to move your cursor, and you touch buttons to fill in or mark.
*A cursor mode that's 3 by 3 rather than a single square, where you still only mark the middle square of the cursor, but if there are assumptions that can easily be made about the adjacent squares, it auto-fills them.

3.2.9 Pinball - Andy - A classic pinball game. The player controls a ball launcher and two paddles near the bottom of the pinball machine. Once the player launches the ball the player must keep the ball from falling through the area between the paddles by hitting the ball back up towards the upper part of the play area. Points are given for object hit by the ball.

3.2.9.1 Menu
*Sound Fx On\Off
*Music On\Off
*Ball Speed modifications
*Physics Mod

3.2.10 Free Flow - Andy -A game where a player has to fill their playing board with flows. Flows are created when a player connects two matching symbols/colors to each other by tracing a path to one another along the grid board. Paths cannot cross one another and in order to win, the player must fill the entire board.

3.2.10.1 Menu
*Sound Fx On\Off
*Music On\Off
*Randomizer
*Timer settings
 
3.3 Gauntlet Mode, a mode where you play smaller versions of the other games, in a fast-paced sequential gauntlet

3.3.1 Menu
*Level Difficulty, where higher difficulty gives you much less time per puzzle
**Easy
**Normal
**Hard
**Lunatic (Unlockable) - This mode shall be locked until certain achievements are met, and Lunatic shall take the challenge one step further by reducing the timer for each game to ludicrous levels. Discretion is advised...
 
3.4 Master Settings Menu
*Sound Fx On\Off
*Music On\Off
*Credits

3.5 Technology - This project will use Unity as a framework for developing both the user interface as well as each of the games, using C# (4). It will be deployed on iOS and Android (13).

Wiki created by Gerardo, Quinton, Marc, Robert, and Andy