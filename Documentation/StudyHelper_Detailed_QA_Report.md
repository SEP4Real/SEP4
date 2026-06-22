---
title: "Technical Q&A and Supervisor Defense Guide"
subtitle: "StudyHelper Project Review and Defensibility Analysis"
date: "June 22, 2026"
author:
- Alexandru Savin
- Cristina Aurelia Matei 
- Damian Michal Choina
- Eduard Fekete
- Jakub Maciej Baczek
- Karina Rubahova
- Mara-Ioana Statie
- Marta Zrno
- Piotr Junosz
- Tymoteusz Krzysztof Zydkiewicz
course: "SEP4"
semester: "4th Semester"
institution: "VIA University College"
---

# Introduction

This document serves as a comprehensive technical guide and supervisor defense preparation manual for the **StudyHelper** platform. It compiles detailed answers to project questions, explains complex implementation details across the IoT, Machine Learning, Backend, and DevOps sub-systems, and addresses critical architectural and methodology questions that are likely to be raised during the project defense.

---

# Section 1: Machine Learning Methodology, Splitting, and Validation

### Q1.1: Explain the validation/test/train splits and holdouts. On what did we measure accuracy and other metrics?
The project implements two distinct machine learning models (pipelines) with separate split and evaluation schemes:

1. **Instant-Measurement Models:**
   * **Dataset Split:** 80% Training/Development set, 20% Locked Hold-out Test set.
   * **Cross-Validation:** 5-fold cross-validation performed on the 80% Training/Development partition.
   * **Validation Strategy:** Implemented `GroupShuffleSplit` grouping by room IDs to prevent data leakage and ensure the model generalizes to new physical spaces.
   * **Metrics Measured:** 
     * **Mean Absolute Error (MAE):** Measured on the validation and hold-out test sets for regression models (Linear Regression, Random Forest Regressor, Two-Stage Hybrid Regressor).
     * **Accuracy:** Measured on the validation and hold-out test sets for classifiers (Random Forest Classifier, Gradient Boosting Classifier, MLP, Two-Stage Hybrid Classifier).

2. **Session-Based Models:**
   * **Dataset Split:** 80% Training/Development set, 20% Locked Hold-out Test set.
   * **Cross-Validation / Splitting:** Managed via `PredefinedSplit` on the 80% development set, reserving 20% statically for validation (representing 16% of the total dataset) and 80% for training (representing 64% of the total dataset). This results in a final **64% Train / 16% Validation / 20% Test** split.
   * **Metrics Measured:**
     * **Accuracy:** Measured on the training, validation, and hold-out test sets.
     * **Macro F1-score:** Measured on the hold-out test set to evaluate minority comfort classes (ratings 1 and 5) without majority class bias.

### Q1.2: Show a diagram of how data flows from the beginning through holdouts and splits.
Below is the flowchart representing how raw IEQ telemetry is partitioned, evaluated, and used for final inference:

![StudyHelper Diagram 1](StudyHelper_QA_Diagram_1.svg)

### Q1.3: What is GroupShuffleSplit vs. PredefinedSplit?
* **`GroupShuffleSplit` (Group Shuffle Split):**
  This cross-validation generator provides randomized train/test partitions that ensure the same group is never shared between the training and validation sets. In this project, rooms are treated as groups. Because multiple sensor readings from the same room are highly correlated, standard random splitting would result in **spatial data leakage** (the model memorizing specific room characteristics rather than learning general environmental comfort). GroupShuffleSplit tests the model's ability to generalize to completely unseen rooms.
* **`PredefinedSplit` (Predefined Split):**
  This splitter is used when a static, fixed validation fold has already been defined. Instead of generating random folds in each hyperparameter tuning iteration, `PredefinedSplit` reads a pre-allocated array of indices (e.g. training = -1, validation = 0). This maintains a strict, unvarying validation set boundary during `RandomizedSearchCV`, reducing computation time and matching the fixed 64/16 split of the development partition.

### Q1.4: "3.6.3 we are not preventing any leakage with hold-out, we are doing it differently" — What does this mean?
A hold-out test set only protects against overfitting during final model evaluation. It does **not** prevent data leakage *within* the training/validation splits. 
If we simply split the training partition randomly:
1. **Temporal Leakage:** Consecutive 30-second telemetry readings in the same session would be split between train and validation, allowing the model to look "forward" in time.
2. **Spatial Leakage:** Point-in-time readings from the same room would be present in both splits, causing the model to memorize the room's baseline parameters.

