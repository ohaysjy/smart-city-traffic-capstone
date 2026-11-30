# smart-city-traffic-capstone

AI, ML and Data Science Capstone Project: **Smart City Traffic Intelligence**, from data analytics to AI-powered mobility. The data is westbound I-94 hourly traffic volume near Minneapolis-St Paul (48,204 records, Oct 2012 to Sep 2018) with weather and holiday information.

## Part 1: Data Analytics

| # | Deliverable |
|---|---|
| 1 | SQLite queries / database | 
| 2 | Statistical and probability analysis | 
| 3 | Power BI dashboard | 
| 4 | 1-2 page Data Analytics Insights Report | 

**To produce Part 1** (from the repo root):

```bash
pip install pandas scipy numpy
python part1_data_analytics/run_part1.py
```
---

### 1) SQLite queries / database

The CSV is loaded into SQLite as two tables:

* `traffic_raw`: the CSV exactly as loaded (48,204 rows, 9 columns).
* `traffic_hourly`: one row per distinct `date_time` (40,575 rows). The raw file repeats an hour when several weather descriptions were recorded, so this table avoids double-counting.

**Load check (Task 1.1):** 48,204 rows, 9 columns; records run from 2012-10-02 09:00 to 2018-09-30 23:00; only `holiday` has nulls (48,143, meaning "not a holiday").

The full file covers Tasks 1.1 to 3.2 and the Power BI checks. Two examples:

```sql
-- Task 1.2: total yearly traffic volume and change vs the previous year
WITH y AS (
  SELECT CAST(strftime('%Y', date_time) AS INTEGER) AS year,
         COUNT(*) AS records,
         COUNT(DISTINCT strftime('%m', date_time)) AS months_covered,
         SUM(traffic_volume) AS total_volume,
         AVG(traffic_volume) AS avg_hourly_volume
  FROM traffic_raw
  WHERE strftime('%Y', date_time) BETWEEN '2012' AND '2017'
  GROUP BY 1
)
SELECT year, records, months_covered, total_volume,
       ROUND(100.0 * (total_volume - LAG(total_volume) OVER (ORDER BY year))
             / LAG(total_volume) OVER (ORDER BY year), 1) AS pct_change,
       ROUND(avg_hourly_volume, 1) AS avg_hourly_volume
FROM y ORDER BY year;
```

```sql
-- Task 3.2: odds of congestion (> 5,500) in clear vs cloudy weather
WITH t AS (
  SELECT weather_main AS wx,
         SUM(traffic_volume > 5500)  AS congested,
         SUM(traffic_volume <= 5500) AS not_congested
  FROM traffic_raw WHERE weather_main IN ('Clear','Clouds') GROUP BY 1)
SELECT wx, congested, not_congested,
       ROUND(1.0 * congested / not_congested, 4) AS odds_of_congestion
FROM t;
```

**Task 1.3: temperature around holidays** (day-average temperature, from `traffic_hourly`)

| Holiday | 2015 | 2016 | 2017 |
|---|---|---|---|
| Labor Day | 22.2 C | 21.9 C | 18.1 C |
| New Year's Day | no data | -6.1 C | -1.3 C (flagged 2 Jan) |

Holiday traffic was about 2,100-2,400 vehicles/hour against a monthly norm of 3,000-3,450, but it did not follow temperature. Holiday status is the relevant factor, not temperature.

---

### 2) Statistical and probability analysis

**Task 2.1: Traffic volume statistics**

| Statistic | Value |
|---|---|
| Mean | 3,259.8 vehicles/hour |
| Median | 3,380 |
| Standard deviation (sample) | 1,986.9 |
| Variance (sample) | 3,947,615 (population: 3,947,533) |
| Range | 7,280 (min 0, max 7,280) |

**Interpretation.** The average hour carries about 3,260 vehicles, but volume varies widely: the standard deviation is 61% of the mean. The median is above the mean, so the distribution is skewed towards low values. Many night-time hours are very quiet while daytime hours cluster at 4,500-6,000, making the data bimodal. A single average therefore hides the difference between night and rush hour, and planning should use hour-specific figures.

**Task 2.2: Correlation between temperature and traffic volume**

| Measure | Value |
|---|---|
| Pearson r (all 48,204 rows) | 0.130 |
| Pearson r (excluding ten 0 K sensor errors, n = 48,194) | 0.132 |
| Spearman rank correlation (cleaned) | 0.133 |
| r squared | about 1.7% |

* **Direction:** positive. Warmer hours tend to have slightly more traffic.
* **Strength:** weak. Temperature explains under 2% of the variation in traffic volume, and the Spearman result confirms this is not caused by outliers.
* **Why not causation:** correlation shows two variables move together, not that one causes the other. Temperature rises in summer and during the day, and traffic also depends on season, time of day, commuting and tourism. These hidden factors (confounders) could produce the pattern without temperature affecting driving.

