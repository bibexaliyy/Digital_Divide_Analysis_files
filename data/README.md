# Digital Divide in Nigerian Education — prepared data

These CSV files were exported from `Digital_Divide_Selected_Data_Workbook(3).xlsx` for analysis and later Power BI import. The original workbook has not been modified.

## Selected sheets
- `Baseline_Adolescent.csv`: baseline adolescent survey records.
- `Midline_Adolescent.csv`: midline adolescent survey records.
- `Matched_Adolescent_Comparison.csv`: matched baseline/midline comparison table.
- `Digital_Divide_Analysis.csv`: selected midline digital indicators.
- `Midline_School_ICT.csv`: midline school ICT items.
- `Baseline_School_Context.csv`: baseline school context only; not a baseline ICT measurement for change claims.
- `Caregiver_Devices.csv`: caregiver/household device indicators.
- `Digital_Summary.csv` and `Matched_Comparison.csv`: workbook summary tables.
- `Variable_Inventory.csv` and `Read_Me.csv`: variable notes and handling instructions.

## Important handling notes
- Scope is the AGILE evaluation sample in Kaduna, Kano and Katsina; it is not nationally representative.
- Use `adolescent_id` for baseline/midline matching.
- Do not infer school ICT change by comparing baseline school context with midline school ICT.
- `ch28_mobilephone` and `ch30_computer` are household device indicators.
- Do not join caregiver `school_id` directly to the school survey. Link caregiver records to adolescents using `adolescent_id`; validate school keys separately.
- Original response codes are retained. Do not recode categories until questionnaire/codebook labels are checked.

## Version selection
The non-suffixed source sheets were exported. In the workbook, the `(2)` copy of `Midline_Adolescent` differs from the non-suffixed sheet in 108 cells across 69 records; the differences include `d` response codes present in the non-suffixed sheet but blank in the `(2)` copy. The non-suffixed sheet is retained because the workbook instructions say original response codes are preserved. This discrepancy should remain documented and be checked against the original source/codebook before any recoding.
