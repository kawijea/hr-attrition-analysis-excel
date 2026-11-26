# IBM HR Attrition Analysis (Excel)

**Who leaves, and why?** An end-to-end Excel analysis of employee attrition, from raw data to an interactive dashboard and business recommendations.

![Dashboard](dashboard.png)

---

## Business Question

Why do employees leave the company, and which employees are most at risk of leaving?

## Key Result

**25% of employees have 3 or more risk factors, and they account for 65% of all leavers.**

Attrition climbs gently from 0 to 2 risk factors, then jumps sharply: from 4.7% with no factors to 32.4% with three, 64.6% with four and 78.3% with five.

## Dataset

- **Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle), "Enhanced" version. https://www.kaggle.com/datasets/kapoorprakhar/ibm-hr-analytics-employee-attrition-enhanced
- **Size:** 1,470 employees, 39 columns
- **Overall attrition:** 237 employees left (16.1%)
- The dataset is fictional, created by IBM data scientists for practice.

## Tools

Microsoft Excel: Excel Tables, pivot tables, pivot charts, slicers, and formulas (COUNTIF, CHOOSE, IFS, IF, SUBSTITUTE, MEDIAN, FILTER, UNIQUE).

## Process

1. **Defined the questions.** I wrote 19 business questions before starting the analysis.
2. **Explored and documented the data.** I checked every column's values and ranges and wrote a data dictionary.
3. **Cleaned the data.** I checked for duplicates, blanks, data types and inconsistent text, removed 3 columns that held the same value for every employee, and corrected an overlapping tenure band label.
4. **Analysed attrition by factor.** I built one pivot table per question, comparing attrition *rates* (not counts) alongside group sizes, so that small groups weren't over-interpreted.
5. **Tested an overlap.** All single employees had no stock options. I excluded single employees and re-tested, to confirm that stock options are linked to attrition on their own.
6. **Built a risk score.** I counted six risk factors per employee to show how attrition rises as risk factors accumulate.
7. **Built an interactive dashboard.** It's one page with KPI cards, five charts and Department and Gender slicers.
8. **Wrote recommendations.** Each one is linked to a specific finding.

## Key Findings

| Factor | Finding |
|---|---|
| **Overtime** | Employees working overtime leave at **30.5%**, 3× the rate of those who don't (10.4%). They make up over half of all leavers. |
| **Tenure** | Attrition is **29.8%** in the first two years, more than double any other tenure group. New employees make up 43% of leavers. |
| **Job level** | Level 1 staff leave at **26.3%**, against 7.3% at Level 5, and account for 60% of leavers. |
| **Stock options** | No stock options: **24.4%** attrition. The gap holds even after excluding single employees (21.1% against 7.6%–9.4%). |
| **Business travel** | Frequent travellers leave at **24.9%**, 3× the rate of non-travellers (8.0%). |
| **Age** | Under-25s leave at **39.2%**, the highest of any age group. |
| **No clear link** | Salary hike size and time since last promotion showed no meaningful link to attrition. |

## Recommendations

1. **Review overtime and workload:** focus on the teams that rely most on overtime.
2. **Strengthen support in the first two years:** onboarding, mentors, and check-ins at 6, 12 and 18 months.
3. **Make junior roles more rewarding:** entry-level stock options or long-term rewards, and a clearer path to promotion.
4. **Reduce the strain of frequent travel:** rotate travel duties, give recovery time and review allowances.
5. **Use the risk score as an early-warning tool:** prioritise retention conversations with high-risk employees.

## Limitations

- The analysis shows **association, not causation**.
- Some groups are small (e.g. HR, with 63 employees), so their rates are less reliable.
- The risk score is a simple count with equal weights. It is not a statistical prediction model.
- Pay rate columns (Daily, Hourly, Monthly Rate) were inconsistent, so only Monthly Income was used.

## Files

| File | Contents |
|---|---|
| `IBM_HR_Attrition_Analysis.xlsx` | Full workbook: Dashboard, Notes, Analysis, Clean_Data, Chart_Data and Raw data |
| `dashboard.png` | Dashboard screenshot |

The **Notes** sheet in the workbook documents everything: the data dictionary, cleaning log, all 19 findings, the risk score method and its limitations.

## What I Learned

- Always compare **rates, not counts**. R&D had the most leavers but the lowest attrition rate.
- Check the **group size** behind every percentage.
- Look for **overlapping factors** before drawing conclusions.
- "No relationship" is a valid and useful finding.

---

**Author:** Kawonise Ayomide Ijeoma · https://www.linkedin.com/in/ayomide-kawonise/ · kawoijeann2006@gmail.com
