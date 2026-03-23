# Spendly - Expense Tracker

A Flask-based web application for tracking personal expenses.

## Features

- User authentication (register, login, logout)
- Add, edit, and delete expenses
- User profile management
- Dashboard for viewing expense summaries

## Tech Stack

- **Backend**: Flask (Python)
- **Database**: SQLite
- **Frontend**: HTML, CSS, JavaScript

## Project Structure

```
expense-tracker/
├── app.py              # Flask application with routes
├── database/
│   └── db.py           # Database utilities (get_db, init_db, seed_db)
├── static/
│   └── js/
│       └── main.js     # Client-side JavaScript
├── templates/          # HTML templates
├── requirements.txt    # Python dependencies
└── README.md
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/mmuzahidulislam/spendly.git
   cd expense-tracker
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On macos: source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python app.py
   ```

5. Open your browser and navigate to `http://localhost:5001`

## License

MIT