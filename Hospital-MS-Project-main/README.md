# Hospital Patient Management System

A simple console-based Hospital Patient Management System written in C. This application allows you to manage patient records without a graphical user interface (GUI).

## Features
- **Add Patients:** Enter new patient details (name, disease, admit date, doctor, room number).
- **Sort Patients:** Sort all patients by room number.
- **Display All Patients:** View a table of all patient records.
- **Search Patients:** Search for patients by name or room number.
- **Save to File:** Save all patient data to `patients.txt` for persistence.
- **Load from File:** Automatically loads patient data from `patients.txt` on startup.

## How to Use (Console)
1. **Compile the Program**
	 - Make sure you have a C compiler (e.g., GCC via MinGW-w64) installed and available in your PATH.
	 - Example command:
		 ```powershell
		 gcc main.c -o main
		 ```
2. **Run the Program**
	 - In your terminal, run:
		 ```powershell
		 .\main
		 ```
3. **Menu Options**
	 - On startup, you will see a menu:
		 - `1. Add Patients`: Add new patient records.
		 - `2. Sort Patients by Room Number`: Sorts all patients by their room number.
		 - `3. Display All Patients`: Shows all patient records in a table.
		 - `4. Search Patients`: Search by name or room number.
		 - `5. Save to File`: Manually save data to `patients.txt`.
		 - `0. Exit`: Save and exit the program.

## Data Persistence
- Patient data is saved in `patients.txt` in the same directory.
- Data is loaded automatically when the program starts.

## Requirements
- C compiler (GCC recommended)
- Windows, Linux, or macOS terminal

## Notes
- This is a console-only application (no GUI).
- Maximum 100 patient records supported.
- All data is stored locally in `patients.txt`.

## Author
- Farhan Sadik


