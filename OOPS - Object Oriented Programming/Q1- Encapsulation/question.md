
# 1. Encapsulation – Bank Account Management System

## Problem Statement

You are developing a Bank Account Management System. A bank needs to ensure that customers cannot directly modify their account balance. All balance-related operations must happen through secure methods.

## Your Task

Create a `BankAccount` class that maintains the account holder's details and balance securely using Encapsulation.

## Requirements

1. Create a `BankAccount` class with:
   - Account holder name
   - Account number
   - Account balance
2. Make the account balance private so it cannot be accessed directly outside the class.
3. Implement the following methods:
   - `deposit(amount)` – Adds money to the account.
   - `withdraw(amount)` – Deducts money if sufficient balance exists.
   - `getBalance()` – Returns the current balance.
   - `displayDetails()` – Displays account information.
4. Prevent the following operations:
   - Depositing negative or zero amounts.
   - Withdrawing more than the available balance.
   - Direct modification of the account balance.

## Expected Behaviour

```text
Account Holder: Rahul
Account Number: 12345

Initial Balance: 5000

Depositing: 2000
New Balance: 7000

Withdrawing: 3000
Remaining Balance: 4000

Withdrawing: 6000
Insufficient Balance!

Final Balance: 4000
```

## Bonus Challenges

- Add a minimum balance requirement of Rs. 500.
- Maintain a transaction history.
- Add a method to display the last five transactions.
