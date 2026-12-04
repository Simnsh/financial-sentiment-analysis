# Approach 2: TF-IDF with Logistic Regression

Updated: November 29, 2026.

**Status:** Development comparison, selected-model interpretation, saved-pipeline replay, frozen final test evaluation, and targeted cross-method test review are complete. The selected configuration remains **word-only TF-IDF plus Logistic Regression, `word_only_C20`**. Validation accuracy / macro-F1 remain **0.854932 / 0.809966** (442 correct, 75 errors). Final test accuracy / macro-F1 are **0.816248 / 0.738575**: **422 correct and 95 errors out of 517 sentences**. The original training-only pipeline was reused without refitting.

Implementation: [03_tfidf_logreg.ipynb](../notebooks/03_tfidf_logreg.ipynb). Related records: [Approach 1](APPROACH_1_FINANCIAL_DICTIONARY.md) and [Approach 3](APPROACH_3_FINBERT.md).

## Task and fixed data

Classify English financial sentences as negative, neutral, or positive using Financial PhraseBank's investor perspective and only the sentence's explicit information. The source is Financial PhraseBank v1.0 `75_agree`. Five extra identical sentence-label occurrences were removed, keeping first source occurrences. All 3,448 retained sentence texts and reference labels remain unchanged.

Reuse [the saved sentence-level split assignments](../data/processed/phrasebank_75_agree_splits.csv), seed 42:

| Split                  | Negative | Neutral | Positive | Total |
| ---------------------- | -------: | ------: | -------: | ----: |
| Training               |      294 |   1,499 |      621 | 2,414 |
| Validation             |       63 |     321 |      133 |   517 |
| Test, final evaluation |       63 |     321 |      133 |   517 |

The split-file SHA-256 recorded in the experiment configuration and checked against the saved CSV is `5bc2e0900dff47f370f121f49b82cbf183f3d6a1fd430b9cdf9dee44beed8c21`.

The notebook loads only training and validation rows for development. It does not resplit, change the seed, or introduce shared split groups or connected-pair constraints. The prior assisted 100-example review remains reserved for development: 80 training, 20 validation, and none test. That review is not independent annotation or an accuracy result; original labels, including the uncertain cases, remain preserved.

## Implemented method

### TF-IDF representation

One scikit-learn `Pipeline` contains `TfidfVectorizer` followed by `LogisticRegression`. The vocabulary, IDF weights, and classifier weights are fitted only on the 2,414 training sentences. Validation uses the already fitted transformation and classifier. Tokens absent from the training vocabulary are ignored.

Preprocessing and representation settings:

- Lowercase within the vectorizer; stored sentence text remains unchanged.
- Token pattern: `(?u)\b\w+(?:['’]\w+)*\b`. It retains Unicode word characters, digits, single-character tokens, and contractions containing straight or curly apostrophes.
- No stop-word removal, stemming, lemmatization, accent stripping, or custom preprocessor. Negation-relevant tokens such as `no`, `not`, and contractions remain available as features.
- Word features: `(1, 1)` for unigrams, or `(1, 2)` for unigrams plus adjacent two-word phrases. The phrase setting includes both individual words and bigrams.
- Raw term frequency (`binary=False`, `sublinear_tf=False`), smoothed IDF (`use_idf=True`, `smooth_idf=True`), and L2 vector normalization (`norm='l2'`). Repeated token occurrences affect term frequency.
- `min_df=1`, `max_df=1.0`, and `max_features=None`; no additional document-frequency filtering or vocabulary cap.
- Punctuation is excluded by tokenization. Decimal points and hyphens separate tokens, while attached letters and digits can remain together. Numbers are tokens rather than interpreted financial magnitudes.

The learned vocabulary contains **6,621 features** for word-only models and **33,662 features** for words plus bigrams. Vocabulary size is unchanged across the tested C values within each feature setting.

### Logistic Regression and evaluation

