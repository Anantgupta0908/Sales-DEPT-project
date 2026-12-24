# 📊 Sales Analysis & Forecasting (Rossmann Store Sales)

Exploratory analysis and time-series forecasting of daily sales for a chain of 1,115 retail stores, built with **Python, Pandas, Seaborn and Facebook Prophet**.

## 📌 Overview

| Fact | Value |
|---|---|
| Dataset | [Rossmann Store Sales (Kaggle)](https://www.kaggle.com/c/rossmann-store-sales) |
| Records | 1,017,209 daily sales records |
| Stores | 1,115 |
| Period | 1 Jan 2013 – 31 Jul 2015 |

The project cleans and merges the sales and store datasets, explores what drives sales, and forecasts future sales for individual stores.

## 🎯 Objectives

- Clean the data and merge the sales and store datasets.
- Find sales trends by month, day of week and store type.
- Measure the effect of promotions and holidays on sales.
- Identify which variables are most strongly related to sales.
- Forecast future sales for a chosen store.

## 📂 Project Structure

```text
Sales-DEPT-project/
│
├── images/
│   ├── groupby_month.png
│   ├── groupby_month_customer.png
│   ├── heatmap.png
│   ├── sales_predictions_png.png
│   ├── sales_train_all_df_pivot_table_png.png
│   ├── store_info_df_hist.png
│   └── store_train_df_hist.png
│
├── sales_dept_proj.ipynb
├── store.csv
├── train.csv
└── README.md
```

## 📊 Dataset

**`train.csv`** – daily sales per store

| Column | Description |
|---|---|
| `Store` | Store ID |
| `DayOfWeek` | Day of the week (1 = Monday … 7 = Sunday) |
| `Date` | Date of the record |
| `Sales` | Turnover for the day (target variable) |
| `Customers` | Number of customers that day |
| `Open` | Whether the store was open (1) or closed (0) |
| `Promo` | Whether a promotion was running that day |
| `StateHoliday` | State holiday (a = public, b = Easter, c = Christmas, 0 = none) |
| `SchoolHoliday` | Whether the store was affected by school closures |

**`store.csv`** – store information

| Column | Description |
|---|---|
| `Store` | Store ID |
| `StoreType` | Store model (a, b, c, d) |
| `Assortment` | Assortment level |
| `CompetitionDistance` | Distance to the nearest competitor |
| `CompetitionOpenSinceMonth/Year` | When the nearest competitor opened |
| `Promo2` | Whether the store takes part in a continuing promotion |
| `Promo2SinceWeek/Year` | When the store joined Promo2 |
| `PromoInterval` | Months in which Promo2 restarts |

## ⚙️ Methodology

**1. Data preprocessing**
- Checked structure, data types and missing values in both datasets.
- Removed 172,817 records (about 17%) from days when stores were closed, leaving 844,392 records.
- Imputed missing values in the store attributes (competition and Promo2 fields).
- Converted `Date` to a datetime type and extracted year, month and day.
- Merged the sales and store datasets on the `Store` ID.

**2. Exploratory data analysis**
- Histograms of every numeric column.
- Average sales and customers per month.
- Daily sales by store type using a pivot table.
- Correlation heatmap between sales, customers, promotions and store attributes.

**3. Forecasting with Prophet**

[Prophet](https://facebook.github.io/prophet/) models a time series as trend + seasonality + holiday effects.

- `sales_predictions()` trains a Prophet model for one store and forecasts a chosen number of days ahead.
- A second version also passes school and state holiday dates to Prophet.
- The example forecast is for **Store 6, 90 days ahead**. Trend, weekly and yearly components are plotted with `plot_components()`.

## 🔍 Key Findings

- **Customers drive sales:** sales and customer count have a correlation of **0.82**, the strongest in the data.
- **Promotions help:** on open days, average daily sales were about 5,929 without a promotion and 8,228 with one (roughly **+39%**). `Promo` has a correlation of 0.37 with sales.
- **December peak:** average daily sales rise to about 8,600 in December, against roughly 6,500–7,100 in the other months, and customers follow the same pattern.
- **Store type matters:** store type `b` has clearly higher daily sales than types `a`, `c` and `d`.
- **Closed days must be removed:** about 17% of records are closed-store days with zero sales, which distorts the sales distribution.

## 📈 Visualizations

### Average sales per month
![Average sales per month](./images/groupby_month.png)

### Average customers per month
![Average customers per month](./images/groupby_month_customer.png)

### Correlation heatmap
![Correlation heatmap](./images/heatmap.png)

### Daily sales by store type
![Daily sales by store type](./images/sales_train_all_df_pivot_table_png.png)

### Sales forecast (Store 6, Prophet)
![Sales forecast](./images/sales_predictions_png.png)

### Distribution of the sales data
![Sales data distribution](./images/store_train_df_hist.png)

### Distribution of the store data
![Store data distribution](./images/store_info_df_hist.png)

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas, NumPy | Data manipulation and numerical computing |
| Matplotlib, Seaborn | Visualization |
| Prophet | Time-series forecasting |
| Jupyter Notebook | Analysis environment |
| Git & GitHub | Version control |

## 🚀 Installation and Setup

```bash
git clone https://github.com/Anantgupta0908/Sales-DEPT-project.git
cd Sales-DEPT-project
pip install pandas numpy matplotlib seaborn prophet jupyter
jupyter notebook
```

Open `sales_dept_proj.ipynb` and run the cells from top to bottom.

## 🔮 Future Improvements

- Evaluate the forecasts on a hold-out period using MAE and RMSE.
- Compare Prophet with other models such as ARIMA, Random Forest or XGBoost.
- Add promotions and competition data as extra regressors in Prophet.
- Forecast for all stores and build an interactive dashboard (Power BI or Tableau).

---

**Author:** Anant Gupta · [GitHub](https://github.com/Anantgupta0908)