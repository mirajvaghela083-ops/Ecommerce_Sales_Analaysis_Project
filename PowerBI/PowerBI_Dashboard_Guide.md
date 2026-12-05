# Power BI Dashboard Implementation Guide: India E-Commerce Sales Analysis

## 📌 Project Overview
**Dashboard Title:** India E-Commerce Sales Analysis  
**Dataset:** `data/ecommerce_sales_cleaned.csv` (850 orders across 14 Indian states, Jan–Dec 2023)  
**Canvas Dimensions:** Standard 16:9 (`1280 x 720 px`)  
**Currency:** Indian Rupee (INR / ₹)  
**Power BI Project (`.pbip`):** `PowerBI/India_Ecommerce_Sales_Analysis.pbip` *(Double-click to open directly in Power BI Desktop 2024+)*  
**Theme File:** `PowerBI/india_ecommerce_theme.json` *(Import via **View → Themes → Browse for themes**)*  
**DAX Script:** `PowerBI/dax_measures.dax`

**Theme & Color Palette:**
- Primary Header/Nav: `#0F172A` (Slate Navy)
- Primary Sales Accent: `#2563EB` (Royal Blue)
- Indian Teal Accent: `#0D9488` (Category bars)
- State Bar Accent: `#6366F1` (Indigo)
- Positive Profit: `#10B981` (Emerald Green)
- Negative Alert: `#EF4444` (Loss / Returns)
- Card Containers: `#FFFFFF` with `8px` rounded corners and subtle drop shadows on a `#F1F5F9` canvas

---

## 1. DAX Measures (Copy & Paste Ready)

In Power BI, click **"New Measure"** on the Home tab and paste these measures (also available in `PowerBI/dax_measures.dax`):

### Measure 1: Total Sales (₹)
```dax
Total Sales = SUM(ecommerce_sales_cleaned[Sales])
```
*Format: Currency (`₹ English (India)` or custom format `₹#,##,##0.00`).*

### Measure 2: Total Profit (₹)
```dax
Total Profit = SUM(ecommerce_sales_cleaned[Profit])
```
*Format: Currency (`₹ English (India)` or custom format `₹#,##,##0.00`).*

### Measure 3: Total Orders
```dax
Total Orders = DISTINCTCOUNT(ecommerce_sales_cleaned[Order ID])
```
*Format: Whole number with comma separator (`#,##0`).*

### Measure 4: Total Customers
```dax
Total Customers = DISTINCTCOUNT(ecommerce_sales_cleaned[Customer ID])
```
*Format: Whole number (`#,##0`).*

### Measure 5: Average Order Value (AOV ₹)
```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```
*Format: Currency (`₹#,##,##0.00`).*

### Measure 6: Profit Margin %
```dax
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```
*Format: Percentage (`0.0%`).*

### Optional Helper Columns for Visual 1 (Monthly Trend)
Because `ecommerce_sales_cleaned.csv` provides `Order Date` without a pre-computed `YearMonth` column, add these calculated columns in **Table View → New Column** if you prefer a flat `YearMonth` axis over Power BI's built-in Date Hierarchy:
```dax
YearMonth = FORMAT(ecommerce_sales_cleaned[Order Date], "yyyy-MM")
Month Name = FORMAT(ecommerce_sales_cleaned[Order Date], "MMM yyyy")
Month Sort = YEAR(ecommerce_sales_cleaned[Order Date]) * 100 + MONTH(ecommerce_sales_cleaned[Order Date])
```
*(Select `Month Name` → **Column tools → Sort by column → `Month Sort`** for chronological ordering.)*

---

## 2. Dashboard Layout Structure (One Page)

```text
+-----------------------------------------------------------------------------------------------+
|  🇮🇳 India E-Commerce Sales Analysis          [Slicers: Date | State | Region | Cat | PayMethod] |
+-----------------------------------------------------------------------------------------------+
| [Total Sales]    | [Total Profit]   | [Total Orders] | [Total Customers] | [Avg Order Value]  |
|  ₹2.09 Cr        |  ₹6.75 Lakh      |   850 Orders   |   25 VIP Accounts |  ₹24,529           |
+-----------------------------------------------------------------------------------------------+
|  [Monthly Sales Trend - Line Chart]           |  [Sales by Category - Column Chart]           |
|  X: Month, Y: Total Sales                     |  X: Category, Y: Total Sales                  |
+-----------------------------------------------------------------------------------------------+
|  [Sales by State - Bar Chart]                 |  [Profit by Region - Bar] | [Order Status]    |
|  Y: State, X: Total Sales                     |  X: Region, Y: Profit     | Donut: Delivered% |
+-----------------------------------------------------------------------------------------------+
```

