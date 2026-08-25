Housing Market Trends: An Analysis of Sale Price and Features Using Tableau


tableau project link: https://public.tableau.com/app/profile/varshitha.parasa/viz/VisualizingHousingMarketTrendsAnAnalysisofSalePricesandFeaturesusingTableau_17875820173400/Dashboard1?publish=yes


Interactive Tableau Dashboard

An interactive Tableau dashboard analyzing housing market trends by examining sale prices, property features, locations, and other important housing attributes. The project is designed to help buyers, sellers, real-estate analysts, and investors understand pricing patterns and make data-driven decisions.

Housing market data contains valuable information about property prices and their characteristics, but raw datasets can be difficult to interpret. This project transforms the raw housing dataset into an interactive Tableau solution with meaningful visualizations, dashboards, and analytical insights.

Quick Links

Resource| Description
Live Dashboard| Interactive Tableau dashboard showing housing market trends
Dashboard Walkthrough| Guided explanation of the visualizations and insights
This Repository| Project source files, documentation, and cleaned dataset
Overview

The housing market is influenced by several factors such as sale price, property size, number of bedrooms, bathrooms, location, age of the property, and quality of construction.

Analyzing these factors individually can be difficult when working with raw data. This project addresses that problem by transforming the housing dataset into an interactive Tableau dashboard.

The dashboard helps users understand:

- How sale prices vary across properties
- Which property features have the greatest relationship with sale price
- How prices differ by location
- How property size affects sale price
- How bedrooms and bathrooms are related to pricing
- Which properties or locations have higher average prices
- Overall housing market trends and patterns

The complete workflow covers data cleaning, data preparation, exploratory analysis, visualization, dashboard development, and performance testing.

Key Features

- KPI Summary Panel — Displays important metrics such as Average Sale Price, Maximum Sale Price, Minimum Sale Price, and Number of Properties.

- Sale Price Distribution — Shows how housing prices are distributed across the dataset.

- Sale Price by Location — Compares average and total sale prices across different locations.

- Price vs Property Size — Visualizes the relationship between property area and sale price.

- Bedrooms and Bathrooms Analysis — Examines how the number of bedrooms and bathrooms affects property prices.

- Property Feature Comparison — Compares sale prices based on important property characteristics.

- Price Trend Analysis — Identifies changes in housing prices over time when date/year information is available.

- Interactive Filters — Allows users to filter the dashboard by location, property type, bedrooms, bathrooms, and other available features.

- Multiple Dashboards — Provides different views for buyers, analysts, and investors.

- Guided Story — Presents the major findings of the housing market analysis in a simple sequence.

Who This Is For

Persona| Question They Need Answered| How the Dashboard Helps
Home Buyer| What type of property can I get within my preferred price range?| Sale Price Distribution, Location Analysis, Property Feature Comparison
Real-Estate Analyst| Which features have the strongest relationship with sale price?| Price vs Size, Bedrooms/Bathrooms Analysis, Feature Comparison
Investor| Which locations and property types show better pricing opportunities?| Location Comparison, Average Sale Price, Price Trends
Home Seller| What factors influence the selling price of my property?| Feature Analysis, Comparable Price Analysis, Location Trends


Technology Stack

Layer| Technology
Data Source| Housing Market Dataset / CSV
Data Cleaning| Python 3.x, Pandas
Data Analysis| Python, Pandas
Visualization & Dashboards| Tableau Desktop / Tableau Public
Charts| Tableau Visualizations
Data Storage| CSV / Excel
Publishing| Tableau Public
Version Control| GitHub

Data Preparation

The raw housing dataset was prepared and cleaned before connecting it to Tableau.

Data Preparation Steps

1. Removed duplicate records and unnecessary blank rows.

2. Handled missing or incomplete values in important fields.

3. Standardized column names and categorical values.

4. Converted sale price and numerical property features into appropriate numerical formats.

5. Checked important housing attributes such as:
   
   - Sale Price
   - Property Area
   - Bedrooms
   - Bathrooms
   - Location
   - Property Type
   - Year Built / Sale Year, if available

6. Created calculated fields where required for Tableau analysis.

