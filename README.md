# Novo Nordisk (NOVO B) – Equity Research Initiation

Analyst: Bence Darvas.

A sell-side style initiation of coverage on Novo Nordisk A/S (Nasdaq Copenhagen: NOVO B), built as a student equity research project. It consists of a written report and a fully linked Excel valuation model. Every historical figure is taken from the Novo Nordisk Annual Report 2025, and every WACC input is calculated from market data rather than assumed.

| | |
|---|---|
| **Rating** | BUY (risk ranking: MEDIUM) |
| **12-month price target** | DKK 315 (December 2027) |
| **Fair value today** | DKK 302 (valuation date 31 Dec 2026) |
| **Share price** | DKK 274.35 (close 15 Dec 2026) |
| **Upside / total return** | +14.8% / 19.0% incl. 4.3% dividend yield (from the unrounded target of DKK 314.9) |
| **Valuation** | Fair value: 50% DCF (DKK 288.2) + 50% P/E 14x 2027E EPS (DKK 315.8) = DKK 302.0. Target: DCF rolled forward at the cost of equity less dividend (DKK 301.0) + 14x 2028E EPS (DKK 328.8) = DKK 314.9 |
| **WACC / terminal growth** | 7.95% / 2.0% |
| **Scenarios (12-month target)** | Bear DKK 230 (SELL) / Base DKK 315 (BUY) / Bull DKK 400 (BUY) |
| **Reverse DCF** | The share price implies 2.5% annual sales growth in 2027–31 vs. 3.7% in our product model |
| **Rating rule** | BUY above +15% expected total return, SELL below −10%, HOLD in between (HOLD exactly on a threshold). Returns and ratings use the unrounded target; the published target is rounded to DKK 5. |
| **Date** | 15 December 2026 (market data), updated 16 December 2026 |

> Educational project only. This is not investment advice and not a recommendation to buy or sell any security.

---

## 1. Files

| File | Contents |
|---|---|
| `Novo_Nordisk_Equity_Research_Report.pdf` | The report (14 pages, A4): front page with rating, key data and summary financials, investment thesis, business model, industry and competition, financials incl. the product model, valuation and price target incl. reverse DCF, operating scenarios and exit points, risks and catalysts, ESG, sources. |
| `Novo_Nordisk_Valuation_Model.xlsx` | The valuation model (11 sheets, ~1,050 formulas). Bear / Base / Bull and most exit points update automatically through Excel data tables; two single tests are recorded values with a date stamp. Change an input and the price target and rating update. |
| `README.md` | This file. |

---

## 2. The model, sheet by sheet

**Colour code:** blue text = hardcoded input, black = formula, green = link to another sheet, yellow fill = key assumption or output. Hardcoded inputs carry a cell comment or a source column with their origin (Annual Report page, website, date).

