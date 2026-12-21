# 03 — Data Preparation & Exploratory Data Analysis (EDA)

This stage cleans the raw customer booking dataset, explores key booking patterns, and engineers features for predictive modelling.

## What `01_data_preparation_and_eda.ipynb` Does

1. **Loads** `../02_Data/customer_booking.csv`.
2. **Deduplicates** the dataset (removing **719 duplicate rows**).
3. **Explores** overall booking completion rate (~15%) and top `booking_origin` / `route` conversion differences (e.g., Malaysia at 35% vs. Australia at 5%).
4. **Engineers features**:
   - `is_weekend`: Binary indicator for Saturday/Sunday departures.
   - `total_extras`: Sum of `wants_extra_baggage`, `wants_preferred_seat`, and `wants_in_flight_meals`.
   - `origin_airport` and `destination_airport`: Extracted from `route`.
5. **Saves** the prepared dataset to `../02_Data/customer_booking_cleaned.csv` (ignored by Git) for stage 04.
