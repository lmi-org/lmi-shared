# LMI Learning Guide

Concepts explained from the ground up. Each section answers **what**, **why**, and **how** so you understand the principle, not just the code.

---

## Table of Contents

1. [Layered Architecture](#1-layered-architecture)
2. [REST API Design](#2-rest-api-design)
3. [What is FastAPI?](#3-what-is-fastapi)
4. [Dependency Injection](#4-dependency-injection)
5. [HTTP, JSON, and APIs](#5-http-json-and-apis)
6. [JWT — JSON Web Tokens](#6-jwt--json-web-tokens)
7. [Token Rotation Explained](#7-token-rotation-explained)
8. [Password Hashing (bcrypt)](#8-password-hashing-bcrypt)
9. [UUIDs vs Auto-Increment IDs](#9-uuids-vs-auto-increment-ids)
10. [The Repository Pattern](#10-the-repository-pattern)
11. [SQLAlchemy ORM](#11-sqlalchemy-orm)
12. [SQLite vs PostgreSQL](#12-sqlite-vs-postgresql)
13. [Testing with pytest](#13-testing-with-pytest)
14. [Environment Variables and Config](#14-environment-variables-and-config)
15. [CORS — Cross-Origin Resource Sharing](#15-cors--cross-origin-resource-sharing)
16. [Microservices vs Monolith](#16-microservices-vs-monolith)
17. [Git Workflow for Teams](#17-git-workflow-for-teams)

---

## 1. Layered Architecture

### The problem

Without layers, code looks like this:

```python
@app.post("/login")
def login(email, password):
    # Database query right in the route
    user = db.query("SELECT * FROM users WHERE email = ?", email)
    if not user:
        return {"error": "Invalid credentials"}
    # Password checking right in the route
    if not bcrypt.checkpw(password.encode(), user["password"].encode()):
        return {"error": "Invalid credentials"}
    # Token creation right in the route
    token = jwt.encode({"sub": user["id"]}, "secret", algorithm="HS256")
    return {"access_token": token}
```

This works but as the app grows it becomes a mess:
- Want to add logging? Add it to every route.
- Want to change the database? Rewrite every route.
- Want to test the login logic? You need to send HTTP requests.

### The solution: Separate concerns

```
Route (api/)         → handles HTTP, nothing else
Service (services/)  → handles business logic, no HTTP, no SQL
Repository (repos/)  → handles SQL, nothing else
Model (models/)      → defines table structure, nothing else
```

**The Golden Rule:** Each layer only talks to the one directly below it.

```
route.py  →  service.py  →  repository.py  →  model.py  →  database
```

No shortcuts. A route never calls a repository directly. A service never imports a database cursor.

### Why this matters

| Change you want to make | Without layers | With layers |
|---|---|---|
| Switch from PostgreSQL to MySQL | Rewrite every file that touches DB | Change only repositories/ |
| Add rate limiting | Edit every route | Add middleware (one file) |
| Change login logic | Trace through mixed code | Edit only auth_service.py |
| Test registration logic | Need a running server | Mock the repository, test the service |

### Real example from this project

When you call `POST /api/v1/auth/login`:

```
1. api/v1/auth.py receives the HTTP request
   → Validates the JSON body (email + password must exist)

2. api/deps.py builds the AuthService
   → Creates UserRepository(db)
   → Creates SessionRepository(db)
   → Creates AuthService(user_repo, session_repo)

3. services/auth_service.py runs login()
   → Calls user_repo.get_by_email(email) — just asks for data
   → Calls session_repo.create(session) — just asks to save

4. repositories/user_repository.py talks to database
   → Runs: SELECT * FROM users WHERE email = ?
   → Runs: INSERT INTO sessions (...) VALUES (...)

5. Result flows back up through the same layers
```

Each layer is replaceable. Want to cache users in Redis? Change only `user_repository.py`. Want to add a "last login" timestamp? Change only the `login()` service function.

### Memory trick

Think of it as a restaurant:

```
Customer (browser) → Waiter (route) → Chef (service) → Pantry (repo) → Fridge (DB)
```

The waiter doesn't cook. The chef doesn't go to the fridge. Each role has one job.

---

## 2. REST API Design

### What is REST

REST stands for **Re**presentational **S**tate **T**ransfer. It's a convention for designing APIs:

| Resource | Endpoint | What it does |
|---|---|---|
| Users | `POST /api/v1/users` | Create a user |
| Users | `GET /api/v1/users/me` | Get my profile |
| Auth | `POST /api/v1/auth/login` | Log in |
| Auth | `POST /api/v1/auth/refresh` | Refresh token |

### REST conventions

| HTTP Method | Action | Example |
|---|---|---|
| `GET` | Read | `GET /users/me` → returns profile |
| `POST` | Create | `POST /users` → creates a user |
| `PATCH` | Partial update | `PATCH /users/me` → update display_name |
| `DELETE` | Delete | `DELETE /users/me` → delete account |

`POST` is also used for actions that don't fit CRUD: login, register, refresh, logout.

### REST rules used in this project

1. **Nouns, not verbs**: `/api/v1/auth/login` not `/api/v1/loginUser`
2. **Versioned**: `/api/v1/...` — if the API changes, you bump to v2 without breaking old clients
3. **Status codes matter**:
   - `200 OK` — success
   - `201 Created` — resource created (register)
   - `204 No Content` — success, no body (logout)
   - `401 Unauthorized` — bad credentials
   - `404 Not Found` — resource doesn't exist
   - `409 Conflict` — duplicate (email already registered)
   - `422 Unprocessable Entity` — validation error (Pydantic catches this)

---

## 3. What is FastAPI?

FastAPI is a Python web framework for building APIs. Here's what it handles for you:

### Without FastAPI (raw Python)

```python
import json
import http.server

class Handler(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        length = int(self.headers["Content-Length"])
        body = json.loads(self.rfile.read(length))
        # Manually validate, manually route, manually respond
        self.send_response(200)
        self.end_headers()
        self.wfile.write(json.dumps({"ok": True}).encode())
```

### With FastAPI

```python
@app.post("/login")
def login(body: LoginRequest):
    # FastAPI validates body, routes the request, serializes the response
    return {"ok": True}
```

### What FastAPI gives you for free

| Feature | How |
|---|---|
| **Request validation** | Pydantic schemas — invalid JSON gets 422 automatically |
| **Response serialization** | Return a dict or Pydantic model → FastAPI JSON-ifies it |
| **Automatic docs** | `localhost:8000/docs` — Swagger UI, try endpoints in browser |
| **Input parsing** | Query params, path params, headers, body — all extracted automatically |
| **Dependency injection** | `Depends()` — FastAPI builds and provides your dependencies |
| **OpenAPI spec** | Auto-generated `openapi.json` — machine-readable API definition |
| **Type hints** | Function signatures are validated at runtime |

### Main takeaways

- **You don't write HTTP handling code** — FastAPI does it
- **You don't write validation code** — Pydantic does it
- **You write business logic** — that's the only thing left

---

## 4. Dependency Injection

### The problem

```python
# Without DI: you create things inside the function
def login(email, password):
    db = create_connection()  # Hardcoded
    repo = UserRepository(db) # Hardcoded
    ...

# Testing? You need a real database every time
```

### The solution

```python
# With DI: FastAPI builds it for you
def login(body, repo: UserRepository = Depends(get_repo)):
    user = repo.get_by_email(body.email)
    ...

# Testing? Replace the dependency:
app.dependency_overrides[get_repo] = mock_repo
```

### How it works

```python
# 1. Define a factory function
def get_db():
    db = SessionLocal()
    yield db
    db.close()

def get_user_repo(db = Depends(get_db)):
    return UserRepository(db)

# 2. Use it in a route
@router.post("/login")
def login(body, repo: UserRepository = Depends(get_user_repo)):
    user = repo.get_by_email(body.email)
```

FastAPI sees `Depends(get_user_repo)` and:
1. Notes that `get_user_repo` needs `Depends(get_db)`
2. Calls `get_db()` → opens a database session
3. Calls `get_user_repo(db)` → creates UserRepository
4. Passes UserRepository to your route function
5. After the response: closes the database session automatically

### Why it matters

- **Testability**: You can swap real dependencies with mocks
- **Reusability**: The same `get_db` can be used in every route
- **Cleanup**: FastAPI handles closing connections automatically
- **Separation**: The route doesn't know how to create its dependencies

### In this project

`app/api/deps.py` is the central wiring file:

```python
get_db → opens database session
get_user_repo → creates UserRepository(get_db)
get_session_repo → creates SessionRepository(get_db)
get_auth_service → creates AuthService(get_user_repo, get_session_repo)
get_current_user → decodes JWT, returns User
```

Every route just says `Depends(get_auth_service)` and FastAPI builds the whole chain.

---

## 5. HTTP, JSON, and APIs

### What happens when you call an API

When you open `POST localhost:8000/api/v1/auth/login`:

```
YOUR BROWSER                    SERVER
    │                              │
    │  POST /api/v1/auth/login     │
    │  Headers:                    │
    │    Content-Type: application/json
    │  Body:                       │
    │    {"email": "...",          │
    │     "password": "..."}       │
    │─────────────────────────────►│
    │                              │
    │                              │  (FastAPI processes request)
    │                              │
    │  200 OK                      │
    │  Headers:                    │
    │    Content-Type: application/json
    │  Body:                       │
    │    {"access_token": "...",   │
    │     "refresh_token": "...",  │
    │     "token_type": "bearer",  │
    │     "expires_in": 900}       │
    │◄─────────────────────────────│
```

### What's in an HTTP request

```
POST /api/v1/auth/login HTTP/1.1   ← Method, path, protocol version
Host: localhost:8000                ← Which server
Content-Type: application/json      ← What format is the body
Authorization: Bearer eyJ...       ← Auth token (if logged in)

{"email": "test@example.com"}       ← The actual data
```

### What's in an HTTP response

```
HTTP/1.1 200 OK                     ← Status code + message
Content-Type: application/json      ← Response format

{"access_token": "eyJ..."}          ← The actual data
```

### JSON format

JSON is how APIs send data. Rules:
- Keys must be in double quotes: `"key": "value"`
- Strings in double quotes
- Numbers without quotes: `"age": 25`
- Booleans: `"active": true`
- Null: `"name": null`
- Nested objects: `{"user": {"id": "abc"}}`
- Arrays: `["a", "b", "c"]`

---

## 6. JWT — JSON Web Tokens

### What is a JWT?

A JWT is a **signed JSON object** that works like a digital ID card.

```javascript
// A JWT looks like this:
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMifQ.abc123def456

// It's THREE parts separated by dots:
[header].[payload].[signature]
```

### What's inside

If you decode it (it's just base64, you can read it on jwt.io):

**Header:**
```json
{"alg": "HS256"}  // How it was signed
```

**Payload:**
```json
{
  "sub": "user-uuid-here",       // Who is this token for?
  "jti": "session-uuid-here",    // Which session?
  "exp": 1717000000,             // When does it expire? (Unix timestamp)
  "type": "access"               // Is it an access or refresh token?
}
```

**Signature:**
```
HMAC-SHA256(header + "." + payload, "your-secret-key")
```

### How JWT works

```
1. User logs in with email + password
2. Server creates a JWT: {sub: user_id, exp: 15min}
3. Server signs it with the secret key
4. User gets the JWT
5. User sends JWT with every request (Authorization header)
6. Server verifies the signature → if valid, trusts the user_id
```

**The magic:** The server doesn't need to look up the session in a database. It just verifies the signature. If the signature is valid, the token is authentic.

### Why JWT for access tokens

- **Stateless**: No database lookup needed → fast
- **Self-contained**: The token carries the user ID, no need to query "who is this?"
- **Expiring**: Short-lived (15 min), so if stolen, limited damage

### Why NOT JWT for everything

- **Can't revoke**: Once issued, a JWT is valid until it expires. You can't "log out" a JWT. That's why:
  - Access tokens = JWT (short-lived, stateless)
  - Refresh tokens = stored in DB (long-lived, revocable)

### The two-token system

```
ACCESS TOKEN (JWT)                    REFRESH TOKEN (JWT or opaque)
─────────────────────────             ─────────────────────────────
Expires: 15 minutes                   Expires: 7 days
Checked: by verifying signature       Checked: by looking up in DB
Revocable: No (stateless)             Revocable: Yes (server-side)
Stored: In browser memory             Stored: In localStorage
Used for: API requests                Used for: Getting new access tokens
```

---

## 7. Token Rotation Explained

### The problem

If someone steals your refresh token, they can generate new access tokens forever (until the refresh token expires in 7 days).

### The solution: rotation

Every time you use a refresh token, it dies and a new one is born.

```
Normal operation:
  Token1 → refresh → Token1 revoked, Token2 issued → refresh → Token2 revoked, Token3 issued

Theft scenario:
  You have Token5. Attacker steals Token3.
  You use Token5 → Token5 revoked, Token6 issued. OK.
  Attacker uses Token3 → Token3 is already revoked → "Invalid token"
  
  You know it was stolen because YOUR Token5 was working, then suddenly it wasn't.
```

### In code

```python
def refresh(self, old_refresh_token):
    # 1. Verify the old token
    session = find_session(old_refresh_token)
    if not session or session.is_revoked:
        raise Error("Invalid token")

    # 2. Revoke the OLD session
    self.session_repo.revoke(session)

    # 3. Create a BRAND NEW session
    new_session_id = generate_uuid()
    new_access = create_access_token(jti=new_session_id)
    new_refresh = create_refresh_token(jti=new_session_id)

    # 4. Save the new session
    self.session_repo.create(Session(id=new_session_id, ...))

    return new_access, new_refresh
```

### Why rotate?

- **Limits damage**: Each refresh token can only be used once
- **Detects theft**: If someone else uses "your" refresh token, yours stops working
- **Cleaner than blacklists**: Instead of maintaining a list of "bad" tokens, you just don't issue new ones

---

## 8. Password Hashing (bcrypt)

### Never store passwords in plaintext

If someone steals your database:

| Store method | Damage |
|---|---|
| Plaintext | Every password is visible |
| bcrypt hash | Attacker has to crack each one individually (years per password) |

### What bcrypt does

```python
hash_password("hello123")
# → "$2b$12$K2aB...random-looking string..."

verify_password("hello123", "$2b$12$K2aB...")
# → True

verify_password("wrong", "$2b$12$K2aB...")
# → False
```

### Properties of bcrypt

| Property | What it means |
|---|---|
| **One-way** | You can't reverse a hash back to the password |
| **Salting** | Same password → different hash each time (prevents rainbow table attacks) |
| **Slow** | Takes ~100ms to hash — fast enough for login, slow enough to prevent brute force |
| **Cost factor** | `$2b$12$` — the 12 means "do 2^12 = 4096 rounds". Can be increased as computers get faster |

### Why not SHA-256 for passwords?

SHA-256 is FAST — you can hash billions of passwords per second with a GPU. That makes brute-forcing easy. bcrypt is deliberately slow.

| Hash type | Hashes per second (GPU) |
|---|---|
| SHA-256 | ~10 billion |
| bcrypt (cost 12) | ~10 thousand |

That's the difference between "cracked in seconds" and "cracked in centuries."

---

## 9. UUIDs vs Auto-Increment IDs

### Auto-increment IDs (the naive way)

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,  -- 1, 2, 3, 4...
    email VARCHAR(255)
);
```

Problems:
- If you register and get ID 5, you know the platform has ~5 users
- If I register right after you, I get ID 6 — I can estimate your growth
- IDs are guessable: `/api/users/3` — try `/api/users/4`, see if it exists
- Merging databases? You'll have ID conflicts

### UUIDs (the better way)

```python
import uuid
uuid.uuid4()  # → "8a2b1c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d"
```

Benefits:
- **Not guessable**: Random — you can't infer anything
- **No info leak**: IDs don't reveal user counts or growth
- **Merge-safe**: Two databases can merge without conflicts
- **Distributed-friendly**: Generate IDs on any server without coordination

Tradeoff:
- Slightly larger (36 chars vs 4 bytes for integer)
- Slower to index (but negligible at this scale)

---

## 10. The Repository Pattern

### The problem

Without repositories, business logic and SQL are mixed:

```python
def login(email, password):
    # Business logic
    user = db.query("SELECT * FROM users WHERE email = ?", email)

    # More business logic
    if not user or not verify_password(password, user.password):
        return None

    # Session logic mixed with SQL
    db.query("INSERT INTO sessions (...) VALUES (...)")
```

Testing requires a real database. Changing the database requires rewriting everything.

### The solution

```python
# repository/user_repository.py
class UserRepository:
    def __init__(self, db):
        self.db = db

    def get_by_email(self, email):
        return self.db.query(User).filter(User.email == email).first()

# services/auth_service.py
class AuthService:
    def __init__(self, user_repo):
        self.user_repo = user_repo

    def login(self, email, password):
        user = self.user_repo.get_by_email(email)  # ← No SQL here
        # ... business logic ...
```

### What you gain

- **Service doesn't know about SQL** — it just calls `get_by_email()`
- **Switch databases** — change only UserRepository
- **Test without DB** — mock the repository:

```python
class MockUserRepo:
    def get_by_email(self, email):
        return User(email=email, ...)  # Fake data

service = AuthService(MockUserRepo())
result = service.login("test@test.com", "pass")
assert result is not None
```

---

## 11. SQLAlchemy ORM

### What is an ORM?

**O**bject **R**elational **M**apper — lets you write Python classes instead of SQL:

```python
# Without ORM (raw SQL)
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
user = cursor.fetchone()
name = user[2]  # Magic number — which column is name?

# With ORM
user = db.query(User).filter(User.email == email).first()
name = user.display_name  # Clear, type-safe
```

### Model → Table mapping

```python
class User(Base):
    __tablename__ = "users"     # Table name in PostgreSQL

    id = Column(String, primary_key=True)      # Column
    email = Column(String, unique=True)
    display_name = Column(String)

# This class represents the 'users' table.
# Each instance represents one row.
# Each attribute represents one column.
```

### Creating tables

```python
Base.metadata.create_all(bind=engine)
```

SQLAlchemy looks at every class that inherits from `Base`, reads the column definitions, and runs `CREATE TABLE IF NOT EXISTS` for each one. This is why you don't write SQL migrations for development.

### Queries

```python
# Get by filter
user = db.query(User).filter(User.email == email).first()

# Get all
users = db.query(User).all()

# Create
db.add(new_user)
db.commit()
db.refresh(new_user)  # Load auto-generated fields (id, created_at)

# Update
user.display_name = "New Name"
db.commit()

# Delete
db.delete(user)
db.commit()
```

### Why ORM over raw SQL

| ORM | Raw SQL |
|---|---|
| You write Python classes | You write SQL strings |
| Type-checked by IDE | Errors at runtime |
| Database-agnostic | Tied to one database |
| Relationship navigation: `user.sessions` | Manual JOINs |
| SQL injection safe | Easy to forget sanitization |

---

## 12. SQLite vs PostgreSQL

### SQLite

- **File-based**: One file on disk (`test.db`)
- **No server**: Direct file reads
- **Single-writer**: Only one process can write at a time
- **Great for**: Development, testing, small apps
- **Use in this project**: Tests only

### PostgreSQL

- **Client-server**: Runs as a service, connects via network
- **Multi-writer**: Many connections simultaneously
- **Feature-rich**: JSON, arrays, full-text search, etc.
- **Great for**: Production, multiple services, large scale
- **Use in this project**: Production

### Why both?

```python
# In tests: SQLite (fast, no setup)
os.environ["DATABASE_URL"] = "sqlite:///./test.db"

# In production: PostgreSQL
# DATABASE_URL=postgresql://user:pass@host:5432/db
```

- Tests use SQLite because it doesn't need a running server
- Production uses PostgreSQL because it handles concurrent access
- The code doesn't know the difference — SQLAlchemy abstracts it

### The `check_same_thread` caveat

SQLite by default only allows access from the thread that created the connection. FastAPI is async and may use multiple threads. So:

```python
if settings.database_url.startswith("sqlite"):
    connect_args["check_same_thread"] = False  # Allow multi-thread access
```

---

## 13. Testing with pytest

### The three parts of a test

```python
def test_login_success(client, test_user):
    # 1. ARRANGE — set up the test data
    #    (test_user is created in conftest.py)

    # 2. ACT — do the thing
    response = client.post("/api/v1/auth/login", json={
        "email": "test@example.com",
        "password": "password123"
    })

    # 3. ASSERT — check the result
    assert response.status_code == 200
    assert "access_token" in response.json()
```

### Fixtures (conftest.py)

Fixtures are **reusable test components**:

```python
@pytest.fixture
def client():
    return TestClient(app)  # Creates a fake HTTP client

@pytest.fixture
def test_user(db):
    user = User(email="test@example.com", ...)  # Creates a user in test DB
    db.add(user)
    db.commit()
    return user

@pytest.fixture
def auth_headers(client, test_user):
    # Logs in the test user, returns the Authorization header
    response = client.post("/api/v1/auth/login", json={"email": "test@example.com", "password": "password123"})
    token = response.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}
```

Each test declares what fixtures it needs, and pytest builds them automatically.

### Test isolation

```python
@pytest.fixture(autouse=True)
def _setup_db():
    Base.metadata.create_all(bind=engine)  # Create tables
    yield
    Base.metadata.drop_all(bind=engine)    # Drop tables
```

Every test function gets a **fresh database**. No test can interfere with another. This is why tests can run in any order.

### TestClient

```python
client = TestClient(app)
# This is NOT a real HTTP server. It calls FastAPI directly, in-process.
# No ports, no sockets, no network. Fast and simple.
```

### What we test

| Test | What it checks |
|---|---|
| `test_register` | Can I create an account? |
| `test_register_duplicate_email` | Does it reject duplicate emails? |
| `test_login_success` | Can I log in with correct credentials? |
| `test_login_wrong_password` | Does it reject wrong passwords? |
| `test_get_profile` | Can I get my profile with a valid token? |
| `test_get_profile_unauthenticated` | Does it reject requests without a token? |
| `test_health` | Is the server alive? |

---

## 14. Environment Variables and Config

### What are environment variables?

Variables that live outside your code, in the operating system:

```bash
# Set in terminal
export DATABASE_URL="postgresql://user:pass@host:5432/db"
export SECRET_KEY="my-secret-key"

# Python reads them
import os
db_url = os.getenv("DATABASE_URL")  # "postgresql://user:pass@host:5432/db"
```

### Why not hardcode them?

```python
# BAD: Hardcoded
DATABASE_URL = "postgresql://user:password@localhost:5432/db"
SECRET_KEY = "mysecret123"
```

- You can't share the code on GitHub (secrets exposed)
- Different environments need different values (dev vs prod)
- Anyone who reads the code knows your database password

### The `.env` file

```bash
# .env (not committed to git — listed in .gitignore)
DATABASE_URL=postgresql://user:change_me@localhost:5432/lmi_auth
SECRET_KEY=change_me_to_something_long_and_random
```

### How pydantic-settings reads it

```python
class Settings(BaseSettings):
    database_url: str = "postgresql://..."       # Default (dev)
    secret_key: str = "change_me"
    access_token_expire_minutes: int = 15

    model_config = {"env_file": ".env"}  # Also read from .env

settings = Settings()  # Automatically loads from .env + environment
```

Priority: actual environment variable > `.env` file > default value in code.

### What goes in `.env`

| Variable | Purpose | Keep secret? |
|---|---|---|
| `DATABASE_URL` | Where to find PostgreSQL | Yes |
| `SECRET_KEY` | Signing JWTs | **Yes** |
| `DEBUG` | Enable debug mode | No |
| `CORS_ORIGINS` | Allowed frontend URLs | No |

### What goes in `.env.example`

The same as `.env` but with placeholder values. Committed to git so other developers know what to configure:

```bash
DATABASE_URL=postgresql://user:change_me@localhost:5432/lmi_auth
SECRET_KEY=change_me
```

---

## 15. CORS — Cross-Origin Resource Sharing

### The problem

```
Your React app runs on:     http://localhost:5173
Your API runs on:           http://localhost:8000

When the React app calls the API, the browser blocks it because:
"Different origin! Port 5173 ≠ Port 8000"
```

This is the browser's **Same-Origin Policy** — a security feature that prevents a malicious website from reading your emails, banking data, etc.

### The solution

The server must explicitly tell the browser "it's OK to talk to me from this origin":

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # Allow requests from React dev server
    allow_methods=["*"],                       # Allow all HTTP methods
    allow_headers=["*"],                       # Allow all headers
)
```

### How the browser checks

Before every cross-origin request:

```
1. Browser: "Hey server, can http://localhost:5173 talk to you?"
   → Sends OPTIONS request with Origin: http://localhost:5173

2. Server: "Yes, here's my list of allowed origins"
   → Returns Access-Control-Allow-Origin: http://localhost:5173

3. Browser: "OK, I'll allow the actual request"
```

This is called a **preflight request**. The actual API call only happens after the server approves.

### In production

```python
allow_origins=["https://lets-make-it.hu"]
```

Only your real domain is allowed. A random website can't make API calls on behalf of your users.

---

## 16. Microservices vs Monolith

### Monolith

One big app that does everything:

```
┌──────────────────────┐
│     ONE APP          │
│                      │
│  - Auth              │
│  - User profiles     │
│  - Tasks             │
│  - Comments          │
│  - Email sending     │
│  - Notifications     │
│         │            │
│    One database      │
└──────────────────────┘
```

Good:
- Simple to develop
- One deployment
- Easy to debug

Bad:
- Can't scale parts independently
- Change in auth can break tasks
- One language/framework for everything

### Microservices

Split into independent services:

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Auth    │  │  Tasks   │  │  Comments │
│  Service │  │  Service │  │  Service  │
├──────────┤  ├──────────┤  ├──────────┤
│  Own DB  │  │  Own DB  │  │  Own DB  │
└──────────┘  └──────────┘  └──────────┘
```

Good:
- Scale only what needs scaling
- Independent deployments
- Different tech per service
- Team autonomy

Bad:
- Complex networking
- Debugging across services
- Data consistency challenges

### This project: microservices

```
lmi-auth-service  (FastAPI, its own DB)
lmi-frontend      (React, separate)

Future:
lmi-tasker        (FastAPI, its own DB)
lmi-synapse       (FastAPI, its own DB)
```

Each service:
- Has its own codebase (repo)
- Has its own database
- Communicates via HTTP/API
- Can be deployed independently
- Can be scaled independently

### Why microservices for a learning project?

- **You learn service boundaries**: Where does auth end and tasks begin?
- **You learn inter-service communication**: How does the task service know who you are? (It asks the auth service via JWT)
- **You learn deployment complexity**: Multiple services need an orchestrator (Kubernetes)
- **Realistic complexity**: This is how companies build software at scale

---

## 17. Git Workflow for Teams

### The three main branches

```
main     → Production. Only merged via PR with approval.
staging  → Pre-release. Test before hitting production.
dev      → Active development. Fast-moving, lighter rules.

feature/*  → Individual features. Branch off dev, merge to dev.
fix/*      → Bug fixes. Same flow as features.
```

### The workflow

```bash
# 1. Start a new feature
git checkout dev
git pull origin dev
git checkout -b feature/add-email-verification

# 2. Work, commit, repeat
git add . && git commit -m "feat(auth): add email verification endpoint"

# 3. Push and open Pull Request
git push origin feature/add-email-verification
# → Go to GitHub.com
# → Create PR: feature/add-email-verification → dev
# → CI runs tests automatically
# → Squash and merge

# 4. Delete the feature branch (GitHub does this automatically)
```

### Why PRs?

Even if you're working alone:

- **CI runs on every PR**: Tests must pass before code is merged
- **Review your own code**: The act of opening a PR makes you review the diff
- **Clean history**: Squash merge = one commit per feature
- **Revert safety**: If something breaks, revert one commit instead of hunting through 20

### Why squash merging?

Without squash:
```
git log
  Added email verification
  Fixed typo in email verification
  Fixed another typo
  Added tests
  Oops, forgot import
```

With squash:
```
git log
  feat(auth): add email verification  ← One clean commit
```

### Commit message convention

```
type(scope): short description

feat(auth): add email verification service
fix(auth): handle expired refresh token
docs(readme): update setup instructions
chore(deps): update fastapi to 0.115.0
test(auth): add login failure tests
```

Types: `feat` (new feature), `fix` (bug fix), `docs`, `chore` (maintenance), `test`, `refactor`

### Branch protection rules

| Rule | Why |
|---|---|
| Require PR | No direct pushes to main/dev |
| Require approval | Someone else reviewed (even if it's future you) |
| Block force push | Can't rewrite history |
| Require linear history | Clean git log |

---

## Quick Reference

### Folder structure of a microservice

```
service-name/
├── app/
│   ├── main.py           # Entry point
│   ├── config.py          # Settings
│   ├── database.py        # DB connection
│   ├── core/              # Shared utilities
│   │   ├── security.py    # Passwords, JWT
│   │   └── exceptions.py  # Error types
│   ├── models/            # Database tables
│   ├── schemas/           # Request/response validators
│   ├── repositories/      # SQL queries
│   ├── services/          # Business logic
│   └── api/
│       ├── deps.py        # Dependency wiring
│       └── v1/            # API version 1
├── tests/                 # Test suite
├── pyproject.toml          # Dependencies
├── Dockerfile              # Container build
├── docker-compose.yml      # Local dev
└── .env.example            # Config template
```

### The flow of a request

```
Browser → HTTP → FastAPI route → Service → Repository → Database → Back up
```

### The flow of a JWT

```
Login → Server creates JWT {user_id, expiry, signed}
     ↓
Client stores JWT
     ↓
Client sends JWT with every request (Authorization: Bearer <token>)
     ↓
Server verifies signature → reads user_id → processes request
     ↓
Token expires (15 min) → Client uses refresh token → Gets new JWT
```

### Testing checklist

```python
# What every endpoint needs:
test_success()           # Does it work with valid input?
test_failure()           # Does it fail gracefully with invalid input?
test_unauthenticated()   # Does it reject requests without auth?
test_wrong_auth()        # Does it reject requests with bad auth?
```

### Questions to ask when designing a new service

1. What are the **models**? (What goes in the database?)
2. What are the **endpoints**? (What URLs will the API have?)
3. What are the **layers**? (Route → Service → Repo → Model)
4. What are the **error cases**? (What can go wrong?)
5. How is **auth handled**? (Does it need a JWT?)
6. How is it **tested**? (What are the critical paths?)
7. What **config** does it need? (What goes in `.env`?)
