# AiDD-sofisch-lab01
Employee Management (Model · View · Data · Controller)

A small console app that manages employees stored in a CSV file.
Demonstrates OOP (encapsulation, inheritance, polymorphism), separation of concerns, and basic persistence.

Overview

Model: employee.py

Employee with validated properties (id, fname, lname, department, phNumber)

Manager(Employee) adds team_size and overrides __str__ (polymorphism)

Includes smoke test harness under if __name__ == "__main__"

Data Layer: employeedata.py

load_employees() / save_employees() for CSV round-trip

View (I/O only): EmployeeView.py

Menu, prompts, display helpers, message helpers (no business rules)

Controller: employeeapp.py

Coordinates model, data, and view; handles create/edit/delete/list flows and errors

Requirements

Python 3.10+

(Optional) pytest for running automated tests

Setup
# optional: create & activate a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# optional: install pytest for tests
pip install pytest

Running the App

Run the controller (employeeapp.py):

python employeeapp.py

Menu
Employee Management Menu
----------------------------
1. Add Employee
2. Add Manager
3. Edit Employee
4. Delete Employee
5. List Employees
6. Save
7. Load
8. Quit

Sample Run
Adding an Employee
Employee Management Menu
----------------------------
1. Add Employee
2. Add Manager
3. Edit Employee
4. Delete Employee
5. List Employees
6. Save
7. Load
8. Quit
Select an option (1-8): 1

Enter Employee Information
ID (string): E001
First name: Alice
Last name: Smith
Department (3 uppercase letters): HRD
Phone (accepts formatted styles): (317) 555-1212

Employee created and saved.

Adding a Manager
Select an option (1-8): 2

Enter Employee Information
ID (string): M100
First name: Bob
Last name: Brown
Department (3 uppercase letters): ENG
Phone (accepts formatted styles): 317.444.5678

Manager Details
Team size (non-negative integer): 5

Manager created and saved.

Listing Employees
Select an option (1-8): 5

Employees
---------
1. E001 - Smith, Alice - HRD - (317)555-1212
2. M100 - Brown, Bob - ENG - (317)444-5678 (Manager: team_size=5)

Editing
Select an option (1-8): 3

Employees
---------
1. E001 - Smith, Alice - HRD - (317)555-1212
2. M100 - Brown, Bob - ENG - (317)444-5678 (Manager: team_size=5)

Enter the employee number (1-2): 1

Edit Employee (leave blank to keep current value)
Current values: {'id': 'E001', 'fname': 'Alice', 'lname': 'Smith', 'department': 'HRD', 'phNumber': '(317)555-1212', 'role': 'Employee'}
New first name: Alicia
New last name:
New department:
New phone:

Employee updated and saved.

Deleting
Select an option (1-8): 4

Employees
---------
1. E001 - Smith, Alicia - HRD - (317)555-1212
2. M100 - Brown, Bob - ENG - (317)444-5678 (Manager: team_size=5)

Enter the employee number (1-2): 1
Are you sure you want to delete this employee? (y/n): y

Employee deleted and saved.

Quitting
Select an option (1-8): 8
Goodbye!

Running the Model Smoke Tests

Run employee.py directly:

python employee.py


Valid objects print to the console.

Invalid ones are logged to employee_test.log with timestamps and error messages.

Example log entry:

2025-09-15 15:12:03,112 ERROR: Employee creation failed for data={'id': 'E003', 'fname': 'Dan', 'lname': 'Green', 'department': 'FiN', 'phNumber': '1234567890'}: Department must be exactly 3 uppercase letters (e.g., 'ENG').

Running Unit Tests (Optional)

Run all pytest tests:

pytest -v


Example output:

test_employee.py::test_create_valid_employee_and_manager PASSED
test_employee.py::test_employee_validation_errors[phNumber-555-121-Phone number must have 10 digits] PASSED
test_employee.py::test_manager_team_size_validation PASSED

Design Notes

Encapsulation: all attributes validated via @property.

Inheritance: Manager(Employee) extends base class.

Polymorphism: __str__ override means display_employees() prints Employees and Managers differently.

Layers:

Model = rules/validation

Data = CSV persistence

View = user input/output

Controller = coordination
