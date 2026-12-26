# Changelog

## v1.2.0 (second revision)

- Notebook 02, new sections: overlap between the seeds (5.7), sensitivity to the search ranges (5.8), and results with and without percentile clipping (5.9). Section 5.6 is their set-up.
- Notebook 02, Section 6.3: annual production (Table 9) now uses out-of-sample predictions, where each city is predicted by a model trained on the other six. This replaces the earlier in-sample estimate.
- Notebook 02, Section 4.2: lists the values of Table 5 next to the printed output. All other earlier cells and outputs are unchanged.
- Notebook 03: added the time-based split (train 2014–2015, test 2016), the hours lost if wind speed were required, and the analysis of the outage hours. The notebook now includes its original outputs.
- README: corrected the reason for not using wind speed in the DKASC data.
- `zenodo.json` renamed to `.zenodo.json`; version updated there and in `CITATION.cff`.

## v1.1.0 (revised manuscript)

- Notebook 02 now contains the final runs of the revised manuscript. The feature-group ablation (Table 3), the leave-one-city-out test (Table 6) and the time-based test (Table 7) use XGBoost Tuned, the best single model (Section 5.5).
- Removed exploratory cells that are not used in the paper:
  - a single-run Linear Regression and Decision Tree baseline (replaced by the five-seed evaluation);
  - the earlier LightGBM ablation;
  - a LightGBM seed check;
  - a single-seed per-city comparison and its bar chart;
  - a duplicate plotting cell that raised an error.
- Removed Colab-only upload cells. Colab download calls are skipped outside Colab, and all paths are set through `DATA_DIR`.
- Added English section headings and a table in the README that maps every table and figure to a notebook section.
- Added `CITATION.cff`, `.zenodo.json` and this changelog.

## v1.0.0

- First release accompanying the initial submission.
