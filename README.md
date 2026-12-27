# WIA1007 Transportation Analytics Project

Group project for **WIA1007 Introduction to Data Science** (Theme 5: Transportation & Logistics), analyzing Malaysian daily public transportation ridership (`ridership_headline.csv`, 2019–2026).

## Project Structure

```text
.
├── data/
│   ├── ridership_headline.csv   # Raw dataset
│   └── cleaned_data.csv         # Preprocessed dataset (output from 01_preprocessing)
├── 01_preprocessing.ipynb       # Data cleaning, feature extraction, Table 1 & Table 2
├── 02_eda.ipynb                 # Exploratory Data Analysis, data science questions & plots
├── 03_ml_models.ipynb           # ML training, tuning, and evaluation metrics
├── WIA1007_Final_Notebook.ipynb # Combined notebook for final submission (Google Colab)
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
```

## Task Division (By Role)

| Role | Scope / Responsibilities | Main Output |
| :--- | :--- | :--- |
| **Role 1** | Introduction & Background of the Problem | Report Sections 1 & 2 |
| **Role 2** | Data Preprocessing & Statistical Summary | `01_preprocessing.ipynb`, `cleaned_data.csv`, Report Section 3 (Table 1 & 2) |
| **Role 3** | EDA, Data Science Questions & Visualization | `02_eda.ipynb`, Report Section 4 |
| **Role 4** | Machine Learning Models & Evaluation | `03_ml_models.ipynb`, Report Sections 5 & 6 |
| **Role 5** | Results Interpretation, Ethical Considerations & Conclusion | Report Sections 7 & 8, Poster & Final Compilation |

## Setup & How to Run

1. **Clone this repository:**
   ```bash
   git clone <REPO_URL>
   cd WIA1007-Transportation-Analytics-Project
   ```

2. **Create and activate a virtual environment** (or use VS Code: `Ctrl + Shift + P` → `Python: Create Environment` → `Venv`):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the notebooks:**
   - Open the `.ipynb` files in VS Code and select the `.venv` kernel, **or**
   - Upload/open `WIA1007_Final_Notebook.ipynb` in **Google Colab**.

## Deliverables

- **Written Report** (max. 8 pages) — *Submitted via Google Drive*
- **Google Colab Notebook Link**
- **1-Page Poster & 5-Minute Recorded Presentation**