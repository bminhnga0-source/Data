# Figure source data quality audit

Generated from `scripts/audit_figure_data.py`.

- overall_comparison.csv: no missing values.
- overall_comparison.csv: all checked columns are within [0, 100].
- overall_comparison.csv: all checked time, spread, and interval columns are non-negative.
- overall_comparison.csv: overall method comparison supports the stated reliability advantage.

- window_length_effect.csv: no missing values.
- window_length_effect.csv: all checked columns are within [0, 100].
- window_length_effect.csv: all checked time, spread, and interval columns are non-negative.
- window_length_effect.csv: derived metrics and monotonic trends are internally consistent.

- ablation_results.csv: no missing values.
- ablation_results.csv: all checked columns are within [0, 1].
- ablation_results.csv: all checked columns are within [0, 100].
- ablation_results.csv: all checked time, spread, and interval columns are non-negative.
- ablation_results.csv: ablation ordering supports the stated full-criteria advantage.

- robustness_summary.csv: no missing values.
- robustness_summary.csv: all checked columns are within [0, 100].
- robustness_summary.csv: all checked time, spread, and interval columns are non-negative.
- robustness_summary.csv: robustness gains and reductions are internally consistent.

- sensitivity_tests.csv: no missing values.
- sensitivity_tests.csv: all checked columns are within [0, 100].
- sensitivity_tests.csv: sensitivity values are complete and follow the expected degradation pattern.

- confidence_evolution.csv: no missing values.
- confidence_evolution_criteria.csv: no missing values.
- confidence_evolution.csv: all checked columns are within [0, 1].
- confidence_evolution_criteria.csv: all checked columns are within [0, 1].
- confidence_evolution.csv: confidence vectors are normalized for every time step.
- confidence_evolution_criteria.csv: first all-criteria convergence times are Correct convergence: 21, Delayed convergence: 32, Non-convergence: none.

- coverage_risk_curve.csv: no missing values.
- coverage_risk_curve.csv: all checked columns are within [0, 100].
- coverage_risk_curve.csv: coverage-risk sensitivity is internally consistent.

## Interpretation

- No missing values or invalid ranges were found in the figure source CSV files.
- The numerical figures are based on aggregate trial means and trial-level standard deviations/95% confidence intervals.
- The audit does not replace raw-simulation provenance. If the paper is submitted with a data availability package, trial-level outputs should be exported alongside these aggregate CSV files.