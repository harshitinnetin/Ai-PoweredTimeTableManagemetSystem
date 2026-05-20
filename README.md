# 🎓 AI-Powered Timetable Management System

<div align="center">

![Project Banner](https://img.shields.io/badge/SIH-2025-blue?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZD0iTTEyIDJMMiA3bDEwIDUgMTAtNS0xMC01ek0yIDE3bDEwIDUgMTAtNS0xMC01LTEwIDV6TTIgMTJsMTAgNSAxMC01LTEwLTUtMTAgNXoiLz48L3N2Zz4=)
![React](https://img.shields.io/badge/React-19.x-61DAFB?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=for-the-badge&logo=vite)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.x-38B2AC?style=for-the-badge&logo=tailwind-css)
![FastAPI](https://img.shields.io/badge/FastAPI-0.11x-009688?style=for-the-badge&logo=fastapi)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python)

> **Smart India Hackathon 2025** | Automating academic scheduling with AI-driven conflict resolution and optimization algorithms.

[🚀 Live Demo](#) · [📖 Documentation](#-api-documentation) · [🐛 Report Bug](issues) · [💡 Request Feature](issues)

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Frontend Setup](#frontend-setup-react--vite)
  - [Backend Setup](#backend-setup-python--fastapi)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
- [Screenshots](#-screenshots)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Team](#-team)

---

## 🧠 About the Project

The **AI-Powered Timetable Management System** is a full-stack intelligent scheduling platform developed for **Smart India Hackathon 2025**. It automates the complex process of generating, managing, and optimizing academic timetables for educational institutions — eliminating manual errors, room conflicts, faculty clashes, and inefficient resource utilization.

The system ingests structured data (via CSV upload), applies constraint-based AI algorithms, and produces optimized timetables across departments, semesters, rooms, and faculty — all viewable from a beautiful, modern dashboard.

### 🎯 Problem Statement

Academic institutions spend enormous time manually scheduling classes. The process is error-prone, time-consuming, and hard to update. With hundreds of subjects, faculty members, rooms, and constraints (lab requirements, faculty availability, back-to-back restrictions, etc.), manual scheduling is no longer viable.

### ✅ Our Solution

An AI-powered web platform that:
1. Accepts structured input data (faculty, rooms, subjects) via CSV or forms
2. Runs constraint-satisfaction and optimization algorithms
3. Generates conflict-free, optimized timetables automatically
4. Allows real-time edits, swaps, and regeneration
5. Provides analytics on room utilization and faculty load

---

## ✨ Features

| Feature | Status |
|---|---|
| 📂 CSV Data Upload & Preview | ✅ Done |
| 🧭 Responsive Navbar with Dark Mode | ✅ Done |
| 📅 Timetable Generation (AI Engine) | 🔄 In Progress |
| 🏫 Room Management Dashboard | 🔄 In Progress |
| 👨‍🏫 Faculty Management | 🔄 In Progress |
| 📊 Analytics & Reports | 🔄 In Progress |
| 🔔 Real-time Notifications | ✅ Done (UI) |
| 🌙 Light / Dark Theme Toggle | ✅ Done |
| 📱 Mobile Responsive Layout | ✅ Done |
| 🔍 Search Across Classes, Rooms, Faculty | ✅ Done (UI) |
| 🔐 Auth & Role-Based Access | 📅 Planned |
| 📤 Timetable Export (PDF / Excel) | 📅 Planned |

---

## 🛠️ Tech Stack

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| **React** | 19.x | UI Component Framework |
| **Vite** | 7.x | Build Tool & Dev Server |
| **React Router DOM** | 7.x | Client-Side Routing |
| **TailwindCSS** | 4.x | Utility-First Styling |
| **Framer Motion** | 12.x | Animations & Micro-interactions |
| **Lucide React** | 0.544.x | Icon Library |
| **PapaParse** | 5.x | CSV Parsing |
| **PostCSS** | 8.x | CSS Transformation |
| **ESLint** | 9.x | Code Linting |

### Backend *(Planned / In Progress)*

| Technology | Version | Purpose |
|---|---|---|
| **Python** | 3.10+ | Backend Language |
| **FastAPI** | 0.110+ | REST API Framework |
| **Uvicorn** | 0.29+ | ASGI Server |
| **SQLAlchemy** | 2.x | ORM for Database |
| **Alembic** | 1.x | Database Migrations |
| **PostgreSQL** | 15+ | Primary Database |
| **Pydantic** | 2.x | Data Validation & Schemas |
| **Pandas** | 2.x | CSV/Data Processing |
| **OR-Tools / PuLP** | Latest | AI Constraint Solver |
| **JWT / OAuth2** | — | Authentication |
| **Redis** | 7+ | Caching & Task Queue |
| **Celery** | 5.x | Background Jobs (timetable generation) |

---

## 📁 Project Structure

```
📦 Sih final/
├── 📂 Project/
│   └── 📂 Prototype/               # Frontend (React + Vite)
│       ├── 📄 index.html            # HTML entry point
│       ├── 📄 vite.config.js        # Vite configuration
│       ├── 📄 tailwind.config.js    # TailwindCSS v4 config (dark mode: class)
│       ├── 📄 postcss.config.js     # PostCSS configuration
│       ├── 📄 eslint.config.js      # ESLint rules
│       ├── 📄 package.json          # NPM dependencies & scripts
│       ├── 📄 .gitignore            # Git ignore rules
│       └── 📂 src/
│           ├── 📄 main.jsx          # App entry point (BrowserRouter + AppProvider)
│           ├── 📄 App.jsx           # Root component with route definitions
│           ├── 📄 AppContext.jsx    # Global state (theme, toggleTheme)
│           ├── 📄 Navbar.jsx        # Premium MIUI-style sticky navbar
│           ├── 📄 CsvPage.jsx       # CSV upload & data preview component
│           ├── 📄 index.css         # Global styles
│           └── 📂 assets/           # Static assets (images, icons)
│
├── 📄 College-Authorization-letter-SIH2025.doc
├── 📄 MY_sih final ppt.pdf          # Project presentation (SIH 2025)
└── 📄 sih final ppt.pptx            # PowerPoint slides

📦 backend/  ← (Planned - FastAPI)
├── 📄 main.py                       # FastAPI application entrypoint
├── 📄 requirements.txt              # Python dependencies
├── 📄 .env                          # Environment variables
├── 📂 app/
│   ├── 📂 api/
│   │   ├── 📄 routes/
│   │   │   ├── 📄 timetable.py      # /timetable endpoints
│   │   │   ├── 📄 faculty.py        # /faculty endpoints
│   │   │   ├── 📄 rooms.py          # /rooms endpoints
│   │   │   └── 📄 upload.py         # /upload CSV endpoint
│   ├── 📂 core/
│   │   ├── 📄 config.py             # App settings
│   │   ├── 📄 security.py           # JWT / Auth utilities
│   │   └── 📄 database.py           # SQLAlchemy engine & session
│   ├── 📂 models/                   # SQLAlchemy ORM models
│   ├── 📂 schemas/                  # Pydantic schemas
│   ├── 📂 services/
│   │   └── 📄 scheduler.py          # AI timetable generation engine
│   └── 📂 workers/
│       └── 📄 celery_tasks.py       # Background scheduling jobs
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) `>= 18.x`
- [npm](https://www.npmjs.com/) `>= 9.x`
- [Python](https://www.python.org/) `>= 3.10`
- [Git](https://git-scm.com/)
- [PostgreSQL](https://www.postgresql.org/) `>= 15` *(for backend)*

---

### Frontend Setup (React + Vite)

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ai-timetable-system.git

# 2. Navigate to the frontend directory
cd "Sih final/Project/Prototype"

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

The frontend will run at → **http://localhost:5173**

#### Available Frontend Scripts

| Script | Command | Description |
|---|---|---|
| Dev Server | `npm run dev` | Start Vite HMR dev server |
| Build | `npm run build` | Production build to `/dist` |
| Preview | `npm run preview` | Preview production build locally |
| Lint | `npm run lint` | Run ESLint checks |

---

### Backend Setup (Python + FastAPI)

> **Note:** Backend is currently planned/in-progress. Below is the intended setup.

```bash
# 1. Navigate to the backend directory
cd backend

# 2. Create and activate virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your database URL, secret key, etc.

# 5. Run database migrations
alembic upgrade head

# 6. Start the FastAPI development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at → **http://localhost:8000**  
Interactive API docs (Swagger UI) → **http://localhost:8000/docs**  
ReDoc → **http://localhost:8000/redoc**

#### FastAPI Backend – `requirements.txt`

```txt
fastapi==0.110.0
uvicorn[standard]==0.29.0
sqlalchemy==2.0.29
alembic==1.13.1
psycopg2-binary==2.9.9
pydantic==2.6.4
pydantic-settings==2.2.1
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.9
pandas==2.2.2
ortools==9.9.3963
celery==5.3.6
redis==5.0.3
python-dotenv==1.0.1
httpx==0.27.0
```

---

## 🔐 Environment Variables

Create a `.env` file in the `backend/` directory:

```env
# Application
APP_NAME="AI Timetable Management System"
APP_VERSION="1.0.0"
DEBUG=True
SECRET_KEY=your_super_secret_jwt_key_here_change_in_production

# Database
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/timetable_db

# Redis (for Celery background tasks)
REDIS_URL=redis://localhost:6379/0

# CORS Origins (frontend URL)
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000

# JWT
ACCESS_TOKEN_EXPIRE_MINUTES=60
ALGORITHM=HS256
```

For the frontend, create `.env.local` in the `Prototype/` directory:

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

---

## 📡 API Documentation

> Backend API endpoints (planned architecture):

### 📤 Upload Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/upload/csv/faculty` | Upload faculty data CSV |
| `POST` | `/api/v1/upload/csv/rooms` | Upload rooms data CSV |
| `POST` | `/api/v1/upload/csv/subjects` | Upload subjects data CSV |

### 📅 Timetable Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/timetable/generate` | Trigger AI timetable generation |
| `GET` | `/api/v1/timetable/{department}` | Get timetable for a department |
| `GET` | `/api/v1/timetable/faculty/{faculty_id}` | Get faculty-specific schedule |
| `PUT` | `/api/v1/timetable/swap` | Swap two class slots |
| `DELETE` | `/api/v1/timetable/{id}` | Delete a timetable entry |

### 👨‍🏫 Faculty Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/faculty/` | List all faculty members |
| `POST` | `/api/v1/faculty/` | Add a new faculty member |
| `PUT` | `/api/v1/faculty/{id}` | Update faculty details |
| `DELETE` | `/api/v1/faculty/{id}` | Remove a faculty member |

### 🏫 Room Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/rooms/` | List all rooms |
| `POST` | `/api/v1/rooms/` | Add a new room |
| `GET` | `/api/v1/rooms/availability` | Get room availability slots |

### 📊 Analytics Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/analytics/faculty-load` | Faculty workload distribution |
| `GET` | `/api/v1/analytics/room-utilization` | Room usage statistics |
| `GET` | `/api/v1/analytics/conflict-report` | List any detected conflicts |

### 🔐 Auth Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/register` | Register a new admin user |
| `POST` | `/api/v1/auth/login` | Login and get JWT token |
| `POST` | `/api/v1/auth/refresh` | Refresh access token |
| `GET` | `/api/v1/auth/me` | Get current user info |

---

## 🗺️ Application Routes (Frontend)

| Path | Component | Description |
|---|---|---|
| `/` | Dashboard | Main dashboard with overview |
| `/timetable` | Timetable | View/edit generated timetables |
| `/rooms` | Rooms | Room availability management |
| `/faculty` | Faculty | Faculty schedule & management |
| `/analytics` | Analytics | Charts, stats, and reports |

---

## 🖼️ Screenshots

> *Screenshots will be added after full UI implementation.*

| Dashboard | Timetable View |
|---|---|
| *Coming soon* | *Coming soon* |

| Faculty Manager | Analytics |
|---|---|
| *Coming soon* | *Coming soon* |

---

## 🤖 AI Scheduling Algorithm

The core of this system is its intelligent constraint-satisfaction engine:

### Constraints Handled
- ✅ No faculty double-booking (same time, different rooms)
- ✅ No room double-booking
- ✅ Minimum/maximum teaching hours per faculty per week
- ✅ Lab subjects require dedicated lab rooms
- ✅ No back-to-back heavy lab sessions
- ✅ Department-specific time slot preferences
- ✅ Lunch/break slot reservations

### Algorithm Flow

```
CSV Input Data
     ↓
Data Validation & Parsing (Pandas + Pydantic)
     ↓
Constraint Modeling (Google OR-Tools / PuLP)
     ↓
Conflict-Free Schedule Generation
     ↓
Optimization Pass (minimize gaps, balance load)
     ↓
Result Stored in Database (PostgreSQL)
     ↓
API Response → Frontend Timetable View
```

---

## 🗂️ CSV Input Format

### Faculty CSV (`faculty.csv`)

```csv
faculty_id,name,department,subjects,max_hours_per_week,available_days
F001,Dr. Sharma,CSE,"DBMS,OS,CN",18,"Mon,Tue,Wed,Thu,Fri"
F002,Prof. Mehta,IT,"Web Tech,Java",16,"Mon,Wed,Fri"
```

### Rooms CSV (`rooms.csv`)

```csv
room_id,room_name,capacity,type,building
R101,Room 101,60,Lecture,Block A
L201,Lab 201,30,Lab,Block B
```

### Subjects CSV (`subjects.csv`)

```csv
subject_id,name,department,semester,credits,hours_per_week,requires_lab
CS301,DBMS,CSE,3,4,3,false
CS302,DBMS Lab,CSE,3,2,2,true
```

---

## 🗺️ Roadmap

- [x] Project scaffolding with Vite + React
- [x] Premium MIUI-inspired Navbar
- [x] CSV Upload & Preview
- [x] Dark/Light theme toggle
- [x] Mobile responsive layout
- [ ] Complete Dashboard UI
- [ ] Timetable view & edit UI
- [ ] Room management UI
- [ ] Faculty management UI
- [ ] Analytics charts (Recharts / Chart.js)
- [ ] FastAPI backend setup
- [ ] PostgreSQL schema & migrations
- [ ] CSV ingestion API
- [ ] AI scheduling engine (OR-Tools)
- [ ] JWT Authentication
- [ ] Timetable export (PDF / Excel)
- [ ] Celery background task queue
- [ ] Docker Compose deployment
- [ ] CI/CD Pipeline (GitHub Actions)

---

## 🐳 Docker Setup *(Planned)*

```yaml
# docker-compose.yml
version: '3.9'
services:
  frontend:
    build: ./Prototype
    ports:
      - "5173:5173"

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
    env_file: ./backend/.env

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: timetable_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: yourpassword
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

Run with:
```bash
docker-compose up --build
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/my-feature`
3. **Commit** your changes: `git commit -m 'feat: add some feature'`
4. **Push** to the branch: `git push origin feature/my-feature`
5. **Open** a Pull Request

### Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Usage |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation update |
| `style:` | Code formatting |
| `refactor:` | Code restructuring |
| `test:` | Adding tests |
| `chore:` | Build/tooling changes |

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---


- [Google OR-Tools](https://developers.google.com/optimization) – constraint programming solver
- [Framer Motion](https://www.framer.com/motion/) – beautiful React animations
- [Lucide Icons](https://lucide.dev/) – clean, consistent icon set
- [Tailwind CSS](https://tailwindcss.com/) – rapid UI development

---

<div align="center">

**⭐ Star this repo if you found it helpful!**


</div>
