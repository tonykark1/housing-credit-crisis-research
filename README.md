# Housing, Credit, and Financial Crises

## Working paper

**When Does a Housing Boom Become Dangerous? Credit-Financed Housing Booms and Financial Crises, 1870–2020.**

## Research question

When does a housing boom become systemically dangerous?

The project tests whether house-price appreciation is substantially more crisis-prone when it is accompanied by credit expansion, using the Jordà–Schularick–Taylor Macrohistory Database and a sequence of increasingly demanding validation exercises.

## Current headline result

The central finding is that house-price growth alone is not the key signal. Crisis risk rises when housing appreciation coincides with credit expansion.

The research currently includes:

- country and year fixed-effects crisis regressions;
- housing × credit interaction models;
- mortgage vs business-credit decompositions;
- historical-regime heterogeneity;
- leave-one-country-out robustness;
- wild-cluster bootstrap inference;
- economic-magnitude and marginal-effect analysis;
- local-projection follow-up outcomes;
- leakage-safe pseudo-real-time crisis forecasting;
- GAM, Elastic Net, Random Forest, and XGBoost benchmarks;
- probability calibration and failure audits.

## Pseudo-real-time benchmark

The current leakage-safe 3-year early-warning experiment gives the housing × credit interaction approximately:

- raw AUROC: **0.657**
- raw AUPRC: **0.213**
- unconditional crisis prevalence: **0.0685**

This is a ranking result, not yet a claim of final externally validated forecasting performance.

## Current phase

**Nested chronological ML tuning + leakage-safe calibration.**

The next steps are unique crisis-episode detection, paired bootstrap inference for OOS metric differences, external validation, production refactoring, and paper/portfolio packaging.

## Progress tracking

See the GitHub Issues tab. **Issue #1** is the master roadmap.

## Research standard

The project is designed around strict chronological evaluation and explicit leakage controls. Forecast targets must be fully matured before they enter training or calibration, preprocessing is estimated on historical training data only, and model failures are audited rather than silently replaced.

## Status

Research in progress. Results and repository structure will evolve as validation stages are completed.