We do not rely on standard hold-out splitting to prevent this leakage. Instead, we:
* Group splits by room using `GroupShuffleSplit` for the instant model.
* Map sequences strictly within distinct, non-overlapping session windows (`transform_real_data`) for the session model.
* Fit imputation parameters (MICE) and scaling estimators (StandardScaler) **only** on the training fold, then apply them to the validation/test folds as static transformations.

### Q1.5: How do we test MICE imputation and K-means clustering output without data leakage?
To impute and cluster without data leakage, all parameters must be learned strictly from the training partition:
1. **K-means Fitting:** The K-means model is fit *only* on the training set's complete features (e.g., Temp, CO2, Humidity) to establish cluster centroids. The validation and test sets are subsequently assigned to these clusters using the trained centroids without updating them.
2. **MICE Estimator Fitting:** The ExtraTrees regression models inside the MICE pipeline are trained *only* on the training set. Missing values in the validation and test sets are imputed using these pre-trained estimators.
3. **Testing:** This is verified in `tests/test_build_unified_environment_dataset.py` by mocking the pipeline and asserting that:
   * Test imputation is deterministic and relies strictly on training parameters.
   * No target labels or test-set distributions are exposed to the scaling or imputation logic prior to inference.

---

# Section 2: Machine Learning: Feature Discrepancies & Implementations

### Q2.1: We mention 16 features in some places and 20 features in others. What is the actual count?
The **serialized MLP model expects exactly 20 features** in its feature contract.
The discrepancy arises from the exclusion of physical Noise sensing:
1. **Real Physical Sensor Features (16):** The IoT device measures 4 active environmental dimensions (Temperature, Humidity, CO2, Light). In session windowing, we extract 4 statistics (Current, Mean, Min, Max) for each, totaling 16 features ($4 \text{ sensors} \times 4 \text{ statistics}$).
2. **Imputed Noise Features (4):** The model contract requires 4 statistics for Noise (latest, mean, min, max). Since the hardware prototype lacks a noise sensor, the Core API injects a default baseline value of `29.0` (scaled to `5.39` representing $\sqrt{29.0}$).
* **Summary:** The API payload and model contract use **20 features**, but only **16** are derived from physical, real-time edge telemetry.

### Q2.2: "If no noise, why would you keep it and try to do something with it?"
Keeping the noise features in the model, despite the lack of a physical noise sensor on the prototype, serves three purposes:
1. **Model Accuracy:** The model was trained on external datasets where ambient noise was a key predictor of study quality. Omitting noise would reduce offline validation accuracy.
2. **Forward Compatibility:** If a physical noise sensor is added to the IoT board in a subsequent iteration, the database, API payloads, and serialized model files do **not** need to be modified. The pipeline is already configured to accept and process noise telemetry.
3. **Sensible Fallback:** Substituting an empty-room default of 29.0 dB reflects typical baseline acoustic conditions in educational buildings, maintaining standard model behavior during live inference.

### Q2.3: Why choose a 1 to 5 rating scale?
* **User Familiarity:** A 1–5 scale (like star ratings or a Likert scale) is highly intuitive and matches standard user feedback patterns.
* **Granular Feedback:** It provides enough resolution to capture subtle comfort differences (e.g., "slightly cold" vs. "freezing") which helps in capturing non-linear behavior.
* **Alert Thresholding:** While the model learns on the 1–5 scale, the system applies a binary threshold for alerting: ratings 1–3 are unsuitable (triggering the buzzer), while 4–5 are comfortable.

### Q2.4: How does `transform_real_data` work?
The script `ml_pipeline/transform_real_data.py` aggregates chronological database telemetry into structured session window records:
1. **Ingestion & Sorting:** Loads raw telemetry CSV files and sorts the records chronologically by `session_id` and `sent_at` timestamp.
2. **Grouping:** Iterates through the data grouped by `session_id`.
3. **Noise Calculation:** If raw noise data exists, it computes the square root of the dB values (transforming to $\sqrt{\text{noise}}$) and clips values below 0. If absent, it fills with the default $\sqrt{29.0} \approx 5.39$.
4. **Statistical Aggregation:** For each session group, it extracts:
   * **Latest Value:** The final reading recorded in the session (e.g., `currentTemperature`).
   * **Aggregate Statistics:** The minimum, maximum, and mean values of the session (e.g., `minTemp`, `maxTemp`, `meanTemp`).
