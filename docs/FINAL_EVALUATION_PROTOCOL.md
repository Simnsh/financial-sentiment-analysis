# Final evaluation protocol

Prepared: November 26, 2026.

**Status: Frozen.** Preflight checks passed. No test predictions had been generated at the freeze timestamp.

## Task and data

Classify English financial sentences as negative, neutral, or positive, following Financial PhraseBank's investor perspective and using only explicitly stated sentence information. Sector attribution and stock-return prediction are outside this evaluation.

Project root: `/Users/iangoh/Desktop/CS150 - final project/Application`. All project paths below are relative to this root unless stated otherwise.

Use the existing file: `data/processed/phrasebank_75_agree_splits.csv`.

Split-file SHA-256: `5bc2e0900dff47f370f121f49b82cbf183f3d6a1fd430b9cdf9dee44beed8c21`.

Use only rows whose saved `split` is `test` for final evaluation: **517 sentences**, comprising 63 negative, 321 neutral, and 133 positive.

Preserve saved assignments, exact texts, sentence IDs, and original labels. Do not resplit, remove retained near-duplicates, or change split seed 42. Test labels are used for scoring after the methods and protocol are frozen, not for fitting or selection.

## Selected methods

The selection record is [frozen_methods.json](../outputs/runs/finbert_20261126_135008_495283/frozen_methods.json). The method records describe development choices and limitations: [Approach 1](APPROACH_1_FINANCIAL_DICTIONARY.md), [Approach 2](APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md), and [Approach 3](APPROACH_3_FINBERT.md).

### Dictionary

Use **LM + direction fallback v1**, with positive and negative threshold magnitudes **(1, 1)**. Preserve the rules and preprocessing implemented in [02_baselines.ipynb](../notebooks/02_baselines.ipynb).

Selected configuration: `outputs/runs/dictionary_v0_v1_20261115_215807_169072/threshold_selection_20261120_122906_890227/selected_configuration.json`.

Dictionary source: `data/raw/loughran_mcdonald/Loughran-McDonald_MasterDictionary_1993-2025.csv`, SHA-256 `e2d1328682bab7d2187684fb9f5420bb730401c9eefc00daf835edd203f4859d`. Category flags greater than zero define membership.

Preserve lowercase normalization, curly-to-straight apostrophe replacement, and the saved `[a-z]+(?:'[a-z]+)?` token pattern. Count positive minus negative LM occurrences. Apply direction fallback only when both LM sentiment match lists are empty; retain the saved measure/direction forms, optional auxiliary pattern, and negation skip rule. Scores at least 1 are positive, at most -1 negative, and zero neutral. Reuse the existing implementation and selected JSON rather than rewriting its rules from this description.

Reuse the existing dictionary and direction rules; do not introduce new terms, negation rules, scoring, or thresholds from test observations.

### TF-IDF + Logistic Regression

Use the saved training-only **word_only_C20** pipeline:

`outputs/runs/tfidf_logreg_20261124_082605_574359/selected_pipeline.joblib`.

Keep its fitted vocabulary, IDF, preprocessing, classifier weights, and settings. Use the saved pipeline's `predict` method on exact stored sentences. Its established representation is lowercase word unigrams with contraction-preserving tokenization, no stop-word removal or stemming, raw term frequency, smoothed IDF, and L2 normalization. The saved vectorizer token pattern and full parameters are recorded in `outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/config.json`; the serialized pipeline is authoritative for execution. Its 6,621-feature vocabulary and multinomial Logistic Regression weights (L2, C=20, lbfgs) remain fixed. Unknown words are handled by the existing vectorizer.

Verify that the pipeline's classes are `negative`, `neutral`, `positive`; use its returned string labels. Do not call `fit` or `fit_transform` on validation or test examples.

### FinBERT

Use the saved fresh-run **epoch-2 model and tokenizer**:

`outputs/runs/finbert_20261126_135008_495283/selected_model/`.

The source initialization was `yiyanghkust/finbert-pretrain`, revision `88ab954a39ea6d3ce2b62cff086dd5ad1172c664`. The selected export corresponds to `checkpoint-302` from `finbert_20261126_135008_495283`, not the earlier warm-start recovery run.

