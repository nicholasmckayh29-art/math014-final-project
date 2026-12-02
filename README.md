
# Planetary Heartbeat
### Uncovering Patterns in Seismic Activity Around the World

**Author:** Nicholas Andre Mckay  
**Course:** MATH 014 – Introduction to Data Science  
**Institution:** Howard University  
**Semester:** Fall 2026

## Project Overview

This project explores global seismic activity using earthquake data collected by the United States Geological Survey (USGS). It examines the relationships between earthquake magnitude, depth, geographical location and the occurrence of nearby seismic events over time.

## Dataset

- Source: [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php)
- Date accessed: November 17, 2026
- Original observations: 9,799
- Observations after cleaning: 9,449
- Original dataset: `all_month.csv`

## Research Questions

1. What relationships exist between earthquake magnitude, depth and geographical location?
2. How geographically concentrated is earthquake activity?
3. How does nearby seismic activity change before and after earthquakes of magnitude 5.0 or greater?

## Key Findings

- Earthquake magnitude and depth had a moderate positive correlation of approximately 0.35.
- Approximately 74.7% of earthquakes were concentrated within the ten most active geographical grid cells.
- Nearby smaller earthquake counts increased by approximately 30.4% on average following larger earthquakes.
- Most recorded earthquakes were shallow, occurring at depths below 70 km.

These findings describe observed patterns and do not establish causation.

## Tools and Libraries

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Plotly
- Scikit-learn

## Project Files

- Jupyter Notebook – Data cleaning, analysis and visualizations.
- HTML Notebook – Rendered version of the analysis.
- Raw Dataset – Original USGS earthquake records.
- Cleaned Dataset – Processed earthquake records.
- Final Report – Detailed methodology, findings and conclusions.
- Presentation – Summary of the project and its findings.
- `project_outputs/` – Exported visualizations.

## Reproducing the Analysis

Clone this repository:

    git clone https://github.com/nicholasmckayh29-art/math014-final-project.git

Install the necessary Python libraries and open the Jupyter notebook. Ensure that `all_month.csv` is in the same directory as the notebook, then run all cells.

## Limitations

The analysis covers approximately one month of seismic activity. Differences in monitoring coverage, earthquake detection and overlapping observation windows may influence the findings.

## Acknowledgments

USGS for providing publicly accessible earthquake data. I also acknowledge the feedback provided by Dr. Meenakshi Nerolu as it deeply informed how I approached this project.
