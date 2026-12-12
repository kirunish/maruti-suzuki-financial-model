# maruti-suzuki-financial-model
Comprehensive financial analysis, 5-year bottom-up forecast (FY27E–FY31E), DCF &amp; comparable peer valuation, DuPont decomposition, Altman Z-Score, and parametric VaR model for Maruti Suzuki India Limited (NSE: MARUTI)

# Maruti Suzuki India Limited (NSE: MARUTI) — Financial Analysis & Valuation Model

A comprehensive, corporate finance and valuation workbook evaluating **Maruti Suzuki India Limited (MSIL)** across historical consolidated performance (**FY2021–FY2026**), operating drivers, financial health diagnostics, a 5-year bottom-up financial forecast (**FY2027E–FY2031E**), intrinsic **Discounted Cash Flow (DCF)** valuation, **Comparable Peer Multiples**, and **Parametric Value-at-Risk (VaR)**.

> **Disclaimer:** This model and accompanying report are built strictly as a corporate finance and financial modeling portfolio project using publicly available disclosures as of September 2026. They are intended for educational and analytical demonstration only and do not constitute equity research or investment advice.

---

## Executive Summary & Key Findings

* **Top-Line & Earnings Compounding (FY2021–FY2026):** Consolidated revenue grew at a **21.1% CAGR** from ₹70,372 crore (FY2021) to **₹1,83,316 crore** (FY2026). Over the same period, EBITDA compounded at **32.0%** (to ₹21,455 crore; 11.7% margin) and PAT compounded at **27.3%** (to ₹14,678 crore; 8.0% margin).
* **Operating Drivers & Export Surge:** Total vehicle sales reached a record **2.42 million units** in FY2026 (91.4% utilization on 2.65 million units of installed capacity). While domestic PV market share eased to **39.3%**, export volumes expanded at a **36.0% 5-year CAGR** to **4,47,774 units** (18.5% of total volume), supported by the launch of MSIL's first EV, the *e VITARA*. Blended average realisation per vehicle increased **56.8%** over five years to **₹7,56,656**.
* **Fortress Balance Sheet & Earnings Quality:** DuPont analysis confirms ROE (**13.7%** in FY2026; peak **15.8%** in FY2024) is driven by operating margin and asset turnover (**1.23x**) rather than financial leverage (equity multiplier flat at **1.35x–1.39x**). MSIL carries **zero debt**, **₹74,355 crore** in cash and investments, a negative cash conversion cycle (**-19.1 days**), and an **Altman Z-Score of 8.86** (Safe Zone).
* **5-Year Forecast (FY2027E–FY2031E):** Projected bottom-up via domestic volume growth (8.0% moderating to 5.0%), export volume growth (15.0% moderating to 10.0%), and 5.0% annual realisation growth. Revenue compounds at **12.9%** to **₹3,36,173 crore**, EBITDA margin recovers toward **13.0%**, and FCFF expands from **₹9,328 crore** (FY2027E) to **₹27,662 crore** (FY2031E) as peak Capex (₹12,000–₹13,000 crore p.a. for Kharkhoda and the ₹10,189 crore Khoraj plant) moderates after FY2029E.
* **Valuation Triangulation (vs. ₹12,103 CMP as of 18-Sep-2026):**
  * **Intrinsic DCF (FCFF @ 12.63% WACC, 5.0% terminal growth):** **₹8,303 / share** (sensitivity range: ₹7,829–₹8,907), reflecting a 100% equity capital structure and heavy near-term Capex.
  * **Relative Valuation (Core Peers: Hyundai Motor India & M&M):** **₹14,707 / share** on P/E (31.5x median) and **₹13,696 / share** on EV/EBITDA (16.6x median), yielding a blended peer average of **₹14,202 / share**.
* **Market Risk (1-Day Parametric VaR):** Using NYU Stern V-Lab's GARCH annualised volatility forecast (**23.45%**), 1-day 95% VaR is **2.37%** (₹2,37,298 per ₹1 crore exposure) and 1-day 99% VaR is **3.38%** (₹3,37,969 per ₹1 crore exposure).

---

## Financial & Valuation Snapshot

