# Approach 1: Financial dictionary baseline

Updated: November 29, 2026.

**Status:** Dictionary development, validation-based selection, saved-artifact replay, frozen final test evaluation, and the targeted cross-method test review are complete. The selected method remains **Loughran–McDonald plus direction fallback (`v1`)** with threshold magnitudes **(1, 1)**. Validation accuracy / macro-F1 remain **0.702128 / 0.589695**. Final test accuracy / macro-F1 are **0.705996 / 0.587558**: **365 correct and 152 errors out of 517 sentences**.

Implementation: [02_baselines.ipynb](../notebooks/02_baselines.ipynb). Related records: [Approach 2](APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md) and [Approach 3](APPROACH_3_FINBERT.md).

## Task and fixed data

Classify English financial sentences as negative, neutral, or positive using Financial PhraseBank's investor perspective and only explicitly stated sentence information. The selected source is Financial PhraseBank v1.0 `75_agree`. Five extra exact sentence-label occurrences were removed, keeping first source occurrences; all 3,448 retained sentence texts and labels are unchanged.

Reuse [the saved split assignments](../data/processed/phrasebank_75_agree_splits.csv), seed 42:

| Split      | Negative | Neutral | Positive | Total |
| ---------- | -------: | ------: | -------: | ----: |
| Training   |      294 |   1,499 |      621 | 2,414 |
| Validation |       63 |     321 |      133 |   517 |
| Test       |       63 |     321 |      133 |   517 |

Only training and validation were used for this development workflow. The majority reference uses training labels; training examples informed rule inspection; validation macro-F1 guided selection. These dictionary variants do not fit classifier weights.

The assignment-file SHA-256 recorded in the run configuration is `5bc2e0900dff47f370f121f49b82cbf183f3d6a1fd430b9cdf9dee44beed8c21`.

## Dictionary provenance