5. **Output Schema:** Saves these aggregates into `focus_dataset_realdata.csv` with a placeholder `rating` set to `None`, ready to be merged with subjective user rating tables.

### Q2.5: Are we really using RandomSearch? Why use Grid Search for some models and Randomized Search for others?
Yes, both search methods are used:
* **Grid Search (`GridSearchCV`):** Used for models with a small parameter space, such as Linear Regression or Gradient Boosting (tuning only a few depth/estimator configurations). Since the parameter combinations are limited, an exhaustive grid search is fast and guarantees finding the optimal grid point.
* **Randomized Search (`RandomizedSearchCV`):** Used for complex models with high-dimensional spaces like Random Forests and Multi-Layer Perceptrons (MLPs). An MLP has hundreds of hidden layer, regularization (alpha), and learning rate combinations. Grid search would be computationally prohibitive. Randomized Search samples a fixed number of parameter configurations from specified distributions, finding a near-optimal solution with a fraction of the compute time.

### Q2.6: Why try regression in one model and not the other? (Instant vs. Session)
* **Instant Models (Regression Attempted):** Instant point-in-time checks have high variance. We attempted regression (predicting continuous values like 3.4 stars) to see if we could capture a linear comfort gradient. However, prediction bounds compressed heavily, and the model collapsed to predicting the dataset mode (3.0), showing that point-in-time regression is ineffective.
* **Session Models (Classification Only):** The session model was treated strictly as a classification task. Session aggregate features represent a stable environmental state. The target labels are discrete categorical ratings (1 to 5) representing a user's final post-session comfort feedback. Classification models (MLP, Random Forest) are better suited to mapping these stable multi-variable vectors to discrete target classes.

### Q2.7: What do we mean by "baseline linear classifier"? Explain assumptions about linearity.
* **Baseline Linear Classifier:** Typically refers to a simple model like Logistic Regression. It serves as a benchmark model.
* **Linearity Assumptions:** Linear models assume that comfort increases or decreases proportionally with environmental metrics (e.g., higher temperature always means a lower comfort rating).
* **Why it fails:** Environmental comfort is highly non-linear. A temperature of 22°C is comfortable, but both 10°C (too cold) and 35°C (too hot) are uncomfortable. This is a parabolic relationship, not a linear one. Features also interact (high humidity makes high temperatures feel hotter). Non-linear models like MLPs and Random Forests capture these curved boundaries and interactions, whereas linear baselines fail.

### Q2.8: Why was the hybrid approach not tried with the session-based model?
The hybrid (two-stage) model was designed for the instant pipeline because point-in-time models had very poor validation accuracy (37%-46%). The two-stage model attempted to predict intermediate perception labels (like "cold" or "hot") to guide final suitability prediction.
For session-based models, standard classifiers (MLP and Random Forest) already achieved strong validation accuracy (68%-69%) using temporal window aggregates, making the complexity of a two-stage hybrid pipeline unnecessary.

### Q2.9: How was GBC chosen for the instant pipeline?
Gradient Boosting (GBC) was evaluated as a candidate for the instant pipeline because it sequentially fits decision trees to correct errors. However, the final deployed instant model is actually the **Random Forest Classifier** (`instantrfcmodel.pkl`). GBC showed slightly narrower boundaries for intermediate classes during testing but was not selected for production.

### Q2.10: Why is `(8,)` and `(16,)` hidden layer size mentioned on page 43, but the best model uses `(128, 64)`?
These are two different models:
1. **Instant MLP Model:** Uses a compact 5-feature snapshot vector. A large neural network would immediately overfit. Hence, a small architecture with `(8,)` and `(16,)` hidden layers was selected.
2. **Session MLP Model:** Uses a 20-feature aggregate vector with high variance. This model requires a larger network architecture `(128, 64)` to learn the relationships across session statistics.

### Q2.11: Why was logspace not used for alpha in hyperparameter tuning?
The team used a small manual list `[0.0001, 0.01]` for alpha tuning due to resource constraints. Using `np.logspace` (e.g. from $10^{-5}$ to $10^{-1}$) is the standard practice because regularization effects scale exponentially. The lack of logspace is an experimental limitation.