| Sheet | What it does |
|---|---|
| **Summary** | Fair value and price target. Blends the DCF and P/E values 50/50 into a fair value at 31 Dec 2026, then rolls it forward to a 12-month price target (Dec 2027). Upside, dividend yield and expected total return are calculated from the unrounded target; the published target is rounded to DKK 5. Applies the rating rule (BUY > +15%, HOLD −10% to +15%, SELL < −10%). |
| **Inputs** | Market data (price, diluted shares, net debt), the full WACC build (Rf, ERP, beta, cost of equity, cost of debt, tax, capital weights) and the other drivers (NWC %, D&A rate, net financial items, valuation date). Most WACC cells link to the calculation sheets. Also holds the 2026 capex guidance (PP&E and intangibles separately), the Q3 2026 reported-to-adjusted reconciliation and the expected dividend for the price target. |
| **Historicals** | Income statement, cash flow items and balance sheet for 2021–2025 from the Annual Report 2025, with page references in column G. Derives the ratios the forecast uses: effective tax rate, NWC as % of sales, D&A as % of opening fixed assets, and cost of debt (interest expense / average borrowings). |
| **Beta** | 60 monthly returns (Nov 2021 – Nov 2026) of NOVO-B.CO against the STOXX Europe 600. Regression beta, R², standard error, 95% interval and Blume-adjusted beta (memo only). The beta that is actually used is bottom-up: Damodaran's European pharma unlevered beta, relevered at Novo's D/E. |
| **ERP** | Historical equity risk premium for 2006–2025: STOXX Europe 600 total return (price change plus dividend yield) minus the Danish 10-year government bond yield, per year. Arithmetic and geometric averages, sub-period averages, and the standard error. A selector cell (Geometric / Arithmetic) feeds the WACC. Damodaran's implied ERP is shown as a cross-check. |
| **Products** | Revenue by product group: obesity (patient-years × net sales per patient-year), GLP-1 diabetes, insulin and other diabetes, rare disease, risk-adjusted CagriSema and other pipeline. Starts from the 2025 product split (Annual Report p. 90) and the 9M 2026 adjusted product sales (Q3 report); 2026E is 9M actual plus a Q4 estimate. A scenario selector (cell B3: 1 Bear, 2 Base, 3 Bull) switches seven operating drivers. Also holds the EBIT margin path and the share of obesity care plus GLP-1 diabetes in group sales (row 55). Checks tie 2025 and 2026E to the group figures. Rows 58–84 hold the Excel data tables that recalculate the whole model for each scenario and for the single exit-point tests, plus the CagriSema break-even probability (B84). The exit-point tests use the test cells F6, F7, F9 and F12, which shift the active scenario (keep F6 = 1, F7 = 0, F9 empty, F12 = 0); the break-even shows "outside 0-100%" when no probability reproduces the price (e.g. in the bear case). Column M documents the reasoning behind each revenue assumption. |
| **DCF** | Forecast 2026E–2035E: revenue (from Products), EBIT margin, taxes, NOPAT, D&A, capex, change in NWC and unlevered free cash flow. Fixed asset and NWC schedules. Discounting with a mid-year convention to 31 Dec 2026, a Gordon growth terminal value, enterprise value, net debt bridge and value per share. Below the valuation: the 2026E bridge from adjusted to reported sales and EBIT, and the 2026E capex split. |
| **ReverseDCF** | Solves for the single annual revenue growth rate 2027–31 at which the DCF equals the share price (cell B3; re-solve with Excel Goal Seek: set B38 to 0 by changing B3). Compares price-implied 2031 sales with the product model and shows a bridge by product group. |
| **Scenarios** | Bear / Base / Bull results linked to the data table on Products (sales, EBIT, EPS, DCF, fair value, unrounded and published target, total return, rating), a live column with a check against the active scenario, the scenario drivers, the exit points, and the break-even target P/E and CagriSema probability. |
| **Sensitivity** | DCF value per share across WACC (7.45–8.95%) and terminal growth (1.5–2.5%). |
| **Multiples** | Peer P/E on 2027E consensus earnings from one source (AstraZeneca, Novartis, Roche, Sanofi, Eli Lilly), Novo's trailing and consensus P/E, the 2027E and 2028E EPS build, the P/E-based values for the fair value (2027E EPS) and the price target (2028E EPS), plus the DCF-implied P/E and PEG cross-checks. |

---

## 3. Methodology