The classifier uses multinomial Logistic Regression with `solver='lbfgs'`, an intercept, L2 regularization, `max_iter=1000`, `tol=0.0001`, and `class_weight=None`. The recorded scikit-learn 1.9.1 configuration has `l1_ratio=0.0`, with the version-specific default `penalty='deprecated'` resolving to L2. Full actual parameters, including defaults, are saved for each candidate. No class resampling or additional class weighting was applied.

`C` controls inverse regularization strength: larger C permits less strongly regularized weights. Increasing C does not guarantee better validation performance.

The `evaluate_predictions` definition from [02_baselines.ipynb](../notebooks/02_baselines.ipynb) is copied into the Approach 2 notebook. It reports accuracy, macro-F1, per-class precision/recall/F1/support, and a confusion matrix. Label order is `['negative', 'neutral', 'positive']`, undefined metrics use `zero_division=0`, and matrix rows are actual labels while columns are predicted labels.

## Candidate comparison and selection

The final comparison contains **14 configurations**: two feature settings crossed with `C` values **0.1, 0.5, 1, 5, 10, 15, and 20**. Other settings remain the same. Every fitted pipeline uses training data only, and selection uses validation macro-F1.

The grid expanded during development after validation results were inspected. Both feature settings were first evaluated at `C=1`; an initial error sample from that stage was reviewed before completing the comparison. The C candidates were expanded from the smaller initial plan, and 15 and 20 were added after earlier word-only results were observed. The same final seven C values were then evaluated for both feature settings. This is an adaptive development comparison rather than a claim that all 14 candidates were specified before seeing validation results.

Results below are rounded to six decimals; the exported comparison retains full precision.

|      C | Word-only accuracy | Word-only macro-F1 | Words + bigrams accuracy | Words + bigrams macro-F1 |
| -----: | -----------------: | -----------------: | -----------------------: | -----------------------: |
|    0.1 |           0.707930 |           0.459711 |                 0.696325 |                 0.432322 |
|    0.5 |           0.808511 |           0.707807 |                 0.783366 |                 0.666059 |
|      1 |           0.823985 |           0.744557 |                 0.820116 |                 0.739460 |
|      5 |           0.845261 |           0.793380 |                 0.833656 |                 0.784343 |
|     10 |           0.851064 |           0.806470 |                 0.841393 |                 0.798019 |
|     15 |           0.847195 |           0.801428 |                 0.847195 |                 0.804501 |
| **20** |       **0.854932** |       **0.809966** |                 0.845261 |                 0.802978 |

**Selection:** `word_only_C20`, using `ngram_range=(1, 1)` and `C=20`. It has the highest macro-F1 among the 14 tested configurations. The best phrase configuration is `words_and_phrases_C15`, with macro-F1 0.804501. The selected model's advantage is 0.005465 macro-F1 and four additional correct predictions. Word-only `C=10` is also close, at macro-F1 0.806470. These small differences do not establish statistical significance or a globally optimal C.

The selected run records **55 optimizer iterations** and **0.113004 seconds** of pipeline fit wall time, including TF-IDF and Logistic Regression fitting. This excludes validation prediction and export time and is a single timing observation, not a performance benchmark. The saved selected pipeline is the existing training-only fit; it was not refitted on training plus validation.

Environment at export: **Python 3.12.0**, **scikit-learn 1.9.1**, **pandas 3.1.0**, and **joblib 1.6.0**, using the Application folder's `.venv` and the `Python (CS150 Financial Sentiment)` kernel.

## Selected validation results

These are development results on the same 517 validation sentences used for Approach 1. The later frozen final test results are recorded separately below.

| Class    | Precision |   Recall |       F1 | Support |
| -------- | --------: | -------: | -------: | ------: |
| Negative |  0.895833 | 0.682540 | 0.774775 |      63 |
| Neutral  |  0.871429 | 0.950156 | 0.909091 |     321 |
| Positive |  0.789916 | 0.706767 | 0.746032 |     133 |

Selected confusion matrix:

| Actual / Predicted | Negative | Neutral | Positive |
| ------------------ | -------: | ------: | -------: |
| Negative           |       43 |      10 |       10 |
| Neutral            |        1 |     305 |       15 |
| Positive           |        4 |      35 |       94 |

