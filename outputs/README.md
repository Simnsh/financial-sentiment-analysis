# Experiment outputs

Updated: November 29, 2026.

Generated run files under `runs/` and optional top-level `figures/` are Git-ignored. The completed final comparison stores its figures inside its own run folder. This guide indexes the existing evidence; it does not require rerunning completed experiments.

## Selected development artifacts

| Method | Existing local artifact |
| --- | --- |
| Dictionary | [Selected v1 thresholds (1, 1)](runs/dictionary_v0_v1_20261115_215807_169072/threshold_selection_20261120_122906_890227/selected_configuration.json); original rule implementation remains in [02_baselines.ipynb](../notebooks/02_baselines.ipynb) |
| TF-IDF + Logistic Regression | [Training-only word_only_C20 pipeline](runs/tfidf_logreg_20261124_082605_574359/selected_pipeline.joblib) and [14-candidate validation table](runs/tfidf_logreg_20261124_082605_574359/validation_comparison.csv) |
| FinBERT | [Selected fresh-run epoch-2 model](runs/finbert_20261126_135008_495283/selected_model) and [development experiment configuration](runs/finbert_20261126_135008_495283/experiment_config.json) |

Earlier interrupted/warm-start FinBERT runs remain development history and are excluded from the reported selected model. Selected artifacts were reused without refitting.

## Validation preflight and protocol freeze

Existing folder: [`runs/preflight_20261129_155743_851481/`](runs/preflight_20261129_155743_851481).

- [Preflight report](runs/preflight_20261129_155743_851481/preflight_report.json) and [517-row validation replay evidence](runs/preflight_20261129_155743_851481/validation_replay_predictions.csv): zero prediction mismatches for each selected method, matching summary/per-class metrics and exact matrices.
- [Artifact manifest](runs/preflight_20261129_155743_851481/artifact_manifest.json): 13 selected resource, implementation, configuration, pipeline/model/tokenizer, data, and checkpoint fingerprints.
- [Freeze record](runs/preflight_20261129_155743_851481/freeze_record.json): actual freeze time **2026-11-29T16:14:51.555957-05:00**, protocol/evidence hashes, and reviewed function definitions.
- [Archived original draft](runs/preflight_20261129_155743_851481/FINAL_EVALUATION_PROTOCOL.draft.md) and [frozen snapshot](runs/preflight_20261129_155743_851481/FINAL_EVALUATION_PROTOCOL.frozen.md).

The draft intentionally retains its pre-freeze pending wording and unchecked checklist. The preflight report's draft status also describes its own earlier save time. The [current authoritative protocol](../docs/FINAL_EVALUATION_PROTOCOL.md) and frozen copies have SHA-256 `3bb389a0a274ed75be53ffacbef01d1743d5c1930bf39a2cef71434f79a69779` and describe the freeze state, before any test predictions.

The archived copies preserve the original document bytes, including links written relative to the original docs directory. Use the authoritative protocol above for clickable relative references; resolve archived-copy links against that original location. Rewriting those snapshots would invalidate their frozen fingerprints.

## Final test evaluation

Existing folder: [`runs/final_evaluation_20261129_161451_555957/`](runs/final_evaluation_20261129_161451_555957). Its name is derived from the **protocol freeze timestamp**, not an elapsed-time measurement or prediction-start timestamp.

| Method | Test accuracy | Test macro-F1 | Correct / 517 | Errors |
| --- | ---: | ---: | ---: | ---: |
| Majority reference, always neutral | 0.620890 | 0.255370 | 321 | 196 |
| LM + direction fallback v1, thresholds (1, 1) | 0.705996 | 0.587558 | 365 | 152 |
| Word-only TF-IDF + Logistic Regression, C=20 | 0.816248 | 0.738575 | 422 | 95 |
| FinBERT, selected epoch 2 | 0.936170 | 0.922534 | 484 | 33 |

Important files:

- [`test_predictions.csv`](runs/final_evaluation_20261129_161451_555957/test_predictions.csv): all 517 original test rows and metadata/labels, four prediction columns, untruncated FinBERT token lengths, and truncation flags.
- [`test_comparison.csv`](runs/final_evaluation_20261129_161451_555957/test_comparison.csv): full-precision overall metrics, split, and support.
- `majority_neutral/`, `dictionary/`, `tfidf_logreg/`, and `finbert/`: each has `test_summary.csv`, `test_per_class.csv`, and `test_confusion_matrix.csv`. Together with the two files above, these are the **14 official result CSVs**.
- [`experiment_config.json`](runs/final_evaluation_20261129_161451_555957/experiment_config.json): fixed comparators/settings, environment, source checkpoint/revision, dataset/protocol hashes, 14 result-file fingerprints, and eight supporting-record fingerprints. SHA-256: `0805d19cc4601dce35ac44bb1754f684ebaf10bb441993ee9968fbdebbf5334c`.
- Eight supporting copies: frozen protocol, frozen method selection, artifact manifest, freeze record, preflight report, dictionary selected configuration, TF-IDF selected configuration, and FinBERT development configuration.

Every method uses all 517 rows and the fixed negative/neutral/positive class order. Confusion matrices have actual rows and predicted columns. FinBERT's post-freeze length audit found a maximum of **77 tokens** including special tokens and **0/517 truncated sentences (0.00%)** at the fixed cap of 160. Final prediction runtime was not recorded.

## Derived review and figure artifacts

- [`analysis/test_case_review.csv`](runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv): six targeted, seed-42, assistant-aided test-case observations with original labels/predictions, sampling categories/pool sizes, and source prediction-file hash. It is label-visible descriptive review, not independent annotation or a performance estimate.
- Comparison chart: [PNG](runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) and [PDF](runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf). Figure-generation code is in [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb).

The later review and figures are separate derived artifacts; the final configuration's official result-file list remains the original 14 CSVs. Preserve the frozen protocol, selected scientific settings, original labels, and earlier records while preparing report materials. Existing save-or-verify cells retain matching outputs on reruns.

## Packaging and interpretation

Data, selected weights, and generated run files are local resources and are not automatically included in a code-only submission ZIP. Link required artifacts and explain resource/setup requirements in the submission instructions. The [notebook guide](../notebooks/README.md) records current cell-order/state limitations.

The final comparison describes a sentence-level split with retained near-duplicate wording and unaudited prior checkpoint exposure; it is not evidence of article-level independence or guaranteed generalization to substantially different news. See [Methods](../METHODS.md) and the [three approach records](../README.md#approaches).
