# SMOKING AND HEALTH ANALYSIS
**Student Name**  SABOORA NASEEM  |  **Tool Used**  POWER BI
## PROJECT OVERVIEW
This project focuses on developing an interactive Smoking & Health Analytics Dashboard using Power BI and patient-level data.

The dashboard is designed around a business scenario in which Ricky, a Health Data Analyst at Sapphire IQ, is responsible for preparing a Smoking and Health Analysis Report for the management team.

The objective is to transform patient-level data into meaningful insights about smoking habits, health conditions, blood pressure, cholesterol levels, and demographic patterns.

Who Is This Dashboard For?

The primary audience is the Sapphire IQ Management Team, particularly stakeholders responsible for reviewing patient health trends and making data-informed decisions.

It can also support:

Health Data Analysts in exploring patient records and identifying patterns.

Healthcare researchers in conducting exploratory analysis of health indicators.

Management and reporting teams in monitoring patient-level KPIs and reviewing demographic distributions.

## DATASET

The dataset contains **10,000 patient records and 15 columns**, covering patient demographics, smoking behaviour, and health-related measurements.

| Attribute | Details |
|---|---|
| Total Records | 10,000 |
| Total Columns | 15 |
| Domain | Healthcare Analytics |
| Data Granularity | Patient-level records |
| Date Range | January 2021 – September 2026 |
| Age Range | 18–85 years |
| Regions | North, South, East, West, Central |
| Gender | Male, Female, Other |
| Smoking Categories | Current Smoker, Former Smoker, Never Smoked |

### Key Data Attributes

**1. Demographic Information**
- Age
- Gender
- Region
- Date

**2. Smoking Behaviour**
- Smoking Status
- Cigarettes Consumed Per Day
- Years of Smoking

**3. Health Indicators**
- BMI
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- Resting Heart Rate

**4. Health Condition Information**
- Diagnosed Organ Category
- Recorded Health Condition

### Smoking Status Distribution

| Smoking Status | Patient Count |
|---|---:|
| Never Smoked | 4,263 |
| Current Smoker | 3,015 |
| Former Smoker | 2,722 |
| **Total** | **10,000** |


## DATA PREPARATION

Data preparation was performed using **Power Query Editor in Power BI** to inspect, validate, and prepare the raw dataset for analysis.

### 1. Data Import
- Imported the original CSV dataset into Power BI.
- Verified the dataset structure, including 10,000 records and 15 columns.
- Examined column names, data types, and overall data distribution.

### 2. Data Quality Assessment
- Used Column Quality, Column Distribution, and Column Profile to inspect the dataset.
- Checked numerical health indicators for valid values, missing entries, errors, and unusual observations.
- Reviewed the distributions of BMI, total cholesterol, systolic BP, diastolic BP, and resting heart rate.

### 3. Data Validation
- Verified smoking status against cigarette consumption and smoking duration.
- Checked age against years of smoking for consistency.
- Examined systolic and diastolic blood pressure readings for consistency.
- Investigated unusual records without automatically treating them as incorrect.

### 4. Statistical Outlier Analysis
Applied the **Interquartile Range (IQR) method** to identify potential outliers in five numerical health indicators:

- BMI
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- Resting Heart Rate

Calculated Q1, Q3, IQR, lower bounds, and upper bounds for each indicator.

### 5. Outlier Classification
Created separate classification columns in Power Query to identify:
- Lower Potential Outlier
- Higher Potential Outlier
- Within Range

The original numerical values were retained rather than automatically removing potential outliers.

### 6. Data Loading
- Completed the Power Query preparation process.
- Applied the transformations using Close & Apply.
- Successfully loaded all 10,000 records into Power BI for further analysis using DAX and interactive visualizations.

**Preparation Tools:** Power BI, Power Query Editor, M Language, Statistical Profiling, and IQR Method.