The model identifies 43 of 63 negative and 94 of 133 positive sentences. The largest remaining confusion is positive to neutral, with 35 examples. There are 20 missed negatives, 39 missed positives, and 16 misclassified neutrals, totaling 75 errors.

Development reference comparison, using the selected [Approach 1 record](APPROACH_1_FINANCIAL_DICTIONARY.md):

| Method                                                             | Validation accuracy | Validation macro-F1 |
| ------------------------------------------------------------------ | ------------------: | ------------------: |
| Majority reference, always neutral                                 |            0.620890 |            0.255370 |
| Selected dictionary: LM + direction fallback v1, thresholds (1, 1) |            0.702128 |            0.589695 |
| Selected TF-IDF + Logistic Regression: word-only, C=20             |        **0.854932** |        **0.809966** |

The saved dictionary variants and their selection remain unchanged.

## Error inspection and feature interpretation

### Six-example selected-model review

Two errors were sampled reproducibly with seed 42 from each of three confusion categories: positive to neutral, neutral to positive, and negative to positive. The saved review retains exact sentences, stable SHA-256 sentence IDs, original labels, predictions, notebook row indices, and observations.

| Reviewed example                                       | Reference / Prediction | Observation                                                                                                                   |
| ------------------------------------------------------ | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Kemira joint-venture agreement                         | Positive / Neutral     | Expansion can support a favorable investor interpretation, but a financial benefit is not explicit.                           |
| TeliaSonera investment and coverage expansion          | Positive / Neutral     | Planned investment and wider coverage are stated; a financial payoff is not established. This example was also missed at C=1. |
| Arabized IT solutions and preferred-partner aspiration | Neutral / Positive     | Product description and promotional aspiration do not establish financial improvement.                                        |
| Absolute sales and pre-tax profit figures              | Neutral / Positive     | Reporting a profit without a comparison does not by itself show improvement.                                                  |
| Results burdened by increased and restructuring costs  | Negative / Positive    | An adverse financial effect is explicitly stated.                                                                             |
| Salcomp current loss versus previous-year profit       | Negative / Positive    | The period comparison explicitly indicates deterioration.                                                                     |

This is an assisted qualitative review of six selected validation errors with reference labels visible. It is not blind independent annotation, an accuracy estimate, or a measurement of how common each pattern is across the dataset. No sentence or reference label was changed. The first two observations record interpretive uncertainty rather than declaring their positive reference labels incorrect.

### Global coefficients and one exact score decomposition

The ten largest coefficients for each class were inspected and saved, together with all 6,621 features' three-class coefficients. Examples include `down`, `decreased`, and `fell` for the negative score; `increase`, `rose`, and `up` for the positive score; and `is`, `approximately`, and `includes` for the neutral score. Common words, names, and numeric tokens also receive learned weights.

Each feature has a separate coefficient for each class. A positive coefficient raises its associated class score; it does not mean the feature has positive sentiment. In a particular sentence, its contribution is its TF-IDF value multiplied by that coefficient. All three classes are scored, including neutral, and the highest total score is predicted after adding each class's learned intercept. Raw scores and coefficients are not probabilities or fixed dictionary sentiment values.

The Salcomp case, sentence ID `3dcf1ecd7a34153ef2b10ce3ae51c675436ee39905dd16b439d570c1ea298d73`, was traced using the fitted transformation and classifier coefficients:

| Class    | Intercept | Sum of word contributions | Total score |
| -------- | --------: | ------------------------: | ----------: |
| Negative | -1.677831 |                  2.057288 |    0.379456 |
| Neutral  |  2.540357 |                 -3.852789 |   -1.312432 |
| Positive | -0.862526 |                  1.795501 |    0.932975 |

The negative word-contribution total is higher than the positive total. However, the positive class's higher intercept reverses that ordering, giving positive the highest final score. This exactly explains the fitted model's decision for this sentence; it is not a dataset-wide account of why all errors occur. The reference remains negative because a current loss is compared with a previous-year profit. The word-only representation does not explicitly bind those outcomes to their respective periods.

