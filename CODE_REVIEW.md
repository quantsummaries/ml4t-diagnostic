# Evaluating Time Series Factors

**Use `ml4t.diagnostic.evaluation.factor` for time-series factor evaluation.** The main entry points are in `src\ml4t\diagnostic\evaluation\factor\`:

| Need | Code |
|---|---|
| Factor data container | `data.py` → `FactorData` |
| Static factor regression | `static_model.py` → `compute_factor_model()` |
| Rolling/time-varying exposures | `rolling_model.py` → `compute_rolling_exposures()` |
| Return attribution | `attribution.py` → `compute_return_attribution()` |
| Risk attribution | `risk.py` → `compute_risk_attribution()` |
| Model diagnostics | `validation.py` → `validate_factor_model()` |
| Unified workflow | `analysis.py` → `FactorAnalysis` |
| Advanced extensions | `timing.py`, `kalman.py`, `regularized.py` |

The public import surface is re-exported from:
- `src\ml4t\diagnostic\evaluation\factor\__init__.py`
- `src\ml4t\diagnostic\evaluation\__init__.py`

**Best examples in this repo:**
- `tests\test_evaluation\test_factor_analysis.py` — end-to-end `FactorAnalysis` workflow
- `tests\test_evaluation\test_factor_attribution.py` — return attribution usage
- `tests\test_evaluation\test_factor_validation.py` — factor model diagnostics
- `tests\test_evaluation\test_factor_static.py` and `test_factor_rolling.py` — static and rolling models
- `src\ml4t\diagnostic\evaluation\factor\__init__.py` — short docstring example using `FactorData` + `FactorAnalysis`

**Docs that point to usage examples:**
- `docs\book-guide\index.md` maps factor exposure workflows to book example `code/19_risk_management/04_factor_exposure.py`
- `docs\book-guide\case-studies.md` points to reusable helper `code/case_studies/utils/factor_attribution.py`
- `src\ml4t\diagnostic\AGENTS.md` and `docs\index.md` describe this as the factor attribution / portfolio analysis surface

If you meant **factor-style signal evaluation** rather than returns-based factor regression, use `src\ml4t\diagnostic\signal\core.py` via `analyze_signal()`, with a concrete example in `README.md`.

# Package dependencies

## Dependency layers for `src/ml4t/diagnostic/`

### Level 0 — no `ml4t.diagnostic` dependencies

1. - [x] `ml4t.diagnostic.errors`
2. `ml4t.diagnostic.logging`
3. `ml4t.diagnostic.backends`
4. `ml4t.diagnostic.core`
5. `ml4t.diagnostic.config`
6. `ml4t.diagnostic.validation`

### Level 1 — depends only on Level 0

7. `ml4t.diagnostic.caching` → `config`
8. `ml4t.diagnostic.splitters` → `core`, `config`
9. `ml4t.diagnostic.splitters.cpcv` → `splitters`, `core`
10. `ml4t.diagnostic.utils` → `config`, `splitters`
11. `ml4t.diagnostic.metrics` → `core`, `utils`

### Level 2 — bridge packages and cyclic visualization/evaluation pairs

12. `ml4t.diagnostic.results.barrier_results` → `results.base`
13. `ml4t.diagnostic.results.signal_results` → `results.base`, `utils`
14. `ml4t.diagnostic.results` → `barrier_results`, `signal_results`, `portfolio_results`, `event_results`, `multi_signal_results`, `sharpe_results`
15. `ml4t.diagnostic.reporting` → `results`
16. `ml4t.diagnostic.signal` → `results`
17. `ml4t.diagnostic.visualization.data_extraction` → `metrics`, `results`
18. `ml4t.diagnostic.visualization.dashboards` → `visualization.core`
19. `ml4t.diagnostic.visualization.backtest` → `results`
20. `ml4t.diagnostic.visualization.signal` ↔ `results.signal_results`
21. `ml4t.diagnostic.visualization.portfolio` ↔ `evaluation.portfolio_analysis`
22. `ml4t.diagnostic.visualization.factor` ↔ `evaluation.factor`
23. `ml4t.diagnostic.visualization.trade_shap` ↔ `evaluation.trade_shap`
24. `ml4t.diagnostic.visualization` → `metrics`, `results`, `signal`, `visualization.*`
25. `ml4t.diagnostic.evaluation.stats`
26. `ml4t.diagnostic.evaluation.stationarity`
27. `ml4t.diagnostic.evaluation.volatility`
28. `ml4t.diagnostic.evaluation.distribution` → `errors`, `logging`
29. `ml4t.diagnostic.evaluation.drift`
30. `ml4t.diagnostic.evaluation.trade_shap.hypotheses` → `config`
31. `ml4t.diagnostic.evaluation.trade_dashboard.export`
32. `ml4t.diagnostic.evaluation.trade_dashboard.tabs`

### Level 3 — orchestration and integration packages

33. `ml4t.diagnostic.evaluation.portfolio_analysis` → `metrics`, `visualization.portfolio`
34. `ml4t.diagnostic.evaluation.factor` → `config`, `visualization.factor`
35. `ml4t.diagnostic.evaluation.trade_shap` → `config`, `results`
36. `ml4t.diagnostic.evaluation.trade_dashboard` → `evaluation.trade_shap`, `visualization`
37. `ml4t.diagnostic.evaluation` → `results`, `metrics`, `splitters`, `visualization`, `caching`, `signal`
38. `ml4t.diagnostic.selection` → `evaluation`
39. `ml4t.diagnostic.integration` → `evaluation`, `metrics`, `visualization`, `config`, `results`
40. `ml4t.diagnostic` → everything above

## Key observations

- `results.signal_results` and `visualization.signal` form a cycle through the signal tear sheet/dashboard path.
- `evaluation.portfolio_analysis` and `visualization.portfolio` form a cycle around portfolio charts.
- `evaluation.factor` and `visualization.factor` form a cycle around factor charts.
- `evaluation.trade_shap` and `visualization.trade_shap` form a lazy-import cycle around the trade-SHAP dashboard.
- `evaluation` is the top-level orchestration package; it sits above metrics, results, splitters, signal, caching, and visualization.
