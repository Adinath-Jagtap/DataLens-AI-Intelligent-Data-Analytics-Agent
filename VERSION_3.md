# DataLens AI V3

Your personal AI data analyst for cleaning messy spreadsheets, building decision-ready dashboards, answering dataset questions, and exporting executive reports.

- Live web application: [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in)
- Repository index: [README.md](./README.md)
- Open-source archives: [V2 Local Flask App](./v2/VERSION_2.md) | [V1 Notebook](./v1/VERSION_1.md)

> Source notice: DataLens AI V3 is private, closed-source software. This page documents V3 user-facing capabilities, workflows, and deliverables without disclosing internal code, application mechanics, or system architecture.

---

## Why V3 was rebuilt from scratch

DataLens AI started as a single Jupyter notebook in V1 and grew into a self-hosted web app in V2. Working with real spreadsheets exposed two common failure points in automated analytics tools:

1. Silent over-cleaning often corrupts real data, such as filling missing state names with a neighboring region or deleting genuine high-value transactions as outliers.
2. Generic auto-charts often repeat the same breakdown across multiple cards without explaining what a number means or what decision follows from it.

DataLens AI V3 is a full ground-up release built to solve both problems while giving teams one workspace for cleaning verification, visual reporting, dataset Q&A, and BI handoff.

---

## User journey from upload to report

1. Upload any raw CSV or Excel spreadsheet in the workspace.
2. Review the automated cleanup summary in the **Data Report**, inspect flagged columns or sample rows, and confirm, edit, or exclude questionable records.
3. Explore the **Dashboard**, featuring priority KPI summary cards and distinct visual charts matched to your columns, complete with plain-English metric notes.
4. Ask follow-up questions in **Chat with Data** to verify totals, slice segments, or inspect specific patterns.
5. Export finalized files (CSV, formatted Excel, PDF, Power BI, or Tableau) or generate a read-only share link for stakeholders.

---

## Detailed feature overview

### 1. Guided spreadsheet hygiene and interactive Data Report

Most spreadsheets arrive with blank cells, mixed date formats, stray placeholders, duplicate records, or formatting typos across names, emails, regions, and numeric columns. DataLens AI V3 handles routine cleanup while keeping human judgment in charge of ambiguous edge cases.

- Compare raw input health directly against cleaned output quality in one view.
- See exact counts for missing values, duplicate entries, and flagged columns before relying on downstream charts.
- Open flagged issues to inspect affected sample rows, edit cells directly in place, confirm valid edge values so they stay untouched, or drop broken records cleanly.
- Preserve missing factual fields as unprovided instead of inventing synthetic values that skew geographic or category totals.

### 2. Decision-oriented dashboards with business context

V3 organizes every dataset into executive KPIs paired with distinct visual views.

- High-priority KPI cards surface core metrics (totals, counts, averages, top segments, or coverage rates) at the top of the report.
- Diverse chart views cover time trends, category comparisons, rankings, distributions, and breakdowns tailored to the columns present in the sheet.
- Every KPI card and chart includes an accessible explanation note describing why the metric is relevant, what it highlights, and what action or business check it supports.
- Financial and revenue reports support quick USD and INR currency display switching directly inside the workspace.

### 3. Plain-English dataset Q&A ("Chat with Data")

Once your dataset is prepared, you can ask follow-up questions in plain English inside the workspace without switching to spreadsheet formulas or scripts.

- Verify specific subtotals, top-performing segments, period-over-period shifts, or outlier counts on demand.
- Ask focused follow-up questions starting from any insight or chart card you want to investigate further.

### 4. Multi-format exports and BI handoff

Every team works in different downstream tools, so V3 exports both clean tabular data and presentation-ready deliverables.

| Deliverable | Best used for |
| :--- | :--- |
| Cleaned CSV | Fast import into CRMs, scripts, databases, and downstream pipelines |
| Formatted Excel (`.xlsx`) | Sharing tidy tables with styled headers and readable columns across operations teams |
| Executive PDF report | Sending management summaries with overview stats and charts ready for meetings |
| Power BI export | Bringing prepared data into Power BI Desktop for custom enterprise reporting |
| Tableau export | Moving directly into Tableau workbooks with clean, consistent fields |

### 5. Public read-only dashboard links and mobile review

When you want teammates, clients, or leadership to review findings, you can generate a clean shareable link directly from your analysis.

- Viewers open interactive charts, KPIs, and data quality highlights in their browser without needing an account.
- Layouts adapt cleanly across desktop, tablet, and mobile viewports for on-the-go review.

---

## Comparison: V1 vs. V2 vs. V3

| Capability | V1 (Notebook) | V2 (Flask Archive) | V3 (Live Production) |
| :--- | :--- | :--- | :--- |
| Access model | Jupyter / Colab notebook | Local Flask app (deployment removed) | Hosted web platform |
| Target user | Technical users comfortable running Python cells | Developers self-hosting a local/Render server | Analysts, founders, ops, and business teams |
| Cleaning workflow | Scripted notebook cells with percentile capping | Automatic pass-through cleaning on upload | Automated cleanup plus interactive Data Report row review |
| Outlier and anomaly control | Automatic numeric capping | Static warning notes | Interactive inspect, edit inline, keep real data, or drop controls |
| Dashboard experience | Generated notebook plots | Fixed chart tabs with basic HTML profile | KPI cards, varied chart perspectives, and metric explanation notes |
| Currency options | None | Fixed formatting | Live USD and INR display toggle |
| Export options | Inline notebook outputs | CSV, Excel, JSON, Parquet, PDF | Cleaned CSV, formatted `.xlsx`, PDF reports, Power BI, Tableau |
| External sharing | Export files manually | Password-protected Flask share URL | Browser-ready public dashboard links across devices |
| Source availability | Open source ([v1/](./v1/VERSION_1.md)) | Open source ([v2/](./v2/VERSION_2.md)) | Private |

---

## Common use cases

### Lead lists and CRM hygiene
Clean signup sheets containing misspelled city names, malformed email domains, mixed phone formats, and test entries before importing contacts into sales workflows or running regional outreach.

### Sales and revenue reporting
Track monthly order trends, compare category contribution, identify concentration risk across top regions or SKUs, switch between USD and INR views, and export executive PDFs for weekly reviews.

### Operations and user growth analysis
Audit onboarding cohorts over time, measure regional coverage accurately without distorted null-filling, and share read-only status dashboards with leadership.

### Finance and inventory anomaly checks
Spot unusual spikes, negative numbers, or duplicate invoice/order lines through the Data Report before finalizing monthly numbers.

---

## Frequently asked questions

### Why is V3 source code not in this repository?
V1 and V2 remain open-source here so students, developers, and reviewers can read the early prototypes and see how the project began. V3 is a live commercial-grade platform whose application code and internal methods remain proprietary.

### Does V3 silently delete unusual rows or invent missing locations?
No. Questionable patterns and edge cases are surfaced in the Data Report with sample rows so the person who knows the business context decides whether to keep real data, edit entries, or drop bad rows.

### What files can I upload and export?
You can upload standard CSV and Excel spreadsheets, inspect and clean them inside the browser, and export cleaned CSV, formatted Excel (`.xlsx`), PDF reports, Power BI packages, and Tableau outputs.

### Do people viewing a shared dashboard need to sign up?
No. Any valid read-only share link opens directly in the viewer's browser so clients and managers can inspect KPIs, charts, and quality summaries immediately.

---

## Creators and backing

Founded by Adinath Jagtap and Prajwal Zolage, backed by [SyntaxSyndicate](https://syntaxsyndicate.co.in).

Try DataLens AI V3 at [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in).
