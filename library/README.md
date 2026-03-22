# 📚 Library Management System

A full-stack web application for managing library books and authors, built with **FastAPI + MySQL** backend and **React + Redux Toolkit** frontend.

---

## 🗂️ Project Structure

```
library/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py          # FastAPI app + CORS + startup
│   │   ├── database.py      # SQLAlchemy engine & session
│   │   ├── deps.py          # DB dependency injection
│   │   ├── models.py        # Author & Book ORM models
│   │   ├── schemas.py       # Pydantic request/response schemas
│   │   ├── crud.py          # All database operations
│   │   └── routers/
│   │       ├── authors.py   # /authors endpoints
│   │       └── books.py     # /books endpoints
│   ├── .env                 # Your DB credentials (not committed)
│   └── requirements.txt
└── frontend/
    ├── index.html
    ├── vite.config.js
    ├── package.json
    └── src/
        ├── api/
        │   └── axios.js              # Axios instance (baseURL :8006)
        ├── features/books/
        │   └── booksSlice.js         # Redux slice + async thunks
        ├── store/
        │   └── store.js              # Redux store
        ├── pages/
        │   ├── Home.jsx              # Books list + delete
        │   ├── CreateBook.jsx        # Create book form
        │   ├── UpdateBook.jsx        # Update book by ID
        │   └── Authors.jsx           # Authors CRUD
        ├── App.jsx
        ├── main.jsx
        └── styles.css
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI, SQLAlchemy 2.0, Pydantic v2 |
| Database | MySQL |
| Frontend | React 18, Redux Toolkit, Axios |
| Styling | Bootstrap 5 |
| Dev Server | Vite |

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.10+
- Node.js 18+
- MySQL 8+

---

### 1. Database

Create the database in MySQL:

```sql
CREATE DATABASE library_db;
```

> Tables are created automatically when the backend starts.

---

### 2. Backend

```bash
# Navigate to backend
cd library/backend

# Create and activate virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate
# Mac/Linux
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
echo "DATABASE_URL=mysql+pymysql://root:yourpassword@localhost:3306/library_db" > .env

# Start the server
uvicorn app.main:app --reload --port 8006
```

Backend runs at: **http://127.0.0.1:8006**
Interactive API docs: **http://127.0.0.1:8006/docs**

---

### 3. Frontend

Open a **new terminal** (keep backend running):

```bash
# Navigate to frontend
cd library/frontend

# Install dependencies
npm install

# Start dev server
npm run dev -- --port 3006
```

Frontend runs at: **http://localhost:3006**

---

## 🔌 API Endpoints

### Authors

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | `/authors` | Create a new author | 201 |
| GET | `/authors` | List all authors (paginated) | 200 |
| GET | `/authors/{id}` | Get author by ID | 200 / 404 |
| PUT | `/authors/{id}` | Update author fields | 200 / 404 / 409 |
| DELETE | `/authors/{id}` | Delete author | 204 / 409 |

### Books

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | `/books` | Create a new book | 201 |
| GET | `/books` | List all books (paginated) | 200 |
| GET | `/books/{id}` | Get book by ID | 200 / 404 |
| PUT | `/books/{id}` | Update book fields | 200 / 404 / 409 |
| DELETE | `/books/{id}` | Delete book | 204 / 404 |
| GET | `/books/by-author/{author_id}` | Get all books by an author | 200 / 404 |

---

## 🗄️ Database Schema

### `authors` table

| Column | Type | Constraints |
|--------|------|-------------|
| id | INT | Primary Key, Auto Increment |
| first_name | VARCHAR(100) | NOT NULL |
| last_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | NOT NULL, UNIQUE |
| created_at | DATETIME | Server default now() |
| updated_at | DATETIME | Auto-updates on change |

### `books` table

| Column | Type | Constraints |
|--------|------|-------------|
| id | INT | Primary Key, Auto Increment |
| title | VARCHAR(255) | NOT NULL |
| isbn | VARCHAR(20) | NOT NULL, UNIQUE |
| publication_year | INT | NOT NULL |
| available_copies | INT | NOT NULL, Default 1 |
| author_id | INT | Foreign Key → authors.id (RESTRICT) |
| created_at | DATETIME | Server default now() |
| updated_at | DATETIME | Auto-updates on change |

---

## ⚡ Redux Architecture

```
UI Component
    ↓ dispatch(thunk)
Async Thunk (booksSlice.js)
    ↓ Axios API call
FastAPI Backend
    ↓ Response
extraReducers → update state
    ↓ useSelector re-renders
UI Component
```

### Thunks

| Thunk | Method | Endpoint |
|-------|--------|----------|
| `fetchBooks` | GET | `/books` |
| `createBook` | POST | `/books` |
| `updateBook` | PUT | `/books/{id}` |
| `deleteBook` | DELETE | `/books/{id}` |

---

## 🔒 Error Handling

| Status | Scenario |
|--------|----------|
| 201 | Resource created successfully |
| 204 | Resource deleted successfully |
| 404 | Author or book not found |
| 409 | Duplicate email / ISBN, or deleting author who has books |
| 422 | Invalid input (e.g. bad email format, missing required field) |

---

## 🚀 Features

- Full CRUD for **Authors** and **Books**
- **Email format validation** via Pydantic `EmailStr`
- **Unique constraints** on author email and book ISBN
- **Foreign key protection** — cannot delete an author who has books
- **Pagination** on all list endpoints (`skip` / `limit`)
- **Redux state management** — UI auto-updates on every create, update, delete
- **Partial updates** — only send fields you want to change on PUT requests
- **Extra endpoint** — fetch all books written by a specific author

---

## 📝 Environment Variables

Create a `.env` file inside `backend/`:

```env
DATABASE_URL=mysql+pymysql://username:password@localhost:3306/library_db
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

---

## 📦 Dependencies

### Backend (`requirements.txt`)
```
fastapi==0.115.0
uvicorn[standard]==0.30.6
SQLAlchemy==2.0.34
pymysql==1.1.1
python-dotenv==1.0.1
pydantic==2.9.2
email-validator==2.2.0
```

### Frontend (`package.json`)
```
react, react-dom
@reduxjs/toolkit
react-redux
axios
bootstrap
vite
```
