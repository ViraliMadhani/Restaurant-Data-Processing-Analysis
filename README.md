# 🍽️ Restaurant Data Processing & Analysis

A Python-based data processing and exploratory analysis project using Bangalore restaurant data from Zomato. The project transforms raw restaurant listings into a structured dataset through reusable cleaning and validation functions, then explores restaurant distribution, cuisine patterns, pricing and customer engagement to identify potential expansion opportunities.

## 🎯 Business Objective

**Where could a restaurant group consider opening its next outlet in Bangalore, and what type of restaurant might offer an opportunity?**

The analysis explores three key areas:

- **Restaurant supply:** How are restaurants distributed across Bangalore's localities?
- **Cuisine landscape:** Which cuisines have a stronger presence and customer engagement in different areas?
- **Customer engagement and pricing:** How do votes, ratings, pricing and service features vary across localities and restaurant segments?

The objective is to identify potentially attractive locations and cuisine segments for further business investigation, rather than simply rank areas by restaurant count.

## 🛠️ Tools & Technologies

- **Python** – Data processing and analysis
- **Pandas** – Data cleaning, transformation, validation and aggregation
- **NumPy** – Numerical operations and data handling
- **Matplotlib** – Data visualisation
- **Jupyter Notebook** – Analysis and documentation

## 📁 Project Structure

```text
restaurant-data-processing-analysis/
│
├── data/
│   ├── zomato_clean.csv
│   ├── by_price_band.csv
│   ├── by_locality.csv
│   ├── by_cuisine.csv
│   └── by_votes_group.csv
│
├── visualisations/
│   ├── 01_price_bands.png
│   ├── 02_localities.png
│   ├── 03_cuisines.png
│   ├── 04_online_order.png
│   ├── 05_table_booking.png
│   ├── 06_shortlist.png
│   └── 07_votes_groups.png
│
├── Zomato_Analysis.ipynb
├── Bangalore_Restaurant_Market_Analysis_Summary.pdf
└── README.md
```

## ⚙️ Data Processing & Preparation

The original dataset contained **51,717 restaurant listings across 17 columns**. However, multiple listings could represent the same restaurant because of different Zomato listing categories.

To make the data suitable for analysis, I developed reusable Python and Pandas functions to handle the cleaning and preparation process.

### Key processing steps

- **Duplicate identification and removal:** Identified repeated restaurant records using restaurant name and address, retaining the record with the highest observed vote count.
- **Data standardisation:** Standardised inconsistent values and formats across relevant columns.
- **Missing-value handling:** Examined missing values and applied appropriate handling based on the requirements of each analysis.
- **Data type conversion:** Converted the cost column into a numeric format by removing formatting characters and handling invalid values. Standardised relevant categorical and Boolean fields.
- **Data transformation:** Prepared fields such as ratings, pricing and restaurant attributes for analysis.
- **Feature engineering:** Created additional analytical categories, including price bands and vote groups, to support segment-level comparisons.

### Data validation

Validation checks were incorporated into the preparation workflow to improve data consistency and reliability.

These included:

- Checking dataset dimensions and column structures.
- Reviewing missing values and data types.
- Checking duplicate records after deduplication.
- Verifying numeric conversions and identifying invalid values.
- Reviewing category distributions and transformed fields.
- Comparing the cleaned dataset against the original to assess the impact of processing.

### Processing outcome

| Metric | Result |
|---|---:|
| Original records | 51,717 |
| Cleaned records | 12,489 |
| Original columns | 17 |
| Cleaned columns | 9 |
| Reduction in records | 75.85% |

The result was a more consistent, analysis-ready dataset containing one retained record per identified restaurant.

## 📊 Exploratory Data Analysis

After preparing the dataset, I explored restaurant supply, cuisine patterns, pricing and customer engagement across Bangalore.

### 1. Restaurant Distribution by Locality