Preserve special tokens, truncation at **160 tokens including special tokens**, and dynamic padding. Use evaluation batch size **4**, float32, and the established Apple MPS device. Run inference in evaluation mode without gradient updates.

Load both model and tokenizer from this local export with `local_files_only=True`; do not fetch a source checkpoint or substitute a cached remote version. Preserve the tokenizer's saved lowercasing and rules, with exact stored sentences as input and no additional cleaning. Explicitly pass the fixed 160-token maximum rather than relying on the tokenizer's generic `model_max_length` metadata.

Verify and use the saved label mapping: negative = 0, neutral = 1, positive = 2. Select the maximum logit along the class axis; exact ties use the first index in that mapping. No calibration or test-selected decision threshold is introduced. Use sequential, non-shuffled batches and preserve sentence-ID alignment. Do not pass reference test labels into prediction logic.

### Additional reference

Always predict **neutral**, as selected from the training-label majority. Do not choose a new majority class from test labels.

### Selection policy

Do not train, refit on training plus validation, alter rules, calibrate scores, or select new settings using test results. Preserve the original selected training-only models and the saved assignments.

## Common scoring rules

All methods must predict the same test sentence IDs, with one prediction per sentence, and be aligned with the same original reference labels. Verify IDs and alignment rather than assuming that separately created tables have the same row order.

Use the existing `evaluate_predictions` function from the development notebooks:

- **Primary metric:** macro-F1.
- **Additional metrics:** accuracy and per-class precision, recall, F1, and support.
- **Label order:** negative, neutral, positive.
- **Undefined metrics:** `zero_division=0`.
- **Confusion matrix:** rows actual, columns predicted.

Each method retains its established preprocessing; identical tokenization across methods is not required. Do not assume an evaluation package module exists; preserve the shared function's definitions when preparing the final-evaluation code.

After freezing the protocol, measure each test sentence using the saved tokenizer with special tokens included, `truncation=False`, and no padding. Define `was_truncated = untruncated_token_length > 160`; a sentence of exactly 160 tokens is not truncated. Report the count and percentage out of 517, including zero if applicable, and save each sentence's original token length and truncation flag with its prediction. Batch padding does not count as truncation. Actual FinBERT prediction still uses the fixed 160-token cap and dynamic padding.

Keep truncated examples in the same overall evaluation denominator for all four comparators. Do not choose a new length or discard examples using test observations. Any truncation-related error discussion is descriptive, not another selection experiment.

## Development-only saved-artifact reuse check

This check is required before the final freeze and uses validation rows only. Run FinBERT in a separate fresh Python process so the check cannot accidentally use the already trained in-memory notebook model. Load only the local selected model/tokenizer, with downloads disabled; do not resume training or load an optimizer. The dictionary requires its saved resource, configuration, and unchanged rule functions rather than a fitted classifier. Load the existing TF-IDF joblib pipeline without fitting it.

Compare the reloaded methods' validation predictions against these existing exports:

| Method | Reference export | Prediction column |
| --- | --- | --- |
| Dictionary | `outputs/runs/dictionary_v0_v1_20261115_215807_169072/threshold_selection_20261120_122906_890227/validation_predictions.csv` | `prediction_p1_n1` |
| TF-IDF | `outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/validation_predictions.csv` | `predicted` |
| FinBERT | `outputs/runs/finbert_20261126_135008_495283/validation_predictions.csv` | `prediction` |

Acceptance requires exactly 517 unique validation sentence IDs, matching ID sets, exact sentence texts and original labels, valid class labels, and zero prediction mismatches for each selected method after alignment by sentence ID. Recomputed confusion matrices must match the saved matrices; summary and per-class metrics must agree to the precision of the saved exports. Matching summary scores alone is insufficient. Floating-point logits need not be bitwise identical, but any changed predicted label must be investigated before proceeding.

