# Test Summary:
The project includes a comprehensive suite of unit tests to ensure correct functionality of all core components. Testing was conducted using JUnit, covering the following areas:

## 1. PlayerTest


   * Purpose: Verify score updates and initialization.


   * Tests:


      * Initial score is zero upon player creation.


      * Scores update correctly when adding or subtracting points.


   * Results: All tests passed successfully, confirming accurate score tracking.


## 2. QuestionTest


   * Purpose: Ensure proper handling of questions and answers.


   * Tests:


      * Correctly identifies answers as correct or incorrect, including case-insensitive checks.


      * Tracks whether a question has been answered.


      * Validates that all question fields (category, value, text, options, correct answer) are correctly set.


   * Results: All tests passed; questions respond correctly to user input.


## 3. JSONParser Test


   * Purpose: Load question data from JSON files reliably.

   * Tests:


      * Parsing a sample JSON file containing 25 questions.


      * Verifying that all question fields load correctly after parsing.

   * Results: JSON parser successfully loaded all questions with accurate field values, confirming proper JSON data handling.

## 4. CSV Logging Test


   * Purpose: Verify that game events are correctly written to a CSV log file.


   * Tests:


      * Logging a sample event into the system.


      * Writing logged events to a CSV file.

      * Checking that the CSV file is created and not empty.


      * Verifying that key fields (case ID, actor, activity, result) appear in the CSV row.

   * Results: All checks passed, confirming that event logging and CSV file generation work correctly.

## 5. CSVParser Test


   * Purpose: Validate that question data loads correctly from a CSV file.


   * Tests:


      * Parsing a CSV file containing 25 questions.


      * Verifying the total number of questions loaded.


      * Checking that all fields (category, value, text, options, correct answer) are accurate for selected questions.

   * Results: CSV questions were parsed successfully with correct field values, confirming reliable question loading.

## 6. Event Test


   * Purpose: Ensure proper initialization of Event objects.

   * Tests:


      * Creating an event with full parameters.


      * Verifying all stored fields such as case ID, player, activity, category, value, answer, result, and score.


   * Results:All event fields were initialized correctly, confirming accurate event construction.

## 7. GameBoard Test


   * Purpose: Verify that the game board grid is built correctly from categories and questions.

   * Tests:


      * Creating a list of questions across two categories.


      * Building the game board grid.


      * Checking that each question appears under the correct category column.

   * Results: The grid structure matched expectations, confirming correct game board generation.

## 8. GameOver Test


   * Purpose: Confirm that the game correctly identifies when all questions have been answered.

   * Tests:


      * Initial game setup with unanswered questions.


      * Checking that isGameOver() returns false at the start.


      * Marking all questions as answered.


      * Confirming that isGameOver() returns true afterward.

   * Results: Game-over logic functioned correctly in both scenarios.

## 9. GameReport Test


   * Purpose: Validate generation of full game reports from event history.

   * Tests:


      * Creating a sequence of events for a single player.


      * Updating the report generator with each event.


      * Generating the final report text file.


      * Verifying that the report contains the player name, categories, question texts, and final score.

   * Results: Report file was generated successfully with all expected details.

## 10. XMLParser Test


   * Purpose: Load question data from XML files reliably.
   * Tests:


      * Parsing a sample XML file containing 25 questions.


      * Verifying that all question fields load correctly after parsing.
   *Results: XML parser successfully loaded all questions with accurate field values, confirming proper XML data handling.



# Observations:
   * Tests assume properly formatted JSON and XML files.


   * Edge cases, such as missing or malformed files, can be handled in future iterations.
