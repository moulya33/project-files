# User Configuration Manager (Python)

## Overview
The **User Configuration Manager** is a simple Python application that allows users to manage application settings using a dictionary-based configuration system. It supports adding, updating, deleting, and viewing user preferences while ensuring configuration keys remain unique.

This project demonstrates basic CRUD (Create, Read, Update, Delete) operations, Python dictionaries, functions, and input validation, making it an excellent beginner-friendly project for learning Python.

## Features
- Add new user settings
- Update existing settings
- Delete user settings
- View all current settings
- Case-insensitive setting names
- Simple and lightweight implementation
- Easy to extend with file or database storage

## Project Structure

```
user-configuration-manager/
│
├── config_manager.py
├── README.md
└── LICENSE
```

## Example Default Configuration

```python
test_settings = {
    "theme": "dark",
    "language": "english",
    "notifications": "enabled"
}
```

## Available Functions

| Function | Description |
|----------|-------------|
| `add_setting()` | Adds a new configuration setting |
| `update_setting()` | Updates an existing setting |
| `delete_setting()` | Deletes a setting |
| `view_settings()` | Displays all current settings |

## Example Output

```
Current User Settings:
Theme: dark
Language: english
Notifications: enabled

Setting 'font' added with value 'arial' successfully!
Setting 'theme' updated to 'light' successfully!
Setting 'notifications' deleted successfully!

Current User Settings:
Theme: light
Language: english
Font: arial
```

## Requirements

- Python 3.8 or higher

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/user-configuration-manager.git
```

2. Navigate to the project folder.

```bash
cd user-configuration-manager
```

3. Run the program.

```bash
python config_manager.py
```

## Future Improvements

- Save settings to a JSON file
- Load settings automatically on startup
- Command-line interface (CLI)
- Graphical User Interface (GUI)
- User authentication
- Configuration backup and restore
- Logging and audit history

## Learning Concepts

This project covers:
- Python Dictionaries
- Functions
- CRUD Operations
- Conditional Statements
- String Manipulation
- Basic Data Validation

## License

This project is licensed under the MIT License.

---

**Author:** S.Moulya
