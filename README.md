# DataLens AI

DataLens AI is an AI data analytics platform built to take messy CSV and Excel files from raw spreadsheets to cleaned tables, interactive dashboards, dataset Q&A, and ready-to-share reports.

Live platform: [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in)
Full V3 feature guide: [VERSION_3.md](./VERSION_3.md)

## Version history and release scope

This repository tracks the evolution of DataLens AI across three major releases. V1 and V2 are included here in full as open-source archives, while V3 is a hosted production release whose source code remains private.

| Version | Format | Primary focus | Source availability | Details |
| :--- | :--- | :--- | :--- | :--- |
| V3 | Hosted web platform | Guided data cleaning, executive dashboards, BI exports, and share links | Private (product docs only) | [VERSION_3.md](./VERSION_3.md) |
| V2 | Self-hosted Flask web app | Multi-user workspace, MongoDB persistence, OAuth login, PDF/data exports | Open source in `v2/` | [v2/README.md](./v2/README.md) |
| V1 | Google Colab / Jupyter notebook | Automated notebook pipeline with Gemini charts and baseline reports | Open source in `v1/` | [v1/README.md](./v1/README.md) |

## Repository layout

```text
DataLens-AI-Intelligent-Data-Analytics-Agent/
├── README.md                  # Repository overview and version directory
├── VERSION_3.md               # Public feature and workflow guide for DataLens AI V3
├── LICENSE                    # MIT license for archived V1/V2 code
├── v1/
│   ├── README.md              # V1 notebook setup and architecture notes
│   └── DataLens_AI_V1.ipynb   # Original capstone Jupyter notebook
└── v2/
    ├── README.md              # V2 full-stack setup, architecture, and routes
    ├── .env.example           # Required and optional environment variables
    ├── .python-version        # Python runtime pin (3.11.9)
    ├── render.yaml            # Legacy Render deployment specification
    ├── requirements.txt       # Python dependencies for V2
    ├── run.py                 # Flask entry point
    └── app/                   # V2 Flask blueprints, services, templates, and CSS
```

## What DataLens AI V3 offers

V3 replaces manual spreadsheet cleanup and repetitive chart building with an end-to-end analyst workspace accessible directly in the browser. For full details without proprietary implementation specifics, see [VERSION_3.md](./VERSION_3.md).

- Automated spreadsheet hygiene paired with an interactive Data Report where analysts review flagged issues, inspect sample rows, edit cells, or drop bad records before saving outputs.
- Priority KPI summary cards alongside varied visualizations tailored to each dataset's columns, with plain-English notes explaining what each visual measures and which business decision it informs.
- Natural-language Q&A ("Chat with Data") grounded in the uploaded file so teams can verify figures, compare segments, or slice metrics on demand.
- Exports prepared for both technical and non-technical stakeholders, covering cleaned CSV and formatted Excel (`.xlsx`), PDF reports, Power BI, and Tableau.
- Read-only browser share links and currency display toggles (USD and INR) for sharing findings across clients and leadership teams.

## Exploring V1 and V2 locally

If you want to study the open-source evolution or run an earlier release yourself, start with the version-specific guides inside the archive folders:

- Open [v1/README.md](./v1/README.md) to run the Gemini-powered Jupyter notebook in Colab or local Jupyter.
- Open [v2/README.md](./v2/README.md) to deploy or run the self-hosted Flask, MongoDB, and Groq application using Python 3.11.

## License and intellectual property

Open-source files inside `v1/` and `v2/` are licensed under the MIT License in [LICENSE](./LICENSE). DataLens AI V3 is proprietary software and no V3 application code or internal system specifications are published in this repository.

## Creators and backing

Founded by Adinath Jagtap and Prajwal Zolage, backed by [SyntaxSyndicate](https://syntaxsyndicate.co.in).
