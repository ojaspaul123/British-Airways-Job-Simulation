# 02 — Data

This folder holds local datasets used by the notebooks. All `.csv` and `.xlsx` files are ignored by `.gitignore` so proprietary or Forage simulation datasets are never pushed to GitHub.

## Local Setup

1. Download `customer_booking.csv` from the Forage British Airways Data Science simulation.
2. Place it in this folder:
   ```text
   02_Data/customer_booking.csv
   ```
3. Running `03_Data_Preparation_and_EDA/01_data_preparation_and_eda.ipynb` will also write `02_Data/customer_booking_cleaned.csv` locally for step 04.
