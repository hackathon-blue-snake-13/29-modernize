# COBOL Legacy System Documentation

## Overview

This documentation provides a comprehensive guide to the COBOL-based Account Management System. The system is designed to handle student account operations including balance inquiries, credit transactions, and debit transactions. This is a legacy system that may be subject to modernization efforts.

---

## COBOL Files Summary

### 1. **data.cob** - Data Management Module

**Purpose:** Central data storage and manipulation module for account balance information.

**Key Responsibilities:**

- Maintains student account balance in persistent storage
- Provides read and write operations for account data
- Acts as the data layer for the account management system

**Key Functions:**

- `READ` Operation: Retrieves the current account balance from storage
- `WRITE` Operation: Updates the account balance in storage

**Data Structures:**

- `STORAGE-BALANCE`: Primary storage location for account balance (PIC 9(6)V99)
  - Format: 6 digits with 2 decimal places
  - Default value: 1000.00
- `OPERATION-TYPE`: Specifies the operation to perform (READ or WRITE)
- `BALANCE`: Linkage section variable for passing balance data

**Business Rules:**

- Initial balance is set to 1000.00 for all accounts
- Balance is maintained as a numeric value with exactly 2 decimal places
- All balance operations must go through this module to ensure data consistency

---

### 2. **main.cob** - Main Menu and Controller Program

**Purpose:** Entry point for the Account Management System; provides the user interface and orchestrates program flow.

**Key Responsibilities:**

- Displays an interactive menu for account operations
- Accepts user input and routes requests to appropriate modules
- Manages the application lifecycle and user session flow

**Key Functions:**

- Menu Display: Shows available options to the user
  - Option 1: View Account Balance
  - Option 2: Credit Account (deposit funds)
  - Option 3: Debit Account (withdraw funds)
  - Option 4: Exit Program
- User Choice Processing: Routes user selections to the Operations module
- Session Management: Continues program execution until user selects exit

**Menu Operations:**

| Choice | Operation | Description |
| -------- | ----------- | ------------- |
| 1 | TOTAL | Display current account balance |
| 2 | CREDIT | Add funds to account |
| 3 | DEBIT | Remove funds from account |
| 4 | EXIT | Terminate the program |

**Business Rules:**

- User must select a valid option (1-4)
- Invalid selections display an error message and re-prompt the user
- Program continues until user explicitly chooses to exit
- Graceful shutdown with goodbye message upon exit

---

### 3. **operations.cob** - Business Logic and Transaction Processing

**Purpose:** Implements core business logic for all account transactions and operations.

**Key Responsibilities:**

- Processes balance inquiries, credit, and debit transactions
- Communicates with the Data module to persist changes
- Validates transactions before execution
- Provides user feedback on transaction results

**Key Functions:**

#### `TOTAL` - View Account Balance

- Retrieves current balance from DataProgram
- Displays balance to user
- No balance modification

#### `CREDIT` - Credit Account (Deposit)

- Prompts user for credit amount
- Retrieves current balance
- Adds credit amount to current balance
- Saves updated balance to storage
- Displays confirmation with new balance

#### `DEBIT` - Debit Account (Withdrawal)

- Prompts user for debit amount
- Retrieves current balance
- Validates sufficient funds availability
- If funds available:
  - Subtracts debit amount from balance
  - Saves updated balance to storage
  - Displays confirmation with new balance
- If insufficient funds:
  - Displays error message
  - No balance modification

**Data Structures:**

- `OPERATION-TYPE`: Operation to perform (TOTAL, CREDIT, DEBIT)
- `AMOUNT`: Transaction amount entered by user (PIC 9(6)V99)
- `FINAL-BALANCE`: Current account balance being processed

---

## Student Account Business Rules

### Account Structure

- Each student account maintains a numeric balance with 2 decimal places
- Accounts are initialized with a default balance of $1000.00

### Transaction Rules

#### Balance Inquiry

- Read-only operation
- Does not modify account balance
- Provides immediate feedback to user

#### Credit Transactions (Deposits)

- Accepts any positive numeric amount
- Always succeeds if amount is valid
- Updates balance immediately
- Balance = Previous Balance + Credit Amount

#### Debit Transactions (Withdrawals)

- Requires sufficient available balance
- Fails if requested amount exceeds current balance
- Prevents overdrafts
- Balance = Previous Balance - Debit Amount (only if sufficient funds)

### Data Integrity

- All balance modifications must be persisted through the DataProgram module
- Balance values are always maintained with 2 decimal places (monetary format)
- No concurrent transaction handling; operations are sequential

### Error Handling

- Invalid menu choices are caught and re-prompted
- Insufficient funds errors prevent transaction execution
- All operations provide user feedback via DISPLAY statements

---

## System Architecture