**Task 3.1: Basic probability** (congestion = traffic volume > 5,500)

| Event | Count | Probability |
|---|---|---|
| P(Congestion) | 7,100 of 48,204 | 0.1473 (14.7%) |
| P(Clear weather) | 13,391 | 0.2778 (27.8%) |
| P(Congestion AND Clear) | 1,763 | 0.0366 (3.7%) |

**Task 3.2: Conditional probability, independence and odds ratio**

| Quantity | Result |
|---|---|
| P(Clear \| Congestion) = 1,763 / 7,100 | 0.2483 (24.8%) |
| P(High temperature > 292 K \| Congestion) | 0.2630 (26.3%) |
| P(High temperature) overall | 0.2438 (24.4%) |
| P(Congestion) x P(Clear) | 0.0409 |
| P(Congestion AND Clear) | 0.0366 |

* **Independence check:** P(A and B) = 0.0366 is not equal to P(A) x P(B) = 0.0409, so clear weather and congestion are **not independent**. A chi-square test agrees (chi-square = 35.9, p < 0.001). Clear weather is slightly under-represented among congested hours (24.8% vs 27.8% overall).
* **Odds ratio:** the odds of congestion are 1,763 / 11,628 = 0.152 in clear weather and 2,592 / 12,572 = 0.206 in cloudy weather. The odds ratio (clear vs cloudy) is 0.152 / 0.206 = **0.74**. Congestion is about 26% less likely (in odds terms) in clear than in cloudy weather; equivalently, cloudy hours have 1.36 times the odds.
* **High temperature:** only marginally more common in congested hours (26.3% vs 24.4%).

| Weather | Hours | % congested |
|---|---|---|
| Clouds | 15,164 | 17.1% |
| Fog | 912 | 16.7% |
| Drizzle | 1,821 | 15.4% |
| Rain | 5,672 | 15.2% |
| Mist | 5,950 | 14.4% |
| Thunderstorm | 1,034 | 13.6% |
| Clear | 13,391 | 13.2% |
| Haze | 1,360 | 12.7% |
| Snow | 2,876 | 9.5% |

**Conclusion.** Weather and congestion are statistically related, but the link is modest: congestion ranges from 9.5% of hours in snow to 17.1% in cloud, against 14.7% overall. Cloudy and wet conditions go with slightly more congestion, while snow goes with less, probably because fewer people travel. These are associations, not causes. Weather types are unevenly spread across seasons and times of day, and time of day is a far stronger driver: 92% of congested hours fall in the 06:00-09:00 and 15:00-18:00 rush periods. For the mobility team, timing matters more than weather when predicting congestion, and weather is best used as a secondary adjustment.

---

### 3) Power BI dashboard

<!-- REPLACE THIS LINE: upload a screenshot of YOUR finished Power BI dashboard to part1_data_analytics/figures/ and use its real file name below -->
![Power BI traffic dashboard](part1_data_analytics/figures/powerbi_dashboard.png)

**Data preparation (Task 4.1):** 48,204 rows and 9 columns; only `holiday` has nulls (48,143); `date_time` converted to a date/time type; added `Hour`, `Temp_C` (Kelvin minus 273.15) and `Traffic_Category` (Low < 4,500; Medium 4,500-5,500; High > 5,500).

**Findings (Task 4.2):**

* **Daily trend 2015-2017:** average daily volume was 3,233 (2015), 3,199 (2016) and 3,348 (2017).
* **Hourly pattern, 2017:** a morning peak at 07:00 (4,880) and a larger evening peak at 16:00 (5,798).
* **Weather:** highest average is Clouds (3,618); lowest is Squall (2,062, only 4 records); the difference is 1,557. Excluding Squall, the lowest is Fog (2,704) and the difference is 915.
* **Temperature vs traffic:** a weak positive relationship (r = 0.13); traffic reaches the full range at most temperatures. The ten readings at -273 C (0 K) are sensor errors.

**KPI cards and slicers (Task 4.3):** Total hours analysed 48,204; Average traffic volume 3,260; Average temperature 8.1 C. Slicers: hour range, weather condition, traffic category.

---

### 4) Data Analytics Insights Report

**1. Data and quality.** The file holds 48,204 hourly records and 9 columns. Only `holiday` has nulls (48,143), and these simply mean "not a holiday". 


Four data-quality issues affect the analysis:

1. **Repeated hours.** 7,629 rows repeat an hour that is already recorded, because the file writes a separate row for each weather description. Only 40,575 hours are distinct.
2. **Sensor errors.** Ten readings show a temperature of 0 K, and one rain reading is 9,831 mm. Both are impossible values.
3. **Uneven coverage.** 2013, 2016 and 2017 are complete, but 2012 has only 3 months, 2014 has 8 (Jan-Aug) and 2015 has 7 (Jun-Dec).
4. **Missing holiday.** 2015 has no New Year's Day record.

