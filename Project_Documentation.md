# Project Documentation
## Sales Analytics and Business Decision Support System

This document explains **every section of the code**, **every function used**,
the **flowchart**, the **algorithm**, and gives **viva questions with answers**
for your college evaluation.

---

## 1. Why this project exists

A company records every sale it makes: which region it happened in, which
product/category, which customer bought it, how much was sold, and how much
profit was made. Raw data by itself is not useful — a manager cannot look at
3,000 rows and know what to do next.

This program does two things a real business tool must do:

1. **Descriptive analysis** — summarizing what already happened (best region,
   worst product, monthly trend, etc.) using `pandas`.
2. **Predictive analysis** — using Machine Learning (`scikit-learn`) to learn
   patterns from history and estimate what is likely to happen with **new**
   data the company hasn't seen yet, then turning that into plain-English
   recommendations.

---

## 2. Section-by-section explanation

### Section 1 & 2 — Imports and Global Variables

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.cluster import KMeans
from sklearn.ensemble import RandomForestClassifier
```

**What:** These lines bring external, ready-made code libraries into our
program so we don't have to write everything from scratch.

**Why each one is needed:**
- **pandas** — reads CSV files into a table structure called a `DataFrame`,
  and gives us tools like `groupby()`, `sum()`, `mean()` to summarize data
  the way Excel's PivotTable does, but through code.
- **numpy** — pandas is actually built on top of numpy. We use numpy directly
  for `np.where()`, a fast way to create a new column based on a condition.
- **matplotlib** — the standard Python library for drawing charts (bar, line,
  pie, histogram, scatter) and saving them as image files.
- **scikit-learn (sklearn)** — a Machine Learning library. It gives us
  ready-made algorithms (`LinearRegression`, `KMeans`,
  `RandomForestClassifier`) so we do not have to write the maths of Machine
  Learning ourselves.

**Global variables** (`sales_data`, `dataset_loaded`, `models_trained`, the
trained model variables, the encoding dictionaries, `report_lines`) are used
instead of a class because the project intentionally avoids Object-Oriented
Programming. Any function in the program can read or change these variables
using the `global` keyword.

---

### Section 3 — Load Dataset (Menu Option 1)

```python
sales_data = pd.read_csv(file_path)
sales_data["Order_Date"] = pd.to_datetime(sales_data["Order_Date"])
sales_data["Month"] = sales_data["Order_Date"].dt.month
sales_data["Year"] = sales_data["Order_Date"].dt.year
```

**What:** Reads the CSV file from disk into a pandas `DataFrame` (a table
with rows and columns, similar to an Excel sheet stored in memory).
`pd.to_datetime()` converts the date text (like `"2023-05-14"`) into a real
date object, so that `.dt.month` and `.dt.year` can pull out the month
number and year number into their own columns.

**Why it's needed:** Every other menu option depends on this step. Without
loading data, there is nothing to analyze. Extracting Month/Year here (once)
means we don't have to repeat this conversion in every later function.

**How the file is checked (without the `os` module):** instead of checking
`os.path.exists()` before reading, the program simply tries `pd.read_csv()`
directly inside a `try / except` block. If the file does not exist, Python's
built-in `FileNotFoundError` is raised and caught, and a helpful message is
shown — this avoids needing the `os` library at all, using only basic
Python error handling.

**Column checking, so ANY correctly-shaped CSV can be loaded:** after the
file is read, the program compares its columns against a
`required_columns_list` (`Order_ID, Order_Date, Region, Category, Product,
Customer_Name, Quantity, Discount, Sales, Profit`). If any are missing, it
prints exactly which ones and what columns were found instead, and stops
before touching the real dataset — so it never partially loads bad data or
crashes with a confusing error later in a different menu option. This is
what lets you replace `sales_data.csv` with your own company's export, as
long as the column names match.

---

### Section 4 — Dataset Information (Menu Option 2)

Uses `.shape`, `.columns`, `.head()`, `.isnull().sum()`, `.describe()`.

**Why:** Before analyzing anything, a good analyst always checks: how much
data is there, what are the column names, are there any missing values, and
what do the numbers roughly look like (`describe()` gives min, max, mean,
and quartiles for every numeric column). This is standard first-step data
inspection in any real data project.

---

### Section 5 — Overall Business Summary (Menu Option 3)

Uses `.sum()`, `.mean()`, `.nunique()`.

**Why:** Gives the "big picture" numbers a manager wants first: how much did
we sell in total, how much profit, how many orders, how many different
customers/products, and what discount are we giving away on average.

---

### Section 6, 7, 8 — Product / Category / Region Analysis (Menu Options 4, 5, 6)

Uses `.groupby()`, `.sum()`, `.sort_values()`, `.head()`, `.tail()`,
`.idxmax()`, `.idxmin()`.

**What `groupby()` does:** it collects every row that shares the same value
in a column (for example, every order where `Region == "North"`) into one
group, so that a following `.sum()` or `.count()` calculates a total *for
that group only* — this is exactly like an Excel PivotTable.

**Why `sort_values()`, `head()`, `tail()`:** once we have a total per
product/category/region, we need to see which is highest and lowest.
`sort_values(ascending=False)` arranges biggest first; `head(10)` shows the
top 10; `tail(10)` shows the bottom 10 (weakest performers).

**Why `idxmax()` / `idxmin()`:** these return the *label* (the actual product
or region name) of the largest/smallest value, rather than just the number
itself — this is how the program picks out "Region worst performing".

**Business value:** these three sections directly answer the project's core
questions — which region/category/product is strong or weak, and (in Region
Analysis) which region should get more stock vs. more marketing spend.

---

### Section 9 — Customer Analysis (Menu Option 7)

Same `groupby`/`sort_values`/`idxmax` pattern applied to `Customer_Name`,
plus a percentage calculation:

```python
best_customer_percentage = (best_customer_sales_value / total_sales_all) * 100
```

**Why:** Identifying which single customer contributes a large share of
revenue (for example, 12%) tells management this is a customer worth
protecting with a loyalty program — losing them would hurt the business
significantly.

---

### Section 10 — Monthly Sales Trend (Menu Option 8)

Groups by the `Month` and `Year` columns created earlier.

**Why:** Businesses are seasonal. Knowing that, for example, month 10
(October) is consistently the strongest and month 2 (February) the weakest
lets management plan stock and staffing ahead of time instead of reacting
after sales have already dropped.

---

### Section 11 — Profit Analysis (Menu Option 9)

Calculates `overall_profit_margin = (total_profit / total_sales) * 100` and
finds the most/least profitable products.

**Why it's separate from "Sales":** a product can have **high sales but low
profit** (sold a lot, but at thin margins) or **low sales but high profit**
(sold rarely, but very profitable each time). A business needs both views to
decide what to promote.

---

### Section 12 — Visual Graph Reports (Menu Option 10)

Five chart types, each chosen because it fits a specific kind of question:

| Chart | Question it answers |
|---|---|
| **Bar Chart** | Compare totals across a small number of categories (Region totals) |
| **Line Chart** | Show a trend changing across time (Month 1 → 12) |
| **Pie Chart** | Show each category's share of the whole (percentage split) |
| **Histogram** | Show how individual order values are distributed (are most orders small or large?) |
| **Scatter Plot** | Show the relationship between two numbers (does higher Sales always mean higher Profit?) |

Every chart is saved with `plt.savefig()` into the `sales_graphs` folder and
closed with `plt.close()` so old charts don't overlap with new ones in
memory.

---

### Section 13 — Machine Learning Analysis / Training (Menu Option 11)

This is the most important part of the project. Four models are trained:

**Step 1 — Encoding text into numbers.**
Machine Learning models only work with numbers, but `Region` and `Category`
are text. `prepare_encoding_maps()` builds simple dictionaries, e.g.
`{"North": 0, "South": 1, "East": 2, "West": 3}`, and `.map()` applies this
dictionary to create new numeric columns `Region_Code` and `Category_Code`.

**Model 1 & 2 — Linear Regression (predicting Sales and Profit).**
```python
sales_regression_model = LinearRegression()
sales_regression_model.fit(input_features, target_sales)
```
`fit()` is the *training* step — the model looks at historical rows of
`Quantity, Discount, Region_Code, Category_Code` alongside the actual `Sales`
value, and works out the mathematical relationship between them (essentially
fitting a "best fit line/plane"). Once trained, `predict()` can be given new
input values and will estimate a Sales (or Profit) number, even for data it
has never seen.

**Model 3 — KMeans Clustering (grouping regions by performance).**
```python
region_cluster_model = KMeans(n_clusters=3, random_state=42, n_init=10)
region_cluster_model.fit(region_summary)
```
KMeans is *unsupervised* learning — we don't tell it which region is "good"
or "bad"; instead we give it each region's total Sales and Profit, and it
automatically finds 3 natural groupings. We then label the 3 groups as High/
Medium/Low Performance based on which group has the highest average Sales.

**Model 4 — Random Forest Classifier (High Value vs Low Value orders).**
```python
performance_forest_model = RandomForestClassifier(n_estimators=100, max_depth=4, random_state=42)
performance_forest_model.fit(forest_input_features, forest_target)
```
We first create a target label using `np.where()`: any order with Sales at
or above the median counts as `1` (High Value), otherwise `0` (Low Value).
A Random Forest builds many small decision trees (`n_estimators=100` means
100 trees), each trained on a random, slightly different slice of the data.
Every tree makes its own guess of High/Low value, and the forest's final
answer is simply the majority vote across all 100 trees. This "wisdom of
the crowd" approach is usually more reliable than trusting a single tree,
because one tree can be thrown off by a few unusual/noisy rows, while 100
trees averaging together smooth that noise out. `max_depth=4` keeps each
individual tree small and fast (beginner-friendly, avoids overfitting).

---

### Section 14 — Predict Future Sales from New CSV (Menu Option 12)

Loads a brand-new CSV (`future_sales_data.csv`) that has **no Sales or Profit
columns** — exactly like real new orders where the outcome isn't known yet.
The same encoding maps from training are reused (`.map()`), any unseen
Region/Category is safely handled with `.fillna(0)`, and then:

```python
predicted_sales = sales_regression_model.predict(new_input_features)
predicted_profit = profit_regression_model.predict(new_input_features)
predicted_performance = performance_forest_model.predict(new_input_features)
```

These predictions are added back as new columns, summarized by Region and
Category to answer "Expected High Performing Region / Category" style
questions. For each of those (best region, weak region, best category, weak
category), the program then filters the predicted data down to just that
group and finds the top (or weakest) **Product** inside it with a second
`.groupby("Product")["Predicted_Sales"].sum().idxmax()` — so every
prediction comes with a concrete product-level detail, not just a region or
category name. The full predicted table is saved to
`predicted_future_sales.csv`, a bar graph of predicted Sales by Region is
drawn and saved, and the predicted DataFrame is stored in a global variable
(`predicted_data`) so that Business Suggestions (Menu Option 13) can also
generate recommendations from it.

---

### Section 15 — Business Suggestions (Menu Option 13)

Converts raw statistics into plain-English management recommendations, but
with two upgrades over a simple "best region / worst region" statement:

1. **Dataset choice** — the user is asked whether suggestions should be
   generated from the **Historical** dataset (Option 1), the **Predicted /
   Future** dataset (Option 12), or **Both**. Every suggestion is clearly
   labeled with which dataset it came from, using a shared function,
   `generate_suggestions_for_dataset()`, that accepts either DataFrame plus
   the name of its sales column (`"Sales"` for historical, `"Predicted_Sales"`
   for predicted) — this is why the same logic never has to be written twice.
2. **Reasoning, not just facts** — instead of only saying "Region North has
   the highest sales", the function drills one level deeper with extra
   `.groupby()` calls on `["Region","Category"]` and `["Region","Product"]`
   to explain *why*: which category and product actually drove that result.
   The same applies to the weakest region, the best/weakest category, and
   the top customer (including which region and category that customer
   prefers) — this is the **Business Decision Engine**, the layer that turns
   numbers into decisions, which is what separates this project from a plain
   data-analysis script.

---

### Section 16 — Save Report (Menu Option 14)

Every important line generated throughout the session was collected into the
`report_lines` list via `add_line_to_report()`. This option writes that list
into `business_report.txt` using Python's built-in `open()`, `.write()`, and
`.close()` file functions — no external library needed for plain text files.

---

### Sections 17 & 18 — Menu Display and Main Loop

`print_main_menu()` simply prints the menu text. `main()` contains a
`while` loop that keeps showing the menu and reading the user's choice with
`input()`, using a long `if / elif` chain to call the correct function, until
the user enters `15` and the loop variable `program_running` is set to
`False`.

---

### Section 19 — Detailed Drill-Down Features (Menu Options 4–9)

Several menu options ask an extra `yes`/`no` question, or automatically print
an additional cross-breakdown table, to answer more specific business
questions than a single "best/worst" statement can:

| Menu Option | Extra detail added |
|---|---|
| 4. Product Analysis | Optionally shows a **Region × Category** table (best/weakest category per region), and lets you look up the exact Sales/Profit/Quantity for one specific Product + Category + Region combination |
| 5. Category Analysis | Shows a **Category × Region** table — for every category, which region sells the most and least of it |
| 6. Region Analysis | Shows each region's **top-selling Category and top-selling Product** |
| 7. Customer Analysis | Shows a table of each region's **most popular category and top-spending customer** |
| 8. Monthly Sales Trend | Displays **month names** instead of numbers, shows each month's top category and top product within it, and each region's most-liked category |
| 9. Profit Analysis | Leads with the **highest/lowest profit Region and Category** before the overall margin and product-level profit figures |

All of these use the same core techniques already explained above —
`.groupby()` on two columns at once (e.g. `["Region","Category"]`), then
`.loc[]` to pull out one group's rows and `.idxmax()` / `.idxmin()` to find
the best/worst label inside it — just applied one level deeper than the
plain single-column grouping used elsewhere.

---

## 3. Function Glossary (every pandas/numpy/sklearn function used)

| Function | What it does |
|---|---|
| `pd.read_csv()` | Reads a CSV file into a DataFrame (table) |
| `pd.to_datetime()` | Converts text into a real date type |
| `.dt.month` / `.dt.year` | Extracts month/year number from a date column |
| `.groupby()` | Groups rows that share the same value in a column, like an Excel PivotTable |
| `.sum()` | Adds up all values in a column (or group) |
| `.mean()` | Calculates the average |
| `.max()` / `.min()` | Finds the largest / smallest value |
| `.idxmax()` / `.idxmin()` | Finds the **label** (name) of the row with the largest / smallest value |
| `.sort_values()` | Arranges values from smallest to largest, or largest to smallest |
| `.head(n)` | Shows the first `n` rows |
| `.tail(n)` | Shows the last `n` rows |
| `.describe()` | Gives count, mean, min, max, and quartiles for numeric columns |
| `.isnull().sum()` | Counts how many missing (empty) values are in each column |
| `.nunique()` | Counts how many different unique values exist in a column |
| `.unique()` | Lists the different unique values in a column |
| `.map()` | Replaces each value in a column using a dictionary (e.g. text → number) |
| `.fillna()` | Replaces missing/empty values with a given value |
| `np.where(condition, a, b)` | Creates a new value: `a` if the condition is true, otherwise `b` |
| `LinearRegression().fit()` | Trains a regression model to learn the relationship between inputs and a number output |
| `LinearRegression().predict()` | Uses a trained model to estimate a number for new input data |
| `KMeans().fit()` | Groups data into a fixed number of clusters based on similarity |
| `RandomForestClassifier().fit()` | Trains many small decision trees on random slices of data and combines their votes to classify data into categories |
| `.predict()` (Random Forest) | Uses the trained forest of trees (majority vote) to classify new data |
| `plt.bar() / plt.plot() / plt.pie() / plt.hist() / plt.scatter()` | Draw a bar / line / pie / histogram / scatter chart |
| `plt.savefig()` | Saves the current chart as an image file |

---

## 4. Algorithm (step-by-step, plain English)

```
START