### Forecast
- **Adjusted basis for 2026E:** Novo guides on adjusted figures. Reported 9M 2026 sales (DKK 254.5bn) include a one-off DKK 26.8bn reversal of US 340B provisions, and reported operating profit also carries DKK 15.0bn of non-cash impairments. The forecast uses adjusted figures (9M sales DKK 227.7bn, 9M operating profit DKK 98.0bn); the model shows the bridge to reported 2026E (sales ~DKK 332bn, EBIT ~DKK 140bn).
- **Revenue, bottom-up by product group:** −1.3% in 2026E on the adjusted basis (in line with company guidance of −2% to +2% at CER, less a weaker USD), then ~3.7% a year to DKK 366bn in 2031E. Obesity is the only group built as patients × price: patient-years rise from ~6.0m (2026E) to ~13.6m (2031E), net sales per patient-year fall from ~DKK 16,200 to ~DKK 11,000. GLP-1 diabetes −3 to −4% a year, insulin −4%, rare disease +5%; CagriSema at 80% probability (DKK 32bn in 2031E), amycretin at 40%. US semaglutide patent expiry cuts sales by 17% in 2032E.
- **Why these revenue assumptions:** obesity patients +30% in 2027 (after +75% in the 12 months to Sep 2026, as 2026 launches annualise; Wegovy pill and new markets still add patients); net sales per patient-year −10% in 2027 (after about −35% on a trailing twelve-month basis to Sep 2026: obesity sales DKK 81.3bn → 92.7bn while patient-years rose from 3.2m to 5.6m); CagriSema DKK 40bn unrisked in 2031E, about half of Wegovy's DKK 79bn in its fifth year, because of lower prices, the REDEFINE 4 result vs. tirzepatide and cannibalisation; −17% group sales in 2032E, implying US semaglutide (48% of 2025 sales) down roughly 40% in the first generic year, milder than Victoza after its 2024 US generic (−53%, then −72%).
- **EBIT margin:** 42% in 2026E (adjusted) and 41% in 2027E–2029E (below the 2024 peak of 44.2%), easing to 39% by 2031E and 36% from 2032E (shifted −3pp / +2pp in the bear / bull case) after patent expiry.
- **Tax:** 21.5%, the 2025 effective tax rate.
- **Capex (incl. intangibles):** 17% of sales in 2026E = PP&E guidance of around DKK 50bn (lowered from ~55bn with the Q3 2026 report) plus an estimated DKK 1.7bn of intangible assets (9M actual DKK 1.3bn, annualised), shown separately in the model; then 15%, 12%, 11%, 10% and 9.5% from 2031E, so that capex roughly equals D&A in the terminal year.
- **D&A:** 8.7% of opening fixed assets (PP&E + intangibles), the 2025 ratio, with a roll-forward of the asset base.
- **Net working capital:** −20.3% of sales, from the end-2025 balance sheet. It is negative mainly because of DKK 133bn of US rebate provisions, so NWC releases cash when sales grow and absorbs cash when they fall.

### Discount rate (WACC 7.95%)
| Component | Value | How it is derived |
|---|---|---|
| Risk-free rate | 2.90% | Denmark 10-year government bond, 15 Dec 2026 |
| Equity risk premium | 4.75% | Geometric average 2006–2025, STOXX Europe 600 total return minus Danish 10y yield. Cross-check: Damodaran implied ERP 4.62% |
| Beta | 1.18 | Damodaran Europe "Drugs (Pharmaceutical)" cash-corrected unlevered beta 1.09 (115 firms, Jan 2026), relevered at D/E 10.8% |
| Cost of equity | 8.50% | CAPM |
| Pre-tax cost of debt | 3.60% | 2025 interest expense DKK 4.2bn / average borrowings DKK 117bn |
| Tax rate | 21.5% | Effective tax rate 2025 |
| Debt weight | 9.8% | Gross debt DKK 131bn vs. market cap |

### Valuation
- **DCF:** unlevered FCF 2027E–2035E, mid-year convention, Gordon terminal value at 2% growth. EV DKK 1,375bn, of which the terminal value is 55%. Less net debt DKK 104bn, divided by 4.41bn diluted shares = **DKK 288.2**. Implied EV/EBIT 2027E 10.5x.
- **Multiples:** all peers on the same basis, consensus P/E on 2027E earnings from MarketScreener (prices 9–15 Dec 2026): AstraZeneca 21.3x, Novartis 18.4x, Roche 18.6x, Sanofi 12.7x (median 18.5x), Eli Lilly 28.0x. Novo trades at 12.2x our 2027E EPS and 12.3x consensus. 14x 2027E EPS of DKK 22.55 = **DKK 315.8**, a ~24% discount to the peer median for patent expiry and price risk, between Novo's 13-year P/E low (9x) and median (24x). Cross-checks: peers' 2027 consensus earnings grow ~12–20% while Novo's fall ~2% and then grow ~2% a year to 2031 (PEG ~6x at 14x, so no higher multiple); the market paid 14.1x trailing at end-2025. Weak point: our DCF value equals only 12.8x 2027E EPS, and the BUY needs a target P/E above ~13.06x (13x gives a published target of DKK 305 but only a 14.75% total return, i.e. HOLD). Without any re-rating (12.3x) the target is DKK 295 (12% total return, HOLD). Re-rating triggers: 2027 guidance (3 Feb 2027), US Ozempic pill launch, CagriSema FDA decision.
- **Why 50/50:** the DCF captures the 2032 patent expiry but depends heavily on WACC/ERP (terminal value 55% of EV); the P/E is market-anchored but sees only one year of earnings. Their weaknesses offset, so they are weighted equally. The weighting matters: 100% DCF gives a target of DKK 300 (HOLD), 100% P/E DKK 330 (BUY).
- **Fair value (31 Dec 2026):** 50/50 blend = **DKK 302.0**.
- **12-month price target (Dec 2027):** a price target looks 12 months ahead, so the fair value is rolled forward. DCF leg: DKK 288.2 × (1 + 8.50% cost of equity) − DKK 11.70 expected dividend = DKK 301.0. P/E leg: 14x 2028E EPS of DKK 23.48 = DKK 328.8. Blend DKK 314.87, rounded to **DKK 315**; the 19.0% total return and the BUY are calculated from DKK 314.87. The dividend is deducted once in the roll-forward and added once in the total return.

