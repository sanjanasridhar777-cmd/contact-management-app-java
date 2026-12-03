# PROJECT DOCUMENTATION
## Contact Management Application

### 1. Introduction

The Contact Management Application is a simple Java console-based project designed to manage personal contact information.

It allows users to store and manage names, phone numbers, and email addresses. The application provides different operations through a menu-driven interface.

### 2. Objective

The main objectives are:

- To develop a simple contact management system using Java.
- To add and display contact details.
- To search for contacts easily.
- To update existing contact information.
- To delete unwanted contacts.
- To understand object-oriented programming concepts.

### 3. Project Description

The Contact Management Application is developed using Java.

The application displays a menu with six options:

1. Add Contact
2. View Contacts
3. Search Contact
4. Update Contact
5. Delete Contact
6. Exit

The user selects an option and performs the required operation.

An ArrayList is used to store contact objects during program execution.

### 4. Modules Description

**Module 1: Add Contact**

- Accepts the contact name.
- Accepts the phone number.
- Accepts the email address.
- Stores the details in an ArrayList.

**Module 2: View Contacts**

- Displays all available contacts.
- Shows the name, phone number, and email address.
- Displays a message if no contacts are available.

**Module 3: Search Contact**

- Accepts a name from the user.
- Searches for the matching contact.
- Displays the contact details if found.

**Module 4: Update Contact**

- Searches for an existing contact.
- Allows the user to enter a new phone number and email address.
- Updates the contact information.

**Module 5: Delete Contact**

- Searches for the contact by name.
- Removes the matching contact from the ArrayList.

**Module 6: Exit**

- Terminates the application.

### 5. Technologies Used

- Java Programming Language
- Java Development Kit (JDK)
- Scanner Class
- ArrayList Collection
- Visual Studio Code / IntelliJ IDEA

### 6. Algorithm

1. Start the program.
2. Create an ArrayList to store contacts.
3. Display the main menu.
4. Get the user's choice.
5. If the choice is 1, add a new contact.
6. If the choice is 2, display all contacts.
7. If the choice is 3, search for a contact.
8. If the choice is 4, update contact details.
9. If the choice is 5, delete a contact.
10. If the choice is 6, exit the program.
11. Repeat the menu until the user selects Exit.
12. Stop the program.

### 7. Sample Output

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

Enter your choice: 3
Enter name to search: Sanjana

Contact Found!
Name: Sanjana
Phone: 9876543210
Email: sanjana@gmail.com
```

### 8. Advantages

- Simple and user-friendly interface.
- Easy contact management.
- Supports basic CRUD operations.
- Uses Java collection handling.
- Helps beginners understand object-oriented programming.

### 9. Limitations

- Contact information is stored temporarily.
- Data is lost when the application is closed.
- Contacts are searched using names.
- The application does not use a database.

### 10. Future Enhancements

- Add permanent storage using files.
- Integrate a database such as MySQL.
- Add a graphical user interface.
- Validate phone numbers and email addresses.
- Prevent duplicate contacts.

### 11. Conclusion

The Contact Management Application demonstrates how Java can be used to develop a simple contact management system.

The project provides practical knowledge of classes, objects, ArrayList, methods, loops, and conditional statements. It is useful for understanding basic Java application development.
