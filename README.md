# Bank Account API

API for managing bank accounts and transactions using FastAPI, SQLAlchemy, and Alembic.

## Overview

This project is a microservice for recording current account transactions. It provides endpoints for:

- JWT authentication
- Creating and listing accounts
- Recording deposits and withdrawals
- Querying account transactions

## Technologies

- Python 3.11
- FastAPI
- Uvicorn
- SQLAlchemy
- Databases
- Alembic
- PyJWT
- Pydantic Settings

## Installation

1. Clone the repository:

   ```bash
   git clone <repo-url>
   cd bank-account
   ```

2. Install dependencies with Poetry or pip:

   ```bash
   poetry install
   ```

   or

   ```bash
   pip install -r requirements.txt
   ```

## Configuration

Create a `.env` file at the project root with the environment variables:

```env
DATABASE_URL=sqlite+aiosqlite:///./bank.db
ENVIRONMENT=development
```

The `ENVIRONMENT` value can be `production` or another value to enable `check_same_thread=False` for SQLite.

## Migrations

This project uses Alembic for database migrations.

```bash
alembic upgrade head
```

## Run

Start the API with Uvicorn:

```bash
uvicorn src.main:app --reload
```

The interactive documentation will be available at `http://127.0.0.1:8000/docs`.

## Endpoints

### Authentication

- `POST /auth/login`
  - Request body: `{ "user_id": <int> }`
  - Returns a JWT token in the `access_token` field

### Accounts

- `POST /accounts`
  - Creates a new account
  - Requires Bearer authentication
  - Request body:
    ```json
    {
      "user_id": 1,
      "balance": 100.00
    }
    ```

- `GET /accounts?limit=<int>&skip=<int>`
  - Lists accounts
  - Requires Bearer authentication

- `GET /accounts/{id}/transactions?limit=<int>&skip=<int>`
  - Lists transactions for a specific account
  - Requires Bearer authentication

### Transactions

- `POST /transactions`
  - Records a deposit or withdrawal
  - Requires Bearer authentication
  - Request body:
    ```json
    {
      "account_id": 1,
      "type": "deposit",
      "amount": 50.00
    }
    ```

  - `type` can be `deposit` or `withdrawal`

## Authentication

Use the token returned by `/auth/login` in the `Authorization` header:

```http
Authorization: Bearer <access_token>
```

## Notes

- The `accounts` and `transactions` endpoints require JWT authentication.
- Account not found errors return `404`.
- Business logic errors return `409`.
