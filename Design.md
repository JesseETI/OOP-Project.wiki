Design
 
Design Patterns
 
The application utilises the Iterator design pattern and the Command design pattern. The Iterator design pattern was used to effectively iterate through the collection of all courses for a degree program to find recommendations or provide a list of previous courses. The Command design pattern was used to handle multiple requests between the client and system, such as loading the course collections and creating a student object.
 
Conformance to SOLID
 
The code was written to conform to SOLID Principles so that further extension of application will not require modification of existing code. The Command and Iterator pattern also ensured that the Single responsibility principle was followed since each command class executed one command and the iterator was used to go through a list. Abstractions were also created when integrating the Command and Iterator design pattern so reduce coupling and dependencies among classes.