The local export includes all 28 represented tokens' TF-IDF values, three-class coefficients and contributions, and the intercept-inclusive score totals. Stored tables retain full precision; displayed values above are rounded.

## Frozen final test evaluation (November 29, 2026)

The [common evaluation protocol](../docs/FINAL_EVALUATION_PROTOCOL.md) was frozen at **2026-11-29T16:14:51.555957-05:00 (America/New_York)**, before test prediction and test-token-length inspection. Its SHA-256 is `3bb389a0a274ed75be53ffacbef01d1743d5c1930bf39a2cef71434f79a69779`.

In [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb), the saved dictionary rules, TF-IDF pipeline, and local FinBERT export each reproduced **517/517 saved validation predictions with zero mismatches**. Summary/per-class metrics matched at `rtol=atol=1e-12`, and confusion-matrix counts matched exactly. The [preflight report](../outputs/runs/preflight_20261129_155743_851481/preflight_report.json), [13-file artifact manifest](../outputs/runs/preflight_20261129_155743_851481/artifact_manifest.json), and [freeze record with reviewed function definitions](../outputs/runs/preflight_20261129_155743_851481/freeze_record.json) preserve the checks.

The unchanged selected methods and always-neutral reference were then evaluated on the **same 517 test sentence IDs**: 63 negative, 321 neutral, and 133 positive. Original saved order, texts, labels, and split seed 42 were retained. Every comparator returned one valid label per sentence; no test rows were excluded and no training, refitting, calibration, or test-based setting selection was performed. The prediction function accepted only sentence IDs and text; reference labels were attached afterward for scoring.

The saved training-only `word_only_C20` pipeline retained its fitted 6,621-feature vocabulary, IDF weights, preprocessing, and classifier coefficients. Its SHA-256 is `726d1d33c9a3fa51da1e089be89e5914537de1693992bec31e9f52e4354ea3ff`. Full-precision test accuracy is **0.816247582205029** and macro-F1 is **0.7385754985754985**.

| Class    | Precision |   Recall |       F1 | Support |
| -------- | --------: | -------: | -------: | ------: |
| Negative |  0.733333 | 0.523810 | 0.611111 |      63 |
| Neutral  |  0.842254 | 0.931464 | 0.884615 |     321 |
| Positive |  0.769231 | 0.676692 | 0.720000 |     133 |

| Actual / Predicted | Negative | Neutral | Positive |
| ------------------ | -------: | ------: | -------: |
| Negative           |       33 |      20 |       10 |
| Neutral            |        5 |     299 |       17 |
| Positive           |        7 |      36 |       90 |

The diagonal totals **422/517 correct**, with **95 errors**. Negative recall is **33/63 = 52.38%**, neutral recall is 299/321 = 93.15%, and positive recall is **90/133 = 67.67%**. The largest confusion is **36 actual positives predicted neutral**; 20 negatives are also predicted neutral and 10 negatives positive.

Test macro-F1 is approximately **0.071390 lower** than the selected validation macro-F1. These are different sentence sets, and validation was used adaptively during development. The result is reported without choosing a different C, adding features, or refitting after seeing test scores.

### TF-IDF cases in the shared test review

| Source row | Reference | Dictionary | TF-IDF  | FinBERT  | Observation                                                                                                                                                                                 |
| ---------: | --------- | ---------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|       3450 | negative  | negative   | neutral | negative | London shares ended lower despite a bank-stock rebound: The overall price decline remains negative despite the rebound clause; TF-IDF predicts neutral.                                     |
|       3212 | negative  | negative   | neutral | negative | Little overall change alongside sharp falls and disappointing reports: Named companies fall sharply on disappointing reports despite little overall market change; TF-IDF predicts neutral. |

Both cases contain explicit negative market/company information alongside a rebound or little overall change. TF-IDF predicts neutral while the dictionary and FinBERT match the negative references. These observations identify missed sentence information; they do not establish which fitted features caused these particular decisions. No test-case coefficient decomposition was performed. The previously saved Salcomp decomposition remains a separate validation-case analysis.

