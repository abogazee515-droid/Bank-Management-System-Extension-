# Transactions and Data Persistence

## Record storage

The application stores one client per line in `BankClientsData1.txt`. The delimiter is `/##/`, and the fields are serialized in this order:

1. Account number
2. PIN code
3. Client name
4. Phone number
5. Account balance

`ConvertToOneLine()` serializes a structure. `SplitString()` separates a line. `FailDataintoStructViaVector()` converts the tokens back into a structure, including converting the balance with `stod()`.

## In-memory processing

`AllClientsData()` loads the file into `vector<stClientData>`. Client and transaction functions operate on this vector. A change in the vector is not durable until the relevant file-writing function is called.

## Deposit

1. Ask for an account number.
2. Repeat the lookup prompt until `IsClientexist()` finds the account.
3. Display the selected client.
4. Read the deposit amount.
5. Call `UpdateBalance()` with the entered amount.
6. If the user confirms, add the amount to the account balance.
7. Rewrite the data file from the client vector.

The submitted deposit function does not contain a check that the amount is positive.

## Withdrawal

1. Ask for an account number and find the matching client.
2. Display the selected client and read the withdrawal amount.
3. Reject an amount greater than the available balance.
4. Reject a negative amount.
5. Call `UpdateBalance()` with the amount multiplied by `-1`.
6. If the user confirms, the signed amount is added to the balance, reducing it.
7. Rewrite the data file.

## Balance summary

`TotalBalance()` loops through the client vector, prints each account balance, and adds each value to a running `Total` variable before printing the combined amount.

## File append and rewrite behavior

- New client entries are written using append mode in `PushTheNewClientToTheFile()`.
- Delete and update operations use `PushAllClientsExceptTheMarkedOneToTheFile()`, which opens the file in output mode and writes the records that are not marked for deletion.
- The same rewrite function is also used after deposit and withdrawal to persist the current client vector.

## Data safety

The included records are sample data supplied for this project. Never place actual PINs, account information, phone numbers, or other private client data in a public repository.
