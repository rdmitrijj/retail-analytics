# Online Retail Analysis: Sales, Retention and Customer Segments

A data analysis project in Python (pandas) on two years of real transactions from a UK online gift shop.
I cleaned about 1 million raw sales records and answered four business questions about revenue, products,
markets and customers.

## Business questions

1. **How much does the shop sell, and how does it change over time?** (revenue, orders, customers, average order value per month)
2. **What sells, and where?** (top 10 products, top countries, UK vs rest of the world)
3. **Do new customers come back?** (monthly cohort retention)
4. **Which customers matter most?** (RFM segmentation: Champions, Loyal, At Risk, Lost, ...)

## Key insights

All numbers are calculated in [`notebooks/03_analysis.ipynb`](notebooks/03_analysis.ipynb), based on identified customers with cancellations excluded.

- **A £16.8M business that stayed flat.** Over Dec 2009 - Dec 2011 the shop sold **£16,783,960** to **5,852** customers in **36,591** orders (average order **£458.69**). Comparing the two full years (Dec-Nov), revenue changed by **-2.7%** while the number of customers grew by **+1.3%**.
- **Sales are strongly seasonal.** Revenue peaks every November: **£1,155,978** in Nov 2010 and **£1,136,534** in Nov 2011, compared with **£442k - £659k** per month in Jan - Aug 2011.
- **The UK is almost the whole business.** The UK brings **83.4%** of revenue and **91.1%** of customers. The biggest foreign markets are EIRE (**3.5%**) and the Netherlands (**3.3%**).
- **Most new customers don't come back the next month.** On average only **20.4%** of new customers (cohorts from Jan 2010 onwards) buy again in the month after their first purchase.
- **A small group of customers drives most revenue.** **Champions** are **12.9%** of customers but bring **55.8%** of revenue. The **At Risk** group (**15.1%** of customers, **12.6%** of revenue) used to buy often but last ordered **276 days** ago on average: a clear target for a win-back campaign.

## Charts

### Monthly revenue
![Monthly revenue trend](images/monthly_revenue.png)

### Revenue by country
![Revenue by country](images/top_countries.png)

### Customer retention by cohort
Each row is a group of customers who made their first purchase in the same month. Each cell shows the % of
that group who bought again 1, 2, 3 ... months later.

![Cohort retention heatmap](images/cohort_retention.png)

### Customer segments (RFM)
![RFM segments](images/rfm_segments.png)

The top 10 products chart is in [`images/top_products.png`](images/top_products.png).

## Dataset

- **Name:** Online Retail II
- **Source:** UCI Machine Learning Repository - <https://archive.ics.uci.edu/dataset/502/online+retail+ii> (donated by Daqing Chen)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Content:** every transaction of a UK-based online shop selling gift-ware, 01 Dec 2009 - 09 Dec 2011.
  1,067,371 rows in two Excel sheets. Many customers are wholesalers.
- **Columns:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price` (£ per unit), `Customer ID`, `Country`

The data is **not** included in this repository. To download it:

1. Open the [dataset page](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and click **Download**.
2. Unzip the file.
3. Put `online_retail_II.xlsx` into the folder `data/raw/` of this project.

## Data cleaning summary

Each step is explained in [`notebooks/02_cleaning.ipynb`](notebooks/02_cleaning.ipynb).

| Step | Why | Rows removed | Rows left |
|---|---|---:|---:|
| Raw data | both Excel sheets combined | - | 1,067,371 |
| 1. Remove full duplicates | the two sheets overlap (1-9 Dec 2010) and some lines were recorded twice | 34,335 | 1,033,036 |
| 2. Remove cancellations | invoices starting with "C" are cancellations/returns; the project measures gross sales | 19,104 | 1,013,932 |
| 3. Remove missing Customer ID | customer analysis needs to know who bought | 234,437 | 779,495 |
| 4. Remove quantity or price ≤ 0 | stock corrections and accounting entries, not sales | 70 | 779,425 |
| 5. Remove non-product codes | postage, bank charges, manual adjustments, gift vouchers are not products | 2,846 | 776,579 |
| 6. Remove lines worth > £25,000 | 3 huge orders that were cancelled by the same customer the same day | 3 | 776,576 |

**Result:** 776,576 clean rows (72.8% of the raw data), checked with automatic validation tests.

## Project structure

```
retail-analytics/
├── data/                 # not in Git, see "Dataset"
│   ├── raw/              # online_retail_II.xlsx
│   └── processed/        # parquet files created by the notebooks
├── images/               # charts used in this README
├── notebooks/
│   ├── 01_load_and_explore.ipynb   # load the Excel file, data-quality profile
│   ├── 02_cleaning.ipynb           # step-by-step cleaning + validation
│   └── 03_analysis.ipynb           # KPIs, trends, cohorts, RFM, insights
├── requirements.txt
└── README.md
```

## How to run

You need Python 3.12 or newer and [VS Code](https://code.visualstudio.com/) with the **Python** and **Jupyter** extensions.

1. Clone the repository and download the data (see [Dataset](#dataset)).
2. Create a virtual environment and install the libraries (in a terminal, from the project folder):

   ```bash
   python -m venv venv
   source venv/Scripts/activate    # Windows (Git Bash)
   # source venv/bin/activate      # macOS / Linux
   pip install -r requirements.txt
   ```

3. Open the project folder in VS Code.
4. Open `notebooks/01_load_and_explore.ipynb`, click **Select Kernel** (top right) and choose the `venv` Python environment.
5. Click **Run All**. Then do the same for `02_cleaning.ipynb` and `03_analysis.ipynb`, **in this order**:
   each notebook creates the file the next one needs.

Notebook 01 takes about a minute because it reads the large Excel file; the others take a few seconds.

## Tech stack

- **Python 3.12+**
- **pandas**: loading, cleaning and analysing the data
- **NumPy**: numerical backend for pandas
- **Matplotlib**: charts
- **openpyxl**: reading the Excel file
- **PyArrow**: saving and loading Parquet files
- **Jupyter notebooks in VS Code** (ipykernel)
