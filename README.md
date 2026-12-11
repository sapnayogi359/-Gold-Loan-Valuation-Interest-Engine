#Gold Loan Valuation & Interest Engine (P321)

**Author:** Sapna Yogi\
**Language:** C++\
**Project ID:** P321\
**Project Type:** Console-based application

## Overview

The Gold Loan Valuation & Interest Engine is a C++ console application
that estimates a loan amount against pledged gold. It uses the gold
weight, purity, gold rate per gram, and optional stone-weight deduction
to calculate the estimated gold value and eligible loan amount. It also
calculates monthly simple interest and prints a valuation sheet for each
pledge.

The program accepts details for up to three pledge records in one run.

## Features

-   Enter customer and gold pledge details.
-   Calculate loan eligibility using three overloaded `loanAmount()`
    functions.
-   Calculate a basic loan amount without a stone deduction.
-   Deduct stone weight before calculating the gold value.
-   Apply an illustrative promotional loan-to-value (LTV) ratio.
-   Calculate estimated monthly simple interest.
-   Display a formatted valuation sheet.
-   Validate basic input ranges and report errors using exception
    handling.

## C++ Concepts Demonstrated

-   **Structures:** `Pledge` stores customer and gold pledge
    information.
-   **Classes and objects:** `Valuer` groups valuation and
    interest-calculation operations.
-   **Function overloading:** Three versions of `loanAmount()` accept
    different parameter lists.
-   **Constant data members:** The standard LTV, promotional LTV, and
    annual interest rate are initialized as constants.
-   **Exception handling:** `try`, `throw`, and `catch` handle invalid
    values and calculation choices.
-   **Formatted output:** `iomanip`, `fixed`, `setprecision`, and `setw`
    format the valuation sheet.
-   **Arrays and loops:** An array stores three pledge records, and
    loops process them.

## Calculation Method

The program uses the following illustrative assumptions:

-   Standard LTV: **75%**
-   Promotional LTV: **80%**
-   Annual simple interest rate: **12%**

These values are fixed in the `Valuer` class for demonstration. They are
not live market rates, bank-approved lending terms, or financial advice.

### 1. Net Gold Weight

For calculations that include stone deduction:

``` text
Net Gold Weight = Gross Gold Weight - Stone Weight
```

### 2. Estimated Gold Value

``` text
Gold Value = Net Gold Weight × (Purity / 100) × Gold Rate per Gram
```

For the basic calculation, the full gross weight is used because no
stone deduction is passed to that overload.

### 3. Estimated Loan Amount

``` text
Loan Amount = Gold Value × Applicable LTV
```

The applicable LTV is 75% for the standard calculations and 80% for the
promotional calculation.

### 4. Monthly Simple Interest

``` text
Monthly Interest = Loan Amount × (Annual Interest Rate / 100) / 12
```

## Project Structure

``` text
Gold-Loan-Valuation-Engine/
├── main.cpp
└── README.md
```

## Requirements

-   macOS, Windows, or Linux
-   Visual Studio Code (or another C++ editor)
-   A C++ compiler that supports C++17, such as `clang++` or `g++`

## How to Compile and Run

### macOS (Terminal in VS Code)

1.  Open the project folder in VS Code.
2.  Save the source code as `main.cpp`.
3.  Open **Terminal → New Terminal**.
4.  Compile the program:

``` bash
clang++ -std=c++17 main.cpp -o main
```

5.  Run it:

``` bash
./main
```

### Windows (MinGW g++)

Compile:

``` bash
g++ -std=c++17 main.cpp -o main.exe
```

Run in PowerShell:

``` powershell
.\main.exe
```

## How to Use

1.  Run the program.
2.  Enter the customer's name.
3.  Enter the gross gold weight in grams.
4.  Enter gold purity as a percentage.
5.  Enter the gold rate per gram.
6.  Enter the stone-weight deduction in grams.
7.  Choose one of the three calculation methods:
    -   `1` --- Basic calculation (uses gross weight).
    -   `2` --- Calculation after stone-weight deduction.
    -   `3` --- Promotional calculation after stone-weight deduction.
8.  Read the generated valuation sheet.
9.  Repeat for the next pledge. The program processes three pledge
    entries and then exits.

## Input Validation

The program checks that:

-   Gold weight is greater than zero.
-   Purity is greater than zero and no more than 100%.
-   Gold rate is greater than zero.
-   Stone weight is non-negative and less than gross gold weight.
-   The selected calculation method is 1, 2, or 3.

Invalid values are reported through exception handling. Restart the
program to enter a corrected pledge after an invalid pledge entry.

## Limitations

-   The program handles three pledge entries per execution.
-   Product/customer records are stored in memory and are not saved to a
    database or file.
-   Gold rates and LTV/interest assumptions are entered or defined for
    demonstration; the program does not fetch live market or bank data.
-   Monthly interest is a simple estimate based on the fixed annual
    rate; fees, taxes, compounding, and lender-specific rules are not
    included.

## Future Enhancements

-   Save pledge records to a file or database.
-   Allow users to add any number of pledges.
-   Add case-insensitive customer search and pledge history.
-   Read current gold rates from a trusted data source.
-   Make LTV and interest assumptions configurable.
-   Add repayment schedules and more detailed interest calculations.

## Disclaimer

This project is an educational C++ demonstration. Its loan and interest
outputs are illustrative estimates only. Actual gold-loan eligibility,
valuation, interest, and charges depend on the lender's policies and
applicable regulations.
