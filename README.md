# 🎯 AI Wellness & Goal-Planning Platform

A full-stack, AI-powered platform that helps users set personal wellness goals and turns them into actionable, adaptive roadmaps. An LLM agent breaks each goal into a structured plan of tasks, chats with the user for guidance, and **automatically re-plans** when the user falls behind or their circumstances change.

Built as a team project for **CSCI 5308 – Advanced Software Development** at Dalhousie University, with a strong focus on clean architecture, design patterns, automated testing, and CI/CD.

---

## ✨ Features

- 🔐 **Complete authentication** — registration, email verification, login/logout, JWT sessions with token blacklisting, and full password-reset flow.
- 🧭 **Guided onboarding** — collects user context to personalize plans.
- 🎯 **Goal & roadmap generation** — an **LLM agent (LangGraph)** decomposes a goal into categories, tasks, and a time-boxed roadmap.
- 💬 **AI coaching chat** — contextual, goal- and task-aware conversational assistant.
- 🔄 **Adaptive re-planning** — detects when a user is off-track and regenerates the plan automatically.
- 🔔 **Smart notifications & reminders** — keeps users engaged with their goals.
- 📊 **Dashboard** — track goals, tasks, and progress at a glance.

---

## 🛠️ Tech Stack

### Backend
![Python](https://img.shields.io/badge/Python-3.11+-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

- **FastAPI** REST API · **SQLAlchemy** ORM · **Alembic** migrations · **MySQL 8** (SQLite for tests)
- **JWT** auth (PyJWT / python-jose) · **bcrypt / passlib** hashing
- **Agentic AI**: **LangGraph** workflows + **Google Gemini** / **OpenRouter** LLMs + **Serper** web search
- **loguru** logging · **pytest** (200+ tests) · **ruff** linting · **uv** package manager

### Frontend
![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)

- **React 19** · **Vite 7** · **React Router 7** · **axios**
- **Vitest** + **React Testing Library** for component & hook tests

### DevOps
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

- **Docker** + **Docker Compose** (API · MySQL · nginx-served frontend)
- **GitLab CI/CD** pipeline · deployed on **AWS EC2**

---

## 🏗️ Architecture

The backend follows a **Clean / Layered Architecture** with well-known design patterns to keep business logic decoupled and testable:

| Layer | Responsibility | Pattern |
|-------|----------------|---------|
| `routers/` | Lean HTTP controllers | Dependency Injection (FastAPI `Depends`) |
| `services/` | Business logic & orchestration | Service Layer |
| `repositories/` | Database CRUD | Repository Pattern |
| `schemas/` | Request/response validation | DTO (Pydantic) |
| `models/` | Database entities | SQLAlchemy ORM |
| `workflows/`, `replan/`, `chat/` | LLM agent flows | LangGraph state machines |
| `core/` | DB session, config, logging | Singleton |

The codebase is organized **feature-first** (`auth`, `goals`, `chat`, `replan`, `notifications`, `onboarding`, `health`), each with its own router, service, and tests.

```
group02/
├── backend/            # FastAPI application
│   ├── auth/           # register, login, logout, verify email, password reset
│   ├── goals/          # goals, categories, tasks, roadmap, progress
│   ├── chat/           # AI coaching chat
│   ├── replan/         # off-track detection + LLM re-planning
│   ├── workflows/      # LangGraph goal-creation & replan workflows
│   ├── notifications/  # reminders & notification service
│   ├── onboarding/     # user onboarding
│   ├── core/           # db session, config, logging (Singletons)
│   ├── alembic/        # database migrations
│   └── tests/          # pytest suite
├── frontend/           # React + Vite SPA
│   └── src/
│       ├── pages/      # Login, Register, Dashboard, Roadmap, Chat, ...
│       ├── components/ # Navbar, ChatDrawer, NotificationBell, ...
│       ├── contexts/   # AuthContext
│       ├── hooks/      # useChat, useAuth, ...
│       └── services/   # API clients (axios)
├── docker-compose.yml  # api + MySQL + frontend
└── .gitlab-ci.yml      # CI/CD pipeline
```

---

## 🚀 Getting Started

### Option A — Docker (recommended)

Spins up the API, MySQL, and the frontend together:

```bash
docker-compose up --build
```

- Frontend: http://localhost
- API + Swagger docs: http://localhost:8000/docs

### Option B — Run services manually

**Backend** (requires [`uv`](https://astral.sh/uv)):

```bash
cd backend
uv sync
uv run alembic upgrade head          # apply DB migrations
uv run uvicorn main:app --reload     # http://127.0.0.1:8000/docs
```

**Frontend** (requires Node 18+):

```bash
cd frontend
npm install
npm run dev                          # http://localhost:5173
```

---

## ⚙️ Configuration

Create the environment files from the examples and fill in your own values.

**`backend/.env`**

```env
GOOGLE_API_KEY=your-gemini-api-key
OPENROUTER_API_KEY=your-openrouter-api-key
SERPER_API_KEY=your-serper-api-key
LLM_MODEL=your-model-name
```

**`frontend/.env`**

```env
VITE_API_BASE_URL=http://localhost:8000
```

Backend app settings (DB URL, SMTP, JWT secret) live in `backend/config/config.ini` — copy `backend/config/config.ini.example` to `config.ini` and edit:

```ini
[database]
url = sqlite:///./backend.db

[email]
smtp_server = smtp.gmail.com
smtp_port = 587
smtp_user = your-email@gmail.com
smtp_password = your-app-password

[oauth2]
secret_key = your-very-secret-key

[logging]
level = INFO
file_path = logs/backend.log
```

> ⚠️ Never commit real secrets. `.env` and `config.ini` are git-ignored.

---

## 🧪 Testing

**Backend** — pytest with an isolated in-memory SQLite DB:

```bash
cd backend
uv run pytest
```

**Frontend** — Vitest + React Testing Library:

```bash
cd frontend
npm test
```

---

## 👥 Team

Developed by **Group 02** for CSCI 5308 (Advanced Software Development), Dalhousie University.

---

## 📄 License

This project was created for academic purposes. Please contact the authors before reuse.
