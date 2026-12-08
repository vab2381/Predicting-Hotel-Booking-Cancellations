# Predicting Hotel Booking Cancellations

[Русская версия](README_RU.md) · [Russian notebook](hotel_booking_cancellation_risk_RU.ipynb) · [English notebook](hotel_booking_cancellation_risk_EN.ipynb)

## Business objective

The project identifies bookings at high risk of cancellation and evaluates a scenario in which released rooms can be offered to other guests. The decision rule accounts for the cost of canceling bookings that would otherwise be honored. The simulation checks three conditions: a **cancellation rate no higher than 10%**, an **occupancy decline of no more than 8%**, and **relative incremental revenue of at least 50%**.

## Machine learning task

This is binary booking classification. The model estimates cancellation probability, and the operating threshold is selected separately using the revenue simulation.

## Data and evaluation design

The PostgreSQL sources contain **35,341 booking rows** and **25,177 reviews**. Technical booking duplicates and unusual guest counts were investigated before modeling. Features describe booking terms, customer behavior, and available review history. A review for the current booking can reveal whether the guest stayed, so review timing received explicit attention. The prepared rows are divided chronologically into **60% training, 20% calibration, and 20% test**.

## Experiments

1. **Classifier comparison.** CatBoost, LightGBM, and XGBoost with TF-IDF were compared with a separate CatBoost raw-text variant. Temporal cross-validation and Optuna tuning guided model selection.
2. **Probability calibration.** The selected XGBoost's raw probabilities were compared with sigmoid and isotonic calibration. The latter showed the stronger recorded probability results.
3. **Decision threshold.** The calibration split was used to compare thresholds by modeled incremental revenue. The 0.40 rule was then applied to the test set. The confusion matrix feeds the occupancy and revenue formulas under the scenario assumptions.

## Simulated results

The selected classifier combines **XGBoost with TF-IDF**, isotonic calibration, and a **0.40** threshold. The study's scenario calculations on test data are as follows.

| Measure | Original scenario | Scenario with the rule |
| --- | ---: | ---: |
| Cancellation rate | 25.59% | **4.32%** |
| Occupancy under the simulation formula | 74.41% | **95.68%** |
| Relative modeled revenue increase | — | **66.49%** |

The historical test simulation met all three conditions. The modeled cancellation rate was 4.32% against a 10% cap, occupancy rose by 21.27 percentage points against a maximum allowed decline of 8%, and modeled incremental revenue was 66.49% against a 50% target. The occupancy formula assumes that every correctly predicted cancellation frees a room that is resold and that falsely flagged bookings still result in a stay.

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Confusion matrix on the test sample](results.png)

## Interpretation

A policy assessment must verify what review history was available at decision time and how sensitive results are to the chance of reselling a released room. This determines the cost of incorrectly flagging a guest who would have arrived. Source datasets and real connection settings are excluded.

**Tools.** XGBoost, CatBoost, LightGBM, Optuna, scikit-learn, and PostgreSQL.

## Project materials

- [English notebook](hotel_booking_cancellation_risk_EN.ipynb)
