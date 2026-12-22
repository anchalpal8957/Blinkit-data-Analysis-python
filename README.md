# Blinkit Sales Analysis with Python

Exploratory analysis of Blinkit grocery sales data (8,523 records, 12 columns) to understand sales performance by product and outlet.

## Objective
Measure the key sales KPIs and find how sales differ by fat content, item type, outlet size, location and establishment year.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Data cleaning
`Item Fat Content` had inconsistent labels (`LF`, `low fat`, `reg`). These were standardized to **Low Fat** and **Regular**.

## KPIs
| Metric | Value |
|---|---|
| Total sales | $1,201,681 |
| Average sales per record | $141 |
| Number of records sold | 8,523 |
| Average rating | 4.0 |

## Key findings
- **Fat content:** Low Fat items bring 64.6% of sales.
- **Item type:** Fruits and Vegetables ($178,124) and Snack Foods ($175,434) lead; Seafood is lowest ($9,078).
- **Outlet location:** Tier 3 has the highest sales, followed by Tier 2 and Tier 1.
- **Outlet size:** Medium outlets contribute 42.3%, Small 37.0% and High 20.7%.
- **Establishment year:** Outlets established in 1998 have the highest total ($204,522) and 2011 the lowest ($78,132).

## Charts
Pie charts (fat content, outlet size), bar charts (item type, outlet location, fat content by tier) and a line chart (establishment year).
![Chart 1](download%201.png)
![Chart 2](download%202.png)
![Chart 3](download3.png)
![Chart 4](download4.png)
![Chart 5](download5.png)
![Chart 6](download6.png)
## How to run
1. Clone the repository.
2. Install packages: `pip install pandas numpy matplotlib seaborn jupyter`
3. Place `blinkit_data.csv` in the same folder as the notebook.
4. In the notebook, change the file path to `pd.read_csv("blinkit_data.csv")`.
5. Run `jupyter notebook` and open `Blinkit_Analysis_in_python_project.ipynb`.


