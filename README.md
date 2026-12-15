# US Airline Delay Analytics (2017 – Jul 2022)

Final Project Enterprise Analytics – Davin Jonathan Tjoan, Binus University

**Business question:** Kenapa on-time performance maskapai AS memburuk setelah recovery COVID, dan apa yang harus dilakukan manajemen?

## Deliverables
| Item | Link / File |
|---|---|
| Final Report | `report/Final_Report.pdf` *(menyusul)* |
| Python Notebook | `Enana_Airline_Delay_Analytics.ipynb` |
| Tableau Public Dashboard | [Lihat dashboard](https://public.tableau.com/views/USAirlineDelayAnalyticsJan2017Jul2022/USAirlineDelayAnalytics20172022Dashboard) |
| Dataset | [Kaggle – US Flight Delay Jan 2017 – Jul 2022](https://www.kaggle.com/datasets/jawadkhattak/us-flight-delay-from-january-2017-july-2022) |

## Pipeline
Source data (Kaggle) → Cleaning & feature engineering (Python) → Clean tables (`tableau_data/`) → Analytics (Descriptive, Diagnostic, Predictive, Prescriptive) → Tableau dashboard

## Key insights
- **Descriptive:** Delay rate 18.7% (2019) → 9.2% (2020, COVID) → **21.1% (Jan–Jul 2022)**, lebih buruk dari sebelum pandemi.
- **Diagnostic:** 78% menit delay 2022 berasal dari faktor yang bisa dikontrol maskapai (Carrier + Late Aircraft). Delay karena Carrier naik dari 5.5 ke 8.0 per 100 flights (+45%) dibanding 2019, sementara NAS justru turun.
- **Predictive:** Model Holt-Winters (MAE 1.9 pp vs naive 5.4 pp) memproyeksikan delay rate rata-rata 19.8% untuk 12 bulan ke depan, dengan puncak di Jun–Jul.
- **Prescriptive:** Kalau Carrier + Late Aircraft delay turun 20%, delay rate turun ke 17.0%, sekitar 195 ribu flights tidak telat, dan biaya operasional hemat sekitar US$1.4 miliar per tahun (asumsi US$100.76/menit, A4A 2024). Prioritas intervensi: Southwest, American, dan SkyWest.

## Cara menjalankan
1. `pip install pandas matplotlib statsmodels openpyxl`
2. Taruh file `Airline_Delay_Cause` (.xlsx/.csv) di folder yang sama dengan notebook
3. Run All. Chart tersimpan di `figures/`, data untuk Tableau di `tableau_data/`
