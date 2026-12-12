# Use Case Description: itssaja

## 1. Overview

This document describes the use cases of **itssaja**, a terminal-based shopping application for ITS students. The application has two actors: the **User** (customer) and the **Admin** (store manager). Each use case is traceable to the requirements listed in `02_requirements.md`.

## 2. Use Case Diagram

![use_case](use_case_diagram.png)

[Miro Board](https://miro.com/app/board/uXjVEFutCQE=/?share_link_id=951398009867)
## 3. Actors

| Actor | Description |
|-------|-------------|
| User | A customer who signs up, logs in, views items, and buys items. |
| Admin | The store manager, created automatically as a superadmin when the application is first run. Manages items in the store. |

## 4. Use Case Summary

| ID | Use Case | Actor | Requirements |
|-----|---------------|-------------|--------------|
| UC1 | Sign Up | User | R1, R2 |
| UC2 | Log In | User, Admin | R3, R4, R5 |
| UC3 | View Items | User, Admin | R7, R13 |
| UC4 | Buy Item | User | R8, R9, R10, R13, R14, R15 |
| UC5 | Add Item | Admin | R11, R13, R14, R15 |
| UC6 | Delete Item | Admin | R12, R13, R14, R15 |
| UC7 | Exit | User, Admin | R6, R16 |

## 5. Use Case Details

### UC1: Sign Up

- **Actor:** User
- **Related requirements:** R1, R2
- **Precondition:** The application is running. The user is not logged in.
- **Postcondition:** A new account with the role User is saved to the data file.

**Main flow**

1. The user types `signup`.
2. The system asks for a username.
3. The user enters a username.
4. The system asks for a password.
5. The user enters a password.
6. The system saves the new account.
7. The system displays "Account created. Please log in."

**Alternative flows**

- **A1 – Username already taken:** At step 3, if the username is already registered, the system displays "Username already taken" and returns to step 2.
- **A2 – Empty username:** At step 3, if the input is empty, the system displays "Username cannot be empty" and returns to step 2.
- **A3 – Empty password:** At step 5, if the input is empty, the system displays "Password cannot be empty" and returns to step 4.

**Exceptions**

- **E1 – Already logged in:** At step 1, if the user is already logged in, the system displays "You are already logged in". The use case does not continue.

### UC2: Log In

- **Actors:** User, Admin
- **Related requirements:** R3, R4, R5
- **Precondition:** The admin account exists. The application is running. The user is not logged in.
- **Postcondition:** The user is logged in and the menu for their role is displayed.

**Main flow**

1. The user types `login`.
2. The system asks for a username and a password.
3. The user enters a username and a password.
4. The system checks the credentials against the saved accounts.
5. The system displays "Welcome, <username>" and the menu for the user's role.

**Alternative flows**

- **A1 – Invalid credentials:** At step 4, if the username or password does not match, the system displays "Invalid username or password" and returns to step 2.
- **A2 – Empty input:** At step 3, if a field is empty, the system displays "Username cannot be empty" or "Password cannot be empty" and returns to step 2.

**Exceptions**

- **E1 – Already logged in:** At step 1, if the user is already logged in, the system displays "You are already logged in". The use case does not continue.

### UC3: View Items

- **Actors:** User, Admin
- **Related requirements:** R7, R13
- **Precondition:** The user is logged in.
- **Postcondition:** The list of items is displayed. No data is changed.

**Main flow**

1. The user types `list`.
2. The system displays all items with their number, name, price, and stock.

**Alternative flows**

- **A1 – No items:** At step 2, if the store has no items, the system displays "No items available".

**Exceptions**

- **E1 – Not logged in:** If the user is not logged in, the system displays "Please log in first". The use case does not continue.

### UC4: Buy Item

- **Actor:** User
- **Related requirements:** R8, R9, R10, R13, R14, R15
- **Precondition:** The user is logged in with the role User.
- **Postcondition:** The item's stock is reduced by the purchased quantity. A purchase summary is displayed.

**Main flow**

1. The user types `buy`.
2. The system asks for the item number.
3. The user enters the item number.
4. The system asks for the quantity.
5. The user enters the quantity.
6. The system checks that the quantity does not exceed the available stock.
7. The system reduces the stock by the quantity.
8. The system displays "Bought <quantity> x <name>. Total: <price x quantity>"

**Alternative flows**

- **A1 – Insufficient stock:** At step 6, if the quantity is greater than the stock (this includes an item with stock 0), the system displays "Not enough stock" and the stock remains unchanged. The use case ends.
- **A2 – No items:** After step 1, if the store has no items, the system displays "No items available". The use case ends.

**Exceptions**

- **E1 – Item not found:** At step 3, if no item has that number, the system displays "Item not found" and returns to step 2.
- **E2 – Invalid item number:** At step 3, if the input is not a number, the system displays "Please enter a number" and returns to step 2.
- **E3 – Invalid quantity:** At step 5, if the input is not a number or is less than 1, the system displays "Please enter a valid quantity" and returns to step 4.
- **E4 – Admin attempts to buy:** At step 1, if the account has the role Admin, the system displays "Only users can buy items". The use case does not continue.
- **E5 – Not logged in:** At step 1, if nobody is logged in, the system displays "Please log in first". The use case does not continue.


### UC5: Add Item

- **Actor:** Admin
- **Related requirements:** R11, R13, R14, R15
- **Precondition:** The admin is logged in.
- **Postcondition:** A new item is saved to the data file and appears in the item list.

**Main flow**

1. The admin types `add`.
2. The system asks for the item name.
3. The admin enters the item name.
4. The system asks for the price.
5. The admin enters the price.
6. The system asks for the stock.
7. The admin enters the stock.
8. The system saves the item and displays "Item <name> added"

**Exceptions**

- **E1 – Empty name:** At step 3, if the input is empty, the system displays "Name cannot be empty" and returns to step 2.
- **E2 – Invalid price:** At step 5, if the input is not a number or is less than 0, the system displays "Please enter a valid price" and returns to step 4.
- **E3 – Invalid stock:** At step 7, if the input is not a number or is less than 0, the system displays "Please enter a valid stock" and returns to step 6.
- **E4 – User attempts to add:** At step 1, if the account has the role User, the system displays "Only admin can add items". The use case does not continue.
- **E5 – Not logged in:** At step 1, if nobody is logged in, the system displays "Please log in first". The use case does not continue.

### UC6: Delete Item

- **Actor:** Admin
- **Related requirements:** R12, R13, R14, R15
- **Precondition:** The admin is logged in.
- **Postcondition:** The selected item is removed from the item list and the data file.

**Main flow**

1. The admin types `delete`.
2. The system asks for the item number.
3. The admin enters the item number.
4. The system removes the item from the list.
5. The system displays "Item <name> deleted"

**Alternative flows**

- **A1 – No items:** After step 1, if the store has no items, the system displays "No items available". The use case ends.

**Exceptions**

- **E1 – Item not found:** At step 3, if no item has that number, the system displays "Item not found" and returns to step 2.
- **E2 – Invalid item number:** At step 3, if the input is not a number, the system displays "Please enter a number" and returns to step 2.
- **E3 – User attempts to delete:** At step 1, if the account has the role User, the system displays "Only admin can delete items". The use case does not continue.
- **E4 – Not logged in:** At step 1, if nobody is logged in, the system displays "Please log in first". The use case does not continue.

### UC7: Exit

- **Actors:** User, Admin
- **Related requirements:** R6, R16
- **Precondition:** The application is running.
- **Postcondition:** All accounts and items are saved to the data file, and the application closes.

**Main flow**

1. The user types `exit`.
2. The system saves all accounts and items to the data file.
3. The system displays "Bye!" and closes.

## 6. General Rules

- Any input that is not a recognized command displays "Unknown command" and the application continues running.
- The application must not crash because of invalid input. Every error must display a message and allow the user to continue.
- Features other than Sign Up and Log In require the user to be logged in.
- Any input that is not a recognized command, including an empty line, displays "Unknown command" and the application continues running.
- Commands are not case-sensitive and extra spaces are ignored. A command with extra words, such as `delete 2`, is not recognized.
- When an answer to a question is invalid, the system shows the message and asks again. When the whole action cannot be done (not logged in, wrong role, no items, not enough stock), the system shows the message and returns to the command prompt.