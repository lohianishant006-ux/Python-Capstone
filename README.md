# Personal Expense Management System

A Python-based Personal Expense Management System that helps users record, manage, track, and analyse their daily expenses. It includes monthly budget monitoring, expense reports, and graphical visualisations.

## Project Overview

The Personal Expense Management System is a menu-driven Python application designed to help users understand their spending habits and manage their monthly budgets.

It uses CSV and JSON files for data storage, Pandas for data analysis, and Matplotlib for generating charts.

## Features

- **Add Expense:** Record a new expense.
- **View Expenses:** Display all recorded expenses with the total.
- **Update Expense:** Modify existing expense details.
- **Delete Expense:** Remove an expense after confirmation.
- **Search Expense:** Search expenses by title, category, date, payment method, or notes.
- **Monthly Budget:** Set and monitor a monthly budget.
- **Expense Report:** Generate detailed spending reports.
- **Data Analysis:** Calculate total, average, highest expense, and category-wise spending.
- **Charts:** Generate four graphical reports using Matplotlib.
- **Data Storage:** Save expense records in CSV and budget details in JSON.
- **Input Validation:** Handle invalid inputs and prevent incorrect records.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| Pandas | Data analysis |
| Matplotlib | Data visualisation |
| CSV | Expense data storage |
| JSON | Budget data storage |

## Project Structure

```text
Personal-Expense-Management-System/
│
├── expense_system.py
├── data/
│   ├── expenses.csv
│   └── budget.json
│
├── charts/
│   ├── category_chart.png
│   ├── monthly_chart.png
│   ├── payment_chart.png
│   └── daily_chart.png
│
├── tests/
│   └── test_expense.py
│
├── docs/
│   └── output_trace.txt
│
└── README.md
```

## Installation and Setup

### 1. Install Python

Download and install Python 3 from:

https://www.python.org/downloads/

### 2. Install Required Libraries

Open the VS Code terminal and run:

```bash
pip install pandas matplotlib
```

### 3. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 4. Open the Project Folder

```bash
cd Personal-Expense-Management-System
```

### 5. Run the Application

```bash
python expense_system.py
```

## Application Menu

The application provides the following options:

1. Add New Expense
2. View All Expenses
3. Update Expense
4. Delete Expense
5. Search Expense
6. Set Monthly Budget
7. View Expense Report
8. Generate Charts
9. Exit

## Data Analysis and Visualisation

The system generates four charts:

1. Spending Share by Category
2. Monthly Spending vs Budget
3. Spending by Payment Method
4. Daily and Cumulative Spending

Pandas calculates spending statistics and generates useful insights into spending patterns.

## Sample Results

The project report includes sample data of 20 expenses.

| Metric | Result |
|---|---:|
| Total Spending | ₹30,496.00 |
| Average Expense | ₹1,524.80 |
| Average Per Day | ₹469.17 |
| Highest Expense | ₹4,500.00 |
| Top Spending Category | Food |
| Most Used Payment Method | UPI |
| December Budget | ₹15,000 |

## Budget Monitoring

The application monitors monthly expenses according to the following rules:

- Below 80%: On Track
- 80% to 100%: Warning
- Above 100%: Over Budget

## Testing

The project includes 30 automated unit tests covering:

- Valid and invalid dates
- Amount validation
- Payment method validation
- Expense title validation
- CSV file handling
- Budget validation
- Add, update, delete, and search operations
- Boundary conditions
- Exception handling

**Testing Result:** All 30 automated tests passed.

Run the tests using:

```bash
python -m unittest discover -s tests
```

## Future Improvements

- Add category-wise budgets.
- Add recurring expense tracking.
- Include income tracking.
- Develop a graphical user interface using Tkinter.
- Create a web-based interface using Streamlit.
- Add PDF report generation.

## Conclusion

The Personal Expense Management System provides an efficient way to manage personal expenses and monitor monthly budgets. It demonstrates practical applications of Python programming, file handling, data analysis, exception handling, and data visualisation.

The project helps users understand their spending habits through detailed reports and graphical charts.

---

**Project:** Personal Expense Management System  
**Course:** BCA (AI & DS)  
**Language:** Python 3  
**Status:** Completed
