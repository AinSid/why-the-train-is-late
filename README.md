# Why the Train Is Late

Ain Siddiqui and Noah Apteker

An analysis of how the causes of NYC subway delays have changed since 2020 and how disruptions affect connected subway lines.

[Project report (PDF)](https://drive.google.com/file/d/1e0Rn4508pFoYmcjK2ZLiqNxs3qUYPdDO/view) | [Project website](https://whythetrainislate.netlify.app/)

## Files

- `EDAV_Subway_Analysis.ipynb`: analysis and figures.
- `Project_Report.pdf`: full report.
- `presentation.html`: interactive presentation.
- `data/`: datasets used in the analysis.

## Data

- [MTA Subway Delay-Causing Incidents](https://data.ny.gov/Transportation/MTA-Subway-Delay-Causing-Incidents-Beginning-2020/g937-7k7c), January 2020–October 2026.
- [MTA Service Alerts](https://data.ny.gov/Transportation/MTA-Service-Alerts-Beginning-April-2020/7kct-peq7), April 2020–August 2026.

Incident counts are aggregated by month, year, reporting category and subway line. Rows with missing reporting categories contained zero incidents and were excluded from category analysis. Service alerts are grouped by event ID, counting each affected pair of lines once per event. The notebook figures follow the numbering in the report.
