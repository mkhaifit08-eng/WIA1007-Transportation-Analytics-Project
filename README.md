# WIA1007 Transportation Analytics Project

Group project for **WIA1007 Introduction to Data Science** (Theme 5: Transportation & Logistics), analyzing Malaysian daily public transportation ridership focusing on **RapidKL rail lines (2022 – November 2026)** using `ridership_headline.csv`.

## Project Scope

* **Timeframe:** January 1, 2022 – November 30, 2026 (~1,795 daily records).
* **Lines Included (RapidKL Rail Only):**
  * `rail_lrt_ampang` (LRT Ampang / Sri Petaling Line)
  * `rail_lrt_kj` (LRT Kelana Jaya Line)
  * `rail_mrt_kajang` (MRT Kajang Line)
  * `rail_mrt_pjy` (MRT Putrajaya Line)
  * `rail_monorail` (KL Monorail)
  * `rail_lrt_shah_alam` (LRT Shah Alam Line)
* **Note:** Bus services and intercity/KTM lines are excluded to keep the analysis focused on urban Klang Valley rail dynamics.

## Project Structure

```text
.
├── data/
│   ├── ridership_headline.csv   # Raw dataset (do not overwrite)
│   └── cleaned_data.csv         # Preprocessed dataset (output from Role 2)
├── images/                      # High-resolution charts (.png, 300 dpi) for Report & Poster
├── 01_preprocessing.ipynb       # Role 2: Data cleaning, feature engineering, Table 1 & Table 2
├── 02_eda.ipynb                 # Role 3: EDA, SMART questions & visualizations
├── 03_ml_models.ipynb           # Role 4: ML training, tuning, and evaluation metrics
├── WIA1007_Final_Notebook.ipynb # Role 5: Combined notebook for final submission (Google Colab)
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
```

## Internal Milestones & Deadlines

*(All coding and notebook outputs must be finalized before **January 2, 2027** so the team can focus purely on report polishing, poster design, and recording.)*

| Target Date | Milestone | Responsible Role(s) |
| :--- | :--- | :--- |
| **Dec 29, 2026** | Push `01_preprocessing.ipynb`, `data/cleaned_data.csv`, and draft Table 1 & Table 2 | **Role 2** |
| **Dec 30, 2026** | Draft Report Sections 1 & 2, set up shared Report template & Poster layout | **Role 1** |
| **Dec 31, 2026** | Complete `02_eda.ipynb` + export high-res `.png` plots to `images/` & draft Section 4 | **Role 3** |
| **Jan 1, 2027** | Complete `03_ml_models.ipynb` + evaluation charts & draft Sections 5 & 6 | **Role 4** |
| **Jan 2, 2027** | **CODE FREEZE:** Merge into `WIA1007_Final_Notebook.ipynb`, verify `Run All` in Colab | **Role 5 (with All)** |
| **Jan 3, 2027** | Finalize 8-page Report, 1-page Poster & record 5-minute presentation (~1 min/role) | **All** |
| **Jan 4, 2027 (11:59 PM)** | **FINAL SUBMISSION:** Verify Google Drive permissions (*Anyone with the link can view*) | **Role 5** |

## Balanced Task Division & Role Guides

*(Full names and matric numbers are intentionally omitted from GitHub for PDPA compliance. Include them only in the final Google Drive submission. Workloads are balanced so every role handles both core content and a fair share of documentation/compilation.)*

### Role 1 — Introduction, Problem Framing & Report/Poster Template
* **Deliverables:** Report Sections 1 & 2, shared Word report template, and 1-page Poster base layout.
* **What to do:**
  * Define the urban mobility problem in Klang Valley and why RapidKL rail ridership forecasting matters.
  * State the project objectives, scope (2022–Nov 2026, RapidKL rail only), and justification for excluding MCO years (2020–2021) and non-RapidKL modes.
  * Set up the shared Report formatting (headings, page limit max. 8 pages) and the 1-page Poster skeleton for the team to populate.
  * Prepare ~1-minute talking points for the recorded presentation.

### Role 2 — Data Preprocessing & Statistical Summary
* **Notebook / Outputs:** `01_preprocessing.ipynb`, `data/cleaned_data.csv`, Report Section 3 (**Table 1 & Table 2**).
* **What to do:**
  * Load `data/ridership_headline.csv`, filter `date` to `2022-01-01` through `2026-11-30`, and keep only the 6 RapidKL rail columns.
  * Handle missing values appropriately (e.g., `NaN` prior to MRT Putrajaya / LRT Shah Alam operations) and document the justification.
  * Engineer calendar features (`day_of_week`, `month`, `year`, `is_weekend`) and lag features (`lag_1`, `lag_7`, `rolling_mean_7`) for downstream modeling.
  * Generate **Table 1** (Data Types, Measurement Level, Range, Min, Top Value, Unique, Nulls, Outliers) and **Table 2** (Percentiles, Completeness, Mean, Median, Mode, Std Dev, Variance, Skewness, Kurtosis).
  * Export `data/cleaned_data.csv` early so Roles 3 and 4 can work in parallel, and prepare ~1-minute talking points.

