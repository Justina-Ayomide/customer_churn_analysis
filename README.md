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



### Customer Churn Analysis**

**Overview**
A data analysis project investigating customer churn patterns for a subscription-based business. The goal was to identify the key drivers of churn, quantify revenue at risk, and provide actionable recommendations to improve customer retention.

**Tools Used**
- **Excel** — Data cleaning, formatting, and preparation
- **MySQL** — Exploratory data analysis, segmentation, and business insight queries
- **Power BI** — interactive 3-page dashboard, DAX measures and weighted risk modelling

**Dataset**
- 15,000 customer records
- 21 features covering demographics, billing, behaviour, and satisfaction
- Synthetic dataset modelled on real SaaS customer behaviour patterns

**Process**
1. **Data Cleaning** — handled missing values, fixed data types, standardised categorical columns in Excel
2. **Database Setup** — imported cleaned dataset into MySQL, validated all 15,000 rows loaded correctly
3. **Exploratory Data Analysis** — profiled distributions, averages, and segment breakdowns
4. **Churn Segmentation** — identified highest risk customer groups across multiple dimensions
5. **Business Insight Queries** — quantified revenue impact and identified at-risk customers still active

### Key Findings**
**Metric Result**
1. Total customers analysed           - 15000
2. Overall churn rate                 - 31.9%
3. Total churned customers            - 4,783
4. Monthly revenue lost to churn      - $257,661
5. Estimated annual revenue lost      - $3.09 Million
6. Total lifetime revenue lost        - $3.3 Millon
7. Monthly revenue at risk            - $263K
8. Annual revenue at risk             - $3.2 Millon
9. New customer churn (0-6 months)    - 55%
10. Loyal customer churn (25+ months) - 23% 

 **Churn by Contract Type**
1.  Monthly                           -  47.7%
2.  Yearly                            -  19.7%

Monthly contract customers churn at nearly 3x the rate of yearly customers and stay 6.7 months less on average.

**Churn by Subscription Plan**
1. Basic                              -  35.7%
2. Standard                           -  32.6%
3. Premium                            -  20.3%

Premium customers are the most loyal with the highest average satisfaction score of 3.51.

**Churn by Satisfaction Score**
1. 1 star ⭐                          -  79.5%
2. 2 stars ⭐                         -  72.8%
3. 3 stars ⭐                         -  39.3% .
4. 4 stars ⭐                         -  7.9%
5. 5 stars ⭐                         -  5.9%

Customers scoring 1 or 2 churn at 70–80%. The jump from score 3 to score 4 is the critical threshold — churn drops from 39% to just 8%.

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

   
