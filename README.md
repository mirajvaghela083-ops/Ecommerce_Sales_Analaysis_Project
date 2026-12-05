# India E-Commerce Sales Analysis (Power BI & Python)

An end-to-end data analytics and business intelligence project analyzing **850 Indian e-commerce orders** across **14 states** and **5 product categories** (Jan–Dec 2023), featuring a **Power BI Project (`.pbip`)** with Indian **Crore (`Cr`) / Lac (`Lac`)** dynamic formatting and a **Python** exploratory data analysis pipeline.

---

## Executive KPIs (FY 2023)

| KPI | Value |
| :--- | :--- |
| **Total Sales Revenue** | `₹2.09 Cr` (`₹2,08,50,066.35`) |
| **Total Net Profit** | `₹6.75 Lac` (`₹6,75,411.54`) |
| **Overall Profit Margin** | `3.24%` |
| **Total Orders** | `850` |
| **Active Customers** | `25` |
| **Average Order Value (AOV)** | `₹24,529.49` |
| **Order Delivery Rate** | `72.9%` (`620 / 850` orders delivered) |

---

## Key Business Insights

- **Top Revenue Categories:** `Mobiles & Accessories` (`₹95.06 Lac`, `3.9%` margin) and `Electronics` (`₹84.84 Lac`, `2.8%` margin) drive **86.3%** of total revenue.
- **Loss-Making Category Alert:** `Home & Kitchen` generated `₹18.48 Lac` in sales but recorded a net loss of **`-₹67,894.62`** (`-3.67%` margin), making it the top priority for pricing and return-rate optimization.
- **High-Margin Niche:** `Beauty & Personal Care` leads profitability by margin at **`23.08%`** (`₹49,377.76` profit on `₹2.14 Lac` sales).
- **Regional & State Leaders:** **Maharashtra** is the #1 state by revenue (`₹42.19 Lac`), while the **West** region delivers the highest net profit (`₹3.21 Lac`).
- **Payment Preferences:** **UPI** dominates payment share at **`38.5%`** of revenue (`360` orders), followed by **Credit Card** (`24.2%`) and **Cash on Delivery** (`20.6%`).

---

## Visual Insights (Python / Matplotlib)

| Monthly Sales Trend | Sales by Category |
| :---: | :---: |
| ![Monthly Sales Trend](images/monthly_sales_trend.png) | ![Sales by Category](images/sales_by_category.png) |

| Sales by State (Top 7) | Net Profit by Region |
| :---: | :---: |
| ![Sales by State](images/sales_by_state.png) | ![Profit by Region](images/profit_by_region.png) |

| Top 5 Products | Order Status Distribution |
| :---: | :---: |
| ![Top 5 Products](images/top_5_products.png) | ![Order Status Distribution](images/order_status_distribution.png) |

---

## Repository Structure

```text
Customer_RFM_Analysis/
├── data/
│   ├── Raw/
│   │   └── ecommerce_sales_raw.csv          # Original raw dataset
│   └── ecommerce_sales_cleaned.csv          # Cleaned dataset (850 rows, 14 columns)
├── images/                                  # Exported Matplotlib charts (300 DPI)
├── PowerBI/
│   ├── India_Ecommerce_Sales_Analysis.pbip  # Power BI Project entry point (2024+)
│   ├── India_Ecommerce_Sales_Analysis.SemanticModel/  # TMDL model, DAX measures & Cr/Lac formatting
│   ├── India_Ecommerce_Sales_Analysis.Report/         # PBIR report definition (16:9, 16 visuals)
│   ├── dax_measures.dax                     # Copy-paste DAX measures & dynamic format snippet
│   ├── india_ecommerce_theme.json           # Importable Power BI theme (#0F172A, #2563EB, #0D9488)
│   └── PowerBI_Dashboard_Guide.md           # Implementation guide & benchmark reference
├── Python/
│   └── ecommerce_sales_analysis.py          # KPI aggregation & chart generation script
├── Reports/                                 # Reserved for exported PDF/report summaries
├── SQL/                                     # Reserved for SQL analysis scripts
├── .gitignore
├── requirements.txt
└── README.md
```

---

## How to Run

### 1. Open the Power BI Dashboard (`.pbip`)
1. Open `PowerBI/India_Ecommerce_Sales_Analysis.pbip` in **Power BI Desktop (2024+)**.
   - *If prompted on earlier 2024 builds, enable **Store semantic model using TMDL format** and **Store reports using enhanced metadata format (PBIR)** under **File → Options and settings → Options → Preview features** and restart.*
2. If you cloned this repository to a different folder path, update the CSV path via **Transform data → Data source settings → Change source** and point it to `data/ecommerce_sales_cleaned.csv`.
3. Click **Refresh** on the **Home** ribbon to load data into all KPIs and visuals.

### 2. Run the Python Analysis Script
```bash
pip install -r requirements.txt
python Python/ecommerce_sales_analysis.py
```
