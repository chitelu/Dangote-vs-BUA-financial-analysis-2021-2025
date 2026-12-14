================================================================================
DANGOTE CEMENT PLC vs BUA CEMENT PLC
Financial Performance Analysis, FY2021 to FY2025
Technical README
================================================================================

1. PROJECT TITLE AND DESCRIPTION
--------------------------------------------------------------------------------
A five-year comparative financial analysis of Dangote Cement Plc and BUA Cement
Plc. Figures were extracted from each company's published annual reports,
standardised and analysed in Microsoft Excel, and presented in an interactive
Power BI dashboard and a written management report.

2. BUSINESS PROBLEM
--------------------------------------------------------------------------------
Management and stakeholders need a consistent, like-for-like view of how the
two largest listed cement producers compare on:
  - revenue growth and profitability
  - short-term liquidity and operating efficiency
  - capital structure and ability to service debt
  - cash generation and reinvestment
and what those differences imply for decisions.

3. TOOLS USED
--------------------------------------------------------------------------------
  - Microsoft Excel : data cleaning, ratio calculation, PivotTables and a
                      one-page Excel dashboard
  - Power BI Desktop: four-page interactive report (.pbix)
  - Microsoft Word  : management report (.docx)

4. DATASET AND REPORTING PERIOD
--------------------------------------------------------------------------------
  - Companies       : Dangote Cement Plc (consolidated statements) and
                      BUA Cement Plc
  - Period          : FY2021 to FY2025 (5 years), with FY2020 closing balances
                      used as opening balances for averages and FY2021 growth
  - Source          : published annual reports; statement page numbers are
                      logged in the Source_Log sheet
  - Statements used : profit or loss, financial position, cash flows
  - Line items (20) : revenue, cost of sales, gross profit, operating profit,
                      finance costs, profit before tax, income tax, profit
                      after tax, total assets, current assets, inventory,
                      current liabilities, total liabilities, total equity,
                      cash and equivalents, trade receivables, trade payables,
                      total borrowings, operating cash flow, capital
                      expenditure
  - Unit            : NGN million (Dangote reported in NGN million; BUA
                      reported in NGN thousand and converted)

5. DATA CLEANING AND TRANSFORMATION
--------------------------------------------------------------------------------
  1. Extracted figures as reported into the Raw_Data sheet.
  2. Converted BUA figures from NGN thousand to NGN million (divide by 1,000)
     so both companies share one unit (Clean_Data sheet).
  3. Added FY2020 opening balances (total assets, equity, inventory, revenue,
     PAT) and calculated average balances for FY2021 to FY2025.
  4. Documented every ratio definition (Ratio Formulas sheet).
  5. Calculated all ratios by company and year (Ratio_Analysis sheet).
  6. Built PivotTables by company and year (PivotTable sheet) to feed the
     Excel dashboard and the Power BI report.
  7. Validation: all ratios were recomputed independently from Clean_Data and
     reconciled to Ratio_Analysis (no differences).

6. FINANCIAL RATIOS ANALYSED
--------------------------------------------------------------------------------
  Profitability : Gross profit margin, Operating profit margin, Net profit
                  margin, Return on assets (ROA), Return on equity (ROE)
  Liquidity     : Current ratio, Quick ratio
  Efficiency    : Asset turnover, Inventory turnover
  Leverage      : Debt-to-equity, Debt ratio, Interest coverage
  Growth        : Revenue growth, PAT growth
  Cash flow     : Free cash flow (operating cash flow less capital expenditure)

  Averages in ROA, ROE, asset turnover and inventory turnover use the average of
  opening and closing balances.

7. DASHBOARD FEATURES AND NAVIGATION
--------------------------------------------------------------------------------
Power BI report (4 pages, tabs along the bottom):
  Page 1  Executive Overview        revenue, PAT, free cash flow, gross and net
                                    margin
  Page 2  Profitability Growth      gross margin, net margin, PAT, revenue,
                                    operating profit, ROA and ROE
  Page 3  Liquidity & Efficiency    current ratio, quick ratio, asset turnover,
                                    inventory turnover
  Page 4  Capital Structure &       debt ratio, debt-to-equity, interest
          Cash Flow                 coverage, borrowings, operating cash flow,
                                    capital expenditure, free cash flow

  Interactivity: each page has a Company slicer (BUA / Dangote) and a Year
  range slider (2021 to 2025). Click a visual to cross-filter the others.
  Colour convention on most charts: gold = Dangote, teal = BUA.

  Reading the axes: values are in NGN million, so an axis label of "N4M"
  means NGN 4 million million = NGN 4 trillion.

Excel dashboard (Dashboard sheet): KPI cards for each company (revenue and
profit after tax are five-year totals; net profit margin and debt-to-equity are
five-year averages of the annual ratios) plus four charts: Revenue and PAT
trend, Profitability, Liquidity and Leverage, driven by PivotTables with year
and company filters.

