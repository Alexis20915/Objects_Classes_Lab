# BankAccount Class

This project is a simple C++ program that simulates a bank system. Users can create bank accounts, deposit money, withdraw money, and change account names.

## Data Dictionary

| Variable Name         | Type           | What It Stores                         |
|-----------------------|---------------|------------------------------------------|
| `accountNumber`       | `std::string` | The account's unique number              |
| `accountHolderName`   | `std::string` | The name of the account owner            |
| `balance`             | `double`      | The amount of money in the account       |

## Methods List

| Method Name                          | Returns      | Purpose                                              |
|-------------------------------------|-------------|------------------------------------------------------|
| `BankAccount()`                     | Constructor | Creates an empty account                              |
| `BankAccount(num, name, bal)`       | Constructor | Creates an account with starting information         |
| `getAccountNumber()`                | `string`    | Gets the account number                               |
| `getAccountHolderName()`            | `string`    | Gets the account holder's name                        |
| `getBalance()`                      | `double`    | Gets the current account balance                      |
| `setAccountHolderName(name)`        | `void`      | Changes the account holder’s name                     |
| `deposit(amount)`                   | `bool`      | Adds money if the amount is valid                     |
| `withdraw(amount)`                  | `bool`      | Takes money out if enough balance exists              |

## What the Program Does

- Lets users create multiple bank accounts  
- Stores accounts in a vector  
- Allows deposits and withdrawals  
- Prevents overdrawing money  
- Uses a menu so users can choose actions  

## Assignment Info

Objects & Classes Lab — Bank Account Program
