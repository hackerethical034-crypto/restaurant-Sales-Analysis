# restaurant-Sales-Analysis
Data cleaning and exploratory data analysis (EDA) on Minya restaurant delivery orders using Python, pandas, NumPy, Matplotlib, and Seaborn.
# Minya Delivery — Data Cleaning & EDA

An end-to-end Python data cleaning and exploratory data analysis (EDA) notebook for restaurant delivery orders across Minya governorate (`Minya Restaurants.csv`).

## Dataset Overview
- **Raw records:** 4,295 rows × 21 columns (cleaned to **4,200 rows × 27 columns**).
- **Coverage:** Orders across **Minya**, **New Minya**, and **Abu Qurqas** (11 zones, 20 restaurants, 6 cuisines, 3 payment methods, and 3 vehicle types).
- **Key fields:** `order_id`, `order_datetime`, `city`, `zone`, `restaurant`, `cuisine`, `items_count`, `order_value_egp`, `discount_egp`, `payment_method`, `courier_id`, `vehicle_type`, `distance_km`, `prep_minutes`, `promised_minutes`, `actual_minutes`, `customer_rating`, `order_status`, `courier_notes`, `reordered_within_30d`.

## Cleaning & Feature Engineering
- **Deduplication:** Removed duplicate `order_id` entries and reset the index.
- **Text & City Normalization:** Trimmed whitespace across categorical columns and standardized inconsistent city labels (`El-Minya`, `El Minya`, `Menia`, `El-Minya El-Gedida`, `Abu Qorqas`, etc.) into `Minya`, `New Minya`, and `Abu Qurqas`.
- **Currency Parsing:** Stripped `EGP` and commas from `order_value_egp` and cast to numeric (`float`).
- **Datetime Extraction:** Parsed mixed timestamp formats and engineered `order_hour`, `day_of_week`, and `month`.
- **Anomaly & Missing Value Handling:** Converted non-positive `actual_minutes` and `distance_km` values to `NaN`, imputed missing `distance_km` using hierarchical group medians (`zone`, `restaurant` → `zone`), and filled missing `courier_notes` with `"No notes"`.
- **Business Metrics:** Added `net_revenue_egp` (`order_value_egp - discount_egp`), `delay_minutes` (`actual_minutes - promised_minutes`), and a binary `is_delayed` indicator.
- **Export:** Saved the processed dataset to `minya_delivery_cleaned.csv`.

## Exploratory Data Analysis (Sales)
- **Monthly Trends:** Dual-axis time-series chart tracking net revenue (`net_revenue_egp`) alongside order volume.
- **Top Performers:** Horizontal bar charts highlighting the top 10 restaurants by net revenue and revenue breakdown by cuisine.

## Tech Stack
- Python, NumPy, pandas, Matplotlib, Seaborn, Jupyter / Colab
