# 📱 My Shoppie: Mobile Store Data Analytics Project

An end-to-end data analytics portfolio project for a mobile phone store, using **Python, SQL and Power BI**: from raw order data to a neon-styled interactive dashboard, a report and a presentation.

> The data is **synthetic sample data** created for this project. It does not describe any real business or brand performance.

![Project workflow](images/workflow.png)

## 📌 Project overview

- ✅ **Python:** clean the data, engineer features, explore it visually and load it into SQL.
- ✅ **SQL:** answer 13 business questions on revenue, products, customers, loyalty and returns.
- ✅ **Power BI:** 4-page dashboard with slicers, page navigation and 18+ visual types.
- ✅ **Report and presentation:** findings and recommendations.

## 🏆 Headline results

| Net revenue | Net profit | Margin | Orders | Customers | Avg rating |
|---|---|---|---|---|---|
| ₹10.03 Cr | ₹1.36 Cr | 13.6% | 5,000 | 1,436 | 4.02 ★ |

## 📊 Dashboard preview

These screenshots are from the **web companion** (`Web_Dashboard/index.html`), which shares the Power BI layout and backgrounds. Power BI draws the charts in its own style.

![Overview](images/1_overview.png)
![Products](images/2_products.png)
![Customers](images/3_customers.png)
![Operations](images/4_operations.png)

## 📁 Files

| File | What it is |
|---|---|
| `my_shoppie_mobile_sales.csv` | Raw dataset (5,025 rows, 29 columns) |
| `my_shoppie_cleaned.csv` | Cleaned dataset made by the notebook (5,000 rows, 35 columns) |
| `My_Shoppie_Analysis.ipynb` | Python cleaning, EDA and SQL load |
| `my_shoppie_sql_queries.sql` | 13 business questions (PostgreSQL) |
| `PowerBI_Dashboard/` | Power BI Project (`My_Shoppie.pbip`) |
| `Web_Dashboard/index.html` | Browser version of the dashboard |
| `Business Problem Document.pdf` | Problem statement and deliverables |
| `My Shoppie Analysis Report.pdf` | Full project report |
| `My-Shoppie-Analysis.pptx` | Presentation |

## 🗂️ Data dictionary (raw file)

| Group | Columns |
|---|---|
| Order | Order ID, Order Date, Order Status, Sales Channel, Payment Method, Delivery Type, Delivery Days, Marketing Source |
| Customer | Customer ID, Age, Gender, City, State, Shoppie Plus Member |
| Product | Brand, Model, Category, Ram GB, Storage GB, Color |
| Money | Quantity, Unit Price (INR), Discount Percent, Discount Amount (INR), Total Amount (INR), Cost Amount (INR) |
| Experience | Review Rating, Extended Warranty, Exchange Offer |

**Net revenue** and **net profit** count delivered orders only.

## 🛠️ How to use

### 1. Clone
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
```

### 2. Python
Open `My_Shoppie_Analysis.ipynb` and run all cells. It uses SQLite by default, so no database setup is needed.

### 3. SQL (PostgreSQL)
Create a database named `my_shoppie`, then set these before starting Jupyter:
```bash
export DB_ENGINE=postgresql DB_PASSWORD=your_password    # Windows PowerShell: $env:DB_ENGINE="postgresql"
pip install psycopg2-binary
```
Run the notebook, then run `my_shoppie_sql_queries.sql` in pgAdmin or `psql`.

### 4. Power BI
1. Install the latest **Power BI Desktop** (Windows).
2. Open `PowerBI_Dashboard/My_Shoppie.pbip`.
3. Click **Refresh** (the data is stored inside the model, so no file path or database is needed).
4. Use the page tabs (**Ctrl+click** in Desktop) and the Year, Channel, Brand and City slicers.
5. Optional: **File → Save as → .pbix**.

If your version does not open the project, turn on the *Power BI Project (.pbip)* and *enhanced report format (PBIR)* options under **File → Options → Preview features**, then restart.

To use a database instead of the embedded data, change the `Sales` query source in **Transform data** to your `sales` table.

### 5. Web dashboard
Open `Web_Dashboard/index.html` in any browser. Click charts to cross-filter, and use **Reset** to clear.

## 💡 Key insights
- Apple, Samsung and OnePlus bring 74% of revenue.
- October and November average 1.8 times the revenue of other months.
- Accessories earn a 35% margin but only 1.1% of revenue.
- Online orders are returned about 8% of the time, against 3% in store.

## 📜 License
MIT
