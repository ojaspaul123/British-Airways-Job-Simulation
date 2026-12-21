# 04 — Predictive Modeling

This stage trains and evaluates a Random Forest classifier on the prepared dataset from stage 03 to rank customers by booking completion likelihood.

---

## Evaluation Summary (5-Fold Cross-Validation)

| Metric | 5-Fold CV Result | Context |
|---|---:|---|
| **ROC AUC** | **0.781** | 0.50 = random guessing, 1.00 = perfect (0.852 on single-fold train set) |
| **Recall** | **70.5%** | Share of actual bookers captured by the model |
| **Precision** | **30.9%** | Share of predicted bookers who completed a booking |
| **Top-Decile Booking Rate** | **42.4%** | Compared against **15.0%** overall baseline (**~2.8x lift**) |
| **Accuracy** | **71.9%** | Lower than the 85% majority-class baseline due to `class_weight="balanced"` |

---

## Feature Importance

Permutation importance (ROC AUC drop on held-out folds) is used instead of built-in Gini importance to avoid bias toward high-cardinality variables such as `route`.

![Feature Importance](images/feature_importance.png)

*(Run `02_booking_predictive_model.ipynb` after stage 03 to generate `images/feature_importance.png`.)*

---

## Limitations

- **Overfitting Gap:** Training ROC AUC (0.87) exceeds cross-validated ROC AUC (0.78); always report the **0.78** out-of-sample figure.
- **Timing / Leakage Risk:** Extras (`wants_extra_baggage`, `wants_preferred_seat`, `wants_in_flight_meals`) may only be recorded late in checkout and cannot be used for early-funnel targeting if unavailable upfront.
- **Best Use:** Use predicted probabilities as a **ranking score** (e.g., top 10–20% of sessions) rather than a hard binary cutoff.
