# Hospital-Patient-Experience-Dashboard
Excel-based Hospital Patient Experience &amp; Operations Dashboard using 100 synthetic patient-interaction records. Features KPI cards, quarterly filters, operational insights, patient-experience analysis, and interactive charts to support data-driven healthcare management.
# Hospital Patient Experience & Operations Analytics Dashboard

## Project Overview

This project explores hospital patient-interaction data through an Excel-based analytics dashboard. It is designed from a hospital management perspective to help monitor patient experience signals, operational priorities, response targets, communication practices, and workflow patterns.

The workbook contains **100 synthetic hospital patient-interaction records**, dated across January–December 2026, with 29 data fields. It also includes a Data Dictionary and a Data Quality Report.

> **Important:** The dataset is synthetic and intended for learning, demonstration, and portfolio purposes only. It does not contain real patient records and should not be used to make clinical decisions or evaluate actual hospital performance.

## Objectives

- Monitor key patient-interaction and operational indicators.
- Examine negative patient-experience signals across departments, shifts, months, weekdays, and issue types.
- Explore whether recorded patient information and structured handovers are associated with different experience signals.
- Practise healthcare data cleaning, KPI design, Excel formula development, and dashboard storytelling.
- Demonstrate how hospital managers can use data to identify areas for operational review.

## Dataset at a Glance

| Attribute | Description |
|---|---|
| Records | 100 |
| Fields | 29 |
| Date coverage | January–December 2026 |
| Record origin | Synthetic |
| Scenario coverage | 20 scenarios, 5 variants each |
| Missing values | 0, according to the supplied Data Quality Report |
| Duplicate Patient_IDs | 0, according to the supplied Data Quality Report |
| Duplicate Record_IDs | 0, according to the supplied Data Quality Report |
| Patient-experience labels | 60 Negative; 40 Neutral / operational |
| Priority labels | 40 High; 60 Medium |

## Key Data Fields

The dataset includes:

- **Identification and time:** `Patient_ID`, `Record_ID`, `Interaction_Date`, `Month_Num`, `Quarter`, `Day_of_Week`, `Is_Weekend`, `Interaction_Hour`, `Shift`
- **Operational context:** `Scenario`, `Variant`, `Main_Domain`, `Sub_Category_1`, `Sub_Category_2`, `Responsible_Department`
- **Priority and response targets:** `Priority_Level`, `Priority_Score`, `Target_SLA_Minutes`
- **Communication and workflow:** `Nurse_Opening_Style`, `Doctor_Opening_Style`, `Dialogue_Word_Count`, `Patient_Informed_Flag`, `Structured_Handover_Flag`
- **Issue and outcome:** `Issue_Word_Count`, `Issue_Summary_Text`, `Suggested_Follow_Up_Text`, `Patient_Experience_Signal`, `Target_Is_Negative`

See the workbook's **Data Dictionary** sheet for field definitions and allowed values.

## Dashboard Features

The planned dashboard includes:

### KPI Cards
1. Total interactions
2. Negative experience rate
3. High-priority share
4. Average target SLA (minutes)
5. Patient-informed rate
6. Structured-handover rate
7. Weekend share
8. Average dialogue length (words)

### Operational Insights
- Busiest month by interaction volume
- Department with the highest negative experience rate
- Negative experience rate with versus without a structured handover
- Negative experience rate when the patient is recorded as informed versus not informed

### Visualisations
- Monthly total interactions versus negative interactions
- Interactions by responsible department
- Interactions by shift
- Priority mix
- Interactions by day of week
- Interactions by issue type (`Sub_Category_2`)
- Negative experience rate by process factor
- Negative experience rate by month

A quarter selector is intended to filter the KPI cards, insight calculations, and non-monthly charts. The monthly trend charts are intended to remain independent of the quarter filter.

## Workbook Structure

The dashboard deliverable is intended to contain these sheets:

| Sheet | Purpose |
|---|---|
| `Dashboard` | Main visual dashboard and KPI summary |
| `Calc` | Helper calculations and formula-driven chart source tables |
| `Dataset Prompt` | Reusable description and analysis prompt for the dataset |
| `Synthetic Dataset` | Original synthetic interaction records |
| `Data Dictionary` | Definitions of all dataset fields |
| `Data Quality Report` | Supplied validation checks and distributions |

The original source sheets should be preserved when creating a dashboard copy.

## Tools and Methods

- Microsoft Excel
- Python
- `pandas` for data profiling and KPI cross-checks
- `openpyxl` for workbook creation and formatting
- LibreOffice for formula recalculation and validation

The dashboard specification uses formula-driven calculations, including `COUNTIFS`, `AVERAGEIFS`, `SUMPRODUCT`, `INDEX/MATCH`, and `IFERROR`, rather than dynamic-array functions.

## Data Quality and Interpretation Notes

The supplied Data Quality Report records:
- No missing values.
- No duplicate patient IDs, record IDs, or complete rows.
- No target-label mismatches.
- No date, shift, or issue-word-count calculation errors.
- Overall validation status: **PASS**.

Some dataset characteristics should be interpreted carefully:
- Each of the 20 scenarios has exactly five variants. This balanced structure may reflect the way the synthetic data was generated.
- Only two priority categories are reported: High and Medium.
- The patient-experience distribution is 60% Negative and 40% Neutral / operational in the supplied report.
- `Target_SLA_Minutes` is an illustrative operational target, not a universal clinical standard.
- `Dialogue_Word_Count` is a synthetic estimate; the data dictionary states that no source transcript exists.
- `Target_Is_Negative` is a binary target aligned with `Patient_Experience_Signal`; it should not be treated as an independently observed clinical outcome.

Associations shown in the dashboard are descriptive. They do not establish that a handover, patient communication, department, or shift caused a particular patient-experience outcome. The small synthetic sample is not representative of a real hospital population.

## How to Use

1. Download or clone this repository.
2. Open the Excel workbook in Microsoft Excel or a compatible spreadsheet application.
3. Review `Data Dictionary` before interpreting the fields.
4. Review `Data Quality Report` for the supplied validation summary.
5. Open `Dashboard` and use the quarter selector to explore filtered results.
6. Refer to `Calc` to inspect the helper calculations behind the charts and KPIs.

If formulas do not update automatically in your spreadsheet application, enable workbook recalculation or open and recalculate the workbook in a compatible spreadsheet program.

## Suggested Future Improvements

- Replace synthetic records with appropriately de-identified, authorised operational data.
- Add monthly and department-level targets for comparison.
- Include patient feedback sentiment categories and text-analysis workflows.
- Add drill-down views for scenario and sub-category analysis.
- Validate dashboard formulas and outputs against an independent analysis.
- Introduce privacy, access-control, and governance checks before any real-world deployment.

## Disclaimer

This is an educational healthcare management and data analytics project. All patient-interaction records are synthetic. The dashboard is a demonstration of operational reporting and does not provide clinical advice, diagnosis, or evidence of causal relationships.

## Author

**Alina Javed**  
MBA – Healthcare Management  
Chitkara University, Rajpura, Punjab, India