STEP 1  : Show the main menu to the user
STEP 2  : Read the user's menu choice

STEP 3  : IF choice = Load Dataset
              Read CSV file using pandas
              Convert Order_Date to a real date
              Create Month and Year columns
              Mark dataset_loaded = True

STEP 4  : IF choice = Dataset Info / Summary / Product / Category /
              Region / Customer / Monthly Trend / Profit Analysis
              IF dataset_loaded = False
                  Show message "please load dataset first"
              ELSE
                  Group data as required (by Product / Region / etc.)
                  Calculate sum, mean, max, min as required
                  Sort and display the top and bottom performers
                  IF the option supports it, group by TWO columns
                      (e.g. Region + Category) for a detailed breakdown
                  Store key insights into report_lines

STEP 5  : IF choice = Visual Graph Reports
              Draw and save Bar, Line, Pie, Histogram, Scatter charts
              directly in the current folder

STEP 6  : IF choice = Machine Learning Analysis
              Convert Region and Category text into numbers
              Train Linear Regression model to predict Sales
              Train Linear Regression model to predict Profit
              Group regions by total Sales/Profit and run KMeans
                  to label each region as High / Medium / Low performance
              Create a High/Low value label using the median Sales value
              Train Random Forest model (100 trees) on that label
              Mark models_trained = True

