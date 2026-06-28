# 🚲 Bike Buyers Sales Analysis

An Excel dashboard project analysing factors that influence bike purchase decisions across demographic and lifestyle segments, built using PivotTables, Charts, and a visual Dashboard.

## 👤 Author

**Ruth Enemali**

## 📊 Dataset

-   **Source:** Public Bike Buyers dataset
-   **Records:** 1,000 customer entries
-   **Target Variable:** Purchased Bike (Yes / No)

### Columns

| Column           | Description                      |
|------------------|----------------------------------|
| ID               | Unique customer identifier       |
| Marital Status   | Married / Single                 |
| Gender           | Male / Female                    |
| Income           | Annual income                    |
| Children         | Number of children               |
| Education        | Highest education level          |
| Occupation       | Job category                     |
| Home Owner       | Yes / No                         |
| Cars             | Number of cars owned             |
| Commute Distance | Distance to work                 |
| Region           | Europe / Pacific / North America |
| Age              | Customer age                     |
| Age Bracket      | Adolescent / Middle Age / Old    |
| Purchased Bike   | Yes / No                         |

## 📁 Workbook Structure

| Sheet             | Description                                                                                               |
|-------------------|-----------------------------------------------------------------------------------------------------------|
| **README**        | In-workbook project documentation                                                                         |
| **bike_buyers**   | Original raw data as sourced                                                                              |
| **Working sheet** | Cleaned data — expanded coded values (M→Married, F→Female, etc.) and added Age Bracket column             |
| **Pivot**         | Three PivotTables: Avg Income by Gender, Commute Distance, and Age Bracket — each with a supporting chart |
| **Dashboard**     | Visual summary dashboard combining all three charts                                                       |

## 🔍 Key Findings

-   **Income & Purchase:** Customers who bought a bike had a higher average income than non-buyers across both genders.
-   **Commute Distance:** Short-commute customers (0–1 miles) made the most purchases; purchase rates drop sharply beyond 5 miles.
-   **Age Group:** Middle Age customers dominated purchases; older customers (55+) were least likely to buy.
-   **Gender:** Male customers had slightly higher average income and purchase rates than female customers.

## 🛠️ Tools Used

-   Microsoft Excel
-   PivotTables
-   Charts (Bar & Line)
-   Dashboard layout

## 🚀 How to Use

1.  Open `Bike_Buyers_Analysis_Corrected.xlsx`
2.  Start with the **Dashboard** sheet for a high-level visual overview
3.  Explore the **Pivot** sheet to see individual charts and tables
4.  Refer to the **Working sheet** for the cleaned data underlying all analysis
5.  The **bike_buyers** sheet contains the original untouched source data

## 🏷️ Tags

`excel` `data-analysis` `bike-sales` `pivot-table` `dashboard` `portfolio-project`