```text
┌─────────────────────────────────┐
│   MainProgram (main.cob)         │
│   - User Interface               │
│   - Menu Management              │
└──────────────┬──────────────────┘
               │
               │ Calls Operations USING 'TOTAL'/'CREDIT'/'DEBIT'
               │
┌──────────────▼──────────────────┐
│  Operations (operations.cob)      │
│  - Business Logic                │
│  - Transaction Processing        │
└──────────────┬──────────────────┘
               │
               │ Calls DataProgram USING 'READ'/'WRITE'
               │
┌──────────────▼──────────────────┐
│   DataProgram (data.cob)         │
│   - Data Persistence             │
│   - Balance Storage              │
└─────────────────────────────────┘
```

---

## Execution Flow

1. **Program Start**: MainProgram displays welcome menu
2. **User Input**: User selects operation (1-4)
3. **Operation Routing**: MainProgram calls Operations with operation type
4. **Transaction Processing**: Operations executes business logic
5. **Data Access**: Operations calls DataProgram to read/write balance
6. **User Feedback**: Result displayed to user
7. **Loop/Exit**: Returns to menu (steps 2-6) or exits if user chose option 4

---

## Data Storage

- **Account Balance Format**: PIC 9(6)V99 (6 digits + 2 decimals)
  - Supported Range: $0.00 - $9999.99
  - Default Initial Value: $1000.00
  - Used in all three modules for consistency

---

## Notes for Modernization

This system is a legacy COBOL application and may be targeted for modernization. Key areas to consider:

- **User Interface**: Interactive console-based menu could be replaced with web/mobile UI
- **Data Persistence**: Currently uses in-memory storage; consider migration to database
- **Error Handling**: Could be enhanced with more comprehensive validation
- **Concurrency**: No support for simultaneous account access; modernization could add multi-user support
- **Audit Trail**: Consider adding transaction history/logging
- **Security**: Current system lacks authentication; modernization should implement proper security controls

---

## Technical Details

**Language:** COBOL (Legacy)
**Program Type:** Interactive Batch Processing
**Compilation Requirements:** COBOL compiler compatible with the syntax used
**Operating Environment:** Console/Terminal based interface
**Dependencies:** None (self-contained system)

---

## Sequence Diagram - Data Flow

The following diagram illustrates the data flow and interactions between system components for each type of operation:

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations  
    participant Data as DataProgram

    Note over User,Data: SCENARIO 1 - View Balance (Option 1)
    User->>Main: Select Option 1
    Main->>Ops: CALL with 'TOTAL'
    Ops->>Data: CALL with 'READ'
    Data-->>Ops: Return BALANCE 1000.00
    Ops-->>User: Display Balance: 1000.00
    Ops-->>Main: Return

    Note over User,Data: SCENARIO 2 - Credit Account (Option 2)
    User->>Main: Select Option 2
    Main->>Ops: CALL with 'CREDIT'
    Ops-->>User: Prompt Amount
    User->>Ops: Enter 500.00
    Ops->>Data: CALL with 'READ'
    Data-->>Ops: Return BALANCE 1000.00
    Ops->>Ops: Calculate 1000.00 + 500.00
    Ops->>Data: CALL with 'WRITE' 1500.00
    Data->>Data: Store 1500.00
    Data-->>Ops: Confirm
    Ops-->>User: Display New Balance 1500.00
    Ops-->>Main: Return

    Note over User,Data: SCENARIO 3A - Debit Success (Option 3)
    User->>Main: Select Option 3
    Main->>Ops: CALL with 'DEBIT'
    Ops-->>User: Prompt Amount
    User->>Ops: Enter 300.00
    Ops->>Data: CALL with 'READ'
    Data-->>Ops: Return BALANCE 1500.00
    Ops->>Ops: Check 1500.00 >= 300.00 YES
    Ops->>Ops: Calculate 1500.00 - 300.00
    Ops->>Data: CALL with 'WRITE' 1200.00
    Data->>Data: Store 1200.00
    Data-->>Ops: Confirm
    Ops-->>User: Display New Balance 1200.00
    Ops-->>Main: Return

    Note over User,Data: SCENARIO 3B - Debit Failure (Insufficient Funds)
    User->>Main: Select Option 3
    Main->>Ops: CALL with 'DEBIT'
    Ops-->>User: Prompt Amount
    User->>Ops: Enter 2000.00
    Ops->>Data: CALL with 'READ'
    Data-->>Ops: Return BALANCE 1200.00
    Ops->>Ops: Check 1200.00 >= 2000.00 NO
    Ops-->>User: Error: Insufficient Funds
    Ops-->>Main: Return (No data written)
```

---

## Contact & Support

For questions regarding this legacy system or modernization planning, please refer to the main repository documentation.
