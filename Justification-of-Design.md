# Justification of Design:
The design of our Jeopardy game was guided by the goals of modularity, extensibility, and maintainability, which are critical in professional software development. We chose a pattern-driven approach, incorporating the Template Method, Observer, Command, and Strategy patterns, each serving a specific architectural purpose:

Template Method: Provides a consistent and predictable game flow, ensuring that all games follow the same lifecycle while allowing specific implementations, such as JeopardyGame, to customize individual steps. This separation of structure and behavior simplifies future expansion to other game types.

Observer Pattern: Decouples game events from logging and UI updates. The game engine focuses solely on gameplay logic, while observers like the Logger independently handle notifications. This design improves maintainability and allows new observers to be added without modifying core classes.

Command Pattern: Encapsulates actions, such as loading questions, into discrete objects. This abstraction allows the game to execute commands without knowing their internal implementation, increasing flexibility and reducing coupling.

Strategy Pattern: Separates the parsing logic from data sources, enabling the system to handle multiple input formats (CSV, JSON, XML) interchangeably. This design facilitates future integration of new data sources without impacting the core game logic.

Overall, this design ensures that the game is robust, scalable, and easy to extend, aligning with industry-standard software engineering practices.