STEP 7  : IF choice = Predict from New CSV
              IF models_trained = False
                  Show message "please train models first"
              ELSE
                  Read the new CSV file
                  Encode its Region/Category using the same maps as training
                  Use trained models to predict Sales, Profit, Performance
                  Summarize predictions by Region and Category
                  Find the top/weakest Product inside the best/weak
                      Region and best/weak Category
                  Save predictions to a new CSV file
                  Draw and save a prediction graph
                  Store the predicted data for use in Business Suggestions

STEP 8  : IF choice = Business Suggestions
              Ask the user: Historical data, Predicted data, or Both?
              FOR each chosen dataset:
                  Find best/worst Region, Category, Customer
                  Find the Category/Product that explains WHY each
                      Region is strong or weak
                  Print a labeled, reasoned recommendation for each
                  Store each suggestion into report_lines

STEP 9  : IF choice = Save Report
              Write every collected line in report_lines to a text file

STEP 10 : IF choice = Exit
              Print goodbye message
              Stop the loop

STEP 11 : Repeat from STEP 1 until the user chooses Exit

END
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A[Start Program] --> B[Show Main Menu]
    B --> C{User Choice}

    C -->|1| D[Load Dataset]
    D --> B

    C -->|2 to 9| E{Dataset Loaded?}
    E -->|No| E1[Show: Please load dataset first]
    E1 --> B
    E -->|Yes| F[Group / Summarize Data<br/>sum, mean, max, min, sort]
    F --> F1[Optional: Group by TWO columns<br/>for detailed drill-down table]
    F1 --> B

    C -->|10| G[Draw & Save Bar, Line, Pie,<br/>Histogram, Scatter Charts]
    G --> B

    C -->|11| H[Encode Region & Category to Numbers]
    H --> H1[Train Linear Regression<br/>Sales Model & Profit Model]
    H1 --> H2[Group Regions & Run KMeans<br/>High / Medium / Low Performance]
    H2 --> H3[Create High/Low Label<br/>Train Random Forest, 100 trees]
    H3 --> H4[models_trained = True]
    H4 --> B

    C -->|12| I{Models Trained?}
    I -->|No| I1[Show: Please train models first]
    I1 --> B
    I -->|Yes| J[Read New CSV & Encode Columns]
    J --> J1[Predict Sales, Profit, Performance]
    J1 --> J2[Find Top/Weakest Product inside<br/>best/weak Region and Category]
    J2 --> J3[Save Predictions CSV & Graph<br/>Store predicted_data for Suggestions]
    J3 --> B

    C -->|13| K{Which Dataset?}
    K -->|Historical| K1[Use sales_data]
    K -->|Predicted| K2{Predicted Data<br/>Available?}
    K2 -->|No| K3[Show: Run Option 12 first]
    K3 --> B
    K2 -->|Yes| K4[Use predicted_data]
    K -->|Both| K5[Use sales_data AND predicted_data]
    K1 --> M
    K4 --> M
    K5 --> M
    M[Find Best/Worst Region, Category,<br/>Customer + WHY, via 2-column groupby]
    M --> M1[Print Labeled, Reasoned<br/>Business Recommendations]
    M1 --> B

    C -->|14| N[Write report_lines to Text File]
    N --> B

    C -->|15| O[Print Goodbye Message]
    O --> P[End Program]

    C -->|Invalid| Q[Show: Invalid Choice]
    Q --> B
