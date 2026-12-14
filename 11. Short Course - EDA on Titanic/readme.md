## Short Course: Introduction to Machine Learning in Python
### Class: Exploratory Data Analysis (EDA) - "Would you have survived the Titanic?"

A beginner-friendly EDA class for students from mixed (including non-STEM) backgrounds.
The code is simple and line by line: one small command per cell, followed by a short explanation. No functions, loops or plot styling.

| File | What it is |
|---|---|
| `EDA_Titanic_Short_Course.ipynb` | The class notebook |
| `titanic_human_readable.csv` | The class dataset. Keep it in the same folder as the notebook |
| `EDA_Assignment_Template.ipynb` | Starter template for the assignment |

### The dataset
`titanic_human_readable.csv` is the Kaggle Titanic training set (`../data/titanic_train.csv`), changed for teaching:

- **Human-readable values:** `Survived` = Survived / Not Survived, `Pclass` = 1st / 2nd / 3rd, `Embarked` = Southampton / Cherbourg / Queenstown. Students encode them back to numbers in class.
- **Problems added on purpose for cleaning practice:**
  - 6 duplicate rows (897 rows in total; 891 after removing duplicates)
  - 8 inconsistent spellings in `Sex` (`Female`, `Male`)
  - 1 impossible age (250, PassengerId 268)
- The real missing values are kept (Age, Cabin, Embarked).

After cleaning, the data is the same as the original 891 passengers (except the impossible age, which becomes missing).

### Class outline
1. Import libraries
2. Pandas basics on a small superhero table (from the Python for Data Science class): Series, DataFrame, `shape` / `columns` / `dtypes` / `describe`, selecting columns, `loc` and `iloc`, filtering, sorting, adding a column and a row (`pd.concat`), changing a value, `rename`, deleting columns and rows (`drop`), copying a DataFrame (`=` vs. `.copy()`)
3. Import data (`pd.read_csv`); other ways (Excel, GitHub link, Colab, Google Drive) are shown in read-only reference cells
4. Look at the data: `head`, `tail`, `shape`, `info`, `describe`, `value_counts`
5. Clean the data: duplicates, spelling mistakes, impossible values, missing values, deleting columns we do not need
6. One column at a time: count plot, histograms, box plot, mean vs. median
7. Encoding: `map` (label / ordinal), `pd.get_dummies` (one-hot), on a `.copy()` of the data
8. Export and import the cleaned data (`to_csv`, `read_csv`)
9. Relationships with survival: `groupby`, `pivot_table`, heatmap, `pd.cut`, `crosstab`
10. New columns: FamilySize, IsAlone, boys vs. men from the name, correlation
11. Would you have survived? (simple filtering with your own values)
12. Conclusion and EDA checklist
13. Assignment, marking guide and where to find data (Data in Brief, IEEE DataPort, Scientific Data, Mendeley Data, Kaggle, UCI, World Bank, WHO, Bangladesh open data, ...)

The notebook keeps only a few charts. For every other chart type, see `../12. Data Visualization Handbook`.

Tested with pandas 2.2 and pandas 3.0: runs top to bottom without errors or warnings.
