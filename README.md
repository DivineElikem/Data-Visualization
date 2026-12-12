# Data Visualization and ML Basics

Small scripts from learning exploratory data analysis and core ML concepts.

| Script | What it does |
|---|---|
| `analysis.py` | Explores the Pima diabetes dataset (size, missing values, distributions with seaborn), then trains and evaluates an SVM classifier |
| `biasVariance.py` | Plots the **bias–variance trade-off**: as model complexity rises, bias² falls and variance rises, so total error is U-shaped |

## Run

```bash
pip install pandas seaborn matplotlib scikit-learn
python biasVariance.py
python analysis.py        # needs Diabetes_Dataset.csv in this folder (Pima Indians Diabetes, available on Kaggle)
```

---

**Author:** Ackah Divine Elikem · [GitHub](https://github.com/DivineElikem)
