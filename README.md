# CaseMap AI

CaseMap AI is an experimental LegalTech project that explores how unstructured case descriptions and supporting documents can be organized into a structured case view.

The backend accepts text and uploaded files for analysis, and returns structured information such as legal category, involved actors, claims, risk indicators and timeline events. The project is intended as a legal-information and case-organization aid—not as a replacement for a qualified lawyer.

> **Important:** This project does not provide legal advice. AI-generated classifications and suggested next steps can be incomplete or incorrect and must be checked by a qualified professional.

## Current workflow

- Submit a case description for analysis
- Upload supporting files for text extraction and analysis
- Organize extracted actors, claims and timeline events
- Retrieve relevant context through the project's embedding and vector-search components
- Store and manage cases through authenticated API routes

The repository is under active development; the exact behaviour depends on the configured language model and local services.

## Architecture and stack

| Component | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript |
| UI | Tailwind CSS, Radix UI, Zustand, React Query |
| Backend API | Python, FastAPI, Pydantic |
| Persistence | SQLAlchemy (async), PostgreSQL |
| Retrieval | Sentence Transformers, FAISS |
| LLM providers | Ollama or OpenAI-compatible API |
| File processing | pypdf, python-docx |
| API safeguards | JWT authentication, request logging, rate limiting |

## Repository structure

```text
CaseMap-AI/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── ai/
│   │   ├── config/
│   │   ├── database/
│   │   ├── models/
│   │   └── services/
│   └── requirements.txt
└── frontend/
    ├── app/
    ├── components/
    └── package.json
```

## Run locally

### Prerequisites

- Python 3.11 or a compatible version
- Node.js and npm
- PostgreSQL
- An LLM provider: Ollama locally or an OpenAI-compatible API

### 1. Backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the settings used by `app/config/settings.py` in a local `.env` file. At minimum, provide a database URL and a strong `JWT_SECRET_KEY`. Configure the selected LLM provider and its endpoint or API key as needed.

Start the API from the `backend/` directory:

```bash
uvicorn app.main:app --reload
```

The interactive API documentation is exposed at `/api/v1/docs`.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Next.js (normally `http://localhost:3000`). Configure the frontend API endpoint to match the backend environment.

## Responsible use

- Do not treat AI output as legal advice or a guaranteed interpretation of law.
- Review all generated timelines, classifications and suggested steps.
- Do not upload confidential case documents to an untrusted or public deployment.
- Keep database credentials and API keys outside version control.

## Project status

Prototype / active development. Setup, provider support and application workflows may evolve as the project progresses.
