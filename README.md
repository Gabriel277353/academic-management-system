# Academic Management System

A full-stack web application for managing student records in an academic institution. Built with a **Flask** (Python) REST API backend and a **React** (Vite) frontend.

## Features

- **View Students** — Browse all registered students in a responsive card grid
- **Add Students** — Register new students with name, email, major, semester, and more
- **Delete Students** — Remove student records with confirmation dialog
- **Randomize** — Quick-fill form with random test data for development
- **Responsive UI** — Adapts seamlessly to desktop and mobile screens
- **RESTful API** — Clean JSON API with proper error handling and status codes

## Tech Stack

| Layer    | Technology                          |
|----------|-------------------------------------|
| Backend  | Python 3.13, Flask 2.3, SQLAlchemy 2.0 |
| Database | SQLite                              |
| Frontend | React 19, Vite 7, Axios             |
| Styling  | Vanilla CSS with CSS Variables      |
| Icons    | Lucide React                        |

## Prerequisites

- **Python** 3.10 or higher
- **Node.js** 18 or higher
- **npm** 9 or higher

## Installation

### Backend

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Frontend

```bash
cd frontend

# Install dependencies
npm install
```

### Seed Database (Optional)

To populate the database with 50 sample students:

```bash
cd backend
python init_db.py
```

## Running the Application

### Quick Start (Windows)

Double-click `run.bat` or execute it from the terminal. It will:
1. Start the Flask backend on port **5000**
2. Start the Vite dev server on port **5173**
3. Open both in your default browser automatically

### Manual Start

**Terminal 1 — Backend:**
```bash
cd backend
venv\Scripts\activate
python run.py
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
```

Then open:
- Backend API: [http://localhost:5000](http://localhost:5000)
- Frontend UI: [http://localhost:5173](http://localhost:5173)

## Project Structure

```
academic-management-system/
├── backend/
│   ├── app/
│   │   ├── models/
│   │   │   └── student.py          # Student SQLAlchemy model
│   │   ├── __init__.py             # Flask app factory
│   │   ├── db_config.py            # Database engine & session config
│   │   └── routes.py               # API route handlers (CRUD)
│   ├── init_db.py                  # Database seeder script
│   ├── clear_db.py                 # Database reset script
│   ├── run.py                      # Application entry point
│   └── requirements.txt            # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── assets/                 # Static assets
│   │   ├── App.jsx                 # Main application component
│   │   ├── App.css                 # Application styles
│   │   ├── api.js                  # Axios API client
│   │   ├── ErrorBoundary.jsx       # React error boundary
│   │   ├── index.css               # Global styles
│   │   └── main.jsx                # React entry point
│   ├── index.html                  # HTML template
│   ├── package.json                # Node dependencies
│   └── vite.config.js              # Vite configuration
├── run.bat                         # One-click launcher (Windows)
├── postman_collection.json         # API testing collection
└── README.md                       # This file
```

## API Endpoints

All endpoints are prefixed with `http://localhost:5000`.

| Method   | Endpoint          | Description           | Request Body                  |
|----------|-------------------|-----------------------|-------------------------------|
| `GET`    | `/`               | Health check          | —                             |
| `GET`    | `/students`       | List all students     | —                             |
| `POST`   | `/students`       | Create a new student  | JSON (see below)              |
| `DELETE` | `/students/<id>`  | Delete a student      | —                             |

### POST /students — Request Body

```json
{
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@university.edu",
  "major": "Computer Science",
  "semester": 3,
  "gpa": 3.75,
  "enrollment_date": "2024-01-15",
  "phone_number": "+1234567890",
  "is_active": true
}
```

**Required fields:** `first_name`, `last_name`, `email`, `major`, `semester`
**Optional fields:** `gpa`, `enrollment_date` (defaults to today), `phone_number`, `is_active` (defaults to `true`)

### Response Examples

**Success (201):**
```json
{
  "id": 1,
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@university.edu",
  "major": "Computer Science",
  "semester": 3,
  "gpa": 3.75,
  "enrollment_date": "2024-01-15",
  "phone_number": "+1234567890",
  "is_active": true,
  "created_at": "2026-02-12T12:00:00",
  "updated_at": "2026-02-12T12:00:00"
}
```

**Error (400):**
```json
{ "error": "Email already exists" }
```

## AI Usage

This project was developed with the assistance of AI tools:

- **Gemini (via Antigravity IDE Agent)** — Used throughout the development process for:
  - Initial project scaffolding and architecture design
  - Backend API implementation (Flask routes, SQLAlchemy models, database configuration)
  - Frontend component development (React components, Axios API client, CSS styling)
  - Debugging runtime errors (virtual environment issues, dependency compatibility with Python 3.13)
  - Code review and refactoring suggestions
  - Writing this README and project documentation

AI was used as a pair programming assistant. Both team members reviewed, understood, and can fully explain all generated code. All AI-generated suggestions were validated, tested, and adapted to meet the project requirements.

## Authors

- Academic Management System — University Project

## License

This project is for educational purposes only.
