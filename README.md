# Gym Tracker

*[Română](README.ro.md)*

Desktop application for tracking gym workouts, built with Python, Kivy, and SQLite.

## Features

- User account authentication (registration and login)
- Log exercises with weight and repetitions
- Workout history grouped by month, week, and day
- Edit and delete logged exercises
- Per-exercise progress chart (last 30 entries)
- Local persistence in SQLite

## Tech Stack

- GUI: Kivy
- Database: SQLite
- Language: Python 3.12+

## Project Structure

```
gym_tracker/
  main.py               # Entry point + ScreenManager
  database/
    db_manager.py       # SQLite CRUD operations
  screens/
    login_screen.py
    register_screen.py
    add_screen.py
    history_screen.py
    progress_screen.py
```

## Running

```bash
pip install -r requirements.txt
python main.py
```

## Database Schema

- **users** — `id`, `username`, `password`
- **exercises** — `id`, `user_id`, `workout_name`, `name`, `weight`, `reps`, `date`

## Screenshots

![Overview](screenshots/overview.png)

From left to right: login, log workout, exercise list, progress chart.