7. Checked for unusual or extreme values that could affect visualizations.

8. Prepared the cleaned dataset for Tableau.

9. Connected the cleaned dataset to Tableau and developed interactive dashboards.

Important Calculated Measures

The following measures can be used in Tableau to support the analysis:

Average Sale Price

Average selling price of properties in the selected dataset or filter.

Price per Area

Price per Area = Sale Price ÷ Property Area

This helps compare properties of different sizes.

Property Count

Number of properties available in the dataset.

Average Property Size

Average area of the properties selected by the user.

These calculated measures help users compare properties more effectively.

Dashboard Design

1. Market Overview Dashboard

Provides a high-level summary of the housing market.

KPIs

- Total Properties
- Average Sale Price
- Maximum Sale Price
- Minimum Sale Price
- Average Property Area

Visualizations

- Sale Price Distribution
- Average Sale Price by Location
- Property Count by Type
- Price vs Property Area

2. Property Features Dashboard

Focuses on the relationship between property characteristics and sale prices.

Visualizations

- Sale Price vs Property Area
- Sale Price by Number of Bedrooms
- Sale Price by Number of Bathrooms
- Sale Price by Property Type
- Feature-wise Average Sale Price

3. Location Analysis Dashboard

Helps understand geographical differences in housing prices.

Visualizations

- Average Sale Price by Location
- Property Count by Location
- Highest-Priced Locations
- Lowest-Priced Locations
- Location-wise Property Feature Comparison

4. Buyer / Investor Dashboard

Provides an interactive view for decision-making.

Filters

- Location
- Price Range
- Property Type
- Bedrooms
- Bathrooms
- Property Area
- Year, if available

Users can apply filters to identify properties that match their requirements.

Business Questions Answered

The dashboard is designed to answer the following questions:

1. What is the average sale price of houses?

2. Which locations have the highest average sale prices?

3. Which locations have the lowest average sale prices?

4. How does property size affect sale price?

5. How does the number of bedrooms influence sale price?

6. How does the number of bathrooms influence sale price?

7. Which property types have the highest average prices?

8. What is the distribution of housing sale prices?

9. Which housing features are most strongly associated with higher sale prices?

10. How does the housing market vary across different locations?

11. What properties fall within a selected price range?

12. What insights can buyers and investors obtain from the housing market data?

Repository Structure

All project deliverables are organized according to the project development phases.

document/
│
├── 1. Ideation Phase/
│
├── 2. Requirement Analysis/
│
├── 3. Project Design Phase/
│
├── 4. Project Planning Phase/
│
├── 5. Performance Testing/
│
├── 6. Documentation and Demonstration/
│
└── 7. Project Development Phase/

Other Project Files

Housing Market Trends Analysis.twb

Tableau workbook containing the dashboards and visualizations.

housing_market_cleaned.csv

Cleaned dataset used for Tableau analysis.

Project Workflow

The project follows a complete data analytics workflow:

Raw Housing Data

↓

Data Cleaning

↓

Data Preparation

↓

Exploratory Data Analysis

↓

Tableau Visualization

↓

Interactive Dashboard Development

↓

Dashboard Testing

↓

Insights and Conclusions

Expected Insights

The project helps identify important patterns in the housing market, including:

- Properties with larger areas may have different pricing patterns compared with smaller properties.
- Sale prices can vary significantly between locations.
- The number of bedrooms and bathrooms can be associated with differences in property prices.
- Certain property types may have higher average sale prices.
- Price-per-area analysis can provide a more meaningful comparison between properties of different sizes.
- Interactive filtering allows users to explore specific market segments.

Project Outcome

The final outcome is an interactive Tableau-based housing market analysis dashboard that converts raw housing data into easy-to-understand visual insights.

The dashboard provides a centralized platform for analyzing sale price, property size, location, bedrooms, bathrooms, property type, and other available features.

This solution can support:

- Home buyers in comparing properties
- Sellers in understanding pricing factors
- Real-estate analysts in identifying market patterns
- Investors in exploring attractive locations and property segments

The project demonstrates how data cleaning, analysis, Tableau visualization, and interactive dashboards can be combined to support data-driven housing market decisions.
