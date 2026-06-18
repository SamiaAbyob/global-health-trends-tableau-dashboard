# Global Health Trends Dashboard (1980–2014)


## Overview
An interactive Tableau dashboard analysing global trends in blood
pressure, diabetes, and obesity across 200+ countries from 1980 to 2014.
The project integrates GDP and healthcare expenditure data to uncover
the economic drivers behind global health outcomes.

Completed as part of CST-4060 Visual Data Analysis at
Middlesex University Dubai (2024).

---

## Team Members
| Name | Student ID |
|------|-----------|
| Samia Sabrina Nabi | M00999399 |
| Abeer Hamid | M00999394 |
| Anuja Shukla | M01005967 |
| Hajara Sadiq Ali | M00999034 |

---

## Project Objective
Analyse and identify trends in blood pressure, obesity, and diabetes
across 200 countries from 1980 to 2014. Examine how these conditions
evolved globally, highlight regional patterns, and explore correlations
with GDP and healthcare expenditure.

---

## Dataset
- **Primary:** NCD_RisC dataset — BMI, Diabetes, and Blood Pressure
- **Additional:** GDP per capita, healthcare expenditure per capita,
  regions and sub-regions
- **Period:** 1980 to 2014
- **Coverage:** 200+ countries

**Attribute types used:**
- Nominal/Categorical: Country, Region, Sub-region, Gender
- Discrete Temporal: Year
- Continuous Numeric: Obesity rate, Diabetes prevalence,
  Blood pressure, GDP, Healthcare expenditure

---

## Key Findings

**Blood Pressure**
- Consistent global decline from 1980 to 2014
- North America, Western Europe, and South America showed
  the largest reductions
- Higher healthcare expenditure strongly correlated with BP decline
- South Asia and East Africa showed slight increases — linked to
  lower healthcare investment

**Obesity**
- Consistent global increase across all regions
- Pacific region has very high average obesity but slow growth rate
- South Asia and Southeast Asia show low average but rapidly rising rates
- Strong positive correlation between GDP and obesity levels
- Countries with high healthcare spend show plateauing obesity rates

**Diabetes**
- Strong positive correlation between obesity and diabetes
- Historically higher in women but men have recently surpassed
- Countries investing more in healthcare show slower diabetes growth
- East Asian countries outperforming peers despite similar GDP levels

**Cross-indicator insight**
- Gender is the most significant variable across all three indicators
- Women from a specific region resemble women globally more than
  they resemble men within their own region

---

## Tableau Techniques Used
- Relationship joins across three datasets on Country, Sex and Year
- Calculated fields: percentage change in BP, diabetes, and obesity
- Level of Detail (LOD) calculations for global average benchmarks
- Year bins for temporal period comparisons
- Custom groupings for country clustering by health performance
- Geographic hierarchy: Region → Sub-region → Country
- Geo-maps, scatter plots, bubble charts, and heatmaps

---

## Calculated Measures
Key Tableau calculated fields built for this analysis:

**Percentage Change in Blood Pressure**
- AVG(IF [Year] >= 2010 AND [Year] <= 2014 THEN [Blood Pressure] END) /
AVG(IF [Year] >= 1980 AND [Year] <= 1984 THEN [Blood Pressure] END) - 1

**Global Average Blood Pressure (LOD)**
- { FIXED [Year (bin)] : AVG([Blood Pressure]) }

**Difference From Global Average**
- AVG([Blood Pressure]) - AVG([GlobalAverageBloodPressure])

---

## Files in This Repository

| File | Description |
|------|-------------|
| report/FINAL_REPORT.pdf | Full written analysis report |
| presentation/CourseWork1_v6.pptx | Presentation slides |
| images/ | Dashboard screenshots |

---

## Tools Used
| Tool | Purpose |
|------|---------|
| Tableau Desktop | Dashboard design and all visualisations |
| Excel | Data cleaning and joining additional datasets |
| Python | Supporting clustering analysis |

---

## Academic Context
| | |
|--|--|
| **Module** | CST-4060 Visual Data Analysis |
| **Degree** | MSc in Data Science |
| **University** | Middlesex University Dubai |
| **Year** | 2024 |
| **Type** | Group Coursework |



