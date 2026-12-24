# NexusStream

A full-stack video streaming web app built with Flask and PostgreSQL (Neon). Users can register, upload videos, browse by category, search, and manage their own uploads.

## Features
- User authentication with Flask-Login (register, login, logout)
- One-time-use recovery codes for password resets
- Profile updates (username, password, profile photo upload)
- Video upload (`mp4`, `webm`, `mov`, `m4v`) and deletion by uploader
- Category filtering and search across title, category, description, and uploader username

## Tech Stack
- **Backend:** Python, Flask, SQLAlchemy, Flask-Login
- **Database:** PostgreSQL (Neon) with SQLite fallback for local testing
- **Frontend:** HTML, CSS, JavaScript

## Run Locally
1. Go to the app folder and install dependencies:
   ```bash
   cd corrected
   pip install -r requirements.txt
   ```

2. Create a `.env` file inside `corrected/` with your database connection string:
```env
DATABASE_URL=your_neon_postgres_url
SECRET_KEY=your_secret_key
```

3. Start the server:
```bash
python app.py
```

4. Open `http://127.0.0.1:5000` in your browser.
