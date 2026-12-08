# samuel-s_portfolio
Analytics Portfolio

# Healthcare Provider Dashboard

**Power BI | Power Query | DAX**

An interactive 6-page Power BI dashboard that analyses 505 patient records across three hospital branches in Nigeria. It covers patient demographics, hospital performance, treatment costs (NGN), treatment outcomes and patient satisfaction.

> **Note:** This is a practice project built on a sample dataset. The data does not represent a real hospital.

---

## Dashboard Preview

![Executive Summary](images/page-1-executive-summary.png)

*All six pages are in the [`/images`](images) folder, and a PDF export is in [`/dashboard`](dashboard).*

---

## Headline Numbers

| Metric | Value |
|--------|-------|
| Patient records | 505 |
| Hospital branches | 3 (Abuja Central, Lagos Mainland, Port Harcourt) |
| Departments | 6 |
| Admission period | 7 Jan 2024 to 14 May 2025 |
| Total treatment cost | ₦105.4 million |
| Average treatment cost per patient | ₦208,799 |
| Average length of stay | 3.7 days |
| Average satisfaction score | 7.37 |
| Overall recovery rate | 71.5% |

---

## Business Questions

1. How many patients does each branch and department treat, and how is admission volume changing over time?
2. Who are the patients, in terms of age group, gender and insurance type?
3. Where does treatment cost concentrate, by department, branch and diagnosis?
4. How often do patients recover, and does the recovery rate differ by branch, department or age group?
5. How satisfied are patients, and does satisfaction relate to cost or branch?

---

## Dataset

One table (`Healthcare_Data`) loaded from an Excel workbook, with 16 source columns:

| Column | Description |
|--------|-------------|
| Patient_ID, Patient_Name | Patient identifier and name |
| Gender, Age | Patient demographics |
| Department, Department ABV. | Treating department and its abbreviation |
| Diagnosis | 18 distinct diagnoses |
| Admission_Date, Discharge_Date | Admission and discharge dates |
| Length_of_Stay_Days | Days between admission and discharge (1 to 11) |
| Insurance_Type | Self-Pay, Government, Private or Others |
| Treatment_Cost_NGN | Treatment cost in Nigerian Naira |
| Patient_Outcome | Recovered, Under Treatment or Referred |
| Doctor_Assigned | Assigned doctor |
| Hospital_Branch | Abuja Central, Lagos Mainland or Port Harcourt |
| Patient_Satisfaction_Score | Whole-number satisfaction score |

---

## Process

### 1. Data preparation (Power Query)
- Promoted headers and set data types for every column (text, whole number, date, decimal).
- Replaced blank `Insurance_Type` values with `"Others"`.
- Corrected a department spelling error (`Cardiolgy` to `Cardiology`).

### 2. Data modelling (DAX)

**Recovery Rate** (measure):

```DAX
Recovery Rate =
DIVIDE(
    CALCULATE(COUNTROWS(Healthcare_Data), Healthcare_Data[Patient_Outcome] = "Recovered"),
    COUNTROWS(Healthcare_Data)
)
```

**Age Group** (calculated column), plus an **Age Group Sort** column so the groups appear in age order rather than alphabetically:

```DAX
Age Group =
SWITCH(
    TRUE(),
    Healthcare_Data[Age] <= 17, "0-17",
    Healthcare_Data[Age] <= 35, "18-35",
    Healthcare_Data[Age] <= 50, "36-50",
    Healthcare_Data[Age] <= 65, "51-65",
    "66+"
)
```

Power BI's built-in date hierarchy (year, quarter, month, day) supports the trend charts.

### 3. Dashboard design

| Page | Focus | Visuals |
|------|-------|---------|
| 1. Executive Summary | Overall performance | 8 KPI cards, admissions trend, cost by branch, outcome distribution, department treemap |
| 2. Patient Demographics | Who the patients are | Gender donut, age group column chart, insurance type bar, patients-by-branch map |
| 3. Hospital Performance | Volume and outcomes | Patients per department, length-of-stay distribution, branch comparison, outcomes by department |
| 4. Financial Analysis | Where cost sits | Cost trend, cost by department, cost vs satisfaction scatter, most expensive diagnoses |
| 5. Treatment Outcomes | Recovery | Outcome distribution, recovery rate by branch, monthly recovery trend, most common diagnoses |
| 6. Patient Experience | Satisfaction | Satisfaction by department, satisfaction by branch, score distribution |