## POWER QUERY OVERVIEW
- APPLIED STEPS :<img width="188" height="256" alt="Screenshot 2026-12-23 234038" src="https://github.com/user-attachments/assets/ac968a77-0483-4c7a-9bc9-6a80058a068b" />
- QUERIES WRITTEN : <img width="142" height="142" alt="Screenshot 2026-12-23 234050" src="https://github.com/user-attachments/assets/5f385223-68ab-406e-8007-0f3ef72fcc6c" />
### HEALTH INDICATOR STATISTICAL PROFILING
- BMI - <img width="536" height="187" alt="Screenshot 2026-12-23 234135" src="https://github.com/user-attachments/assets/0a40640e-80df-4c46-bedf-39cd5ed394dc" />
- CHOLESTROL - <img width="549" height="180" alt="Screenshot 2026-12-23 234129" src="https://github.com/user-attachments/assets/7fae3dda-1db5-47d5-bbe6-3eae472d246b" />
- SYSTOLIC BLOOD PRESSURE - <img width="565" height="189" alt="Screenshot 2026-12-23 234140" src="https://github.com/user-attachments/assets/d2683f6f-eeb6-4d32-8cf2-cc4725f56906" />
- DIASTOLIC BLOOD PRESSURE - <img width="569" height="200" alt="Screenshot 2026-12-23 234147" src="https://github.com/user-attachments/assets/6b2c0e45-d291-4a91-8cff-f613535e85ce" />
- RESTING HEART RATE BPM - <img width="560" height="177" alt="Screenshot 2026-12-23 234153" src="https://github.com/user-attachments/assets/8586f91c-47b6-478b-992f-28b2dac1198a" />

## Power Query – M Language Implementation

### 1. Statistical Outlier Analysis Using IQR

The Interquartile Range (IQR) method was implemented in Power Query using M Language to calculate statistical boundaries and identify potential outliers in five numerical health indicators.

**Methodology:**

- Q1 (First Quartile): 25th percentile of the data.
- Q3 (Third Quartile): 75th percentile of the data.
- IQR: Difference between Q3 and Q1.
- Lower Bound: Q1 − (1.5 × IQR).
- Upper Bound: Q3 + (1.5 × IQR).

Values below the lower bound or above the upper bound are flagged as potential outliers.

### 1.1 BMI – IQR Calculation

**Purpose:** Calculate the statistical boundaries for BMI values to identify unusually low or high observations.

```
let
    Source = Smoking_Health_Analysis,

    BMIValues = List.RemoveNulls(Source[BMI]),

    Q1 = List.Percentile(BMIValues, 0.25),

    Q3 = List.Percentile(BMIValues, 0.75),

    IQR = Q3 - Q1,

    LowerBound = Q1 - (1.5 * IQR),

    UpperBound = Q3 + (1.5 * IQR)

in
    [
        Q1 = Q1,
        Q3 = Q3,
        IQR = IQR,
        LowerBound = LowerBound,
        UpperBound = UpperBound
    ]
```

### 1.2 Total Cholesterol – IQR Calculation

**Purpose:** Determine the statistical boundaries for total cholesterol measurements.

```
let
    Source = Smoking_Health_Analysis,

    Values = List.RemoveNulls(Source[Total_Cholesterol_mg_dL]),

    Q1 = List.Percentile(Values, 0.25),

    Q3 = List.Percentile(Values, 0.75),

    IQR = Q3 - Q1,

    LowerBound = Q1 - (1.5 * IQR),

    UpperBound = Q3 + (1.5 * IQR)

in
    [
        Q1 = Q1,
        Q3 = Q3,
        IQR = IQR,
        LowerBound = LowerBound,
        UpperBound = UpperBound
    ]
```

### 1.3 Systolic Blood Pressure – IQR Calculation

**Purpose:** Calculate the lower and upper statistical boundaries for systolic blood pressure readings.

```
let
    Source = Smoking_Health_Analysis,

    Values = List.RemoveNulls(Source[Systolic_BP_mmHg]),

    Q1 = List.Percentile(Values, 0.25),

    Q3 = List.Percentile(Values, 0.75),

    IQR = Q3 - Q1,

    LowerBound = Q1 - (1.5 * IQR),

    UpperBound = Q3 + (1.5 * IQR)

in
    [
        Q1 = Q1,
        Q3 = Q3,
        IQR = IQR,
        LowerBound = LowerBound,
        UpperBound = UpperBound
    ]
```

### 1.4 Diastolic Blood Pressure – IQR Calculation

**Purpose:** Identify potential statistical outliers in diastolic blood pressure readings.

```
let
    Source = Smoking_Health_Analysis,

    Values = List.RemoveNulls(Source[Diastolic_BP_mmHg]),

    Q1 = List.Percentile(Values, 0.25),

    Q3 = List.Percentile(Values, 0.75),

    IQR = Q3 - Q1,

    LowerBound = Q1 - (1.5 * IQR),

    UpperBound = Q3 + (1.5 * IQR)

in
    [
        Q1 = Q1,
        Q3 = Q3,
        IQR = IQR,
        LowerBound = LowerBound,
        UpperBound = UpperBound
    ]
```

