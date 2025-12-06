# Student Record Management System (SRMS)

## Description
This is a simple Student Record Management System developed in C.
It manages student information like roll number, name, and marks using file handling.
The system has role-based access: Admin, Staff, Guest.

## Features
- User Login system
- Role-based menu:
  - Admin: Add, Display, Search, Update, Delete
  - Staff: Add, Display, Search, Update
  - Guest: Display, Search
- File handling: stores data permanently in students.txt
- CRUD operations (Create, Read, Update, Delete)

## Files in Project
- main.c       : Contains the C program code
- students.txt : Stores student records
- credentials.txt : Stores usernames and passwords
- SRMS-Presentation.pptx : Project PPT
- SRMS_Project_Report.docx : Project Report
- screenshots/ : Folder with program screenshots

## How to Run
1. Open **OnlineGDB** (https://www.onlinegdb.com/) or use GCC compiler on your PC.
2. Open `main.c`.
3. Compile and run the program.
4. Enter username and password:
   - Admin: admin / admin123
   - Staff: staff / staff123
   - Guest: guest / guest123
5. Choose menu options to add, display, search, update, or delete student records.

## Output
Screenshots are available in the `screenshots/` folder.

## Conclusion
This project demonstrates C programming concepts, file handling, and role-based access.  
It is easy to use and serves as a mini simulation of a real-world Student Management System.