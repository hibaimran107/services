# Expense Management REST API

A secure, multi-user Expense Management REST API built with Python, Flask, and SQLite. The API allows users to create accounts, authenticate, add expenses, view their personal expense records, and delete expenses. It also supports retry-safe expense creation using idempotency keys to prevent duplicate transactions.

**Live API:** https://hibaimran107.pythonanywhere.com  
**GitHub Repository:** https://github.com/hibaimran107/services

## 1. Technologies Used

- Python 3.11+
- Flask 3.0+
- SQLite
- Gunicorn 22.0+
- Pytest 8.0+
- Docker

## 2. Features

- User registration and login.
- Secure password hashing using Werkzeug.
- Bearer token authentication.
- User-specific expense access.
- Create, retrieve, list, and delete expenses.
- Idempotency handling to prevent duplicate expense creation.
- Input validation and structured JSON error responses.
- SQLite database with Write-Ahead Logging (WAL).
- Automated API testing.

## 3. Data Model

The application uses SQLite and contains four main database tables.

### Users

Stores registered user accounts.

| Field | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| email | TEXT | Unique user email |
| password_hash | TEXT | Hashed password |
| created_at | TEXT | Account creation timestamp |

### Tokens

Stores hashed authentication tokens.

| Field | Type | Description |
|---|---|---|
| token_hash | TEXT | SHA-256 hash of the token (Primary Key) |
| user_id | INTEGER | Foreign key referencing users |
| created_at | TEXT | Token creation timestamp |

The original authentication token is returned to the user but is never stored directly in the database.

### Expenses

Stores individual user expenses.

| Field | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| user_id | INTEGER | Foreign key referencing users |
| description | TEXT | Expense description |
| amount_cents | INTEGER | Expense amount in cents |
| paid_on | TEXT | Expense date |
| created_at | TEXT | Record creation timestamp |

### Idempotency Keys

Stores information about previously processed expense requests.

| Field | Type | Description |
|---|---|---|
| user_id | INTEGER | User who submitted the request |
| key | TEXT | Idempotency key |
| request_hash | TEXT | Hash of the request body |
| status | INTEGER | Original HTTP response status |
| response | TEXT | Original response body |
| created_at | TEXT | Request creation timestamp |

The combination of user_id and key acts as the primary key.

## 4. API Documentation

**Base URL (Local):** `http://127.0.0.1:5000`

**Base URL (Live):** `https://hibaimran107.pythonanywhere.com`

All request and response bodies use JSON unless otherwise specified.

### 4.1 Health Check

**GET `/health`**

Checks whether the API and database connection are working.

Authentication: Not required.

Successful response (200):

```json
{
  "status": "ok"
}
```

Possible status codes:
- 200: Service is running.
- 500: Internal server error.

### 4.2 Register User

**POST `/register`**

Creates a new user account and returns an authentication token.

Authentication: Not required.

Request body:

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Successful response (201):

```json
{
  "id": 1,
  "email": "user@example.com",
  "token": "YOUR_AUTH_TOKEN"
}
```

Possible status codes:
- 201: Account created successfully.
- 400: Empty or invalid JSON body.
- 409: Email address already registered.
- 422: Invalid email or password.
- 500: Internal server error.

### 4.3 Login User

**POST `/login`**

Authenticates an existing user and generates an authentication token.

Authentication: Not required.

Request body:

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Successful response (200):

```json
{
  "token": "YOUR_AUTH_TOKEN"
}
```

Possible status codes:
- 200: Login successful.
- 400: Empty or invalid JSON body.
- 401: Incorrect email or password.
- 422: Missing or invalid input fields.
- 500: Internal server error.

### 4.4 Create Expense

**POST `/expenses`**

Creates a new expense for the authenticated user.

Authentication: Required.

Headers:

```http
Authorization: Bearer YOUR_AUTH_TOKEN
Content-Type: application/json
Idempotency-Key: unique-request-key
```

Request body:

```json
{
  "description": "Lunch",
  "amount_cents": 1250,
  "paid_on": "2026-12-05"
}
```

The paid_on field is optional and defaults to the current date.

Amounts must be positive integers in cents. For example, 1250 represents 12.50.

Successful response (201):

```json
{
  "id": 1,
  "description": "Lunch",
  "amount_cents": 1250,
  "paid_on": "2026-12-05",
  "created_at": "2026-12-05T10:00:00Z"
}
```

Possible status codes:
- 201: Expense created successfully.
- 400: Invalid JSON or missing/invalid Idempotency-Key.
- 401: Missing, malformed, or invalid authentication token.
- 422: Invalid expense data or idempotency key reused with a different request body.
- 500: Internal server error.

**Idempotency behavior:** If the same authenticated user sends the same request again with the same Idempotency-Key, the API returns the original response instead of creating another expense. The response includes `Idempotent-Replayed: true`.

### 4.5 Get All Expenses

**GET `/expenses`**

Retrieves expenses belonging to the authenticated user.

Authentication: Required.

Optional query parameter:
- limit: Number of records to return (default: 50, maximum: 200).

Example:

`GET /expenses?limit=50`

Successful response (200):

```json
[
  {
    "id": 1,
    "description": "Lunch",
    "amount_cents": 1250,
    "paid_on": "2026-12-05",
    "created_at": "2026-12-05T10:00:00Z"
  }
]
```

Possible status codes:
- 200: Expenses retrieved successfully.
- 401: Authentication failed.
- 422: Invalid limit parameter.
- 500: Internal server error.