These issues shape every conclusion below, so yearly comparisons use hourly averages instead of raw totals.

**2. Annual trends (SQL).**

| Year | Months | Total volume | Change vs prior | Avg per hour | Change |
|---|---|---|---|---|---|
| 2012 | 3 | 8,208,767 | - | 3,208 | - |
| 2013 | 12 | 28,177,412 | +243.3% | 3,287 | +2.5% |
| 2014 | 8 | 15,731,289 | -44.2% | 3,251 | -1.1% |
| 2015 | 7 | 14,181,206 | -9.9% | 3,243 | -0.2% |
| 2016 | 12 | 29,494,821 | +108.0% | 3,169 | -2.3% |
| 2017 | 12 | 35,428,156 | +20.1% | 3,341 | +5.4% |

* **Observation 1:** raw totals swing between -44% and +243%, but this tracks how many months were recorded, not demand. The jump in 2016 reflects two partial years (2014, 2015) being followed by complete years.
* **Observation 2:** average hourly volume is stable (3,169-3,341). 2017 is the busiest year at 3,341 per hour (+5.4% on 2016), while 2016 is the lowest; a like-for-like July-August comparison shows the same dip in 2016 (3,025) and recovery in 2017 (3,409). Real growth is modest, about +5% in the latest year.

**3. Temperature around holidays.** Labor Day day-average temperature was 22.2 C (2015), 21.9 C (2016) and 18.1 C (2017), so 2017 was about 4 C cooler. New Year's Day was -6.1 C in 2016 and -1.3 C in 2017 (flagged on 2 January; 2015 has no data). Holiday traffic was far below the monthly norm (about 2,100-2,400 vehicles per hour against 3,000-3,450), but it did not follow temperature: Labor Day 2017 was cooler yet carried about the same traffic as 2015 (2,395 vs 2,430). Holiday status, not temperature, is the relevant factor.

**4. Statistics, correlation and probability.**

* **Traffic volume:** mean 3,260, median 3,380, standard deviation 1,987, variance 3.95 million, range 7,280. The median is above the mean and the spread is large (CV about 61%): the distribution is bimodal, with a night-time cluster of low volumes and a daytime cluster above 4,000.
* **Temperature vs traffic:** r = 0.13 (0.132 after removing the 0 K errors): weak and positive. Temperature explains under 2% of variance, and because it moves with season and time of day, the relationship is confounded and not causal.
* **Probability:** congestion (> 5,500) occurs in 14.7% of hours. P(Clear) = 27.8% and P(Congestion and Clear) = 3.66%, which is lower than P(C) x P(Clear) = 4.09%, so the two are not independent (chi-square = 35.9, p < 0.001). P(Clear | Congestion) = 24.8% and P(High temp | Congestion) = 26.3% (vs 24.4% overall). The odds ratio of congestion, clear vs cloudy, is 0.74, so clear hours are about 26% less likely to be congested than cloudy hours.

Weather and congestion are statistically related, but the effect is modest. Cloudy hours are the most congested and snow the least among well-sampled conditions (9.5% congested). This is an association; time of day is a much stronger driver.

**5. Dashboard findings (Power BI).**

* **Hourly pattern:** in 2017, volume climbs from 2,173 at 05:00 to 4,880 at 07:00, plateaus around 4,300-5,000 and peaks at 5,798 at 16:00. The evening peak is larger than the morning one.
* **Weather:** Clouds average 3,618 vehicles/hour (highest) and Squall 2,062 (lowest, only 4 records; Fog at 2,704 is the lowest well-sampled condition). The gap is 1,557 (915 excluding Squall).
* **Categories:** high-traffic hours (> 5,500) are 14.7% of hours; 64.8% are Low (< 4,500) and 20.5% Medium.

**6. Implications for the mobility team.**

* Concentrate signal timing, incident response and communications on 06:00-09:00 and especially 15:00-18:00, when 92% of all congested hours occur.
* Use travel-time shifting (leave before 06:00 or after 18:30, or travel midday) as the cheapest lever; weather alone is a weak predictor of congestion.
* Fix data quality before further modelling: de-duplicate by timestamp, replace the 0 K and 9,831 mm readings, and ensure continuous coverage. Compare years on per-hour averages, never raw totals.

## Part 2: Python, a reproducible traffic analytics pipeline

### Deliverables

| # | Required item  |
|---|---|
| 1 | Data pipeline | 
| 2 | Feature engineering | 
| 3 | Visualisations | 
| 4 | Mini-application (CLI) | 
| 5 | Sample log | 
| 6 | 1-2 page report | 
| 7 | README | 

### From the repository root:

