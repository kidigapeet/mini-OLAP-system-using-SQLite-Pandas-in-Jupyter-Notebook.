# DSA 2040A — OLAP Assignment -Peter kidiga 341

This project demonstrates **OLAP (Online Analytical Processing)** using **SQLite + Pandas**.  
It covers **ROLAP, MOLAP, HOLAP** approaches and the main OLAP operations:  
**Slice, Dice, Roll-Up, Drill-Down**.  
Visualizations are included for better insights.

---

## 📂 Project Structure
- `olap_assignment.ipynb` → Main notebook (or `.py` script version) with all code
- `olap_assignment.db` → SQLite database (auto-created when running the notebook)
- `cube_category_year.csv` → MOLAP cube saved as CSV
- `holap_summary_2024.csv` → HOLAP results saved as CSV
- `README.md` → Project documentation

---

## 🗄️ Database Schema
We use a **star schema** with one fact table (`sales`) and two dimensions (`products`, `dates`).

- **Products Dimension**
  - `product_id` (PK)
  - `name`
  - `category`
  - `price`

- **Dates Dimension**
  - `date` (PK)
  - `year`
  - `month`
  - `quarter`

- **Sales Fact Table**
  - `sale_id` (PK)
  - `date` (FK → dates)
  - `product_id` (FK → products)
  - `quantity`
  - `revenue`

---

## 📊 OLAP Approaches

### 🔹 ROLAP (Relational OLAP)
Runs **SQL queries directly on SQLite**.

Examples:
```sql
-- 1. Average revenue by category
SELECT p.category, AVG(s.revenue) AS avg_revenue
FROM sales s
JOIN products p ON s.product_id = p.product_id
GROUP BY p.category;

-- 2. Total revenue by year
SELECT d.year, SUM(s.revenue) AS total_revenue
FROM sales s
JOIN dates d ON s.date = d.date
GROUP BY d.year;

-- 3. Best-selling product per category
SELECT p.category, p.name, SUM(s.revenue) AS total_rev
FROM sales s
JOIN products p ON s.product_id = p.product_id
GROUP BY p.category, p.name;
🔹 MOLAP (Multidimensional OLAP)

Uses Pandas pivot tables to build an in-memory cube.

molap_cube = pd.pivot_table(
    sales_df,
    values='revenue',
    index='category',
    columns='year',
    aggfunc=np.sum,
    fill_value=0
)


✅ Output: Category × Year revenue cube (also exported to CSV).
✅ Visualization: Heatmap of revenues by category/year.

🔹 HOLAP (Hybrid OLAP)

Combines SQL detail with Pandas aggregation.

details = pd.read_sql("SELECT s.revenue, p.category, d.month
                       FROM sales s
                       JOIN products p ON s.product_id=p.product_id
                       JOIN dates d ON s.date=d.date", conn)
holap_summary = details.groupby(['category','month']).agg({'revenue':'sum'}).reset_index()


✅ Output: Revenue trend by category/month.
✅ Visualization: Line chart of category trends.

🧮 OLAP Operations

Slice → Filter data for a single dimension (e.g., sales in 2024).

Dice → Select a subcube (e.g., Electronics category in Q1).

Roll-Up → Aggregate from product → category.

Drill-Down → Break down revenue from Year → Quarter → Month.

📈 Visualizations

Bar Chart → Average Revenue by Category

Heatmap → MOLAP Cube (Category × Year)

Line Chart → HOLAP Category Revenue Trends

🚀 How to Run

Clone this repository:

git clone https://github.com/kidigapeet/mini-OLAP-system-using-SQLite-Pandas-in-Jupyter-Notebook..git
cd DSA2040A_OLAP_Assignment


Install dependencies:

pip install pandas numpy matplotlib seaborn sqlite3


Run the notebook:

jupyter notebook olap_assignment.ipynb


Outputs:

SQLite database: olap_assignment.db

CSV exports: cube_category_year.csv, holap_summary_2024.csv

Plots displayed inline

📌 Notes

Randomized sales data is generated for demonstration.

Schema follows a star schema OLAP design.

All queries and operations can be extended for larger datasets.
