# Project: Classic Snake Game
*Description:* A dynamic, graphical application where the player controls a snake that grows in length as it consumes food, avoiding collisions with walls and its own body.

## Technologies Utilized
* *Language:* Python 3.14
* *Library:* Turtle Graphics (for the GUI and rendering)
* *Tools:* VS Code (IDE)

## Installation and Execution
1. Ensure Python 3.12+ is installed on your system.
2. Download the snake.py file.
3. Open your terminal/command prompt in the folder containing the file.
4. Run the command: py snake.py
5. *Note:* Click the game window once it opens to enable keyboard controls.

## System Functionalities
* *Real-time Movement:* Snake moves continuously in four directions.
* *Input Processing:* Responsive controls using W, A, S, and D keys.
* *Score Tracking:* Real-time scoreboard updates as food is consumed.
* *Collision Detection:* Automatic game reset upon hitting boundaries or the snake's tail.
* *Growth Logic:* New segments are added to a list and follow the head's coordinates.

## Explanation of Algorithms
* *Segment Following Algorithm:* To move the tail, the system uses a for loop that iterates through a List in reverse order. Each segment is moved to the coordinates of the segment ahead of it ($segments[index] \rightarrow segments[index-1]$).
* *Collision Logic:* Uses mathematical distance checking ($head.distance(food) < 20$) to trigger growth and coordinate randomization.

## Visual Representations
See attached screenshots in the project folder (snake_gameplay.png).

## Contributors
* *Lead Developer:* Tuana Xhemaili
* *AI Collaborator:* Gemini (Guided stage-by-stage implementation and debugging)