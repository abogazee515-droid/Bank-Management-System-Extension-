# Function Reference

This document describes the responsibilities and interactions of the main functions in the submitted source.

## Menu and navigation

| Function | Responsibility |
|---|---|
| `MainMenue(short C)` | Maps the main-menu number to an `enMainMenue` value. |
| `Interface()` | Prints the main menu options. |
| `dashboard(string DataFile, enMainMenue MainPage)` | Dispatches the selected main-menu operation. |
| `TheMainMenu()` | Controls the main menu loop and exits when `Exit` is selected. |
| `TransactionScreen()` | Prints transaction choices. |
| `ChoseTrasaction()` | Reads a transaction choice and maps it to `enTransactioMenu`. |
| `PerformTransactuionMune(...)` | Executes the selected transaction action. |
| `TheTransactuionMune()` | Loads client records and loops through transaction choices. |
| `GoBackToTheTransactionScreen()` | Pauses before returning to the transaction menu. |

## Data conversion and persistence

| Function | Responsibility |
|---|---|
| `ConvertToOneLine(stClientData Data, string Seperator)` | Serializes a client into the five-field text record format. |
| `SplitString(string Text)` | Splits one record using the `/##/` delimiter. |
| `FailDataintoStructViaVector(string Line)` | Converts a file line into an `stClientData` structure. |
| `AllClientsData(string DataFile)` | Reads all non-empty lines and returns parsed clients in a vector. |
| `PrintFileContent(string FileName)` | Prints file lines to the console. |

## Client operations

| Function | Responsibility |
|---|---|
| `AccountNumber()` | Prompts for and returns an account number. |
| `CheckAccountNumberRepeatation(...)` | Checks whether a proposed account number already exists in the loaded client vector. |
| `ReadData(string FileData)` | Collects new client fields and checks account-number uniqueness. |
| `ToAddNewClient(string DataFile)` | Controls the add-client interaction and asks whether to continue adding. |
| `PushTheNewClientToTheFile(...)` | Appends the supplied client vector to the data file. |
| `PrintClientData(stClientData Client)` | Displays one client's fields. |
| `IsClientexist(...)` | Searches by account number and copies the matching record to an output parameter. |
| `MarkOfDeletion(...)` | Marks a matching in-memory record by setting `AccountDeletion` to true. |
| `PushAllClientsExceptTheMarkedOneToTheFile(...)` | Rewrites the file while omitting records marked for deletion. |
| `DeleteClientByAccountNumber(string DataFile)` | Coordinates lookup, confirmation, marking, and file rewrite for deletion. |
| `EnterTheNewData(string AccNum)` | Reads replacement client details while retaining the supplied account number. |
| `UpdateClientByAccountNumber(string DataFile)` | Finds a client, requests confirmation, replaces its in-memory record, and rewrites the file. |
| `ToFindClient(string DataFile)` | Searches for and displays one client. |
| `ShowAllClientList(string DataFile)` | Loads and displays all clients in tabular form. |

## Transaction operations

| Function | Responsibility |
|---|---|
| `DepositScreen(vector<stClientData>&)` | Finds an account, reads a deposit amount, requests a balance update, and persists the vector. |
| `WithdrawScreen(vector<stClientData>&)` | Finds an account, validates the requested withdrawal against the balance and zero, updates, and persists. |
| `UpdateBalance(vector<stClientData>&, double Amount, string AccNum)` | Finds the account, requests confirmation, and adds the signed amount to the balance. |
| `TotalBalance(vector<stClientData>&)` | Prints each client's balance and accumulates the total. |

## Important data relationships

- `stClientData` is the record type shared by file parsing, client operations, and transactions.
- `AllClientsData()` is the common loading path for the file-backed records.
- `UpdateBalance()` changes the in-memory vector; the transaction screen then calls `PushAllClientsExceptTheMarkedOneToTheFile()` to rewrite the file.
- The delimiter is `/##/`; the stored field order is account number, PIN, client name, phone number, and balance.
