# 📊 SWYNEX | Retail Profitability Analysis

### 🛍️ Task 02 — Data Analyst Internship

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Python](https://img.shields.io/badge/Python-Analysis-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-purple)

---

## 🎯 Objective

Analyze retail sales, gross profit, profit margins and return rates across months, regions and product categories.

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| 🐍 Python | Data analysis |
| 🐼 Pandas | Grouping and aggregation |
| 🔢 NumPy | Numerical validation |
| 📊 OpenPyXL | Excel reporting |
| 📓 Jupyter Notebook | Analysis workflow |

## 📂 Project Structure

```text
Task-02-Analyze-Sales-and-Margins/
├── input/
│   ├── analysis-template.xlsx
│   └── data-dictionary.csv
├── notebooks/
│   └── 01_sales_margin_analysis.ipynb
├── output/
│   ├── retail-profitability.xlsx
│   ├── sales_margin_summary.csv
│   └── validation-results.csv
└── README.md
```

## 📈 Key Results

| KPI | Result |
|-----|-------:|
| 💰 Net Sales | 699,180.00 |
| 💵 Gross Profit | 244,662.88 |
| 📊 Gross Margin | 34.99% |
| 📦 Valid Transactions | 483 |
| 🔄 Return Rate | 8.07% |

## 💡 Key Findings

- 🏆 **Home** was the most profitable category, generating 68,606.18 in gross profit.
- 📈 **March** recorded the highest sales of 150,400.
- 🎯 **February** achieved the highest gross margin of 37.13%.
- 🌍 **West** recorded the highest regional sales of 195,320.

## 🧮 KPI Calculations

| Metric | Formula |
|--------|---------|
| Net Sales | Quantity × Unit Price, excluding returns |
| Total Cost | Quantity × Unit Cost, excluding returns |
| Gross Profit | Net Sales − Total Cost |
| Gross Margin | Gross Profit / Net Sales × 100 |
| Return Rate | Returned Orders / Total Orders × 100 |

## ✅ Validation

| Test | Status |
|------|--------|
| Normal transaction | ✅ PASS |
| Empty dataset | ✅ PASS |
| Invalid return flag | ✅ PASS |
| Sales reconciliation | ✅ PASS |
| Excel value verification | ✅ PASS |

## 📝 Assumptions and Decisions

- Reused the cleaned dataset from Task 1.
- Excluded returned transactions from sales and cost.
- Calculated margins using aggregated totals.
- Used N/A for margins with zero sales.
- Used supplied synthetic data only.

## ⚠️ Limitations

- The dataset covers only five months.
- The source does not specify a currency.
- Gross profit excludes operating expenses such as salaries and rent.

## 🚀 How to Run

1. Install Python and the required libraries.
2. Open the analysis notebook.
3. Ensure the Task 1 cleaned dataset is available.
4. Run all notebook cells in order.
5. Review the files in the `output` folder.

## 👨‍💻 Author

**Dheeraj Balasaheb Chavhan**

Data Analyst Intern | SWYNEX Technologies

---

⭐ Part of the SWYNEX Data Analyst Internship Portfolio.