TF-IDF also matches the positive references for source rows 659/366 and the neutral references for 2239/801 in the shared review.

The [saved six-case test review](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) was selected **after the fixed test comparison**, with reference labels visible. Seed 42 sampled two rows from each explicitly chosen category after sorting candidates by sentence ID:

| Targeted category                                                     | Eligible rows | Sampled |
| --------------------------------------------------------------------- | ------------: | ------: |
| Actual positive; dictionary predicts neutral; FinBERT correct         |            76 |       2 |
| Actual negative; TF-IDF predicts a nonnegative class; FinBERT correct |            25 |       2 |
| Actual neutral; FinBERT predicts positive                             |            16 |       2 |

The six sentence IDs are distinct. The review records assistant-aided observations, the sampling method and pool sizes, and the source prediction-file fingerprint. Original texts, labels, predictions, rules, and model settings were preserved. This is targeted, label-visible descriptive analysis; it is not independent annotation, an accuracy estimate, or a representative sample of all errors. The full 517-sentence evaluation supplies the performance estimates. No new feature-contribution or neural internal-attribution analysis was performed for these test cases.

## Saved evidence

Base export: **November 24, 2026, 08:26:05 America/New_York**, under `outputs/runs/tfidf_logreg_20261124_082605_574359/`. The error review and interpretation files are saved in the same run folder. Paths below are relative to the Application folder.

- [Experiment configuration](../outputs/runs/tfidf_logreg_20261124_082605_574359/experiment_config.json): split checksum, environment, actual tested C values, selection, and review/interpretation metadata.
- [All 14 validation results and fit times](../outputs/runs/tfidf_logreg_20261124_082605_574359/validation_comparison.csv). This is the saved hyperparameter-performance table.
- [Selected candidate configuration](../outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/config.json), [summary](../outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/validation_summary.csv), [per-class metrics](../outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/validation_per_class.csv), and [confusion matrix](../outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/validation_confusion_matrix.csv).
- [Selected validation predictions](../outputs/runs/tfidf_logreg_20261124_082605_574359/word_only_C20/validation_predictions.csv), including sentence IDs, source metadata, original text/labels, predictions, and correctness.
- [Selected fitted pipeline](../outputs/runs/tfidf_logreg_20261124_082605_574359/selected_pipeline.joblib), preserved for later reuse.
- [Six-example selected-model error review](../outputs/runs/tfidf_logreg_20261124_082605_574359/selected_error_review.csv).
- [All selected-model coefficients](../outputs/runs/tfidf_logreg_20261124_082605_574359/interpretation/selected_feature_weights.csv) and [top coefficients by class](../outputs/runs/tfidf_logreg_20261124_082605_574359/interpretation/top_features.csv).
- [Salcomp case and explanation](../outputs/runs/tfidf_logreg_20261124_082605_574359/interpretation/salcomp_case.json), [per-token contributions](../outputs/runs/tfidf_logreg_20261124_082605_574359/interpretation/salcomp_feature_contributions.csv), and [class score totals](../outputs/runs/tfidf_logreg_20261124_082605_574359/interpretation/salcomp_scores.csv).

Each of the 14 candidate subfolders (`word_only_C...` or `words_and_phrases_C...`) contains its actual parameters, 517 validation predictions, summary, per-class metrics, and confusion matrix. The generated run files are Git-ignored; this Markdown record preserves the method and findings independently of those local exports.

Read-only checks of the development exports confirmed that all 14 prediction exports use the same 517 validation sentence IDs, exact texts, and reference labels; their summaries match the comparison table; and the split checksum matches the saved assignment CSV. The six-example review and five interpretation files are present. The Salcomp per-token contributions sum to the saved class totals, and adding the saved intercepts reproduces all three scores. That development-export audit did not retrain a model or evaluate test predictions; the later final evaluation is documented separately above.

### Final evaluation artifacts

