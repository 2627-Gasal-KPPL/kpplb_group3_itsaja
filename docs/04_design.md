# Design: itssaja

## Overview
itssaja is a terminal shopping app written in Python 3.10 or newer.
The app runs one loop: it reads a command, checks who is logged in,
and runs the matching feature. Data stays in memory while the app
runs and is saved to `data.json`.

## Commands
A guest is a person who is not logged in. Commands are not
case-sensitive and extra spaces are ignored.

| Command | Who | What it does | Example | UC | Req |
|-----------------|-------------|----------------------------------------|-----------|-----|---------|
| `signup` | Guest | Create a user account (asks username, password) | `signup` | UC1 | R1, R2 |
| `login` | Guest | Log in (asks username, password) | `login` | UC2 | R4, R5 |
| `list` | User, Admin | Show all items | `list` | UC3 | R7 |
| `buy` | User | Buy an item (asks item number, quantity) | `buy` | UC4 | R8-R10 |
| `add` | Admin | Add an item (asks name, price, stock) | `add` | UC5 | R11 |
| `delete` | Admin | Delete an item (asks item name number) | `delete` | UC6 | R12 |
| `exit` | All | Save and close the app | `exit` | UC7 | R6, R16 |

### Access rules
| Situation | Message | Req |
|-------------------------------------------|----------------------------------|---------|
| Guest uses `list`, `buy`, `add`, `delete` | `Please log in first` | R13 |
| User uses `add` | `Only admin can add items` | R14 |
| User uses `delete` | `Only admin can delete items` | R14 |
| Admin uses `buy` | `Only users can buy items` | R14 |
| Logged-in person uses `signup` or `login` | `You are already logged in` | - |
| Unknown or empty command | `Unknown command` | R15 |

## Example Session
```
> login
Username: admin
Password: admin123
Welcome, admin
Commands: list, add, delete, exit
> add
Item name: Indomie Goreng
Price: 3500
Stock: 40
Item Indomie Goreng added
> list
No  Name            Price  Stock
1   Indomie Goreng   3500     40
> exit
Bye!
```

## Data Storage
All data is saved in one JSON file, `data.json`, in the same folder
as the app. Price is a whole number in rupiah.

```json
{
  "users": [
    {"username": "admin", "password": "admin123", "role": "admin"},
    {"username": "budi", "password": "budi123", "role": "user"}
  ],
  "items": [
    {"name": "Indomie Goreng", "price": 3500, "stock": 40}
  ]
}
```

- **First run (R3):** if `data.json` does not exist, the app creates it
  with the admin account (username `admin`, password `admin123`) and an
  empty item list. These values are constants in `storage.py` and are
  written in the README.
- **Load and save (R16):** data is loaded when the app starts. It is
  saved after every change (sign up, buy, add, delete) and on `exit`,
  so nothing is lost if the app is closed unexpectedly.
- **Item number:** the position of the item in the list, starting at 1.
  Numbers shift after an item is deleted.
- **Accounts:** `role` is `admin` or `user`. Usernames are unique and
  case-sensitive. Text input is trimmed.
- **Errors (R15):** if `data.json` cannot be read, the app shows
  `Data file is damaged` and closes without overwriting it. `Ctrl+C`
  saves the data and closes with `Bye!`.
- `data.json` is listed in `.gitignore` because it holds passwords.

## Code Structure
```
src/
|-- main.py      command loop
|-- storage.py   load and save data.json, create admin
|-- auth.py      sign up and log in
|-- items.py     view, buy, add, delete items
`-- utils.py     input helpers
```

Run with `python src/main.py`.

| File | Function | Job | UC | Req |
|------------|------------------------------------|----------------------------------------------|-----|------------|
| main.py | `main()` | Load data, run the command loop, exit | UC7 | R6, R16 |
| main.py | `handle_command(data, session, line)` | Check login and role, call the feature | all | R13, R14, R15 |
| storage.py | `create_default_data()` | Make first-run data with the admin account | - | R3 |
| storage.py | `load_data()` | Read `data.json`, or create it on first run | - | R3, R16 |
| storage.py | `save_data(data)` | Write `data.json` | UC7 | R16 |
| auth.py | `sign_up(data)` | Create a new user account | UC1 | R1, R2 |
| auth.py | `log_in(data)` | Check credentials, return the account | UC2 | R4, R5 |
| auth.py | `find_user(data, username)` | Find an account by username | UC1, UC2 | R1, R2, R3, R4, R5 |
| items.py | `show_items(data)` | Print the item table | UC3 | R7 |
| items.py | `buy_item(data)` | Ask item and quantity, reduce stock | UC4 | R8, R9, R10 |
| items.py | `add_item(data)` | Ask name, price, stock, save item | UC5 | R11 |
| items.py | `delete_item(data)` | Remove an item by its number | UC6 | R12 |
| utils.py | `read_text(prompt, error)` | Ask until the input is not empty | - | R15 |
| utils.py | `parse_int(text)` | Turn text into a whole number, or None | - | R15 |
| utils.py | `read_int(prompt, error, minimum)` | Ask until the input is a valid number | - | R15 |