# Contact Management Application

## Internship Details

| Details | Information |
|---|---|
| Intern ID | CIS589 |
| Full Name | Sanjana S |
| Number of Weeks | 4 Weeks |
| Project Name | Contact Management Application |
| Programming Language | Java |

---

## 1. Project Scope

The Contact Management Application is a simple Java-based console application used to store and manage contact information.

It allows users to add, view, search, update, and delete contact details easily. The application uses Java concepts such as classes, objects, ArrayList, methods, loops, and conditional statements.

## 2. Features

- **Add Contact:** Add a new contact with name, phone number, and email.
- **View Contacts:** Display all saved contacts.
- **Search Contact:** Search for a contact using their name.
- **Update Contact:** Modify the phone number and email.
- **Delete Contact:** Remove an existing contact.
- **Exit:** Close the application.

## 3. Technologies Used

- Programming Language: Java
- IDE: Visual Studio Code / IntelliJ IDEA
- Data Structure: ArrayList
- Input Handling: Scanner
- Platform: Windows

## 4. Concepts Used

- Classes and Objects
- ArrayList
- Scanner Class
- Methods
- Loops
- Switch Statements
- Conditional Statements

## 5. Project Structure

```text
Contact_Management_App/
│
├── src/
│   └── ContactManagementApp.java
│
├── docs/
│   └── PROJECT_DOCUMENTATION.md
│
├── screenshots/
│   └── Contact_Output.png
│
├── README.md
└── sample-output.txt
```

## 6. How to Compile and Run

1. Install Java JDK.
2. Open the project folder in VS Code.
3. Open the terminal.
4. Compile the program:

```bash
javac src/ContactManagementApp.java
```

5. Run the program:

```bash
java -cp src ContactManagementApp
```

## 7. Sample Run

```text
===== CONTACT MANAGEMENT APP =====
1. Add Contact
2. View Contacts
3. Search Contact
4. Update Contact
5. Delete Contact
6. Exit

Enter your choice: 1
Enter Name: Sanjana
Enter Phone: 9876543210
Enter Email: sanjana@gmail.com

Contact added successfully!

Enter your choice: 2

Name: Sanjana
Phone: 9876543210
Email: sanjana@gmail.com
```

## 8. Output and Screenshots

- **Output File:** [View Sample Output](sample-output.txt)
- **Output Screenshot:** [View Contact Management Screenshot](screenshots/Contact_Output.png)

### Screenshot Preview

![Contact Management Application Output](screenshots/Contact_Output.png)

## 9. Conclusion

The Contact Management Application successfully demonstrates basic contact management operations using Java. It provides a simple menu-driven interface to add, view, search, update, and delete contacts.

This project helped improve my understanding of Java programming, object-oriented concepts, and collection handling.

**Note:** Contact details are stored temporarily in an ArrayList. They are not saved permanently after the application is closed.
