# Bellabeat Fitbit Case Study

Data analysis case study examining how users engage with smart fitness devices day to day, and what those patterns suggest for Bellabeat's marketing strategy and product features.

**[View the live Tableau dashboard →](https://public.tableau.com/app/profile/ethan.nicolas/viz/BellaBeatDataSource/BellabeatOverview)**

## Business Task

This analysis examines how users engage with smart fitness devices on a day to day basis, typically 5,000 to 12,000 steps daily, 6.5 to 7.5 hours of sleep per night, and data logged around 5 to 6 days per week, to understand patterns of engagement and disengagement among wearable device users, particularly as they apply to Bellabeat's female customer base. These insights will inform Bellabeat's marketing strategy, with an emphasis on features such as a weekly reflection/check in that surfaces personalized insights (for example, "your most active day was Wednesday," or "you're most consistent when you sleep 7+ hours") that give users a reason to stay engaged beyond raw step counts.

## Data Source

This analysis uses the [FitBit Fitness Tracker Data](https://www.kaggle.com/datasets/arashnic/fitbit) (public domain, CC0) from Kaggle, containing personal fitness tracker data from Fitbit users who consented to share it, including daily activity, steps, heart rate, sleep, and weight data over a roughly one month period (March–April 2016).

**Limitations:** Small sample size (35 users), data is over 8 years old, users self-selected into sharing (likely skews toward people already comfortable with fitness trackers), no demographic data available (age, gender), and uneven coverage across data types — daily activity covers all 35 users, but sleep data covers only 23 and weight data only 11.

## Tools Used

- **Python** (pandas) — data cleaning, reshaping the minute-level sleep data into daily totals, merging activity + sleep
- **SQL** (Google BigQuery) — verifying findings independently, aggregate queries
- **Tableau Public** — data visualization and dashboard

## Key Findings

1. **Users are sedentary ~82-83% of their tracked day** — confirmed three separate ways (Python, SQL, Tableau), all landing in the same range. This is a habit/behavior story, not just a "low step count" story.
2. **Activity varies noticeably by weekday** — Saturday highest, Sunday lowest in this sample.
3. **Logging consistency drops off significantly** — most users logged well under the full 31-day window, some as few as 4 days, pointing to an engagement/retention issue rather than a data collection issue.

## Recommendations

1. Lead marketing messaging with the sedentary-time story rather than step counts — it's a stronger, more relatable insight ("you're sitting 17 hours a day" hits harder than "walk more").
2. Use weekday activity patterns to time reminder notifications around lower-engagement days.
3. Build a weekly reflection/check-in feature into the Bellabeat app, surfacing personalized insights, to give users a reason to stay engaged with the membership beyond raw step tracking — directly targeting the drop-off found in the data.

## Repo Contents

- `bellabeat_data_cleaning.ipynb` — Python cleaning and merging notebook
- `screenshots/` — SQL queries and results (BigQuery)
- This README

## Process Notes

Cleaning involved checking for duplicate rows, converting date columns to proper date types, reshaping minute-level sleep data into one row per user per night, and merging activity + sleep data on user ID and date. SQL queries independently verified the Python findings. Full detail is documented in the notebook and query screenshots.
