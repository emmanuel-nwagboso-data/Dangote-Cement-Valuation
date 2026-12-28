# Dangote Cement Plc – Financial Forecasting and Valuation Model

**Ticker:** NGX: DANGCEM | **Sector:** Cement | **Price used:** ₦1,190.70 (23 December 2026) | **Model:** [Dangote_Cement_Valuation_Model.xlsx](Dangote_Cement_Valuation_Model.xlsx)

> Independent educational project. Not an official company valuation or investment advice.

## Project Overview

This project forecasts Dangote Cement’s income statement, balance sheet and cash flow for 2026–2030 and estimates its value per share with a discounted cash flow (DCF).

| Headline output | Result |
|---|---|
| Implied value per share | ₦661 |
| Market price | ₦1,190.70 |
| Upside / (downside) | (44.5%) |

## Company Background

Dangote Cement is a Nigeria-based, NGX-listed producer and Africa’s largest cement company, with operations in several African countries. It earns revenue mainly from cement and clinker sales. Value depends on sales volumes, pricing, energy and production costs, capital spending, currency movements and financing costs.

## Project Objectives

- Review 2024–2025 financial performance.
- Forecast revenue, margins and three financial statements.
- Estimate free cash flow and intrinsic value.
- Test sensitivity to the discount rate and terminal growth.

## Financial Modelling Methodology

| Area | Approach |
|---|---|
| Historical data | 2024A and 2025A, with some lines grouped |
| Revenue | Annual growth rate |
| Operating costs | Implied by the EBITDA margin |
| Balance sheet | Working capital and capex as % of revenue; tax and other liabilities held flat |
| Cash flow | Net profit, D&A, working capital, capex, debt repayment and dividends |
| Financing | Interest on opening debt and cash |
| Check | Balance sheet balances in forecast years |

### Historical Performance

| ₦bn | 2024A | 2025A |
|---|---|---|
| Revenue | 3,581 | 4,307 |
| EBITDA | 1,382 | 1,981 |
| EBITDA margin | 38.6% | 46.0% |
| Profit before tax | 733 | 1,533 |
| Net profit | 503 | 1,015 |

Revenue grew 20.3% and net profit roughly doubled in 2025.

## Valuation Methodology

Unlevered free cash flows for 2027–2030 and a Gordon growth terminal value are discounted to 31 December 2026 at the weighted average cost of capital (WACC). Cash is added, and debt, leases and noncontrolling interests are deducted.

REIT measures such as FFO, AFFO and NAV do not apply to a cement manufacturer. Earnings multiples alone can miss capital spending and working capital needs, which is why a DCF is used. Peer multiples are not part of this model.

## Key Financial Metrics

| Metric | Why it matters | Value |
|---|---|---|
| Revenue growth | Demand and pricing | 19% (2026E) |
| EBITDA margin | Operating efficiency | 46% (forecast) |
| Debt and leases / EBITDA | Leverage | 0.60x (2025A) |
| Terminal value / enterprise value | Reliance on long-term assumptions | 71% |
| EV / 2026E EBITDA | Implied multiple | 5.0x |
| WACC | Discount rate | 22% |

## Forecasting Assumptions

| Assumption | 2026E | 2027E | 2028E | 2029E | 2030E |
|---|---|---|---|---|---|
| Revenue growth | 19% | 15% | 13% | 11% | 10% |
| EBITDA margin | 46% | 46% | 46% | 46% | 46% |
| D&A / revenue | 5% | 5% | 5% | 5% | 5% |
| Capex / revenue | 12% | 12% | 12% | 12% | 12% |
| Working capital / revenue | 1.6% | 1.6% | 1.6% | 1.6% | 1.6% |
| Tax rate | 33% | 33% | 33% | 33% | 33% |

Other assumptions: WACC 22%, terminal growth 12%, interest on debt 20%, interest on cash 10%, ₦400bn debt repayment in 2026, and 70% profit payout from 2027. These are judgement, not company guidance.

## Valuation Results

| ₦bn | 2026E | 2027E | 2028E | 2029E | 2030E |
|---|---|---|---|---|---|
| Revenue | 5,125 | 5,894 | 6,660 | 7,392 | 8,132 |
| EBITDA | 2,357 | 2,711 | 3,064 | 3,401 | 3,741 |
| Net profit | 1,275 | 1,523 | 1,748 | 1,962 | 2,179 |
| Unlevered free cash flow | – | 1,194 | 1,351 | 1,502 | 1,653 |

| Valuation bridge | ₦bn |
|---|---|
| Enterprise value | 11,815 |
| Plus cash | 151 |
| Less debt and leases | (790) |
| Less noncontrolling interests | (100) |
| **Equity value** | **11,076** |
| **Value per share** | **₦661** |

## Sensitivity Analysis

Value per share (₦), by WACC (down) and terminal growth (across):

| WACC | 8% | 10% | 12% | 14% |
|---|---|---|---|---|
| 18% | 729 | 879 | 1,129 | 1,630 |
| 20% | 599 | 694 | 837 | 1,075 |
| 22% | 506 | 571 | 661 | 797 |
| 24% | 436 | 482 | 544 | 630 |
| 26% | 382 | 416 | 460 | 519 |

A higher WACC lowers value; higher terminal growth raises it. Weaker growth or margins would reduce cash flow and value.

## Key Findings and Investment Insights

- At base assumptions the DCF is well below the market price.
- The market price is reached only under more favourable assumptions, such as an 18% WACC with growth between 12% and 14%.
- Profitability improved sharply in 2025.
- Risks include currency volatility, inflation, energy costs, interest rates and demand.

## Model Review and Limitations

- WACC is an input and is not built from cost of equity and cost of debt.
- No volume, price or cost-line forecasts, and no country split.
- No scenario analysis or peer multiples.
- Historical figures should be checked against the audited annual report.

## Tools and Data Sources

- **Tools:** Microsoft Excel.
- **Sources:** Dangote Cement 2025 results and 9M 2026 interim results; [financial statement data](https://data.africanexponent.com/company/dangote-cement-plc/); [share price](https://koboterminal.com/stocks/DANGCEM).

## Project Structure

```
dangote-cement-valuation/
├── README.md
├── Dangote_Cement_Valuation_Model.xlsx   (Inputs, Three Statements, DCF, Sources)
├── data/    (optional)
└── docs/    (optional)
```

## Disclaimer

This is an independent educational financial modelling project, not affiliated with Dangote Cement, and not investment advice.
