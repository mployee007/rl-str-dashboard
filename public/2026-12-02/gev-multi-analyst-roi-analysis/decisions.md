# Decisions — GEV Multi-Analyst ROI Analysis

## 2026-12-02

### Decision: Primary valuation framework
- **Context:** Three analyst reports with different methodologies (MS DCF, Morningstar DCF, Argus peer multiples + DCF)
- **Options considered:** Use MS only (most bullish), use Morningstar only (most detailed), blend all three
- **Decision:** Use Morningstar DCF as primary framework with MS and Argus as cross-validation. Present P/E-based analysis as sanity check.
- **Consequence:** Conservative base case anchored to WACC 9.0%. Bull case from MS uses WACC 7.5%.

### Decision: Accumulation tier methodology
- **Context:** User asked "where to accumulate the stock"
- **Options considered:** Technical support levels only, DCF discount to FV only, blended approach
- **Decision:** Use Morningstar star-rating framework (5-Star at 50% discount for Very High uncertainty, 4-Star at 30% discount) overlaid with recent technical support levels
- **Consequence:** Clear, defensible accumulation zones with explicit rationale tied to an established rating methodology

### Decision: EPS estimates for forward projections
- **Context:** Significant divergence between Argus 2026 EPS ($32.00) and Morningstar adjusted EPS ($17.30)
- **Options considered:** Use Argus (higher, includes one-time items), use Morningstar (lower, adjusted), blend
- **Decision:** Use Morningstar adjusted EPS as base case; the divergence is explained by M&A charges/credits and one-time gains
- **Consequence:** More conservative ROI projections that don't rely on non-recurring items