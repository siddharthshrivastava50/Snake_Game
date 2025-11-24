🐍 Java Swing Snake Game
This is a classic Snake Game implemented in Java using the Swing framework.

✨ Features
Classic Gameplay: Control a growing snake to eat food while avoiding collisions with itself and the boundaries.

GUI Implementation: Uses javax.swing.JFrame and javax.swing.JPanel for a graphical user interface.

Game Loop: Implemented using javax.swing.Timer and the ActionListener interface to handle game updates and redraws at a fixed DELAY.

Keyboard Control: The snake is controlled using the Arrow Keys (Up, Down, Left, Right).

Collision Detection: Checks for two types of "Game Over" conditions:

Self-Collision: Head hitting any part of the body.

Wall Collision: Head hitting the game boundaries.

Score Tracking: Displays the current score based on the number of food items eaten.

Simple Rendering: Uses java.awt.Graphics to draw the game elements (snake, food, score, and game over screen).

🚀 How to Run
Prerequisites: You need a Java Development Kit (JDK) installed on your system.

Save the Code: Save the provided code into a file named SnakeGame.java.

Compile: Open a terminal or command prompt and compile the Java file:

javac SnakeGame.java

Run: Execute the compiled class file:

java SnakeGame

🕹️ How to Play
Start: The game starts automatically upon running.

Movement: Use the Arrow Keys (Up, Down, Left, Right) to change the direction of the snake's head.

Objective: Guide the red snake head to the green food block.

Growth: Eating food increases the snake's length and the score.

End Game: The game ends if the snake's head collides with the black snake body or the blue game border.

💡 Code Structure Highlights
The main class SnakeGame extends JPanel and implements ActionListener (for the game loop) and KeyListener (for input).

x[] and y[] Arrays: Store the coordinates for each segment of the snake's body.

actionPerformed(ActionEvent e): This method is called repeatedly by the Timer, driving the game logic (move(), checkFood(), checkCollisions(), repaint()).

move(): Updates the position of the snake by shifting the body segments and moving the head based on the current direction.

newFood(): Generates the next food location at a random, grid-aligned coordinate.

keyPressed(KeyEvent e): Handles user input to change the snake's direction, preventing immediate reversal (e.g., cannot go right if currently moving left).
