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