| Metric (Consolidated, ₹ Cr unless noted) | FY2021A | FY2023A | FY2025A | FY2026A | FY2027E | FY2029E | FY2031E |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Total Vehicle Volume (Units)** | 14,57,861 | 19,66,164 | 22,34,266 | 24,22,713 | 26,47,874 | 30,70,882 | 34,81,107 |
| **Revenue from Operations** | 70,372 | 1,17,571 | 1,52,913 | 1,83,316 | 2,10,371 | 2,68,986 | 3,36,173 |
| **EBITDA** | 5,351 | 11,017 | 20,157 | 21,455 | 25,244 | 33,892 | 43,702 |
| **EBITDA Margin (%)** | 7.6% | 9.4% | 13.2% | 11.7% | 12.0% | 12.6% | 13.0% |
| **Profit After Tax (PAT)** | 4,388 | 8,210 | 14,501 | 14,678 | 16,430 | 20,900 | 26,358 |
| **Diluted EPS (₹)** | 145.30 | 271.82 | 461.20 | 466.90 | 523.26 | 665.62 | 839.42 |
| **Free Cash Flow (CFO + Capex / FCFF)** | 6,528 | 3,134 | 5,886 | 8,977 | 9,328 | 16,910 | 27,662 |

---

## Workbook Architecture (16 Tabs)

| Tab | Sheet Name | Description |
| :--- | :--- | :--- |
| `00` | **Cover** | Company profile, FY2026 headline KPIs, operating metrics, and 5-year historical CAGRs. |
| `01` | **Historical FS** | Audited consolidated Income Statement, Balance Sheet, and Cash Flow Statement (FY2021–FY2026), incorporating the Suzuki Motor Gujarat (SMG) amalgamation. |
| `02` | **Operating Drivers** | Decomposition of Revenue into Domestic/Export volumes, blended realisation per vehicle, capacity utilization, and strategic milestones. |
| `03` | **Common Size** | Vertical analysis (% of Revenue for Income Statement; % of Total Assets for Balance Sheet). |
| `04` | **Ratio Analysis** | Profitability, liquidity, working-capital efficiency (CCC), leverage, and historical market multiples. |
| `05` | **DuPont** | Three-factor ROE decomposition (Net Profit Margin × Asset Turnover × Equity Multiplier) with reconciliation checks. |
| `06` | **Altman Z-Score** | Original 1968 manufacturing Z-Score bankruptcy/solvency diagnostic across FY2021–FY2026. |
| `07` | **Intrinsic Growth** | Sustainable Growth Rate (`ROE × Retention Ratio`) benchmarked against historical and forecast CAGRs. |
| `08` | **Forecast** | Integrated 3-statement bottom-up financial projection (FY2027E–FY2031E) with dynamic balance-sheet reconciliation. |
| `09` | **WACC** | CAPM Cost of Equity (`Rf = 7.1%`, `Beta = 0.85`, `ERP = 6.5%`), market-value capital structure weights, and beta sensitivity. |
| `10` | **DCF Valuation** | Unlevered FCFF valuation, RONIC-adjusted Gordon Growth terminal value, equity bridge, and three 2D sensitivity tables. |
| `11` | **Relative Valuation** | Comparable company multiples benchmarking Hyundai Motor India and Mahindra & Mahindra (with Bajaj Auto & Eicher as reference). |
| `12` | **Football Field** | Valuation range comparison across DCF, P/E, EV/EBITDA, EV/Revenue, and 52-week trading range. |
| `13` | **VaR** | 1-day parametric Value-at-Risk at 95% and 99% confidence levels with volatility sensitivity analysis. |
| `14` | **Dashboard** | Executive summary dashboard linking FY2026 actuals, FY2031E projections, valuation outputs, and chart series. |
| `15` | **Sources & Assumptions** | Full audit trail classifying every input (*Historical Actual*, *Derived Metric*, *External Data*, *Management Guidance*, *Model Assumption*) and documenting known limitations. |

---

## Repository Contents

* `Maruti_Suzuki_Financial_Model.xlsx` — Complete 16-tab dynamic Excel financial model.
* `Maruti_Suzuki_Financial_Summary_and_Findings_Report.docx` — Executive summary and analytical findings report.
* `README.md` — Project overview, key findings, and workbook documentation.

---

## Methodology & Data Sources

* **Financial Statements & Filings:** NSE/BSE consolidated filings compiled via StockeZee and Screener.in; Maruti Suzuki India Ltd. press releases and SIAM wholesale volume disclosures.
* **Market & Risk Inputs:** NSE market data (as of September 2026), Trading Economics (India 10Y G-Sec yield), Kalkine Media (peer multiples snapshot), and NYU Stern V-Lab (GARCH conditional volatility forecast).
* **Color Coding Convention:** Blue font denotes hardcoded historical inputs or model assumptions; black font denotes same-sheet formulas; green font denotes cross-sheet links.