### Q2.12: How does the Macro F1-score work?
* **Standard F1-score:** The harmonic mean of precision and recall.
* **Macro F1-score:** Calculates the F1-score for each rating class (1 to 5) independently and then computes the unweighted arithmetic mean of those scores:
  $$\text{Macro F1} = \frac{\text{F1}_{\text{Class 1}} + \text{F1}_{\text{Class 2}} + \dots + \text{F1}_{\text{Class 5}}}{5}$$
* **Why it matters:** Accuracy is misleading on imbalanced datasets. If 58% of our data is rating 3, a model that predicts 3 all the time gets 58% accuracy but a Macro F1 near 0.11 because classes 1, 2, 4, and 5 have 0 precision and recall. Macro F1 forces the model to perform well on all classes (including minority comfort extremes) to get a high score.

### Q2.13: Should the loss/score diagram on page 44 show more validation metrics?
Yes. The current diagram shows training loss over epochs. To be useful for diagnostics, it should also plot the **validation loss curve**. If training loss decreases while validation loss increases, it indicates overfitting. Plotting only training loss fails to visualize this gap.

### Q2.14: Show the actual distribution of ratings in the dataset.
The training dataset (`linearized_session_windows.csv`) contains **11,352 rows** with the following comfort rating distribution:

| Rating Value | Description | Sample Count | Percentage |
| :--- | :--- | :--- | :--- |
| **1.0** | Extremely Poor | 209 | 1.84% |
| **2.0** | Poor | 1,690 | 14.89% |
| **3.0** | Neutral (Mode) | 6,573 | **57.90%** |
| **4.0** | Good | 1,659 | 14.61% |
| **5.0** | Excellent | 1,221 | 10.76% |

This distribution highlights the heavy class imbalance centered at rating 3, explaining why models collapse to the majority class without regularization.

---

# Section 3: IoT & Edge Sensing

### Q3.1: What is meant by "edge sensing"?
Edge sensing refers to performing data collection, filtering, and initial processing directly on the hardware device (the "edge") rather than sending raw streams to the cloud. In StudyHelper:
1. **Acquisition & Validation:** The ATmega2560 reads physical sensors and validates CO2 data frames using checksums via UART to filter out corrupted readings.
2. **Data Formatting:** The micro-controller inverts light readings (so higher ADC means brighter) and packages all parameters into a unified JSON request.
3. **Edge Actuation:** The device receives the suitability rating back in the HTTP response and sounds the physical buzzer if the rating is poor (1–3).

### Q3.2: When does the buzzer buzz? What is the threshold and how does it work?
The buzzer sounds when the environmental suitability of the study space is poor.
* **Mechanism:** Telemetry is sent to the Core API via `POST /data`. The Core API queries the MAL API, receives the prediction, persists it, and returns the integer rating (1–5) to the IoT device.
* **Threshold:** The firmware checks if the returned rating is **below 4** (`rating < 4`).
* **Behavior:** 
  * If the rating is 1, 2, or 3, the firmware triggers the `buzzer_beep()` driver **120 times** in a loop (using `wdt_reset()` to avoid watchdog reboots during the beep sequence).
  * If the rating is 4 or 5 *during a running session*, the space is comfortable and the buzzer remains silent.
  * If a one-time instant measurement (`POST /instant-measurement`) returns a rating $\ge 4$, the buzzer sounds **40 times** as a brief audio confirmation of a good environment.

---

# Section 4: Database Design & Domain Models

### Q4.1: Provide an ER diagram of the database tables.
The PostgreSQL schema uses the following relational structure:

![StudyHelper Diagram 2](StudyHelper_QA_Diagram_2.svg)

### Q4.2: Presenting the "Room vs. Session" Inconsistency:
* **The Inconsistency:** The ML split strategy groups data by rooms using `GroupShuffleSplit` (referencing external datasets like KETI). However, our database schema and domain models have no concept of a `Room` entity. A `Session` is tied directly to a `Device` and `DataPoint`s, but not a physical space identifier.
* **How to present this:** 
  > [!NOTE]
  > In the current domain model, the physical location (Room) is not represented as an explicit entity. Instead, the room is implicitly associated with the `Device` (which is placed in a specific room) or the `Session` metadata.
  >
  To resolve this inconsistency, future database revisions should introduce a `Room` entity. A `Room` would have a one-to-many relationship with `Device` or `Session` (e.g. `Room "1" -- Device "0..*"`). This would align the database schema with the ML group-splitting strategy, permitting room-level environmental recommendations in the frontend.

