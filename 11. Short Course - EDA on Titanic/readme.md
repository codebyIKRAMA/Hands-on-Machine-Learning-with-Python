## Short Course: Introduction to Machine Learning in Python
### Class: Exploratory Data Analysis (EDA) — "Would *you* have survived the Titanic?"

A beginner-friendly, story-driven EDA class designed for students from **mixed (including non-STEM) backgrounds**.
It assumes students know basic Python (variables, control flow, functions, lists/dicts, OOP basics) and NumPy, and have seen how to import data with pandas.

| File | What it is |
|---|---|
| `EDA_Titanic_Short_Course.ipynb` | The class notebook (runs top-to-bottom in Jupyter or Google Colab) |
| `EDA_Assignment_Template.ipynb` | Starter template for the take-home assignment |

**Data:** `../data/titanic_train.csv` (891 passengers). The notebook loads it from the local `data` folder, or automatically from this GitHub repository when opened in Colab.

### Class outline
1. What is EDA? (the "doctor's check-up" for data)
2. Loading data with pandas (refresher + other file formats + Colab upload)
3. First look: `head`, `shape`, `info`, `describe`, data dictionary
4. Making data human-friendly with `map`
5. Asking questions: selecting, filtering, sorting (oldest passenger, most expensive ticket, babies, free tickets)
6. Data health check: missing values, duplicates, outliers, and why filling values can distort data
7. Univariate analysis: counts, histograms, skewness (mean vs. median)
8. Bivariate analysis: `groupby`, `pivot_table`, `pd.cut`, heatmaps — sex, class, age, fare, port (confounding!)
9. Feature engineering: family size, title from name, has-cabin; correlation heatmap
10. 🎮 "Would *you* have survived?": a function students run on themselves (their first "prediction model")
11. Instructor's conclusion + limitations + reusable EDA checklist
12. Assignment: EDA on a dataset from the student's own field, with a marking guide and curated data sources (Data in Brief, IEEE DataPort, Scientific Data, MDPI Data, Mendeley Data, Kaggle, UCI, World Bank, WHO, Bangladesh open data, ...)

Small "✋ Your turn" exercises have collapsible solutions.
