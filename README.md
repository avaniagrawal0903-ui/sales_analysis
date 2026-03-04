# 📊 Sales Analysis Project

## 📌 Project Overview

This project focuses on analyzing sales data to identify key business insights across categories and regions. The objective was to clean raw data, perform exploratory data analysis (EDA), and visualize trends to understand overall sales performance.

---

## 🛠 Tools & Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Power BI

---

## 📂 Dataset Information

The dataset contains:

- Order Date
- Ship Date
- Category
- Region
- Sales
- Postal Code

Raw data file:
data/train.csv

Cleaned dataset exported to:
data/train_cleaned.csv

---

## 🧹 Data Cleaning Steps

✔ Checked missing values using isnull()  
✔ Filled missing Postal Code values using mean  
✔ Converted Order Date and Ship Date to datetime format  
✔ Exported cleaned dataset  

Example:

df['Postal Code'] = df['Postal Code'].fillna(df['Postal Code'].mean())
df['Order Date'] = pd.to_datetime(df['Order Date'], format='%d/%m/%Y', errors='coerce')

---

## 📊 Exploratory Data Analysis

### 🔹 Sales by Category

df.groupby("Category")["Sales"].sum()

### 🔹 Sales by Region

df.groupby("Region")["Sales"].sum()

---

## 📈 Visualization

Bar chart created using:

sns.barplot(x="Category", y="Sales", data=df)
plt.show()

This helps in understanding which product category generates the highest revenue.

---

## 📊 Power BI Dashboard

A Power BI dashboard was created to:

- Analyze total sales
- Compare category performance
- Compare regional performance
- Identify sales trends

File included:
sales dashboard project.pbix

---

## 🔍 Key Insights

- Certain product categories generate significantly higher sales.
- Regional sales distribution shows variation in performance.
- Data cleaning improved consistency and usability for dashboard reporting.

---

## 🚀 Future Improvements

- Add profit analysis
- Create time-series trend analysis
- Add interactive filters
- Deploy dashboard online

---

## 👩‍💻 Author

Avani Agrawal  
Aspiring Data Analyst | Python | Power BI | Data Visualization
