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
├── Manufacturing_Analysis.ipynb
├── machine_hourly_data.csv
├── machine_interval_data.csv
├── README.md
└── .gitignore
```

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
pip install pandas numpy matplotlib notebook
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
