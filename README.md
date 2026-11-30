# Bank Management System Extension

A console-based bank management application written in C++. This project extends basic client management with account transactions, including deposits, withdrawals, and total balance reporting. Client records are stored in a text file and loaded into memory for processing.

## Features

- Display all client records
- Add a new client with account-number duplication checking
- Delete, update, and search for clients
- Deposit money into an existing account
- Withdraw money with balance and non-negative amount checks
- Display the combined balance of all clients
- Persist client records in a delimiter-separated text file

## Technologies

- C++
- Standard Library: `iostream`, `string`, `fstream`, `vector`, and `iomanip`
- Visual Studio project configuration

## Build and Run

Open `Bank System Extantion.vcxproj` in Visual Studio, build the project, and run the console application. The application expects `BankClientsData1.txt` to be available in its working directory.

## Data Format

Each client record is stored on one line with fields separated by `/##/`:

`AccountNumber/##/PinCode/##/ClientName/##/PhoneNumber/##/AccountBalance`

The included data file contains sample records for demonstration. Do not use real account credentials or personal information in a public repository.

## Related Project

This application builds on the original [Bank Management System](https://github.com/abogazee515-droid/Bank-Management-System) by adding deposit, withdrawal, and total-balance operations.

## Project Structure

```text
Bank-Management-System-Extension-/
├── Bank System Extantion.cpp
├── Bank System Extantion.vcxproj
├── Bank System Extantion.vcxproj.filters
├── Bank System Extantion.vcxproj.user
├── BankClientsData1.txt
├── .gitignore
├── README.md
└── docs/
    ├── PROGRAM_FLOW.md
    ├── FUNCTION_REFERENCE.md
    ├── TRANSACTIONS_AND_PERSISTENCE.md
    └── CODE_OBSERVATIONS.md
```

## Documentation

- [Program Flow](docs/PROGRAM_FLOW.md): menu navigation and the overall execution sequence.
- [Function Reference](docs/FUNCTION_REFERENCE.md): responsibilities and interactions of the main functions.
- [Transactions and Data Persistence](docs/TRANSACTIONS_AND_PERSISTENCE.md): deposit, withdrawal, balance updates, and file operations.
- [Code Observations](docs/CODE_OBSERVATIONS.md): implementation details and limitations observed in the submitted source.

## Project Scope

This repository documents the submitted implementation. The source code is preserved as provided; documentation describes its current behavior and does not imply that the application has been compiled, tested, or corrected.
