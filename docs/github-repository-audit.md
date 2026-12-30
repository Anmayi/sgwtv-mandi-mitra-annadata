# GitHub Repository Audit – SGWTV Mandi Mitra Annadata

Audit date: 30 December 2026

## 1. Market Intelligence References

| Repository | Purpose | Licence | Decision |
|---|---|---|---|
| heybadrinath/MandiLens | Market data, comparison, quality and forecasting | No licence found | Study only |
| rnav-crea/fasal-bhav | Multi-state price prediction | No licence found | Study only |
| blexyyyyy/mandi-sense | Maharashtra onion forecasting | No licence found | Study only |
| vicharanashala/Mandi | Multi-source mandi data pipeline | Not verified | Study only |

## 2. Market Access References

| Repository | Purpose | Licence | Decision |
|---|---|---|---|
| Harish115-dev/mitti_se_mandi | Maharashtra market access and transaction workflow | No licence found | Study only |
| sumit92669/CropConnect | Farmer-buyer marketplace and negotiation | MIT declared in README | Reuse candidate |
| amurto/farmer-portal | Farmer and buyer portal | MIT declared in README | Alternative reference |

## 3. Forecasting Framework

skforecast:
- Repository: https://github.com/skforecast/skforecast
- Software licence: BSD-3-Clause.
- Supports scikit-learn-compatible forecasting estimators.
- Candidate for chronological backtesting and prediction intervals.

## 4. Licence Policy

No code may be copied into SGWTV until:
1. The actual repository licence file is inspected.
2. Dependencies and their individual licences are reviewed.
3. Attribution requirements are recorded.
4. Compatibility with SGWTV's intended distribution and commercial use is established.

A public repository without an explicit software licence is not approved for code reuse.

## 5. Implementation Decisions

- Build our own unified market data pipeline.
- Evaluate forecasting approaches using identical datasets and chronological splits.
- Build our own model combination engine.
- Build our own net-realisation calculator.
- Build our own farmer-buyer matching and transaction workflow.
- Reuse third-party code only after licence approval.

## 6. Audit Limitations

This is an initial public repository and documentation audit, not a full source-code security review, dependency vulnerability scan, deployment verification or independent model validation.

Repository claims and reported model results must be independently tested before production adoption.