### 4.6 Get Single Expense

**GET `/expenses/<expense_id>`**

Retrieves a specific expense belonging to the authenticated user.

Authentication: Required.

Example:

`GET /expenses/1`

Successful response (200):

```json
{
  "id": 1,
  "description": "Lunch",
  "amount_cents": 1250,
  "paid_on": "2026-12-05",
  "created_at": "2026-12-05T10:00:00Z"
}
```

Possible status codes:
- 200: Expense retrieved successfully.
- 401: Authentication failed.
- 404: Expense not found or does not belong to the user.
- 500: Internal server error.

### 4.7 Delete Expense

**DELETE `/expenses/<expense_id>`**

Deletes an expense belonging to the authenticated user.

Authentication: Required.

Example:

`DELETE /expenses/1`

Successful response:
- 204: Expense deleted successfully (empty response body).

Possible status codes:
- 204: Expense deleted successfully.
- 401: Authentication failed.
- 404: Expense not found or does not belong to the user.
- 500: Internal server error.

### General Error Responses

The API uses a consistent JSON structure for errors.

Example:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Fix these fields and resend: amount_cents."
  }
}
```

Additional field-level details may be included for validation errors.

General HTTP errors:
- 400: Bad request.
- 401: Unauthorized.
- 404: Resource or route not found.
- 405: Method not allowed.
- 409: Resource conflict.
- 422: Validation or idempotency error.
- 500: Internal server error.

## 5. Authentication and Security

Protected endpoints require a Bearer token.

Include the following header:

```http
Authorization: Bearer YOUR_AUTH_TOKEN
```

Security measures include:

- Passwords are hashed using Werkzeug.
- Authentication tokens are generated using secure random values.
- Only SHA-256 token hashes are stored in the database.
- Users can only access their own expenses.
- Requests for another user's expense return 404 to avoid exposing resource existence.
- SQL queries use parameterized statements.
- Idempotency keys are scoped to individual users.

## 6. Running the Project Locally

### Prerequisites

- Python 3.11 or later.
- pip.
- Git.
- VS Code (recommended).

### Step 1: Clone the repository

```bash
git clone https://github.com/hibaimran107/services.git
cd services
```

### Step 2: Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Run the application

```bash
python app.py
```

The database and required tables are created automatically when the application starts.

The API will be available at:

`http://127.0.0.1:5000`

### Step 5: Test the API

Open another terminal and run:

```bash
curl http://127.0.0.1:5000/health
```

Expected response:

```json
{
  "status": "ok"
}
```

### Step 6: Run automated tests

```bash
pytest -q
```

## 7. Environment Variables

The application uses two optional environment variables.

| Variable | Default Value | Required? | Purpose |
|---|---|---|---|
| DATABASE_PATH | data/expenses.db | No | Specifies the SQLite database file location |
| PORT | 5000 | No | Specifies the application port |

Both variables are optional. The application starts without configuring them.

Example (Windows PowerShell):

```powershell
$env:DATABASE_PATH="data/expenses.db"
$env:PORT="5000"
python app.py
```

Example (Linux/macOS):

```bash
export DATABASE_PATH="data/expenses.db"
export PORT="5000"
python app.py
```

No API keys, external database credentials, or secret signing keys are required.

## 8. Deployment

The application is deployed on PythonAnywhere.

Live API:

https://hibaimran107.pythonanywhere.com

The project also includes a Dockerfile for container-based deployment using Gunicorn.

For Docker deployments, the SQLite database must be stored on a persistent volume to prevent data loss when containers restart or are redeployed.

## 9. Known Limitations

The current implementation has some limitations:

- SQLite is suitable for small workloads but serializes database writes.
- Login endpoints do not currently implement rate limiting.
- Password reset and email verification are not implemented.
- There is no token revocation or logout endpoint.
- Expense listing supports a limit but does not provide cursor-based pagination.
- Idempotency records are currently stored indefinitely.
- The application does not currently support advanced expense analytics, categories, or budget management.

## 10. What I Would Revisit at 10x Traffic

If the application experienced ten times its current traffic, I would consider the following improvements:

**1. Database Migration**

I would migrate from SQLite to PostgreSQL to support higher concurrent read and write workloads, stronger transaction management, and easier scaling.

**2. Database Connection Pooling**

I would introduce connection pooling to reduce the overhead of repeatedly opening database connections.

**3. Horizontal Scaling**

I would run multiple Gunicorn application instances behind a load balancer to distribute incoming requests.

**4. Caching**

I would introduce Redis for frequently accessed data and suitable temporary application state.

**5. Improved Pagination**

I would replace the current limit-based listing with cursor-based pagination to handle large expense collections efficiently.

**6. Rate Limiting**

I would add rate limiting to authentication endpoints to reduce brute-force attempts and unnecessary requests.

**7. Idempotency Improvements**

I would introduce an expiration policy for idempotency records, such as 24 hours, and consider storing them in a scalable shared data store.

**8. Monitoring and Logging**

I would introduce structured logging, application monitoring, database performance tracking, and automated alerts to identify errors and performance bottlenecks.

## 11. Project Goal

The main goal of this project was to develop a secure and reliable REST API that demonstrates backend development concepts, including authentication, database management, CRUD operations, request validation, error handling, transaction safety, and idempotent request processing.

The project also demonstrates how backend architecture can be improved to support increased traffic and future scalability.

---

**Author:** Hiba Imran  
**Repository:** https://github.com/hibaimran107/services
