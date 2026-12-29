# Task Tracker -- Flask CRUD Project

A simple web application built using **Python, Flask, and SQLite** that
allows users to register, log in, and manage their personal tasks.

## How to Run

``` powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Features

-   User registration and login.
-   Add, view, edit, and delete tasks.
-   Mark tasks as completed.
-   User-specific task management.
-   Secure password hashing and CSRF protection.
-   SQLite database storage.

## Project Structure

-   `app.py` -- Flask application setup.
-   `auth.py` -- User authentication.
-   `tasks.py` -- Task CRUD operations.
-   `database.py` -- SQLite database management.
-   `templates/` -- HTML pages.
-   `static/` -- CSS styling.
-   `tests/` -- Automated tests.

## Testing

``` powershell
python -m unittest discover -s tests -v
```

**Technologies:** Python, Flask, SQLite, HTML, CSS, and Jinja2.
