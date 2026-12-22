<div align="center">

# PantryLedger

### Pantry Inventory & Shopping List Manager

**PantryLedger** is a lightweight pantry inventory web application built with Python, Flask, and SQLite. It helps users record pantry items, quantities, categories, expiry dates, and low-stock thresholds, then provides low-stock suggestions and a separate manual shopping list.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-black?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## Features

- Add pantry items with a name, category, quantity, unit, optional expiry date, and low-stock threshold.
- View inventory ordered to show low-stock items first, followed by expiry date and item name.
- Record consumption by reducing an item's quantity; requests cannot consume more than the available stock.
- Generate low-stock restock suggestions from the configured threshold.
- Add items to a manual shopping list and toggle their bought status.
- Delete pantry items that are no longer needed.

## How It Works

1. Add pantry items and enter their quantities, units, and optional expiry dates.
2. Set a low-stock threshold for each item.
3. Record usage with the **Use 1** action to reduce the available quantity.
4. Review automatically generated low-stock suggestions.
5. Add other needed products to the manual shopping list and mark them as bought.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend application logic |
| Flask | Web framework and HTTP routes |
| SQLite | Local relational database |
| HTML | Page structure |
| CSS | Application styling |
| JavaScript | Browser-side interactions and API requests |
| pytest | Automated tests |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip

### 1. Clone the repository

```bash
git clone https://github.com/aryansrivastava707-cpu/Pantry-Ledger.git
cd Pantry-Ledger
```

### 2. Create a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

The application initializes its SQLite database automatically. The database filename can be changed with the `DATABASE` environment variable.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Render the pantry inventory application. |
| `GET` | `/api/items` | List pantry items. |
| `POST` | `/api/items` | Create an item with name, category, quantity, unit, expiry date, and low-stock threshold. |
| `PATCH` | `/api/items/<item_id>/consume` | Reduce stock by the supplied positive quantity. |
| `DELETE` | `/api/items/<item_id>` | Delete a pantry item. |
| `GET` | `/api/shopping` | Return low-stock suggestions and manual shopping-list entries. |
| `POST` | `/api/shopping` | Add an item to the manual shopping list. |
| `PATCH` | `/api/shopping/<item_id>` | Toggle the manual shopping item's bought status. |

## Run Tests

```bash
pytest -q
```

## Project Structure

```text
PantryLedger/
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── static/
│   └── style.css
├── templates/
│   └── index.html
└── tests/
    └── test_app.py
```

## Current Scope & Limitations

The current implementation supports creating and deleting pantry items, recording consumption, low-stock suggestions, and a manual shopping list. Although expiry dates are stored and displayed, automated expiry alerts are not implemented. Editing pantry items, purchase/consumption history, accounts, and cloud synchronization are also outside the current implementation.

## Author

**Aryan Srivastava**

- GitHub: [@aryansrivastava707-cpu](https://github.com/aryansrivastava707-cpu)
- Portfolio: [aryansrivastava-portfolio-dev.netlify.app](https://aryansrivastava-portfolio-dev.netlify.app)
- LinkedIn: [Aryan Srivastava](https://www.linkedin.com/in/aryan-srivastava-4a2467442)

---

