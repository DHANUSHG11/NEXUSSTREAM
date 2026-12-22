# NEXUSTREAM — Local Run & Deployment

NEXUSTREAM is a Flask video-sharing app with registration/login, video upload and playback, profile editing, recovery-code password reset, Your Videos, video deletion, category filters, and homepage search.

## Run locally on Windows

1. Install Python 3.10 or newer.
2. Extract this ZIP to a folder you can write to.
3. Open PowerShell in the extracted `corrected` folder.
4. Create a virtual environment and install dependencies:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Start the app:

   ```powershell
   python app.py
   ```

6. Open http://127.0.0.1:5000 in your browser. Keep the terminal open while using the site.

A `run_local.bat` helper is also included. The included `instance/nexus.db` is the existing local SQLite database; make a copy before changing database files. Uploaded media is stored under `storage/` by default.

## Search

Use the search field on the home page to search video titles, categories, descriptions, and uploader usernames. Search can be combined with a category filter. The query is limited to 100 characters and results are ordered newest first.

## Deploy to Render or another WSGI host

- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app` (also configured in `Procfile`)
- Set `SECRET_KEY` to a long, random secret in the host's environment settings.
- Configure `DATABASE_URL` to a persistent PostgreSQL database for production. The app uses the included SQLite database only when `DATABASE_URL` is not set. For Render PostgreSQL URLs that start with `postgres://`, change the prefix to `postgresql://` if your provider still supplies the older prefix.
- Set `MEDIA_ROOT` to a persistent mounted disk path if uploaded videos and profile photos must survive redeploys/restarts. For example, use `/var/data` when a persistent disk is mounted there.
- This ZIP does not deploy itself and does not change your GitHub repository or live Render service. Configure the host environment and persistent storage before using it for real users.

## Notes

- Never publish your production `SECRET_KEY` or database credentials.
- SQLite and files on an ephemeral deployment filesystem can be lost when the service restarts or redeploys. Use persistent PostgreSQL and media storage for production.
- The included database and sample media are retained from the provided project archive.
