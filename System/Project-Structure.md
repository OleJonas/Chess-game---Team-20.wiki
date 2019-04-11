**Libraries used**
- HikariCP: Library allowing for connection-pooling. Made by Brett Woolridge: https://brettwooldridge.github.io/HikariCP/ 
- JDBC: Java Database Connectivity, library for communicating with database.
- JUnit: Library for unit-testing.
 
**Our projects source code is split up into four different packages:**
 
**Database:**
 
- Contains classes that communicate with the database. This package uses the hikari library for connection pooling.

**Game:**
 
- Contains classes that creates the logic of the game and uses the class GameEngine as an interface for the rest of the project

**GUI:**

- Contains classes that create and show items and interactives on the application window and uses the classes from the previous folders to operate. The package uses the JavaFX library to create the GUI. GUI is split into three packages: GameScene, LoginScreen and MainScene. This package also contains the class "Main" which calls main() to start the entire program.

**Tests:**

- Has two classes for JUnit tests that test the main logic involved in the game. This logic lies in the "Game" package.