### Q4.3: Are multiple ratings per session supported?
Yes, **multiple ratings per session are supported in the database and API contracts**. 
* **Database Verification:** The `ratings` table has a primary key `id` and a foreign key `session_id` referencing the `sessions` table. There is no unique constraint on `session_id`, meaning multiple ratings can be submitted for a single session.
* **The Gap:** The `RateStudySessionSuitability` use case describes the rating flow as occurring primarily post-session (a single rating when the session ends). The frontend UI also defaults to showing a rating modal *only* when the "Stop Session" button is clicked. 
* **Correction:** Refind the use case to "Submit Session comfort Feedback" (which can be repeated mid-session) and update the frontend dashboard to support sending real-time feedback scores as comfort levels fluctuate.

---

## 5. FastAPI, Pydantic, & API Layer

### Q5.1: What is Pydantic? How and where is it used in the code?
**Pydantic** is a data validation and settings management library for Python. It parses and validates incoming JSON payloads using Python type annotations.
In the MAL codebase, it is used in `MAL/backend/app/main.py` at the API boundaries:
1. **Input Schema Validation:** `PredictionRequest` defines the 20 required features for session predictions. Pydantic ensures types are floats, handles aliases, and flags missing fields.
2. **Range & Integrity Verification:** Pydantic `model_validators` execute checks (e.g. ensuring `maxTemp >= minTemp` and that `currentTemperature` lies within the `minTemp` and `maxTemp` bounds).
3. **Response Serialization:** `PredictionResponse` ensures the outgoing API response strictly contains an integer rating between 1 and 5 (`Field(ge=1, le=5)`).

### Q5.2: Where in the code does it fail if the model artifact is missing or corrupted?
There are two failure gates:
1. **Model Load Gate (`ml_pipeline/model.py` lines 132-138):**
   When `load_model()` is executed, it checks if `MODEL_PATH` exists. If not, it throws a `FileNotFoundError`:
   ```python
   if not MODEL_PATH.exists():
       raise FileNotFoundError(
           f"Model artifact not found at {MODEL_PATH}. "
           "Run `python scripts/train_model.py` from the MAL directory first."
       )
   ```
2. **API Status Gate (`backend/app/main.py` lines 248-258):**
   The `/model-info` endpoint verifies the file status. If the model path is missing, it returns `{"status": "not_found"}`:
   ```python
   @app.get("/model-info")
   def get_model_info() -> dict[str, object]:
       if MODEL_PATH.exists():
           ...
           return {"status": "available", ...}
       return {"status": "not_found", ...}
   ```

---

## 6. DevOps, CI/CD, and Environments

### Q6.1: Show a DevOps workflow diagram of our tools.
The CI/CD pipeline enforces testing gates and pushes images to production:

![StudyHelper Diagram 3](StudyHelper_QA_Diagram_3.svg)

### Q6.2: "Pushed to the GitHub Container Registry" — How and where does this happen?
This is handled in the `mlops.yaml` GitHub Actions workflow. When code is pushed to the `main` branch:
1. **Login:** Logs in to the registry using `docker/login-action@v3` with the username as the actor and the password as the repository's `GITHUB_TOKEN` secret (lines 102-108).
2. **Build and Push:** Executes `docker/build-push-action@v5` with `context: ./MAL` and `push: true`, tagging the image and pushing it to `ghcr.io/sep4real/sep4/mal-api` (lines 117-126).

### Q6.3: What is a "sidecar container" for PostgreSQL?
In the `mlops.yaml` workflow (lines 28-41), a PostgreSQL service is defined under the `services` keyword:
```yaml
    services:
      postgres:
        image: postgres:latest
        env:
          POSTGRES_DB: sep4_db
          POSTGRES_USER: user
          POSTGRES_PASSWORD: password
        ports:
          - 5432:5432
```
This is a **sidecar container**. It runs alongside the test runner, providing a real, active database instance on port 5432. This allows integration tests (like `/db-check` and `/collect-data`) to execute raw SQL queries against a database during testing rather than relying on mocked database drivers, improving test fidelity.