Every page has slicers for **Hospital Branch** and **Department**, and most also filter by **Admission Date**.

---

## Key Insights

**Outcomes**
- **71.5% of patients recovered** (361 of 505). 18.4% are still under treatment and 10.1% were referred.
- **Department matters more than branch.** Recovery is close to uniform across branches (70.7% to 72.7%), but varies by department: Oncology is highest at 82.1% (39 patients) and Pediatrics lowest at 64.4% (87 patients).
- **By age group**, patients aged 18-35 recover most often (77.4%) and children aged 0-17 least often (67.8%).

**Cost**
- **Oncology is the cost outlier.** It treats 7.7% of patients but accounts for 16.3% of total treatment cost. Its average cost per patient (₦441,569) is more than double that of any other department (₦181,517 to ₦196,165).
- **The costliest diagnoses on average are cancers:** Breast Cancer (₦476,582), Lung Cancer (₦431,349) and Leukemia (₦415,325).
- **Branches:** Abuja Central (₦37.1M) and Lagos Mainland (₦36.8M) lead on total treatment cost. Port Harcourt is lowest (₦31.5M), with fewer patients (161) and a lower average cost per patient (about ₦196k, against ₦211k to ₦218k elsewhere).

**Patients**
- Patients aged 36-50 form the largest group (145, or 28.7%); those aged 66+ are the smallest (40).
- Self-Pay is the most common insurance type (178 patients, 35.2%), followed by Government (170) and Private (147).
- The most common diagnoses are Typhoid (46) and Malaria (41).

**Satisfaction**
- Average satisfaction is **7.37**. Abuja Central scores highest (7.61) and Lagos Mainland lowest (7.20). Department averages sit in a narrow band (7.23 to 7.57).
- **Cost and satisfaction are unrelated** in this data (correlation of about 0.00): patients who paid more were no more or less satisfied.

**Volume**
- 360 admissions in 2024 and 145 in 2025 (January to mid-May). The busiest month was February 2025, with 35 admissions.

---

## Data Quality Notes and Limitations

- **Duplicates:** the source has 505 rows but 500 distinct Patient IDs, because 5 rows are exact duplicates. They are kept in the dashboard, so patient counts show 505. Removing them would change headline figures only marginally (for example, recovery rate 71.5% to 71.4%).
- **Missing satisfaction scores:** 10 patients have no score. Satisfaction averages are calculated over the 495 who do.
- **Partial year:** 2025 data ends on 14 May 2025, so year-on-year comparisons are not like-for-like.
- **"Revenue" is treatment cost.** The dashboard uses total treatment cost as a stand-in for branch revenue; the dataset has no billing or payment data.
- **Small groups:** department and age-group recovery rates rest on small samples (for example, 39 Oncology patients), so differences should be read as indicators, not conclusions.
- **Practice data:** findings describe this dataset only and should not be read as claims about real hospitals.

---

## Suggested Actions

These follow from the patterns above and would need validation with fuller data:

1. **Review Pediatrics outcomes.** It has the lowest recovery rate (64.4%) and is the third-largest department by patient count (87).
2. **Examine Oncology cost drivers**, since a small patient group carries a large share of total cost.
3. **Look into Lagos Mainland's lower satisfaction score** (7.20 against 7.61 at Abuja Central), for example through patient feedback comments.

---

## Repository Structure

```
healthcare-dashboard/
├── data/            # healthcare_dataset.xlsx
├── powerbi/         # health_dataset.pbix
├── dashboard/       # PDF export of all 6 pages
├── images/          # page screenshots used in this README
└── README.md
```

## How to Explore This Project

1. Download or clone this repository.
2. Open `powerbi/health_dataset.pbix` in **Power BI Desktop** (free to download).
3. The report reads from an Excel file on the author's computer. To refresh it, go to **Home > Transform data > Data source settings > Change Source** and point it to `data/healthcare_dataset.xlsx`.

---

## About Me

**Samuel Abu**, Data Analyst

I turn raw data into clear reports and visuals that help businesses make informed decisions. My toolkit: Excel, Power BI, SQL and Python.

- Email: [samuelabu4life@gmail.com]
- LinkedIn: [www.linkedin.com/in/samuel-abu-7651b8388]
- Location: Nigeria (open to remote roles)