### 1.5 Resting Heart Rate – IQR Calculation

**Purpose:** Calculate statistical boundaries for resting heart rate measurements and investigate unusual observations.

```
let
    Source = Smoking_Health_Analysis,

    Values = List.RemoveNulls(Source[Resting_Heart_Rate_bpm]),

    Q1 = List.Percentile(Values, 0.25),

    Q3 = List.Percentile(Values, 0.75),

    IQR = Q3 - Q1,

    LowerBound = Q1 - (1.5 * IQR),

    UpperBound = Q3 + (1.5 * IQR)

in
    [
        Q1 = Q1,
        Q3 = Q3,
        IQR = IQR,
        LowerBound = LowerBound,
        UpperBound = UpperBound
    ]
```

### Analytical Outcome

The IQR calculations established separate statistical reference boundaries for all five health indicators. These boundaries were subsequently used to classify observations into:

- Lower Potential Outlier
- Higher Potential Outlier
- Within Range

**Important:** Potential outliers were flagged for investigation rather than automatically removed. The original measurements were retained for further analysis.

### 2. Outlier Classification Using Custom Columns

After calculating IQR boundaries, five custom columns were created in Power Query using `Table.AddColumn()` to classify potential outliers in the health indicators.

#### 2.1 BMI Outlier Classification

**Purpose:** Identify BMI observations falling outside the calculated IQR boundaries.

**Thresholds:**
- Below 13.3 → Lower Potential Outlier
- Above 39.7 → Potential Higher Outlier
- Otherwise → Within Range

```
= Table.AddColumn(
    #"Changed Type",
    "BMI_outlier_flag",
    each
        if [BMI] < 13.3 then "Lower Potential Outlier"
        else if [BMI] > 39.7 then "Potential Higher Outlier"
        else "Within Range"
)
```

#### 2.2 Total Cholesterol Outlier Classification

**Purpose:** Flag unusually low or high total cholesterol measurements.

**Thresholds:**
- Below 109 → Lower Potential Outlier
- Above 285 → Higher Potential Outlier
- Otherwise → Within Range

```
= Table.AddColumn(
    #"Filtered Rows",
    "Cholestrol_outlier_flag",
    each
        if [Total_Cholesterol_mg_dL] < 109 then "Lower Potential Outlier"
        else if [Total_Cholesterol_mg_dL] > 285 then "Higher Potential Outlier"
        else "Within Range"
)
```

#### 2.3 Systolic Blood Pressure Outlier Classification

**Purpose:** Identify potential outliers in systolic blood pressure readings.

**Thresholds:**
- Below 81.5 → Lower Potential Outlier
- Above 165.5 → Higher Potential Outlier
- Otherwise → Within Range

```
= Table.AddColumn(
    #"Reordered Columns2",
    "Systole_BP_Outlier",
    each
        if [Systolic_BP_mmHg] < 81.5 then "Lower Potential Outlier"
        else if [Systolic_BP_mmHg] > 165.5 then "Higher Potential Outlier"
        else "Within Range"
)
```

#### 2.4 Diastolic Blood Pressure Outlier Classification

**Purpose:** Classify diastolic blood pressure readings based on the calculated IQR boundaries.

**Thresholds:**
- Below 51.5 → Lower Potential Outlier
- Above 103.5 → Higher Potential Outlier
- Otherwise → Within Range

```
= Table.AddColumn(
    #"Reordered Columns1",
    "Diastolic_BP_Outlier_Flags",
    each
        if [Diastolic_BP_mmHg] < 51.5 then "Lower Potential Outlier"
        else if [Diastolic_BP_mmHg] > 103.5 then "Higher Potential Outlier"
        else "Within Range"
)
```

#### 2.5 Resting Heart Rate Outlier Classification

**Purpose:** Identify potential outliers in resting heart rate measurements.

**Thresholds:**
- Below 41 bpm → Lower Potential Outlier
- Above 103 bpm → Higher Potential Outlier
- Otherwise → Within Range

```
= Table.AddColumn(
    #"Renamed Columns",
    "Resting_Heart_Rate_bpm_Outlier_Analysis",
    each
        if [Resting_Heart_Rate_bpm] < 41 then "Lower Potential Outlier"
        else if [Resting_Heart_Rate_bpm] > 103 then "Higher Potential Outlier"
        else "Within Range"
)
```

