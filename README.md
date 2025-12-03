# Coffee Price Analysis: Commodity vs Retail Market Trends

**Author:** James Rendell  
**Course:** Unstructured Data Analytics - Final Project  
**University:** Notre Dame - Master of Business Analytics  
**Date:** December 2025

## Project Overview

This project analyzes historical coffee pricing trends comparing **wholesale commodity prices** with **retail consumer price movements** from 2010-2024. Using real market data, we examine the relationship between coffee futures markets and consumer pricing to understand market dynamics, volatility patterns, and price transmission mechanisms.

## Research Problem/Question

I feel as if every time i purchase a coffee from a café that the price seems to go up. Thus, i wanted to determine why, which lead me to answer the question of 'How do wholesale coffee commodity prices relate to consumer retail prices, and what insights can we derive about market dynamics, price volatility, and pass-through effects?'

## Data Sources

### 1. Historical Coffee Commodity Prices
- **File:** `coffee-prices-historical-data.csv.xls`
- **Period:** August 1973 - August 2023
- **Observations:** 12,542 daily price records
- **Description:** Wholesale/futures coffee prices per pound

### 2. Consumer Price Index for Coffee
- **File:** `Consumer Price Indexes for coffee and other beverages, April 2010 to April 2024.csv`
- **Period:** April 2010 - April 2024
- **Source:** U.S. Bureau of Labor Statistics
- **Description:** Monthly retail coffee price index (baseline: April 2010 = 100)

## Methodology

### Technical Setup
- **Language:** Python 3.11
- **Key Libraries:** pandas, matplotlib, numpy, openpyxl
- **Environment:** Jupyter/Quarto notebook
- **Analysis Tool:** VS Code with Quarto extension

### Data Processing Steps

1. **Data Cleaning:**
   - Loaded commodity data from CSV format (despite .xls extension)
   - Parsed mixed date formats using `pd.to_datetime(format='mixed')`
   - Removed 21 missing values from commodity dataset
   - Cleaned column names and standardized formatting

2. **Data Alignment:**
   - Filtered commodity data to overlap period (2010-2024)
   - Created monthly averages from daily commodity prices
   - Merged datasets on date for direct comparison
   - Generated 161 matched monthly observations

3. **Calculations:**
   - Computed percentage changes from April 2010 baseline
   - Calculated 12-month rolling volatility measures
   - Performed correlation analysis between price series
   - Analyzed time lag relationships

### Analysis Components

- **Price Trend Analysis:** Time series comparison of commodity vs retail prices
- **Volatility Analysis:** Rolling standard deviation comparison
- **Correlation Analysis:** Statistical relationship between markets
- **Historical Event Analysis:** Identification of major price movements

## Key Findings

### Price Changes (2010-2024)
- **Commodity Prices:** +23.1% increase
- **Retail Prices (CPI):** +28.9% increase  
- **Correlation:** 0.742 (strong positive relationship)

### Market Dynamics
- **Volatility:** Commodity markets are ~3.2x more volatile than retail markets
- **Price Buffering:** Retail markets smooth out commodity price volatility for consumers
- **Pass-through Effects:** Retail prices generally follow commodity trends with 1-2 month lag

### Historical Events
- **2011:** Major coffee price spike in both markets
- **2014:** Peak retail prices following commodity increases
- **2020-2022:** COVID supply chain impacts and inflationary pressures

## Visualizations

The analysis produces several PowerPoint-ready charts:

1. **Price Comparison Chart** (`coffee_price_comparison_with_visible_legend.png`)
   - Dual-axis comparison of commodity and retail prices
   - Clear legend and professional formatting

2. **Percentage Change Analysis** (`coffee_price_changes.png`)
   - Baseline comparison showing relative price movements
   - Trend identification and correlation visualization

3. **Statistical Summary** (`coffee_statistics_summary.png`)
   - Multi-panel dashboard with key metrics
   - Volatility comparison and correlation analysis

## Files in Repository

### Core Analysis
- `coffee_analysis.qmd` - Main Quarto analysis document
- `coffee_analysis.html` - Rendered HTML output

### Data Files
- `coffee-prices-historical-data.csv.xls` - Historical commodity prices
- `Consumer Price Indexes for coffee and other beverages, April 2010 to April 2024.csv` - CPI data

### Output Charts
- `coffee_price_comparison_with_visible_legend.png` - Main comparison chart
- `coffee_price_changes.png` - Percentage change analysis
- `coffee_statistics_summary.png` - Statistical dashboard
- `coffee_price_trends.png` - Additional trend analysis

### Documentation
- `README.md` - This document
- `Unstructured_DATA_Presentation.pptx` - Final presentation

## How to Run the Analysis

1. **Prerequisites:**
   ```bash
   pip install pandas matplotlib numpy openpyxl
   ```

2. **Running the Analysis:**
   - Open `coffee_analysis.qmd` in VS Code with Quarto extension
   - Or render using command line: `quarto render coffee_analysis.qmd`

3. **Expected Outputs:**
   - HTML report with embedded visualizations
   - High-resolution PNG charts for presentations
   - Statistical summary and insights

## Business Implications

### For Coffee Industry
- **Supply Chain Management:** Understanding commodity price volatility helps in planning
- **Pricing Strategy:** Retail prices can be buffered against commodity swings
- **Risk Management:** Strong correlation suggests hedging opportunities

### For Consumers
- **Price Stability:** Retail markets provide protection from commodity volatility
- **Long-term Trends:** Both markets show consistent upward pressure over time
- **Market Efficiency:** Price signals transmit effectively between markets

## Technical Notes

- Data covers nearly 50 years of coffee market history
- Analysis focuses on overlapping period (2010-2024) for direct comparison
- Methodology ensures reproducible, accurate results
- Visualizations optimized for professional presentation use

## Future Research

- **External Factors:** Weather events, trade policies, currency fluctuations
- **Regional Analysis:** Geographic variations in price relationships
- **Seasonal Patterns:** Harvest cycles and seasonal demand effects
- **Brand Premium Analysis:** Premium vs commodity coffee market dynamics

---

**Repository:** [https://github.com/jrendell16/Coffee-Price-Analysis]  
**Contact:** [jrendell@nd.edu]  
**Last Updated:** December 2025