### Q6.4: How do we handle database migrations?
Currently, schema updates are applied by running the SQL scripts (such as `initdb/01_schema.sql`) when the container initializes. The project does not utilize a database migration framework (like Alembic for Python or Flyway for Java). If the schema changes in production, developers must apply `ALTER TABLE` commands manually or drop and recreate the volume (losing data). 
* **Recommendation:** Integrate Alembic into the Core API to automate migrations.

### Q6.5: Is it true that we don't have a global code coverage threshold?
Yes. The pipelines run `pytest-cov` and upload the coverage reports, but they **do not enforce a minimum coverage threshold** (like `fail-under=80`). If coverage drops, the build still passes.

### Q6.6: Show the `mal-coverage-report` summary.
Running the pytest coverage command reveals **70% total test coverage** for the MAL service:

| Module | Statements | Missed | Coverage |
| :--- | :--- | :--- | :--- |
| `backend/app/main.py` | 173 | 51 | 71% |
| `ml_pipeline/instant_model.py` | 67 | 29 | 57% |
| `ml_pipeline/model.py` | 78 | 1 | **99%** |
| `ml_pipeline/transform_real_data.py` | 33 | 25 | 24% |
| **TOTAL** | **351** | **106** | **70%** |

*Note: The unit tests (model and endpoint logic) show high coverage, while integration tasks (real-data transformation and CLI scripts) have lower coverage.*

### Q6.7: Why did we choose Python 3.10 for MAL?
Python 3.10 was chosen because it is the industry standard for stable scikit-learn and machine learning deployments. It avoids dependency conflicts with newer packages, maintains support for pandas/numpy, and is fully compatible with GitHub Actions runners and slim Docker base images.

### Q6.8: What is CI vs. CD?
* **Continuous Integration (CI):** Automating code integration from multiple contributors, running linting (ESLint), unit tests (Unity, pytest), and build verifications on every PR to block regressions.
* **Continuous Delivery vs. Deployment (CD):**
  * **Continuous Delivery:** Automated packaging (building the `.hex` binary for IoT, or building the Docker container), but requiring manual intervention (e.g. clicking deploy) to push to production.
  * **Continuous Deployment:** Fully automated release where code passing CI is deployed directly to production.
  * **Our Project:** Since merging to `main` triggers a webhook that immediately restarts VPS containers via Coolify, our pipeline is technically **Continuous Deployment**. The documentation's use of "Continuous Delivery" is slightly inaccurate.

### Q6.9: How does the VPS deployment with Coolify work?
GitHub Actions builds and pushes the image to GHCR. When the merge to `main` finishes, a webhook notifies Coolify. Coolify pulls the latest image from GHCR and replaces the running container on the VPS. For the frontend and Core API, Coolify fetches the source code and builds the container locally on the VPS.

### Q6.10: Did we use a staging environment?
No. All automated merges were deployed directly to the production environment on the VPS. This is a project limitation; a staging environment should be used to test integrations before releasing them to users.

---

# Section 7: Process, Missing Data, and Future Work

### Q7.1: Missing Data: MCAR, MAR, and MNAR
We should categorize missing environmental data in our project as follows:
1. **Missing Completely at Random (MCAR):** Telmetry values are missing because of network packet drops or transient Wi-Fi drops. The missingness is completely independent of the environmental state.
2. **Missing at Random (MAR):** Humidity readings are missing because the temperature sensor overheated and failed (the missingness of humidity is correlated with the observed temperature).
3. **Missing Not at Random (MNAR):** A light sensor fails to report values when the room is dark (the missingness depends on the unobserved low light value itself).
* **Implication:** Standard mean imputation fails for MNAR. The project's implementation of cluster-based MICE (imputing based on correlated features within specific room types) helps preserve the physical distribution of parameters despite missing data.

### Q7.2: Future Work: Project Management and Roles
* **Scrum Team Constraints:** The team struggled with integration delays because frontend, backend, MAL, and IoT developers worked in silos, leading to API mismatches.
* **Piotr's Observation:** Having a team member act exclusively as a **Project Manager / Scrum Master** (without writing code) would improve coordination, ensure API contracts are locked early, and facilitate integration testing.

---

# Section 8: Summary of Validation Accuracy (Hold-out Test Set)