### 2.6 Analytical Outcome

Five new categorical columns were created to classify potential outliers across the selected health indicators. These classifications support further investigation, comparison, and visualization without deleting the original measurements.


## KPI DEFINATIONS

# SMOKING & HEALTH ANALYTICS DASHBOARD
## KPI Definitions

**Platform:** Microsoft Power BI  
**Dataset:** Smoking Health Analysis  
**Total Records:** 10,000

### 1. Total Patients
**Definition:** Total number of unique patients included in the dataset.

**Business Purpose:** Establishes the overall patient population used for dashboard analysis.

### 2. Current Smokers
**Definition:** Number of unique patients classified as Current Smoker.

**Business Purpose:** Identifies the number of patients who currently smoke.

### 3. Patients with Recorded Organ
**Definition:** Number of unique patients with an organ category other than "No Recorded Organ".

**Business Purpose:** Measures how many patients have an organ recorded in their health information.

### 4. Patients with Recorded Health Condition
**Definition:** Number of unique patients with a health condition other than "No Diagnosed Condition".

**Business Purpose:** Identifies patients with a recorded health condition.

### 5. Current Smokers %
**Definition:** Percentage of the total patient population classified as current smokers.

**Business Purpose:** Measures the proportion of active smokers within the patient population.

### 6. Recorded Organ %
**Definition:** Percentage of total patients with a recorded organ category.

**Business Purpose:** Shows the proportion of patients with an organ recorded.

### 7. Recorded Health Condition %
**Definition:** Percentage of total patients with a recorded health condition.

**Business Purpose:** Measures the proportion of patients with a recorded health condition.

### 8. Patients Without Recorded Organ
**Definition:** Number of patients classified under "No Recorded Organ".

**Business Purpose:** Identifies patients without a recorded organ entry.

### 9. Patients Without Diagnosed Condition
**Definition:** Number of patients classified under "No Diagnosed Condition".

**Business Purpose:** Identifies patients without a recorded diagnosed condition.

---

## Supporting Analytical Metrics

### 10. Average Cigarettes Per Day
**Definition:** Average daily cigarette consumption across the selected patient group.

**Business Purpose:** Enables comparison of cigarette consumption across smoking-status categories.

### 11. Average Cholesterol
**Definition:** Average total cholesterol level among patients in the selected category.

**Business Purpose:** Supports comparison of cholesterol levels across BP risk categories.

### 12. Patients Count
**Definition:** Number of unique patients within the current visual or filter context.

**Business Purpose:** Supports patient distribution analysis across demographic, health and smoking categories.

---

## Classification Dimensions

### 13. Age Group
Patients are classified into four age groups:
- 18–29
- 30–44
- 45–59
- 60+

**Purpose:** Supports age-based demographic and BP analysis.

### 14. BP Risk Category
Patients are classified into:
- Low BP
- Normal
- Elevated
- Stage 1 Hypertension
- Stage 2 Hypertension

**Purpose:** Supports analysis of patient BP patterns.

*Note: These are simplified analytical categories, not clinical diagnoses.*

### 15. Smoking Exposure Level
Patients are classified by smoking duration:
- No Exposure
- 1–5 Years
- 6–15 Years
- 16–25 Years
- 26+ Years

**Purpose:** Supports analysis of health-condition distribution across smoking-duration groups.

## DAX MEASURES

### 1. Total Patients

```
Total Patients =
DISTINCTCOUNT(
    '01_smoking_health_analysis'[Patient_ID]
)
```

### 2. Current Smokers

```
Current Smokers =
CALCULATE(
    DISTINCTCOUNT('01_smoking_health_analysis'[Patient_ID]),
    '01_smoking_health_analysis'[Smoking_Status] = "Current Smoker"
)
```

### 3. Patients with Recorded Organ

```
Patients with Recorded Organ =
CALCULATE(
    DISTINCTCOUNT('01_smoking_health_analysis'[Patient_ID]),
    '01_smoking_health_analysis'[Diagnosed_Organ] <> "No Recorded Organ"
)
```

### 4. Patients with Recorded Health Condition

```
Patients with Recorded Health Condition =
CALCULATE(
    DISTINCTCOUNT('01_smoking_health_analysis'[Patient_ID]),
    '01_smoking_health_analysis'[Health_Condition] <> "No Diagnosed Condition"
)
```

## B. Additional KPI Measures

### 5. NO.OF Current Smokers

```
NO.OF Current Smokers =
[Current Smokers]
```