Examined how restaurant supply varies across localities and compared restaurant concentration with customer engagement.

### 2. Cuisine Analysis

Explored cuisine representation across localities and compared customer engagement to identify cuisine segments that may warrant further investigation.

### 3. Pricing Analysis

Created price bands to understand how restaurants are distributed across different price segments and how pricing relates to customer engagement.

### 4. Customer Engagement

Analysed restaurant votes and ratings to understand engagement patterns. Used median votes alongside other measures to account for the skewed distribution of vote counts.

### 5. Online Ordering & Table Booking

Compared customer engagement across restaurants offering online ordering and table booking, including comparisons across pricing segments.

### 6. Restaurant Segmentation

Grouped restaurants into vote-based engagement categories to examine differences in pricing, ratings, cuisine variety and service features.

## 📈 Key Findings

- **Uneven restaurant distribution:** Restaurant supply varies considerably across Bangalore localities. Areas with a high restaurant count do not necessarily have equally high customer engagement.
- **Engagement concentration:** The top 10% of restaurants account for more than 71% of recorded votes, indicating that customer engagement is concentrated among a relatively small proportion of restaurants.
- **Locality-level differences:** Koramangala 5th Block had 267 restaurants and a median of 147 votes, compared with Whitefield's 886 restaurants and a median of 19 votes.
- **Cuisine opportunities:** Italian and Cafe segments showed interesting engagement patterns in selected localities, including Lavelle Road and Indiranagar.
- **Pricing patterns:** Customer engagement varied across price segments, highlighting the importance of considering pricing alongside locality and cuisine.
- **Service features:** Restaurants offering online ordering and table booking showed different engagement patterns across selected price segments.

## 💡 Business Implications

The findings provide a starting point for investigating potential restaurant expansion opportunities.

- **Locality shortlist:** Koramangala 5th Block, Indiranagar, Lavelle Road and Church Street are potential areas for further investigation.
- **Cuisine positioning:** Italian and Cafe segments, alongside selected North Indian opportunities, could be explored in relevant localities.
- **Pricing strategy:** Existing price distributions and engagement patterns can help inform initial positioning decisions.
- **Further validation:** Shortlisted opportunities should be assessed against customer demographics, competitor positioning, rental costs, operating expenses and expected profitability.

These are exploratory opportunities, not confirmed evidence of unmet demand or guaranteed commercial success.

## 📊 Project Visualisations

The following visualisations summarise the key areas explored in the analysis.

### Price Band Analysis

![Restaurant price band analysis](visualisations/01_price_bands.png)

### Locality Analysis

![Restaurant locality analysis](visualisations/02_localities.png)

### Cuisine Analysis

![Restaurant cuisine analysis](visualisations/03_cuisines.png)

### Online Ordering Analysis

![Online ordering analysis](visualisations/04_online_order.png)

### Table Booking Analysis

![Table booking analysis](visualisations/05_table_booking.png)

### Locality Shortlist

![Restaurant expansion locality shortlist](visualisations/06_shortlist.png)

### Customer Engagement Groups

![Restaurant vote group analysis](visualisations/07_votes_groups.png)

## 📄 Project Report

The accompanying PDF summary provides a concise overview of the analysis, key findings and potential business implications.

**Report:** `Bangalore_Restaurant_Market_Analysis_Summary.pdf`

## ⚠️ Limitations & Considerations

- The dataset represents Zomato listings and recorded customer interactions, not the entire Bangalore restaurant market.
- Votes are cumulative engagement indicators and should not be treated as direct measures of current customer demand.
- Higher engagement does not establish causation or guarantee commercial success.
- Restaurant expansion decisions require additional research into demographics, competition, property costs and profitability.

## 🔍 Final Takeaway

This project went beyond analysing restaurant listings. It involved transforming a large, inconsistent dataset into a structured analytical dataset through reusable data processing and validation functions, then using exploratory analysis to identify patterns that could support a real-world business decision.
