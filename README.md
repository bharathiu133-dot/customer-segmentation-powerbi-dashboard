# Customer Segmentation & Behavioral Analytics Dashboard

**Thiranex Internship Project — Data Analytics & Business Intelligence**

---

## 📌 Project Overview
This project performs **customer segmentation and behavioral analysis** on mall retail customers using **Microsoft Power BI**. By combining demographic attributes (**Gender**, **Age**) with financial and behavioral metrics (**Annual Income**, **Spending Score**), the dashboard uncovers distinct customer personas and provides actionable recommendations for targeted marketing, customer retention, and revenue growth.

---

## 📊 Dataset Description
* **Dataset:** Mall Customers Segmentation Dataset (`Mall_Customers.csv`)
* **Total Records:** 200 customers
* **Core Attributes:**
  * `CustomerID`: Unique customer identifier
  * `Gender`: Customer gender (standardized from `Genre`)
  * `Age`: Customer age in years (Range: 18–70)
  * `Annual Income (k$)`: Annual income in thousands of dollars (Range: $15k–$137k)
  * `Spending Score (1-100)`: Mall-assigned score based on customer behavior and spending nature

---

## 🛠️ Data Preparation & DAX Modeling
1. **Data Cleaning:** Verified zero missing values and zero duplicate records; standardized column naming (`Genre` → `Gender`) and verified numeric data types in Power Query.
2. **Feature Engineering (Custom DAX Columns):**
   * **`Age Group`:** Categorized customers into four demographic brackets — `18-25 (Gen Z)`, `26-35 (Young Adults)`, `36-50 (Mid-Career)`, and `51+ (Seniors)`.
   * **`Customer Segment`:** Segmented customers into five behavioral clusters based on Annual Income (`k$`) and Spending Score (`1-100`).

```DAX
Customer Segment = 
VAR Inc = 'Mall_Customers'[Annual Income (k$)]
VAR Spend = 'Mall_Customers'[Spending Score (1-100)]
RETURN
SWITCH(
    TRUE(),
    Inc >= 70 && Spend >= 60, "1. VIP Champions (High Income, High Spend)",
    Inc >= 70 && Spend < 40,  "2. Careful High Earners (High Income, Low Spend)",
    Inc < 40  && Spend >= 60, "3. Impulsive / Trend Buyers (Low Income, High Spend)",
    Inc < 40  && Spend < 40,  "4. Budget / Sensible Shoppers (Low Income, Low Spend)",
    "5. Standard / Mid-Tier Customers"
)
