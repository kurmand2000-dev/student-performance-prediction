# Student Performance Prediction Using Machine Learning

Predicting whether a secondary-school student will pass the final exam, based on demographic, family,
social and study-related features, and identifying students who are at risk of failing.

## Dataset

[Student Performance Data Set](https://archive.ics.uci.edu/dataset/320/student+performance) (UCI Machine Learning Repository).
Records of students from two Portuguese schools for two subjects: Mathematics and Portuguese language.
This project uses the Mathematics file (395 students, 33 columns).

- **Target:** `pass` = 1 if the final grade `G3 >= 10` (scale 0-20), otherwise 0
- **Features:** age, sex, parents' education and jobs, study time, past failures, absences, alcohol use, free time, internet access, and more
- **Two scenarios:**
  - **A:** all features, including the earlier grades `G1` and `G2`
  - **B:** without `G1` and `G2` (background and behavioral features only)

## Project Structure

```
student-performance-prediction/
├── data/            # dataset (downloaded automatically by the notebook)
├── notebooks/
│   └── student_performance_eda_baseline.ipynb
├── LICENSE
├── requirements.txt
└── README.md
```
## What is done

- [x] Load the dataset and inspect structure, data types and missing values
- [x] Exploratory data analysis with 4 plots
- [x] Baseline model: Logistic Regression
- [x] Interpretation: why the model without `G1`/`G2` is much weaker, and recall for at-risk students
- [x] Comparison of Logistic Regression, Decision Tree and Random Forest (Accuracy, Precision, Recall, F1)
- [x] Repeated 5-fold cross-validation and a test of `class_weight="balanced"`

## How to run

```bash
git clone https://github.com/<your-username>/student-performance-prediction.git
cd student-performance-prediction
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/student_performance_eda_baseline.ipynb
```

The notebook downloads the dataset automatically. In Google Colab, upload the notebook and run all cells.

## Results

Precision, Recall and F1 are computed for the **"Fail"** class (the at-risk group).
Accuracy is overall. Values are averages over repeated 5-fold cross-validation (3 repeats).

**Scenario A: with G1 and G2**

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.922 | 0.884 | 0.877 | 0.879 |
| Decision Tree (depth 5) | 0.887 | 0.809 | 0.864 | 0.833 |
| Random Forest | 0.909 | 0.857 | 0.874 | 0.863 |

**Scenario B: without G1 and G2**

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.689 | 0.544 | 0.364 | 0.434 |
| Decision Tree (depth 5) | 0.687 | 0.542 | 0.333 | 0.405 |
| Random Forest | 0.705 | 0.615 | 0.282 | 0.384 |
| Logistic Regression (balanced) | 0.652 | 0.477 | 0.562 | 0.514 |

The notebook contains the full tables, including the single train/test split and the balanced variants of all models.

### Key findings

- The earlier grades `G1` and `G2` are by far the strongest predictors (correlation with the final grade: 0.80 and 0.91).
  With them, accuracy is about 0.89-0.92 and Logistic Regression performs best.
- Without them, accuracy drops to about 0.66-0.70, which is close to the "always predict Pass" baseline (0.67).
- Without `G1`/`G2`, the models find only 28-36% of the students who fail, so accuracy alone is misleading for this task.
- Balancing the classes raises recall for at-risk students (Logistic Regression: 0.36 to 0.56) at the cost of some accuracy.
- Decision Tree and Random Forest (not tuned) did not outperform Logistic Regression.

## Tech Stack

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter

## Acknowledgements

Dataset: P. Cortez and A. Silva, "Using Data Mining to Predict Secondary School
Student Performance", 2008. Available at the UCI Machine Learning Repository:
https://archive.ics.uci.edu/dataset/320/student+performance

## License

MIT (see `LICENSE`)
