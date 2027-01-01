# 🚕 Ride Demand Forecasting: Data Prep Engine

Data preprocessing and feature engineering on ride-hailing records, to prepare them for **ride demand forecasting** and **surge pricing prediction**.

![Python](https://img.shields.io/badge/Python-3.x-blue) ![pandas](https://img.shields.io/badge/pandas-data-150458) ![NumPy](https://img.shields.io/badge/NumPy-arrays-013243) ![scikit-learn](https://img.shields.io/badge/scikit--learn-preprocessing-F7931E) ![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626)

## 🎯 Goal
Combine CSV, JSON and SQL data, clean it, engineer features and save a model-ready dataset.

## 🔁 Pipeline
```mermaid
flowchart LR
    A[CSV + JSON + SQL] --> B[Clean] --> C[Outliers] --> D[Transform] --> E[Scale] --> F[Features] --> G[Final CSV]
```

<!-- 🎥 Video: after uploading, replace VIDEO_ID twice and remove these comment marks
## 🎥 Video Explanation
[![Watch the video](https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg)](https://youtu.be/VIDEO_ID)
-->

## 📁 Project Structure
```
├── data/
│   ├── city_zones.sql
│   ├── riders.csv
│   └── trips.json
├── images/
│   ├── correlation.png
│   ├── demand_by_day.png
│   ├── demand_by_hour.png
│   ├── demand_by_month.png
│   ├── missing_values.png
│   ├── outliers_before_after.png
│   ├── surge_vs_nosurge.png
│   └── transformations.png
├── Profiling_Report.html
├── README.md
├── Ride_Demand_Forecasting.ipynb
├── final_prepared_rides_dataset.csv
└── summary_report.pdf
```

## 🗂️ Dataset
| File | Rows | Columns include |
|---|---|---|
| riders.csv | 310 (300 unique) | age, gender, city, signup_date, total_rides, cancelled_rides, avg_rating |
| trips.json | 2,050 (2,000 unique) | zone, distance_km, duration_min, fare_amount, payment_mode, ride_date, surge_flag |
| city_zones.sql | 10 | population_density, traffic_index, avg_speed_kmph, zone_type |

Missing values and duplicates were added on purpose to demonstrate cleaning.

## 🧩 Part A: Data Cleaning
![Missing values](images/missing_values.png)

| Columns | Fix |
|---|---|
| distance_km, duration_min, fare_amount | KNN Imputer (5 neighbours) |
| age, avg_rating | Mean |
| gender, city, zone, payment_mode | Most frequent |

**Takeaway:** 459 missing values filled; 50 duplicate trips and 10 duplicate riders removed.

## 🚨 Part B: Outliers
| Column | Method | Max before | Max after | Outliers before | After |
|---|---|---|---|---|---|
| fare_amount | Z-score | 472.29 | 390.24 | 17 | 0 |
| distance_km | Z-score | 25.86 | 21.57 | 3 | 0 |
| duration_min | IQR | 201.07 | 159.94 | 17 | 0 |

![Outliers](images/outliers_before_after.png)

**Takeaway:** Winsorization caps extreme values and keeps all rows. "After" is measured against the original limits.

## 🔄 Part C: Transformation and Scaling
| Step | Applied |
|---|---|
| Date parts | hour, day_of_week, month |
| Encoding | Label (gender), one-hot (payment mode, zone), ordinal (traffic level) |
| Binning | Ride frequency: Low, Med, High |
| Transforms | Log (fare, distance), square root (duration) |
| Scaling | StandardScaler, MinMaxScaler |

![Transformations](images/transformations.png)

**Takeaway:** Skew was already mild, and the log transform made fare and distance left-skewed.

## ⚙️ Part D: Feature Engineering
| Feature | Logic |
|---|---|
| avg_ride_distance | Rider's average trip distance |
| avg_ride_fare | Rider's average trip fare |
| is_peak_hour | 1 for hours 7-9 and 18-21 |
| days_since_signup | Today minus signup_date |
| ride_cancellation_rate | cancelled_rides / total_rides |
| surge_flag | Fare per km above 20.46 (75th percentile) |

## 📈 Part E: Demand and Surge

### 🗓️ Ride Demand
| Demand by Day | Monthly Demand |
|---|---|
| ![Demand by day](images/demand_by_day.png) | ![Monthly demand](images/demand_by_month.png) |

- **Friday** is the busiest day and **Sunday** the quietest, though the gap is small.
- Monthly demand moves between about **80 and 120 rides**, with no clear upward or downward trend. August 2024 is a partial month.

<details>
<summary>⏰ Demand by hour (trip time not available)</summary>

`ride_date` has no time, so every ride falls in hour 0.

![Demand by hour](images/demand_by_hour.png)

</details>

### ⚡ Surge vs No-Surge
![Surge vs No-Surge](images/surge_vs_nosurge.png)

| Trips | Count | Avg fare | Avg distance (km) | Avg duration (min) |
|---|---|---|---|---|
| No surge | 1,500 | 118.57 | 8.32 | 61.86 |
| **Surge** | 500 | **181.20** | 8.02 | 61.04 |

Surge is defined as the top 25% of trips by fare per km (above 20.46).

### 🔗 Correlation
![Correlation heatmap](images/correlation.png)

| Feature pair | Correlation |
|---|---|
| distance and duration | 0.93 |
| distance and fare | 0.85 |
| duration and fare | 0.79 |
| surge flag and fare | 0.32 |

> 💡 **Takeaway:** Surge trips cost about **53% more** on average for a similar distance and duration. This is expected, since surge is defined by fare per km. Distance is the feature most strongly linked to fare.

## ⚠️ Limitations
- `ride_date` has no time, so `hour` and `is_peak_hour` are always 0.
- The supplied `surge_flag` matches the new one for only about 49% of trips.
- For modeling, fit imputers and scalers on training data only.

## 📝 Summary
| Metric | Before | After |
|---|---|---|
| Rows (trips) | 2,050 | 2,000 |
| Missing values | 459 | 0 |
| Outliers | 37 | 0 |
| Engineered features | 0 | 13 |

The final dataset has 2,000 rows and 64 columns.

## 🛠️ Tools Used
Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · ydata-profiling · SQLite · Jupyter

## Author
**Pratik Patil** · GitHub: [@Pratik-Patil-AI](https://github.com/Pratik-Patil-AI)
