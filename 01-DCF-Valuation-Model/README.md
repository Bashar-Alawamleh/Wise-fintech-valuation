# Wise plc — DCF & Comparable Companies Valuation

A financial valuation workbook (`Wise_FinTechValuation_FinalDCF.xls`) modeling **Wise plc** across a 4-year projection period (2025–2028) using a Discounted Cash Flow (DCF) model and a trading multiples benchmark[cite: 1].

---

## Valuation Summary

| Valuation Approach | Enterprise Value | Equity Value | Key Parameters |
| :--- | :--- | :--- | :--- |
| **DCF Valuation** | €5,519.26M | **€7,843.86M** | WACC: 10.79% \| Terminal growth ($g$): 2.50% \| Horizon: 4 years |
| **Comparable Companies (2025)** | €4,177.73M | **€4,737.13M** | EV/Sales: 2.56x \| EV/EBITDA: 8.50x |
| **Average (DCF & Comps)** | — | **€6,290.49M** | Equal-weighted average equity value |

### DCF Equity Bridge
* PV of Cash Flows (2025–2028): €1,279.32M
* PV of Terminal Value: €4,239.93M
* Surplus Assets: €1,400.00M *(€1,484.00M in the comparables bridge)*
* Minorities: €0.00M
* Net Financial Position: -€924.60M
* **Implied Equity Value:** **€7,843.86M**[cite: 1]

---

## Financial Projections & Cost of Capital

### Projected Financials (2025–2028)

| Line Item | 2025 | 2026 | 2027 | 2028 |
| :--- | :--- | :--- | :--- | :--- |
| **Sales Growth** | 15.0% | 18.0% | 16.0% | 14.0% |
| **Sales** | €1,211.90M | €1,430.04M | €1,658.85M | €1,891.09M |
| **EBITDA** | €618.00M | €700.80M | €845.92M | €964.35M |
| **EBIT** | €579.60M | €655.49M | €793.36M | €904.43M |
| **Net Income** | €416.70M | €472.69M | €574.41M | €656.35M |
| **Cash Flow** | €332.70M | €370.91M | €453.97M | €516.98M |[cite: 1]

### Cost of Capital
* Risk-Free Rate ($R_f$): 3.98%
* Market Risk Premium ($R_m$): 6.00%
* Beta: 1.14 input / 0.85 final beta applied
* Cost of Equity: 10.82%
* Cost of Debt: 13.60% pre-tax / 10.20% after-tax (25.00% tax rate)
* Capital Structure Weights: €312.40M debt / €7,180.00M equity
* **WACC:** **10.79%**[cite: 1]

---

## Repository Structure
* `README.md` — Model documentation and summary outputs
* `Wise_FinTechValuation_FinalDCF.xls` — Valuation workbook containing three tabs:
  * `DCF`: Cash flow discounting, terminal value, and equity valuation bridge
  * `Financials`: 2025–2028 P&L and cash flow schedules, peer comparables (PayPal, Block Inc., Adyen, Remitly, Euronet Worldwide), and valuation comparison
  * `Cost of capital`: Cost of debt, CAPM cost of equity, and WACC calculations[cite: 1]
