# Exploratory Analysis of UCI Online Retail Store (Excel & Power Query)

**Course:** Data Analytics (UCD Professional Academy — Merit)  
**Tools:** Microsoft Excel, Power Query Editor, Pivot Tables, Data Visualization  
**Dataset:** UCI Online Retail Store (via Kaggle, uploaded by `u/thedevastator`)

## Project Overview
An exploratory analysis of online retail transaction data designed to uncover revenue drivers, customer registration behavior, return patterns, and shopping timing—informed by hands-on retail operations experience. Because the full Excel workbook exceeds 100 MB, this repository highlights the Power Query transformation workflow, analytical findings, dashboard visuals, and full project documentation.

## Dashboard Preview
![Excel Dashboard](online-retail-analysis-dashboard.png)

## Key Insights
- **Registered vs. Guest Customers:** Registered customers accounted for **75.68%** of the customer base and generated **84.57%** of gross sales (**£8.06M** of **£9.53M** total), compared to **15.43%** (**£1.47M**) from guest/unregistered records.
- **UK vs. International Split:** The UK drove **85%** of gross sales (**£8.08M**), while international markets contributed **15%** (**£1.46M**), led closely by the **Netherlands (£276.5k)** and **Ireland / EIRE (£256.5k)**.
- **Top Product:** **REGENCY CAKESTAND 3 TIER** led top-10 product revenue at **£164,762.19**.
- **Returns Spike:** Return volume spiked sharply in **December 2011 (-£174,042.98)** out of **-£468,535.84** in total returns across the period, warranting closer review for anomalous or fraudulent activity.
- **Shopping Timing:** Afternoon slots earlier-to-midweek showed heavy transaction activity, making weekday/midweek windows strong candidates for targeted campaigns.

## Data Cleaning & Transformation (Power Query)
- **Date & Time Handling:** Split `InvoiceDate` on space delimiter into separate date and time fields, applied locale settings carefully to avoid misread dates, and engineered time-based fields (`MonthNo`, `MonthName`, `StartOfMonth` formatted as `mmm-yy`, `Hour`, `TimeOfDay` with a `TimeOfDaySequence` sort order, `DayName`, and `DayOfWeekNo`).
- **Data Types:** Set `InvoiceNo` and `StockCode` as **Text** (preserving codes like `C` for cancellations/returns without treating them as numbers), `Quantity` as a whole number, and `Index` as a numeric row identifier.
- **Filtering Out Non-Sales Noise:** Excluded zero/null pricing and description noise along with administrative/non-product entries (`D` discounts, `M` manual adjustments, `POST` and `DOT` postage, `B` debt adjustments, `S` samples, `C2` carriage, `CRUK` charity, `AMAZONFEE`, and bank charges).
- **Calculated & Categorized Fields:** Created `TotalSales` (`Quantity * UnitPrice`), `CustomerType` (`Registered` vs. `Guest`), `OrderType` (`Order` vs. `Return` based on `C` prefix in `InvoiceNo`), and `Market` (`U.K` vs. `International`).

## Challenges & Data Quality Takeaways
- **Date Locale Trap:** Changing the locale directly on the original `InvoiceDate` column initially distorted formats with `:00` seconds and produced unintended pre-December 2010 dates; splitting date and time first resolved the issue.
- **Messy Manual Data Entry:** Free-text descriptions (such as `"missing???"` or `"my mistake"`) and mixed admin/sales rows highlighted the value of stricter data validation and separating operational/admin adjustments from core sales reporting.

## Documentation & Visuals
* 📄 **[View Full Analysis Report (PDF)](./online-retail-analysis-report.pdf)**
