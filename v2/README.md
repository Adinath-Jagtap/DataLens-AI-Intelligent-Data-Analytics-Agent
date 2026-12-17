# DataLens AI V2 (Open-Source Web App Archive)

This directory contains the open-source V2 release of DataLens AI, a full-stack Flask and MongoDB web application that replaced the V1 notebook with browser-based uploads, interactive dashboards, statistical profiling, dataset chat, and multi-format downloads.

- Active production release (V3): [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in) ([Read VERSION_3.md](../VERSION_3.md))
- Previous notebook prototype (V1): [v1/README.md](../v1/README.md)
- Legacy Render deployment link (archived V2): [datalens-ai-intelligent-data-analytics.onrender.com](https://datalens-ai-intelligent-data-analytics.onrender.com)

> Deployment note: `render.yaml` lives inside this `v2/` folder. If you deploy V2 on Render from this repository, set the service **Root Directory** to `v2`.

---

## System architecture

V2 separates ingestion, LLM prompting, sandboxed query evaluation, profiling, and chart generation inside `v2/app/`:

```mermaid
graph TD
    A[Client Browser] -->|Upload CSV/Excel| B(Flask Server - app/main/routes.py)
    B -->|Parse & Clean| C{Pandas Engine - data_service.py}
    C -->|Statistical Summary| D[Groq Llama 3.3 70B - ai_service.py]
    C -->|HTML Profile| E[YData Profiling - profile_service.py]
    C -->|Role Detection| F[Dashboard Builder - dashboard_service.py]
    D -->|JSON Insights & Quality Score| B
    B -->|Store Session| G[(MongoDB)]
    B -->|Render Plotly.js + Matplotlib/Seaborn| A

    A -->|Natural Language Question| B
    B -->|Prompt with Dataset Summary| D
    D -->|Generated Python Snippet| H[Sandboxed Executor - code_executor.py]
    H -->|Captured Result| B
    B -->|SSE / JSON Chat Reply| A
```

---

## Capabilities in V2

### Dataset upload and quality overview
- Accepts `.csv`, `.xls`, and `.xlsx` uploads up to `MAX_UPLOAD_MB` (defaults to `50` MB).
- Parses uploaded spreadsheets via temporary file handling (`tempfile.NamedTemporaryFile`), immediately unlinks temporary files after processing, and stores parsed summaries and cleaned rows in MongoDB.
- Prompts Groq (`llama-3.3-70b-versatile`) for structured key insights, a `0` to `100` dataset quality score, dataset classification, and recommended cleaning steps.

### Interactive dashboards and profiling
- Automatically maps columns into semantic roles (`date`, `sales`, `quantity`, `product`, `region`, `id`) via `dashboard_service.py` and renders browser visuals with Plotly.js (`2.27.0`) alongside server-rendered Matplotlib and Seaborn charts.
- Generates standalone HTML statistical reports via `ydata-profiling` (missing-value bars, Pearson/Spearman/Cramer correlations), switching automatically to lightweight `minimal` mode above 30 columns.

### Conversational chat with sandboxed Python execution
- Translates user questions through Groq into pandas code snippets executed against `cleaned_rows` inside `code_executor.py` using restricted `_SAFE_BUILTINS` (blocking file I/O, imports, `exec`, and `eval`).
- Supports both standard chat responses and Server-Sent Events (SSE) streaming via `/analysis/<analysis_id>/chat/stream`.

### Exports, auth, and sharing
- Exports cleaned rows and reports in five formats (`export_service.py`): CSV, styled Excel (`.xlsx` via `openpyxl`), JSON, Parquet (`pyarrow`), and PDF executive summaries (`reportlab`).
- Handles email/password registration (`bcrypt` hashing + `Flask-Login`) as well as Google and GitHub OAuth via `Flask-Dance` (with `ProxyFix` configured for reverse-proxy HTTPS).
- Generates public `/s/<token>` read-only share links with optional custom password protection.
- Provides a basic user management view at `/admin` restricted by `ADMIN_EMAIL`.

---

## Directory layout (`v2/`)

```text
v2/
├── README.md                  # V2 technical and local setup guide
├── .env.example               # Template for required and optional environment variables
├── .python-version            # Python 3.11.9
├── render.yaml                # Render web service blueprint
├── requirements.txt           # Pinned Python dependencies
├── run.py                     # WSGI and local development entry point
└── app/
    ├── __init__.py            # App factory, ProxyFix, MongoDB indexes, OAuth blueprints
    ├── config.py              # Environment configuration loader
    ├── models.py              # MongoDB user and analysis helpers
    ├── auth/
    │   └── routes.py          # Login, register, logout, Google and GitHub OAuth callbacks
    ├── main/
    │   └── routes.py          # Upload, dashboard, chat/SSE, profile, export, sharing, admin
    ├── services/
    │   ├── ai_service.py      # Groq Llama 3.3 prompting
    │   ├── code_executor.py   # Restricted-builtin pandas execution helper
    │   ├── dashboard_service.py
    │   ├── data_service.py
    │   ├── export_service.py  # CSV, Excel, JSON, Parquet, PDF generators
    │   └── profile_service.py # YData-Profiling HTML builder
    ├── static/css/
    │   └── style.css
    └── templates/             # Jinja2 HTML views (landing, auth, workspace, shared, admin)
```

---

## Local setup

### Prerequisites
- Python `3.11` (see `.python-version`)
- MongoDB (local instance or MongoDB Atlas connection URI)
- Groq API key ([console.groq.com](https://console.groq.com))

### Installation

1. Navigate to the `v2/` folder inside the cloned repository:
   ```bash
   cd DataLens-AI-Intelligent-Data-Analytics-Agent/v2
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```
   On Windows PowerShell:
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and fill in your values:
   ```bash
   cp .env.example .env
   ```
   Required variables: `FLASK_SECRET_KEY`, `MONGO_URI`, `GROQ_API_KEY`. Optional variables cover `ADMIN_EMAIL`, upload/profile row limits, and Google/GitHub OAuth credentials.

5. Start the Flask server:
   ```bash
   python run.py
   ```
   Open `http://127.0.0.1:5000` in your browser. For production WSGI serving, `render.yaml` runs:
   ```bash
   gunicorn -w 1 --threads 4 -b 0.0.0.0:$PORT run:app
   ```

---

## Route reference

| Blueprint | Endpoint | Purpose |
| :--- | :--- | :--- |
| `auth` | `/register`, `/login`, `/logout` | Account creation and session management |
| `auth` | `/login/google`, `/oauth/google/callback` | Google OAuth via Flask-Dance |
| `auth` | `/login/github`, `/oauth/github/callback` | GitHub OAuth via Flask-Dance |
| `main` | `/`, `/home`, `/upload` | Landing page, dashboard home, dataset ingestion |
| `main` | `/analysis/<id>`, `/analysis/<id>/dashboard` | Summary report and interactive Plotly workspace |
| `main` | `/analysis/<id>/profile`, `/profile/download` | Standalone YData-Profiling HTML view and download |
| `main` | `/analysis/<id>/chat`, `/chat/stream`, `/chat/clear` | Dataset Q&A chat and SSE streaming |
| `main` | `/analysis/<id>/export` (+ `/excel`, `/json`, `/parquet`, `/pdf`) | Cleaned data and PDF report downloads |
| `main` | `/analysis/<id>/share`, `/share/password`, `/s/<token>` | Toggle and lock read-only public analysis URLs |
| `main` | `/profile`, `/history`, `/analysis/<id>/delete` | Account stats and saved analyses |
| `main` | `/admin`, `/admin/delete-user/<user_id>` | Admin management views |

## Creators

Built by Adinath Jagtap and Prajwal Zolage. Back to [repository root](../README.md).
