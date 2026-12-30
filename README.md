## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Analytical Questions](#4-analytical-questions)
5. [Dataset Overview](#5-dataset-overview)
6. [Data Preparation and Quality Assessment](#6-data-preparation-and-quality-assessment)
7. [Tools and Technologies](#7-tools-and-technologies)
8. [SQL Analysis and Methodology](#8-sql-analysis-and-methodology)
9. [Power BI Dashboard](#9-power-bi-dashboard)
10. [Key Findings](#10-key-findings)
11. [Business Recommendations](#11-business-recommendations)
12. [Project Limitations](#12-project-limitations)
13. [Conclusion](#13-conclusion)
14. [Project Structure and Repository Navigation](#14-project-structure-and-repository-navigation)
15. [Author](#15-author)

## 1. Executive Summary

This project analyses customer churn patterns within a subscription-based business using **15,000 customer records and 21 features** covering customer demographics, billing information, subscription behaviour, and satisfaction.

The analysis identified an overall customer churn rate of **31.9%**, representing **4,783 customers lost**. This customer attrition resulted in an estimated **$3.09 million in annual revenue loss**, with an additional **$3.2 million in annual revenue currently at risk** among existing customers.

Using Microsoft Excel, MySQL, and Power BI, the project followed an end-to-end data analytics process involving data cleaning, database preparation, exploratory data analysis, customer segmentation, revenue analysis, and interactive dashboard development.

The analysis revealed several important patterns:

- **Contract Type:** Monthly-contract customers recorded a churn rate of 47.7%, compared with 19.7% for yearly-contract customers.
- **Customer Satisfaction:** Customers with satisfaction scores of 1 and 2 recorded churn rates of 79.5% and 72.8%, respectively.
- **Customer Tenure:** New customers within their first 0–6 months recorded a churn rate of 55%, compared with 23% among customers with 25+ months of tenure.
- **Subscription Plan:** Basic-plan customers recorded the highest churn rate at 35.7%, while Premium customers recorded the lowest at 20.3%.

These findings highlight customer satisfaction, contract type, subscription plans, and early customer experience as important areas for further retention investigation.

The project concludes with data-driven recommendations, including promoting annual subscriptions, strengthening customer onboarding, prioritising dissatisfied customers for retention interventions, and monitoring inactive customers.

**The overall goal is to demonstrate how customer analytics can help subscription-based businesses understand churn behaviour, quantify revenue exposure, and make more informed customer retention decisions.**

## 2. Business Problem

Customer churn is a major challenge for subscription-based businesses because losing existing customers directly affects recurring revenue, customer lifetime value, and long-term business growth.

When customers discontinue their subscriptions, businesses lose future revenue and may need to spend additional resources acquiring new customers to replace those who leave.

The dataset used in this project contains **15,000 customer records**, with **4,783 customers recorded as churned**, representing an overall churn rate of **31.9%**.

However, knowing the overall churn rate alone does not explain why customers leave, which customer segments are most affected, or how much revenue is lost through customer departures.

The business therefore needs to understand how churn varies across contract types, subscription plans, customer tenure, satisfaction levels, billing patterns, and customer behaviour.

Another important concern is identifying existing customers who have not yet churned but demonstrate characteristics associated with higher churn risk. These customers represent potential future revenue losses if appropriate retention measures are not considered.

This project uses Excel, MySQL, and Power BI to investigate customer churn patterns, quantify the associated revenue impact, identify vulnerable customer segments, and provide actionable recommendations to support customer retention and recurring revenue stability.

## 3. Project Objectives

The primary objective of this project is to analyse customer churn patterns within a subscription-based business, identify customer segments with higher churn rates, quantify revenue losses, and provide data-driven recommendations to improve customer retention.

The specific objectives are to:

1. **Measure Customer Churn:** Calculate the total number and percentage of customers who discontinued their subscriptions.

2. **Quantify Revenue Impact:** Estimate the monthly revenue lost, annual revenue lost, and potential revenue at risk due to customer churn.

3. **Analyse Contract Performance:** Compare churn rates across monthly and yearly contract customers to identify differences in customer retention.

4. **Evaluate Subscription Plans:** Investigate churn patterns across Basic, Standard, and Premium subscription plans.

5. **Examine Customer Satisfaction:** Assess how satisfaction scores relate to customer churn rates.

6. **Analyse Customer Tenure:** Compare churn patterns between new customers and long-standing customers.

7. **Identify At-Risk Customers:** Use customer satisfaction and login inactivity to classify existing customers into different churn-risk categories.

8. **Develop Interactive Dashboards:** Present customer churn metrics, segmentation results, and business insights through Power BI visualisations.

9. **Provide Business Recommendations:** Translate analytical findings into practical retention strategies aimed at reducing customer churn and protecting recurring revenue.

## 4. Analytical Questions

The project was guided by the following business and analytical questions:

1. How many customers are included in the dataset?
2. How many customers have churned, and what is the overall churn rate?
3. How much monthly and annual revenue has been lost due to customer churn?
4. How much potential monthly and annual revenue is currently at risk?
5. Which contract type has the highest customer churn rate?
6. How does customer churn vary across Basic, Standard, and Premium subscription plans?
7. How does customer satisfaction relate to churn rates?
8. Which satisfaction score category records the highest churn rate?
9. How does customer tenure influence observed churn patterns?
10. How do new customers compare with long-standing customers in terms of churn?
11. Which existing customers demonstrate higher churn risk based on satisfaction scores and login inactivity?
12. How does customer retention differ across subscription segments?
13. Which customer segments should the business prioritise for retention interventions?
14. What actionable strategies could help reduce customer churn and protect recurring revenue?

## 5. Dataset Overview

The project uses a **synthetic customer behaviour dataset modelled on real-world subscription-based SaaS business patterns**.

The dataset contains 15,000 customer records and 21 features covering customer demographics, subscription details, billing information, customer behaviour, and satisfaction. It was used to investigate customer churn patterns, evaluate revenue impact, and identify customer segments with higher churn risk.

### 5.1 Dataset Summary

| Attribute | Description |
|---|---|
| Dataset Name | Customer Behaviour Dataset |
| Industry | Subscription-Based Business / SaaS |
| Total Records | 15,000 Customers |
| Total Features | 21 |
| Data Type | Synthetic Dataset |
| Data Structure | Customer-Level Records |
| Target Variable | Churn |
| Primary Focus | Customer Churn and Revenue Analysis |

### 5.2 Dataset Categories

The dataset contains information across the following analytical categories:

| Category | Description |
|---|---|
| Customer Demographics | Customer background and demographic information. |
| Subscription Information | Contract types and subscription plans. |
| Billing Information | Monthly charges and revenue-related information. |
| Customer Behaviour | Customer activity and login behaviour. |
| Customer Satisfaction | Customer satisfaction scores ranging from 1 to 5. |
| Customer Churn | Indicates whether a customer discontinued their subscription. |

### 5.3 Key Analytical Variables

The following variables were particularly important in the analysis:

| Variable | Analytical Purpose |
|---|---|
| `Customer_Id` | Identifies individual customer records. |
| `Churn` | Identifies customers who discontinued their subscriptions. |
| `Contract_Type` | Supports comparison of churn across monthly and yearly contracts. |
| `Subscription_Plan` | Enables comparison across Basic, Standard, and Premium plans. |
| `Monthly_Charges` | Supports revenue loss and revenue-at-risk calculations. |
| `Satisfaction_Score` | Helps examine the relationship between customer satisfaction and churn. |
| `Last_Login_Days_Ago` | Measures customer inactivity and supports churn-risk classification. |

### 5.4 Target Variable

The primary outcome variable is `Churn`, which indicates whether a customer has discontinued their subscription.

The analysis recorded:

- **15,000** total customer records.
- **4,783** customers who churned.
- **10,217** customers who remained.
- **31.9%** overall churn rate.

This dataset provided the foundation for customer segmentation, churn analysis, revenue calculations, and the development of the Power BI dashboards.

## 6. Data Preparation and Quality Assessment

Before conducting the analysis, the customer dataset was prepared in Microsoft Excel to improve data consistency, accuracy, and suitability for database analysis.

The preparation process focused on handling missing values, correcting data types, standardising categorical variables, and validating the dataset before importing it into MySQL.

### 6.1 Data Cleaning

The following cleaning activities were performed:

| Cleaning Activity | Description |
|---|---|
| Missing Values | Checked and handled missing values to improve dataset completeness. |
| Data Type Correction | Reviewed and corrected column data types to ensure values were stored appropriately. |
| Categorical Standardisation | Standardised categorical values to maintain consistency across customer segments. |
| Data Formatting | Reviewed data formatting to ensure consistency and readability. |

### 6.2 Data Validation

After cleaning, validation checks were performed to confirm that the dataset was suitable for analysis.

The validation process included:

- Checking the completeness of customer records.
- Reviewing column data types.
- Confirming consistency across categorical variables.
- Verifying the total number of records after preparation.
- Confirming that all **15,000 customer records** were successfully imported into MySQL.

### 6.3 Database Preparation

Following data cleaning and validation:

1. The prepared dataset was saved in CSV format.
2. A MySQL database was created for the project.
3. The cleaned CSV file was imported into MySQL.
4. The imported records were checked to confirm that all 15,000 customer records were loaded successfully.
5. The imported table was used for exploratory data analysis and customer segmentation.

### 6.4 Data Quality Outcome

The preparation and validation process ensured that the dataset was ready for subsequent SQL analysis and Power BI reporting.

The successful import of all 15,000 customer records provided the working dataset for investigating churn patterns, customer behaviour, subscription performance, and revenue exposure.

## 7. Tools and Technologies

The project used Excel, MySQL, SQL, and Power BI to prepare the dataset, analyse customer churn, identify high-risk customer segments, and communicate findings through an interactive dashboard.

### 7.1 Microsoft Excel
**Purpose: Data Cleaning and Preparation**

Excel was used to prepare the raw customer dataset before database import.

Key activities:
- Handled missing values.
- Corrected data types.
- Standardised categorical columns.
- Reviewed data formatting and consistency.
- Prepared the cleaned dataset for MySQL import.

### 7.2 MySQL
**Purpose: Database Management and Data Analysis**

MySQL was used to store the cleaned dataset and perform exploratory analysis.

Key activities:
- Created the project database and customer table.
- Imported the cleaned dataset.
- Validated that all 15,000 customer records were loaded.
- Explored customer distributions and churn patterns.
- Analysed churn across contract types, subscription plans, and other customer segments.
- Developed business insight queries to quantify revenue loss and identify active customers with churn-risk characteristics.

### 7.3 SQL
**Purpose: Querying and Analytical Investigation**

SQL was used within MySQL to retrieve, aggregate, segment, and analyse customer data.

It supported the investigation of:
- Overall customer churn.
- Churn rates across customer segments.
- Revenue lost through customer churn.
- Revenue at risk among existing customers.
- Customer behaviour and satisfaction patterns.

### 7.4 Microsoft Power BI
**Purpose: Data Visualisation and Business Intelligence**

Power BI was used to build an interactive dashboard presenting the project's findings.

Key activities:
- Created a three-page dashboard:
  1. Overview
  2. Customer Segmentation
  3. Business Insights
- Developed DAX measures to calculate churn rate and revenue metrics.
- Created a weighted churn-risk model using customer satisfaction and login inactivity.
- Presented customer segments, revenue impact, and churn patterns through interactive visuals.

### 7.5 DAX
**Purpose: Measures and Risk Modelling**

DAX was used in Power BI to create calculated measures and customer risk classifications.

Key calculations included:
- Churn Rate
- Revenue Lost
- Churn Risk
- Revenue at Risk
- Annual Revenue at Risk

The risk model assigned different weights to Low, Medium, and High-risk customers to estimate revenue at risk.

### 7.6 Technology Summary

| Tool / Technology | Role in the Project |
|---|---|
| Microsoft Excel | Data cleaning and preparation |
| MySQL | Database storage and exploratory analysis |
| SQL | Data querying, aggregation, and segmentation |
| Microsoft Power BI | Interactive dashboard development |
| DAX | Measures and weighted churn-risk modelling |

## 8. SQL Analysis and Methodology

MySQL was used to analyse customer behaviour, measure churn, investigate customer segments, and evaluate the revenue impact of customer loss.

The analysis involved creating a database, defining the customer table, validating the imported records, and writing SQL queries to answer the project's analytical questions.

### 8.1 Database Creation and Table Structure

A database named `user_behaviour_analysis` was created to store the customer dataset.

```sql
CREATE DATABASE user_behaviour_analysis;

USE user_behaviour_analysis;
```

A table named `customer_behaviour` was created with 21 columns covering customer demographics, subscription information, billing, usage behaviour, satisfaction, and churn.

The `customer_id` column was defined as the primary key to uniquely identify customer records.

### 8.2 Data Validation and Preparation

Before conducting the analysis, SQL queries were used to inspect the database and validate the imported dataset.

The following checks were performed:

- Confirmed the active database using `SELECT DATABASE()`.
- Checked the available tables using `SHOW TABLES`.
- Inspected the table structure using `DESCRIBE`.
- Retrieved sample signup dates to inspect the imported values.
- Counted the total customer records using `COUNT(*)`.

The `signup_date` column was initially defined as `VARCHAR` and subsequently converted to the `DATE` data type.

```sql
ALTER TABLE customer_behaviour
MODIFY COLUMN signup_date DATE;
```

The total number of records was checked using:

```sql
SELECT COUNT(*) AS customer_Total_number
FROM customer_behaviour;
```

### 8.3 Overall Customer Churn Analysis

The first analytical query established the overall customer position by calculating:

- Total customers.
- Total churned customers.
- Total retained customers.
- Overall churn rate.
- Average monthly charges.
- Average customer tenure.
- Average satisfaction score.

```sql
SELECT
    COUNT(*) AS total_customers,
    SUM(churn) AS total_churned,
    COUNT(*) - SUM(churn) AS total_retained,
    ROUND(SUM(churn) / COUNT(*) * 100, 1) AS churn_rate_pct,
    ROUND(AVG(monthly_charges), 2) AS avg_monthly_charge,
    ROUND(AVG(tenure_months), 1) AS avg_tenure_months,
    ROUND(AVG(satisfaction_score), 2) AS avg_satisfaction_score
FROM customer_behaviour;
```

**Project results:**

| Metric | Result |
|---|---:|
| Total Customers | 15,000 |
| Churned Customers | 4,783 |
| Retained Customers | 10,217 |
| Overall Churn Rate | 31.9% |

### 8.4 Churn Analysis by Subscription Type

The next query investigated churn across the different subscription plans.

The analysis grouped customers by `subscription_type` and calculated the number of customers, churned customers, retained customers, churn rate, and average satisfaction score.

```sql
SELECT
    subscription_type,
    COUNT(*) AS total_customers,
    SUM(churn) AS churned,
    COUNT(*) - SUM(churn) AS retained,
    ROUND(SUM(churn) / COUNT(*) * 100, 1) AS churn_rate_pct,
    ROUND(AVG(satisfaction_score), 2) AS avg_satisfaction
FROM customer_behaviour
GROUP BY subscription_type
ORDER BY churn_rate_pct DESC;
```

**Key findings:**

| Subscription Plan | Churn Rate |
|---|---:|
| Basic | 35.7% |
| Standard | 32.6% |
| Premium | 20.3% |

The Basic subscription plan recorded the highest churn rate, while Premium recorded the lowest.

### 8.5 Churn Analysis by Contract Type

This query examined how customer churn differed between contract types.

Customers were grouped by `contract_type`, with churn rate and average tenure calculated for each group.

```sql
SELECT
    contract_type,
    COUNT(*) AS total_customers,
    SUM(churn) AS churned,
    COUNT(*) - SUM(churn) AS retained,
    ROUND(SUM(churn) / COUNT(*) * 100, 1) AS churn_rate_pct,
    ROUND(AVG(tenure_months), 1) AS avg_tenure_months
FROM customer_behaviour
GROUP BY contract_type
ORDER BY churn_rate_pct DESC;
```

**Key findings:**

| Contract Type | Churn Rate |
|---|---:|
| Monthly | 47.7% |
| Yearly | 19.7% |

Monthly-contract customers recorded a considerably higher churn rate than yearly-contract customers.

### 8.6 Churn Analysis by Satisfaction Score

Customer satisfaction was investigated to understand how satisfaction levels related to churn.

The query grouped customers by `satisfaction_score` and calculated the total customer count, number of churned customers, and churn rate for each score.

```sql
SELECT
    satisfaction_score,
    COUNT(*) AS total_customers,
    SUM(churn) AS churned,
    ROUND(SUM(churn) / COUNT(*) * 100, 1) AS churn_rate_pct
FROM customer_behaviour
GROUP BY satisfaction_score
ORDER BY satisfaction_score ASC;
```

**Key findings:**

| Satisfaction Score | Churn Rate |
|---|---:|
| 1 Star | 79.5% |
| 2 Stars | 72.8% |
| 3 Stars | 39.3% |
| 4 Stars | 7.9% |
| 5 Stars | 5.9% |

The results showed substantially higher churn among customers with lower satisfaction scores.

### 8.7 Revenue Impact Analysis

A revenue impact query was developed to examine the monthly revenue associated with the customer base and the revenue attributable to customers who had churned.

The query calculated:
- Total monthly revenue.
- Revenue lost to churn.
- Percentage of monthly revenue attributable to churned customers.

```sql
SELECT
    ROUND(SUM(monthly_charges), 2) AS total_monthly_revenue,
    ROUND(SUM(CASE WHEN churn = 1
        THEN monthly_charges ELSE 0 END), 2) AS revenue_lost_to_churn,
    ROUND(SUM(CASE WHEN churn = 1
        THEN monthly_charges ELSE 0 END)
        / SUM(monthly_charges) * 100, 1) AS pct_revenue_at_risk
FROM customer_behaviour;
```

This analysis helped quantify the financial impact of customer churn using monthly customer charges.

### 8.8 Identification of High-Risk Active Customers

A targeted query was used to identify active customers displaying multiple churn-risk characteristics.

The query filtered customers based on the following conditions:

- Customer had not churned (`churn = 0`).
- Satisfaction score was 2 or below.
- Last login was at least 30 days ago.
- Contract type was Monthly.

The results were ordered by monthly charges in descending order to prioritise customers with higher monthly charges.

```sql
SELECT
    customer_id,
    subscription_type,
    contract_type,
    satisfaction_score,
    last_login_days_ago,
    monthly_charges,
    number_of_support_tickets
FROM customer_behaviour
WHERE churn = 0
    AND satisfaction_score <= 2
    AND last_login_days_ago >= 30
    AND contract_type = 'Monthly'
ORDER BY monthly_charges DESC
LIMIT 10;
```

This query returned the top 10 active customers matching the selected risk conditions.

It provided a practical way to identify customers who could be prioritised for retention interventions before they churned.

### 8.9 Summary of SQL Analysis

The SQL analysis covered the following areas:

| Analysis Area | SQL Techniques Used | Purpose |
|---|---|---|
| Database Setup | `CREATE DATABASE`, `USE` | Database creation and selection |
| Table Creation | `CREATE TABLE`, data types, primary key | Defining the customer data structure |
| Data Validation | `SELECT`, `COUNT()`, `SHOW TABLES`, `DESCRIBE` | Inspecting and validating imported data |
| Date Preparation | `ALTER TABLE`, `MODIFY COLUMN` | Converting signup dates to the DATE data type |
| Overall Churn | `COUNT()`, `SUM()`, `AVG()`, `ROUND()` | Measuring overall customer churn |
| Subscription Analysis | `GROUP BY`, `ORDER BY` | Comparing churn across subscription plans |
| Contract Analysis | `GROUP BY`, `AVG()` | Comparing churn and tenure by contract type |
| Satisfaction Analysis | `GROUP BY`, `ORDER BY` | Examining churn across satisfaction scores |
| Revenue Analysis | `CASE WHEN`, `SUM()`, `ROUND()` | Calculating revenue associated with churn |
| High-Risk Customer Identification | `WHERE`, multiple conditions, `ORDER BY`, `LIMIT` | Identifying active customers matching selected risk criteria |

The SQL findings provided the analytical foundation for the Power BI dashboard and the project's business recommendations.

## 9. Power BI Dashboard

Microsoft Power BI was used to transform the results of the customer churn analysis into an interactive, three-page dashboard.

The dashboard presents customer churn patterns, subscription performance, customer satisfaction, and the financial impact of churn. It also includes a weighted risk model to estimate potential revenue exposure from active customers.

### 9.1 Dashboard Structure

The dashboard consists of three pages:

**Page 1: Overview**

The Overview page provides a high-level summary of customer behaviour and churn performance.

Key metrics presented include:
- Total Customers: 15,000
- Churned Customers: 4,783
- Retained Customers: 10,217
- Overall Churn Rate: 31.9%
- Monthly Revenue Lost: $257,661
- Annual Revenue Lost: Approximately $3.09 million

The page gives users an overview of the scale of customer churn and its financial impact.

**Page 2: Customer Segmentation**

The Customer Segmentation page examines churn across different customer groups.

The analysis focuses on:
- Churn by subscription plan.
- Churn by contract type.
- Churn by customer satisfaction score.
- Churn by customer tenure.

Key findings include:
- Monthly contract churn: 47.7%.
- Yearly contract churn: 19.7%.
- Basic plan churn: 35.7%.
- Premium plan churn: 20.3%.
- Customers with satisfaction scores of 1 and 2 recorded churn rates of 79.5% and 72.8%, respectively.

**Page 3: Business Insights**

The Business Insights page focuses on the financial implications of churn and the identification of customers who may require retention attention.

Key metrics include:
- Monthly Revenue at Risk: Approximately $263,000.
- Annual Revenue at Risk: Approximately $3.2 million.
- Total Lifetime Revenue Lost: $3.3 million.

The page also presents insights from the weighted churn-risk model to help identify active customers with higher potential churn risk.

### 9.2 DAX Measures and Calculations

DAX was used to create measures and calculated classifications for the dashboard.

**1. Churn Rate**

Calculates the percentage of customers who have churned.

```dax
Churn Rate =
SUM(customer_behavior[Churn])/
COUNT(customer_behavior[Customer_Id]) * 100
```

**2. Revenue Lost**

Calculates the monthly charges associated with customers who have churned.

```dax
Revenue Lost =
CALCULATE(
    SUM(customer_behavior[Monthly_Charges]),
    customer_behavior[Churn] = 1
)
```

**3. Churn Risk**

Classifies customers into High, Medium, and Low risk categories using satisfaction scores and days since their last login.

```dax
Churn Risk =
IF(
    customer_behavior[Satisfaction_Score] <= 2 &&
    customer_behavior[Last_Login_Days_Ago] > 30,
    "High",
    IF(
        customer_behavior[Satisfaction_Score] = 3 &&
        customer_behavior[Last_Login_Days_Ago] > 20,
        "Medium",
        "Low"   
      )
)
```

**4. Revenue at Risk**

Estimates potential revenue exposure by assigning different risk weights to customers based on their churn-risk classification.

```dax
Revenue at Risk =
SUMX(
    customer_behavior,
    customer_behavior[Monthly_Charges] *
    SWITCH(
        customer_behavior[Churn Risk],
        "Low", 0.2,
        "Medium", 0.5,
        "High", 0.9,
        0
    )
)
```

Risk weights applied:

| Risk Category | Weight |
|---|---:|
| Low | 20% |
| Medium | 50% |
| High | 90% |

**5. Annual Revenue at Risk**

Projects the monthly revenue-at-risk estimate over 12 months.

```dax
Annual Revenue at Risk =
[Revenue at Risk] * 12
```

### 9.3 Dashboard Outcomes

The Power BI dashboard brings the SQL findings and DAX calculations together in one interactive reporting environment.

It enables users to:
- Monitor overall customer churn performance.
- Compare churn across subscription and contract categories.
- Examine the relationship between satisfaction and churn.
- Understand the financial impact of customer loss.
- Identify active customers who may require retention attention.
- Explore estimated revenue exposure using the weighted risk model.

The dashboard provides a visual foundation for interpreting the analysis and supporting data-informed customer retention decisions.

## 10. Key Findings

The analysis of 15,000 customer records revealed several patterns affecting customer retention, subscription performance, satisfaction, and revenue.

### 10.1 Overall Customer Churn

The business recorded an overall churn rate of **31.9%**, representing 4,783 customers out of 15,000.

| Metric | Result |
|---|---:|
| Total Customers | 15,000 |
| Churned Customers | 4,783 |
| Retained Customers | 10,217 |
| Overall Churn Rate | 31.9% |

This indicates that nearly one in every three customers had discontinued their subscription.

### 10.2 Contract Type Influences Customer Retention

Customers on monthly contracts recorded significantly higher churn than customers on yearly contracts.

| Contract Type | Churn Rate |
|---|---:|
| Monthly | 47.7% |
| Yearly | 19.7% |

Monthly-contract customers churned at approximately 2.4 times the rate of yearly-contract customers.

The results highlight monthly-contract customers as an important segment for retention strategies.

### 10.3 Premium Subscribers Show Higher Retention

Churn rates differed across subscription plans.

| Subscription Plan | Churn Rate |
|---|---:|
| Basic | 35.7% |
| Standard | 32.6% |
| Premium | 20.3% |

The Basic plan recorded the highest churn rate, while Premium recorded the lowest.

Premium customers also had the highest average satisfaction score of **3.51**, suggesting a positive relationship between satisfaction and customer retention.

### 10.4 Customer Satisfaction Has a Strong Relationship with Churn

The analysis revealed a substantial difference in churn rates across satisfaction scores.

| Satisfaction Score | Churn Rate |
|---|---:|
| 1 Star | 79.5% |
| 2 Stars | 72.8% |
| 3 Stars | 39.3% |
| 4 Stars | 7.9% |
| 5 Stars | 5.9% |

Customers with satisfaction scores of 1 or 2 experienced the highest churn rates.

Churn also dropped considerably between customers scoring 3 and 4, from 39.3% to 7.9%.

This makes customer satisfaction an important area to investigate when developing retention strategies.

### 10.5 New Customers Have Higher Churn Rates

Customer tenure analysis revealed a difference in retention between newer and longer-standing customers.

| Customer Tenure | Churn Rate |
|---|---:|
| 0–6 Months | 55% |
| 25+ Months | 23% |

Customers within their first six months recorded more than twice the churn rate of customers with 25 months or more of tenure.

This highlights the importance of early customer engagement and onboarding.

### 10.6 Customer Churn Has a Significant Revenue Impact

The analysis quantified the financial impact of customer loss.

| Revenue Metric | Amount |
|---|---:|
| Monthly Revenue Lost | $257,661 |
| Estimated Annual Revenue Lost | $3.09 Million |
| Total Lifetime Revenue Lost | $3.3 Million |

The findings demonstrate that customer churn affects not only customer numbers but also recurring revenue and potential long-term business value.

### 10.7 Existing Customers Represent Additional Revenue Exposure

The weighted churn-risk model estimated potential revenue exposure among customers who had not yet churned.

| Revenue Metric | Amount |
|---|---:|
| Monthly Revenue at Risk | $263,000 |
| Annual Revenue at Risk | $3.2 Million |

This highlights the importance of identifying and engaging customers who display characteristics associated with increased churn risk before they discontinue their subscriptions.

### 10.8 Key Takeaways

The analysis identified five important areas requiring business attention:

1. **Overall retention:** 31.9% of the customer base had churned.
2. **Contract type:** Monthly-contract customers recorded substantially higher churn than yearly-contract customers.
3. **Subscription plan:** Basic subscribers had the highest churn rate.
4. **Customer satisfaction:** Customers with lower satisfaction scores had significantly higher churn rates.
5. **Early retention:** Customers within their first six months had higher churn than long-standing customers.

Together, these findings show that customer retention strategies should consider contract type, subscription plan, satisfaction, tenure, and customer engagement.











### Dashboard Overview

### Page 1 — Overview
![Overview](Customer_Churn_Overview.PNG)

### Page 2 — Customer Segmentation
![Customer Segmentation](Customer_Churn_Segmentation.PNG)

### Page 3 — Business Insights
![Business Insights](Customer_Churn_Business_Insights.PNG)

### Key DAX Measures Used in Power BI

 1. Churn Rate =

SUM(customer_behavior[Churn])/ COUNT(customer_behavior[Customer_Id]) * 100

 2. Revenue Lost to Churn

Revenue Lost =
 CALCULATE(SUM(customer_behavior[Monthly_Charges]) , customer_behavior[Churn]=1)

3. Churn Risk Classification

Churn Risk =
IF(customer_behavior[Satisfaction_Score]<=2 && customer_behavior[Last_Login_Days_Ago]>30, "High", IF(customer_behavior[Satisfaction_Score]=3 && customer_behavior[Last_Login_Days_Ago]>20, "Medium", "Low"))

4. Weighted Revenue at Risk:

Revenue at Risk =
SUMX(customer_behavior,customer_behavior[Monthly_Charges] * SWITCH(customer_behavior[Churn Risk],"Low",0.2, "Medium", 0.5, "High",0.9, 0))

5. Annual Revenue at Risk:

Annual Revenue at Risk = 
[Revenue at Risk] * 12

### Business Recommendations**
1. **Promote annual contracts** — monthly contract customers churn at 47.7% vs 19.7% for yearly. Converting them could recover significant revenue
2. **Intervene early on low satisfaction** — customers with scores of 1 and 2 at 70-80% represent the majority of churned customers. A proactive outreach programme targeting these customers could significantly reduce revenue loss
3. **Investigate Basic plan value** — Basic customers churn 15% points more than Premium. Review whether the plan offers sufficient value or whether pricing needs adjustment
4. **Flag dormant customers immediately** — customers inactive for 30+ days with satisfaction scores below 3 are at critical churn risk. These should be prioritised for immediate retention outreach.
5. **Focus on first 12 months** — new customers churn at 55%. Strong onboarding and 3-month check-ins could dramatically reduce early churn.


### Repository Structure
1. Customer_Churn_Analysis.sql        - All MySQL queries
3. Customer_Churn_Analysis.pdf        - Dashboard PDF export
4. Customer_Churn_Analysis.PNG        - 3 Project Dashboard PNG
5. README.md                          - Project documentationy

### Author
Adesoji Justina Ayomide | Data Analyst | SQL |Power BI| Excel| Nigeria | 

   
