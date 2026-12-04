# Notebooks

Updated: December 3, 2026.

Use the actual project at `/Users/iangoh/Desktop/CS150 - final project/Application` and its `Python (CS150 Financial Sentiment)` kernel / `.venv`. These notebooks preserve the user's completed interactive workflow; the model/evaluation implementations currently live here, while `src/financial_sentiment` remains an editable package scaffold.

## Notebook roles and completed work

| Notebook | Role |
| --- | --- |
| [00_environment_check.ipynb](00_environment_check.ipynb) | Environment checks and synthetic examples; no experimental performance estimate |
| [01_dataset_audit.ipynb](01_dataset_audit.ipynb) | Dataset audit, assisted development review, exact-duplicate removal, saved seed-42 assignments |
| [02_baselines.ipynb](02_baselines.ipynb) | Majority reference, LM dictionary variants, direction rules, threshold selection, shared evaluator |
| [02_baselines_submission.ipynb](02_baselines_submission.ipynb) | Submission copy with the illustrative examples definition restored before use; selected rule functions are unchanged |
| [03_tfidf_logreg.ipynb](03_tfidf_logreg.ipynb) | Adaptive 14-candidate comparison, training-only word_only_C20 selection, validation review/coefficients |
| [04_finbert.ipynb](04_finbert.ipynb) | Pinned financial-language initialization, fresh three-epoch fine-tuning, epoch-2 selection, validation review/export |
| [04_finbert_submission.ipynb](04_finbert_submission.ipynb) | Submission copy with metric checks moved after their definitions and obsolete recovery diagnostics removed; evaluator and metric adapter are unchanged |
| [05_final_evaluation.ipynb](05_final_evaluation.ipynb) | Saved-artifact validation replay, protocol freeze, four-comparator test prediction/scoring, configuration, six-case test review, figures |

## Resume from saved evidence

Data preparation, model development, final test evaluation, and the targeted test review are complete. Reuse [the saved assignments](../data/processed/phrasebank_75_agree_splits.csv) and selected artifacts. The full [final result folder](../outputs/runs/final_evaluation_20261129_161451_555957) contains original test metadata/labels, all four predictions, per-class metrics/matrices, configuration records, and figures.

Relevant existing paths:

- Preflight records: `/Users/iangoh/Desktop/CS150 - final project/Application/outputs/runs/preflight_20261129_155743_851481`.
- Final results: `/Users/iangoh/Desktop/CS150 - final project/Application/outputs/runs/final_evaluation_20261129_161451_555957`.
- Frozen protocol: [docs/FINAL_EVALUATION_PROTOCOL.md](../docs/FINAL_EVALUATION_PROTOCOL.md).

Reading the saved result CSVs is sufficient for result inspection and plotting. The completed prediction cell can reload its existing test CSV instead of doing inference. Its final-folder identifier comes from the protocol freeze timestamp.

## Execution limits and submission preparation

A full fresh-kernel **Run All** of the development notebooks has not been validated. Static inspection found these concrete state dependencies:

- In the original 02_baselines, the illustrative `examples` definition is commented out while the following `example_scores` cell still reads it. The submission copy restores that definition before use. The selected rule functions and saved predictions were separately verified.
- In the original 04_finbert, the `evaluate_predictions` cell includes synthetic adapter/recovery checks that refer to `compute_metrics`, `trainer`, and `RUN_DIR` created later in saved source order. The submission copy moves the synthetic adapter check after `compute_metrics` and removes obsolete recovery diagnostics. The original interactive history is documented in [Approach 3](../docs/APPROACH_3_FINBERT.md).
- In 05_final_evaluation, preflight-folder creation and protocol freezing are staged operations. Restarting the notebook from its beginning creates a new preflight path, while the authoritative protocol is already frozen. Resume using the existing recorded paths rather than treating every cell as a repeatable setup cell.
- Earlier data/run exports deliberately refuse overwriting. Model-training cells initiate real fitting; they are not required to read the completed outputs.
- Publication check (December 3): the original `02_baselines.ipynb` differs from its frozen bytes only in cell 11's saved `execution_count`. Its code is unchanged, but its current SHA-256 is `026f66a9098643168c6fd707ea4cd212d6c17d0371e7d195e06e4ee5fd19d01c`, rather than the archived `f76956093704710d65db06809ebf36a2257b62ef97350d72be20c443bf7697fb`. Exact-artifact replay therefore requires the verified original from the local `CS150_Code_20261128_122301.zip` backup. The frozen manifest and all saved final-result files remain unchanged; the notebook was left as supplied because restoration was not authorized.

The notebooks and JSON run records contain explicit local paths. A code-only ZIP without raw/processed resources and selected run artifacts is not a standalone reproduction. Document the required resources, setup, and path configuration for another machine before submission. Use the submission copies for the cleaned source ordering described above. These source-order fixes have been checked statically; a complete fresh-kernel execution remains unverified. The frozen artifact manifest refers to the original baseline notebook, so preserve that original alongside its submission copy.

## Interpretation records

[Approach 1](../docs/APPROACH_1_FINANCIAL_DICTIONARY.md), [Approach 2](../docs/APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md), [Approach 3](../docs/APPROACH_3_FINBERT.md), and [Methods](../METHODS.md) distinguish development selection from final test estimates. The 100-example development review, selected validation-error reviews, and targeted six-case test review all retain original labels and use label-visible assisted analysis; they are not independent annotation.

The frozen protocol and its archived snapshots record the state at freeze. Preserve them alongside the final run configuration; [the output guide](../outputs/README.md) describes those files.
