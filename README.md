# Personal Finance and Investment System

**A Python-based, menu-driven application for stock analysis, portfolio management, and daily expense tracking.**

Developed as part of Computational Thinking and Python Programming (CSAE100), Bennett University, Academic Year 2026–27.

## 1. Project Overview

The Personal Finance and Investment System integrates three major financial functionalities into one Python console application:

- Equity and fundamental stock analysis
- Multi-platform stock portfolio and trading management
- Daily expense tracking and budget analytics

The application aims to reduce the need to switch between separate financial platforms by bringing investment research, portfolio tracking, and personal budgeting into a unified system.

This is an educational and personal record-keeping application, not financial or investment advice.

## 2. Problem Statement

Students and beginner investors often use separate applications for stock research, portfolio management, and expense tracking.

Managing these activities across disconnected platforms can make it difficult to evaluate financial performance, monitor investments, calculate trading gains, and maintain monthly budgets.

This project addresses the problem through an integrated Python-based solution.

## 3. System Modules

### Module 1: Stock Analyzer

Provides stock research and analytical capabilities, including:

- Company overview and market information
- Financial ratios such as P/E, PEG and Price-to-Book
- Profitability and financial statement analysis
- 50-day and 200-day moving averages
- Historical stock price visualization
- Risk and return analysis, including volatility, beta, Sharpe ratio and maximum drawdown

### Module 2: Portfolio Tracker

Manages stock holdings and transactions across multiple brokerage platforms.

Features include:

- Recording stock purchases and sales
- Tracking brokerage platforms and transaction fees
- Calculating portfolio valuation
- Monitoring realized and unrealized profit/loss
- Ranking portfolio performers
- Sector allocation analysis
- Transaction history

### Module 3: Expense Manager

Provides personal expense and budget management.

Features include:

- Adding, viewing, editing and deleting expenses
- Searching expense records
- Monthly expense summaries
- Category-wise spending analytics
- Monthly budget threshold alerts (80% and 100%)
- Savings rate calculation
- Recurring expense management

## 4. Seven Computational Thinking Activities

The project demonstrates the seven prescribed computational thinking activities:

| Activity | Application in the Project |
|---|---|
| 1. Algorithm Design | Expense logging, validation, monthly threshold verification and investment calculations |
| 2. Flowcharts | Main menu control, input validation and recurring expense workflows |
| 3. Problem Decomposition | Division into StockAnalyzer, PortfolioTracker and Expense modules |
| 4. Card Sorting | Organizing financial operations into logical modules and Bubble Sort implementation |
| 5. Decision Trees | Budget threshold alerts, savings classification and stock risk evaluation |
| 6. Object Modelling (CRC) | Modelling StockAnalyzer, PortfolioTracker and Expense classes |
| 7. Data Interpretation | Category spending analysis, savings rates, stock charts and portfolio performance |

## 5. Technologies Used

- **Language:** Python
- **Libraries:** yfinance, pandas, Matplotlib
- **Programming concepts:** Functions, classes, objects, lists, dictionaries, loops, conditional statements, exception handling and date/time operations.
- **Development and version control:** Git and GitHub

## 6. Project Structure

```text
Personal-Finance-Investment-System/
│
├── finance.py
├── expense.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── docs/
    ├── README.md
    ├── Project_Report.pdf
    └── Project_Presentation.pptx
```

## 7. Installation and Execution

### Prerequisites

- Python 3.x
- Internet connection for stock market data retrieval

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
python finance.py
```

Ensure that both `finance.py` and `expense.py` are located in the same directory.

## 8. Current Limitations and Future Scope

Current limitations:
- Financial records are maintained in session memory rather than persistent storage.
- Stock analysis depends on online data retrieval through yfinance.

Potential future improvements:
- Persistent storage using JSON, CSV or a database.
- Graphical user interface.
- Enhanced portfolio visualization.
- Additional financial analytics.

## 9. Project Documentation

The academic report and presentation are available in the [`docs/`](docs/) directory.

- [Project Report](docs/Project_Report.pdf)
- [Project Presentation](docs/Project_Presentation.pptx)

## 10. Team Information

**Course:** Computational Thinking and Python Programming  
**Course Code:** CSAE100 / 2026CSAE100  
**Institution:** Bennett University  
**Academic Year:** 2026–27

### Contributors

- Kumar Udayaditya Prakash
- Utkarsh Vijay
- Parth Mishra
- Aniket Singh
- Md Hossen Shahin Rana

---

*Developed as an academic team project to apply computational thinking and Python programming to practical financial management problems.*
