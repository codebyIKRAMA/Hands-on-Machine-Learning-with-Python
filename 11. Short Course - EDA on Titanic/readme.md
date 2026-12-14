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
2. Import data (`pd.read_csv`); other ways (Excel, GitHub link, Colab, Google Drive) are shown in read-only reference cells
3. Look at the data: `head`, `tail`, `shape`, `info`, `describe`, `value_counts`
4. Clean the data: duplicates, spelling mistakes, impossible values, missing values
5. One column at a time: count plots, histograms, box plot, mean vs. median
6. Encoding: `map` (label / ordinal), `pd.get_dummies` (one-hot)
7. Export and import the cleaned data (`to_csv`, `read_csv`)
8. Relationships with survival: `groupby`, `pivot_table`, heatmap, `pd.cut`, `crosstab`
9. New columns: FamilySize, IsAlone, boys vs. men from the name, correlation
10. Would you have survived? (simple filtering with your own values)
11. Conclusion and EDA checklist
12. Assignment, marking guide and where to find data (Data in Brief, IEEE DataPort, Scientific Data, Mendeley Data, Kaggle, UCI, World Bank, WHO, Bangladesh open data, ...)

Tested with pandas 2.2 and pandas 3.0: runs top to bottom without errors or warnings.