- Source: [official Loughran–McDonald Master Dictionary page](https://sraf.nd.edu/loughranmcdonald-master-dictionary/), whose recorded update was March 2026.
- File: `data/raw/loughran_mcdonald/Loughran-McDonald_MasterDictionary_1993-2025.csv`.
- Shape: 86,553 entries and 17 columns.
- SHA-256: `e2d1328682bab7d2187684fb9f5420bb730401c9eefc00daf835edd203f4859d`.
- Usage statement: free for academic research; commercial licensing requires contacting the authors. This statement does not establish unrestricted redistribution rights.
- Citation: Loughran, T., and McDonald, B. (2011). When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks. _The Journal of Finance_, 66(1), 35–65.

A category flag greater than zero denotes membership; the value records the year added rather than sentiment strength. Negative flags denote removals. Extracting current categories produced **347 positive words**, **2,345 negative words**, and **zero overlap**. Dictionary word/document frequency columns were not used as weights.

## Completed implementation

### Shared evaluation and majority reference

The shared `evaluate_predictions` function reports macro-F1, accuracy, per-class precision/recall/F1/support, and a confusion matrix. Class order is negative, neutral, positive; matrix rows are actual labels and columns predicted labels. Undefined metrics use `zero_division=0`.

Neutral is the majority training label (1,499 of 2,414). The reference therefore predicts neutral for every validation and final test sentence; the class was not selected from test labels. It is an additional reference outside the three main approaches.

### v0: LM word counting

Normalize to lowercase and replace curly apostrophes with straight apostrophes. Tokenize with `[a-z]+(?:'[a-z]+)?`; preserve contractions and repeated occurrences. Match exact word forms without stemming or lemmatization. Numbers/currency symbols are excluded and hyphenated expressions split.

```text
raw_score = positive match occurrences - negative match occurrences
score > 0: positive
score < 0: negative
score = 0: neutral
```

LM matching has no negation interpretation. A zero score can mean no sentiment matches or equal positive/negative counts; neither proves neutral meaning.

### v1: Direction fallback

Retain the LM score whenever either sentiment list has a match, including cases where those matches cancel. Only sentences with **no LM sentiment matches** are eligible for the direction fallback.

| Financial measure forms            | Orientation: sentiment contribution of an increase |
| ---------------------------------- | -------------------------------------------------: |
| profit, profits, revenue, revenues |                                                 +1 |
| cost, costs, loss, losses          |                                                 -1 |

Upward forms: `grow, grew, increase, increased, rise, rose`. Downward forms: `decline, declined, decrease, decreased, fall, fell`.

The supported pattern is a measure followed by an optional single `has`, `have`, or `had`, then a direction expression. Gaps are whitespace only, so the pattern does not skip punctuation, numbers, or arbitrary intervening words.

```text
pair contribution = measure orientation × movement
movement: +1 upward, -1 downward
fallback score = sum of accepted pair contributions
```

The direction matcher skips the entire input if a token is `no, not, never, neither, nor, cannot`, or ends in `n't`. This is conservative rule abstention, not general negation understanding. LM evidence remains unchanged. No accepted pairs means a zero fallback score.

### v2: Direction replacement

Find LM occurrences and direction pairs with character offsets in the same normalized text. End positions are excluded. Remove each LM contribution fully contained in an accepted pair span, add each pair's contribution, and retain LM evidence elsewhere.

```text
final_score = raw_score - removed_lm_score + direction_score
```

This can handle the synthetic `losses fell` example: replace LM `losses → -1` with the pair contribution `+1`. Unlike v1, v2 can also add direction evidence when other LM words appear elsewhere in the sentence.

The replacement experiment used the same vocabulary and matching patterns as v1. It changed **zero validation predictions** and provided no validation gain, so the simpler v1 was retained.

## Validation results

All rows below use the same 517 validation examples. These are development results, not final test estimates.

| Method                             |     Accuracy |     Macro-F1 |
| ---------------------------------- | -----------: | -----------: |
| Majority reference, always neutral |     0.620890 |     0.255370 |
| LM v0                              |     0.665377 |     0.520624 |
| Direction fallback v1              | **0.702128** | **0.589695** |
| Direction replacement v2           |     0.702128 |     0.589695 |

Selected v1 per-class results:

| Class    | Precision |   Recall |       F1 | Support |
| -------- | --------: | -------: | -------: | ------: |
| Negative |  0.539683 | 0.539683 | 0.539683 |      63 |
| Neutral  |  0.732824 | 0.897196 | 0.806723 |     321 |
| Positive |  0.672131 | 0.308271 | 0.422680 |     133 |

Selected v1 confusion matrix:

| Actual / Predicted | Negative | Neutral | Positive |
| ------------------ | -------: | ------: | -------: |
| Negative           |       34 |      27 |        2 |
| Neutral            |       15 |     288 |       18 |
| Positive           |       14 |      78 |       41 |

Positive recall remains limited: 41 of 133 positive sentences are correctly identified, while 78 are predicted neutral.

## Development inspections

For v0 validation sentences predicted neutral:

| Reference label | No LM matches | Equal nonzero positive/negative counts |
| --------------- | ------------: | -------------------------------------: |
| Negative        |            32 |                                      1 |
| Neutral         |           286 |                                      2 |
| Positive        |            90 |                                      1 |

Training no-match counts were 169 negative, 1,347 neutral, and 422 positive (1,938 total). The current matcher found direction pairs in 60 of those training sentences. This is recognized coverage, not prediction accuracy or exhaustive detection of financial direction.

Moving from v0 to v1 changed 19 validation predictions, all agreeing with the reference labels: six negative and thirteen positive corrections. Actual neutral predictions were unchanged. The changed-case patterns were `profit rose` (12), `profit decreased` (5), `profit fell` (1), and `revenue grew` (1). The gains therefore concentrate on recurring profit-direction wording rather than demonstrating broad language understanding.

In training, v2 replaced overlapping LM evidence in four sentences: three profit/profits-declined cases and one loss-increased case. All retained their negative predictions. Across all 2,414 training sentences, v2 changed one v1 prediction from positive to neutral; its reference label was negative, so it remained an error. Training accuracy was unchanged.

Synthetic examples checked replacement arithmetic and exposed the known `losses fell into three categories` false interpretation. Synthetic checks are not labeled PhraseBank evaluation results.

## Threshold comparison and selection

For positive threshold magnitude P and negative threshold magnitude N:

```text
score >= P: positive
score <= -N: negative
otherwise: neutral
```

Both magnitudes were drawn from `{1, 2}`; vocabulary, matcher, and v1 scores remained fixed.

|     P |     N |     Accuracy |     Macro-F1 | Negative F1 | Neutral F1 | Positive F1 |
| ----: | ----: | -----------: | -----------: | ----------: | ---------: | ----------: |
| **1** | **1** | **0.702128** | **0.589695** |    0.539683 |   0.806723 |    0.422680 |
|     2 |     1 |     0.663443 |     0.463287 |    0.539683 |   0.792208 |    0.057971 |
|     1 |     2 |     0.671180 |     0.440264 |    0.112676 |   0.785436 |    0.422680 |
|     2 |     2 |     0.632495 |     0.314660 |    0.112676 |   0.773333 |    0.057971 |

**Selection:** v1 with P = 1 and N = 1. Higher thresholds discarded useful score-magnitude-one evidence. These scores are evidence counts, not calibrated confidence values. The selected configuration is best among the tested candidates; v2 tied with identical validation predictions and was not selected because it adds complexity without observed gain.

## Frozen final test evaluation (November 29, 2026)

The [common evaluation protocol](../docs/FINAL_EVALUATION_PROTOCOL.md) was frozen at **2026-11-29T16:14:51.555957-05:00 (America/New_York)**, before test prediction and test-token-length inspection. Its SHA-256 is `3bb389a0a274ed75be53ffacbef01d1743d5c1930bf39a2cef71434f79a69779`.

In [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb), the saved dictionary rules, TF-IDF pipeline, and local FinBERT export each reproduced **517/517 saved validation predictions with zero mismatches**. Summary/per-class metrics matched at `rtol=atol=1e-12`, and confusion-matrix counts matched exactly. The [preflight report](../outputs/runs/preflight_20261129_155743_851481/preflight_report.json), [13-file artifact manifest](../outputs/runs/preflight_20261129_155743_851481/artifact_manifest.json), and [freeze record with reviewed function definitions](../outputs/runs/preflight_20261129_155743_851481/freeze_record.json) preserve the checks.

The unchanged selected methods and always-neutral reference were then evaluated on the **same 517 test sentence IDs**: 63 negative, 321 neutral, and 133 positive. Original saved order, texts, labels, and split seed 42 were retained. Every comparator returned one valid label per sentence; no test rows were excluded and no training, refitting, calibration, or test-based setting selection was performed. The prediction function accepted only sentence IDs and text; reference labels were attached afterward for scoring.

The dictionary was reused without fitting classifier weights or changing its word lists, direction rules, or selected thresholds. Full-precision test accuracy is **0.7059961315280464** and macro-F1 is **0.587557603686636**.

| Class    | Precision |   Recall |       F1 | Support |
| -------- | --------: | -------: | -------: | ------: |
| Negative |  0.557377 | 0.539683 | 0.548387 |      63 |
| Neutral  |  0.722359 | 0.915888 | 0.807692 |     321 |
| Positive |  0.755102 | 0.278195 | 0.406593 |     133 |

| Actual / Predicted | Negative | Neutral | Positive |
| ------------------ | -------: | ------: | -------: |
| Negative           |       34 |      29 |        0 |
| Neutral            |       15 |     294 |       12 |
| Positive           |       12 |      84 |       37 |

The diagonal totals **365/517 correct**, with **152 errors**. Positive recall is **37/133 = 27.82%**; the largest confusion is **84 actual positives predicted neutral**. Negative recall is 34/63 = 53.97%, and neutral recall is 294/321 = 91.59%. The neutral reference scores accuracy 0.620890 and macro-F1 0.255370 on this test split.

Validation and test results describe different sentence sets. Test macro-F1 is approximately 0.002138 below validation macro-F1; the selected rules remain unchanged.

### Dictionary cases in the shared test review

| Source row | Reference | Dictionary | TF-IDF   | FinBERT  | Observation                                                                                                                                                         |
| ---------: | --------- | ---------- | -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|        659 | positive  | neutral    | positive | positive | Finnair's 32.6% Asian-sector growth: Reported business growth supports the positive reference; it falls outside the narrow dictionary direction patterns.           |
|        366 | positive  | neutral    | positive | positive | Expected EPS of EUR 0.56, up from EUR 0.38: An explicit favourable EPS comparison is missed by the dictionary; its fallback does not parse EPS/up-from comparisons. |

The two growth/EPS cases fall outside the narrow fallback patterns. Their neutral dictionary outputs have zero net score; the review did not export a new token-by-token dictionary decomposition. The dictionary also agrees with the negative references for source rows 3450/3212 and the neutral references for 2239/801 in the same six-case review.

The [saved six-case test review](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) was selected **after the fixed test comparison**, with reference labels visible. Seed 42 sampled two rows from each explicitly chosen category after sorting candidates by sentence ID:

| Targeted category                                                     | Eligible rows | Sampled |
| --------------------------------------------------------------------- | ------------: | ------: |
| Actual positive; dictionary predicts neutral; FinBERT correct         |            76 |       2 |
| Actual negative; TF-IDF predicts a nonnegative class; FinBERT correct |            25 |       2 |
| Actual neutral; FinBERT predicts positive                             |            16 |       2 |

The six sentence IDs are distinct. The review records assistant-aided observations, the sampling method and pool sizes, and the source prediction-file fingerprint. Original texts, labels, predictions, rules, and model settings were preserved. This is targeted, label-visible descriptive analysis; it is not independent annotation, an accuracy estimate, or a representative sample of all errors. The full 517-sentence evaluation supplies the performance estimates. No new feature-contribution or neural internal-attribution analysis was performed for these test cases.

## Saved evidence

Paths below are relative to the Application folder. Generated run files are Git-ignored; this Markdown record preserves the findings independently of those local exports.

Base run, saved November 15, 2026:

- [Configuration](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/config.json).
- [Validation summary](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/validation_summary.csv).
- [Predictions and match explanations](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/validation_predictions.csv).
- [Nineteen changed predictions](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/changed_predictions.csv).
- The same folder contains v0/v1 per-class tables and confusion matrices.

Complete v2 run, saved November 20, 2026:

- [Configuration](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/v2_replacement_20261120_120842_761747/config.json).
- [Three-version comparison](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/v2_replacement_20261120_120842_761747/validation_comparison.csv).
- [Predictions](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/v2_replacement_20261120_120842_761747/validation_predictions.csv).
- This folder also contains v2 per-class metrics, confusion matrix, and a header-only changed-predictions CSV.

Threshold selection, saved November 20, 2026:

- [Selected configuration](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/threshold_selection_20261120_122906_890227/selected_configuration.json).
- [Threshold comparison](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/threshold_selection_20261120_122906_890227/threshold_comparison.csv).
- [Predictions for all four settings](../outputs/runs/dictionary_v0_v1_20261115_215807_169072/threshold_selection_20261120_122906_890227/validation_predictions.csv).

The three prediction exports each contain 517 validation rows with matching sentence IDs; selected (1, 1) predictions agree with v1, and v2 predictions agree with v1. The dictionary checksum matches the saved configuration. These checks read saved artifacts without rerunning notebook cells or models.

### Final evaluation artifacts

- [Final experiment configuration](../outputs/runs/final_evaluation_20261129_161451_555957/experiment_config.json): four comparators, fixed settings, environment, 14 result-file fingerprints, and eight supporting-record fingerprints.
- [Full-precision test comparison](../outputs/runs/final_evaluation_20261129_161451_555957/test_comparison.csv) and [all 517 test rows, original metadata/labels, four predictions, and truncation flags](../outputs/runs/final_evaluation_20261129_161451_555957/test_predictions.csv).
- Selected-method [test summary](../outputs/runs/final_evaluation_20261129_161451_555957/dictionary/test_summary.csv), [per-class metrics](../outputs/runs/final_evaluation_20261129_161451_555957/dictionary/test_per_class.csv), and [confusion matrix](../outputs/runs/final_evaluation_20261129_161451_555957/dictionary/test_confusion_matrix.csv).
- [Targeted six-case test review with notes and sampling details](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv).
- Overall comparison figure: [PNG](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) and [PDF](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf).
- Archived [frozen protocol](../outputs/runs/final_evaluation_20261129_161451_555957/FINAL_EVALUATION_PROTOCOL.md), [selected-method record](../outputs/runs/final_evaluation_20261129_161451_555957/frozen_methods.json), [artifact manifest](../outputs/runs/final_evaluation_20261129_161451_555957/artifact_manifest.json), [freeze record](../outputs/runs/final_evaluation_20261129_161451_555957/freeze_record.json), and [preflight report](../outputs/runs/final_evaluation_20261129_161451_555957/preflight_report.json).

## Limitations and remaining work

- Exact vocabulary and narrow patterns miss synonyms, longer expressions, numerical-only comparisons, and many financially meaningful events.
- LM does not interpret negation; direction-layer skipping is incomplete and can discard valid evidence elsewhere in the sentence.
- Adjacency does not establish grammatical attachment. Word sense, conditionality, attribution, and the `fell into` construction can produce misleading pairs.
- Equal contributions can cancel mixed evidence without considering its relative importance. v1 cannot correct existing wrong-sign LM matches because its fallback requires no matches.
- The retained near-duplicate policy permits recurring wording across splits. Of 31 flagged retained pairs, seven cross training/validation and one crosses training/test. Article/journalist IDs are unavailable; do not interpret results as evidence of article-level independence.
- The assisted 100-example development review is not independent annotation or an accuracy result. Its original labels remain preserved.

The selected dictionary experiment and common final evaluation are complete. Preserve the frozen rules, original split, and saved outputs. Remaining work concerns the final report, presentation, and code-submission preparation; the saved test review did not trigger rule changes.

## Research supporting the direction experiment

The custom rules are a simplified adaptation, not a reproduction of a published system or a component of the unmodified LM dictionary.

- [Malo et al., Good Debt or Bad Debt (2014 journal article; 2013 preprint)](https://arxiv.org/pdf/1307.5336): financial concepts, directional dependence, phrase structure, and Financial PhraseBank.
- [Moreno-Ortiz et al., SentiEcon (2020)](https://aclanthology.org/2020.lrec-1.623.pdf): direction-aware multiword templates, especially Section 3.3 and Table 2.
- [Park, Lee, and Cho (2021 preprint)](https://arxiv.org/abs/2106.05723): construction of a context-aware lexicon using direction-dependent word pairs.

## Explanation

For Approach 1, I used the financial sentiment dictionary(Loughran–McDonald). The baseline counts positive and negative word occurrences and subtracts the negative count from the positive count.

Word counting misses some financial relationships. For example, ‘revenue rose’ has no positive or negative matches in our LM lists, although it expresses a favorable revenue change.

I therefore added a small, manually specified direction-rule fallback. When neither LM sentiment list has a match, it looks for supported combinations of a financial measure and a direction expression, such as ‘revenue rose’ or ‘costs fell.’ The contribution depends on both the measure and its direction.

The example sentences were synthetic checks of the implementation, rather than sentences the classifier memorizes. I compared the variants on validation data and selected the fallback version, which achieved macro-F1 of approximately 0.590 and accuracy of 70.21%. Final test evaluation remains pending.
