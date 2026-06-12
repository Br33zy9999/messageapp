================================================================================
PROG5121 - Programming 1A
POE (Portfolio of Evidence) - Part 3
Student Name: [YOUR NAME]
Student Number: [YOUR STUDENT NUMBER]
Date: [CURRENT DATE]
================================================================================

PROJECT TITLE: Message Application with Stored Messages Feature

================================================================================
PROJECT DESCRIPTION
================================================================================

This application is a message management system that allows users to:
- Send and store messages
- Categorize messages as Sent, Stored, or Disregarded
- Store messages in a JSON file for persistence
- View reports on stored messages
- Search and delete messages by various criteria

================================================================================
REQUIREMENTS MET
================================================================================

✅ 1. ARRAYS POPULATED (No hard-coding)
   - Sent Messages array
   - Disregarded Messages array
   - Stored Messages array (loaded from JSON file)
   - Message Hashes array
   - Message IDs array

✅ 2. STORED MESSAGES MENU (Option 4)
   a. Display sender and recipient of all stored messages
   b. Display the longest stored message
   c. Search for a message ID and display recipient and message
   d. Search for all messages stored for a particular recipient
   e. Delete a message using the message hash
   f. Display full report of all stored messages

✅ 3. TEST DATA (5 messages as per assignment)
   Message 1: +27834557896 - "Did you get the cake?" - Sent
   Message 2: +27838884567 - "Where are you? You are late!..." - Stored
   Message 3: +27834484567 - "Yohoooo, I am at your gate." - Disregard
   Message 4: 0838884567 - "It is dinner time !" - Sent
   Message 5: +27838884567 - "Ok, I am leaving without you." - Stored

✅ 4. UNIT TESTS (6 tests as per assignment)
   - Sent Messages array correctly populated
   - Stored messages contain expected test data
   - Search for message ID
   - Search all messages for a particular recipient
   - Delete a message using message hash
   - Display report contains required fields

================================================================================
FILE STRUCTURE
================================================================================

PROG5121_POE_MessageApp/
├── src/main/java/messageapp/
│   └── MessageApp.java          # Main application code
├── src/test/java/messageapp/
│   └── MessageAppTest.java      # Unit tests
├── stored_messages.json          # JSON data file (auto-generated)
├── pom.xml                       # Maven configuration (if using Maven)
└── README.txt                    # This file

================================================================================
HOW TO RUN THE APPLICATION
================================================================================

Option 1: Using NetBeans IDE (Recommended)
-------------------------------------------
1. Open NetBeans
2. File → Open Project → Select the project folder
3. Right-click MessageApp.java → Run File (Shift+F6)

Option 2: Using Command Line
-----------------------------
1. Open terminal/command prompt
2. Navigate to project folder: cd PROG5121_POE_MessageApp
3. Compile: javac -cp ".;json-20230227.jar" src/main/java/messageapp/*.java
4. Run: java -cp ".;src/main/java;json-20230227.jar" messageapp.MessageApp

================================================================================
HOW TO RUN UNIT TESTS
================================================================================

In NetBeans:
------------
1. Right-click MessageAppTest.java
2. Test File (Ctrl+F6)

In Command Line:
----------------
1. javac -cp ".;json-20230227.jar;junit-platform-console-standalone.jar" src/test/java/messageapp/*.java
2. java -jar junit-platform-console-standalone.jar --class-path . --scan-class-path

================================================================================
HOW TO USE THE APPLICATION
================================================================================

MAIN MENU:
----------
1. Send Message - Create and send a new message
2. View Messages - Display all sent and disregarded messages
3. Developer Options - View message IDs and hashes
4. Stored Messages - Access stored messages menu
5. Exit - Close the application

STORED MESSAGES MENU (Option 4):
-------------------------------
a. Display sender and recipient - Shows all stored messages with sender/recipient
b. Display longest message - Finds and shows the longest stored message
c. Search by message ID - Enter ID to find recipient and message
d. Search by recipient - Enter phone number to find all messages for that person
e. Delete by message hash - Enter hash code to delete a message
f. Display full report - Shows complete details of all stored messages
g. Back - Return to main menu

================================================================================
TEST DATA REFERENCE
================================================================================

The application automatically populates with these 5 test messages:

| # | Recipient        | Message                                              | Flag       |
|---|------------------|------------------------------------------------------|------------|
| 1 | +27834557896     | "Did you get the cake?"                             | Sent       |
| 2 | +27838884567     | "Where are you? You are late! I have asked..."      | Stored     |
| 3 | +27834484567     | "Yohoooo, I am at your gate."                       | Disregard  |
| 4 | 0838884567       | "It is dinner time !"                               | Sent       |
| 5 | +27838884567     | "Ok, I am leaving without you."                     | Stored     |

================================================================================
DEPENDENCIES / LIBRARIES REQUIRED
================================================================================

1. Java JDK 8 or higher
2. JSON Library: json-20230227.jar
   Download from: https://repo1.maven.org/maven2/org/json/json/20230227/
3. JUnit 5 (JUnit Jupiter) for unit tests

================================================================================
TROUBLESHOOTING
================================================================================

Problem: "package org.json does not exist"
Solution: Add json-20230227.jar to project libraries

Problem: JUnit tests not running
Solution: Add JUnit 5 library to project properties

Problem: stored_messages.json not created
Solution: Ensure write permissions in project folder

Problem: Cannot find main class
Solution: Clean and Build project, then run again

================================================================================
SUBMISSION INFORMATION
================================================================================

This submission includes:
- Complete source code (MessageApp.java)
- Unit tests (MessageAppTest.java)
- This README file
- Signed rubric/cover sheet (separate PDF)

Submitted to: [ColCampus / Moodle / as per institution]
Submission date: [DATE]

================================================================================
DECLARATION
================================================================================

I hereby declare that this assignment is my own original work. 
All sources used have been acknowledged appropriately.

Signature: _____________________
Date: _________________________

================================================================================
END OF README
================================================================================
