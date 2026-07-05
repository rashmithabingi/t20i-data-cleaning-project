# T20I Player Stats – Data Cleaning & Reporting Automation

Automates data cleaning and reporting for T20 International cricket player statistics, built for a Skill Development internship project.

## Project Overview
Raw T20I player stats data contained common real-world data quality issues: duplicate records, missing values, inconsistent team name formats, and mixed date formats. This project cleans the dataset and builds an interactive Power BI dashboard to surface key insights.

## Files in this Repository
| File | Description |
|---|---|
| `t20i_player_stats_raw.csv` | Original raw dataset with intentional data quality issues |
| `t20i_player_stats_raw.xlsx` | Cleaned dataset (Excel) |
| `t20_dashboard.pbix` | Power BI dashboard with visual summaries |

## Data Cleaning Steps (Excel)
1. **Removed duplicate rows** using Excel's Remove Duplicates tool
2. **Filled missing values**:
   - `wickets_taken` blanks → filled with 0
   - `runs_scored`, `balls_faced`, `overs_bowled`, `strike_rate` blanks → filled with column averages
3. **Standardized team names** (e.g., `IND`, `india` → `India`; `ENG` → `England`; `AUS`, `australia` → `Australia`; `PAK` → `Pakistan`)
4. **Standardized date formats** using Text to Columns (MDY parsing) so all dates are recognized as proper date values

## Dashboard Visuals (Power BI)
- **Top Run Scorers** – clustered bar chart ranking players by total runs
- **Top Wicket Takers** – clustered bar chart ranking players by total wickets
- **Team-wise Match Count** – column chart comparing number of matches per team
- **Strike Rate Trend** – line chart showing strike rate over match dates

## Tools Used
- Microsoft Excel (data cleaning)
- Microsoft Power BI Desktop (visualization/reporting)

## Key Learnings
- Practical, hands-on data cleaning workflow: duplicates, missing values, and inconsistent categorical/date data
- Building and formatting Power BI visuals connected to a cleaned Excel data source
- Troubleshooting common data type and formula issues during the cleaning process

## Author
Rashmitha Bingi
