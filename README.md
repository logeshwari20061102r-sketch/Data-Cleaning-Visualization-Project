# 🧹📊 Data Cleaning & Visualization Project — Retail Sales

A complete, beginner-friendly data analysis project: generate a messy raw
dataset, clean it step by step with clearly explained logic, then explore
and visualize it to tell a data-driven story. Built with **Python, Pandas,
Matplotlib, and Seaborn**.

This project is designed so you can **learn while you build** — every script
is heavily commented and explains *why* each decision was made, not just
*what* the code does.

---

## 🎯 What This Project Covers

- Handling **missing values** (with a different, justified strategy per column)
- Detecting and treating **duplicates** (exact duplicates + near-duplicate IDs)
- Detecting and treating **outliers** using the IQR method (done correctly —
  per category, not blindly on the whole column)
- Fixing **inconsistent formatting** (mixed date formats, inconsistent text casing/whitespace)
- **Exploratory Data Analysis (EDA)** with Pandas
- **Visualization** with Matplotlib & Seaborn (bar charts, line charts, pie
  charts, box plots, histograms, heatmaps)
- Building a combined **dashboard image**
- **Storytelling with data** — turning charts into plain-English insights

---

## 📁 Project Structure

```
data-cleaning-viz-project/
│
├── data/
│   ├── raw_sales_data.csv            # Messy raw dataset (generated)
│   ├── cleaned_sales_data.csv        # Cleaned, analysis-ready dataset
│   └── cleaning_log.txt              # Full text log of every cleaning step
│
├── notebooks/
│   └── data_cleaning_and_eda_walkthrough.ipynb   # Interactive, cell-by-cell version
│
├── src/
│   ├── generate_raw_data.py          # Creates the messy raw dataset
│   ├── clean_data.py                 # Cleans data/raw_sales_data.csv
│   └── visualize.py                  # EDA + charts + dashboard
│
├── visuals/
│   ├── 01_revenue_by_category.png
│   ├── 02_monthly_revenue_trend.png
│   ├── 03_orders_by_region.png
│   ├── 04_price_distribution_by_category.png
│   ├── 05_customer_age_distribution.png
│   ├── 06_units_sold_by_product.png
│   ├── 07_correlation_heatmap.png
│   └── dashboard.png                 # All key charts combined into one image
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🗂️ About the Dataset

`generate_raw_data.py` creates a **synthetic retail sales dataset** (1000+
orders) that deliberately contains realistic problems, so you can practice
fixing exactly the kind of mess you'll see in real jobs:

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| CustomerName | Customer's full name |
| CustomerAge | Customer's age |
| Product | Product purchased (10 products) |
| Category | Electronics / Furniture / Footwear / Accessories |
| Quantity | Units ordered |
| Price | Unit price (₹) |
| OrderDate | Date of order |
| Region | North / South / East / West |

**Problems intentionally injected into the raw data:**
- Missing values in `CustomerAge`, `Price`, `Region`, `Category`, `CustomerName`
- Inconsistent casing/whitespace in `Region` (e.g. `"east"`, `"  EAST "`, `"East"`)
- Three different date formats mixed together in `OrderDate`
- A handful of unrealistic outliers in `Price` and `Quantity`
- Exact duplicate rows, plus a few duplicate `OrderID`s with conflicting data

> In a real project you would **not** run `generate_raw_data.py` — you'd
> already have a raw file from a database export, client, or API. It's
> included here purely so this project is fully reproducible for learning.

---

## 🚀 How to Run

### 1. Set up the environment
```bash
git clone <your-repo-url>
cd data-cleaning-viz-project
python -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Generate the raw dataset
```bash
python src/generate_raw_data.py
```
This creates `data/raw_sales_data.csv`.

### 3. Clean the data
```bash
python src/clean_data.py
```
This reads the raw CSV, cleans it, and writes:
- `data/cleaned_sales_data.csv`
- `data/cleaning_log.txt` (a readable log of every decision made)

### 4. Visualize & explore
```bash
python src/visualize.py
```
This reads the cleaned CSV and saves 7 individual charts plus one combined
`visuals/dashboard.png`, and prints key insights to the console.

### 5. (Optional) Explore interactively
Open the notebook for a cell-by-cell walkthrough you can tweak and experiment with:
```bash
jupyter notebook notebooks/data_cleaning_and_eda_walkthrough.ipynb
```

---

## 🧽 Cleaning Strategy — The "Why" Behind Every Step

Good data cleaning isn't about applying one generic rule everywhere — it's
about picking the *right* method for each column and situation, and being
able to justify it. Here's the reasoning used in `clean_data.py`:

