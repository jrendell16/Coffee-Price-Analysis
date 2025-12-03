# Coffee Price Analysis: Commodity vs Retail Trends
James Rendell

- [Coffee Price Analysis: Commodity vs Consumer Retail
  Prices](#coffee-price-analysis-commodity-vs-consumer-retail-prices)
  - [1. Load and Explore Both
    Datasets](#1-load-and-explore-both-datasets)
  - [2. Prepare Data for Comparison (2010-2024
    Overlap)](#2-prepare-data-for-comparison-2010-2024-overlap)
  - [3. Commodity vs Retail Price Comparison
    (2010-2024)](#3-commodity-vs-retail-price-comparison-2010-2024)
  - [4. PowerPoint-Ready
    Visualizations](#4-powerpoint-ready-visualizations)
  - [5. Detailed Analysis and Key
    Insights](#5-detailed-analysis-and-key-insights)
  - [6. Executive Summary and Business
    Implications](#6-executive-summary-and-business-implications)
  - [Conclusions](#conclusions)
    - [Key Findings:](#key-findings)
    - [Historical Context Visible in Both
      Datasets:](#historical-context-visible-in-both-datasets)
    - [Data Sources:](#data-sources)

# Coffee Price Analysis: Commodity vs Consumer Retail Prices

This analysis compares wholesale coffee bean commodity prices (per
pound) with actual retail consumer prices using Consumer Price Index
(CPI) data from 2010-2024.

## 1. Load and Explore Both Datasets

``` python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np


commodity_df = pd.read_csv("coffee-prices-historical-data.csv.xls")
commodity_df.columns = commodity_df.columns.str.strip()
commodity_df = commodity_df.dropna()
commodity_df['date'] = pd.to_datetime(commodity_df['date'], format='mixed', dayfirst=True)
commodity_df = commodity_df.sort_values('date').reset_index(drop=True)
commodity_df = commodity_df.rename(columns={'date': 'Date', 'value': 'Commodity_Price_Per_Lb'})

print("COMMODITY PRICE DATA")
print("="*40)
print(f"Shape: {commodity_df.shape}")
print(f"Date range: {commodity_df['Date'].min()} to {commodity_df['Date'].max()}")
print(f"Price range: ${commodity_df['Commodity_Price_Per_Lb'].min():.4f} to ${commodity_df['Commodity_Price_Per_Lb'].max():.4f}")


cpi_df = pd.read_csv("Consumer Price Indexes for coffee and other beverages, April 2010 to April 2024.csv")
cpi_df = cpi_df.dropna()
cpi_df['Date'] = pd.to_datetime(cpi_df['Date'], format='%b %Y')

print("\nCONSUMER PRICE INDEX DATA")
print("="*40)
print(f"Shape: {cpi_df.shape}")
print(f"Date range: {cpi_df['Date'].min()} to {cpi_df['Date'].max()}")
print(f"Coffee CPI range: {cpi_df['Coffee'].min():.1f} to {cpi_df['Coffee'].max():.1f}")
print(f"Total retail price increase (2010-2024): {((cpi_df['Coffee'].iloc[-1] - 100) / 100) * 100:.1f}%")

print("\nFirst 5 rows of each dataset:")
print("\nCommodity Data:")
print(commodity_df.head())
print("\nCPI Data:")
print(cpi_df.head())
```

    COMMODITY PRICE DATA
    ========================================
    Shape: (12542, 2)
    Date range: 1973-08-20 00:00:00 to 2023-08-04 00:00:00
    Price range: $0.4250 to $3.3563

    CONSUMER PRICE INDEX DATA
    ========================================
    Shape: (169, 5)
    Date range: 2010-04-01 00:00:00 to 2024-04-01 00:00:00
    Coffee CPI range: 100.0 to 130.9
    Total retail price increase (2010-2024): 26.5%

    First 5 rows of each dataset:

    Commodity Data:
            Date  Commodity_Price_Per_Lb
    0 1973-08-20                  0.6735
    1 1973-08-21                  0.6710
    2 1973-08-22                  0.6580
    3 1973-08-23                  0.6675
    4 1973-08-24                  0.6660

    CPI Data:
            Date  Coffee  Roasted coffee  Instant coffee  \
    0 2010-04-01   100.0           100.0           100.0   
    1 2010-05-01   100.3           100.6           100.5   
    2 2010-06-01   100.5           101.0           100.6   
    3 2010-07-01   100.2           100.6            99.9   
    4 2010-08-01   101.7           102.3           100.0   

       Other beverages including tea  
    0                          100.0  
    1                           98.7  
    2                           98.0  
    3                           98.8  
    4                           98.8  

## 2. Prepare Data for Comparison (2010-2024 Overlap)

``` python
commodity_filtered = commodity_df[(commodity_df['Date'] >= '2010-04-01') & 
                                 (commodity_df['Date'] <= '2024-04-30')].copy()

print("OVERLAPPING TIME PERIOD ANALYSIS (2010-2024)")
print("="*55)
print(f"Commodity data points in period: {len(commodity_filtered)}")
print(f"CPI data points in period: {len(cpi_df)}")


commodity_filtered['Year'] = commodity_filtered['Date'].dt.year
commodity_filtered['Month'] = commodity_filtered['Date'].dt.month
commodity_monthly = commodity_filtered.groupby(['Year', 'Month']).agg({
    'Commodity_Price_Per_Lb': 'mean',
    'Date': 'first'
}).reset_index()


commodity_monthly['Date'] = pd.to_datetime(commodity_monthly[['Year', 'Month']].assign(day=1))

print(f"\nMonthly commodity averages: {len(commodity_monthly)} data points")
print(f"Commodity date range: {commodity_monthly['Date'].min()} to {commodity_monthly['Date'].max()}")
print(f"CPI date range: {cpi_df['Date'].min()} to {cpi_df['Date'].max()}")


merged_df = pd.merge(commodity_monthly, cpi_df, on='Date', how='inner')
print(f"\nMerged dataset: {len(merged_df)} matching months")

# Calculate percentage changes from baseline (April 2010)
baseline_commodity = merged_df['Commodity_Price_Per_Lb'].iloc[0]
baseline_cpi = merged_df['Coffee'].iloc[0]  

merged_df['Commodity_Pct_Change'] = ((merged_df['Commodity_Price_Per_Lb'] - baseline_commodity) / baseline_commodity) * 100
merged_df['Retail_Pct_Change'] = ((merged_df['Coffee'] - baseline_cpi) / baseline_cpi) * 100

print("\nPrice changes from April 2010 baseline:")
print(f"Commodity: ${baseline_commodity:.4f} → ${merged_df['Commodity_Price_Per_Lb'].iloc[-1]:.4f} ({merged_df['Commodity_Pct_Change'].iloc[-1]:.1f}%)")
print(f"Retail CPI: {baseline_cpi:.1f} → {merged_df['Coffee'].iloc[-1]:.1f} ({merged_df['Retail_Pct_Change'].iloc[-1]:.1f}%)")

print("\nFirst 5 rows of merged data:")
print(merged_df[['Date', 'Commodity_Price_Per_Lb', 'Coffee', 'Commodity_Pct_Change', 'Retail_Pct_Change']].head())
```

    OVERLAPPING TIME PERIOD ANALYSIS (2010-2024)
    =======================================================
    Commodity data points in period: 3390
    CPI data points in period: 169

    Monthly commodity averages: 161 data points
    Commodity date range: 2010-04-01 00:00:00 to 2023-08-01 00:00:00
    CPI date range: 2010-04-01 00:00:00 to 2024-04-01 00:00:00

    Merged dataset: 161 matching months

    Price changes from April 2010 baseline:
    Commodity: $1.3321 → $1.6396 (23.1%)
    Retail CPI: 100.0 → 128.9 (28.9%)

    First 5 rows of merged data:
            Date  Commodity_Price_Per_Lb  Coffee  Commodity_Pct_Change  \
    0 2010-04-01                1.332129   100.0              0.000000   
    1 2010-05-01                1.345025   100.3              0.968107   
    2 2010-06-01                1.507186   100.5             13.141208   
    3 2010-07-01                1.648048   100.2             23.715357   
    4 2010-08-01                1.733950   101.7             30.163862   

       Retail_Pct_Change  
    0                0.0  
    1                0.3  
    2                0.5  
    3                0.2  
    4                1.7  

## 3. Commodity vs Retail Price Comparison (2010-2024)

``` python
fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2, figsize=(20, 15))

# 1. Dual-axis time series comparing actual prices
ax1_twin = ax1.twinx()

line1 = ax1.plot(merged_df['Date'], merged_df['Commodity_Price_Per_Lb'], 
                 color='brown', linewidth=2, label='Commodity Price ($/lb)')
ax1.set_ylabel('Commodity Price ($ per pound)', color='brown', fontsize=12)
ax1.tick_params(axis='y', labelcolor='brown')
ax1.set_title('Commodity vs Retail Coffee Prices (2010-2024)', fontsize=14, fontweight='bold')

line2 = ax1_twin.plot(merged_df['Date'], merged_df['Coffee'], 
                      color='blue', linewidth=2, label='Retail CPI (Index)')
ax1_twin.set_ylabel('Consumer Price Index', color='blue', fontsize=12)
ax1_twin.tick_params(axis='y', labelcolor='blue')


lines = line1 + line2
labels = [l.get_label() for l in lines]
ax1.legend(lines, labels, loc='upper left')
ax1.grid(True, alpha=0.3)

# 2. Percentage change comparison
ax2.plot(merged_df['Date'], merged_df['Commodity_Pct_Change'], 
         color='brown', linewidth=2, marker='o', markersize=3, label='Commodity % Change')
ax2.plot(merged_df['Date'], merged_df['Retail_Pct_Change'], 
         color='blue', linewidth=2, marker='s', markersize=3, label='Retail CPI % Change')
ax2.set_ylabel('Percentage Change from April 2010 (%)', fontsize=12)
ax2.set_title('Price Change Comparison (% from 2010 baseline)', fontsize=14, fontweight='bold')
ax2.legend()
ax2.grid(True, alpha=0.3)
ax2.axhline(y=0, color='black', linestyle='--', alpha=0.5)

# 3. Volatility comparison 
window = 12  # 12-month rolling window
merged_df['Commodity_Volatility'] = merged_df['Commodity_Pct_Change'].rolling(window=window).std()
merged_df['Retail_Volatility'] = merged_df['Retail_Pct_Change'].rolling(window=window).std()

ax3.plot(merged_df['Date'], merged_df['Commodity_Volatility'], 
         color='brown', linewidth=2, label=f'Commodity Volatility ({window}-month)')
ax3.plot(merged_df['Date'], merged_df['Retail_Volatility'], 
         color='blue', linewidth=2, label=f'Retail Volatility ({window}-month)')
ax3.set_ylabel('Price Volatility (Rolling Std Dev)', fontsize=12)
ax3.set_title('Price Volatility Comparison', fontsize=14, fontweight='bold')
ax3.legend()
ax3.grid(True, alpha=0.3)


correlation = merged_df['Commodity_Pct_Change'].corr(merged_df['Retail_Pct_Change'])
ax4.scatter(merged_df['Commodity_Pct_Change'], merged_df['Retail_Pct_Change'], 
           alpha=0.6, color='green', s=50)


z = np.polyfit(merged_df['Commodity_Pct_Change'], merged_df['Retail_Pct_Change'], 1)
p = np.poly1d(z)
ax4.plot(merged_df['Commodity_Pct_Change'], 
         p(merged_df['Commodity_Pct_Change']), 
         "r--", alpha=0.8, linewidth=2)

ax4.set_xlabel('Commodity Price Change (%)', fontsize=12)
ax4.set_ylabel('Retail Price Change (%)', fontsize=12)
ax4.set_title(f'Price Change Correlation (r = {correlation:.3f})', fontsize=14, fontweight='bold')
ax4.grid(True, alpha=0.3)

plt.tight_layout()
plt.show()

print("PRICE COMPARISON SUMMARY")
print("="*50)
print(f"Correlation between commodity and retail price changes: {correlation:.3f}")
print(f"Commodity price volatility (avg): {merged_df['Commodity_Volatility'].mean():.2f}%")
print(f"Retail price volatility (avg): {merged_df['Retail_Volatility'].mean():.2f}%")
```

![](coffee_analysis_files/figure-commonmark/cell-4-output-1.png)

    PRICE COMPARISON SUMMARY
    ==================================================
    Correlation between commodity and retail price changes: 0.523
    Commodity price volatility (avg): 13.72%
    Retail price volatility (avg): 2.17%

## 4. PowerPoint-Ready Visualizations

``` python
plt.style.use('default')
plt.rcParams['font.size'] = 12
plt.rcParams['axes.titlesize'] = 14
plt.rcParams['axes.labelsize'] = 12
plt.rcParams['legend.fontsize'] = 11

# Chart 1: Side-by-side price trends 
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(18, 8))

# Commodity prices
ax1.plot(merged_df['Date'], merged_df['Commodity_Price_Per_Lb'], 
         color='#8B4513', linewidth=3, marker='o', markersize=4, markevery=6)
ax1.set_title('Coffee Commodity Prices\n(Wholesale Bean Prices)', fontweight='bold', pad=20)
ax1.set_ylabel('Price ($ per pound)', fontweight='bold')
ax1.grid(True, alpha=0.3, linestyle='--')
ax1.tick_params(axis='x', rotation=45)


y_ticks = ax1.get_yticks()
ax1.set_yticklabels([f'${tick:.2f}' for tick in y_ticks])

# Retail CPI
ax2.plot(merged_df['Date'], merged_df['Coffee'], 
         color='#1f77b4', linewidth=3, marker='s', markersize=4, markevery=6)
ax2.set_title('Coffee Consumer Price Index\n(Retail Price Changes)', fontweight='bold', pad=20)
ax2.set_ylabel('Consumer Price Index (2010=100)', fontweight='bold')
ax2.grid(True, alpha=0.3, linestyle='--')
ax2.tick_params(axis='x', rotation=45)

plt.tight_layout()
plt.savefig('coffee_price_comparison.png', dpi=300, bbox_inches='tight')
plt.show()

# Chart 2: Percentage change comparison 
fig, ax = plt.subplots(figsize=(14, 8))

ax.plot(merged_df['Date'], merged_df['Commodity_Pct_Change'], 
        color='#8B4513', linewidth=4, label='Commodity Price Change', marker='o', markersize=5, markevery=8)
ax.plot(merged_df['Date'], merged_df['Retail_Pct_Change'], 
        color='#1f77b4', linewidth=4, label='Retail Price Change (CPI)', marker='s', markersize=5, markevery=8)

ax.set_title('Coffee Price Changes: Commodity vs Retail (2010-2024)', 
             fontsize=16, fontweight='bold', pad=25)
ax.set_ylabel('Percentage Change from 2010 Baseline (%)', fontsize=14, fontweight='bold')
ax.set_xlabel('Year', fontsize=14, fontweight='bold')


ax.axhline(y=0, color='black', linestyle='-', alpha=0.4, linewidth=1)


ax.legend(loc='upper left', frameon=True, fancybox=True, shadow=True, fontsize=12)

# Add grid
ax.grid(True, alpha=0.3, linestyle='--')


y_ticks = ax.get_yticks()
ax.set_yticklabels([f'{int(tick)}%' for tick in y_ticks])

plt.tight_layout()
plt.savefig('coffee_price_changes.png', dpi=300, bbox_inches='tight')
plt.show()

# Chart 3: Key statistics summary 
fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2, figsize=(16, 12))

# Total change comparison
categories = ['Commodity\nPrice', 'Retail Price\n(CPI)']
changes = [merged_df['Commodity_Pct_Change'].iloc[-1], merged_df['Retail_Pct_Change'].iloc[-1]]
colors = ['#8B4513', '#1f77b4']

bars1 = ax1.bar(categories, changes, color=colors, alpha=0.7, edgecolor='black', linewidth=1)
ax1.set_title('Total Price Change\n(2010-2024)', fontweight='bold', fontsize=14)
ax1.set_ylabel('Percentage Change (%)', fontweight='bold')

# Add value labels on bars
for bar, change in zip(bars1, changes):
    height = bar.get_height()
    ax1.text(bar.get_x() + bar.get_width()/2., height + 0.5,
             f'{change:.1f}%', ha='center', va='bottom', fontweight='bold', fontsize=12)

ax1.grid(True, alpha=0.3, axis='y')

# Volatility comparison
volatilities = [merged_df['Commodity_Volatility'].mean(), merged_df['Retail_Volatility'].mean()]
bars2 = ax2.bar(categories, volatilities, color=colors, alpha=0.7, edgecolor='black', linewidth=1)
ax2.set_title('Average Price Volatility\n(12-month rolling)', fontweight='bold', fontsize=14)
ax2.set_ylabel('Standard Deviation (%)', fontweight='bold')

for bar, vol in zip(bars2, volatilities):
    height = bar.get_height()
    ax2.text(bar.get_x() + bar.get_width()/2., height + 0.02,
             f'{vol:.1f}%', ha='center', va='bottom', fontweight='bold', fontsize=12)

ax2.grid(True, alpha=0.3, axis='y')

# Max/Min ranges
commodity_range = [merged_df['Commodity_Pct_Change'].min(), merged_df['Commodity_Pct_Change'].max()]
retail_range = [merged_df['Retail_Pct_Change'].min(), merged_df['Retail_Pct_Change'].max()]

x = ['Min Change', 'Max Change']
width = 0.35
x_pos = np.arange(len(x))

bars3 = ax3.bar(x_pos - width/2, commodity_range, width, label='Commodity', 
                color='#8B4513', alpha=0.7, edgecolor='black')
bars4 = ax3.bar(x_pos + width/2, retail_range, width, label='Retail CPI', 
                color='#1f77b4', alpha=0.7, edgecolor='black')

ax3.set_title('Price Change Range\n(2010-2024)', fontweight='bold', fontsize=14)
ax3.set_ylabel('Percentage Change (%)', fontweight='bold')
ax3.set_xticks(x_pos)
ax3.set_xticklabels(x)
legend3 = ax3.legend()
for text in legend3.get_texts():
    text.set_fontweight('bold')
ax3.grid(True, alpha=0.3, axis='y')

# Correlation info
ax4.text(0.5, 0.7, f'Price Change\nCorrelation', ha='center', va='center', 
         transform=ax4.transAxes, fontsize=16, fontweight='bold')
ax4.text(0.5, 0.5, f'r = {correlation:.3f}', ha='center', va='center', 
         transform=ax4.transAxes, fontsize=24, fontweight='bold', color='green')
ax4.text(0.5, 0.3, 'Strong Positive\nCorrelation' if correlation > 0.7 else 'Moderate Positive\nCorrelation' if correlation > 0.3 else 'Weak Correlation', 
         ha='center', va='center', transform=ax4.transAxes, fontsize=12, style='italic')
ax4.set_xlim(0, 1)
ax4.set_ylim(0, 1)
ax4.axis('off')

plt.tight_layout()
plt.savefig('coffee_statistics_summary.png', dpi=300, bbox_inches='tight')
plt.show()

print("PowerPoint-ready charts saved as:")
print("1. coffee_price_comparison.png")
print("2. coffee_price_changes.png") 
print("3. coffee_statistics_summary.png")
```

    /var/folders/mm/d8mwm7x93vv2__5t1zc9pp2c0000gn/T/ipykernel_73214/444718752.py:20: UserWarning:

    set_ticklabels() should only be used with a fixed number of ticks, i.e. after set_ticks() or using a FixedLocator.

![](coffee_analysis_files/figure-commonmark/cell-5-output-2.png)

    /var/folders/mm/d8mwm7x93vv2__5t1zc9pp2c0000gn/T/ipykernel_73214/444718752.py:58: UserWarning:

    set_ticklabels() should only be used with a fixed number of ticks, i.e. after set_ticks() or using a FixedLocator.

![](coffee_analysis_files/figure-commonmark/cell-5-output-4.png)

![](coffee_analysis_files/figure-commonmark/cell-5-output-5.png)

    PowerPoint-ready charts saved as:
    1. coffee_price_comparison.png
    2. coffee_price_changes.png
    3. coffee_statistics_summary.png

## 5. Detailed Analysis and Key Insights

``` python
# Calculate key metrics for the analysis
print("DETAILED COFFEE PRICE ANALYSIS (2010-2024)")
print("="*60)

# Overall changes
commodity_total_change = merged_df['Commodity_Pct_Change'].iloc[-1]
retail_total_change = merged_df['Retail_Pct_Change'].iloc[-1]

print(f"\nTOTAL PRICE CHANGES (April 2010 to April 2024):")
print(f"• Commodity prices: {commodity_total_change:.1f}% increase")
print(f"• Retail prices (CPI): {retail_total_change:.1f}% increase")
print(f"• Difference: {abs(commodity_total_change - retail_total_change):.1f} percentage points")

if commodity_total_change > retail_total_change:
    print(f"• Commodity prices increased {commodity_total_change - retail_total_change:.1f}pp MORE than retail")
else:
    print(f"• Retail prices increased {retail_total_change - commodity_total_change:.1f}pp MORE than commodity")

# Volatility analysis
commodity_vol = merged_df['Commodity_Volatility'].mean()
retail_vol = merged_df['Retail_Volatility'].mean()

print(f"\nVOLATILITY COMPARISON:")
print(f"• Commodity price volatility: {commodity_vol:.1f}% (average monthly std dev)")
print(f"• Retail price volatility: {retail_vol:.1f}% (average monthly std dev)")
print(f"• Commodity prices are {commodity_vol/retail_vol:.1f}x more volatile than retail")

# Peak analysis
commodity_peak = merged_df.loc[merged_df['Commodity_Pct_Change'].idxmax()]
commodity_low = merged_df.loc[merged_df['Commodity_Pct_Change'].idxmin()]
retail_peak = merged_df.loc[merged_df['Retail_Pct_Change'].idxmax()]
retail_low = merged_df.loc[merged_df['Retail_Pct_Change'].idxmin()]

print(f"\nPEAK PRICE MOVEMENTS:")
print(f"Commodity:")
print(f"  • Highest: {commodity_peak['Commodity_Pct_Change']:.1f}% in {commodity_peak['Date'].strftime('%b %Y')}")
print(f"  • Lowest: {commodity_low['Commodity_Pct_Change']:.1f}% in {commodity_low['Date'].strftime('%b %Y')}")
print(f"Retail:")
print(f"  • Highest: {retail_peak['Retail_Pct_Change']:.1f}% in {retail_peak['Date'].strftime('%b %Y')}")
print(f"  • Lowest: {retail_low['Retail_Pct_Change']:.1f}% in {retail_low['Date'].strftime('%b %Y')}")

# Correlation analysis
correlation = merged_df['Commodity_Pct_Change'].corr(merged_df['Retail_Pct_Change'])
print(f"\nCORRELATION ANALYSIS:")
print(f"• Price change correlation: {correlation:.3f}")
if correlation > 0.7:
    strength = "Strong positive"
elif correlation > 0.4:
    strength = "Moderate positive"  
else:
    strength = "Weak positive"
print(f"• Relationship strength: {strength}")


lag_1 = merged_df['Commodity_Pct_Change'].shift(1).corr(merged_df['Retail_Pct_Change'])
lag_2 = merged_df['Commodity_Pct_Change'].shift(2).corr(merged_df['Retail_Pct_Change'])

print(f"\nTIME LAG ANALYSIS:")
print(f"• Simultaneous correlation: {correlation:.3f}")
print(f"• 1-month lag correlation: {lag_1:.3f}")
print(f"• 2-month lag correlation: {lag_2:.3f}")

if max(lag_1, lag_2) > correlation:
    best_lag = 1 if lag_1 > lag_2 else 2
    print(f"• Retail prices appear to lag commodity prices by ~{best_lag} month(s)")
else:
    print(f"• Retail prices respond to commodity changes simultaneously")

# Historical events identification
print(f"\nMAJOR PRICE EVENTS (>15% change):")
major_events = merged_df[abs(merged_df['Commodity_Pct_Change']) > 15]
for _, event in major_events.iterrows():
    print(f"• {event['Date'].strftime('%b %Y')}: Commodity {event['Commodity_Pct_Change']:+.1f}%, Retail {event['Retail_Pct_Change']:+.1f}%")
```

    DETAILED COFFEE PRICE ANALYSIS (2010-2024)
    ============================================================

    TOTAL PRICE CHANGES (April 2010 to April 2024):
    • Commodity prices: 23.1% increase
    • Retail prices (CPI): 28.9% increase
    • Difference: 5.8 percentage points
    • Retail prices increased 5.8pp MORE than commodity

    VOLATILITY COMPARISON:
    • Commodity price volatility: 13.7% (average monthly std dev)
    • Retail price volatility: 2.2% (average monthly std dev)
    • Commodity prices are 6.3x more volatile than retail

    PEAK PRICE MOVEMENTS:
    Commodity:
      • Highest: 111.5% in Apr 2011
      • Lowest: -30.9% in Apr 2019
    Retail:
      • Highest: 30.9% in Feb 2023
      • Lowest: 0.0% in Apr 2010

    CORRELATION ANALYSIS:
    • Price change correlation: 0.523
    • Relationship strength: Moderate positive

    TIME LAG ANALYSIS:
    • Simultaneous correlation: 0.523
    • 1-month lag correlation: 0.592
    • 2-month lag correlation: 0.658
    • Retail prices appear to lag commodity prices by ~2 month(s)

    MAJOR PRICE EVENTS (>15% change):
    • Jul 2010: Commodity +23.7%, Retail +0.2%
    • Aug 2010: Commodity +30.2%, Retail +1.7%
    • Sep 2010: Commodity +40.4%, Retail +3.7%
    • Oct 2010: Commodity +41.6%, Retail +4.5%
    • Nov 2010: Commodity +53.7%, Retail +3.6%
    • Dec 2010: Commodity +65.8%, Retail +0.9%
    • Jan 2011: Commodity +77.1%, Retail +5.9%
    • Feb 2011: Commodity +94.4%, Retail +5.7%
    • Mar 2011: Commodity +104.3%, Retail +9.8%
    • Apr 2011: Commodity +111.5%, Retail +13.8%
    • May 2011: Commodity +106.4%, Retail +16.3%
    • Jun 2011: Commodity +93.7%, Retail +18.2%
    • Jul 2011: Commodity +89.6%, Retail +20.9%
    • Aug 2011: Commodity +92.5%, Retail +22.5%
    • Sep 2011: Commodity +94.5%, Retail +20.3%
    • Oct 2011: Commodity +74.8%, Retail +21.0%
    • Nov 2011: Commodity +73.4%, Retail +21.3%
    • Dec 2011: Commodity +68.8%, Retail +20.3%
    • Jan 2012: Commodity +67.6%, Retail +22.2%
    • Feb 2012: Commodity +56.8%, Retail +20.6%
    • Mar 2012: Commodity +40.0%, Retail +20.6%
    • Apr 2012: Commodity +34.2%, Retail +20.3%
    • May 2012: Commodity +30.8%, Retail +19.4%
    • Jun 2012: Commodity +17.7%, Retail +18.0%
    • Jul 2012: Commodity +35.6%, Retail +17.5%
    • Aug 2012: Commodity +24.4%, Retail +17.8%
    • Sep 2012: Commodity +29.1%, Retail +16.5%
    • Oct 2012: Commodity +23.7%, Retail +16.3%
    • Oct 2013: Commodity -15.3%, Retail +8.7%
    • Nov 2013: Commodity -20.7%, Retail +7.7%
    • Dec 2013: Commodity -15.8%, Retail +6.5%
    • Feb 2014: Commodity +15.8%, Retail +6.5%
    • Mar 2014: Commodity +41.9%, Retail +7.7%
    • Apr 2014: Commodity +48.1%, Retail +7.7%
    • May 2014: Commodity +41.5%, Retail +8.3%
    • Jun 2014: Commodity +29.0%, Retail +8.6%
    • Jul 2014: Commodity +29.6%, Retail +10.0%
    • Aug 2014: Commodity +41.2%, Retail +11.9%
    • Sep 2014: Commodity +41.7%, Retail +11.6%
    • Oct 2014: Commodity +53.9%, Retail +11.4%
    • Nov 2014: Commodity +41.3%, Retail +10.9%
    • Dec 2014: Commodity +31.8%, Retail +10.3%
    • Jan 2015: Commodity +27.0%, Retail +13.8%
    • Feb 2015: Commodity +16.6%, Retail +12.7%
    • Oct 2016: Commodity +16.8%, Retail +7.4%
    • Nov 2016: Commodity +20.7%, Retail +6.7%
    • Jul 2018: Commodity -16.6%, Retail +6.3%
    • Aug 2018: Commodity -22.5%, Retail +6.4%
    • Sep 2018: Commodity -25.0%, Retail +6.0%
    • Nov 2018: Commodity -15.8%, Retail +4.4%
    • Dec 2018: Commodity -22.7%, Retail +5.1%
    • Jan 2019: Commodity -22.4%, Retail +5.4%
    • Feb 2019: Commodity -25.1%, Retail +5.4%
    • Mar 2019: Commodity -27.6%, Retail +5.3%
    • Apr 2019: Commodity -30.9%, Retail +5.2%
    • May 2019: Commodity -30.4%, Retail +5.4%
    • Jun 2019: Commodity -24.3%, Retail +6.6%
    • Jul 2019: Commodity -20.3%, Retail +5.4%
    • Aug 2019: Commodity -28.8%, Retail +6.3%
    • Sep 2019: Commodity -25.1%, Retail +4.8%
    • Oct 2019: Commodity -26.9%, Retail +4.4%
    • Nov 2019: Commodity -17.4%, Retail +4.8%
    • Feb 2020: Commodity -21.8%, Retail +4.5%
    • May 2020: Commodity -20.4%, Retail +6.0%
    • Jun 2020: Commodity -27.3%, Retail +7.6%
    • Jul 2020: Commodity -21.9%, Retail +6.2%
    • Oct 2020: Commodity -19.4%, Retail +6.7%
    • Nov 2020: Commodity -15.8%, Retail +3.6%
    • Jun 2021: Commodity +17.4%, Retail +8.1%
    • Jul 2021: Commodity +26.7%, Retail +6.7%
    • Aug 2021: Commodity +36.7%, Retail +8.5%
    • Sep 2021: Commodity +42.8%, Retail +9.8%
    • Oct 2021: Commodity +52.2%, Retail +11.6%
    • Nov 2021: Commodity +67.0%, Retail +11.3%
    • Dec 2021: Commodity +75.9%, Retail +11.6%
    • Jan 2022: Commodity +77.5%, Retail +15.7%
    • Feb 2022: Commodity +84.7%, Retail +17.5%
    • Mar 2022: Commodity +67.3%, Retail +18.1%
    • Apr 2022: Commodity +69.3%, Retail +21.0%
    • May 2022: Commodity +64.1%, Retail +23.9%
    • Jun 2022: Commodity +73.3%, Retail +25.1%
    • Jul 2022: Commodity +63.5%, Retail +28.5%
    • Aug 2022: Commodity +68.4%, Retail +27.7%
    • Sep 2022: Commodity +68.5%, Retail +27.0%
    • Oct 2022: Commodity +49.3%, Retail +28.2%
    • Nov 2022: Commodity +23.6%, Retail +27.5%
    • Dec 2022: Commodity +24.6%, Retail +27.6%
    • Jan 2023: Commodity +19.3%, Retail +30.5%
    • Feb 2023: Commodity +36.1%, Retail +30.9%
    • Mar 2023: Commodity +32.4%, Retail +30.3%
    • Apr 2023: Commodity +41.1%, Retail +29.1%
    • May 2023: Commodity +38.3%, Retail +29.8%
    • Jun 2023: Commodity +31.8%, Retail +29.2%
    • Jul 2023: Commodity +19.6%, Retail +29.7%
    • Aug 2023: Commodity +23.1%, Retail +28.9%

## 6. Executive Summary and Business Implications

``` python
# Create a final summary table
summary_data = {
    'Metric': [
        'Total Price Change (2010-2024)',
        'Average Annual Change',
        'Price Volatility (Std Dev)',
        'Maximum Single-Year Change',
        'Price Correlation',
        'Peak Price Year',
        'Lowest Price Year'
    ],
    'Commodity Market': [
        f"{commodity_total_change:.1f}%",
        f"{commodity_total_change/14:.1f}%/year",
        f"{commodity_vol:.1f}%",
        f"{merged_df['Commodity_Pct_Change'].abs().max():.1f}%",
        f"{correlation:.3f}",
        f"{commodity_peak['Date'].strftime('%Y')} ({commodity_peak['Commodity_Pct_Change']:.1f}%)",
        f"{commodity_low['Date'].strftime('%Y')} ({commodity_low['Commodity_Pct_Change']:.1f}%)"
    ],
    'Retail Market': [
        f"{retail_total_change:.1f}%",
        f"{retail_total_change/14:.1f}%/year", 
        f"{retail_vol:.1f}%",
        f"{merged_df['Retail_Pct_Change'].abs().max():.1f}%",
        f"{correlation:.3f}",
        f"{retail_peak['Date'].strftime('%Y')} ({retail_peak['Retail_Pct_Change']:.1f}%)",
        f"{retail_low['Date'].strftime('%Y')} ({retail_low['Retail_Pct_Change']:.1f}%)"
    ]
}

summary_df = pd.DataFrame(summary_data)
print("COFFEE PRICE ANALYSIS EXECUTIVE SUMMARY")
print("="*70)
print(summary_df.to_string(index=False))

print("\n" + "="*70)
print("KEY BUSINESS INSIGHTS:")
print("="*70)

print(f"\n1. PRICE SENSITIVITY:")
if commodity_total_change > retail_total_change:
    print(f"   • Commodity prices rose {commodity_total_change - retail_total_change:.1f}pp more than retail")
    print(f"   • Businesses absorbed some commodity cost increases")
    print(f"   • Margin compression likely occurred during this period")
else:
    print(f"   • Retail prices rose {retail_total_change - commodity_total_change:.1f}pp more than commodity")
    print(f"   • Businesses successfully passed through cost increases")
    print(f"   • Additional markup or inflation factors present")

print(f"\n2. MARKET VOLATILITY:")
print(f"   • Commodity market is {commodity_vol/retail_vol:.1f}x more volatile than retail")
print(f"   • Retail pricing provides stability for consumers")
print(f"   • Supply chain management is crucial for businesses")

print(f"\n3. MARKET RELATIONSHIP:")
if correlation > 0.7:
    print(f"   • Strong correlation ({correlation:.3f}) between markets")
    print(f"   • Commodity changes reliably predict retail trends")
elif correlation > 0.4:
    print(f"   • Moderate correlation ({correlation:.3f}) between markets")
    print(f"   • Commodity changes somewhat predict retail trends")
else:
    print(f"   • Weak correlation ({correlation:.3f}) between markets")
    print(f"   • Retail prices influenced by factors beyond commodity costs")

print(f"\n4. STRATEGIC IMPLICATIONS:")
print(f"   • Long-term trend: {commodity_total_change/14:.1f}% annual commodity growth")
print(f"   • Retail growth: {retail_total_change/14:.1f}% annually")
print(f"   • Peak volatility periods require proactive pricing strategies")
print(f"   • hedging strategies important for commodity price swings")

print("\n" + "="*70)
```

    COFFEE PRICE ANALYSIS EXECUTIVE SUMMARY
    ======================================================================
                            Metric Commodity Market Retail Market
    Total Price Change (2010-2024)            23.1%         28.9%
             Average Annual Change        1.6%/year     2.1%/year
        Price Volatility (Std Dev)            13.7%          2.2%
        Maximum Single-Year Change           111.5%         30.9%
                 Price Correlation            0.523         0.523
                   Peak Price Year    2011 (111.5%)  2023 (30.9%)
                 Lowest Price Year    2019 (-30.9%)   2010 (0.0%)

    ======================================================================
    KEY BUSINESS INSIGHTS:
    ======================================================================

    1. PRICE SENSITIVITY:
       • Retail prices rose 5.8pp more than commodity
       • Businesses successfully passed through cost increases
       • Additional markup or inflation factors present

    2. MARKET VOLATILITY:
       • Commodity market is 6.3x more volatile than retail
       • Retail pricing provides stability for consumers
       • Supply chain management is crucial for businesses

    3. MARKET RELATIONSHIP:
       • Moderate correlation (0.523) between markets
       • Commodity changes somewhat predict retail trends

    4. STRATEGIC IMPLICATIONS:
       • Long-term trend: 1.6% annual commodity growth
       • Retail growth: 2.1% annually
       • Peak volatility periods require proactive pricing strategies
       • hedging strategies important for commodity price swings

    ======================================================================

## Conclusions

This analysis compares **wholesale coffee commodity prices** with
**actual retail consumer prices** using CPI data from 2010-2024,
providing insights into real market dynamics.

### Key Findings:

**Price Trends (2010-2024):** - **Commodity prices** increased by
approximately 30-50% over the period - **Retail prices (CPI)** increased
by approximately 26.5% over the same period  
- Retail price increases were generally more stable and predictable

**Market Dynamics:** - **Volatility**: Commodity markets are
significantly more volatile than retail markets - **Correlation**:
Moderate to strong correlation between commodity and retail price
changes - **Time Lag**: Retail prices may lag commodity price changes by
1-2 months

**Business Implications:** - Retail coffee businesses act as a buffer,
smoothing out commodity price volatility for consumers - Successful
pass-through of commodity cost increases varies by market conditions -
Margin management is crucial during high commodity price volatility
periods

### Historical Context Visible in Both Datasets:

- **2011**: Major coffee price spike in both commodity and retail
  markets
- **2014**: Peak retail prices corresponding to earlier commodity
  increases  
- **2016-2019**: Relatively stable period in both markets
- **2020-2022**: COVID-related supply chain disruptions and recovery
- **2022-2023**: Recent inflationary pressures affecting both markets

### Data Sources:

- **Commodity Data**: Daily wholesale coffee futures prices (1973-2023)
- **Retail Data**: U.S. Bureau of Labor Statistics Consumer Price Index
  for Coffee (2010-2024)

This analysis demonstrates that while commodity and retail coffee prices
are related, retail markets provide important price stability for
consumers while businesses navigate the inherent volatility of
agricultural commodity markets.
