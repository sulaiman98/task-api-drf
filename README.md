# Task API DRF

A minimal Django REST Framework API for creating and listing tasks.

## Tech Stack

- Python
- Django
- Django REST Framework
- SQLite

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
```

## Run

```bash
python manage.py runserver
```

The API will be available at:

```text
http://127.0.0.1:8000/api/tasks/
```
