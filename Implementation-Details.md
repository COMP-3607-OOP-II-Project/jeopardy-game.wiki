Implementation Details:
Environment Setup
Java Development Kit (JDK): Version 17 or higher.


IDE: Visual Studio Code.


Testing Framework: JUnit 4.


Dependencies: Standard Java libraries.


Project Setup
Clone or download the repository from GitHub.


Ensure that the question files are in the correct folder:


sample_game_JSON.json for JSON questions.


sample_game_XML.xml for XML questions.
sample_game_CSV.CSV for CSV questions


Maintain the folder structure as provided to ensure parsers locate files correctly.


Running the Project
Open the project in your IDE.


Compile all classes.


Run the Main class to start the game. 


Follow on-screen prompts to select players, load questions, and play.


Executing Tests
Run the test classes (PlayerTest, QuestionTest, JSONParserTest, XMLParserTest, CSVParserTest, EventTest, GameBoardTest, GameOverTest, GameReportTest, CSVLoggingTest) using JUnit to validate functionality. 


All tests should pass, confirming correct score updates, question parsing, and game logic.


Additional Notes
JSON and XML files must be formatted exactly as in the provided examples.


