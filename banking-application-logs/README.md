# Banking Application Logs

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![logging](https://img.shields.io/badge/logging-standard_library-3776AB?logo=python&logoColor=white)

A menu-driven console banking exercise that demonstrates Python's `logging` module. Each action is logged at the appropriate level (DEBUG, INFO, WARNING, ERROR, CRITICAL) to both the console and a log file, which can then be viewed from inside the app.

## Features

- Check balance, deposit, and withdraw from a single account that starts at Rs.10000.
- Rejects zero or negative amounts and withdrawals larger than the balance, and logs a warning for each.
- Simulated database failure, logged with a full traceback using `logger.exception`.
- Simulated server failure, logged at CRITICAL level.
- Logs written to both the console and `app.log`, with a menu option to print the log file.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Python 3 |
| Logging | Python standard library `logging` (no third-party packages) |

## Project structure

```text
banking-application-logs/
├── main.py    # Menu loop, banking actions and logging configuration
└── app.log    # Log file from previous runs (appended to on each run)
```

## Getting started

### Prerequisites

- Python 3. The project uses only the standard library, so there is nothing to install.

### Run

```bash
cd banking-application-logs
python3 main.py
```

Choose an option from the menu:

```text
========== BANKING APPLICATION ==========
1. Check Balance
2. Deposit Amount
3. Withdraw Amount
4. Simulate Database Failure
5. Simulate Server Failure
6. View All Logs
7. Exit
=========================================
```

`app.log` is created in the current working directory, so run the app from inside `banking-application-logs` to append to the existing file.

## How it works

`logging.basicConfig` sets the level to DEBUG and attaches two handlers: a `FileHandler` that appends to `app.log`, and a `StreamHandler` that prints to the console. Both use this format:

```text
%(asctime)s - %(levelname)s - %(message)s     (date format: %Y-%m-%d %H:%M:%S)
```

What each action logs:

| Action | Level | Message |
| --- | --- | --- |
| App start or exit | INFO | `Banking application started` / `Banking application stopped` |
| Menu choice | DEBUG | `Customer selected option: <n>` |
| Check balance | DEBUG, INFO | `Checking account balance`, `Balance checked successfully` |
| Deposit or withdraw | DEBUG, INFO | `Deposit requested: Rs.<amount>`, `Deposit successful: Rs.<amount>` (and the matching withdrawal messages) |
| Invalid amount, insufficient balance, or unknown option | WARNING | `Invalid deposit amount`, `Invalid withdrawal amount`, `Insufficient balance`, `Invalid menu option` |
| Non-numeric input | ERROR | `Invalid input. Please enter a number` |
| Database failure | ERROR with traceback | `Database operation failed` |
| Server failure | CRITICAL | `Banking server is unavailable` |

Sample log output:

```text
2026-11-26 06:01:07 - INFO - Banking application started
2026-11-26 06:01:21 - DEBUG - Customer selected option: 2
2026-11-26 06:01:25 - DEBUG - Deposit requested: Rs.100.0
2026-11-26 06:01:25 - INFO - Deposit successful: Rs.100.0
2026-11-26 06:01:40 - DEBUG - Customer selected option: 3
2026-11-26 06:01:44 - DEBUG - Withdrawal requested: Rs.50000.0
2026-11-26 06:01:44 - WARNING - Insufficient balance
2026-11-26 06:01:50 - DEBUG - Customer selected option: 4
2026-11-26 06:01:50 - ERROR - Database operation failed
Traceback (most recent call last):
  File "/path/to/banking-application-logs/main.py", line 77, in database_failure
    raise ConnectionError("MySQL connection failed")
ConnectionError: MySQL connection failed
2026-11-26 06:01:55 - DEBUG - Customer selected option: 5
2026-11-26 06:01:55 - CRITICAL - Banking server is unavailable
2026-11-26 06:02:01 - DEBUG - Customer selected option: 7
2026-11-26 06:02:01 - INFO - Banking application stopped
```

## Notes and limitations

- The balance is held in memory and resets to Rs.10000 on every run.
- Because the log level is DEBUG and the console handler is active, every log line, including DEBUG messages, is also printed to the terminal alongside the menu.
- Invalid amounts and insufficient balance are reported only through the WARNING log line; no separate message is printed to the user.
- After the first deposit or withdrawal, the balance is shown as a decimal number (for example `Rs.10100.0`), because amounts are read as floats.
- The database and server failures are simulated; there is no real database.
- Pressing Ctrl+C or Ctrl+D at a prompt exits with a traceback, because only `ValueError` is handled.
