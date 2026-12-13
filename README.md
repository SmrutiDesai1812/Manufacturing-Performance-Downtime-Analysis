# Manufacturing-Performance-Downtime-Analysis
Python-based manufacturing data analysis project using Pandas, NumPy, and Matplotlib to evaluate machine performance, downtime patterns, critical alarms, and preventive maintenance priorities.

## Project Overview

This project analyzes manufacturing machine performance, downtime patterns, operational states, and alarm behavior using the PIADE manufacturing dataset.

The objective is to identify operational inefficiencies, understand machine-specific performance challenges, and provide data-driven recommendations for maintenance prioritization and process improvement.

## Business Objectives

- Identify machines with the highest downtime.
- Analyze downtime frequency, duration, and monthly trends.
- Compare operational performance across machines.
- Identify critical alarm codes associated with downtime.
- Understand operational state transitions.
- Provide actionable business and maintenance recommendations.

## Dataset Description

The project uses two complementary manufacturing datasets covering approximately January 2020 to January 2022.

| Dataset | Records | Columns |
|---|---:|---:|
| Interval Dataset | 429,394 | 10 |
| Hourly Dataset | 23,376 | 164 |

Both datasets contain information about five manufacturing machines: s_1, s_2, s_3, s_4, and s_5.

### Interval Dataset

Contains individual machine events, timestamps, event durations, operational states, alarm codes, PI, PO, and speed measurements.

### Hourly Dataset

Contains hourly machine summaries, operational state proportions, state transitions, and alarm counts.