```

---

## 6. Possible Viva Questions and Answers

**Q1. Why did you not use classes / OOP in this project?**
A. The project was designed to be beginner-friendly for a first-year
B.Tech evaluation. Using simple functions and global variables makes the
code easier to read, trace, and explain line-by-line without needing to
first understand OOP concepts like objects, `self`, and inheritance.

**Q2. What is a DataFrame?**
A. A DataFrame is pandas' main data structure — a 2-dimensional table with
labeled rows and columns, similar to a spreadsheet, that supports fast
filtering, grouping, and mathematical operations.

**Q3. What does `groupby()` do, and why is it important here?**
A. It splits the data into groups based on a column's values (for example,
one group per Region), so that operations like `sum()` or `mean()` are
calculated separately for each group — this is how we get "Sales per
Region" instead of one single overall total.

**Q4. What is the difference between `idxmax()` and `max()`?**
A. `max()` returns the largest **value** itself, while `idxmax()` returns
the **label** (index) where that largest value occurs — for example, the
region *name* that has the highest sales, not just the sales number.

**Q5. Why do you convert Region and Category into numbers before Machine
Learning?**
A. Machine Learning algorithms in scikit-learn perform mathematical
calculations internally, so they require numeric input. Text values like
"North" or "Electronics" must first be encoded into numbers using a mapping
dictionary before they can be used as model inputs.

**Q6. What is the difference between Linear Regression, KMeans, and
Random Forest in this project?**
A. Linear Regression is *supervised* learning used to predict a continuous
number (Sales, Profit). KMeans is *unsupervised* learning used to group
similar regions together without any predefined labels. Random Forest is
*supervised* learning used for classification — predicting a category
(High Value vs Low Value order).

**Q7. What does `model.fit()` do?**
A. It is the training step. The model examines the historical input data
and the corresponding known output values, and learns the mathematical
relationship between them so it can later make predictions on new data.

**Q8. What does `model.predict()` do?**
A. It applies the relationship learned during `fit()` to brand-new input
data (data the model has never seen) and returns an estimated output value.

**Q9. Why does the program train models on historical data before
predicting on a new CSV file?**
A. The model must first learn the patterns of what has already happened
(training). Only after training can it generalize those patterns to
estimate outcomes for new, unseen orders — this mirrors how real businesses
use past sales history to forecast future performance.

**Q10. How does KMeans decide how many clusters to create?**
A. In this project, the number of clusters is fixed by the programmer using
`n_clusters=3`, representing High, Medium, and Low performance groups. The
algorithm itself only decides *which* region goes into *which* of those 3
groups, based on similarity in total Sales and Profit.

**Q11. What is `max_depth` in Random Forest, and why did you limit it?**
A. `max_depth` limits how many yes/no questions deep each individual tree
inside the forest can go. It was limited to 4 to keep every tree simple,
fast, easy to explain in a viva, and to avoid overfitting (memorizing the
training data instead of learning general patterns).

**Q11b. What is `n_estimators` in Random Forest?**
A. `n_estimators` is the number of individual decision trees the Random
Forest builds and combines. This project uses `n_estimators=100`, meaning
100 separate small trees are trained, each on a random slice of the data,
and their predictions are combined by majority vote for the final answer.

**Q12. What is overfitting?**
A. Overfitting happens when a model learns the training data too precisely,
including its noise and randomness, so it performs very well on data it has
already seen but performs poorly on new, unseen data.

**Q13. Why do you use `random_state=42` in KMeans and Random Forest?**
A. Some ML algorithms have a random starting point. Setting `random_state`
to a fixed number ensures the results are reproducible — running the
program again gives the same output every time, which is important for
consistent evaluation and demonstration.

**Q14. What is the purpose of the `Month` and `Year` columns?**
A. They are derived from `Order_Date` so the program can group sales by
calendar month or year to detect seasonal trends, such as which months are
strongest or weakest for the business.

**Q15. Why is Profit Analysis kept separate from Sales analysis?**
A. A product can have high Sales but a low profit margin, or low Sales but
a high margin. Analyzing them separately gives management a fuller picture
before deciding which products or categories to promote or discontinue.

**Q16. What would happen if the user tries Option 12 without first
running Option 11?**
A. The program checks the `models_trained` flag. If it is `False`, it shows
a message asking the user to train the models first (Option 11) instead of
crashing, because no trained model exists yet to make a prediction.

**Q17. Why did you use `.fillna(0)` when encoding the new CSV file?**
A. If the new/future CSV contains a Region or Category value that never
appeared in the historical training data, the mapping dictionary would not
have an entry for it, producing a missing value. `.fillna(0)` replaces any
such missing encoded value with 0 so the program can still make a
prediction instead of crashing.

**Q18. What is the difference between supervised and unsupervised
learning, using examples from your project?**
A. In supervised learning, the model is given both the input and the
correct answer during training (Linear Regression is given historical
Sales/Profit as the answer; Random Forest is given the High/Low label).
In unsupervised learning, no answer/label is given — the model finds
structure on its own (KMeans grouping regions by similarity in Sales and
Profit, without being told which is "good" or "bad").

**Q19. Why did you save the graphs as files instead of just showing them
on screen?**
A. Saving with `plt.savefig()` lets the graphs be reused later — included
in a report, a presentation, or reviewed after the program has closed —
rather than disappearing once the console window changes.

**Q20. What is the business value of the "Business Suggestions" menu
option?**
A. It converts raw statistics into direct, plain-English management
recommendations (e.g., "increase marketing in Region South"), which is the
core goal of this project: helping a company make decisions, not just view
numbers and graphs.

**Q21. How does the program handle a user entering an invalid menu
choice?**
A. The main loop's `if / elif` chain ends with an `else` clause that prints
"Invalid choice" and simply redisplays the menu, so the program never
crashes on bad input.

**Q22. What is the difference between `.head()` and `.tail()`?**
A. `.head(n)` shows the first `n` rows of a sorted or unsorted table
(commonly the top performers after sorting), while `.tail(n)` shows the
last `n` rows (commonly the bottom/weakest performers after sorting).

**Q23. Why did you use a median value (not average) to define High/Low
value orders for the Random Forest?**
A. The median splits the data into two exactly equal-sized halves (50% above,
50% below), giving a clean, balanced High/Low label for the classifier to
learn from, regardless of a few very large or very small outlier orders that
could otherwise skew a simple average-based cutoff.

**Q24. Why use a Random Forest instead of a single Decision Tree?**
A. A Random Forest trains many small Decision Trees on random subsets of
data and combines their predictions by majority vote, generally giving more
stable and accurate results than one single tree, which can be thrown off
by a few noisy or unusual rows in the training data — at the cost of being
slightly less
easy to visualize/explain than one tree alone.

**Q25. What real-world business decisions does this project help with?**
A. Stock/inventory allocation (which region needs more stock), marketing
budget allocation (which region/category needs more promotion), product
strategy (which products to expand or discontinue), and customer retention
(identifying and rewarding top revenue-contributing customers).
