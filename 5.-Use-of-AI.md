Use of AI
1. Loading questions from a JSON file

AI Prompt:
“I’m loading questions from a JSON file. What’s the usual way to loop through items in a JSON array in Java?”

Member: Ana
Date Used: 10/11/2025

Response:
Most JSON libraries let you call something like getJSONArray() and then iterate using a standard for loop. Just convert each element into the object you need.

2. Player class score method

AI Prompt:
“Is it okay for my Player class to have a method that adds or subtracts points, or should I split it?”

Member: Ana
Date Used: 12/11/2025

Response:
Keeping score-related logic inside the Player class is perfectly fine — it keeps responsibility focused and clear.

3. Unit tests for initial and updated values

AI Prompt:
“For my unit tests, should I check both the initial values and updated values?”

Member: Kelly Ann
Date Used: 16/11/2025

Response:
Yes, it’s common practice to assert initial state and then assert expected changes after method calls.

4. Handling missing XML tags

AI Prompt:
“When using XML parsers, do I have to handle missing tags manually?”

Member: Kelly Ann
Date Used: 10/11/2025

Response:
Usually yes — it’s good to add a simple null check or default value in case a tag isn’t present.

5. Storing answered questions as boolean

AI Prompt:
“If a question has been answered already, should I store that as a boolean?”

Member: Ana
Date Used: 21/11/2025

Response:
A boolean flag works well. It’s lightweight and easy to check before allowing the question to be used again.

6. Trimming whitespace in CSV

AI Prompt:
“Should I trim whitespace when reading CSV values?”

Member: Anya
Date Used: 17/11/2025

Response:
Yes, trimming avoids issues with extra spaces affecting comparisons or parsing.

7. Handling optional fields in JSON

AI Prompt:
“I want to handle optional fields in JSON, should I check for null?”

Member: Anya
Date Used: 17/11/2025

Response:
Yes, checking for null prevents runtime errors if some fields are missing.

8. Structuring a turn-based game loop

AI Prompt:
“What’s a good way to structure a turn-based game loop?”

Member: Ana
Date Used: 20/11/2025

Response: while (!isGameOver()) {
 for (Player p : players) {
  if (isGameOver()) break;
        runPlayerTurn(p);
    }
}

9. Writing unit tests for game logic

AI Prompt:
“How do I write unit tests for game logic in Java?”

Member: Kelly Ann
Date Used: 25/11/2025

Response:
Use JUnit to test each class and method individually, like verifying score updates, correct answers, and parsing of question files.
You can iterate over the list of players in each round, prompt for input, evaluate answers, and update scores before moving to the next player.

10. Using Scanner to parse CSV and XML

AI Prompt:
“Can I use a scanner to parse CSV and XML files?”

Member: Anya
Date Used: 18/11/2025

Response:
Yes, you can use a Scanner to parse both CSV and JSON files; it’s suitable for reading line by line and splitting content based on delimiters or patterns. 
Scanner scanner = new Scanner(new File("questions.json"));
scanner.useDelimiter("\\Z"); // read entire file
String jsonText = scanner.next();
JSONObject json = new JSONObject(jsonText);
scanner.close();

11. Parsing XML files effectively

AI Prompt:
“How can I effectively parse XML files?”

Member: Anya
Date Used: 19/11/2025

Response:
To parse XML files effectively, you can use a DocumentBuilderFactory to create a DocumentBuilder that parses the XML into a DOM Document, then traverse elements using NodeList to extract the needed data. DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
DocumentBuilder builder = factory.newDocumentBuilder();

 // Parse XML file into a document
 Document document = builder.parse(xmlFile);
            document.getDocumentElement().normalize();

 // Get a NodeList of all "question" elements
 NodeList questionList = document.getElementsByTagName("question");

12. Creating a text-based game board

AI Prompt:
“How can I create a text based game board in Java?”

Member: Kelly Ann
Date Used: 21/11/2025

Response:
A text-based game board in Java is a console representation of a game’s state—typically a grid or list—where each cell displays information like categories, scores, or questions, and can be updated dynamically as players take turns. int maxRows = grid.stream().mapToInt(List::size).max().orElse(0);

for (int i = 0; i < maxRows; i++) {
    System.out.print("|");
    for (int j = 0; j < categories.size(); j++) {
        List<Question> col = grid.get(j);
        String text = (j < col.size() && !col.get(i).isAnswered()) ? col.get(i).getValue() + " pts" : " ";
        System.out.printf(" %-15s |", text);
    }
    System.out.println();
}

13. Writing to a text file

AI Prompt:
“How to write to a text file?”

Member: Kelly Ann
Date Used: 19/11/2025

Response:
In Java, the simplest way to write to a text file is using PrintWriter or FileWriter.
try (PrintWriter pw = new PrintWriter(new FileWriter("output.txt"))) {
 pw.println("Hello, world!");
 pw.println("Another line of text.");
} catch (IOException e) {
    e.printStackTrace();
}

14. Checking all questions answered

AI Prompt:
“How can I check that all questions in a game have been answered once the game is completed?”

Member: Ana
Date Used: 20/11/2025

Response:
You can check if all questions have been answered by iterating over the list of questions and verifying each one’s status. boolean allAnswered = questions.stream().allMatch(Question::isAnswered);

15. Throwing IOException

AI Prompt:
“When should I throw an IOException?”

Member: Kelly Ann
Date Used: 13/11/2025

Response:
You should use throws IOException whenever your method performs file I/O or relies on classes that can fail while reading/writing data.