---

## 3. Visuals Configuration & Field Mappings

### A. Top Slicer Bar
1. **Date Slicer:** Field: `Order Date` → Style: `Between` (Slider)
2. **State Slicer:** Field: `State` → Style: `Dropdown`
3. **Region Slicer:** Field: `Region` → Style: `Dropdown`
4. **Category Slicer:** Field: `Category` → Style: `Dropdown` or `Tile`
5. **Payment Method Slicer:** Field: `Payment Method` → Style: `Dropdown` (`Cash on Delivery`, `Credit Card`, `Debit Card`, `Net Banking`, `UPI`)

### B. Top KPI Cards Row
Add 5 **Card** visuals side by side:
- **Card 1:** Field: `[Total Sales]` (Title: `Total Revenue`)
- **Card 2:** Field: `[Total Profit]` (Title: `Net Profit`)
- **Card 3:** Field: `[Total Orders]` (Title: `Total Orders`)
- **Card 4:** Field: `[Total Customers]` (Title: `Active Customers`)
- **Card 5:** Field: `[Average Order Value]` (Title: `AOV`)

### C. Visual 1: Monthly Sales Trend (Middle Left)
- **Visual Type:** Line Chart
- **X-Axis:** `Order Date` (Hierarchy: Month) or `Month Name` / `YearMonth`
- **Y-Axis:** `[Total Sales]`
- **Tooltips:** `[Total Profit]`, `[Total Orders]`
- **Formatting:** Turn Data Labels ON, Line color `#2563EB`.

### D. Visual 2: Sales by Category (Middle Right)
- **Visual Type:** Clustered Column Chart
- **X-Axis:** `Category`
- **Y-Axis:** `[Total Sales]`
- **Tooltips:** `[Total Profit]`, `[Profit Margin %]`
- **Formatting:** Data Labels ON, bar color `#0D9488`, display units: Lakhs / Millions.

### E. Visual 3: Sales by State (Bottom Left)
- **Visual Type:** Clustered Bar Chart (Horizontal)
- **Y-Axis:** `State`
- **X-Axis:** `[Total Sales]`
- **Formatting:** Data color `#6366F1`, Data labels ON.

### F. Visual 4: Profit by Region (Bottom Center)
- **Visual Type:** Clustered Column Chart
- **X-Axis:** `Region`
- **Y-Axis:** `[Total Profit]`
- **Formatting:** Data color `#10B981`, Data labels ON.

### G. Visual 5: Order Status (Bottom Right)
- **Visual Type:** Donut Chart
- **Legend:** `Order Status`
- **Values:** `[Total Orders]`
- **Formatting:** Legend position: `Right`, Detail labels: `Category + Percent of total`.

---

## 4. Verified Dataset Benchmarks (Unfiltered 2023 Totals)

Use these exact values from `data/ecommerce_sales_cleaned.csv` to validate your Power BI model after importing:

| Metric | Verified Value |
| :--- | :--- |
| **Total Sales** | `₹2,08,50,066.35` (`₹2.09 Cr`) |
| **Total Profit** | `₹6,75,411.54` (`₹6.75 Lakh`) |
| **Profit Margin %** | `3.2%` (`3.24%`) |
| **Total Orders** | `850` |
| **Total Customers** | `25` |
| **Average Order Value** | `₹24,529.49` |
| **Delivered Share** | `72.9%` (`620 / 850` orders) |
| **Top Category by Sales** | `Mobiles & Accessories` (`₹95.06 Lakh`, `3.9%` margin) |
| **Loss-Making Category** | `Home & Kitchen` (`₹18.48 Lakh` sales, `-₹67,894.62` profit, `-3.7%` margin) |
| **Top State by Sales** | `Maharashtra` (`₹42.19 Lakh`) |
| **Top Region by Profit** | `West` (`₹3.21 Lakh`) |
