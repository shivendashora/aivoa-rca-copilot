# AIVOA RCA Copilot

An AI copilot for pharmaceutical Quality Assurance teams. Instead of typing a long QMS complaint form field by field, the investigator describes the incident in plain language, or uploads the complaint email or PDF, and the copilot fills in the form. Further messages correct or add details, and only the affected fields are updated.

![AIVOA RCA Copilot screen](docs/screenshot.png)

## What it does

- **Chat-to-form filling.** A split screen shows the QMS form (60%) next to the copilot chat (40%). Messages go over a WebSocket. The copilot fills every field the input supports and lists the important fields that are still missing.
- **Incremental edits.** Once the form is partly filled, new messages are treated as corrections. The LLM returns only the fields that change, and the UI highlights them.
- **Document extraction.** Drag and drop a complaint as a PDF (`pdfplumber`), an email (`.eml`) or a text file. Its text is extracted and used to fill the form.
- **Safe AI output.** The model uses JSON mode. Values are checked against the form's real field names, and the model is told never to invent batch numbers, dates, names or quantities. Fields that need reasoning are written by the AI: severity, suggested next action, initial risk assessment and a formal QMS summary.
- **Dynamic, database-driven forms.** Form definitions and field types (text, textarea, dropdown, date) are stored in PostgreSQL. Each user's draft values are saved there too, so the database, not the browser, is the source of truth. A default "Log Customer Complaint" form (API & FDF QA module) is seeded on startup.
- **Secure authentication.** JWT access tokens with refresh tokens in an httpOnly, SameSite=strict cookie. Argon2 password hashing, token revocation on logout, role-based users (admin, investigator, reviewer), and automatic token refresh in the frontend when the access token expires.
- **Investigation data model.** Investigations hold deviation details, 5 Whys / fishbone (6M) analysis, root causes and missing evidence. Corrective and preventive (CAPA) actions are linked to each investigation.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, Redux Toolkit, React Router, Axios, react-dropzone |
| Backend | Python, FastAPI, WebSockets, Pydantic |
| AI | LangGraph (router → log / edit / extract nodes), LangChain, Groq (Llama 3.3 70B) |
| Database | PostgreSQL, SQLAlchemy (async, asyncpg), Alembic |
| Auth | JWT (python-jose), Argon2 (pwdlib), httpOnly refresh cookies |

## Architecture

```
React (form + copilot chat) ──WebSocket / REST──▶ FastAPI
                                                   │
                                   LangGraph: router ─┬─ log_rca          (new incident → fill form)
                                                      ├─ edit_rca         (correction → changed fields only)
                                                      └─ extract_document (PDF / email → fill form)
                                                   │
                                               Groq LLM (JSON mode)
                                                   │
                                               PostgreSQL (users, forms, fields, values, chats, investigations, CAPA)
```

## Running locally

### Backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env    # set GROQ_API_KEY, DATABASE_URL, SECRET_KEY
cd app && uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev             # http://localhost:5173
```

## Roadmap

- Commit a completed form to the QMS as an investigation (POST/PUT endpoints)
- Generate 5 Whys / fishbone analysis and CAPA suggestions with AI