### Reverse DCF and CagriSema
- At the current price the DCF implies 2.46% annual revenue growth in 2027–31 (our product model: 3.71%), i.e. 2031 sales of DKK 344.4bn vs. our DKK 365.9bn. The reverse DCF cannot say which driver the market doubts: lower prices, volumes or margins could each explain the same price.
- Separate test: holding all other base-case assumptions constant, a CagriSema success probability of ~37.7% reproduces the share price (DCF DKK 262.06 at 0%, 288.17 at 80%, 294.70 at 100%). This is a conditional calculation, not a market forecast.
- Why 80%: "success" means FDA approval and reaching the modelled sales path. 87.5% of metabolic-disease drugs filed with the FDA were approved (BIO/Informa/QLS, Clinical Development Success Rates 2011–2020) × ~90% commercial delivery, because CagriSema missed non-inferiority against tirzepatide in REDEFINE 4. Novo filed on 18 Dec 2025; the FDA decision is expected in Dec 2026.

### Scenarios and exit points
| | Bear | Base | Bull |
|---|---|---|---|
| Net sales 2031E (DKK bn) | 267.4 | 365.9 | 462.6 |
| EPS 2027E (DKK) | 19.42 | 22.55 | 24.93 |
| DCF / fair value (DKK) | 195.9 / 233.9 | 288.2 / 302.0 | 395.3 / 372.2 |
| 12-month target, unrounded / published (DKK) | 232.1 / 230 | 314.9 / 315 | 400.3 / 400 |
| Total return / rating | −11.1% / SELL | +19.0% / BUY | +50.2% / BUY |

Single changes to the base case that turn the rating to HOLD (in the model they apply to whichever scenario is active): no CagriSema (target DKK 295, 12.1%); obesity patient-year growth halved (DKK 285, 7.6%); obesity net price 3pp lower in every year 2027–31 (DKK 305, 14.8%); EBIT margin 2pp lower (DKK 300, 12.8%). A one-off 3pp extra price drop in 2027 only keeps the BUY (DKK 310, 17.6%).

### Key sensitivities
- Each 0.5pp on WACC moves the DCF value by roughly DKK 17–30 per share. The grid runs from DKK 238 (8.95%, 1.5%) to DKK 335 (7.45%, 2.5%).
- Using the arithmetic ERP (6.31%) instead of the geometric one gives a WACC of 9.6%, a DCF of DKK 226, a fair value of DKK 271 and a 12-month target of DKK 285 (7.5% total return), which would be a HOLD.
- Target P/E: 12x → DKK 290 (HOLD), 13x → DKK 305 (HOLD, 14.75%), 14x → DKK 315 (BUY, 19.0%), 16x → DKK 340 (BUY). Break-even ~13.06x.

---

## 4. Sources