| Pipeline | Model | Test Metric | Result |
| :--- | :--- | :--- | :--- |
| **Instant** | MLP Classifier | Accuracy | 46.1% |
| **Instant** | Two-Stage Pipeline | Accuracy | 48.5% |
| **Session** | Random Forest | Accuracy | **69.0%** |
| **Session** | MLP Classifier (Deployed) | Accuracy | **68.3%** |
| **Session** | MLP Classifier | Macro F1 | **0.663** |

Session-based models outperform point-in-time models because aggregating values over window sequences captures environmental trends and stability, which are better predictors of subjective comfort.

---

# Section 9: Advanced Supervisor Defense Q&A

This section addresses complex technical and architectural details that supervisors are likely to probe during the project defense.

### Q9.1: Your IoT superloop coordinates telemetry (30s) and keepalive pulses (5s). How do you ensure network latency does not block sensor polling or button interactions?
**Answer:** The firmware implements a cooperative multi-tasking architecture using non-blocking software timers rather than standard blocking delay calls. In `main.c`, the superloop checks volatile status flags (`pulse_due`, `data_due`) raised by timer interrupts:
```c
if (session_active && !request_in_progress && data_due) {
    data_due = 0;
    request_in_progress = 1;
    // Poll sensors and call server_send_data
    request_in_progress = 0;
}
```
* **Watchdog Integration:** During blocking network calls (which wait up to 3,000 ms for the ESP8266 response), the watchdog timer (`wdt_reset()`) is reset within the poll loop.
* **Interrupt Isolation:** Button presses trigger external interrupts that register inputs instantly. The superloop then handles button flags during the next iteration, preventing delayed responses while the Wi-Fi module is transmitting.

### Q9.2: Why does the CO2 sensor schedule measurements on alternating cycles instead of polling on-demand like the Temperature sensor?
**Answer:** The MH-Z19B CO2 sensor uses a non-dispersive infrared (NDIR) measurement process that requires up to 1 second to perform a read. Polling it synchronously before each 30-second transmission would block the ATmega2560 loop, causing the device to miss keepalive pulses (5s) and user button presses. 
To prevent this, the driver uses a non-blocking request-and-cache schedule:
```c
if (co2_read_ppm(&current_co2) == CO2_OK) {
    latest_co2_ppm = current_co2;   // Update local cache
}
co2_request_measurement();           // Trigger next NDIR cycle
```
When data transmission is due, the application reads the latest cached value instantly without waiting for the physical NDIR sensor cycle to complete.

### Q9.3: Pydantic custom validators verify input windows. Explain the validation logic in `PredictionRequest`. Why do we validate these bounds?
**Answer:** In `backend/app/main.py`, the `@model_validator(mode="after")` decorator ensures the logical integrity of the 20-feature window aggregate request before it is passed to the scikit-learn model:
```python
if self.maxTemp < self.minTemp:
    raise ValueError("maxTemp must be greater than or equal to minTemp")
if not self.minTemp <= self.meanTemp <= self.maxTemp:
    raise ValueError("meanTemp must be between minTemp and maxTemp")
if not self.minTemp <= self.currentTemperature <= self.maxTemp:
    raise ValueError("currentTemperature must be between minTemp and maxTemp")
```
* **Why it is verified:** Neural networks (MLPs) are sensitive to input scaling and distribution shifts. If a client transmits a payload where `meanTemp > maxTemp` (due to network corruption or API errors), the feature vector violates the physical bounds of the training set. Passing mathematically impossible bounds to the MLP leads to silent prediction errors. Pydantic catches these inconsistencies at the boundary, returning an HTTP 422 error and protecting the model from garbage inputs.

### Q9.4: Explain how you prevented data leakage during the MICE preprocessing phase. Why does MICE need to be isolated?
**Answer:** Data leakage occurs when statistics from the validation or test sets are exposed to the model during training. In the MICE imputation pipeline, this risk is high because the imputation models (ExtraTrees Regressors) predict missing sensor values based on observed sensor correlations.
* **The Leakage Risk:** If we run the MICE algorithm on the entire combined dataset, the ExtraTrees regressors will learn the relationship between features using information from both the training and test sets.
* **Prevention:** We fit the MICE imputer strictly on the training partition ($X_{\text{train}}$). The resulting fitted imputer is serialized. During validation and test evaluation, the pre-fit imputer is loaded to impute missing values in $X_{\text{val}}$ and $X_{\text{test}}$ in a strictly feedforward manner, ensuring no validation/test distributions leak into the training process.

