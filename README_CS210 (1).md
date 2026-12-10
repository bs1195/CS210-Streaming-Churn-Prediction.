# Streaming Video Customer Churn Prediction — CS 210

**Team:** Benjamin Shen, Emmanuel Aigbogun, Hrutvik Pamuluri

## Overview
The project analyzes a streaming-video subscriptions dataset and evaluates models for predicting cancellation within 60 days. Work includes SQLite database management, data-quality checks, exploratory analysis, logistic regression, random forest, and a majority-class baseline.

## Included in the supplied project ZIP
- `CS210_Streaming_Subscriptions_Combined.ipynb` — main notebook; start here.
- `Streaming+Video+Subscriptions (1).zip` — contains `Subscription Cohort Analysis Data.csv` and `Subscription Cohort Analysis Data Dictionary.csv`.
- `streaming_subscriptions (1).db` — SQLite database snapshot, with a `subscriptions` table.
- Other `.ipynb` files — separate team working notebooks; the combined notebook is the primary workflow.
- PDF and DOCX documents — project documentation and report drafts. Check that the final, 12–18-page version is submitted separately.

## Software requirements
- Google Colab, with access to Google Drive (the supplied combined notebook contains Colab-only `google.colab` imports and Google Drive mounting), **or** adaptations for a local Jupyter environment.
- Python 3 and the third-party packages listed in `requirements_CS210.txt`.
- SQLite support via Python's standard-library `sqlite3` module.

In Colab, install packages as necessary:

```python
%pip install pandas numpy matplotlib scikit-learn
```

## Run instructions for the supplied notebook (Google Colab)
1. Upload the combined `.ipynb` to Google Colab.
2. Put `Streaming+Video+Subscriptions (1).zip` in Google Drive where the first code cell expects it. **Important:** currently that code cell uses the exact path `/content/drive/MyDrive/CS210 Project /Streaming+Video+Subscriptions (1).zip` (including a space after `Project`). Update `zip_path` in the first cell to the file's actual location in your Drive.
3. Run the first cell. It mounts Drive and should unzip the CSV and dictionary into `/content/`. Confirm `Subscription Cohort Analysis Data.csv` is present in Colab's `/content/` folder before proceeding.
4. Run the notebook from top to bottom. The combined notebook creates/populates a new `streaming_subscriptions.db` in its current working directory, verifies the row counts, runs the exploration and models, and generates `finaldata.csv`, `eda_plots.png`, and `evaluation_plots.png`.
5. Verify the printed SQL counts: 3,069 subscriptions and 2,877 distinct customers.
6. Review the model comparison outputs. If you need the database after all cells run, download the newly generated `streaming_subscriptions.db`, which can contain additional model outputs beyond the originally supplied database snapshot.

### Important reproducibility notes
- The combined notebook has hardcoded Colab paths (`/content/...`) and uses `google.colab` for file downloads; it is **not** directly portable to ordinary local Jupyter without editing those cells.
- The supplied database snapshot is named `streaming_subscriptions (1).db`, while the notebook creates or connects to `streaming_subscriptions.db`. Running the notebook from top to bottom creates the latter, so do not assume the snapshot is automatically used.
- The notebook drops and recreates its `subscriptions` table during setup; always work on a copy of any database you wish to keep unchanged.
- The supplied database snapshot contains the `subscriptions` table. The notebook later generates `churn_predictions` and `model_results` tables in the database during its final analysis.
- The main notebook outputs were saved from a prior execution, but a fresh runtime test with the exact included ZIP/paths should be performed by the group before submission.

## Outputs and analysis
The notebook explores cancellation patterns and compares a most-frequent baseline, logistic regression, and random forest using accuracy, precision, recall, F1, and ROC-AUC. Refer to the notebook's actual outputs and the final report for the measured results; this README does not invent performance numbers.

## Data source and attribution
Streaming Video Subscriptions dataset, Maven Analytics. See the original data archive and final report for sourcing and references.

## Submission checklist
Confirm the final report meets 12–18 pages; provide the combined notebook, original data or access instructions, database or reproducible creation steps, this README and dependency list, references, individual contribution statement, and the required group video with all three members participating.