*Formula above is an equivalent alias; verify the original expression in Power BI.*

### 6. NO.OF Patients with Recorded Health Condition

```
NO.OF Patients with Recorded Health Condition =
[Patients with Recorded Health Condition]
```

*Formula above is an equivalent alias; verify the original expression in Power BI.*

### 7. NO.OF Patients with Recorded Organ Category

```
NO.OF Patients with Recorded Organ Category =
[Patients with Recorded Organ]
```

*Formula above is an equivalent alias; verify the original expression in Power BI.*

### 8. Current Smokers %

```
Current Smokers % =
DIVIDE(
    [Current Smokers],
    [Total Patients],
    0
)
```

### 9. Recorded Organ %

```
Recorded Organ % =
DIVIDE(
    [Patients with Recorded Organ],
    [Total Patients],
    0
)
```

### 10. Recorded Health Condition %

```
Recorded Health Condition % =
DIVIDE(
    [Patients with Recorded Health Condition],
    [Total Patients],
    0
)
```

### 11. Patients Without Recorded Organ

```
Patients Without Recorded Organ =
CALCULATE(
    DISTINCTCOUNT('01_smoking_health_analysis'[Patient_ID]),
    '01_smoking_health_analysis'[Diagnosed_Organ] = "No Recorded Organ"
)
```

### 12. Patients Without Diagnosed Condition

```
Patients Without Diagnosed Condition =
CALCULATE(
    DISTINCTCOUNT('01_smoking_health_analysis'[Patient_ID]),
    '01_smoking_health_analysis'[Health_Condition] = "No Diagnosed Condition"
)
```

### 13. Patients Count

```
Patients Count =
DISTINCTCOUNT(
    '01_smoking_health_analysis'[Patient_ID]
)
```

### 14. Average Cigarettes Per Day

```
Average Cigarettes Per Day =
AVERAGE(
    '01_smoking_health_analysis'[Cigarettes_Per_Day]
) + 0
```

### 15. Average Cholesterol

```
Average Cholesterol =
AVERAGE(
    '01_smoking_health_analysis'[Total_Cholesterol_mg_dL]
)
```

# C. CALCULATED COLUMNS

## 1. Age Group

```
Age Group =
SWITCH(
    TRUE(),
    '01_smoking_health_analysis'[Age] <= 29, "18–29",
    '01_smoking_health_analysis'[Age] <= 44, "30–44",
    '01_smoking_health_analysis'[Age] <= 59, "45–59",
    '01_smoking_health_analysis'[Age] >= 60, "60+",
    "Unknown"
)
```

## 2. BP Risk Category

```
BP Risk Category =
VAR SBP =
    '01_smoking_health_analysis'[Systolic_BP_mmHg]

VAR DBP =
    '01_smoking_health_analysis'[Diastolic_BP_mmHg]

RETURN
SWITCH(
    TRUE(),
    SBP < 90 || DBP < 60, "Low BP",
    SBP >= 140 || DBP >= 90, "Stage 2 Hypertension",
    SBP >= 130 || DBP >= 80, "Stage 1 Hypertension",
    SBP >= 120 && DBP < 80, "Elevated",
    "Normal"
)
```

## 3. Smoking Exposure Level

```
Smoking Exposure Level =
SWITCH(
    TRUE(),
    '01_smoking_health_analysis'[Years_Smoking] = 0, "No Exposure",
    '01_smoking_health_analysis'[Years_Smoking] <= 5, "1–5 Years",
    '01_smoking_health_analysis'[Years_Smoking] <= 15, "6–15 Years",
    '01_smoking_health_analysis'[Years_Smoking] <= 25, "16–25 Years",
    '01_smoking_health_analysis'[Years_Smoking] > 25, "26+ Years",
    "Unknown"
)
```


