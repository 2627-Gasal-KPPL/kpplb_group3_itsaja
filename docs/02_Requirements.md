# Requirements: itssaja

## What the App Must Do

| ID | Role | Requirement |
|-----|-------|------------------------------------------------------------------------------------------|
| R1 | User | User can sign up by entering a username and a password. |
| R2 | User | Sign up fails with "Username already taken" if the username is already registered. |
| R3 | System | On first run, the app creates the superadmin account (Admin) automatically. |
| R4 | All | User can log in by entering a username and password that match a registered account. |
| R5 | All | Log in fails with "Invalid username or password" if the username or password is wrong. |
| R6 | All | User can exit the app by typing `exit`. |
| R7 | All | Logged-in user can see a list of all items with their number, name, price, and stock. |
| R8 | User | Logged-in user can buy an item by entering its number and a quantity. |
| R9 | User | After a successful purchase, the item's stock decreases by the bought quantity. |
| R10 | User | Purchase fails with "Not enough stock" if the quantity is more than the available stock. |
| R11 | Admin | Logged-in admin can add an item by entering its name, price, and stock. |
| R12 | Admin | Logged-in admin can delete an item by its number. |
| R13 | All | Features other than sign up and log in are available only to a logged-in user. A user who is not logged in sees "Please log in first". |
| R14 | All | Users can only use features for their role. A User cannot add or delete items, and an Admin cannot buy items. |
| R15 | All | Invalid input (empty text, non-number where a number is expected, or a number out of range) shows an error message and the app keeps running. |
| R16 | System | Accounts and items are saved to a file and loaded again when the app starts. |

## Assumptions
- Price is a whole number in rupiah (no decimals or dot to separate).
- Stock is a whole number. An item with stock 0 stays in the list and cannot be bought.
- Buying is done one item at a time. A user can buy again to buy more items.
- Passwords are stored as plain text in this version.
- There is no logout. A user leaves the session by typing `exit`.

## What to notice
- Each row is one requirement with a unique ID, so use cases, design, code, and tests can refer to it.
- Requirements describe what the app does, not how it is coded.
- Error messages are written here so tests can check the exact text.
