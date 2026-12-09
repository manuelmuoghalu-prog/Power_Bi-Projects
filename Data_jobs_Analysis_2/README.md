# Data Jobs Dashboard

An interactive Power BI dashboard that explores the data job market: how many jobs exist, which skills employers ask for most, and what each role pays.

![Data Jobs Dashboard](Images/Dashboard.png)

## Download the Power BI File

The `.pbix` file is too large for GitHub, so it is hosted on Google Drive.

**[Download the Power BI file (.pbix)](https://drive.google.com/drive/folders/15AO-mhEHpcqqFiCOOQSfhPHu-hNhmsOu)**

> Open it with Power BI Desktop (free, Windows only).

## Project Overview

This project analyzes a dataset of data-related job postings to answer three questions:

1. Which skills are most in demand?
2. Which job titles pay the most?
3. How do demand and pay change by role and country?

## Headline Metrics

| Metric | Value |
|---|---|
| Total job postings | 479K |
| Median yearly salary | $113K |
| Median hourly salary | $47.62 |
| Average skills per job | 4.8 |

## Key Insights

- **Python and SQL dominate demand.** Python appears in about 244K postings and SQL in about 240K, more than double any other skill.
- **Cloud skills come next.** AWS (100K) and Azure (94K) rank third and fourth, ahead of Tableau (74K), Spark (72K), R (72K), Excel (72K), Power BI (66K) and Java (51K).
- **Senior and ML roles pay the most.** Senior Data Scientist ($156K) and Machine Learning Engineer ($155K) lead, followed by Senior Data Engineer ($147K) and Software Engineer ($145K).
- **Analyst roles sit at the lower end.** Data Analyst ($90K) and Business Analyst ($95K) have the lowest median salaries of the titles shown, though Senior Data Analyst reaches $107K.
- **Seniority matters.** Senior titles consistently out-earn their non-senior equivalents.

## Dashboard Features

- **Job title slicer** to filter by role (`job_title_short`)
- **Country slicer** to filter by location (`job_country`)
- **Clear Slicers** button to reset all filters
- **Skills chart toggle** to switch between Job Count and Job Percent
- **Salary chart toggle** to switch between Median Yearly and Median Hourly Salary
- **KPI cards** that update with every filter

## Tools Used

- Power BI Desktop
- Power Query for data cleaning and transformation
- DAX for measures (job count, median salary, skills per job)


## How to Use

1. Download the `.pbix` file from the Drive link above.
2. Open it in Power BI Desktop.
3. Use the slicers at the top to filter by job title and country.
4. Use the buttons under each chart to switch the view.

## Data Source

- Dataset: `Jobs_posting_Facts`
- Source: `Luke Barousse`

## Author

**Emmanuel**
Mechanical and Design Engineer, building data skills with Power BI.