- [Final experiment configuration](../outputs/runs/final_evaluation_20261129_161451_555957/experiment_config.json): four comparators, fixed settings, environment, 14 result-file fingerprints, and eight supporting-record fingerprints.
- [Full-precision test comparison](../outputs/runs/final_evaluation_20261129_161451_555957/test_comparison.csv) and [all 517 test rows, original metadata/labels, four predictions, and truncation flags](../outputs/runs/final_evaluation_20261129_161451_555957/test_predictions.csv).
- Selected-method [test summary](../outputs/runs/final_evaluation_20261129_161451_555957/tfidf_logreg/test_summary.csv), [per-class metrics](../outputs/runs/final_evaluation_20261129_161451_555957/tfidf_logreg/test_per_class.csv), and [confusion matrix](../outputs/runs/final_evaluation_20261129_161451_555957/tfidf_logreg/test_confusion_matrix.csv).
- [Targeted six-case test review with notes and sampling details](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv).
- Overall comparison figure: [PNG](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) and [PDF](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf).
- Archived [frozen protocol](../outputs/runs/final_evaluation_20261129_161451_555957/FINAL_EVALUATION_PROTOCOL.md), [selected-method record](../outputs/runs/final_evaluation_20261129_161451_555957/frozen_methods.json), [artifact manifest](../outputs/runs/final_evaluation_20261129_161451_555957/artifact_manifest.json), [freeze record](../outputs/runs/final_evaluation_20261129_161451_555957/freeze_record.json), and [preflight report](../outputs/runs/final_evaluation_20261129_161451_555957/preflight_report.json).

## Limitations and remaining work

- Word-only TF-IDF does not explicitly represent word order, grammatical attachment, negation scope, or which financial outcome belongs to which period. Retaining negation tokens preserves potential evidence but does not provide general negation understanding. Adding bigrams did not exceed the best word-only macro-F1 in this tested grid.
- Numeric tokens are not numerical reasoning: the model does not explicitly compare amounts, determine profit-to-loss transitions, or normalize currency and decimal formatting. Unseen tokens contribute nothing. Stored input text and labels remain unchanged.
- Learned coefficients can use incidental wording, names, and numbers. They describe training associations rather than a financial lexicon or verified economic mechanism. The local Salcomp decomposition explains one model decision, not how those associations arose in the training data.
- Class imbalance remains: approximately 62.1% of training labels are neutral, with `class_weight=None`. Negative and positive recall remain below neutral recall. Report macro-F1 and per-class results alongside accuracy.
- The sentence-level split deliberately treats retained near-duplicates as independent examples. Of 31 flagged retained pairs, seven cross training/validation, one crosses training/test (pair 36), and 23 stay within a split. Article/journalist IDs are unavailable. Recurring wording can make results optimistic for substantially different news or independent events; this is not article-level independence.
- Validation was used for tuning, inspected errors, and an expanded candidate grid. The selected validation score can be optimistic, and small candidate differences do not establish general superiority. The six-example error review and earlier 100-example development review are assisted reviews with labels visible, not independent reannotation or accuracy results.

Approach 2 development and the frozen common test evaluation are complete. Preserve the training-only `word_only_C20` pipeline and saved assignments. Remaining work concerns the final report, presentation, and code-submission preparation. FinBERT checkpoint research and route selection are complete in the [Approach 3 record](APPROACH_3_FINBERT.md), while possible prior text overlap remains unaudited; a project split cannot erase prior checkpoint exposure.

## Explanation

I use TF-IDF to convert sentences into numerical features. TF(Term frequency) counts how often each word appears within a sentence. IDF(Inverse document frequency) gives relatively less weight to words appearing across many training sentences, such as common words like “the” and “and,” and more weight to rarer words. Logistic Regression then learns how these features relate to negative, neutral, and positive sentiment.

I built a pipeline connecting TF-IDF with Logistic Regression. TF-IDF converts each sentence into numerical features, and Logistic Regression uses those features to classify sentiment as negative, neutral, or positive. I fitted the entire pipeline only on the training data, so the vocabulary, IDF weights, and classifier weights were all learned from training examples.
