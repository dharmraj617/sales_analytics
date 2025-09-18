# 🛒 Retail Sales Analytics and Forecasting  

## 📌 Overview  
This project performs **end-to-end analytics and forecasting** on retail sales data.  
It combines sales, store, and feature-level datasets to uncover insights such as **anomaly detection, customer segmentation, market basket analysis, and demand forecasting** using advanced statistical and machine learning models.  

---

## 🚀 Key Features  
- 🔹 **Data Wrangling & Cleaning** – Merge multi-source datasets (Sales, Stores, Features).  
- 🔹 **Exploratory Data Analysis (EDA)** – Detect duplicates, handle missing values, visualize trends.  
- 🔹 **Anomaly Detection** – Seasonal decomposition & residual-based outlier detection.  
- 🔹 **Customer Segmentation** – K-Means clustering based on total and average sales.  
- 🔹 **Market Basket Analysis** – Association rule mining to discover frequent itemsets.  
- 🔹 **Demand Forecasting** – SARIMAX time-series model for weekly sales prediction.  
- 🔹 **Visualizations** – Matplotlib-based insights and Power BI dashboards.  

---

## 📂 Dataset  
The project uses three datasets:  

1. **Sales Data**  
   - `Store`, `Dept`, `Date`, `Weekly_Sales`, `IsHoliday`  

2. **Stores Data**  
   - `Store`, `Type`, `Size`  

3. **Features Data**  
   - `Store`, `Date`, `Temperature`, `Fuel_Price`, `CPI`, `Unemployment`, `MarkDowns`, `IsHoliday`  

---

## 🛠️ Tech Stack  
- **Python Libraries**: pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels, mlxtend  
- **Visualization**: Matplotlib, Seaborn, Power BI  
- **Machine Learning**: KMeans (clustering), Association Rule Mining, SARIMAX  

---

## 📊 Analysis Workflow  
1. **Data Preprocessing**  
   - Handle missing values, duplicates, and inconsistent date formats.  
   - Merge datasets into a unified analytical base table.  

2. **Exploratory Analysis**  
   - Visualize trends and distributions.  
   - Detect anomalies in sales.  

3. **Customer & Store Segmentation**  
   - Group stores/departments by performance using clustering.  

4. **Market Basket Analysis**  
   - Identify frequent item combinations for cross-selling.  

5. **Demand Forecasting**  
   - Apply SARIMAX for weekly sales predictions.  

---

## 📈 Results  
- Identified **anomalous sales spikes/drops**.  
- Segmented stores into **4 clusters** based on performance.  
- Extracted **frequent item associations** for better promotions.  
- Built a **SARIMAX model** for reliable weekly sales forecasting.  

---

## 📌 Future Improvements  
- Deploy forecasting model as an **API**.  
- Integrate with **real-time dashboards** in Power BI/Tableau.  
- Experiment with **Deep Learning (LSTMs, Transformers)** for demand forecasting.  

---

## 🤝 Contributing  
Contributions are welcome! Please open an issue or submit a pull request.  

---

## 📜 License  
This project is licensed under the MIT License.  

---
