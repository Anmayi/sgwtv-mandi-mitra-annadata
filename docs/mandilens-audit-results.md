# MandiLens – Technical Audit Results

## 1. Repository Details

- **Repository:** https://github.com/heybadrinath/MandiLens
- **Audited commit:** `7f1a6a1`
- **Audit date:** 30 December 2026
- **Audit type:** Read-only technical audit
- **Final assessment:** Strong architectural reference
- **Code reuse decision:** Not permitted based on the absence of a repository software licence.

## 2. Executive Summary

MandiLens is a useful architectural and methodological reference for SGWTV – Mandi Mitra Annadata.

Its strongest areas are:
- AGMARKNET data ingestion.
- Data provenance and caching.
- Data-quality validation.
- Market price analysis.
- Forecast evaluation.
- Automated testing and CI practices.

However, it has important limitations in price forecasting, unit validation, prediction calibration and variety-level data preservation.

SGWTV should independently implement suitable principles rather than reuse its code.

## 3. Market Data Ingestion

### Findings

- Uses AGMARKNET 2.0 through an API endpoint reported as `https://api.agmarknet.gov.in/v1`.
- Implements rate limiting and retry handling.
- Uses SHA-256 caching.
- Maintains data-quality validation.
- Reported cumulative records: 1,749,330.
- Reported accepted records: 1,743,890.
- Weekly refresh through GitHub Actions is evidenced.

### SGWTV decisions

- Study its ingestion architecture.
- Preserve source and retrieval timestamps.
- Maintain original government records.
- Record data transformations.
- Implement independent ingestion and validation.

## 4. Database and Data Quality

### Findings

- Uses Zstandard-compressed Parquet files and static JSON.
- Does not use a relational database.
- Published historical data aggregates away variety-level prices.
- Price and arrival units are assigned without sufficient source-unit verification.

### SGWTV decisions

- Preserve commodity and variety distinctions.
- Validate price and arrival units.
- Use a structured database appropriate for marketplace and market-intelligence requirements.
- Do not aggregate away information required for accurate comparisons.

## 5. Forecasting Evaluation

Reported holdout results:

| Model | MAE |
|---|---:|
| 5-report moving average | ₹489.75/quintal |
| MandiLens ML blend | ₹492.82/quintal |
| HistGradientBoosting | ₹554.40/quintal |

### Important observations

- The simple moving-average baseline outperformed the reported ML blend.
- The global HistGradientBoosting model also performed worse than the reported naive baseline.
- The blend's weights were grid-searched on the same selection folds used for promotion.
- Prediction intervals intended for 80% coverage achieved approximately 72.2% overall coverage.
- Some states had substantially lower coverage.

### SGWTV decisions

- Establish simple forecasting baselines first.
- Test models using chronological validation.
- Avoid data leakage.
- Compare models using identical datasets and forecast horizons.
- Evaluate performance separately by commodity and mandi.
- Display uncertainty only after calibration.
- Do not claim forecasting accuracy without reproducible evidence.

## 6. Security and Engineering

### Positive observations

- Strong HTTP security headers.
- Automated testing infrastructure.
- Python type checking and linting.
- Frontend tests.
- No committed secrets identified in the reported scan.

### Limitations

- Model artifact checksum verification was incomplete.
- CSV export lacked formula-prefix escaping.
- Some documentation referenced outdated or unused data artifacts.
- Live deployment status was not independently verified.

### SGWTV decisions

Study its automated testing, security headers and CI practices. Implement our own security and testing architecture.

## 7. Licence and Dependency Assessment

- No repository-level LICENSE file was found.
- README explicitly states that no software licence has been selected.
- Therefore, do not copy, modify, distribute or integrate MandiLens source code.
- Its frontend dependency tree includes LGPL-3.0-or-later, MPL-2.0 and CC-BY-4.0 components.
- Python lockfile did not provide complete licence metadata.

All SGWTV dependencies must undergo independent licence review.

## 8. Useful Ideas for SGWTV

1. Government mandi-data ingestion with provenance.
2. Data-quality and anomaly checks.
3. Common-date mandi comparisons.
4. Variety-level price preservation.
5. Chronological forecasting evaluation.
6. Simple baseline comparisons.
7. Prediction interval calibration.
8. Automated data and model testing.
9. Multilingual interface consistency.

## 9. Approaches SGWTV Should Avoid

1. Blindly assuming commodity units are uniform.
2. Removing variety-level information.
3. Selecting advanced ML models without baseline improvement.
4. Presenting poorly calibrated prediction intervals.
5. Making unsupported forecasting accuracy claims.
6. Reusing unlicensed source code.
7. Treating documentation claims as proof of deployment or adoption.

