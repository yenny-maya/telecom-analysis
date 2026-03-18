# 📊 Telecom Customer Analysis – ConnectaTel

## 📌 Project Overview
This project analyzes customer behavior and usage patterns for ConnectaTel, a telecommunications company.  
The goal is to identify customer segments, understand usage trends, detect anomalies, and generate actionable business insights.

---

## 🎯 Objectives
- Analyze customer usage behavior (messages, calls, call duration)
- Segment users by usage level and age
- Detect outliers and data quality issues
- Identify patterns between plan types (Basic vs Premium)
- Provide business recommendations based on findings

---

## 📂 Dataset
The analysis uses two main datasets:

- **users**: customer demographic and subscription information  
- **usage**: records of calls and messages  

Key variables:
- `age`
- `plan`
- `type` (call / text)
- `duration`
- `user_id`

---

## ⚙️ Data Processing
- Handling missing values (MAR analysis)
- Creation of helper variables:
  - `is_text`
  - `is_call`
- Aggregation per user:
  - total messages (`cant_mensajes`)
  - total calls (`cant_llamadas`)
  - total call minutes (`cant_minutos_llamada`)
- Merging datasets into a unified user profile

---

## 📊 Exploratory Data Analysis
- Summary statistics using `.describe()`
- Distribution analysis with histograms
- Comparison by plan using `hue='plan'`
- Identification of skewness and patterns

---

## 📦 Customer Segmentation

### 🔹 By Usage
- **Low usage**: calls < 5 and messages < 5  
- **Medium usage**: calls < 10 and messages < 10  
- **High usage**: remaining users  

### 🔹 By Age
- **Young**: < 30  
- **Adult**: < 60  
- **Senior**: ≥ 60  

---

## 🚨 Outlier Detection
- Boxplots used to identify extreme values
- IQR method applied to validate thresholds
- Outliers mainly found in:
  - call duration
  - high usage users

👉 Outliers were retained as they represent real high-value users.

---

## 📈 Key Insights
- Most users fall into the **medium usage** segment
- No major differences in number of messages or calls between plans
- Premium users show **higher call duration**
- Usage intensity (minutes) is more relevant than frequency
- Presence of heavy users (outliers) indicates valuable segments

---

## 💡 Business Recommendations
- Create targeted strategies for high-usage users (premium offers)
- Increase engagement for low-usage users
- Enhance value proposition of Premium plans
- Consider personalized or tiered plans based on usage

---

## ▶️ How to Run
1. Open the notebook in **Google Colab** or Jupyter
2. Run all cells in order
3. Ensure required libraries are installed:
   - pandas
   - numpy
   - matplotlib
   - seaborn
