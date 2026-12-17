# DataLens AI

DataLens AI is an AI data analytics platform that turns raw CSV and Excel spreadsheets into cleaned datasets, dashboards, dataset Q&A, and shareable reports.

Try the live V3 platform: [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in)

---

## Versions

| Version | Format | Live URL | Source code | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| V3 (Current) | Hosted web application | [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in) | Private | [VERSION_3.md](./VERSION_3.md) |
| V2 (Archived) | Self-hosted Flask app (local run) | Not hosted (removed) | Open source in `v2/` | [v2/VERSION_2.md](./v2/VERSION_2.md) |
| V1 (Archived) | Jupyter / Colab notebook | Not hosted | Open source in `v1/` | [v1/VERSION_1.md](./v1/VERSION_1.md) |

---

## Repository structure

```text
DataLens-AI-Intelligent-Data-Analytics-Agent/
├── README.md                  # Repository overview and version index
├── VERSION_3.md               # Public feature guide for V3 (no V3 code or internals)
├── LICENSE                    # MIT license for v1/ and v2/ archives only
├── v1/
│   ├── VERSION_1.md           # V1 notebook setup and cell walkthrough
│   └── DataLens_AI_V1.ipynb   # Original capstone Jupyter notebook
└── v2/
    ├── VERSION_2.md           # V2 Flask local setup, architecture, and routes
    ├── .env.example           # Local environment variable template
    ├── .python-version        # Python runtime pin (3.11.9)
    ├── requirements.txt       # Python dependencies for V2
    ├── run.py                 # Local Flask server entry point
    └── app/                   # V2 Flask blueprints, services, templates, and styles
```

---

## Which file to read

- Read [VERSION_3.md](./VERSION_3.md) to see what the active production release can do and visit the live platform at [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in).
- Read [v2/VERSION_2.md](./v2/VERSION_2.md) if you want to inspect or run the archived Flask web app locally.
- Read [v1/VERSION_1.md](./v1/VERSION_1.md) if you want to open the original Jupyter notebook prototype.

---

## License and creators

Open-source files inside `v1/` and `v2/` are licensed under the MIT License in [LICENSE](./LICENSE). DataLens AI V3 is proprietary software and is not distributed in this repository.

Founded by Adinath Jagtap and Prajwal Zolage, backed by [SyntaxSyndicate](https://syntaxsyndicate.co.in).