## DASHBOARD OVERVIEW
- ORIGINAL DATASET : [Smoking_Health_Analysis_Data.zip](https://github.com/user-attachments/files/36935130/Smoking_Health_Analysis_Data.zip)
- DASHBOARD PDF FILE :[SMOKING HEALTH ANALYSIS.pdf](https://github.com/user-attachments/files/36935333/SMOKING.HEALTH.ANALYSIS.pdf)
- DASHBOARD SCREENSHOTS :
1. <img width="755" height="433" alt="HOME" src="https://github.com/user-attachments/assets/15e8377f-a08a-4b5b-8130-9699f7a43fe9" />
2. <img width="751" height="429" alt="HEALTH KPI&#39;S" src="https://github.com/user-attachments/assets/4d45f3e9-8ac9-4229-b2c7-9ea2b74cec8b" />
3.<img width="744" height="422" alt="Patients&#39;s BP and Age" src="https://github.com/user-attachments/assets/cc0d0276-22fc-462c-b8fe-5b6c7c1d4f95" />
4.<img width="746" height="419" alt="Smoking and Health patterns" src="https://github.com/user-attachments/assets/99c25590-9e3e-48e6-85b9-fa487b06596a" />
5.<img width="743" height="434" alt="Demographics" src="https://github.com/user-attachments/assets/5a8bc69a-7712-45de-8845-b1f096067ecb" />


## KEY FINDINGS


The Smoking & Health Analytics Dashboard revealed the following insights from the analysis of 10,000 patient records.

## 1. Smoking Status Distribution

- Never Smoked: 4,263 patients (42.63%).
- Current Smoker: 3,015 patients (30.15%).
- Former Smoker: 2,722 patients (27.22%).

Never smokers represented the largest group, while current smokers accounted for approximately 30% of the patient population.

## 2. Daily Cigarette Consumption

- Current smokers consumed an average of approximately 17.1 cigarettes per day.
- Former smokers and never smokers had an average recorded daily consumption of zero.
- The comparison highlights differences in daily cigarette consumption across smoking-status groups.

## 3. Diagnosed Organ Distribution

The distribution of patients across diagnosed-organ categories was:

| Diagnosed Organ | Patients |
|---|---:|
| Lungs | 2,792 |
| No Recorded Organ | 2,773 |
| Heart | 2,197 |
| Liver | 1,231 |
| Kidneys | 1,007 |

**Key observation:** Lungs represented the largest recorded-organ category, accounting for 2,792 patients (27.92%). A further 2,773 records (27.73%) had no recorded organ.

## 4. Health Condition Distribution

The dashboard identified the following distribution of recorded health conditions:

| Health Condition | Patients |
|---|---:|
| No Diagnosed Condition | 4,228 |
| COPD | 707 |
| Reduced Lung Function | 689 |
| Asthma | 550 |
| Coronary Artery Disease | 530 |
| Hypertension | 494 |
| High Cholesterol | 476 |
| Fatty Liver | 409 |
| Arrhythmia | 403 |
| Heart Failure | 285 |
| Type 2 Diabetes | 267 |
| Reduced Kidney Function | 252 |
| Liver Inflammation | 234 |
| Chronic Kidney Disease | 199 |
| Kidney Stones | 141 |
| Reduced Liver Function | 126 |

**Key observations:**
- No Diagnosed Condition was the largest category, with 4,228 records.
- COPD was the most frequent recorded health condition, with 707 patients.
- Reduced Lung Function was recorded for 689 patients.
- Asthma accounted for 550 patients.
- Coronary Artery Disease and Hypertension accounted for 530 and 494 patients, respectively.

## 5. Age and Blood Pressure Analysis

- Patients were segmented into four age groups: 18–29, 30–44, 45–59, and 60+.
- Blood pressure readings were classified into analytical risk categories.
- The dashboard enables comparisons of BP risk distributions across age groups and gender.

## 6. Cholesterol and Blood Pressure

- Average cholesterol levels across BP risk categories were relatively close, approximately ranging from 191 to 198 mg/dL.
- No substantial difference in average cholesterol was apparent from this comparison alone.
- Further investigation would be needed to understand the relationship between cholesterol and blood pressure.

## 7. Smoking Exposure Analysis

- Patients were grouped according to smoking duration: No Exposure, 1–5 Years, 6–15 Years, 16–25 Years, and 26+ Years.
- The dashboard allows exploration of health-condition distributions across these exposure-duration groups.
- Current smokers were also examined across different age groups.

## Scope & Disclaimer

These findings are descriptive and exploratory. They do not establish medical diagnoses, demonstrate causal relationships, or prove that smoking causes specific health conditions.

The analysis provides a consolidated view of smoking habits, patient demographics, diagnosed-organ distribution, recorded health conditions, blood pressure classifications, and cholesterol levels.

The findings demonstrate how Power BI can transform patient-level data into interactive visual insights, helping management explore population patterns and identify areas requiring further investigation.

## HEALTH RECOMMENDATIONS

The following priorities are derived from the observed patterns in the 10,000-patient dataset. They are intended to help management identify areas for further review, patient awareness, and healthcare monitoring.

## Priority 1: Respiratory Health Awareness & Monitoring

**Finding:**
- COPD: 707 patients
- Reduced Lung Function: 689 patients
- Asthma: 550 patients
- Lungs recorded as diagnosed organ: 2,792 patients

**Recommended actions:**
- Prioritize respiratory-health awareness and appropriate follow-up initiatives.
- Consider targeted smoking-cessation support for current smokers.
- Encourage clinical assessment for patients with recorded respiratory conditions.
- Monitor respiratory-condition distributions in future reporting periods.

**Management priority:** High — respiratory conditions represent a substantial part of the recorded health-condition data.

## Priority 2: Smoking Cessation Initiatives

**Finding:**
- Current smokers: 3,015 (30.15%).
- Average cigarette consumption among current smokers: approximately 17.1 cigarettes per day.
- Former smokers: 2,722 (27.22%).

**Recommended actions:**
- Introduce structured smoking-cessation awareness campaigns.
- Provide access to qualified cessation counseling and support services.
- Encourage follow-up monitoring of smoking status.
- Evaluate participation and progress in cessation initiatives over time.

**Management priority:** High — active smoking is present in approximately three out of every ten patient records.

## Priority 3: Cardiovascular Health Monitoring

**Finding:**
- Coronary Artery Disease: 530 patients
- Hypertension: 494 patients
- Arrhythmia: 403 patients
- Heart Failure: 285 patients
- Heart recorded as diagnosed organ: 2,197 patients

**Recommended actions:**
- Strengthen awareness of cardiovascular health indicators.
- Encourage appropriate blood pressure monitoring.
- Support timely clinical follow-up for patients with recorded cardiovascular conditions.
- Review cardiovascular-condition distributions across age groups and gender.

**Management priority:** High — cardiovascular conditions form an important area for patient-health monitoring.

## Priority 4: Organ-Specific Health Follow-up

**Finding:**
- Lungs: 2,792
- Heart: 2,197
- Liver: 1,231
- Kidneys: 1,007

**Recommended actions:**
- Review patient records by diagnosed-organ category.
- Identify areas requiring additional clinical review or patient education.
- Encourage appropriate follow-up for recorded kidney and liver conditions.
- Maintain separate reporting for organ records and diagnosed health conditions.

**Management priority:** High — organ-wise reporting helps management identify where recorded health concerns are concentrated.

## Priority 5: Improve Patient Record Completeness

**Finding:**
- No Recorded Organ: 2,773 records (27.73%).
- No Diagnosed Condition: 4,228 records (42.28%).
- 39 records have a recorded organ but no diagnosed health condition.
- The supplied health-condition counts total 9,990, leaving 10 records to reconcile against the 10,000-patient dataset.

**Recommended actions:**
- Review records with no recorded organ or diagnosed condition.
- Distinguish missing information from an explicitly recorded absence of diagnosis.
- Investigate the 10-record difference in the health-condition distribution.
- Establish consistent data-entry and validation procedures.

**Management priority:** High — better data completeness and consistency improve the reliability of future reporting.

## Priority 6: Blood Pressure & Cholesterol Monitoring

**Finding:**
- Average cholesterol values across BP risk categories were approximately 191–198 mg/dL.
- The dashboard enables BP comparisons across age groups and gender.

**Recommended actions:**
- Continue monitoring blood pressure and cholesterol as separate health indicators.
- Review individual results and relevant clinical context rather than relying only on category averages.
- Examine BP distributions across demographic groups.
- Encourage appropriate clinical evaluation of abnormal readings.

**Management priority:** Medium — the dashboard supports further investigation, but the relatively close average cholesterol values do not establish a meaningful difference between BP categories.

## Priority 7: Age-Based Preventive Health Initiatives

**Finding:**
- Patients are classified into four age groups: 18–29, 30–44, 45–59, and 60+.
- Current smokers are compared across age groups.
- BP risk categories are also analyzed by age and gender.

**Recommended actions:**
- Use age-group comparisons to identify populations that may benefit from targeted health-awareness initiatives.
- Review smoking patterns across age categories.
- Plan appropriate preventive-health communication for different patient groups.
- Evaluate changes in demographic distributions over time when additional data becomes available.

**Management priority:** Medium — demographic segmentation can help guide targeted awareness and monitoring.

## Management Action Plan

| Priority | Focus area | Proposed management action |
|---|---|---|
| High | Respiratory health | Strengthen respiratory awareness and follow-up |
| High | Smoking cessation | Develop targeted cessation initiatives |
| High | Cardiovascular health | Improve BP and cardiovascular monitoring |
| High | Organ-specific health | Review recorded organ-related conditions |
| High | Data quality | Validate incomplete and inconsistent records |
| Medium | BP and cholesterol | Continue indicator-based monitoring |
| Medium | Age-based analysis | Develop targeted awareness initiatives |

## Expected Management Benefits

Implementing these recommendations may help management:

- Identify patient groups requiring further attention.
- Improve smoking-cessation awareness and support.
- Strengthen monitoring of respiratory and cardiovascular health.
- Improve patient-record completeness and reporting reliability.
- Use demographic and health-indicator insights to guide future healthcare initiatives.

## Important Disclaimer

These priorities are based on descriptive patterns in the available dataset. Patient counts do not independently establish disease severity, clinical urgency, or causal relationships. The recommendations support exploratory analysis and management planning; clinical decisions must be made by qualified healthcare professionals.

## HOW TO USE DASHBOARD

The Smoking & Health Analytics Dashboard is an interactive Power BI reporting solution designed to help users explore patient demographics, smoking habits, recorded health conditions, and key health indicators.

## 1. Home Page – Overall Patient Overview

Start with the Home page to understand the overall patient population.

The page displays four key performance indicators:
- Total Patients
- Number of Current Smokers
- Patients with Recorded Health Conditions
- Patients with Recorded Organ Categories

Use the navigation buttons to move to the different analytical pages.

## 2. Patient Health – Age and Blood Pressure Analysis

This page helps users explore patient distribution across age groups and blood pressure risk categories.

Available visuals:
- Total Patients by Age Group
- Total Patients by Age Group and BP Risk Category
- Total Patients by BP Risk Category
- Total Patients by Gender and BP Risk Category

Users can compare blood pressure classifications across age groups and gender to explore demographic patterns.

## 3. Smoking Patterns and Health Indicators

This page focuses on smoking behavior and recorded health indicators.

Available visuals:
- Average Cigarettes Per Day by Smoking Status
- Total Patients by Smoking Status
- Organ-wise Health Condition Distribution
- Average Cholesterol by BP Risk Category

Users can compare smoking-status groups, examine recorded health conditions across organs, and explore average cholesterol levels across BP risk categories.

## 4. Demographics and Health Patterns

This page explores current smoking patterns across age groups and health-condition distributions across smoking exposure levels.

Available visuals:
- Current Smokers Percentage by Age Group
- Total Patients by Smoking Exposure Level and Health Condition

Users can examine how smoking-duration categories and demographic groups are represented in the dataset.

## 5. Using the Filter Panel

The filter panel is available on the analytical pages.

Depending on the page, users can filter the report using:
- Health Condition
- Age Group
- BP Risk Category
- Gender
- Smoking Status

To use a filter:

1. Select a category or value from the filter panel.
2. The connected visuals update according to the selected filter.
3. Select additional values to explore different patient segments.
4. Use the Select All option to restore all available categories within a slicer.

Multiple filters can be applied together to explore specific combinations.

## 6. Navigating Between Pages

- Use the navigation buttons on the Home page to open an analytical page.
- Use the Home button on each analytical page to return to the Home page.
- Explore different pages to understand the patient population from multiple analytical perspectives.

## 7. Interpreting the Results

- KPI cards provide a quick overview of important patient metrics.
- Charts help compare patient distributions and health indicators.
- Filters allow users to investigate specific demographic and health-condition segments.
- All displayed results should be interpreted within the context of the selected filters.

## PROJECT LIMITATIONS

- **Dataset Scope:** Analysis is limited to 10,000 patient records and may not represent the wider population.
- **Data Completeness:** Some records contain "No Recorded Organ" or "No Diagnosed Condition" categories.
- **Limited Clinical Context:** Complete medical history, medication details, and other clinical factors are not available.
- **Simplified Classifications:** BP risk categories and smoking exposure groups are analytical classifications, not clinical standards.
- **No Causal Analysis:** The dashboard identifies patterns but does not establish that smoking causes specific health conditions.
- **No Predictive Capability:** The project focuses on descriptive analysis and does not predict diseases or recommend treatments.
- **Time-Based Limitations:** The analysis does not establish individual patient health progression over time.

**Note:** This dashboard is intended for educational and exploratory analysis, not medical diagnosis or clinical decision-making.
