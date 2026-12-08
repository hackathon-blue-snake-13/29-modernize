# Student Account Application Test Plan

## Purpose and execution notes

This plan describes stakeholder-verifiable tests for the current COBOL
application and can be adapted into unit and integration tests for its Node.js
replacement. It covers the menu, balance inquiry, credit, debit, and the
current balance storage lifecycle.

Run the COBOL application in a fresh process for cases that require the
starting balance of `1000.00`. Within a process, the balance is shared by the
operations and data programs, but it is held in working storage and resets
when the process ends. Amounts and balances use `PIC 9(6)V99` (six integer
digits and two implied decimal places). The application does not explicitly
validate transaction amounts.

`Actual Result` and `Status` are left unexecuted for stakeholder/tester
completion. Record observed output and mark each case `Pass` or `Fail`.

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status (Pass/Fail) | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- |
| COB-001 | Initialize a student account balance | Start a new application process. | 1. Select option `1`.<br>2. Observe the displayed balance. | The balance is displayed as `001000.00` (equivalent to `$1,000.00`). | Not executed | Not Run | Confirms the initial value set by `DataProgram`. |
| COB-002 | View balance without changing it | Start a new process with the initial balance. | 1. Select option `1` twice.<br>2. Observe both results. | Both inquiries display `001000.00`; an inquiry does not change the balance. | Not executed | Not Run | Balance inquiry is read-only. |
| COB-003 | Credit an amount with cents | Start a new process with the initial balance. | 1. Select option `2`.<br>2. Enter `250.75`.<br>3. Select option `1`. | The credit confirmation displays `001250.75`; the subsequent inquiry also displays `001250.75`. | Not executed | Not Run | Covers decimal arithmetic and persistence during the running process. |
| COB-004 | Credit zero | Start a new process with the initial balance. | 1. Select option `2`.<br>2. Enter `0.00`.<br>3. Select option `1`. | The current implementation accepts the amount, reports a credit, and the balance remains `001000.00`. | Not executed | Not Run | There is no positive-amount validation. Confirm with stakeholders whether zero-value credits should remain allowed in the Node.js app. |
| COB-005 | Apply multiple transactions to the same balance | Start a new process with the initial balance. | 1. Credit `200.00`.<br>2. Debit `50.25`.<br>3. Select option `1`. | The final balance is `001149.75`; each operation uses the balance written by the preceding operation. | Not executed | Not Run | Covers sequential read/modify/write behavior. |
| COB-006 | Debit less than the available balance | Start a new process with the initial balance. | 1. Select option `3`.<br>2. Enter `400.25`.<br>3. Select option `1`. | The debit succeeds; confirmation and subsequent inquiry show `000599.75`. | Not executed | Not Run | Verifies subtraction when sufficient funds are available. |
| COB-007 | Debit the exact available balance | Start a new process with the initial balance. | 1. Select option `3`.<br>2. Enter `1000.00`.<br>3. Select option `1`. | The debit succeeds and the resulting balance is `000000.00`. | Not executed | Not Run | The comparison allows a debit when balance equals amount. |
| COB-008 | Reject a debit greater than the available balance | Start a new process with the initial balance. | 1. Select option `3`.<br>2. Enter `1000.01`.<br>3. Select option `1`. | The application displays `Insufficient funds for this debit.` and the balance remains `001000.00`. | Not executed | Not Run | Confirms the insufficient-funds branch does not write an updated balance. |
| COB-009 | Debit zero | Start a new process with the initial balance. | 1. Select option `3`.<br>2. Enter `0.00`.<br>3. Select option `1`. | The current implementation accepts the amount, reports a debit, and the balance remains `001000.00`. | Not executed | Not Run | There is no positive-amount validation. Confirm with stakeholders whether zero-value debits should remain allowed in the Node.js app. |
| COB-010 | Reach the maximum representable balance without overflow | Start a new process with the initial balance. | 1. Select option `2`.<br>2. Enter `998999.99`.<br>3. Select option `1`. | The credit succeeds and the balance is `999999.99`, the maximum value representable by the balance field. | Not executed | Not Run | Boundary test that stays within the COBOL field's capacity. |
| COB-011 | Handle an invalid numeric menu choice | Start a new process. | 1. Enter menu choice `5`.<br>2. Observe the response and menu.<br>3. Select option `1`. | The application displays `Invalid choice, please select 1-4.`, displays the menu again, and the balance inquiry works normally. | Not executed | Not Run | Tests the `WHEN OTHER` menu branch and continuation of the loop. |
| COB-012 | Exit the application | Start the application. | 1. Select option `4`. | The application displays `Exiting the program. Goodbye!` and terminates. | Not executed | Not Run | No account operation is performed by the exit choice. |
| COB-013 | Reset the balance between process runs | Run the application and credit `200.00`; then exit. Start a new process. | 1. In the first process, credit `200.00` and exit.<br>2. Start a second process.<br>3. Select option `1`. | The second process displays `001000.00`; the previous process's update was not persisted. | Not executed | Not Run | Documents current in-memory storage behavior. Stakeholders should confirm whether persistence is required in the Node.js app. |

## Stakeholder decisions to confirm

- Should zero or negative transaction amounts be accepted? Zero is currently
  accepted; negative amounts are not explicitly validated, and behavior depends
  on how input is accepted into the unsigned COBOL numeric field.
- What should happen when a credit would exceed `999999.99`, or when input is
  malformed or outside the field's representable range? The COBOL program has no
  explicit validation or defined user-facing error for these cases.
- Should balances persist after the application exits? The current
  implementation resets to `1000.00` on each process start.
