# Student Account Management System

This directory documents the small, interactive COBOL account program in
`src/cobol/`. The program demonstrates a single student account balance with
balance inquiry, credit, and debit operations.

## COBOL programs

| File | Program ID | Purpose |
| --- | --- | --- |
| [`main.cob`](../src/cobol/main.cob) | `MainProgram` | Displays the menu, reads a choice, and dispatches account operations. |
| [`operations.cob`](../src/cobol/operations.cob) | `Operations` | Implements balance inquiry, credit, and debit transaction logic. |
| [`data.cob`](../src/cobol/data.cob) | `DataProgram` | Holds the balance in working storage and handles `READ` and `WRITE` requests. |

### `main.cob` — menu and program flow

`MAIN-LOGIC` repeatedly displays four choices and calls `Operations` for
choices 1–3:

- `1` calls `Operations` with `TOTAL ` to show the balance.
- `2` calls `Operations` with `CREDIT` to add funds.
- `3` calls `Operations` with `DEBIT ` to withdraw funds.
- `4` ends the loop and displays a goodbye message.

Other choices display an invalid-choice message. The menu choice is stored in
`USER-CHOICE` (`PIC 9`).

### `operations.cob` — transaction logic

`Operations` dispatches on the operation passed by `MainProgram`:

- **`TOTAL `** reads the balance from `DataProgram` and displays it.
- **`CREDIT`** prompts for an amount, reads the current balance, adds the
  amount, writes the result, and displays the new balance.
- **`DEBIT `** prompts for an amount and reads the current balance. If the
  balance is at least the requested amount, it subtracts and writes the new
  balance; otherwise it displays an insufficient-funds message and does not
  write a balance.

The operation and amount fields are six-character operation codes and
`PIC 9(6)V99` amounts, respectively.

### `data.cob` — in-memory balance

`DataProgram` initializes `STORAGE-BALANCE` to `1000.00`. Its procedure accepts
an operation and a balance by reference:

- **`READ`** copies `STORAGE-BALANCE` to the supplied balance.
- **`WRITE`** copies the supplied balance into `STORAGE-BALANCE`.

The balance is held in working storage only; this program does not save it to a
file or database.

## Student account business rules and limitations

- The program models one balance, not multiple individually identified student
  accounts.
- The balance starts at `1000.00` each time the program runs. Updates last only
  for that running process.
- Balance and transaction amounts use `PIC 9(6)V99`: six integer digits and
  two implied decimal places.
- A credit adds the entered amount. There is no explicit positive-amount or
  overflow validation in the transaction logic.
- A debit is allowed when the current balance is greater than or equal to the
  entered amount. A debit larger than the balance is rejected without changing
  the stored balance, preventing an overdraft through this operation.
- There is no explicit validation of transaction input, authentication,
  student identification, transaction history, or concurrent account access.

## Program flow

`MainProgram` calls `Operations`, which calls `DataProgram` to read or update
the balance. `DataProgram` returns control to `Operations`, and the result is
displayed before control returns to the menu.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram

    User->>Main: Select menu option
    alt View balance (option 1)
        Main->>Ops: CALL 'TOTAL '
        Ops->>Data: CALL 'READ' with FINAL-BALANCE
        Data-->>Ops: Copy STORAGE-BALANCE to FINAL-BALANCE
        Ops-->>User: Display current balance
    else Credit account (option 2)
        Main->>Ops: CALL 'CREDIT'
        Ops-->>User: Prompt for credit amount
        User->>Ops: Enter amount
        Ops->>Data: CALL 'READ' with FINAL-BALANCE
        Data-->>Ops: Copy STORAGE-BALANCE to FINAL-BALANCE
        Ops->>Ops: Add amount to FINAL-BALANCE
        Ops->>Data: CALL 'WRITE' with FINAL-BALANCE
        Data->>Data: Copy FINAL-BALANCE to STORAGE-BALANCE
        Ops-->>User: Display credited amount and new balance
    else Debit account (option 3)
        Main->>Ops: CALL 'DEBIT '
        Ops-->>User: Prompt for debit amount
        User->>Ops: Enter amount
        Ops->>Data: CALL 'READ' with FINAL-BALANCE
        Data-->>Ops: Copy STORAGE-BALANCE to FINAL-BALANCE
        alt Balance is sufficient
            Ops->>Ops: Subtract amount from FINAL-BALANCE
            Ops->>Data: CALL 'WRITE' with FINAL-BALANCE
            Data->>Data: Copy FINAL-BALANCE to STORAGE-BALANCE
            Ops-->>User: Display debited amount and new balance
        else Insufficient funds
            Ops-->>User: Display insufficient-funds message
        end
    else Exit (option 4)
        Main-->>User: Display goodbye message
    else Invalid menu choice
        Main-->>User: Display invalid-choice message
    end
    Note over User,Data: After options 1-3, control returns to the menu.
```