```bash
pip install pandas numpy matplotlib pytest
python part2_python/main.py              # full workflow: clean -> features -> figures
python part2_python/main.py --debug      # also writes DEBUG messages
python -m pytest part2_python/tests -q   # unit tests
```

### Task 1: Data pipeline (`pipeline.py`)

| Step | What the code does | Result on this dataset |
|---|---|---|
| Load | `try/except` for missing file, permission, empty file and parse errors (no bare `except`); each is turned into one `PipelineError` | 48,204 rows, 9 columns |
| Validate schema | Checks all 9 expected columns **before any other processing** | passed |
| Standardise categoricals | Strips whitespace, fixes case, fills missing holiday with "No Holiday" | 1,730 weather descriptions differed only by case (e.g. "Sky is Clear" vs "sky is clear") |
| Parse date/time | Converts `date_time`, drops unparsable rows, sorts chronologically | 2012-10-02 to 2018-09-30 |
| Remove duplicates | Drops rows identical in every column | 17 removed |
| Outliers | Replaces impossible values with the **median of the same calendar month**, looping month by month | 10 temperatures of 0 K (4 in Jan, 6 in Feb), 1 rainfall of 9,831 mm (July) |
| One row per hour | The raw file repeats an hour once per weather description, so the most severe weather record is kept | 7,612 rows dropped, leaving 40,575 hours |
| Time gaps | Reported, not filled | 11,976 missing hours (largest gap 7,387 h) |

**Note: [Collapsed to one row per hour]** 
Repeated hours would double-count traffic and, in Part 3, could place the same hour in both the training and test sets. Use `--keep-multi-weather` to keep them.

### Task 2: Feature engineering (`feature_engineering.py`)

The cleaned 9 columns become **48 columns**:

* **Time:** hour, day of week, weekend flag, month, year, AM and PM rush-hour flags, and a holiday flag. The raw file marks a holiday on one row only, so the flag is applied to every hour of that date (53 holiday dates, 1,203 hours).
* **Cyclical encodings:** sine and cosine of hour, day of week and month, so 23:00 and 00:00 are treated as neighbours.
* **Weather:** one-hot encoding of `weather_main` (11 columns), plus indicators for rain, snow, precipitation, freezing, low visibility and severe weather, and an ordinal weather-severity score (0 to 3).
* **Scaled variables:** temperature z-score, cloud cover min-max, and log-rain min-max (rain is very right-skewed).
* **Target (data-driven congestion category):** the quartiles of `traffic_volume` split hours into **Low** (at or below 1,248.5), **Medium** (up to 3,427), **High** (up to 4,952) and **Severe** (above 4,952). This gives four near-equal classes of about 10,100 hours each. The fixed Part 1 rule (volume > 5,500) is kept as `is_congested_5500`.

### Task 3: Visualisations (`visualizations.py`)

Six figures are saved to `part2_python/figures/`. Part 2 uses the cleaned, one-row-per-hour data, so a few numbers differ slightly from Part 1, which used the raw rows.

![Weekday vs weekend by hour](part2_python/figures/01_hourly_weekday_vs_weekend.png)

1. **Hourly demand, weekday vs weekend.** Weekdays have two commuter peaks (6,061 at 07:00 and 6,241 at 16:00). Weekends have one lower midday hump (peak 4,408 at 13:00). Demand management should target weekday rush hours.

![Heatmap of day and hour](part2_python/figures/02_heatmap_day_hour.png)

2. **Heatmap, day of week by hour.** The busiest slot is Wednesday 16:00 (6,414 vehicles/hour). Weekday afternoons form the dark band, and Saturday and Sunday are lighter throughout.

![Traffic by weather](part2_python/figures/03_traffic_by_weather.png)

3. **Average traffic by weather.** Clouds average 3,617 vehicles, Mist 2,854 and Fog 2,656. Among well-sampled conditions the gap between Haze (highest) and Fog (lowest) is 972. Weather types occur at different times and seasons, so this reflects timing as much as weather.

![Temperature vs traffic](part2_python/figures/04_temperature_vs_traffic.png)

4. **Temperature vs traffic.** The correlation is weak (r = 0.14). Traffic spans almost the full range at every temperature because time of day dominates. The 0 K errors have been imputed, so no extreme temperature outliers remain.

![Distribution of traffic volume](part2_python/figures/05_traffic_distribution.png)

5. **Distribution of volume.** Bimodal: a night-time cluster below about 1,500 and a daytime cluster at 4,500-6,000. The quartile cut-offs shown define the congestion categories.

![Severe congestion over time](part2_python/figures/06_congestion_over_time.png)

6. **Severe-congestion share by month.** The monthly share ranges from 13% to 36%. No trend is claimed because the series is short and coverage varies; months with fewer than 300 hours are left out.