## Dataset Source & Attribution

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.7071747.svg)](https://doi.org/10.5281/zenodo.7071747)

This project uses the Packaging Industry Anomaly DEtection (PIADE) Dataset, publicly available on Zenodo.

- **Dataset:** Packaging Industry Anomaly DEtection (PIADE)
- **Source:** [Zenodo](https://zenodo.org/records/7071747)
- **Published:** September 29, 2022
- **Version:** 1.0.0
- **DOI:** 10.5281/zenodo.7071747
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

### Original Authors

- Diego Tosato
- Enrico Convento
- Chiara Masiero
- Gian Antonio Susto
- Alessandro Beghi

### Dataset File Mapping

| Original Dataset File | Project File |
|---|---|
| raw_data.csv | machine_interval_data.csv |
| sequences_1h_data.csv | machine_hourly_data.csv |

### Citation

Tosato, D., Convento, E., Masiero, C., Susto, G. A., & Beghi, A. (2022). Packaging Industry Anomaly DEtection (PIADE) Dataset (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7071747

### Acknowledgment

All credit for the original dataset belongs to its respective authors.

The dataset files have been renamed for clarity. Data cleaning, exploratory analysis, visualizations, business interpretations, and recommendations were developed independently as part of this educational and data analytics portfolio project.


## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Git & GitHub

## Project Workflow

1. Data Understanding
2. Data Cleaning and Validation
3. Cross-Dataset Comparison
4. Exploratory Data Analysis (EDA)
5. Data Visualization
6. Business Interpretation
7. Recommendations and Conclusion

## Data Cleaning & Validation

- Examined dataset structure and data types.
- Checked missing values and duplicate records.
- Converted timestamps into UTC datetime format.
- Validated event durations and timestamp consistency.
- Identified overlapping machine intervals.
- Validated operational state proportions.
- Examined alarm formats and missing alarm values.
- Checked numerical values and transition counts.
- Compared machine IDs, timestamps, and alarm counts across datasets.

Missing alarm values were retained to avoid incorrectly treating missing information as zero alarm occurrences.

## Exploratory Data Analysis

The project addresses ten analytical questions:

1. Which machine has the highest total downtime?
2. How is machine time distributed across operational states?
3. How frequently does each machine experience downtime, and how long do these events last?
4. How does downtime change monthly for each machine?
5. Which alarm codes occur most frequently during downtime?
6. During which hours is the average downtime percentage highest?
7. Which machines experience the most frequent operational state changes?
8. Which operational state transitions occur most frequently?
9. How do PI, PO, and speed vary across machines and operational states?
10. Which alarm codes contribute the most to downtime for each machine?

## Key Findings

| Performance Indicator | Finding |
|---|---|
| Highest total downtime | s_1 — 1,393.36 hours |
| Highest interval-based downtime percentage | s_2 — 10.37% |
| Highest average hourly production proportion | s_5 — 73.54% |
| Lowest average hourly production proportion | s_2 — 47.07% |
| Highest average hourly performance loss | s_4 — 25.50% |
| Longest average downtime interval | s_3 — 3.58 minutes |
| Peak average hourly downtime | 06:00 UTC — 18.04% |
| Matching aggregate alarm counts | 130 common alarm codes |

### Machine-Specific Critical Alarms

| Machine | Critical Alarm | Associated Downtime |
|---|---|---:|
| s_1 | A_065 | 857.93 hours |
| s_2 | A_001 | 181.06 hours |
| s_3 | A_006 | 233.85 hours |
| s_4 | A_005 | 71.38 hours |
| s_5 | A_101 | 284.54 hours |

The results demonstrate that different machines experience different operational challenges, highlighting the importance of machine-specific maintenance strategies.


## Data Visualizations & Business Insights

### 1. Downtime Percentage by Machine

![Downtime Percentage](Images/downtime-percentage.png)

**Key Insight:** Machines s_2 and s_1 recorded the highest downtime percentages of 10.37% and 10.35%, respectively. Machine s_5 recorded the lowest downtime percentage of 3.44%.

**Business Implication:** Prioritize reliability investigations and maintenance planning for machines s_1 and s_2.

---

### 2. Machine Time Distribution by Operational State

![Operational States](Images/operational-states.png)

**Key Insight:** Machine s_5 recorded the highest average production proportion, while s_2 recorded the lowest. Machine s_4 experienced comparatively high performance loss.

**Business Implication:** Investigate performance losses in s_4 and examine potentially transferable operating practices from s_5.

---

### 3. Monthly Machine Downtime Trends

![Monthly Downtime](Images/monthly-downtime.png)

**Key Insight:** Machine s_1 recorded comparatively high downtime across many months, with a significant peak in July 2021.

**Business Implication:** Investigate recurring downtime patterns and historical maintenance activities to improve maintenance planning.

Missing monthly observations and differences in recording periods should be considered when interpreting these trends.

---

### 4. Average Downtime by Hour of Day

![Hourly Downtime](Images/hourly-downtime.png)

**Key Insight:** Average downtime peaks around 06:00 UTC at approximately 18%.

**Business Implication:** Investigate operating conditions, staffing and maintenance activities during high-downtime hours after confirming the local timezone and production shifts.

---

### 5. Downtime Frequency and Average Duration

![Downtime Frequency and Duration](Images/downtime-frequency-duration.png)

**Key Insight:** Machine s_1 recorded the highest downtime event frequency, while s_3 recorded the longest average downtime duration.

**Business Implication:** Develop different maintenance strategies to address frequent interruptions and longer downtime intervals.

---

### 6. Top 10 Alarm Codes by Associated Downtime

![Alarm Analysis](Images/alarm-analysis.png)

**Key Insight:** Alarm A_065 was associated with the highest total downtime, followed by A_101 and A_006.

**Business Implication:** Prioritize investigation of these alarm codes using equipment documentation and maintenance records.

Alarm associations do not necessarily establish the root cause of downtime.

---

### 7. Average Operational State Changes by Machine

![Operational State Changes](Images/state-changes.png)

**Key Insight:** Machine s_2 recorded the highest average number of operational state changes per recorded hour, followed by s_4.

**Business Implication:** Investigate frequent operational transitions to identify opportunities for improved process stability.

---

### 8. Top 10 Actual Machine State Transitions

![Machine State Transitions](Images/state-transitions.png)

**Key Insight:** Performance loss to production and production to downtime were the most frequently recorded state transitions.

**Business Implication:** Investigate production interruptions and recovery from performance loss to improve operational continuity.

---


## Business Recommendations

- Prioritize maintenance and reliability investigations for machines s_1 and s_2.
- Investigate high performance loss in machine s_4.
- Examine longer downtime intervals in machine s_3.
- Develop machine-specific preventive maintenance strategies.
- Strengthen monitoring during peak downtime hours after confirming local production shifts.
- Examine the operating practices of machine s_5 for potential improvements.
- Validate PI, PO, and speed measurements before using them as productivity indicators.

## Analytical Limitations

- Differences in machine recording periods may affect performance comparisons.
- Missing alarm values were retained because their meaning was not confirmed.
- Overlapping intervals may affect duration-based calculations.
- Individual downtime records may not represent separate physical stoppages.
- Alarm descriptions and maintenance records were unavailable.
- The exact recording behavior of PI, PO, and speed remains unconfirmed.
- Aggregate alarm consistency does not establish machine-hour-level consistency.
- The analysis identifies patterns and associations rather than causal relationships.

## Project Structure

```text
Manufacturing-Performance-Downtime-Analysis/
│
├── Images/
│   ├── alarm-analysis.png
│   ├── downtime-frequency-duration.png
│   ├── downtime-percentage.png
│   ├── hourly-downtime.png
│   ├── monthly-downtime.png
│   ├── operational-states.png
│   ├── state-changes.png
│   └── state-transitions.png
│
├── .gitignore
├── Manufacturing_Analysis.ipynb
├── README.md
├── machine_hourly_data.csv
├── machine_interval_data.csv
└── requirements.txt
```

## Project Files

| File | Description |
|---|---|
| [Manufacturing_Analysis.ipynb](./Manufacturing_Analysis.ipynb) | Complete Jupyter Notebook containing data cleaning, exploratory data analysis, visualizations and business insights. |
| [machine_interval_data.csv](./machine_interval_data.csv) | Interval-level manufacturing machine event dataset. |
| [machine_hourly_data.csv](./machine_hourly_data.csv) | Hourly aggregated manufacturing machine dataset. |
| [requirements.txt](./requirements.txt) | Required Python libraries and dependencies. |
| [Images](./Images/) | All eight analytical visualizations generated during the project. |


## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/SmrutiDesai1812/Manufacturing-Performance-Downtime-Analysis.git
```

2. Navigate to the project directory:

```bash
cd Manufacturing-Performance-Downtime-Analysis
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Manufacturing_Analysis.ipynb` and run all cells.

## Conclusion

This project demonstrates how manufacturing data can be transformed into meaningful operational insights through systematic data cleaning, validation, exploratory analysis, and visualization.

The findings provide a data-driven foundation for maintenance prioritization, operational monitoring, and future manufacturing process improvement.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Data Quality Assessment
- Statistical Summarization
- Time-Series Analysis
- Data Visualization
- Manufacturing Data Analysis
- Business Problem Solving
- Analytical Reporting
