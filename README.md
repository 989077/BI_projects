## BI_projects
# HR - Data analytics Dashboard
Most HR dashboards stop at "how many people left."

I wanted to know why.

So I built an Employee Attrition Analytics dashboard in Power BI 
covering 1,423 employees — and a few numbers genuinely stood out.

The clearest signal in the data: employees working overtime left 
at nearly 3x the rate of those who didn't (30.6% vs. 10.4%). Not a 
weak correlation — the strongest driver in the entire dataset, and 
something leadership can directly act on.

A few more patterns worth sharing:
→ Overall attrition sits at 16.2% across the company
→ Sales Representatives had the highest turnover of any role, 
   at 39.3%
→ Employees in the lowest salary band left more than 5x as often 
   as those in the top band (21.6% vs. 3.8%)
→ Average tenure across the company is just over 7 years
<img width="1307" height="660" alt="Screenshot 2026-07-29 221200" src="https://github.com/user-attachments/assets/4e4459c4-be0f-481c-b8cf-077cf4b8171d" />


Building this pushed me deeper into DAX — writing measures for rate 
comparisons instead of raw counts, debugging a broken KPI that was 
silently returning the wrong aggregation, and designing the report 
so a hiring manager could actually act on it, not just admire it.

The story the data tells is clear: overtime and compensation are 
driving attrition here more than age or tenure ever could.

Tech stack: Power BI | DAX | Data Modeling

Final numbers for your caption
Metric	Value
Total employees analyzed	- 1,423
Employees who left	- 230
Overall attrition rate	- 16.2%
Attrition rate — overtime workers	- 30.6%
Attrition rate — non-overtime workers	- 10.4%
Highest-attrition role	Sales Representative — 39.3%
Lowest-earning salary slab attrition	- 21.6% ("Upto 5k")
Highest-earning salary slab attrition	- 3.8% ("15k+")
Avg monthly income	- $6.52K
Avg tenure	- 7.04 years
Avg age	- 36.92
### 📊 Business Intelligence & Power BI Analytics Dashboard

An interactive Power BI dashboard designed to transform raw business data into actionable insights through data modeling, DAX measures, and dynamic visualizations.

---

## 📸 Dashboard Overview
<img width="1407" height="747" alt="image" src="https://github.com/user-attachments/assets/85c52d9a-dbf1-48a6-8f40-8179ec91fdd5" />
<img width="1297" height="722" alt="Screenshot 2026-07-29 220304" src="https://github.com/user-attachments/assets/3ef201ea-5801-413c-aed0-d203e0660a39" />


---

## Key Features & Capabilities
- **Interactive Visualizations:** Dynamic filtering, drill-through capabilities, and custom KPIs.
- **Data Modeling:** Structured star-schema data architecture for efficient processing and querying.
- **Advanced DAX Measures:** Custom DAX formulas built for dynamic aggregations, time-intelligence analysis, and metric performance.
- **Data Transformation:** Automated Power Query ETL processes for data cleaning and schema standardizations.

---

## 🛠️ Tools & Technologies
- **Business Intelligence Tool:** Microsoft Power BI Desktop
- **Data Querying / ETL:** Power Query (M Language)
- **Calculations:** DAX (Data Analysis Expressions)
- **Data Sources:** Excel / CSV / SQL Database

---

## 📂 Repository Structure
```text
├── Data/                      # Sample datasets (or links to data sources)
├── Reports/                   # Power BI file (.pbix)
├── Screenshots/               # Images and visual demos of the dashboard
└── README.md                  # Project documentation
