# API Test and Data Validation Framework

Tests a users and orders REST API and uses SQL to confirm the database holds the correct data.

**Stack:** Python, FastAPI, pytest, requests, SQLAlchemy, SQLite or PostgreSQL, Allure, GitHub Actions

## Run it

Needs Python 3.10 or newer.

    python -m venv venv
    venv\Scripts\activate          # Windows
    source venv/bin/activate       # macOS or Linux
    pip install -r requirements.txt
    pytest

The tests start the API themselves and use a temporary SQLite database.

## Use PostgreSQL

Create an empty **test** database, then set `DATABASE_URL` before running `pytest`.
Never point it at real data, because the tests create and delete rows.

    # Windows PowerShell
    $env:DATABASE_URL="postgresql+psycopg://USER:PASSWORD@localhost:5432/apitest"
    # macOS or Linux
    export DATABASE_URL="postgresql+psycopg://USER:PASSWORD@localhost:5432/apitest"

## Try the API by hand

    uvicorn app.main:app --reload

Open http://127.0.0.1:8000/docs

## Report

Install the free Allure command line tool (it needs Java), then:

    pytest
    allure serve allure-results

## What is tested

| Area | Checks |
|---|---|
| Users | create, read, delete, duplicate email, invalid input, length limit |
| Orders | create, invalid amounts, unknown user, status rules |
| Data quality | duplicate emails, orphan orders, bad amounts, bad statuses |

## Structure

    app/          the API under test
    tests/        pytest tests and shared fixtures
    sql/checks/   data quality queries (each returns only bad rows)
    .github/      runs the tests on every push, using PostgreSQL

To add a data check, save a `.sql` file in `sql/checks/` that returns bad rows,
and add a matching bad row in `test_check_detects_bad_data`.

To test your own API, set `BASE_URL` and `DATABASE_URL`, then replace the tests and queries.
