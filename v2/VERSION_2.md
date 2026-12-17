# DataLens AI V2 (Archived Local Web App)

This directory holds the open-source V2 Flask and MongoDB web application. **V2 deployment has been retired and there is no live V2 URL.** For the current hosted product, visit [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in) or read [VERSION_3.md](../VERSION_3.md).

- Repository index: [README.md](../README.md)
- Previous notebook prototype: [v1/VERSION_1.md](../v1/VERSION_1.md)
- Live V3 platform: [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in)

---

## Architecture overview

All V2 code lives inside `v2/app/` and runs locally against MongoDB and the Groq API:

```mermaid
graph TD
    A[Local Browser] -->|Upload CSV/Excel| B(Flask Server - app/main/routes.py)
    B -->|Parse & Clean| C{Pandas Engine - data_service.py}
    C -->|Dataset Summary| D[Groq Llama 3.3 70B - ai_service.py]
    C -->|HTML Profile| E[YData Profiling - profile_service.py]
    C -->|Column Detection| F[Dashboard Builder - dashboard_service.py]
    D -->|JSON Insights & Score| B
    B -->|Save Session| G[(MongoDB)]
    B -->|Render Plotly.js + Matplotlib/Seaborn| A

    A -->|Natural Language Query| B
    B -->|Prompt Summary| D
    D -->|Generated Python| H[Sandboxed Executor - code_executor.py]
    H -->|Result| B
    B -->|SSE / JSON Reply| A
```

---

## Implemented V2 features

### Dataset ingestion and profiling
- Accepts `.csv`, `.xls`, and `.xlsx` uploads up to `MAX_UPLOAD_MB` (default `50` MB) via `tempfile.NamedTemporaryFile`, unlinking temporary files after parsing.
- Calls Groq (`llama-3.3-70b-versatile`) in `ai_service.py` to generate key findings, a `0` to `100` quality score, dataset category, and suggested cleaning steps.
- Builds standalone HTML profiles using `ydata-profiling` (`profile_service.py`), switching automatically to `minimal` mode when a file exceeds 30 columns.

### Dashboards and exports
- Maps detected columns (`date`, `sales`, `quantity`, `product`, `region`, `id`) in `dashboard_service.py` and displays Plotly.js (`2.27.0`) browser charts alongside Matplotlib and Seaborn PNG charts.
- Exports processed rows and summaries in five formats (`export_service.py`): CSV, Excel (`.xlsx` via `openpyxl`), JSON, Parquet (`pyarrow`), and PDF (`reportlab`).

### Chat Q&A, authentication, and local sharing
- Translates natural-language questions through Groq into pandas snippets evaluated inside `code_executor.py` using `_SAFE_BUILTINS` (blocking file I/O, imports, `exec`, and `eval`), with SSE streaming at `/analysis/<analysis_id>/chat/stream`.
- Supports email/password accounts (`bcrypt` + `Flask-Login`), optional Google and GitHub OAuth (`Flask-Dance`), and password-lockable read-only `/s/<token>` views inside the local instance.

---

## Files in `v2/`

```text
v2/
├── VERSION_2.md               # V2 architecture, routes, and local setup guide
├── .env.example               # Environment variable template
├── .python-version            # Python 3.11.9
├── requirements.txt           # Pinned Python dependencies
├── run.py                     # Local Flask server entry point
└── app/
    ├── __init__.py            # App factory, MongoDB indexes, OAuth blueprints
    ├── config.py              # Environment config loader
    ├── models.py              # MongoDB helpers
    ├── auth/routes.py         # Login, registration, OAuth callbacks
    ├── main/routes.py         # Upload, dashboard, chat, profile, export, sharing, admin
    ├── services/
    │   ├── ai_service.py
    │   ├── code_executor.py
    │   ├── dashboard_service.py
    │   ├── data_service.py
    │   ├── export_service.py
    │   └── profile_service.py
    ├── static/css/style.css
    └── templates/             # Jinja2 views
```

---

## Running V2 locally (no live deployment)

### Prerequisites
- Python `3.11` (see `.python-version`)
- Local MongoDB instance or MongoDB connection URI
- Groq API key

### Steps

1. Move into the `v2/` directory:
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

3. Install Python packages:
   ```bash
   pip install -r requirements.txt
   ```

4. Create `.env` from `.env.example` and populate required keys:
   ```bash
   cp .env.example .env
   ```
   Required: `FLASK_SECRET_KEY`, `MONGO_URI`, `GROQ_API_KEY`. Optional: `ADMIN_EMAIL`, `MAX_UPLOAD_MB`, `PROFILE_MAX_ROWS`, and Google/GitHub OAuth credentials.

5. Launch locally:
   ```bash
   python run.py
   ```
   Visit `http://127.0.0.1:5000` in your browser.

---

## Route reference

| Blueprint | Endpoint | Purpose |
| :--- | :--- | :--- |
| `auth` | `/register`, `/login`, `/logout` | User accounts and sessions |
| `auth` | `/login/google`, `/oauth/google/callback` | Google OAuth via Flask-Dance |
| `auth` | `/login/github`, `/oauth/github/callback` | GitHub OAuth via Flask-Dance |
| `main` | `/`, `/home`, `/upload` | Landing page, home view, and file upload |
| `main` | `/analysis/<id>`, `/analysis/<id>/dashboard` | Summary report and Plotly dashboard |
| `main` | `/analysis/<id>/profile`, `/profile/download` | YData-Profiling HTML view and download |
| `main` | `/analysis/<id>/chat`, `/chat/stream`, `/chat/clear` | Dataset chat and SSE stream |
| `main` | `/analysis/<id>/export` (+ `/excel`, `/json`, `/parquet`, `/pdf`) | Data and PDF downloads |
| `main` | `/analysis/<id>/share`, `/share/password`, `/s/<token>` | Toggle and view shared analysis URLs |
| `main` | `/profile`, `/history`, `/analysis/<id>/delete` | Account stats and saved analyses |
| `main` | `/admin`, `/admin/delete-user/<user_id>` | User management restricted to `ADMIN_EMAIL` |

## Creators

Built by Adinath Jagtap and Prajwal Zolage. Back to [README.md](../README.md).