### Task 4: Command-line application (`mini_app/traffic_cli.py`)

Five commands, run from the repository root after `main.py` has created the processed data:

```bash
python part2_python/mini_app/traffic_cli.py at "2017-06-05 08:00"
python part2_python/mini_app/traffic_cli.py peak --top 3 --daytype weekday
python part2_python/mini_app/traffic_cli.py compare
python part2_python/mini_app/traffic_cli.py best-times --daytype weekday --weather Rain
python part2_python/mini_app/traffic_cli.py weather Snow
```

Example output:

```text
$ ... at "2017-06-05 08:00"
Monday 2017-06-05 08:00: 6,051 vehicles (Severe congestion)
Weather: Clear (sky is clear), 15.7 C, rain 0.0 mm, clouds 1%, holiday: No Holiday

$ ... peak --top 3 --daytype weekday
Top 3 high-traffic hours (weekday):
  16:00-16:59  avg 6,241 vehicles/hour
  07:00-07:59  avg 6,061 vehicles/hour
  17:00-17:59  avg 5,823 vehicles/hour

$ ... compare
Weekday: mean 3,557, median 4,159, max 7,280
Weekend: mean 2,624, median 2,770, max 6,645
Weekend traffic is 26.2% lower than weekday traffic on average.
```

Invalid input, such as `at "5 June"` or `weather Hail`, logs one `ERROR` line explaining what to type instead and exits with code 2, with no traceback. `print()` is used only to show these answers.

### Logging