Save a development-only preflight report with package versions, execution settings, reference-export paths, and mismatch counts. Hash the dictionary resource, rule implementation, selected configuration, TF-IDF pipeline, and FinBERT model/tokenizer/configuration files in an artifact manifest. Compare the selected FinBERT weights with `checkpoint-302` and verify its recorded selection provenance. Keep that manifest unchanged through final prediction. Do not uncheck or claim completion of these checks merely because the artifact paths exist.

If a check fails, stop before accessing test inputs for prediction. Resolve local artifact, mapping, or implementation issues against the existing development evidence without training or selecting a different method. Record the resolution; do not silently accept a different predictor.

## Test use and saved evidence

Complete the preflight checklist and mark this protocol **Frozen** before inspecting test token lengths or generating test predictions. Record the actual freeze timestamp with its timezone, the protocol SHA-256, and the selected-artifact manifest. The existing `frozen_methods.json` records method selection; it does not establish that the final-protocol preflight has passed.

For final prediction, retain the saved test-row order as the canonical order, verify 517 unique sentence IDs and the recorded class support, and require exactly one valid prediction from each comparator for every ID. Abort on missing, duplicate, extra, or misaligned predictions. Compute each method's metrics over all 517 rows, with no method-specific exclusions.

Evaluate the fixed methods without test-guided tuning. Document any technical failure and rerun, including the reason and changes required; do not silently select among runs based on test scores.

Save results in a new timestamped folder under `outputs/runs/`, separate from development exports. Include:

- A copy of the frozen protocol and selected-method record.
- Checksums of the actual selected artifacts and their configurations, plus environment/package versions.
- Sentence IDs, original labels, and predictions for every method; retain exact sentences and source metadata for review.
- Overall metrics, per-class metrics, and confusion matrices.
- A final comparison table with method, evaluation split, support, accuracy, and macro-F1. Keep full numerical precision in machine-readable exports and round only displayed report tables.
- FinBERT untruncated token lengths, per-row truncation flags, and aggregate truncation count/percentage.
- A run configuration identifying all four comparators, fixed preprocessing and mappings, artifact hashes, and device, dtype, batch size, and package versions. Record prediction runtime with a stated measurement scope if reported; do not present a single timing observation as a hardware benchmark.

Inspect test errors after producing the fixed comparison. Use the analysis for reporting, while preserving the evaluated methods and original labels. Describe any interpretive uncertainty without treating assisted review as independent reannotation.

## Interpretation and limitations

Report checkpoint-provenance uncertainty and retained near-duplicate wording across splits. The split is sentence-level; article-level independence and complete absence of prior model exposure are not established.

The chosen HKUST pretraining release does not document PhraseBank sentiment fine-tuning, but possible prior text overlap remains unaudited. A fresh project split cannot erase a downloaded model's prior exposure. The checkpoint's weight-license scope remains documented in the Approach 3 record; this protocol does not resolve it.

Of 31 flagged retained near-duplicate pairs, seven cross training/validation, one crosses training/test (pair 36), and 23 remain within a split. Preserve that policy and report that recurring wording can make results optimistic for substantially different news. Article/journalist IDs are unavailable.

Validation results reflect development and model selection. Report final test results separately and do not claim stock-return prediction, unseen-sector generalization, or statistical significance from a method ranking alone.

## Preflight checklist

- [x] Verify the saved split-file checksum.
- [x] Verify selected artifact paths, configurations, and label mappings.
- [x] Reload saved methods and reproduce validation predictions without retraining, including FinBERT in a fresh process with downloads disabled.
- [x] Save zero-mismatch validation preflight evidence and a selected-artifact hash manifest.
- [x] Confirm that final evaluation code performs no fitting or test-guided selection.
- [x] Mark this document Frozen and record the freeze date/time before generating test predictions.

Freeze date/time: **2026-11-29T16:14:51.555957-05:00 (America/New_York)**.

Preflight evidence directory: `/Users/iangoh/Desktop/CS150 - final project/Application/outputs/runs/preflight_20261129_155743_851481`.
Freeze record: `/Users/iangoh/Desktop/CS150 - final project/Application/outputs/runs/preflight_20261129_155743_851481/freeze_record.json`.
