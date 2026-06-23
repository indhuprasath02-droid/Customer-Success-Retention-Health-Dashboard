Customer Success Health Dashboard
Project Overview

This project focuses on analyzing customer engagement, satisfaction, product interaction behavior, and retention trends using Microsoft Excel. The goal of the dashboard is to help the Customer Success team identify healthy, watchlist, and at-risk customers by monitoring interaction activity, satisfaction levels, product usage behavior, and retention status.

Business Problem

Customer Success teams often work with customer interaction and satisfaction data, but it is difficult to manually track which customers are highly engaged, which customers are at risk of churn, and which segments require proactive attention.
This project solves that problem by building an interactive Excel dashboard that highlights customer health, engagement behavior, and retention-related trends.

Objective

To build an interactive Excel dashboard that helps monitor:

customer engagement levels
retention behavior
satisfaction and feedback patterns
browsing vs purchase behavior
customer health status
at-risk customer segments for proactive follow-up
Dataset Details
Rows: 500
Columns: 14
Source Type: Customer experience / customer success dataset
Key Fields Used
Customer_ID
Age
Gender
Location
Num_Interactions
Feedback_Score
Products_Purchased
Products_Viewed
Time_Spent_on_Site
Satisfaction_Score
Retention_Status
Excel Workbook Structure

The workbook was built using 5 sheets:

1. Raw_Data

Contains the original dataset as uploaded.

2. Cleaned_Data

Contains the cleaned dataset along with helper columns such as:

Age Group
Interaction Level
Engagement Level
Satisfaction Status
Feedback Level
Purchase Conversion Ratio
Customer Health Score
Risk Level
At-Risk Flag
3. KPI_Calculations

Used to calculate business KPIs such as:

Total Customers
Retained Customers
Retention Rate
Average Satisfaction Score
Average Feedback Score
Average Interactions
Average Products Purchased
Average Health Score
Healthy Customers
Watchlist Customers
At-Risk Customers
4. Pivot_Tables

Created Pivot Tables for:

Retention Status by Location
Satisfaction by Gender
Interactions by Location
Products Purchased by Age Group
Health Score by Risk Level
Customer Count by Satisfaction Status
At-Risk Customers by Location
Engagement by Age Group
5. Dashboard

An interactive dashboard was created using:

KPI cards
Pivot Charts
slicers
conditional formatting
customer health and retention visuals
Data Cleaning & Feature Engineering

The dataset was cleaned and standardized in Excel by:

checking duplicates and blanks
reviewing customer IDs for uniqueness
validating numeric columns
standardizing text-based fields
removing unnecessary encoded columns from reporting
creating helper columns for segmentation and customer health analysis
Helper Columns Created
Age Group – grouped customers by age range
Interaction Level – categorized customer interaction activity
Engagement Level – based on interactions, site activity, and product interest
Satisfaction Status – grouped satisfaction into High / Medium / Low
Feedback Level – categorized feedback score quality
Purchase Conversion Ratio – compared products purchased vs viewed
Customer Health Score – combined engagement, satisfaction, and product behavior
Risk Level – Healthy / Watchlist / At Risk
At-Risk Flag – highlighted customers needing attention
KPIs Tracked
Total Customers
Retained Customers
Retention Rate
Average Satisfaction Score
Average Feedback Score
Average Number of Interactions
Average Products Purchased
Average Products Viewed
Average Time Spent on Site
Average Customer Health Score
Healthy Customers
Watchlist Customers
At-Risk Customers
Dashboard Features
Customer health monitoring
Retention and risk analysis
Customer engagement tracking
Satisfaction and feedback analysis
Purchase vs browsing behavior insights
slicer-based filtering by location, gender, risk level, and age group

Key Insights
Customers with lower satisfaction and low interaction levels showed higher churn risk.
High browsing but low purchasing behavior highlighted possible conversion opportunities.
Some locations had stronger engagement but weaker retention performance.
Customers with stronger interaction activity generally showed healthier customer scores.
Risk-level segmentation made it easier to identify customers requiring follow-up.
Tools Used
Microsoft Excel
Excel formulas
Pivot Tables
Pivot Charts
Conditional Formatting
Slicers
KPI Cards

Outcome
This project demonstrates how Excel can be used to build a practical Customer Success dashboard for monitoring engagement, retention, and customer health, making it suitable for data analyst portfolio and interview discussions.
