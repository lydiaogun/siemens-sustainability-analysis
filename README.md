# Sustainability Attitude–Behaviour Analysis | Siemens x University of Birmingham

A data analysis project completed as part of the Birmingham Project with Siemens (June 2025), 
investigating the gap between students' environmental attitudes and their actual behaviours.

## Project Overview

Designed and analysed a 100-response SurveyMonkey survey to understand sustainability 
attitudes and behaviours among university students. The key finding was a 44 percentage 
point gap between students who said they cared about sustainability (70%) and those who 
actively acted on it (26%).

## What I Did

- Designed the survey and applied Excel validation rules (IF/ISBLANK) to enforce 
  data quality, retaining 92 valid responses after removing incomplete entries
- Performed segmentation analysis in Excel (PivotTables, COUNTIF) across accommodation 
  type, year group and distance from campus to identify priority groups
- Automated the full analysis pipeline in Python using pandas to make it reproducible 
  and generate reusable outputs
- Built and evaluated a logistic regression classifier (scikit-learn) to predict 
  which students were likely to take action (75.3% train accuracy, 63.2% test accuracy)
- Produced visualisations in matplotlib and seaborn
- Translated findings into product recommendations and presented to Siemens engineers

## Key Finding

Off-campus students in Years 2–3 showed the largest attitude–behaviour gap and were 
identified as the highest-priority group for targeted sustainability interventions.

## Tools & Libraries

- Python: pandas, scikit-learn, matplotlib, seaborn
- Excel: PivotTables, COUNTIF, IF/ISBLANK validation
- SurveyMonkey (survey design)

Note: The data used in this project is synthetic and for demonstration purposes only.