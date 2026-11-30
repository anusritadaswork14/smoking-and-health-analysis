# Smoking and Health Analysis Dashboard

**Student:** Anusrita Das   
**Tool Used:** Power BI  
**Organization:** Sapphire IQ 

**Domain:** Healthcare Analytics 

## 1. Project Overview

This project focuses on analysing patient-level data to explore smoking habits, recorded health conditions and key health indicators using Microsoft Power BI.

The dashboard was developed to help management understand the distribution of smoking status among patients, examine health conditions across different organs, compare cholesterol levels across blood pressure risk categories and explore patterns across age groups and estimated smoking exposure.

The project uses interactive visualisations, KPI cards and DAX-based calculations to present patient health information in an accessible format.

This is an educational and exploratory healthcare analytics project. The analysis describes patterns in the supplied dataset and does not establish medical diagnoses or prove that smoking causes specific health conditions.

## 2. Dataset

**Dataset:** Smoking and Health Analysis

The original dataset contains:

- **Total records:** 10,000 patients
- **Total columns:** 15
- **Diagnosis date range:** 1 January 2021 – 30 September 2026
- **Data level:** Patient-level records

### Dataset fields

| Field | Description |
|---|---|
| Patient_ID | Unique patient identifier |
| Age | Patient age |
| Gender | Patient gender |
| Region | Geographic region |
| Diagnosis_Date | Recorded diagnosis date |
| Smoking_Status | Current smoker, former smoker or never smoked |
| Cigarettes_Per_Day | Number of cigarettes consumed per day |
| Years_Smoking | Recorded smoking duration in years |
| Diagnosed_Organ | Organ category associated with the recorded condition |
| Health_Condition | Recorded health condition |
| Total_Cholesterol_mg_dL | Total cholesterol measurement |
| Systolic_BP_mmHg | Systolic blood pressure |
| Diastolic_BP_mmHg | Diastolic blood pressure |
| BMI | Body Mass Index |
| Resting_Heart_Rate_bpm | Resting heart rate |

### Project objectives

The analysis follows the four objectives specified in the project brief:

**Objective 1 – Overall Patient Health KPIs**
- Calculate total patients.
- Calculate current smokers.
- Identify patients with recorded organ categories.
- Identify patients with recorded health conditions.

**Objective 2 – DAX Calculated Columns**
- Create age groups: 18–29, 30–44, 45–59 and 60+.
- Create blood pressure risk categories: Lower Range, Elevated and High.

**Objective 3 – Smoking Patterns and Health Indicators**
- Analyse average cigarettes consumed per day by smoking status.
- Examine organ-wise health condition distribution.
- Analyse smoking status distribution.
- Compare average cholesterol levels across blood pressure risk categories.

**Objective 4 – Patient Demographics and Health Patterns**
- Analyse current smokers across age groups.
- Examine recorded health conditions across estimated smoking exposure groups.

## 3. Data Preparation

The original CSV dataset was reviewed and prepared for analysis in Power BI.

### Data quality checks

The following checks were performed on the supplied dataset:

| Check | Result |
|---|---|
| Total records | 10,000 |
| Total columns | 15 |
| Missing values | 0 |
| Exact duplicate rows | 0 |
| Patient identifiers | Present |
| Diagnosis date field | Available |
| Numerical health indicators | Available |

The dataset contains patient demographics, smoking-related information, recorded health conditions and clinical measurements.

### Data transformation and calculated fields

The following calculated categories were used in the Power BI analysis:

**Age Group:** Patients were grouped into four categories:
- 18–29
- 30–44
- 45–59
- 60+

**BP Risk Category:** Blood pressure readings were classified into:
- Lower Range
- Elevated
- High

**Smoking Exposure Group:** Years of smoking were grouped into exposure-duration categories for comparative analysis, including 0 years, 1–5 years, 6–10 years, 11–15 years, 16–20 years, 21–25 years, 26–30 years and above 30 years.

The original CSV dataset was retained as the source dataset.

## 4. KPI Definitions and DAX

The dashboard includes four primary patient-level KPI indicators.

| KPI | Definition |
|---|---|
| Total Patients | Distinct count of Patient_ID |
| Current Smokers | Distinct count of patients whose Smoking_Status is Current Smoker |
| Patients with Recorded Health Condition | Patients whose Health_Condition is not No Diagnosed Condition |
| Patients with Recorded Organ Category | Patients whose Diagnosed_Organ is not No Recorded Organ Condition |

### DAX measure examples

**Total Patients**
```dax
Total Patients =
DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID])
```

**Current Smokers**
```dax
Current Smokers =
CALCULATE(
    DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID]),
    'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker"
)
```

**Patients with Recorded Health Condition**
```dax
Patients with Health Condition =
CALCULATE(
    DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID]),
    'Smoking_Health_Analysis'[Health_Condition]
        <> "No Diagnosed Condition"
)
```

