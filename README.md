# Flask Todo App

A simple Flask todo application with login, task creation, status cycling, and task clearing.

## Features

- Session-based login
- Add tasks
- Cycle task status between Pending, Working, and Done
- Clear all tasks
- SQLite database

## Requirements

- Python 3.9 or newer
- Flask
- Flask-SQLAlchemy

## Setup

1. Create and activate a virtual environment:

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. Install the dependencies:

   ```powershell
   pip install Flask Flask-SQLAlchemy
   ```

3. Start the application:

   ```powershell
   python run.py
   ```

4. Open `http://127.0.0.1:5000` in a browser.

## Login

Use the following demo credentials:

- Username: `admin`
- Password: `1234`

## Database

The app automatically creates a SQLite database in the Flask instance folder when it starts.
