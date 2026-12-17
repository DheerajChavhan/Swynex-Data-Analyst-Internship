# 🛍️ Retail Sales Data Cleaning

### SWYNEX · Data Analyst Internship · Task 01

> A reproducible data-cleaning project using a fictional retail transaction dataset.

---

## 🎯 Project overview

This project cleans retail transaction records by checking for duplicate rows, invalid dates, and missing prices. It also standardizes category labels and calculates sales for non-returned transactions.

The original input file is preserved unchanged.

## 📊 Results at a glance

| Measure | Result |
|:--|--:|
| Input records | 525 |
| Exact duplicate rows removed | 25 |
| Rows after duplicate removal | 500 |
| Rows quarantined | 17 |
| Clean output records | 483 |
| Invalid dates | 10 |
| Missing unit prices | 8 |
| Rows with both date and price issues | 1 |
| Non-returned clean records | 444 |
| Returned clean records | 39 |
| Sales from non-returned records | 699,180 |

## 🧰 Tools used

- **Python 3.12** for the analysis
- **pandas** for reading, checking, and cleaning tabular data
- **Jupyter Notebook** for the documented workflow

## 🔄 Cleaning workflow

1. Loaded the raw CSV and inspected its columns, data types, and missing values.
2. Checked repeated order IDs and exact duplicate rows.
3. Removed 25 exact duplicate rows while keeping the first copy.
4. Parsed dates using the `YYYY-MM-DD` format.
5. Quarantined rows with an invalid date, a missing `unit_price`, or both.
6. Trimmed category labels and standardized their capitalization.
7. Calculated `sales_amount` as `quantity × unit_price` for non-returned records. Returned records have a `sales_amount` of `0`.
8. Reconciled row counts and recorded validation results.

## ✅ Validation summary

| Test | Check | Observed result |
|:--|:--|:--|
| T01 · Normal input | Reconcile all input rows | 525 = 25 duplicates + 17 quarantined + 483 clean · **PASS** |
| T02 · Empty input | Check how pandas handles an empty CSV | `EmptyDataError` raised · **PASS** |
| T03 · Constraint violation | Parse an invalid date value | `invalid-date` became `NaT` · **PASS** |

Detailed expected results, observed results, and evidence are in `Validation/validation-results.csv`.

## 📁 Project files

| Path | Description |
|:--|:--|
| `data/retail-sales-raw.csv` | Supplied raw dataset |
| `data/data-dictionary.xlsx` | Supplied data dictionary |
| `notebooks/01_data_inspection.ipynb` | Inspection, cleaning, and validation workflow |
| `output/retail-sales-clean.csv` | Clean records with a `sales_amount` column |
| `output/retail-sales-quarantine.csv` | Excluded records with a `quarantine_reason` |
| `output/quality_log.csv` | Cleaning counts and summary metrics |
| `Validation/validation-results.csv` | Completed validation template |

## ▶️ Reproduce the project

Open **Command Prompt** and run:

```cmd
conda activate swynex
cd /d "D:\SWYNEX\Retail-Sales-Data-Cleaning\notebooks"
jupyter notebook
```

Open `01_data_inspection.ipynb` in the browser and run its cells from top to bottom. The notebook expects the raw CSV at `../data/retail-sales-raw.csv`.

## 📝 Assumptions and limitations

- A duplicate row is one whose data fields match another row. The first copy is kept.
- Rows with invalid dates or missing unit prices are quarantined instead of being repaired.
- Returned transactions are excluded from sales by assigning them a `sales_amount` of `0`.
- This project calculates sales amount only. It does not calculate profit.
- This is a fictional practice dataset for learning and is not intended for business reporting.

---

*Prepared as a reproducible data-cleaning submission for SWYNEX Task 01.*