# 🔐 Password Manager (Python + Tkinter)

![Python](https://img.shields.io/badge/Python-3.7-blue)
![GUI](https://img.shields.io/badge/GUI-Tkinter-green)
![Dependencies](https://img.shields.io/badge/Dependencies-None-orange)

## About the Project

Password Manager is a small desktop application built with **Python** and **Tkinter** for managing website login information locally.

Users can add website usernames and passwords, view saved entries, copy selected passwords to the clipboard, and delete individual records.

All records are stored locally in a CSV file. The application works offline and uses only Python's standard library.

> **Security warning:** This project uses simple reversible password obfuscation, not real encryption. It is an educational programming project and must not be used to store real or sensitive passwords.

## Screenshots

### Main Window

![Main Window](screenshots/main-window.png)

## Features

- Add website, username, and password entries.
- Store records locally in CSV format.
- View saved entries in a separate window.
- Copy selected passwords to the clipboard.
- Delete individual entries.
- Assign a unique ID to every record.
- Delete duplicate records independently.
- Automatically upgrade older CSV files without an ID column.
- Mask password input while typing.
- Validate required fields.
- Automatically create the local `data/` directory.
- Work completely offline.

## Technologies Used

- Python 3
- Tkinter and ttk
- CSV
- pathlib

## Requirements

- Python 3.7 or newer
- Tkinter (normally included with Python)
- No external Python packages required

The project was tested with Python 3.7.3 and Python 3.14.10.

## Project Structure

```text
password-manager-python/
├── password_manager.py
├── data/
│   └── passwords.csv
├── screenshots/
│   └── main-window.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Usage

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Run the application:

```bash
python password_manager.py
```

4. Enter a website, username, and password.
5. Click **Add Password** to save the entry.
6. Click **Show Passwords** to view saved entries.
7. Select a record to copy its password or delete it.

## Data Storage

The application stores records in:

```text
data/passwords.csv
```

Each record contains:

| Column | Description |
|---|---|
| ID | Unique identifier for the record |
| Website | Associated website |
| Username | Account username |
| Password | Reversibly obfuscated password |

The application automatically creates the `data/` directory and CSV file if they do not exist.

### Unique IDs and CSV Migration

Each record receives a unique ID when it is saved. The application uses this ID when deleting an entry, so identical records can be deleted independently.

If an existing CSV file uses the older format without an ID column, the application automatically upgrades it by assigning IDs to the existing records.

## Security Note

The password transformation in this project shifts each character's Unicode code point forward by three. The reverse operation restores the original text.

This is **obfuscation, not encryption**. It provides no meaningful protection against someone who can inspect the program or its CSV file.

Do not enter real account passwords. Use fictional credentials for testing and screenshots, and do not publish the generated CSV file.

## Development Notes

This project was developed in stages:

1. Created the Tkinter interface.
2. Added local CSV storage.
3. Implemented reversible password obfuscation.
4. Added a separate window for viewing saved records.
5. Added clipboard copying and record deletion.
6. Moved storage from Downloads to the project's `data/` directory.
7. Replaced the external clipboard package with Tkinter's built-in clipboard functions.
8. Introduced unique record IDs to fix duplicate-deletion problems.
9. Added automatic migration for older CSV files.

## Future Improvements

- Replace obfuscation with properly designed encryption.
- Add a master-password system.
- Add search and filtering.
- Add a password generator.
- Add a password visibility toggle.
- Add optional clipboard clearing.
- Improve error handling.

## License

Add a license file if you intend to distribute this project under a specific open-source license.