- Novo Nordisk Annual Report 2025: five-year overview (p. 8), patients reached (p. 47), sales by product (p. 90), outlook (p. 16), income statement and cash flow statement (pp. 83–84), balance sheet (p. 85), note 2.1 (gross-to-net, customer concentration), note 4.9 (financial items), non-IFRS measures (pp. 116–117), independent auditor's report (Deloitte)
- Novo Nordisk Q3 2026 financial report (Form 6-K, 4 Nov 2026): reconciliation of reported to adjusted figures, sales by product, patients reached, 9M capex; Q3 2026 company announcement and investor presentation: 2026 outlook incl. PP&E capex of around DKK 50bn; Eli Lilly Q3 2026 results
- MarketScreener: consensus P/E 2027E for Novo Nordisk, AstraZeneca, Novartis, Roche, Sanofi and Eli Lilly (9–15 Dec 2026)
- Yahoo Finance: NOVO-B.CO, STOXX Europe 600 and EURDKK prices (monthly and year-end; indexed share price chart)
- BIO, Informa Pharma Intelligence, QLS: Clinical Development Success Rates 2011–2020 (2021); PharmExec (CagriSema NDA, 18 Dec 2025); NewsLantern (REDEFINE 4, FDA timing, 13 Nov 2026)
- Trading Economics: Denmark 10-year government bond yield
- Damodaran Online (NYU Stern): implied ERP and industry betas, Europe, January 2026
- Investing.com, 24/7 Wall St., MarketBeat, Defense World, stockanalysis.com, debelegger.nl, exchange-rates.org (LTM peer growth, consensus rating, net debt, FX)
- Methodology guides: CFA Institute Research Challenge "Equity Research Report Essentials", S&P Global equity research methodology, Zerodha Varsity "Equity Research"

Full links are listed in the Sources section of the report.

---

## 5. Deliberate assumptions and limitations

- **Judgement inputs.** Product growth rates, obesity patient-years and net price per patient-year, CagriSema and pipeline probabilities and peak sales, scenario drivers, EBIT margins, the capex path, 2026E intangible capex, terminal growth (2%), the P/E multiple (14x), the 50/50 weighting and the expected dividend (DKK 11.70, held at the 2025 level) are the author's assumptions, not calculated. They are marked in blue and can be changed in the model.
- **Bottom-up beta instead of regression beta.** The regression beta against the STOXX 600 is 0.56 with an R² of only 4% and a 95% interval of −0.17 to 1.29. It is statistically unreliable because Novo's share price is driven by company-specific news, so it is shown as a memo only.
- **ERP depends heavily on the period.** The 2006–2015 geometric premium is 2.4%, the 2016–2025 one 7.1%, and the standard error of the 20-year average is about 3.9pp. The geometric figure was chosen because it fits a multi-year DCF and agrees with the market-implied ERP.
- **Estimated dividend yields 2006–2012.** Adjusted STOXX 600 data was not available for these years, so the 2013–2025 average dividend yield (3.24%) is used.
- **Mixed dates.** Net debt (DKK 104bn) is from Q3 2026, while gross debt for the WACC weights and the balance-sheet ratios are from end-2025.
- **2026 one-offs.** Q4 2026 one-offs are unknown and assumed nil in the reported 2026E bridge. The 9M impairments (DKK 15.0bn) are not deducted from the fixed asset roll-forward, because with a fixed EBIT margin a lower asset base would only cut the D&A add-back and understate cash flow.
- **Peer multiple basis.** Peer P/Es use MarketScreener consensus net income (reported basis), consistent with valuing Novo on IFRS EPS. Company-defined "core" EPS would give lower multiples for peers with large amortisation charges, such as AstraZeneca.
- **Price target roll-forward.** The DCF leg assumes the share earns its cost of equity over the next 12 months; it does not re-forecast net debt or buybacks to Dec 2027.
- **Constant ratios.** NWC % of sales and the D&A rate are held at 2025 levels for the whole forecast.
- **Product model detail.** Revenue is forecast by product group, not by region. 2026E patient-years (~6.0m) are an estimate from Novo's patients-reached figure (5.6m on a 12-month basis, Sep 2026), which counts annual-dose equivalents. Only obesity is built as patients × price; more detail elsewhere would be false precision.
- **Excel data tables.** Scenarios and exit points use Excel's What-If data tables, which recalculate in Excel desktop (calculation mode Automatic). LibreOffice and Google Sheets do not recalculate them; the file ships with the values as of 16 Dec 2026. Two tests (arithmetic ERP, one-off 2027 price drop) cannot be run by a data table on the Products sheet and are recorded values.
- **CagriSema probability.** The 80% is a derived judgement, not an observed probability; the 37.7% break-even is conditional on all other base-case assumptions.
- **Data timing.** Market data is as of 15 December 2026. The model should be updated after the full-year 2026 results on 3 February 2027.
- **Not investment advice.** The project was prepared for learning and portfolio purposes only.
