# The Lucid Journal

A small personal publishing website built with Python, Flask, SQLite, HTML and CSS.

## Features
- Public homepage and blog reading pages. Readers do not need accounts.
- Private administrator login.
- Dashboard showing total blogs, published blogs, drafts and uploaded files.
- Create, edit, publish, save drafts and delete blogs.
- Upload PDF, DOC, DOCX and TXT files.
- Optional cover images for blog posts.
- Beige, mustard and soft-yellow minimal editorial theme.

## Run locally
1. Install Python 3.10 or newer.
2. Open a terminal in this folder.
3. Create and activate a virtual environment:
   - Windows: `py -m venv .venv` then `.venv\\Scripts\\activate`
   - macOS/Linux: `python3 -m venv .venv` then `source .venv/bin/activate`
4. Install packages: `pip install -r requirements.txt`
5. Start the website: `python app.py`
6. Open `http://127.0.0.1:5000`

## Admin login (local first run)
- Username: `admin`
- Password: `change-me-now`

Change these credentials before deploying the website. Set environment variables `ADMIN_USERNAME`, `ADMIN_PASSWORD` and `SECRET_KEY` before the first run on the deployment environment. The initial admin record is created when the database is first initialized.

## Notes
- `database.db` is created automatically the first time the app runs.
- Blog content is stored in SQLite.
- Uploaded files and cover images are stored in `static/uploads` and `static/covers`.
- Supported document uploads: PDF, DOC, DOCX and TXT.
- Supported cover images: PNG, JPG, JPEG, GIF and WEBP.
- Maximum upload size: 16 MB.
- This is a simple starter project. For public deployment, use a production WSGI server, HTTPS, a strong secret key and strong admin credentials. Do not run Flask's debug server in production.