### Role 3 — EDA, Data Science Questions & Visualization
* **Notebook / Outputs:** `02_eda.ipynb`, high-res charts in `images/`, Report Section 4.
* **What to do:**
  * Load `data/cleaned_data.csv`.
  * Formulate and answer **3–4 SMART open-ended questions** (covering growth trends, weekday vs. weekend distributions, inter-line correlations, and predictive feasibility).
  * Generate clean, labeled charts (time-series line plot, grouped bar/boxplot, correlation heatmap) with titles, axis labels, and legends.
  * Save plots at 300 DPI (`plt.savefig("images/plot_name.png", dpi=300, bbox_inches="tight")`) for direct use in the Report and Poster.
  * Write 2–3 sentence analytical insights beneath each chart explaining *what* happened and *why*, and prepare ~1-minute talking points.

### Role 4 — Machine Learning Models & Evaluation
* **Notebook / Outputs:** `03_ml_models.ipynb`, evaluation charts in `images/`, Report Sections 5 & 6.
* **What to do:**
  * Load `data/cleaned_data.csv` and sort chronologically by `date`.
  * Use a **chronological 80/20 train-test split (`shuffle=False`)** to prevent time-series data leakage (train on earlier years, test on 2026 data).
  * Train and compare 2–3 supervised regression models (e.g., Linear Regression, Random Forest Regressor, Gradient Boosting/XGBoost) to predict daily ridership for a primary line (e.g., `rail_mrt_kajang` or `rail_lrt_kj`).
  * Evaluate models using RMSE, MAE, and $R^2$ score, plot **Actual vs. Predicted** values (save at 300 DPI to `images/`), and prepare ~1-minute talking points.

### Role 5 — Ethical Considerations, Conclusion & Final Submission Lead
* **Notebook / Outputs:** `WIA1007_Final_Notebook.ipynb`, Report Sections 7 & 8, Final Drive Folder check.
* **What to do:**
  * Write **Section 7 (Ethical Considerations)** covering at least 3 relevant issues (e.g., data privacy/aggregation, bias & fairness in service allocation, transparency/model limitations, responsible AI use).
  * Write **Section 8 (Conclusion)** synthesizing key findings and practical recommendations for RapidKL capacity planning.
  * Merge `01_preprocessing.ipynb`, `02_eda.ipynb`, and `03_ml_models.ipynb` into `WIA1007_Final_Notebook.ipynb` and verify **Runtime → Run all** in Google Colab with zero errors.
  * Compile final Google Drive links, verify *Anyone with the link can view* permissions, submit before the deadline, and prepare ~1-minute talking points.

## Setup & How to Run (VS Code / Local)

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

   ```powershell
   pip install -r requirements.txt
   ```

4. **Run the notebooks:**
   * Open the `.ipynb` files in VS Code and select the `.venv` kernel (top-right corner).

## Working with Google Colab

Team members who prefer **Google Colab** can work directly with this GitHub repository without installing anything locally.

### 1. Opening a Notebook in Colab
* Go to [colab.research.google.com](https://colab.research.google.com/).
* Select the **GitHub** tab and paste this repository URL.
* Choose the notebook for your role (`01_preprocessing.ipynb`, `02_eda.ipynb`, or `03_ml_models.ipynb`).

### 2. Loading Data (Works in Both VS Code & Colab)
Use this snippet at the top of every notebook so it automatically works locally in VS Code and remotely in Colab (no `drive.mount` required):

```python
import os
import pandas as pd

local_path = "data/cleaned_data.csv"  # Use ridership_headline.csv in 01_preprocessing.ipynb
github_raw_url = "https://raw.githubusercontent.com/<USERNAME>/WIA1007-Transportation-Analytics-Project/main/data/cleaned_data.csv"

if os.path.exists(local_path):
    df = pd.read_csv(local_path)
    print("Loaded from local workspace (VS Code)")
else:
    df = pd.read_csv(github_raw_url)
    print("Loaded directly from GitHub (Google Colab)")
```

### 3. Saving Changes Back to GitHub from Colab
* In Colab, click **File** → **Save a copy in GitHub**.
* Select this repository, confirm the correct branch and file name, and add a short commit message (e.g., `feat: add EDA visualizations`).
* Click **OK**. Anyone using VS Code can then run `git pull` to get your updates.

## Working Guidelines

* **One notebook per phase:** Only edit the `.ipynb` file assigned to your role to prevent Git merge conflicts.
* **Pull before you work:** Always run `git pull` (or reopen the latest version from GitHub in Colab) before starting a session.
* **Use `cleaned_data.csv` as the single source of truth:** Once Role 2 pushes `data/cleaned_data.csv`, Roles 3 and 4 should load that file instead of redoing preprocessing.
* **Keep outputs saved:** Run your cells from top to bottom before committing/saving so charts and tables remain visible for reviewers.
* **No trailing whitespace:** In VS Code, use `Ctrl + Shift + P` → `Trim Trailing Whitespace` before committing Markdown files.
* **Keep personal details out of GitHub:** Do not commit full names, matric numbers, or private tokens to this public repository (keep those in the Google Drive report submission only).

## Final Deliverables & Submission Checklist

* **Deadline:** January 4, 2027, 11:59 PM
* **Google Drive folder** (access set to *Anyone with the link can view*) containing:
  * **Written Report** (max. 8 pages, Word/PDF) with Sections 1–8 (including Table 1, Table 2, and Ethical Considerations)
  * **Google Colab Notebook Link** (`WIA1007_Final_Notebook.ipynb` — verified with `Run All` and outputs saved)
  * **1-Page Poster** (Problem, Dataset, Insights, ML Models & Methods, Results & Conclusion, Ethical Considerations)
  * **5-Minute Recorded Presentation** (~1 minute per member)