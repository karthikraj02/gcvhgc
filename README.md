# Vaccination Census System — PERN Stack

A full-stack vaccination census management and trend analysis app built with **PostgreSQL, Express, React, Node.js**.

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React 18, Vite, Chart.js, react-chartjs-2, react-datepicker |
| Backend    | Node.js, Express 4                  |
| Database   | PostgreSQL                          |
| ORM/Query  | Knex.js (query builder + migrations)|

---

## Project Structure

```
vaccination-census/
├── backend/
│   ├── src/
│   │   ├── migrations/
│   │   │   └── 20240101_create_people_table.js
│   │   ├── routes/
│   │   │   └── census.js
│   │   ├── db.js
│   │   └── index.js
│   ├── knexfile.js
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── src/
    │   ├── api/
    │   │   └── index.js
    │   ├── components/
    │   │   ├── CensusModal.jsx
    │   │   ├── CensusTable.jsx
    │   │   ├── VaccinationLineChart.jsx
    │   │   └── GenderBarChart.jsx
    │   ├── App.jsx
    │   ├── main.jsx
    │   └── index.css
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

## Prerequisites

- **Node.js** v18+
- **PostgreSQL** v13+ running locally
- **npm** or **yarn**

---

## Setup Instructions

### 1. Clone / extract the project

```bash
cd vaccination-census
```

### 2. Database Setup

Create the database in PostgreSQL:

```sql
CREATE DATABASE vaccination_census;
```

### 3. Backend Setup

```bash
cd backend
npm install
```

Copy and configure the environment file:

```bash
cp .env.example .env
```

Edit `.env` with your PostgreSQL credentials:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=yourpassword
DB_NAME=vaccination_census
PORT=3000
FRONTEND_URL=http://localhost:5173
```

Start the backend (migrations run automatically on startup):

```bash
npm run dev       # development (nodemon)
# or
npm start         # production
```

The server will:
1. Connect to PostgreSQL
2. Automatically run Knex migrations to create the `people` table and `gender_enum` type
3. Start listening on `http://localhost:3000`

### 4. Frontend Setup

```bash
cd ../frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## API Endpoints

### `POST /vote`
Add a new census record.

**Request Body:**
```json
{
  "name": "Larry Page",
  "gender": "male",
  "birthdate": "20-11-1997",
  "is_vaccinated": true
}
```

**Response:**
```json
{
  "message": "Record added successfully",
  "data": { "id": 1, "name": "Larry Page", ... }
}
```

---

### `GET /data`
Fetch all census records.

**Response:**
```json
{
  "data": [
    { "id": "1", "name": "Larry Page", "is_vaccinated": true, "birthdate": "20-11-1997", "gender": "male" }
  ]
}
```

---

### `GET /counts?is_vaccinated=true`
Vaccinated / unvaccinated count per age (for Line Chart).

**Response:**
```json
{
  "data": [
    { "age": 26, "count": 2 },
    { "age": 30, "count": 1 }
  ]
}
```

---

### `GET /results`
Gender count per age (for Bar Chart).

**Response:**
```json
{
  "data": [
    { "age": 26, "gender": "male", "count": 3 },
    { "age": 26, "gender": "female", "count": 1 }
  ]
}
```

---

### `GET /health`
Health check.

---

## Database Schema

```sql
-- Enum type
CREATE TYPE gender_enum AS ENUM ('male', 'female', 'other');

-- People table
CREATE TABLE people (
  id         SERIAL PRIMARY KEY NOT NULL,
  name       TEXT NOT NULL,
  is_vaccinated BOOLEAN,
  birthdate  TIMESTAMP NOT NULL,
  gender     gender_enum NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## Features

### Screen 1 — Census Management
- Add new records via a polished modal/dialog (no page navigation needed)
- Form fields: Name, Gender (Male/Female/Other), Birth Date (date picker limited to past 100 years, future dates disabled), Vaccination Status (Yes/No)
- Full data table with all 4 information points, color-coded gender and vaccination pills
- Live statistics: total records, vaccinated count, unvaccinated count, vaccination rate %

### Screen 2 — Trend Analysis
- **Line Chart**: Vaccinated vs Unvaccinated people plotted against age (X = age, Y = count, two distinct colored lines)
- **Bar Chart**: Gender distribution by age (X = age, Y = count, 3 bars per age: Male / Female / Other)
- Smooth Chart.js animations, dark-themed tooltips, responsive layout

---

## Design Decisions

- **Knex.js** used as the query builder / ORM (bonus points requirement)
- **Migrations** run automatically on server startup via `db.migrate.latest()`
- **CORS** configured to only allow the frontend origin
- **Date validation**: server rejects future dates and dates > 100 years ago
- **Birthdate format**: accepts `DD-MM-YYYY` as specified in the requirements
- Age is computed server-side using PostgreSQL's `EXTRACT(YEAR FROM AGE(birthdate))`
- Vite proxy forwards `/vote`, `/data`, `/counts`, `/results` to the Express backend during development — no CORS issues in development

---

## Running in Production

```bash
# Backend
cd backend && npm start

# Frontend (build static files)
cd frontend && npm run build
# Serve the dist/ folder with nginx or any static file server
# Set VITE_API_URL env var to your backend URL before building
```
