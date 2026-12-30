# SGWTV Mandi Mitra Annadata – Repository Deep Audit

Audit date: 30 December 2026

## 1. MandiLens

Repository: https://github.com/heybadrinath/MandiLens

Purpose:
- Official mandi data ingestion.
- Market price comparison.
- Data quality validation.
- Historical price analysis.
- Short-term forecasting.

### Dependencies

Python:
- duckdb
- httpx
- joblib
- polars
- pydantic
- scikit-learn

Development:
- mypy
- pytest
- pytest-cov
- ruff

Frontend:
- Next.js
- React
- TypeScript
- Recharts

Python requirement: >=3.12.

### Licence

No software licence selected in the repository README or project metadata.

### Decision

Use as an architectural and methodological reference only.

Do not copy, modify or redistribute its code without obtaining permission or an appropriate licence.

## 2. CropConnect

Repository: https://github.com/sumit92669/CropConnect

Purpose:
- Farmer and buyer registration.
- Produce listings.
- Buyer browsing.
- Offers and negotiation.
- Geospatial discovery.

### Dependencies

Backend:
- Express
- better-sqlite3
- bcryptjs
- cors
- dotenv
- jsonwebtoken
- nodemon

Frontend:
- React
- React DOM
- Vite
- Leaflet
- React Leaflet
- ESLint

### Licence

Root LICENSE file declares MIT.

The backend package.json declares ISC, which differs from the root licence.

This discrepancy requires clarification before code reuse.

### Repository hygiene

The repository includes a node_modules directory.

Dependencies should normally be installed from package manifests and lockfiles rather than committed as installed packages.

### Decision

Conditional reuse candidate.

Inspect source code, security, authentication, database schema and third-party dependency licences before approving any component for reuse.

## 3. SGWTV Implementation Decisions

### Market Intelligence
- Implement an independent mandi data pipeline.
- Preserve source provenance.
- Build market comparisons.
- Build historical price analytics.
- Evaluate forecasting models using chronological splits.

### Market Access
- Implement farmer and buyer profiles.
- Implement verified produce listings.
- Implement buyer procurement requirements.
- Implement enquiries, offers and negotiation.
- Implement farmer-buyer matching.

### Original Components
- Adaptive model combination engine.
- Net-realisation calculator.
- Farmer-oriented market decision interface.

## 4. Outstanding Verification

- Complete dependency licence audit.
- Vulnerability scanning.
- Source-code security review.
- Database schema review.
- Authentication and authorisation review.
- Deployment and maintenance verification.
- Independent model accuracy validation.

## 5. Final Reuse Policy

No external code will be integrated into SGWTV until its licence, dependency compatibility, security and suitability have been reviewed and documented.
