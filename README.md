# Bank Management System (C++ OOP)

A console-based banking and currency exchange application built with **C++** and **Visual Studio**, designed around **Object-Oriented Programming (OOP)**, modular class/header decomposition, and **Separation of Concerns**.

## Architecture & Separation of Concerns

Instead of putting everything inside a single `main()` function, responsibilities are split across dedicated header modules (`.h`) and an entry point (`BankWith_OOP.cpp`):

- **Domain & Core Entities:** Account, client, user, and currency models (e.g., `clsBankClient.h`, `clsCurrency.h`, `clsPerson.h`).
- **Presentation / Console Screens:** Dedicated screen classes for each workflow (e.g., `clsMainScreen.h`, `clsTransactionsScreen.h`, `clsLoginScreen.h`, `clsCurrencyExchangeMainScreen.h`, CRUD screens).
- **Validation & Helpers:** Reusable input/string/date/formatting utilities (e.g., `clsInputValidate.h`, `clsString.h`, `clsDate.h`, `clsScreen.h`).
- **Persistence (File Handling):** Text-based storage for reference/application data (such as `Bank_Currencies.txt`), kept separate from UI logic.

## Key Features

- Client and user management (add, find, update, delete, list).
- Banking transactions (deposit, withdraw, transfers, total balances, logs).
- Currency listing, lookup, exchange, and calculator workflows.
- Authentication and access-flow screens.

## Repository Structure

```text
├── BankWith_OOP.sln
└── BankWith_OOP/
    ├── BankWith_OOP.cpp
    ├── BankWith_OOP.vcxproj
    ├── BankWith_OOP.vcxproj.filters
    ├── Bank_Currencies.txt
    └── cls*.h
