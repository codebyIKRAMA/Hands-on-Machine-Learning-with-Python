## Short Course: Introduction to Machine Learning in Python
### Class: Exploratory Data Analysis (EDA) — "Would *you* have survived the Titanic?"

A beginner-friendly, story-driven EDA class designed for students from **mixed (including non-STEM) backgrounds**.
It assumes students know basic Python (variables, control flow, functions, lists/dicts, OOP basics) and NumPy, and have seen how to import data with pandas.

| File | What it is |
|---|---|
| `EDA_Titanic_Short_Course.ipynb` | The class notebook (runs top-to-bottom in Jupyter or Google Colab) |
| `EDA_Assignment_Template.ipynb` | Starter template for the take-home assignment |
| `titanic_human_readable.csv` | The class dataset (891 passengers) |

**Data:** `titanic_human_readable.csv` is the Kaggle Titanic training set (`../data/titanic_train.csv`) with the codes written as words: `Survived` = Survived / Not Survived, `Pclass` = 1st / 2nd / 3rd, `Embarked` = Southampton / Cherbourg / Queenstown. Missing values are kept for the cleaning lesson. **Keep it in the same folder as the notebook**; it is loaded with `pd.read_csv("titanic_human_readable.csv")`.

### Class outline
1. What is EDA? (the "doctor's check-up" for data)
2. Loading data with pandas from the local folder (other methods such as GitHub, Colab upload, Drive and Excel are shown in read-only reference cells)
3. First look: `head`, `shape`, `info`, `describe`, data dictionary
4. Our data is written for humans, so why computers struggle with it
5. Asking questions: selecting, filtering, sorting (oldest passenger, most expensive ticket, babies, free tickets)
6. Data health check: missing values, duplicates, outliers, and why filling values can distort data
7. Univariate analysis: counts, histograms, skewness (mean vs. median)
8. Encoding (computer-friendly data): binary, ordinal, label and one-hot (`map`, `pd.get_dummies`), then export with `to_csv` and re-import
9. Bivariate analysis: `groupby`, `pivot_table`, `pd.cut`, heatmaps — sex, class, age, fare, port (confounding!)
10. Feature engineering: family size, title from name, has-cabin; correlation heatmap
11. 🎮 "Would *you* have survived?": a function students run on themselves (their first "prediction model")
12. Instructor's conclusion + limitations + reusable EDA checklist
13. Assignment: EDA on a dataset from the student's own field, with a marking guide and curated data sources (Data in Brief, IEEE DataPort, Scientific Data, MDPI Data, Mendeley Data, Kaggle, UCI, World Bank, WHO, Bangladesh open data, ...)

Small "✋ Your turn" exercises have collapsible solutions.
