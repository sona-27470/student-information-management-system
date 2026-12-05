# Student Information Management System (SIMS)

A desktop database coursework project built with Python, Tkinter, and MySQL. SIMS models school operations across academic years and semesters and provides separate views for administrators, teachers, and students.

## Features

- Manage classes, subjects, enrollment, and academic terms.
- Record attendance and grade components, compute GPAs, and export PDF report cards.
- Route announcements to the intended audience and track who has read them.

| File | Purpose |
| --- | --- |
| `app.py` | Tkinter interface and role-specific screens |
| `logic.py` | Database queries and academic workflows |
| `query.sql` | MySQL schema and example queries |
| `seed.py` | Generates fictional demo records and login accounts |

## Run locally

Use Python 3 with Tkinter and a local MySQL 8 server. Run the SQL script through the MySQL client or Workbench on a fresh local instance, using a MySQL account with permission to create the `sims` database and its tables.

```sh
python -m pip install -r requirements.txt
mysql -u YOUR_MYSQL_USER -p < query.sql
```

Set `SIMS_DB_USER` and `SIMS_DB_PASSWORD` in your terminal environment for the local MySQL account. The host defaults to `localhost` and can be set with `SIMS_DB_HOST`. Set `SIMS_ADMIN_PASSWORD` to a demo password of your choice before seeding.

```sh
python seed.py
python app.py
```

Sign in as `admin` with the demo password you chose. The coursework interface stores and displays demo login passwords for classroom testing. Use fictional records and local-only credentials.
