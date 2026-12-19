# Python and AI Training

Practice tasks from the **Springer Capital / Glynac AI: AI/LLM Training** program.

| Notebook | Task |
|---|---|
| [`01_jupyter_notebook_basics.ipynb`](01_jupyter_notebook_basics.ipynb) | Working with `.ipynb` files: Markdown title and description, reading a CSV with pandas, plotting with matplotlib |
| [`02_titanic_eda.ipynb`](02_titanic_eda.ipynb) | Detailed exploratory data analysis of the Titanic dataset: missing values, distributions, skewness, outliers, correlations, feature engineering and key insights |

## Key findings (Titanic EDA)
- **Sex** was the strongest factor: 74.2% of women survived vs. 18.9% of men.
- **Class** mattered: 63.0% (1st) / 47.3% (2nd) / 24.2% (3rd) survival.
- **Children** were prioritised: 58.0% survival for ages 0–12.
- **Small families** (2–4) survived best (57.9%), large families (5+) worst (16.1%).

## Dataset
`data/titanic.csv`: the Titanic passenger dataset (891 rows), the same data as Kaggle's *Titanic* `train.csv`.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```
Then open the notebooks and select **Kernel → Restart & Run All**.

**Author:** İlayda Öztürk
