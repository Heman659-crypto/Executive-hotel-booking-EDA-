# Executive-hotel-booking-EDA-
An in-depth Exploratory Data Analysis (EDA) of 25K+ hotel bookings, uncovering the drivers behind a 72% cancellation rate and implementing robust data cleaning strategies.
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458.svg)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)

# 🏨 Executive Hotel Booking Performance & EDA

An end-to-end Exploratory Data Analysis of 25,180 hotel bookings, built as an executive-ready report. Covers the full data science workflow — data quality assessment, cleaning, univariate/bivariate analysis, group-wise comparison, correlation analysis, and visualization — and translates the findings into concrete recommendations for hotel management.

## 📌 Headline Finding

**72.2% of all bookings in this dataset are cancelled**, and the rate is worsening over time. The analysis traces this to deposit policy and booking lead time — not price or guest composition — and lays out what management should do about it.

## 📂 Repository Structure

```
executive-hotel-booking-eda/
├── Hotel_Booking_EDA_Report.ipynb     # Full analysis notebook (code + charts + narrative)
├── Hotel_Booking_EDA_Report.docx      # Executive report (management-facing summary)
├── Hotel_Booking_Dataset.csv          # Raw source dataset
├── Hotel_Booking_Dataset_Cleaned.csv  # Cleaned dataset used for analysis
├── requirements.txt
├── README.md
└── .gitignore
```

## 🧹 Data Quality & Cleaning

| Issue | Detail | Resolution |
|---|---|---|
| Duplicate records | 180 exact duplicate rows | Dropped |
| Invalid dates | 6 records with arrival before booking date | Dropped |
| Inconsistent categories | Casing/whitespace variants in `Hotel_Type`, `Market_Segment`, `Meal_Type` | Standardized |
| Missing categorical values | `Hotel_Location` (106), `Country` (466) | Filled with "Unknown" |
| Sparse column | `Company_ID` missing in 82.3% of records | Converted to `Has_Company_Sponsor` flag |
| Missing numeric values | `ADR` missing in 82 records | Imputed with median |
| Invalid value | 1 `Satisfaction_Score` of 5.9 on a 1–5 scale | Capped at 5.0 |
| Outliers | 359 ADR outliers, 137 long-stay outliers (IQR) | Retained — genuine premium/extended bookings |

**Final analysis dataset:** 24,994 records.

## 🔍 Key Business Insights

1. A 72.2% cancellation rate is the dominant issue — nearly 3 in 4 bookings never convert to a completed stay.
2. Non-refundable deposits have the *highest* cancellation rate (93.0%) — the opposite of their intended effect.
3. Lead time is the strongest predictor of cancellation (r = 0.34; 204.8 vs 123.7 avg days).
4. Resort Hotels charge a 44% ADR premium over City Hotels with no corresponding satisfaction gain.
5. Cancellation rate has worsened over time, from ~49% to over 70%.

## 🛠️ Recommendations for Management

1. Investigate the non-refundable deposit policy immediately.
2. Apply tighter overbooking/forecasting models for long-lead-time bookings.
3. Reassess Online TA channel management (highest volume *and* highest cancellation rate).
4. Re-evaluate resort pricing versus guest experience.
5. Track monthly cancellation rate as a standing KPI.
6. Invest in fulfilling special requests as a low-cost satisfaction lever.
7. Deprioritize room-reassignment as a cancellation risk factor — no meaningful effect found.

## 🛠️ Tech Stack

- Python 3
- Pandas & NumPy
- Matplotlib & Seaborn
- Jupyter Notebook / Google Colab

## 🚀 Getting Started

```bash
git clone https://github.com/Heman659-crypt/executive-hotel-booking-eda.git
cd executive-hotel-booking-eda
pip install -r requirements.txt
jupyter notebook Hotel_Booking_EDA_Report.ipynb
```

Or open the notebook directly in **Google Colab** and upload `Hotel_Booking_Dataset.csv` when prompted.

## ✍️ Author

HEMAN 

## 📄 License

This project is for educational purposes as part of a data analytics course assignment.
