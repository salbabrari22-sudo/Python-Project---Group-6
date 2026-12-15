# Python Project - Group 6 (Diamonds Data Analysis)

## Research Question & Project Overview
This project explores the **Diamonds dataset** (`diamonds.csv`) using Python in a Jupyter Notebook (`Python_Project_Group_6.ipynb`) to answer the research question: **"Whether there is a relationship between diamond carat weight and price?"**, along with comparing price distributions across cut quality categories (`Fair`, `Good`, `Ideal`, `Premium`, `Very Good`).

## Repository Files
- `Python_Project_Group_6.ipynb`: Jupyter Notebook containing data loading, data cleaning and validation, descriptive statistics, group comparisons by `cut`, visualizations (`fig1.png`, `fig2.png`, `fig3.png`), correlation analysis, and conclusions.
- `README.md`: Project documentation, setup instructions, and summary of findings.
- `new_titanic_data.xlsx`: Additional dataset file present in the repository.

## Prerequisites
- Python 3.x
- Jupyter Notebook, JupyterLab, or Google Colab
- Required Python packages:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `requests`

## How to Run
1. Clone or download this repository, or open `Python_Project_Group_6.ipynb` in Jupyter Notebook / Google Colab.
2. Ensure you have an active internet connection so the notebook can fetch `diamonds.csv` from the raw GitHub URL.
3. Install `pandas`, `numpy`, `matplotlib`, and `requests` if they are not already installed.
4. Run the notebook cells sequentially from top to bottom (skip `google.colab.drive` mounting if running locally outside Google Colab).
5. Generated plots are saved automatically under the `figures/` directory (`figures/fig1.png`, `figures/fig2.png`, `figures/fig3.png`).

## Key Findings & Conclusion
- **Dataset & Cleaning:** The dataset contains `53,940` rows and `10` columns (`carat`, `cut`, `color`, `clarity`, `depth`, `table`, `price`, `x`, `y`, `z`) with `0` missing values after validation.
- **Summary Statistics:** Both `carat` (mean `0.7979`, median `0.70`) and `price` (mean `$3,932.80`, median `$2,401.00`) are right-skewed.
- **Cut Comparison:** Among cut categories, `Premium` has the highest average price (`$4,584.26`), while price variation within each cut group is substantial.
- **Correlation:** The correlation coefficient between `carat` and `price` is **`0.9216`** (`0.9215913011934773`), indicating a very strong positive relationship—though carat weight is not proven to be the sole cause of price differences because factors such as `cut`, `color`, and `clarity` also play a role.
