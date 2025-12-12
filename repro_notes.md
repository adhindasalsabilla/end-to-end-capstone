
# Capstone Reproducibility Notes

- Original file: /content/Data_Train.xlsx
- Sheet used: Sheet1
- Cleaned file: /content/capstone_outputs/Data_Train_clean.csv
- Main visuals: viz_time_series.png, viz_top_categories.png
- PDF report: /content/capstone_outputs/capstone_report.pdf

Cleaning steps performed programmatically:
- Dropped fully empty columns
- Filled numeric missing values with median (per-column)
- Filled categorical missing values with mode (per-column)
- Parsed date-like columns (if present)