8. KEY FINDINGS
--------------------------------------------------------------------------------
  - Scale: Dangote's cumulative revenue is about 4.2x BUA's, but the gap has
    narrowed (5.4x in FY2021, 3.7x in FY2025). Revenue CAGR: BUA 46.3%,
    Dangote 32.8%.
  - Margins: Dangote has the higher gross margin every year (average 58.0% vs
    43.5%). BUA matched it at operating level in FY2025 (42.8% vs 41.0%) and
    has the higher average net margin (23.1% vs 21.6%), helped by lower tax
    rates in early years.
  - FY2025 PAT: Dangote NGN 1,014.9 bn (about 2x FY2024); BUA NGN 356.0 bn
    (about 4.8x FY2024).
  - Liquidity is tight at both: average current ratio 0.89x (Dangote) and 0.88x
    (BUA); lowest in FY2024.
  - Efficiency: asset turnover converged at about 0.69x in FY2025; Dangote's
    inventory turnover fell from 4.0x to 2.3x.
  - Leverage peaked in FY2024 (debt-to-equity 1.15x Dangote, 1.27x BUA) and
    fell in FY2025 (0.41x and 0.70x). Interest coverage was at its weakest in
    FY2024.
  - Cash: both generated positive free cash flow every year. Cumulative FCF:
    Dangote NGN 2,899.5 bn; BUA NGN 656.4 bn. BUA reinvested 20.8% of revenue
    (Dangote 9.9%).

  Full analysis, tables, charts and recommendations are in the Word report.

9. KNOWN DATA POINTS TO CONFIRM
--------------------------------------------------------------------------------
  - Interest coverage is documented as EBIT / finance costs but calculated as
    profit before tax / finance costs. The report shows both bases (Appendix B).
  - Dangote FY2025 current assets and current liabilities are identical
    (NGN 2,603,694 m), giving a current ratio of exactly 1.00x. Verify against
    the annual report.
  - Source_Log page numbers for Dangote FY2022 and FY2023 are identical; re-check.
  - The PivotTable "Average of Revenue Growth" cache does not match
    Ratio_Analysis; refresh the PivotTable.
  - Raw_Data: BUA FY2020 PAT (72,344.336) is labelled NGN thousand but is already
    in NGN million.
  - Dashboard KPI averages are simple averages of annual ratios (net profit
    margin: Dangote 21.64%, BUA 23.15%); the revenue-weighted figures are 20.8%
    and 21.9%.
  - Figures are nominal (not adjusted for inflation or exchange rates).

10. FOLDER STRUCTURE (SUGGESTED)
--------------------------------------------------------------------------------
Dangote_vs_BUA_Financial_Analysis/
|
|-- 01. Financial Performance Analysis Report.docx   Main management report
|-- 02. README.txt                                    This file
|-- 03. Dangote_vs_BUA_Financial_Performance_Analysis.xlsx
|        Source_Log | Raw_Data | Clean_Data | Ratio Formulas | Ratio_Analysis |
|        PivotTable | Dashboard (plus Read_Me sheet)
|-- 04. Dangote_Cement_Plc_vs_BUA_Cement_Plc_Interactive_Dashboard.pbix
|        Power BI report (4 pages)
|-- 05. Dashboard_Screenshots/
         Dashboard.png                       (Excel dashboard)
         Executive_Overview_Page.png
         Profitability_Growth_Page.png
         Liquidity___Efficiency_Page.png
         Capital_Structure___Cash_Flow_Page.png

  Rename the Excel and Power BI files with the "03." and "04." prefixes if you
  want them to sort in this order; the file names are otherwise unchanged.

11. HOW TO USE THE FILES
--------------------------------------------------------------------------------
  1. Start with the Word report (01) for the full analysis and conclusions.
  2. Open the Excel workbook (03). Read the Read_Me sheet first. Trace any
     number from Dashboard -> PivotTable -> Ratio_Analysis -> Clean_Data ->
     Raw_Data. Ratio definitions are in the Ratio Formulas sheet.
  3. Open the Power BI file (04) in Power BI Desktop (Windows). Use the page
     tabs at the bottom to move between the four pages; use the Company
     slicer and Year slider on each page to filter.
  4. To refresh with new data: add new rows in Raw_Data (convert units to NGN
     million in Clean_Data), extend Ratio_Analysis, refresh the PivotTables in
     Excel, then choose Refresh in Power BI.
  5. If the Power BI report loads data from the Excel workbook, keep both files
     in the same folder. If Power BI reports a missing source after you move
     them, use Transform data > Data source settings > Change source.

Prepared by: Chitelu Adetayo Eze-Okoroikpa    Report date: 14th December, 2026
================================================================================
