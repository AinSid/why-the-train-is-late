# Why the Train Is Late
Ain Siddiqui and Noah Apteker

## Files
- `EDAV_Subway_Analysis.ipynb`: analysis and all 11 figures.
- `Project_Report.pdf`: project report.
- `presentation.html`: interactive presentation.
- `data/`: the two datasets used in the analysis.

Open `EDAV_Subway_Analysis.ipynb` in Jupyter or use [Google Colab](https://colab.research.google.com/github/AinSid/why-the-train-is-late/blob/main/EDAV_Subway_Analysis.ipynb) after the repository has been published. Run all cells in order. The notebook uses the included data files or downloads the same files from GitHub automatically. No Drive authentication or manual uploads are needed. Open `presentation.html` in a browser to view the presentation.

## Data
- [MTA Subway Delay-Causing Incidents](https://data.ny.gov/Transportation/MTA-Subway-Delay-Causing-Incidents-Beginning-2020/g937-7k7c), January 2020–October 2026.
- [MTA Service Alerts](https://data.ny.gov/Transportation/MTA-Service-Alerts-Beginning-April-2020/7kct-peq7), April 2020–August 2026. The compressed snapshot retains the subway alert records and six fields used in the analysis.

The analysis sums incident counts, excludes zero-count rows with missing categories, and groups incidents by month, year, cause, and subway line. Service alerts are grouped by event ID, with each affected line pair counted once per event. Figures are numbered to match the report.

[Project report](https://docs.google.com/document/d/1YD_SF4R-Lkdfk1rfifXWd9MpSiFHuuD95zJnA7kSsgM/edit) | [Project website](https://whythetrainislate.netlify.app/)