* Every module uses `logger = logging.getLogger(__name__)`. No handlers are configured in library code.
* Handlers are configured **only in entry points** (`main.py`, each script's `main()`, and the CLI) through `logging_config.setup_logging`. They write to the console and to a log file.
* Format: `timestamp | LEVEL | module | message`.
* **DEBUG:** internal values such as per-month medians, quartile thresholds and scaler parameters (only with `--debug`).
* **INFO:** milestones such as file loaded with rows and columns, shapes before and after feature engineering, each figure saved, and each CLI command invoked.
* **WARNING:** every recoverable data change, with the affected row count and the reason.
* **ERROR:** the pipeline cannot continue. Logged with `exc_info=True`, then the program exits with code 1. See [`sample_logs/error_demo.log`](part2_python/sample_logs/error_demo.log).
* Each cleaning step logs its own message, with no generic "cleaning completed".

Excerpt from [`pipeline.log`](part2_python/pipeline.log) (paths shortened):

```text
2026-11-28 23:00:13,878 | INFO     | pipeline | Loaded raw file Metro_Interstate_Traffic_Volume.csv: 48204 rows, 9 columns
2026-11-28 23:00:13,882 | INFO     | pipeline | Schema validated: all 9 expected columns present
2026-11-28 23:00:13,944 | WARNING  | pipeline | Removed 17 exact duplicate row(s): identical in all columns
2026-11-28 23:00:13,965 | WARNING  | pipeline | Imputed 4 temp value(s) in month 01 with the monthly median 266.83 (temp outside 200.0-330.0 K, e.g. 0 K)
2026-11-28 23:00:13,971 | WARNING  | pipeline | Imputed 1 rain_1h value(s) in month 07 with the monthly median 0.00 (rain_1h above 9000 mm or negative)
2026-11-28 23:00:13,998 | WARNING  | pipeline | Dropped 7612 row(s) sharing a timestamp with a more severe weather record (one row per hour kept)
2026-11-28 23:00:14,236 | INFO     | feature_engineering | Shape AFTER feature engineering: 40575 rows x 48 columns
```

### Report summary

In brief:

**What was done.** A pipeline (`pipeline.py`) loads the raw CSV, checks the schema and cleans the data. It standardises text categories, removes 17 exact duplicate rows, and replaces eleven impossible sensor readings (ten 0 K temperatures and one 9,831 mm rain value) with the median of the same calendar month. It also reduces 48,204 rows to 40,575 by keeping one row per hour, because the raw file repeats an hour once per weather description. Gaps in the series (11,976 missing hours) are reported but not filled. Feature engineering then expands 9 columns into 48, including time features, sine and cosine encodings, weather indicators, scaled variables and a four-level congestion target based on volume quartiles.

**What was found.**
* **Time is the main driver.** Weekdays have two commuter peaks, at 07:00 (about 6,061 vehicles per hour) and 16:00 (about 6,241). Weekends have a single lower peak (about 4,408 at 13:00) and 26% less traffic overall.
* **Busiest slot:** Wednesday at 16:00 (about 6,414 vehicles per hour).
* **Weather and temperature matter little.** Temperature correlates only weakly with traffic (r = 0.14), and weather differences partly reflect when each weather type occurs.
* **Volume is bimodal:** a night-time cluster below about 1,500 and a daytime cluster of 4,500-6,000.

**How it is used.** A command-line app answers questions on traffic and weather at a given time, peak hours, weekday versus weekend and best travel times. Every stage writes a levelled log (DEBUG, INFO, WARNING, ERROR), so each data change can be traced.

**Limitations.** The data has long gaps (for example 2014-2015) and a single sensor location. Keeping the most severe weather per hour is an assumption. Scaling parameters were computed on the full dataset here, and are fitted on training data only in Part 3.

### Assumptions and limitations

* Choosing the most severe weather per hour is a documented assumption and may slightly overstate adverse-weather frequency.
* The series has long gaps (for example 2014-2015) and covers a single sensor location.
* Scaling parameters in Part 2 are computed on the whole dataset for illustration. In Part 3, scalers are fitted on training data only to avoid leakage.

## Part 3: Machine Learning, from prediction to responsible deployment

> **Important: the accident-risk label is a proxy.** No accident records were provided. The label `high_risk` is defined as *(High or Severe congestion) AND (severe weather OR low visibility)*. It measures "congested hour in adverse weather", **not real accidents**, and every result about it should be read that way (see the bias section).

### Deliverables

| # | Required item | 
|---|---|
| 1 | Supervised models (classification + regression) |
| 2 | K-means and association rules | 
| 3 | LSTM + SHAP |
| 4 | MLflow tracking and model versions | 
| 5 | Recommender |
| 6 | Deployment mock-up and monitoring | 
| 7 | Bias, fairness and governance | 
| 8 | Final report | 

### How to run

```bash
pip install -r requirements.txt
python part2_python/main.py                          # prerequisite: creates data/processed/traffic_features.csv
python part3_machine_learning/run_part3.py           # all of Part 3 (about 4 minutes); log in part3.log
mlflow ui --backend-store-uri sqlite:///part3_machine_learning/mlflow.db     # browse the experiments
python -m uvicorn app:app --app-dir part3_machine_learning/api --port 8000   # API docs at http://127.0.0.1:8000/docs
```

### Data and split

The Part 2 feature file (40,575 hourly rows) is split **chronologically**: training before 1 Sept 2017 (31,126 hours) and testing from 1 Sept 2017 (9,449 hours). A random split would let the model see neighbouring hours of the hours it is tested on and give flattering scores. Scalers are fitted on training data only, and `traffic_volume` is never used as an input feature. The proxy label is positive for 13.3% of training hours and 15.2% of test hours.

### Task 1: Supervised models

Two problems, three algorithms each, tuned with `GridSearchCV` and `TimeSeriesSplit` (time-ordered folds).

**Regression: predict hourly traffic volume**

| Model | Test MAE | Test R2 |
|---|---|---|
| Ridge (baseline) | 667.7 | 0.809 |
| **Random Forest** (max depth 10, min leaf 5) | **238.8** | **0.960** |
| Histogram Gradient Boosting | 251.9 | 0.958 |

**Classification: predict the proxy high-risk hour** (threshold 0.5)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression (baseline, balanced) | 0.964 | 0.814 | 0.990 | 0.893 | 0.995 |
| Random Forest | 0.984 | 0.915 | 0.985 | 0.949 | 0.998 |
| **Histogram Gradient Boosting** | 0.984 | 0.914 | 0.988 | 0.950 | 0.998 |

![Supervised results](part3_machine_learning/figures/supervised_results.png)

* **No overfitting in the regression:** Random Forest train MAE is 230 and test MAE 239. Ridge is limited by being linear (it cannot learn two rush-hour humps), not by overfitting.
* **Why the classifier scores are so high:** the label is built from congestion and weather, and the weather flags are also inputs. Every high-risk hour has risky weather *by definition*, so the model only has to learn the congestion half, which depends mostly on the time of day. Even the logistic baseline reaches AUC 0.995. Treat these scores as evidence the proxy is easy to reproduce, **not** that accidents are predictable.
* With 15% positives, accuracy alone would be misleading, so precision, recall, F1 and PR-AUC (0.986) are reported as well.

### Task 2: Unsupervised learning

**K-means** on hour (sine/cosine), weather severity, traffic volume and weekend flag, standardised. Silhouette scores were compared for k = 2 to 8; k = 5 (silhouette 0.355) was chosen among k = 3 to 6 for interpretability (k = 8 scored slightly higher, 0.383).

| Cluster | Hours | Mean volume | Description |
|---|---|---|---|
| 0 | 12,048 | 5,288 | **Weekday rush and daytime**; 64% of its hours are Severe congestion |
| 1 | 11,436 | 1,530 | Weekday night and evening, low volume |
| 2 | 5,686 | 3,914 | Weekend midday to evening |
| 3 | 6,067 | 3,918 | Weekday in **adverse weather** (mean severity 2.6) |
| 4 | 5,338 | 1,178 | Weekend night and early morning |

![K-means](part3_machine_learning/figures/kmeans_clusters.png)

**Association rules** (Apriori; time of day, day type, weather and temperature bands as items; consequent = congestion level; minimum support 1%, confidence 50%, lift 1.2):

| If | Then | Support | Confidence | Lift |
|---|---|---|---|---|
| Weekday AND mild (10-20 C) AND PM peak | Severe congestion | 1.6% | 99% | 4.0 |
| Weekday AND PM peak AND rain/drizzle | Severe congestion | 1.0% | 98% | 3.9 |
| Weekday AND cool (0-10 C) AND AM peak | Severe congestion | 1.9% | 97% | 3.9 |
| Weekend AND freezing AND night | Low congestion | 2.2% | 95% | 3.8 |

In plain terms: on weekday rush hours congestion is almost certain whatever the weather, while weekend nights are almost always quiet. Weather appears in the rules only as an extra condition, which matches Part 1.

### Task 3: LSTM and SHAP

**Task:** predict **next-hour** volume from the previous 24 hours (volume, weather, time) plus the known covariates of the next hour. Only gap-free 25-hour stretches are used (17,910 train, 1,989 validation, 8,972 test windows). Architecture: LSTM (48 units) + dense branch for next-hour covariates, MAE loss, early stopping, 30 epochs (39 s).

| Model (same test windows) | MAE | R2 |
|---|---|---|
| Persistence (volume one hour ago) | 588.8 | 0.830 |
| Same hour yesterday | 567.9 | 0.730 |
| Task 1 Random Forest (no lags) | 240.0 | 0.959 |
| **LSTM** | **181.8** | **0.980** |
| Random Forest + lag features | 155.6 | 0.985 |

The LSTM clearly beats the naive baselines and the model without lags, but a Random Forest with hand-built lag features is slightly better still. A deep model is not automatically the best choice here.

![LSTM results](part3_machine_learning/figures/lstm_results.png)

**Explainability.** SHAP does not work directly on an LSTM, so it is applied to the comparable Random Forest trained on the same problem (1,500 test hours explained).

![SHAP summary](part3_machine_learning/figures/shap_summary_next_hour.png)

* The strongest driver is the volume one hour ago (`lag_1h`), then the hour of day of the predicted hour, then the same hour yesterday. Weather barely appears.

### Task 4: MLflow experiment tracking

Every training run logs its **parameters, metrics (test and train), training time, tags and the fitted model**. Experiments: `traffic-volume-regression`, `high-risk-classification` and `traffic-volume-deep-learning`. Models are registered, so each algorithm becomes a **version**, and the best one gets the alias `champion`:

| Registered model | Version | Algorithm | Alias | Key metric |
|---|---|---|---|---|
| traffic_volume_regressor | v1 | Ridge (baseline) | - | MAE 667.7, R2 0.809 |
| traffic_volume_regressor | v2 | Random Forest | **champion** | MAE 238.8, R2 0.960 |
| traffic_volume_regressor | v3 | Hist. Gradient Boosting | - | MAE 251.9, R2 0.958 |
| high_risk_classifier | v1 | Logistic Regression | - | AUC 0.995, F1 0.893 |
| high_risk_classifier | v2 | Random Forest | - | AUC 0.998, F1 0.949 |
| high_risk_classifier | v3 | Hist. Gradient Boosting | **champion** | AUC 0.998, F1 0.950 |


### Task 5: Travel-timing recommender

There is one corridor, so the system recommends **when** to travel, not which route. Two engines: a transparent one based on historical hourly averages by day type and weather group (with a fallback when a weather group has too few hours), and a model-based one that predicts all 24 hours of a given date from forecast weather using the champion regressor. Both search a travel window (default 09:00-20:00) for the quietest hour and name the hours to avoid.

> *"For a weekday journey in rainy weather, consider travelling between 19:00 and 20:00, when historical traffic averages about 3,299 vehicles per hour (48% below the 16:00 peak of 6,345). A second good option is 10:00-11:00 (about 4,458 vehicles per hour). Avoid 07:00-08:00 and 15:00-18:00 if possible."*

### Task 6: Deployment mock-up and monitoring

**API (FastAPI).** Endpoints: `GET /health`, `GET /model-info`, `POST /predict/volume`, `POST /predict/risk`, `POST /recommend`. Inputs are validated (ranges, known weather names); bad input returns HTTP 422 with a clear message. In the demo run, for example:

| Request | Response |
|---|---|
| Tuesday 16:00, rain | predicted volume **6,291**, congested: true |
| Same hour, proxy risk | probability **0.999**, level HIGH |
| Sunday 03:00, clear | predicted volume **431**, congested: false |
| Weather "Hail" | HTTP 422: "Unknown weather_main 'Hail'..." |

**Monitoring.** Each month of the held-out period is treated as a batch of live data. Three checks produce a status of **PASS** or **ALERT - requires investigation**:

| Check | ALERT when |
|---|---|
| Performance | batch MAE is more than 1.5 times the validated baseline MAE (239) |
| Data drift | Population Stability Index (PSI) of temperature or weather severity exceeds a limit **calibrated on historical month-to-month variation** (1.39 and 1.04), compared with the *same calendar months* of the training years so normal seasons don't trigger alarms |
| Data quality | more than 0.1% of inputs are physically impossible (e.g. 0 K) |

Results: all **13 real months PASS** (the worst, December 2017, reached 1.44x the baseline, close to the limit, in winter). Three injected faults were all caught, and a control month passed:

| Scenario | Outcome |
|---|---|
| Normal month (control) | PASS |
| Covariate drift (+12 C, always cloudy) | ALERT: temperature PSI 3.14 (limit 1.39) |
| Concept drift (traffic +40%) | ALERT: MAE 5.6x baseline |
| Sensor fault (20% of temperatures = 0 K) | ALERT: 20% impossible values |

![Monitoring dashboard](part3_machine_learning/figures/monitoring_dashboard.png)

Cloud cover and rain drift are logged as **WATCH** (informational) rather than ALERT, because the dataset itself has reporting artefacts: for example, rain is recorded as exactly zero for the whole of 2017, and cloud-cover values change in granularity across years. This should be raised with the data owner. Alerts are written as `WARNING` log lines. **Suggested policy:** retrain when an ALERT persists for two consecutive monthly batches.

### Task 7: Bias, fairness and governance

**Where the volume model is less accurate** (relative error = MAE as a percentage of the group's mean volume):

| Group | Hours | MAE | Relative error | Bias |
|---|---|---|---|---|
| Snow | 804 | 473 | **15.7%** | over-predicts by 194 |
| Weekend | 2,724 | 280 | 10.4% | under-predicts by 73 |
| Night 00-05 | 2,351 | 84 | 10.0% | |
| Winter | 2,154 | 306 | 9.7% | |
| *All other groups* | | | 5.1-9.3% | |

![Fairness breakdown](part3_machine_learning/figures/fairness_breakdown.png)

**Main risks**

* **Circular proxy label.** Every high-risk hour has risky weather by definition, and the label can never be positive in clear or cloudy weather. A model trained on it is structurally blind to accidents on clear days, where many real crashes happen. In the classifier, the false-positive rate is 17% in snow, 10% in storms and 6% in rain, so adverse-weather hours are flagged more often than their true congestion justifies.
* **Coverage and measurement.** One sensor, one direction of one highway, 2012-2018, long gaps (2014-2015), and very few hours for rare weather (Squall has only 4). Results may not transfer to other roads or today's traffic.
* **Temporal shift.** The proxy rate rises from 13.3% (train) to 15.2% (test); the test period is also the most recent, so performance should be re-checked as conditions change.
* **Who is affected.** Aggregate traffic data does not identify individuals, so personal-privacy risk is low, but timing advice could shift congestion onto residential streets or disadvantage people who cannot change their travel times (shift workers).

**Governance recommendations:** document the proxy label and never present it as accident prediction; collect real incident data before any safety use; keep a human in the loop for operational decisions (signal timing, closures); monitor error by weather and time band, not only the overall average; use the MLflow registry for approvals and rollbacks; and re-validate at least every six months or when a monitoring ALERT persists.

**Sustainability.** Training everything in Part 3 took about 121 seconds on a CPU, an estimated 0.002 kWh (about 1 g of CO2e, assuming 65 W and 0.4 kg CO2e/kWh). Compute cost is negligible here, but should be tracked if models grow.

### Final report summary

* **Models:** A Random Forest predicts hourly traffic best (error of about 239 vehicles per hour, R² 0.96). An LSTM predicts the next hour with an error of about 182, beating simple baselines, though a Random Forest with lag features did slightly better (about 156).
* **Patterns:** K-means found five traffic patterns. Association rules show weekday PM-peak hours are severely congested 99% of the time. SHAP shows that recent traffic and the hour of the day drive predictions, not weather.
* **Deployment:** An API serves predictions and travel-time advice. Monitoring passed all 13 real months and caught all three faults I injected.
* **Risks:** The accident label is a proxy, so the classifier's near-perfect scores mostly reflect how the label was built. The volume model is least accurate in snow (15.7% error).

### Limitations

* The accident label is a proxy and the classifier mostly rediscovers its own definition.
* The "production" data for monitoring is the held-out test period, not live traffic.
* The LSTM was trained for only 30 epochs with default settings; more tuning could change the ranking with the Random Forest.
* The MLflow store and model files are regenerated by `run_part3.py` and are not committed (their file paths are machine-specific).

