# CLI Wallet Tracker (C)

A command-line allowance and spending tracker built with **C**. This project focuses on practicing core systems programming concepts, input validation, file handling, data persistence, and problem-solving without relying on AI-generated solutions.

I built this project to strengthen my C programming fundamentals and maintain my ability to solve problems independently.
Rather than relying on AI-generated implementations, I wanted to challenge myself to think through the application logic, handle edge cases, implement input validation, and work with file persistence on my own.
The goal was not just to build a working application, but to improve my problem-solving skills and become more confident writing software independently.

## Overview

CLI Wallet Tracker allows users to create and manage a personal wallet directly from the terminal. Users can set an initial allowance, track their spending, add funds, and review their remaining balance.

All wallet information is automatically saved to a local `wallet_data.txt` file, allowing data to persist between program executions.

On the first launch, the application guides the user through an onboarding process. On subsequent launches, it loads the existing wallet and resumes from the previously saved balance.

## Features

- **Persistent Wallet Storage:** Saves and loads wallet information and allowance balances using `wallet_data.txt`.
- **First-Time Onboarding:** Guides new users through wallet creation, including gender selection, wallet naming, initial allowance, and personal information.
- **Returning User Experience:** Automatically detects existing wallet data and welcomes the user with their current balance.
- **Interactive Command Loop:** Supports spending, adding funds, reviewing balances, and exiting.
- **Numeric Input Validation:** Uses `strtod()` to reject invalid, non-numeric, zero, and negative amounts.
- **Overspending Protection:** Prevents transactions that exceed the available balance.
- **Variadic Prompt Helper:** Implements a reusable `command()` function using `va_list`, `vprintf()`, `fflush()`, and `fgets()` for formatted prompts and consistent input handling.
- **Terminal Styling:** Uses ANSI escape sequences to display color-coded prompts and messages.

## Commands & Usage

Once the wallet has been initialized, users can interact with it through the following commands:

| Command | Description |
|---|---|
| `spend` | Enter a spending amount, validate it against the remaining balance, and deduct it from the wallet. |
| `add` | Add funds to the current allowance and update the saved balance. |
| `review` | Display the remaining allowance and proceed to a final action. |
| `exit` | Save the current balance and terminate the application. |

### Example Workflow

1. Launch the application.
2. Create a wallet if no existing wallet data is found.
3. Enter a command (`spend`, `add`, `review`, or `exit`).
4. Enter the requested amount when prompted.
5. The application validates the transaction and updates the wallet balance.
6. Changes are automatically persisted to `wallet_data.txt`.

## Data Structure & Persistence

### WalletData Structure

The application uses a `WalletData` struct to organize and manage wallet information.

```c
typedef struct {
    char gender[3];
    char specified[10];
    char walletName[100];
    char username[100];
    double allowance;
} WalletData;
```

### File Format

Wallet information is stored in `wallet_data.txt` using five newline-separated fields:

1. `gender` — User's gender selection.
2. `specified` — Corresponding title prefix (`Mr.` or `Mrs.`).
3. `walletName` — User-defined wallet name.
4. `username` — User's full name.
5. `allowance` — Current wallet balance.

The `saveWalletData()` function writes the data to the file, while `loadWalletData()` reads it back and verifies that all five fields were successfully parsed.

## Key Functions

| Function | Responsibility |
|---|---|
| `main()` | Coordinates wallet initialization, data loading, and the main interactive command loop. |
| `saveWalletData()` | Saves wallet metadata and balance to the local file. |
| `loadWalletData()` | Loads existing wallet information and validates the parsed data. |
| `saveAllowance()` | Updates the persisted allowance balance. |
| `command()` | Handles formatted prompts and reads sanitized input using variadic arguments. |
| `getDoubleFromInput()` | Parses and validates positive numeric input using `strtod()`. |
| `spend()` | Processes spending transactions and prevents overspending. |
| `add()` | Increases the available allowance and saves the updated balance. |
| `getGenderandConfirmWalletName()` | Handles gender selection and wallet name confirmation during onboarding. |
| `confirmWalletName()` | Confirms the user's chosen wallet name. |
| `getWalletAmount()` | Collects and validates the initial wallet allowance. |
| `finalPrompts()` | Handles the final spending, adding, or exiting action after reviewing the balance. |

## Building & Running

### Prerequisites

- GCC or Clang
- A POSIX-compatible environment (due to the use of `<unistd.h>` and `sleep()`).

### Compilation

Compile the project using GCC:

```bash
gcc -Wall -Wextra -o wallet wallet.c
```

### Execution

```bash
./wallet
```

## Technologies & Concepts Practiced

- **Language:** C
- **Input Handling:** `fgets()`, `strtod()`
- **File I/O:** `fopen()`, `fprintf()`, `fscanf()`, and file operations
- **Variadic Functions:** `va_list`, `va_start()`, and `va_end()`
- **Data Structures:** `struct`
- **Memory & String Handling:** Character arrays and string manipulation
- **Terminal Interaction:** ANSI escape sequences and standard I/O
- **Problem Solving:** Input validation, transaction logic, and error handling

## Project Preview

![CLI Wallet Tracker Preview](https://github.com/user-attachments/assets/77d6d88e-8931-429d-a300-54480ba81074)

---

**Built with C.**

