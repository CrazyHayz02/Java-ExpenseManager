# Java Expense Manager

A clean, modular, command-line expense tracking application built using **Java**. This project demonstrates solid Object-Oriented Programming (OOP) design, strong input validation, robust custom exception handling, and persistent data storage using Java File I/O.

## 🚀 Features

- **Add New Expenses:** Easily record transactions with an amount, category, description, and date.
- **Data Persistence:** Expenses are automatically saved to and loaded from a flat text file (`expenses.txt`), ensuring your financial data isn't lost when the application closes.
- **Robust Input Validation:** Prevents application crashes by ensuring amounts are positive, fields are properly filled, and dates follow the required structure.
- **Custom Exception Handling:** Utilises specific custom exceptions (e.g., `InsufficientFundsException`, `InvalidTransactionException`) to handle edge cases cleanly without disrupting user experience.
- **Financial Breakdown:** Generate summaries and view your overall spending history.


## 🛠 Tech Stack

* **Language:** Java 8 or higher
* **Data Storage:** Flat-file storage (Java File Streams / `BufferedReader` & `BufferedWriter`)
* **Architecture:** Layered Multi-Package Architecture
* **Version Control:** Git & GitHub

## ⚙️ Setup and Installation

### Prerequisites

Make sure you have the **Java Development Kit (JDK 8 or higher)** installed on your machine. You can verify this by running:

```bash
java -version

```

### Installation Steps

1. **Clone the repository:**
```bash
git clone [https://github.com/CrazyHayz02/Java-ExpenseManager.git](https://github.com/CrazyHayz02/Java-ExpenseManager.git)

```


2. **Navigate into the project directory:**
```bash
cd Java-ExpenseManager

```


3. **Compile the source files:**
```bash
javac -d bin src/**/*.java

```


4. **Run the application:**
```bash
java -cp bin main.Main

```


*(Note: Adjust `main.Main` to match the exact package path of your entry point class if it differs).*

## 💾 File Storage Format

The application saves records using a structured delimiter format inside `expenses.txt`, making it easily readable and straightforward for file parsing:

```text
50.00|Food|Weekly grocery run|2026-06-15
15.50|Transport|Bus fare to Southport|2026-06-16
120.00|Utilities|Electric bill|2026-06-17

```

## 🔮 Future Enhancements

- Add Custom Exceptions
- Generate category-wise summaries
- Add monthly and yearly budget threshold alerts.
- Implement sorting filters by date and cost hierarchy.
- Export transaction reports to `.csv` or `.json` formats.
- Migrate from flat-file storage to a relational database (SQLite/MySQL).
