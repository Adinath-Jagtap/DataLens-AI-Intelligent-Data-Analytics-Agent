# DataLens AI V1 (Notebook Prototype Archive)

This folder preserves the original V1 prototype of DataLens AI ([DataLens_AI_V1.ipynb](./DataLens_AI_V1.ipynb)), built as a capstone project for Google's 5-Day AI Agents Intensive Course.

- Active production release (V3): [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in) ([Read VERSION_3.md](../VERSION_3.md))
- Next open-source release (V2): [v2/README.md](../v2/README.md)
- Hosted V1 Space: [huggingface.co/spaces/adinathjagtap/ai-data-analysis-agent](https://huggingface.co/spaces/adinathjagtap/ai-data-analysis-agent)
- Video walkthrough: [youtu.be/lJAdrE78hZ8](https://youtu.be/lJAdrE78hZ8)

---

## What V1 covers

`DataLens_AI_V1.ipynb` is an end-to-end Google Colab / Jupyter notebook powered by Google Gemini (`google-generativeai`) and the Python data science stack. It walks sequentially through dataset ingestion, cleaning, visualization, and markdown report output in 19 notebook cells.

### Notebook cell workflow

| Cells | Stage | What happens |
| :--- | :--- | :--- |
| Cells 1 to 2 | Environment setup | Installs and verifies `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `ipywidgets`, `jsonschema`, and `google-generativeai` |
| Cells 3 to 4 | Gemini client setup | Configures the Google Gemini API key and initializes the client |
| Cell 5 | Upload and summary | Accepts CSV or Excel uploads and produces structural dataset statistics |
| Cells 6 to 7 | AI cleaning recommendations | Prompts Gemini for cleaning guidance based on summary statistics |
| Cell 8 | Outlier capping | Applies 99th-percentile numerical capping while skipping identifier and binary columns |
| Cell 9 | Preprocessing pipeline | Detects missing values, converts negative values, normalizes column names, encodes categories, standardizes numeric features, and plots outlier views |
| Cells 10 to 17 | AI charts and dashboard widgets | Generates and runs visualization and interactive `ipywidgets` dashboard code |
| Cells 18 to 19 | Markdown reports | Outputs a Predictive Data Analysis report and a Business Intelligence Recommendations summary |

## Technical stack

- Runtime environment: Python 3.8+, Jupyter Notebook / Google Colab
- AI SDK: `google-generativeai` with `google-auth` and `google-auth-oauthlib`
- Data and ML: `pandas`, `numpy`, `scikit-learn`, `jsonschema`
- Plotting and controls: `matplotlib`, `seaborn`, `plotly`, `ipywidgets`

## How to run locally or in Colab

1. Open [DataLens_AI_V1.ipynb](./DataLens_AI_V1.ipynb) in Google Colab or local JupyterLab.
2. Run Cells 1 and 2 to install and verify Python dependencies.
3. Add your Google Gemini API key in Cell 3.
4. Upload a CSV or Excel dataset in Cell 5 and execute the remaining cells in order.

## Creators

Built by Adinath Jagtap and Prajwal Zolage. Back to [repository root](../README.md).
