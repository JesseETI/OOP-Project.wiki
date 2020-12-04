Team Members: 
Jesse Emamalie 816015551 
Sachin Ramesar 816011676 
Philmon Roberts 816008683

Project Scope and Purpose

The project will deliver an Academic Advisor application for returning U.W.I. students majoring in Computer Science or Information Technology. Students going into year two (2) or year three (3) for semester one (1) or two (2) will be eligible for advice. The application will not account for degree credits, total credits required to graduate or allow more than five (5) courses for a semester. Students will be prompted to enter their transcript information and the system will generate recommendations based on the students previous courses and the information from the 2020/2021 FST Booklet (excluding Internship I and Internship II courses). The course information will be stored in a SQL Database.

Requirements: The user shall be able to select the year, semester and degree major which they require academic advising. The user shall be able to input their current GPA. The user shall be able to input their previous courses with their respective grades in the courses. The system shall validate all input entered by the user. The system shall provide a list of courses for the student to choose from when entering previous courses. The system shall generate the recommended courses, giving priority to core courses, to the user based on the input entered.

Use Cases: Enter Status Info – the user enters their year, semester and degree major which they want academic advising. Enter Transcript Info – the user enters their current gpa. Enter Previous Courses – the user enters their previous as well as their grades. Display Course List – the system displays a list of viable courses for a given year and semester. Verify Access - the system checks to see if the student has the prerequisites for a course before recommending or displaying it. Generate Recommendation – the system generates a list of recommended courses.

Demo Use Case: Computer Science Major Student seeking academic advising for Year 2 Semester 1. Computer Science Major Student seeking academic advising with a GPA below 2. Information Technology Student seeking academic advising for Year 3 Semester 1.

Target Students The targeted students are returning UWI students majoring in Computer Science or Information Technology. Returning students are considered to be those going into their second or third year excluding the summer semester.

Design
 
Design Patterns
 
The application utilises the Iterator design pattern and the Command design pattern. The Iterator design pattern was used to effectively iterate through the collection of all courses for a degree program to find recommendations or provide a list of previous courses. The Command design pattern was used to handle multiple requests between the client and system, such as loading the course collections and creating a student object.
 
Conformance to SOLID
 
The code was written to conform to SOLID Principles so that further extension of application will not require modification of existing code. The Command and Iterator pattern also ensured that the Single responsibility principle was followed since each command class executed one command and the iterator was used to go through a list. Abstractions were also created when integrating the Command and Iterator design pattern so reduce coupling and dependencies among classes.