| Issue | Column(s) | Strategy | Why |
|---|---|---|---|
| Exact duplicate rows | all | Drop | Identical rows add no information and would double-count sales |
| Duplicate OrderIDs | OrderID | Keep last occurrence | Assumes the later entry is the corrected/updated one |
| Inconsistent casing/whitespace | Region, Category, Product, CustomerName | `.strip()` + `.title()` | `"east"` and `"East"` should be treated as the same category |
| Mixed date formats | OrderDate | `pd.to_datetime(..., format="mixed")` | Lets pandas parse each row's own format instead of forcing one format on all rows |
| Missing numeric value (general) | CustomerAge | Fill with **median** | Median is robust to outliers, unlike the mean |
| Missing numeric value (product-dependent) | Price | Fill with **median price of that same product** | A missing laptop price should look like other laptop prices, not the average of everything |
| Missing categorical value | Region, Category | Fill with **mode** (most frequent value) | Reasonable default when we have no other signal |
| Missing identifier (can't be guessed) | CustomerName | Label as `"Unknown Customer"` | Preserves the sale record instead of deleting valid revenue data |
| Outliers | Price | **IQR method, computed per Category** | Price naturally varies a lot by category — a global IQR bound would wrongly flag genuinely expensive electronics as errors |
| Outliers | Quantity | **IQR method, single global bound** | Quantity isn't category-dependent, so one rule is appropriate |

> 💡 **Key lesson from this project:** When we first tried an outlier check
> using the whole `Price` column, it wrongly flagged over 170 legitimate
> electronics prices simply because they were higher than furniture/footwear
> prices. Splitting the check by `Category` brought that down to just 8 true
> outliers. Always ask: *"is this variable naturally grouped, and should my
> statistical rule respect those groups?"*

---

## 📊 The Dashboard

`visuals/dashboard.png` combines six of the most useful charts into a single
image — the kind of one-pager you might share in a status update or put in a
slide deck:

1. **Total Revenue by Category** — which product category makes the most money
2. **Monthly Revenue Trend** — seasonality across the year
3. **Share of Orders by Region** — where customers are concentrated
4. **Price Distribution by Category** — spread and remaining variability per category
5. **Customer Age Distribution** — who the typical customer is
6. **Correlation Heatmap** — relationships between Price, Quantity, Revenue, and Age

---

## 🔍 Sample Key Insights

(Generated automatically by `visualize.py` — your exact numbers may vary
slightly since the raw data uses a fixed random seed, but the shape of the
findings will match.)

- Electronics is the highest-revenue category, contributing by far the
  largest share of total sales.
- Revenue shows month-to-month fluctuation across the year, with an
  identifiable peak month.
- One region places noticeably more orders than the others, suggesting the
  customer base is not evenly spread geographically.
- Running Shoes is the best-selling product by number of units.
- Average customer age sits solidly in the 35–45 range.

This is where **you** come in — open `visuals/dashboard.png`, look at each
chart, and practice writing 3–5 of your own insights in plain English. That
translation from "chart" to "so what does this mean for the business" is the
most valuable skill in this whole project.

---

## 🧠 What You'll Learn

- How to reason about **missing data** column-by-column instead of using one
  blanket rule (`dropna()` everywhere is rarely the right answer)
- Why **outlier detection needs context** (grouping by category, business
  domain knowledge)
- How to handle **messy real-world text and date formats**
- How to go from a cleaned DataFrame to **meaningful, labeled charts**
- How to build a simple **dashboard** for reporting
- How to **document your process** (the cleaning log is something you can
  literally show in an interview to prove your reasoning)

---

## ⬆️ Uploading to GitHub

```bash
cd data-cleaning-viz-project
git init
git add .
git commit -m "Initial commit: data cleaning & visualization project"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

Tips for a good repo:
- Keep `data/raw_sales_data.csv` and `data/cleaned_sales_data.csv` in the
  repo (they're small) so anyone can review your before/after without
  re-running scripts.
- Add `visuals/dashboard.png` directly in this README (GitHub renders images
  automatically) using: `![Dashboard](visuals/dashboard.png)`
- Consider adding a short "Skills Demonstrated" section to your README
  tailored to the job/role you're targeting (Data Analyst, Data Scientist, etc.)

---

## 🛠️ Tech Stack

- Python 3.12
- Pandas — data manipulation & cleaning
- NumPy — numeric operations
- Matplotlib & Seaborn — visualization
- Jupyter — interactive notebook walkthrough

---

## 📄 License

Free to use and adapt for learning, portfolio, or teaching purposes.
