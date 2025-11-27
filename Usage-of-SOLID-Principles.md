# Usage of SOLID Principles:
The system was designed following the SOLID principles to create a clean, maintainable, and flexible object-oriented structure:

* Single Responsibility Principle (SRP): Each class has one clear job. For example, Logger only records events, JeopardyGame handles game logic, and CSVParser is responsible solely for parsing CSV files.


* Open/Closed Principle: The system is open for extension but closed for modification. This means new game types, question parsers, or observers can be added by creating new classes that extend existing ones, without changing the existing code. 


* Liskov Substitution Principle: Subclasses like JeopardyGame can be used wherever their abstract superclass GameTemplate is expected, without breaking the program. This ensures polymorphism works smoothly throughout the game engine. 


* Interface Segregation Principle: Interfaces are focused and specific. For instance, GameObserver and QuestionParser include only the methods necessary for their roles, so implementing classes don’t have to include irrelevant methods.


* Dependency Inversion Principle: High-level modules rely on abstractions, not concrete classes. For example, JeopardyGame depends on the QuestionParser interface rather than a specific parser, which makes it easy to switch parsing strategies without changing the game logic.


Following the SOLID principles helps the system stay flexible, maintainable, and scalable, making it easier to enhance in the future and closer to professional software development standards.

