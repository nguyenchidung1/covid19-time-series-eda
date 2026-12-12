# Phân tích Dữ liệu & Dự báo Chuỗi thời gian COVID-19 (Python)

Dự án **Phân tích Khám phá Dữ liệu (EDA)** và **Dự báo Chuỗi thời gian (Time Series Forecasting)** số ca nhiễm COVID-19 mới theo ngày trên tập dữ liệu đa bang.

- **Sinh viên thực hiện:** Nguyễn Chí Dũng (MSSV: `237030` — Lớp `DH23TIN08`, ĐH Nam Cần Thơ)

## Công nghệ & Thư viện

- **Ngôn ngữ:** Python 3.11, Jupyter Notebook
- **Xử lý & Trực quan hóa dữ liệu:** Pandas, NumPy, Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (`LinearRegression`, `Ridge`, `RandomForestRegressor`, `GradientBoostingRegressor`)

## Quy trình thực hiện trong Notebook (`BT3_covid_time_series_eda.ipynb`)

1. **Tiền xử lý & EDA:** Nạp tập dữ liệu `004 state_wise_daily_covid.csv` (**203 ngày × 40 cột**), làm sạch và trực quan hóa xu hướng ca nhiễm theo thời gian và từng khu vực.
2. **Trích xuất đặc trưng chuỗi thời gian (Feature Engineering):**
   - Sai phân bậc 1 (`Diff_1`) và độ trễ (`Lag_1`, `Lag_2`, `Lag_3`, `Lag_7`, `Diff_Lag_1..7`).
   - Thống kê cửa sổ trượt 7 ngày (`Rolling_Mean_7`, `Rolling_Std_7`).
   - Đặc trưng lịch & xu hướng (`DayOfWeek`, `IsWeekend`, `Trend`).
3. **Huấn luyện & Đánh giá Mô hình:** Chia tập Train/Test theo trình tự thời gian, huấn luyện và so sánh 4 mô hình hồi quy (**Linear Regression**, **Ridge**, **Random Forest**, **Gradient Boosting**) theo 4 chỉ số `MAE`, `RMSE`, `MAPE` và `R²`, kèm biểu đồ trực quan hóa kết quả dự báo.

## Hướng dẫn chạy

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook BT3_covid_time_series_eda.ipynb
```
