
# Building a Simple Password Manager with Python and Tkinter

## Introduction

This Password Manager is a small desktop application built with Python and Tkinter. It demonstrates how to create a graphical interface for entering, storing, viewing, copying, and deleting website login information.

The application stores its records locally in a CSV file and uses Python's standard library for its interface, file handling, and clipboard functionality. It is designed as a programming exercise that explores desktop application development, data persistence, and record management.

**Security note:** The application uses a simple reversible character-shifting transformation. This is obfuscation, not encryption, and does not provide meaningful password protection. Use fictional credentials only. Do not store real or sensitive passwords in this project.

## Features

The application provides the following functionality:

- Add website, username, and password entries.
- Store records in a local CSV file.
- View saved entries in a separate window.
- Copy a selected password to the clipboard.
- Delete individual records.
- Assign a unique ID to each saved entry.
- Automatically upgrade older CSV files that do not contain IDs.
- Mask password characters in the main input field.
- Validate that all fields are completed before saving.
- Work offline without external Python packages.

## Technologies Used

### Python

Python handles the application's logic, input validation, file operations, and password transformation.

### Tkinter and ttk

Tkinter provides the graphical interface, including labels, entry fields, buttons, message dialogs, and the `Treeview` widget used to display saved records.

The password input field uses `show="*"` to mask characters while typing.

### CSV

Python's built-in `csv` module reads and writes the stored records. Each record contains an ID, website, username, and transformed password.

### pathlib

The `pathlib` module manages file paths and creates the application's local data directory relative to the Python script.

## Development Process

### 1. Creating the Initial Interface

The first version focused on the basic graphical interface. It included fields for a website, username, and password, together with buttons for adding entries, displaying saved records, and exiting the application.

The password field was configured to mask its contents while typing.

### 2. Adding CSV Storage

The next step was implementing persistent storage with Python's `csv` module.

The application saves each entry in a CSV file and loads the stored records when the user opens the password list. This makes the information available between application sessions.

The original implementation stored the file in the Downloads folder. During development, this was changed to a project-relative `data/` directory so that the application keeps its data in a predictable location.

The program creates the directory and CSV file automatically when needed.

### 3. Implementing Reversible Password Obfuscation

A simple character-shifting transformation was introduced to demonstrate how a reversible operation works.

The encoding function shifts each character's Unicode code point forward by three. A corresponding decoding function shifts it backward by three.

The transformed value is saved in the CSV file, while the original value is restored when records are loaded for display or copying.

This is only an educational demonstration. It is not encryption and does not protect passwords against someone who can inspect the program or its data.

### 4. Displaying and Copying Records

The application opens a separate window when the user selects **Show Passwords**.

A `ttk.Treeview` displays the website, username, and decoded password. The user can select a record and copy its password using Tkinter's clipboard functions.

An earlier implementation used the external `pyperclip` package. The later version replaced it with Tkinter's built-in clipboard support, simplifying installation and eliminating the additional dependency.

### 5. Implementing Record Deletion

The application also allows users to delete selected entries. Before removing a record, it asks for confirmation and then rewrites the CSV file without the selected entry.

During testing, an important edge case was identified: two records could contain exactly the same website, username, and password.

The earlier deletion logic compared those three values. As a result, selecting one record could also remove another record with identical information.

### 6. Introducing Unique IDs

To solve the duplicate-deletion problem, each saved record was given a unique ID.

The CSV structure was changed to:

- ID
- Website
- Username
- Password

The ID is retained in the displayed table as a hidden column. When the user deletes a record, the program uses its ID to identify the exact CSV row to remove.

This allows identical records to be managed independently.

### 7. Supporting Existing CSV Files

Changing the CSV structure introduced another requirement: existing files might not contain the new ID column.

A `setup_csv()` function was added to handle this situation. When the program starts, it checks the existing CSV headers. If the file uses the older format, the program reads its records and assigns each one an ID before writing them in the new format.

This migration allows existing data to be used with the updated program rather than requiring users to start with an empty file.

## How the Application Works

The main workflow is straightforward:

1. The user enters a website, username, and password.
2. The application checks that all fields have been completed.
3. The password is transformed and saved with the other information.
4. The user opens the stored-records window to view entries.
5. A selected password can be copied to the clipboard.
6. A selected record can be deleted after confirmation.

The CSV file is stored at:

`data/passwords.csv`

The application runs locally and does not send its records to an external service.

## Project Structure

The repository can use the following structure:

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

The `data/passwords.csv` file is generated automatically and should be excluded from version control. Screenshots and sample records should use fictional credentials.

## Challenges and Lessons Learned

Several useful programming concepts came out of this project:

- **GUI development:** Building a desktop interface with Tkinter and `ttk`.
- **File handling:** Reading and writing structured records with CSV tools.
- **Data persistence:** Keeping records available between application sessions.
- **Clipboard integration:** Using Tkinter to copy selected text.
- **Record identification:** Understanding why records need unique identifiers.
- **Data migration:** Updating an existing file when its structure changes.
- **Path management:** Using `pathlib` for project-relative storage.
- **Security awareness:** Distinguishing reversible obfuscation from actual encryption.

The unique-ID improvement was particularly useful because it addressed a real data-management problem that was not obvious in the initial implementation.

## Limitations and Future Improvements

The application is intended for learning and has important limitations.

### Proper Encryption

The character-shifting transformation should be replaced with an established cryptographic solution before designing a system intended to protect sensitive information. A proper implementation would also need suitable key management.

### Master Password

A master-password feature could provide an authentication step, but it would need to be combined with appropriate encryption and key derivation.

### Search and Filtering

A search field could make it easier to find records by website or username.

### Password Generation

A password generator could help users create random passwords instead of entering them manually.

### Clipboard Clearing

The application could offer an option to clear the clipboard after a short interval. This would reduce how long copied text remains available, although it cannot guarantee that it has not already been accessed elsewhere.

### Improved Error Handling

Further development could add clearer handling of file-access errors, malformed CSV data, and unexpected input.

## Conclusion

This project demonstrates how to build a small desktop application with Python and Tkinter while working with local CSV storage.

Its development involved more than adding interface features. It also required addressing duplicate records, introducing unique IDs, and supporting migration from an older CSV format.

The result is a useful learning project for exploring GUI development, file handling, clipboard integration, and record management. Its simple password transformation remains strictly educational and should not be used to protect real credentials.