### Q9.5: The session MLP model has a hidden layer architecture of `(128, 64)`. How did you select this architecture, and how do you defend against overfitting?
**Answer:** The architecture was selected via grid search on the validation fold using `PredefinedSplit`. 
* **Model Complexity:** A smaller architecture (e.g. `(16, 8)`) failed to capture the non-linear comfort thresholds of the 20-feature input space, resulting in underfitting. A larger architecture (e.g. `(256, 128, 64)`) immediately memorized the training set.
* **Overfitting Mitigations:**
  1. **Early Stopping:** The model is initialized with `early_stopping=True` and `validation_fraction=0.1`. If validation loss does not improve for 10 consecutive epochs, training terminates.
  2. **L2 Regularization:** An alpha value of `0.0001` penalizes large weights, forcing the network to learn slower, smoother decision boundaries.
  3. **StandardScaler:** Scaling inputs to unit variance prevents features with large magnitudes (e.g., CO2 level $\sim 800$) from dominating weight updates over smaller values (e.g., temperature $\sim 22$).

### Q9.6: If the database is compromised, how are user passwords protected? Explain the hashing details.
**Answer:** Passwords are never stored in plain text. We use the **bcrypt** hashing algorithm managed through Passlib's `CryptContext`.
* **Bcrypt Details:** Bcrypt is a blowfish-based slow hashing algorithm. It incorporates a random 128-bit salt (protecting against rainbow table attacks) and a configurable work factor (cost parameter). The slow execution speed makes brute-force attacks computationally impractical if the database table is leaked.
* **API Flow:** When a user registers, the password is encrypted using `pwd_context.hash(password)` before database persistence. During authentication, the login service retrieves the hashed string and verifies it using `pwd_context.verify(password, hashed_password)`.

### Q9.7: Your Core API and React frontend run in different containers. How do you prevent Cross-Origin Resource Sharing (CORS) issues and secure frontend session tokens?
**Answer:**
* **CORS Prevention:** The React frontend is served via an Nginx container. Nginx acts as a reverse proxy, mapping public traffic. Both the frontend assets and the Core API endpoints are exposed under the same origin (domain). This eliminates cross-origin issues at the browser level.
* **JWT Cookie Security:** To prevent Cross-Site Scripting (XSS) attacks, the Core API does not return the JWT token in the JSON body. Instead, it writes it to an `HttpOnly` and `Secure` cookie:
  ```python
  response.set_cookie(
      key="access_token",
      value=f"Bearer {token}",
      httponly=True,
      secure=True,
      samesite="lax"
  )
  ```
  The `HttpOnly` flag prevents client-side JavaScript from accessing the cookie, protecting the session from token theft via malicious scripts.

### Q9.8: How do you defend your choice of using a custom CSS Grid and Flexbox system for responsiveness instead of TailwindCSS?
**Answer:** TailwindCSS adds significant compile-time overhead and relies on utility-first utility classes which can lead to cluttered HTML structures. By using Vanilla CSS with CSS Variables, Flexbox, and CSS Grid, we:
1. **Maintain Clean HTML:** UI components remain readable and separate layout structure from styling concerns.
2. **Optimize Performance:** Eliminates Tailwind's build dependency, keeping the static asset bundle size small.
3. **Enhance Design System Controls:** Global custom CSS properties (e.g. `--color-primary`, `--font-size-base`) allow global theme changes (light/dark mode) by changing a single class on the root element.

### Q9.9: In the process report, it is mentioned that the team encountered "Subjectivity Paradox". How does this affect the validity of your ML models?
**Answer:** The Subjectivity Paradox means that environmental comfort is not a purely physical phenomenon. Different people have different comfort zones based on metabolic rate, clothing, gender, and personal preference. 
* **Impact on Validity:** A generalized model trained on population data will always have a ceiling limit on accuracy (our model caps at $\sim 68\%$). If two users in the same room rate identical physical conditions as 3 (neutral) and 5 (excellent), the model is forced to learn conflicting labels.
* **Mitigation:** The predicted rating should be presented to the user as an **ambient suitability indicator** rather than a precise personal comfort classification. To improve validity, future models must incorporate user profile preferences (e.g., `preferred_temp` and `preferred_co2` from the profile table) as model features to personalize predictions.
