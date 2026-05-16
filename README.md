# Sky Hub Project

Sky Hub is a Flask-based social posting app that allows registered users to create posts, upload images or videos, comment, and like content.

## Features

- User registration and login
- Create, view, and edit posts
- Upload images or videos with posts
- Comment on posts
- Like/unlike posts
- Simple SQLite database setup

## Project Structure

- `app.py` — main Flask application and routes
- `models.py` — SQLAlchemy models for users, posts, comments, and likes
- `config.py` — development and production configuration
- `forms.py` — WTForms definitions for registration, login, posts, comments, and more
- `templates/` — HTML templates for pages
- `static/uploads/` — uploaded image and video files

## Setup

1. Create and activate a Python virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\activate
```

2. Install dependencies:

```powershell
pip install flask flask-login flask-wtf flask-sqlalchemy werkzeug
```

3. Run the app:

```powershell
python app.py
```

4. Open the app in your browser:

```
http://127.0.0.1:5000
```

## Notes

- The app uses SQLite by default: `aviation.db`
- Uploaded files are stored in `static/uploads/`
- Add environment variables for production configuration if needed

## GitHub Repository Description

A Flask social posting app with user registration, media uploads, comments, and likes.
