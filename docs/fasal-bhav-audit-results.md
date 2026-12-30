# Fasal Bhav – Technical Audit Results

## 1. Repository Details

- Repository: https://github.com/rnav-crea/fasal-bhav
- Audited commit: `18d9def`
- Audit date: 30 December 2026
- Audit type: Read-only technical audit
- Final assessment: Limited architectural reference
- Code reuse: Not permitted based on the absence of a software licence.

## 2. Executive Summary

Fasal Bhav provides useful lessons about government data ingestion, price forecasting and data presentation.

However, the audit identified significant weaknesses in calendar-aware feature engineering, onion forecasting performance, weather-location selection and API security.

It should be treated as a research reference and cautionary example, not as an implementation template.

## 3. Data Sources

The repository integrates:
- data.gov.in API resource `9ef84268-d588-465a-a308-a864a43d0070`.
- Manual AGMARKNET CSV imports.
- Open-Meteo historical weather data.

Important limitations:
- Government API integration is snapshot-oriented.
- Arrival data comes from manual AGMARKNET imports.
- Missing arrivals are filled using a three-month median without an explicit imputation flag.
- The MSP field contains no non-zero values in the audited dataset.

### SGWTV decisions
- Preserve original data.
- Record source and retrieval timestamps.
- Mark imputed values explicitly.
- Keep official and estimated values separate.
- Verify data units and market-level coverage.

## 4. Dataset and Feature Engineering

Audit findings:
- 4,351 dataset rows.
- 84 state-commodity series.
- 50 missing-month jumps across 14 series.
- Two rows violate the expected minimum price ≤ modal price ≤ maximum price relationship.

The feature engineering uses row-based shifts that assume consecutive monthly records.

This can produce incorrect lag features when months are missing.

### SGWTV decisions
- Use calendar-aware lag generation.
- Check missing months before generating lag features.
- Validate price relationships.
- Add automated data-integrity tests.

## 5. Weather Data

The repository uses one capital-city coordinate per state.

For Maharashtra Onion, it uses Mumbai coordinates rather than a relevant onion-growing or trading location such as Nashik or Lasalgaon.

### SGWTV decisions
- Do not substitute state-capital weather for mandi-level weather.
- Weather intelligence belongs to the other project team members.
- Our market module should not depend on unverified weather-location assumptions.

## 6. Forecasting Performance

Reported evaluation results:

| Commodity | Accuracy | Stable baseline |
|---|---:|---:|
| Overall | 52.0% | 41.2% |
| Tomato | 56.4% | Not specified here |
| Potato | 60.1% | 55.2% |
| Onion | 38.8% | 42.7% |

Additional findings:
- Test dataset: 1,664 rows.
- Test target period: January 2025 to November 2026.
- Training uses a single static 19-month split.
- No rolling cross-validation was identified.
- No persistence or seasonal baseline was identified.
- Onion performance is below its stable-class baseline.
- Stable-class recall is 30.9% at the reported probability threshold.

### SGWTV decisions
- Do not adopt the Fasal Bhav onion model.
- Evaluate models using chronological and rolling-origin validation.
- Compare against naive and seasonal baselines.
- Evaluate onion independently.
- Report MAE, RMSE, WAPE and directional accuracy where appropriate.
- Do not claim accuracy without reproducible evaluation.

## 7. Security and Engineering

Findings:
- Unauthenticated `/api/reload` endpoint.
- Reload endpoint clears cached data and reloads model pickle files.
- CORS configuration is overly permissive.
- No GitHub Actions CI directory was identified.
- Three Python requirements files have dependency drift.
- No Python lockfile was identified.
- No leaked secrets were identified in the reported scan.

### SGWTV decisions
- Require authentication and authorisation for administrative operations.
- Avoid unsafe model-loading approaches.
- Use controlled dependency versions.
- Introduce automated testing and security checks.

## 8. Project Scope Limitations

Fasal Bhav primarily provides state-month-level commodity analysis.

It does not provide:
- Mandi-level price comparison.
- Variety-level market intelligence.
- Net-realisation calculations.
- A complete farmer-buyer marketplace.
- A relational database.
- Authentication and role management.
- Multilingual support.

These are important areas where SGWTV must develop its own capabilities.

## 9. Licence Assessment

- No repository-level LICENSE file was found.
- No software licence declaration was identified in the README.
- Do not copy, modify, distribute or integrate its source code.
- Review third-party dependency licences independently.

## 10. Useful Ideas for SGWTV

1. Government data ingestion patterns.
2. Snapshot archiving.
3. Data freshness indicators.
4. Explicit imputation flags.
5. Calendar-aware lag features.
6. Crop-specific forecasting evaluation.
7. Baseline comparisons.
8. Independent security and testing architecture.

## 11. Approaches SGWTV Should Avoid

1. Row-based lags that ignore missing months.
2. State-capital weather as a substitute for local conditions.
3. Forecast models that underperform simple baselines.
4. Unmarked imputed data.
5. Unauthenticated administrative APIs.
6. Pickle-based model loading without appropriate safeguards.
7. State-level averages as substitutes for mandi-level intelligence.
8. Unlicensed source-code reuse.

## 12. Final Recommendation

**Limited architectural reference – research and lessons learned only.**

Fasal Bhav is useful for understanding data ingestion and forecasting pitfalls. Its onion model is not suitable for adoption based on the reported evaluation.

SGWTV will independently implement mandi-level market intelligence, calendar-aware data processing, transparent data provenance and properly validated forecasting.

No Fasal Bhav source code is approved for direct reuse.
