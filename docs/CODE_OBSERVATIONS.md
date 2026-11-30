# Code Observations

These notes describe behaviors visible in the submitted source. They are documentation only; the C++ source has not been modified.

## Input and control-flow observations

- `ChoseTrasaction()` handles choices 1 through 4 but has no explicit return statement for other values. An invalid input can therefore lead to undefined behavior when the returned enum value is used.
- `dashboard()` is declared with return type `void`, which is consistent with its use as a dispatcher.
- `ReadData()` checks for duplicate account numbers against the records loaded from the file before accepting the new account number.

## Add-client persistence observation

`ToAddNewClient()` keeps newly accepted clients in `VectorAfterAdd` and calls `PushTheNewClientToTheFile()` with that vector on every loop iteration. Since the writer opens the file in append mode and writes every record in the vector, clients already written during an earlier iteration can be appended again when another client is added in the same session.

## Transaction validation observations

- `DepositScreen()` does not check that the entered deposit amount is greater than zero.
- `WithdrawScreen()` rejects values larger than the client's balance and values below zero. It does not explicitly reject a zero withdrawal.
- `UpdateBalance()` asks for confirmation and then adds the signed amount to the matched account balance.

## File parsing assumptions

`FailDataintoStructViaVector()` accesses five vector elements by fixed index and converts the fifth token using `stod()`. It assumes each non-empty record has the expected five fields and a valid numeric balance.

## Platform dependency

The program uses `system("cls")` and `system("pause>0")`, which are Windows command-shell conventions. The Visual Studio project files are included with the source.

## Verification status

This repository preserves the submitted code. These notes are based on source inspection; they do not claim that the program has been compiled or runtime-tested.
