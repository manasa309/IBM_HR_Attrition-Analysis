## HR Attrition & Workforce Cost Analysis

- **Dataset Source:** [Kaggle: IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **Live Interactive Dashboard:** [View Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiYmM2MWUwMjYtNGZiYi00MzRjLWJmMmYtODJkZDY3ZjljNDAxIiwidCI6IjBmNDMxZDgzLTE5MzctNDhiZC04NmIwLTVmZTY4MjJjZGU2OSJ9)

---

### What is Attrition?

Attrition (also called employee turnover or churn) is the rate at which employees leave a company over time—whether by resigning, retiring, or being let go—and are not immediately replaced. In this IBM HR project, attrition measures the employees who left the company (**237 out of 1,470 employees, or 16.12%**), helping HR understand why talent is walking out the door and how much it costs to replace them.

**Types of Attrition:**
- **Voluntary Attrition (Resignation):** Employees choose to leave on their own (e.g., for better pay, career growth, or due to burnout/overtime). This is usually what HR dashboards focus on fixing.
- **Involuntary Attrition (Layoff):** The company terminates the employee due to layoffs, restructuring, or poor performance.
- **Natural / Retirement Attrition (Retirement):** Employees leave due to retirement or relocation.

High attrition is expensive because losing an employee doesn't just leave an empty desk—it costs money to recruit, interview, onboard, and train a replacement (often estimated at **1.5x to 2x** the departing employee's annual salary), while also slowing down the rest of the team.

$$\text{Attrition Rate} = \frac{\text{Number of Employees Who Left}}{\text{Total Number of Employees}} \times 100$$

---

### Power BI DAX Measures (`Home -> New Measure`)

```dax
Total Employees = COUNTROWS('hr_attrition_cleaned')

Attrition Count = SUM('hr_attrition_cleaned'[Attrition_Flag])

Attrition Rate = DIVIDE([Attrition Count], [Total Employees], 0)

Total Replacement Cost = SUM('hr_attrition_cleaned'[Est_Replacement_Cost])
```

---

### Key Analytical Insights

#### 1. What "OverTime" Reveals in the Data
The `OverTime` attribute indicates whether an employee regularly works beyond their standard scheduled hours (`Yes` vs. `No`). In this IBM HR dataset, it is the single strongest behavioral predictor of employee burnout and turnover. Redistributing workload or hiring targeted support in high-overtime roles like Sales Representatives and Laboratory Technicians directly protects millions in replacement costs.

- **Massive Attrition Spike:** Employees working overtime (`Yes`) quit at roughly **3x** the rate of employees who don't (**~30.5%** attrition rate for overtime workers vs. **~10.4%** for non-overtime workers).
- **Over Half of All Turnover:** Even though overtime workers make up less than a third of the total workforce (**416 out of 1,470 employees**), they account for more than half (**127 out of 237**) of all resignations.
- **Departmental Bottlenecks:** Plotting `Department` on the X-axis with `OverTime` as the Legend immediately shows whether high turnover in a department (such as Sales or Research & Development) is a workload/staffing problem rather than just a salary issue.

#### 2. Tenure Brackets (`Tenure_Bracket`)
`Tenure_Bracket` is a custom grouping column engineered in the Python cleaning script (`cleaning.py`) that categorizes employees by how many years they have worked at the company:

- **0–2 Years:** New hires / onboarding stage
- **3–5 Years:** Early-to-mid career employees
- **6–10 Years:** Established employees
- **10+ Years:** Long-term veterans

#### 3. Burnout Matrix: Satisfaction vs. Work-Life Balance
This matrix heatmap cross-tabulates **Job Satisfaction** (rows 1 to 4, where `1 = Low` and `4 = Very High`) against **Work-Life Balance** (columns 1 to 4, where `1 = Bad` and `4 = Best`), displaying the Attrition Rate inside every combination:

- **The Burnout Danger Zone (47.06%):** Nearly half of employees with both low job satisfaction (`1`) and bad work-life balance (`1`) quit.
- **Work-Life Balance Alone Drives Turnover (31.25%):** Looking at the bottom **Total** row for column `1`—even when employees enjoy their work (Satisfaction `3` or `4`), poor work-life balance (`1`) still causes **38.10%** and **20.83%** of them to leave.
- **The Retention Sweet Spot (7.22%):** Employees with high satisfaction (`4`) and good work-life balance (`3`) have the lowest turnover in the entire company.
