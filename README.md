# Hospital OPD Performance and Patient Experience Analytics

**Project type:** MBA Healthcare Management case study\
**Focus:** General Medicine Outpatient Department (OPD) operations\
**Hospital:** Hypothetical 300-bed multispecialty hospital\
**Dataset:** Exactly 100 synthetic patient-visit records\
**Data status:** Synthetic, illustrative and non-identifiable

## Repository Description

Synthetic 100-visit OPD analytics case study for MBA Healthcare
Management: Excel dataset, data dictionary, validation, EDA,
evidence-based strategies, prioritisation, 30-60-90 roadmap and
executive report.

## Repository Name

`hospital-opd-performance-patient-experience-analytics`

## Project Overview

This project demonstrates how structured prompting and healthcare
analytics can support operational decision-making. It uses 100 synthetic
OPD visits to examine registration time, doctor waiting time, total
waiting time, consultation duration, staff behaviour, cleanliness and
patient satisfaction.

**Important:** The hospital is hypothetical. Every patient record is
synthetic. No real patient or hospital performance data is included.

## Files

``` text
hospital-opd-performance-patient-experience-analytics/
├── README.md
├── Hospital_OPD_Performance_Analytics.xlsx
├── Hospital_OPD_Management_Case_Study_Report.docx
└── synthetic_opd_patient_records_100.csv
```

## Dataset

The CSV and Excel workbook contain exactly 100 records with these 11
fields:

1.  `Patient_ID`
2.  `Visit_Date`
3.  `Appointment_Type`
4.  `Registration_Time_Min`
5.  `Doctor_Wait_Time_Min`
6.  `Total_Waiting_Time_Min`
7.  `Consultation_Time_Min`
8.  `Staff_Behaviour_Rating_1_to_5`
9.  `Cleanliness_Rating_1_to_5`
10. `Patient_Satisfaction_Score_1_to_5`
11. `Feedback_Category`

`Total_Waiting_Time_Min` equals registration time plus doctor waiting
time. Feedback is Positive for satisfaction 4--5, Neutral for 3 and
Negative for 1--2.

## Workbook Sheets

-   **Analysis Summary:** key metrics, quality checks and waiting-time
    comparison.
-   **100 Patient Records:** all synthetic visit-level data.
-   **Data Dictionary:** definition, unit/type and management relevance
    of each field.
-   **Top 5 Insights:** numerical evidence, interpretation, hypotheses,
    impacts and further data needs.
-   **5 Strategies:** evidence-linked interventions, owners, resources,
    timelines, KPIs and monitoring.
-   **Prioritisation:** transparent weighted decision matrix.
-   **30-60-90 Roadmap:** phased implementation activities and
    milestones.

## Analytical Approach

The project uses: - Descriptive statistics (counts, means and
percentages). - Appointment-type comparisons. - Pearson correlations as
descriptive associations. - IQR-based outlier screening. - Formula and
category consistency checks.

Correlations do not establish causation. Outlier flags require review
and do not automatically indicate errors.

## Management Use

The report identifies the largest measured waiting-time component,
compares scheduled and walk-in visits, explores how ratings relate to
satisfaction, and proposes five operational strategies. It prioritises
an initial doctor-queue visibility and capacity-huddle pilot, subject to
further time-of-day and provider-level data collection.

The strategies and improvement expectations are proposals, not
guaranteed outcomes. No unsupported financial savings are claimed.

## Chain-of-Thought Prompting Learning

The case study teaches a structured and auditable prompting workflow: 1.
Define exact data schema and synthetic-data rules. 2. Validate data
before analysis. 3. Request calculations, formulas and denominators. 4.
Separate observed evidence from possible causes. 5. Link strategies to
evidence and measurable KPIs. 6. Declare prioritisation criteria and
weights. 7. Convert recommendations into a 30/60/90-day roadmap.

For responsible learning, request concise reasoning summaries,
calculation steps, assumptions and evidence---not private internal
chain-of-thought.

## Limitations

-   The dataset is synthetic and cannot estimate actual hospital
    performance.
-   Embedded patterns are illustrative, not empirical findings.
-   Possible operational causes require further investigation.
-   Correlation is not causation.
-   Prioritisation ratings are managerial judgements.
-   Targets and financial benefits require a real baseline, local
    validation and costing.

## Suggested GitHub Repository Description

> Synthetic 100-visit OPD analytics case study for MBA Healthcare
> Management: Excel dataset, data dictionary, validation, EDA,
> evidence-based strategies, prioritisation, 30-60-90 roadmap and
> executive report.

## Suggested Topics

`healthcare-analytics` · `hospital-management` · `opd` ·
`patient-experience` · `healthcare-quality` · `excel-dashboard` ·
`synthetic-dataset` · `mba-healthcare`

## Author

Prepared as an educational MBA Healthcare Management case study. Replace
or add author details as appropriate before publication.