**Patients with Recorded Organ Category**
```dax
Patients with Recorded Organ =
CALCULATE(
    DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID]),
    'Smoking_Health_Analysis'[Diagnosed_Organ]
        <> "No Recorded Organ Condition"
)
```

### Age Group calculated column – illustrative DAX logic

```dax
Age Group =
SWITCH(
    TRUE(),
    'Smoking_Health_Analysis'[Age] <= 29, "18-29",
    'Smoking_Health_Analysis'[Age] <= 44, "30-44",
    'Smoking_Health_Analysis'[Age] <= 59, "45-59",
    "60+"
)
```

The BP Risk Category calculated column classifies patients using their systolic and diastolic blood pressure readings into Lower Range, Elevated and High categories. The exact classification thresholds should follow the rules implemented in the Power BI model.

## 5. Dashboard Preview

![Smoking and Health Analysis Dashboard](screenshots/Smoking%20Health%20Analysis%20Dashboard%20Image.png)

The Power BI dashboard presents patient KPIs and six major visual analysis areas.

### Dashboard visualisations

1. Patient Distribution by Smoking Status
2. Current Smokers by Age Group
3. Average Cholesterol Levels by BP Risk Category
4. Recorded Health Conditions by Smoking Exposure Group
5. Average Cigarettes Smoked per Day by Smoking Status
6. Organ-wise Health Condition Distribution

The dashboard combines these visualisations with four KPI cards to provide an overview of patient smoking patterns and recorded health indicators.

## 6. Key Findings

The analysis produced the following findings:

1. **Smoking status distribution:** Out of 10,000 patients, 4,263 (42.63%) had never smoked, 3,015 (30.15%) were current smokers and 2,722 (27.22%) were former smokers.

2. **Recorded health conditions:** A total of 5,772 patients (57.72%) had a recorded health condition, while 4,228 patients had no diagnosed condition recorded in the dataset.

3. **Organ-wise distribution:** The Lungs category accounted for 2,792 patients, followed by Heart (2,197), Liver (1,231) and Kidneys (1,007). A further 2,773 patients were classified as having no recorded organ condition.

4. **Current smokers by age:** The 60+ age group contained the highest number of current smokers, with 1,124 patients. The remaining groups included 715 patients aged 45–59, 668 aged 30–44 and 508 aged 18–29.

5. **Smoking intensity:** Current smokers reported an average of approximately 17.11 cigarettes per day. Former smokers and never-smokers had an average recorded value of zero cigarettes per day in the supplied dataset.

These findings describe the distribution and patterns observed in the dataset. They should not be interpreted as evidence of a causal relationship between smoking and any particular medical condition.

## 7. Recommendations

Based on the observed findings, the following areas could be considered for further investigation:

1. **Focus on age-group patterns:** The 60+ age group had the highest number of current smokers. Further analysis of age-specific smoking patterns and patient health indicators could help identify areas for targeted health education.

2. **Examine organ-wise health patterns:** The lungs and heart categories account for substantial portions of the recorded organ distribution. Further investigation of the underlying condition records and patient characteristics could provide additional insights.

3. **Monitor smoking-related indicators:** Comparing smoking status, cigarettes consumed per day, smoking duration and recorded health conditions may help identify patterns that warrant further epidemiological investigation.

These recommendations are exploratory and are not clinical or medical recommendations.

## 8. How to Use the Dashboard

The dashboard was developed in Microsoft Power BI.

The dashboard can be explored through its visualisations and available interactive filtering features.

**KPI cards provide an overview of:**
- Total Patients
- Current Smokers
- Patients with Recorded Health Condition
- Patients with Recorded Organ Category

**Visual analysis areas allow users to explore:**
- Smoking status distribution.
- Current smokers across age groups.
- Cholesterol levels across BP risk categories.
- Recorded health conditions across smoking exposure groups.
- Average cigarettes consumed per day by smoking status.
- Organ-wise health condition distribution.

Users can interact with available Power BI visual elements and filters to examine the corresponding patient groups and distributions.

## 9. Limitations

- The analysis is based on the supplied dataset of 10,000 patient records and may not represent a wider population.
- The dataset contains recorded health conditions and organ categories; these should not be interpreted as independent clinical diagnoses made by this project.
- The dashboard presents descriptive comparisons and does not establish causation between smoking exposure and health outcomes.
- The dashboard does not establish the clinical significance of differences in cholesterol or blood pressure.
- Although gender and region are available in the dataset, they are not separately visualised in the current dashboard.
- The analysis is limited to the variables and records available in the original dataset.

## Conclusion

The Smoking and Health Analysis Dashboard demonstrates the application of Microsoft Power BI and DAX in healthcare data analytics.

By combining patient-level information, calculated categories, KPI measures and interactive visualisations, the project provides an overview of smoking habits, patient demographics, recorded health conditions, organ-wise distributions and selected health indicators.

The dashboard supports exploratory analysis and demonstrates how healthcare data can be organised and communicated through data visualisation to support informed analytical discussions.
