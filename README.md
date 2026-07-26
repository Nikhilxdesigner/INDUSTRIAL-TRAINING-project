# Sales Analytics and Business Decision Support System

A Python, menu-driven console application for a college (B.Tech first-year)
evaluation project. It analyzes historical company sales data and uses
Machine Learning to help predict and recommend future business decisions.

This project is intentionally written in **simple, beginner-level Python**:
no classes, no OOP, no lambda functions, no advanced syntax — just variables,
functions, loops, and if/else, so it is easy to read, explain in a viva, and
extend.

---

## 1. Files in this project

| File | Purpose |
|---|---|
| `sales_analytics_system.py` | The main program. Run this file. |
| `sales_data.csv` | Sample **historical** sales dataset (2 years, ~3,300 orders) used to train and analyze. |
| `future_sales_data.csv` | Sample **new/future** dataset (no Sales or Profit columns) used to demonstrate prediction. |
| `generate_data.py` | The script that generated the two CSV files above (included for transparency — not required to run the main program). |
| `README.md` | This file. |
| `Project_Documentation.md` | Full explanation of every section of code, every function used, the flowchart, the algorithm, and viva questions with answers. |

When you run the program, it will also create:
- `graph_*.png` — chart image files saved directly in the same folder (bar, line, pie, histogram, scatter, and the predicted-sales bar chart).
- `predicted_future_sales.csv` — the future dataset with predicted Sales/Profit columns added.
- `business_report.txt` — a saved text report of every insight generated during your session.

---

## 2. Requirements

- Python 3.8 or newer
- Libraries: `pandas`, `numpy`, `matplotlib`, `scikit-learn`

Install them with:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

## 3. How to run

1. Keep `sales_analytics_system.py`, `sales_data.csv`, and `future_sales_data.csv`
   in the same folder.
2. Open a terminal in that folder.
3. Run:

```bash
python sales_analytics_system.py
```

4. The menu will appear. Type a number (1–15) and press Enter.

### Recommended order of use (a typical demo/viva flow):

1. **Option 1** – Load Dataset → type `sales_data.csv`
2. **Option 2 to 9** – Explore Dataset Info, Summary, Product/Category/Region/
   Customer analysis, Monthly Trend, Profit analysis (any order). Options 4–8
   will ask a `yes`/`no` question or two for their extra detailed sections.
3. **Option 10** – Generate all graphs (saved into the current folder as `graph_*.png`)
4. **Option 11** – Train the Machine Learning models (must be done before 12)
5. **Option 12** – Predict from a new CSV → type `future_sales_data.csv`
6. **Option 13** – Business Suggestions → choose Historical, Predicted, or Both
7. **Option 14** – Save everything into `business_report.txt`
8. **Option 15** – Exit

---

## 4. Menu Reference

| # | Menu Option | What it does |
|---|---|---|
| 1 | Load Dataset | Reads a CSV file into the program using pandas |
| 2 | Dataset Information | Shows rows, columns, missing values, and statistics |
| 3 | Overall Business Summary | Total/average Sales, Profit, Orders, Customers, Discount |
| 4 | Product Analysis | Best/worst products; optional Region-wise Category breakdown; optional lookup of one specific Product + Category + Region |
| 5 | Category Analysis | Best/worst category by sales and profit, plus which Region sells the most/least of each category |
| 6 | Region Analysis | Best/worst region by sales and profit, plus each region's top Category and top Product |
| 7 | Customer Analysis | Best/worst customers, revenue %, plus a table of each region's most popular category and top customer |
| 8 | Monthly Sales Trend | Sales by month **name** (not number), each month's top category/product, and each region's most-liked category |
| 9 | Profit Analysis | Leads with highest/lowest profit Region and Category, then margin and top/bottom profitable products |
| 10 | Visual Graph Reports | Creates and saves Bar, Line, Pie, Histogram, and Scatter charts |
| 11 | Machine Learning Analysis | Trains Linear Regression, KMeans, and Random Forest models on historical data |
| 12 | Predict Future Sales from New CSV | Applies trained models to a new CSV, and reports the leading/weakest Region and Category **along with their top/weakest product** |
| 13 | Business Suggestions | Lets you choose Historical data, Predicted data, or Both, and gives detailed, reasoned recommendations (region, category, product, and customer level) |
| 14 | Save Report | Saves every insight generated in the session to a text file |
| 15 | Exit | Ends the program |

> Note: the previous "Predict Future Sales by Manual Input" option has been
> removed, and the menu has been renumbered accordingly (1–15).

---

## 5. Dataset columns

**`sales_data.csv`** (historical): `Order_ID, Order_Date, Region, Category,
Product, Customer_Name, Quantity, Discount, Sales, Profit`

**`future_sales_data.csv`** (new/unseen data): `Order_ID, Order_Date, Region,
Category, Product, Customer_Name, Quantity, Discount` — notice `Sales` and
`Profit` are missing here, because the whole point is for the program to
**predict** them using what it learned from the historical file.

See `Project_Documentation.md` for the full explanation of every function,
the flowchart, the algorithm, and viva questions.

---

## 6. Using your OWN CSV file instead of the sample data

`generate_data.py` is **not** part of the program you run — it was only used
once, by us, to manufacture the sample `sales_data.csv` / `future_sales_data.csv`
so the analysis and ML predictions had believable patterns to find. You never
need to run it, and it has nothing to do with loading your own file.

To load your own CSV, it just needs these exact column names (in any order):

`Order_ID, Order_Date, Region, Category, Product, Customer_Name, Quantity,
Discount, Sales, Profit`

If a column is named differently in your file (e.g. `OrderDate` instead of
`Order_Date`, or `Customer` instead of `Customer_Name`), either rename that
column in your CSV, or rename it in Excel/Google Sheets before saving. As of
this version, the program checks for these columns when you load a file and
tells you exactly which ones are missing, instead of failing silently.

For the future/new-data file (Menu Option 12), only these columns are
required (no `Sales`/`Profit`, since that's what gets predicted):
`Region, Category, Product, Quantity, Discount`.

### If the program says "File not found"

This almost always means one of these three things:
1. **The CSV isn't in the same folder as the `.py` file.** Put them together,
   or type the full path (e.g. `C:/Users/YourName/Desktop/sales_data.csv`).
2. **A hidden double extension.** Windows often hides file extensions, so a
   file that *looks* like `sales_data.csv` in Explorer might actually be
   saved as `sales_data.csv.csv`. Turn on "File name extensions" in File
   Explorer's View tab to check.
3. **Extra spaces or quotes pasted into the file name.** The program now
   automatically strips leading/trailing spaces and quote marks, but it's
   worth checking if you copy-pasted a path.
