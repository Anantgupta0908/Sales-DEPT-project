# 📊 Sales Department Project – Data Analysis & Sales Prediction

## 📌 Project Overview

The **Sales Department Project** focuses on analyzing historical sales data to identify sales trends, understand customer purchasing patterns and discover factors affecting sales performance.

The project uses Python and various data analysis and machine learning libraries to perform data preprocessing, Exploratory Data Analysis (EDA), data visualization and sales prediction.

The main objective is to extract meaningful insights from historical sales records that can help improve business decisions and sales strategies.

## 🎯 Project Objectives

- Analyze historical sales data to identify trends and patterns.
- Understand monthly and weekly sales performance.
- Study the impact of holidays on sales.
- Analyze the relationship between sales and external factors.
- Perform data preprocessing and feature engineering.
- Build a machine learning model for sales prediction.
- Visualize important findings using graphs and charts.

## 📂 Project Structure

```text
Sales-Department-Project/
│
├── Sales Department Project Png/
│   ├── groupby month customer.png
│   ├── groupby month.png
│   ├── heatmap.png
│   ├── sales_predictions.png
│   ├── sales_train_all_df pivot_table.png
│   ├── sales_train_df_hist.png
│   └── store_info_df.hist.png
│
├── store.csv
├── train.csv
├── sales_dept_proj.ipynb
└── README.md
```

## 📊 Dataset Description

The project uses two primary datasets:

### 1. Store Dataset (`store.csv`)

Contains information about different stores.

Important features include:

- **Store:** Unique identification number of each store.
- **Type:** Category or type of store.
- **Size:** Physical size of the store.

### 2. Sales Dataset (`train.csv`)

Contains historical sales transaction records with the following features:

- **Store:** Identification number of the store.
- **Date:** Date of the sales record.
- **Weekly_Sales:** Total sales recorded during a particular week.
- **Holiday_Flag:** Indicates whether the week includes a holiday.
- **Temperature:** Average temperature during the week.
- **Fuel_Price:** Fuel price during the week.
- **CPI:** Consumer Price Index.
- **Unemployment:** Unemployment rate during the week.

## ⚙️ Project Methodology

### 1. Data Preprocessing

- Identified and handled missing values.
- Checked the structure and data types of the datasets.
- Converted date columns into appropriate date formats.
- Performed feature engineering by extracting month and year from the date column.
- Merged the store and sales datasets using the Store ID.

### 2. Exploratory Data Analysis (EDA)

Performed EDA to understand the structure, distribution and relationships within the sales data.

The analysis includes:

- **Monthly Sales Analysis:** Examined monthly sales patterns to identify changes and trends.
- **Sales Distribution:** Analyzed the distribution of weekly sales using histograms.
- **Holiday Impact Analysis:** Studied the effect of holidays on weekly sales.
- **Correlation Analysis:** Examined relationships between weekly sales and factors such as temperature, fuel price, CPI and unemployment.
- **Store Analysis:** Explored differences in sales patterns across stores.
- **Grouped Analysis:** Used grouping and aggregation techniques to summarize sales data.

### 3. Data Visualization

Used Matplotlib and Seaborn to create different visualizations for better understanding of the dataset.

Visualizations include:

- Monthly sales trends.
- Customer-related monthly grouping.
- Correlation heatmap.
- Histograms of sales and store information.
- Pivot table visualizations.
- Actual vs predicted sales visualization.

### 4. Predictive Modeling

Developed a machine learning approach to predict sales using historical sales information.

The predictive modeling process includes:

- Preparing the dataset for model training.
- Selecting relevant features.
- Training a regression model.
- Predicting sales values.
- Comparing actual and predicted sales.
- Evaluating model performance using regression metrics.

**Evaluation Metrics:**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## 📈 Project Visualizations

The following visualizations represent different stages of the data analysis.

### 1. Monthly Sales Analysis

![Monthly Sales Analysis](./Sales_dept_proj_.png/groupby%20month%20customer.png)

### 2. Monthly Customer Grouping

![Monthly Sales Analysis](./Sales_dept_proj_.png/groupby%20month.png)

### 3. Correlation Heatmap

![Correlation Heatmap](./Sales_dept_proj_.png/heatmap.png)

### 4. Sales Prediction
![Sales Predictions](./Sales_dept_proj_.png/sales_predictions.png.png)

### 5. Sales Data Distribution

![Store Train Data Distribution](./Sales_dept_proj_.png/store_train_df.hist.png)

### 6. Store Information Distribution

![Store Information Data Distribution](./Sales_dept_proj_.png/store_info_df.hist.png)

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Development and analysis environment |
| Git & GitHub | Version control and project management |

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/27abhishek27/Sales-Department-Project.git
```

### 2. Navigate to the Project Directory

```bash
cd Sales-Department-Project
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `sales_dept_proj.ipynb` to explore the complete analysis and implementation.

## 🔮 Future Improvements

- Implement advanced time-series forecasting models such as ARIMA and Prophet.
- Experiment with Random Forest and other regression algorithms.
- Improve prediction accuracy through hyperparameter tuning.
- Include additional external datasets for better analysis.
- Develop an interactive sales dashboard using Power BI or Tableau.

## 📝 Conclusion

This project demonstrates the application of Python-based data analysis and machine learning techniques to understand historical sales data.

Through data preprocessing, exploratory data analysis, visualization and predictive modeling, the project aims to identify meaningful sales patterns and generate useful insights that can support better business decision-making.

---

**Developed using Python | Data Analysis | Machine Learning**
