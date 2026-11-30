# Program Flow

## 1. Entry point

Execution begins in `main()`, which calls `TheMainMenu()`. The application is menu-driven: it repeatedly displays the main menu, reads a numeric choice, maps that choice to an enum value, and dispatches the selected operation.

## 2. Main menu cycle

The main navigation is:

`main() → TheMainMenu() → Interface() → MainMenue(choice) → dashboard(ClientDataFile, option)`

- `Interface()` prints the seven main options.
- `MainMenue(short C)` converts the numeric selection to `enMainMenue`.
- `dashboard(...)` calls the function associated with the selected option.
- `TheMainMenu()` repeats until the selected option is `Exit`.

The main options are: show clients, add, delete, update, find, transactions, and exit.

## 3. Client record model

`stClientData` represents one client. It stores account number, PIN, name, phone number, balance, and an `AccountDeletion` flag used during deletion.

## 4. File loading pipeline

The program uses `BankClientsData1.txt` as its data file.

`AllClientsData()` reads the file line by line. Each non-empty line is passed to `FailDataintoStructViaVector()`, which calls `SplitString()` to separate the five stored fields using `/##/`. The balance text is converted to `double` with `stod()`. Parsed records are stored in a `vector<stClientData>`.

## 5. Transaction navigation

When the main menu selection is `Transaction`, `dashboard()` calls `TheTransactuionMune()`. That function loads client records into a vector, repeatedly shows `TransactionScreen()`, reads the transaction choice using `ChoseTrasaction()`, and dispatches it through `PerformTransactuionMune()`.

Transaction options:
1. Deposit
2. Withdraw
3. Total balance
4. Return to the main menu

## 6. Deposit flow

`DepositScreen()` asks for an account number until `IsClientexist()` finds a matching record. It displays the client, reads the deposit amount, and calls `UpdateBalance()`. The update function asks for confirmation and, when confirmed, adds the amount to the client's balance. The client vector is then written back to the file.

## 7. Withdrawal flow

`WithdrawScreen()` finds and displays the selected client, then asks for the withdrawal amount. It rejects an amount greater than the current balance and rejects negative values. It passes the negative amount to `UpdateBalance()`, which subtracts it from the balance after confirmation. The updated records are persisted to the data file.

## 8. Returning from a transaction

After deposit, withdrawal, or total balance reporting, `PerformTransactuionMune()` calls `GoBackToTheTransactionScreen()` and shows the transaction menu again. Selecting `MainMenu` ends the transaction loop.
