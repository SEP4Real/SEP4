# StudyHelper Dataset Overview & Data Distribution

This document provides a summary of the merged environmental datasets and the target rating distributions used to train the machine learning models.

---

## 1. Raw Data Sources

| ID | Dataset Focus | Source Link / Relative Path |
| :--- | :--- | :--- |
| **DATA 1** | Room Occupancy | [Kaggle roomoccupancy](https://www.kaggle.com/datasets/tombutton/roomoccupancy) (`data/raw/data_1/room_conditions.csv`) |
| **DATA 6** | Smart Building System | [Kaggle smart-building-system](https://www.kaggle.com/datasets/ranakrc/smart-building-system) (`data/raw/data_6/KETI/`) |
| **DATA 7** | HomeCoach | [Zenodo 20098783](https://zenodo.org/records/20098783) (`data/raw/DATA_7/`) |
| **DATA 8** | Smart Campus Comfort | [Zenodo 18016442](https://zenodo.org/records/18016442) (`data/raw/data_8/smart-campus-comfort-data/`) |

---

## 2. Column Availability by Source Dataset (%)

The table below describes feature coverage (non-null percentages) across the various raw data sources before data imputation was applied:

| Source Dataset Name | Humidity | Light | Temperature | Noise | CO2 | focus_score (labels) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Data 7: homecoach_combined** | 100.00% | 0.00% | 100.00% | 100.00% | 100.00% | 0.00% |
| **Data 6: keti_1min_resampled** | 90.69% | 90.69% | 90.69% | 0.00% | 86.99% | 0.00% |
| **Data 1: room_conditions** | 100.00% | 100.00% | 100.00% | 0.00% | 100.00% | 0.00% |
| **Data 8: smart_campus_room_measurements** | 99.99% | 0.00% | 99.98% | 99.96% | 99.99% | 0.74% |

---

## 3. Training Target Distributions (Ground-Truth Ratings)

Study environment comfort is evaluated using rating targets ranging from 1 (Very Bad / Poor Focus suitability) to 5 (Excellent / Optimal study suitability).

### A. Session Training Dataset (Total: 11,352 sessions)
The session targets represent the study comfort feedback (imputed and aggregated into 30-minute session windows).

| Comfort Rating | Count of Sessions | Percentage |
| :---: | :--- | :--- |
| **1.0 (Very Bad)** | 209 | 1.8% |
| **2.0 (Bad)** | 1,690 | 14.9% |
| **3.0 (Neutral)** | 6,573 | 57.9% |
| **4.0 (Good)** | 1,659 | 14.6% |
| **5.0 (Excellent)** | 1,221 | 10.8% |

![Session Ratings Distribution](session_ratings_distribution.png)

### B. Instant Training Dataset (Total: 1,812 observations)
The instant model dataset is formed by linking instant comfort perceptions from DATA 8 with closest physical measurements within a strict 4-minute time window.

| Comfort Rating | Count of Observations | Percentage |
| :---: | :--- | :--- |
| **1 (Very Bad)** | 27 | 1.5% |
| **2 (Bad)** | 179 | 9.9% |
| **3 (Neutral)** | 881 | 48.6% |
| **4 (Good)** | 501 | 27.6% |
| **5 (Excellent)** | 224 | 12.4% |

![Instant Ratings Distribution](instant_ratings_distribution.png)
