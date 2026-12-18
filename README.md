# Email Spam Detection with TF-IDF and Logistic Regression

A beginner-friendly NLP / machine-learning project that classifies emails as spam (`1`) or legitimate (`0`) using the email subject and body.

## Results from my initial experiment

- Training accuracy: **99.67%**
- Held-out test accuracy: **99.44%**
- Test confusion matrix:
  ```
  [[4310   34]
   [  21 5424]]
  ```

These are results from one random stratified split, not a guarantee of real-world performance. The notebook recomputes all metrics when run.

## Dataset

This project uses `CEAS_08.csv` from the *Phishing Email Curated Datasets* collection:

- Zenodo: https://zenodo.org/records/8339691
- Dataset file: `CEAS_08.csv`
- Expected columns: `sender`, `receiver`, `date`, `subject`, `body`, `label`, `urls`
- Target: `label` (`1` = spam, `0` = legitimate)

Please read the Zenodo record and comply with its license and attribution requirements. Do not upload raw email content to GitHub without reviewing privacy, licensing, and redistribution conditions. The CSV is large; keep it out of this Git repository and obtain it from the source separately or attach it to a Kaggle Dataset under the applicable terms.

## Run the notebook

1. Download or obtain `CEAS_08.csv` from the dataset source.
2. Open `email_spam_detection_tfidf_logistic_regression.ipynb` in Google Colab or Jupyter.
3. Upload `CEAS_08.csv` when prompted.
4. Run all cells from top to bottom.

## Method

1. Inspect dataset shape, labels, and missing values.
2. Combine subject and body.
3. Split into train/test sets using stratification.
4. Fit TF-IDF on training text only.
5. Train Logistic Regression in a scikit-learn Pipeline.
6. Evaluate with accuracy, precision, recall, F1, and a confusion matrix.
7. Inspect errors and save the full fitted pipeline.

## Important limitations

A random split can overestimate generalization when duplicate or similar emails occur in both splits. The corpus is a historical dataset and may not represent current email threats. Before deployment, evaluate on newer, independent data and pay particular attention to false positives.

## Repository contents

- `email_spam_detection_tfidf_logistic_regression.ipynb` — guided experiment notebook
- `README.md` — project overview and reproduction steps
- `requirements.txt` — Python dependencies
- `.gitignore` — excludes local data and model artifacts
