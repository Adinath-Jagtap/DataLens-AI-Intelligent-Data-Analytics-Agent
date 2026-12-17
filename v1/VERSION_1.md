# DataLens AI V1 (Archived Notebook Prototype)

This directory contains the original V1 notebook prototype of DataLens AI ([DataLens_AI_V1.ipynb](./DataLens_AI_V1.ipynb)), built for Google's 5-Day AI Agents Intensive Course capstone. V1 is archived for reference only; for live web usage, see [VERSION_3.md](../VERSION_3.md) and [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in).

- Repository index: [README.md](../README.md)
- Next open-source archive: [v2/VERSION_2.md](../v2/VERSION_2.md)
- Live V3 platform: [datalens-ai.syntaxsyndicate.co.in](https://datalens-ai.syntaxsyndicate.co.in)

---

## What V1 covers

`DataLens_AI_V1.ipynb` is a sequential 19-cell Google Colab / Jupyter notebook built with the Google Gemini SDK (`google-generativeai`) and standard Python data libraries.

### Cell-by-cell flow

| Cells | Stage | Summary |
| :--- | :--- | :--- |
| Cells 1 to 2 | Environment setup | Installs and verifies `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `ipywidgets`, `jsonschema`, and `google-generativeai` |
| Cells 3 to 4 | Gemini initialization | Configures a user-supplied Google Gemini API key |
| Cell 5 | File upload and summary | Loads CSV or Excel data and prints structural summary metrics |
| Cells 6 to 7 | AI cleaning suggestions | Sends dataset summaries to Gemini for cleanup recommendations |
| Cell 8 | Percentile capping | Caps extreme numeric values at the 99th percentile while skipping ID and binary flag columns |
| Cell 9 | Preprocessing pipeline | Detects missing values, normalizes column names, encodes categories, standardizes numeric values, and plots outliers |
| Cells 10 to 17 | Visualization and widgets | Generates Python chart code and renders `ipywidgets` interactive controls |
| Cells 18 to 19 | Written reports | Produces a Predictive Data Analysis report and a Business Intelligence Recommendations markdown summary |

## Technical stack

- Environment: Python 3.8+, Jupyter Notebook or Google Colab
- AI SDK: `google-generativeai`, `google-auth`, `google-auth-oauthlib`
- Processing and ML: `pandas`, `numpy`, `scikit-learn`, `jsonschema`
- Plotting: `matplotlib`, `seaborn`, `plotly`, `ipywidgets`

## Running the notebook locally

1. Open [DataLens_AI_V1.ipynb](./DataLens_AI_V1.ipynb) in JupyterLab or Google Colab.
2. Run Cells 1 and 2 to install and check required packages.
3. Enter your Gemini API key in Cell 3.
4. Upload a CSV or Excel sheet in Cell 5 and execute the remaining cells sequentially.

## Creators

Built by Adinath Jagtap and Prajwal Zolage. Back to [README.md](../README.md).
