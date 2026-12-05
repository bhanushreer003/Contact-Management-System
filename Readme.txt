# Contact Management System

## Overview

The Contact Management System is a Python desktop application developed using Tkinter and SQLite. It allows users to manage contact information through a graphical user interface.

Users can add new contacts, view saved records, update existing contact details, and delete contacts from the database.

## Features

- Add new contacts with personal details.
- View saved contacts in a table.
- Update existing contact information.
- Delete contacts with a confirmation prompt.
- Store contact records in an SQLite database.
- Display contacts in alphabetical order by last name.
- Use a graphical interface built with Tkinter.
- Validate required fields before saving records.

## Technologies Used

- Python
- Tkinter
- SQLite
- Tkinter Treeview and ttk widgets

## Project Structure

    Contact-Management-System/
    ├── contact_management.py
    ├── README.md
    └── .gitignore

The SQLite database file, `pythontut.db`, is created automatically when the application runs.

Note: Replace `contact_management.py` with the actual name of your Python script if it differs.

## Prerequisites

- Python 3 installed on your system.
- Tkinter available in your Python installation.
- SQLite support, which is included with standard Python installations.

No third-party Python packages are required.

## Installation

### 1. Clone the Repository

    git clone <YOUR_REPOSITORY_URL>

### 2. Navigate to the Project Directory

    cd Contact-Management-System

### 3. Run the Application

    python contact_management.py

On some systems, you may need to use `python3` instead of `python`.

## How to Use

1. Launch the application.
2. Click **ADD NEW** to open the contact entry form.
3. Enter the first name, last name, gender, age, address, and contact number.
4. Click **Save** to store the contact.
5. Double-click a contact in the table to open the update form.
6. Edit the required information and click **Update**.
7. Select a contact and click **DELETE** to remove it after confirmation.

## Database

The application uses SQLite for local data storage.

- Database file: `pythontut.db`
- Table name: `member`
- Primary key: `mem_id`

The table stores each contact's first name, last name, gender, age, address, and contact information.

## Learning Outcomes

- Python GUI development using Tkinter.
- Database operations using SQLite.
- CRUD operations: Create, Read, Update, and Delete.
- Event handling and form validation.
- Displaying database records using Treeview.
- Managing persistent data in a desktop application.

## Future Enhancements

- Search contacts by name or phone number.
- Validate phone numbers and age.
- Add export and import functionality.
- Improve the interface design.
- Add duplicate-contact detection.
- Implement safer database transaction handling.

## Author

Contact Management System developed as a Python desktop application project.
