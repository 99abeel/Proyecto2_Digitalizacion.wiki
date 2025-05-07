# Personal Budget Calculator - Complete Documentation

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Developer Documentation](#2-developer-documentation)
3. [User Guide](#3-user-guide)
4. [Contribution Guidelines](#4-contribution-guidelines)
5. [Devlog & Roadmap](#5-devlog--roadmap)
6. [Technical Reference](#6-technical-reference)
7. [License](#7-license)

---

## 1. Project Overview

### 1.1 Description
Python desktop application for personal finance management with:
- 💰 Income/expense tracking
- 📊 Real-time balance calculation
- 💾 SQLite database storage
- 🖥️ Tkinter graphical interface

### 1.2 Features
| Feature                | Status      | Version |
|------------------------|-------------|---------|
| Transaction Recording  | ✅ Stable    | v1.0    |
| Balance Calculation    | ✅ Stable    | v1.0    |
| Transaction History    | 🚧 Testing   | v1.1    |
| Budget Forecasting     | ⏳ Planned   | v2.0    |

---

## 2. Developer Documentation

### 2.2 Database Schema
``` sql
 CREATE TABLE transactions (
    id INTEGER PRIMARY KEY,
    type TEXT CHECK(type IN ('Income', 'Expense')),
    category TEXT NOT NULL,
    description TEXT,
    amount REAL NOT NULL,
    date TEXT DEFAULT CURRENT_DATE
);
```

### 2.3 Core Modules
main.py - Application entry point

database.py - All DB operations

gui/

main_window.py - Primary interface

dialogs.py - Input forms

tests/ - Unit tests

## 3. User Guide
### 3.1 Installation
``` python
# Windows
python -m pip install -r requirements.txt
python main.py
```

### 3.2 Basic Usage
Add Transaction:
- Select type (Income/Expense)
- Enter category and amount
- Click "Add"

View Balance:
- Current balance shows at bottom
- Updates automatically

## 4. Contribution Guidelines
### 4.1 How to Contribute
Fork the repository

Create feature branch:
```
git checkout -b feat/new-feature
```

Commit changes:
```
git commit -m "feat: add export functionality"
```
Push and open PR

### 4.2 Code Style
``` python 
# Good
def calculate_balance(transactions):
    """Calculate current balance from transactions"""
    return sum(t.amount for t in transactions)

# Bad
def calcBal(x): ...
```
## 5. Devlog & Roadmap
### 5.1 Latest Updates
2024-06-15 - v1.1 Beta Released
- Added transaction filtering
- Improved error handling
- Reduced memory usage by 15%


