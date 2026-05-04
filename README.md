# 🩺 US County Health Insights Dashboard

## 📊 Project Overview

This project presents an interactive Power BI dashboard designed to analyze and visualize health-related metrics across U.S. counties and states. The dashboard enables users to explore trends over time, compare regional performance, and identify top and bottom-performing states based on various health indicators.

The goal of this project is to transform raw county-level health data into meaningful insights using data modeling, DAX, and interactive visualizations.

---

## 📸 Dashboard Preview

![Dashboard] <img width="1117" height="680" alt="US-County-Health-Dashboard" src="https://github.com/user-attachments/assets/51a1bb58-b5d4-4182-abc2-a02f27410c2f" />

## 🎯 Objectives

* Analyze health metrics across U.S. counties and states
* Identify trends over time
* Compare top and bottom performing regions
* Enable dynamic filtering using interactive slicers
* Build a scalable and optimized data model (Star Schema)

---

## 📁 Dataset Description

The dataset contains county-level health metrics with the following key attributes:

* **Geography**: State, County, FIPS Code
* **Time**: Data Release Year, Year Span
* **Metrics**:

  * Measure Name (e.g., crime rate, obesity rate)
  * Raw Value (primary KPI)
  * Numerator / Denominator

After data cleaning:

* ~145,000 rows retained
* Removed null and invalid values
* Focused on reliable, analysis-ready data

---

## 🛠️ Data Preparation & Cleaning

Data transformation was performed using **Power Query**:

* Removed national-level (US) aggregates
* Handled missing values:

  * Removed rows with null *Raw Value* and *Year*
* Corrected data types
* Created a clean **Year column**
* Removed unnecessary columns for performance optimization

---

## 🧠 Data Modeling (Star Schema)

A **star schema** was implemented for better performance and scalability:

### 🔹 Fact Table

* `Fact_HealthData`

  * Raw Value
  * Numerator
  * Denominator
  * Foreign Keys (Location, Measure, Year)

### 🔹 Dimension Tables

* `Dim_Location` → State, County, FIPS
* `Dim_Measure` → Measure Name
* `Dim_Year` → Year

### 🔗 Relationships

* One-to-many relationships between dimensions and fact table
* Single-direction filtering for optimal performance

---

## 📐 Key Measures (DAX)

### Total Raw Value

```DAX
Total Raw Value = SUM('County_Health_Rankings'[Raw value])
```

This measure is used across all visuals as the primary KPI.

---

## 📊 Dashboard Features

### 🩺 KPI Card

* Displays total aggregated health metric
* Updates dynamically with slicers

---

### 📅 Slicers (Filters)

* Year
* Measure
* State

Enables dynamic and interactive analysis across all visuals.

---

### 📈 Trend Analysis

* Line chart showing changes in health metrics over time
* Helps identify patterns and anomalies

---

### 🗺️ Geographic Analysis

* Filled map displaying state-level distribution
* Highlights regional differences in health outcomes

---

### 🏆 Top 10 States

* Identifies the highest-performing states based on the selected metric
* Uses Top N filtering

---

### 📉 Bottom 10 States

* Highlights the lowest-performing states
* Enables comparative analysis

---

## 🔍 Key Insights

* Certain states (e.g., Texas, Georgia) consistently rank among the highest in selected metrics
* Smaller states (e.g., Maine, Vermont) tend to appear in lower ranges
* A noticeable drop in 2014 suggests potential data incompleteness
* Geographic clustering indicates regional disparities in health outcomes

---

## 🎨 Design & UX Considerations

* Clean and structured layout
* Consistent use of icons and titles
* Logical flow: Filters → KPI → Trends → Map → Rankings
* Interactive slicers for better user experience

---

## ⚙️ Tools & Technologies

* **Power BI Desktop**
* **Power Query** (Data Transformation)
* **DAX** (Data Analysis Expressions)
* Data Modeling (Star Schema Design)

---

## 🚀 How to Use

1. Open the `.pbix` file in Power BI Desktop
2. Use slicers to filter:

   * Year 📅
   * Measure 🧪
   * State 🏙️
3. Explore:

   * Trends over time
   * Geographic distribution
   * Top and bottom performing states

---

## 📌 Future Enhancements

* Add Year-over-Year (YoY) analysis
* Implement drill-through (State → County level)
* Add tooltip pages for detailed insights
* Integrate additional datasets for deeper analysis

---

## 📎 Project File

* `County_Health_Dashboard.pbix`

---

## 🙌 Conclusion

This project demonstrates the end-to-end development of a Power BI dashboard, including data cleaning, modeling, DAX calculations, and interactive visualization design. It highlights the ability to turn raw data into actionable insights and build user-friendly analytical tools.

---
## 👤 Author

**Raju Kumar S**
📊 Data Analyst | Power BI Enthusiast

* 🔗 LinkedIn: https://linkedin.com/in/rajukumarsahani
