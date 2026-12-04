# Methods Notes

Updated: November 29, 2026.

## Experimental question

How do a financial word-list baseline, TF-IDF with Logistic Regression, and a pretrained financial-language model compare in classifying financial sentences as positive, negative, or neutral?

## Task

The experiment compares three approaches for supervised, three-class English financial sentence sentiment classification. Each example contains a sentence and an original human reference label: negative, neutral, or positive. Predictions are evaluated against those labels. Sector attribution and stock-return prediction are outside this task.

Labels follow Financial PhraseBank's investor-oriented annotation perspective: assess positive, negative, or neutral financial implications using only information explicitly stated in each sentence. The dataset audit and assisted development review documented directional financial information, neutral descriptions, and ambiguous or mixed passages. Original sentence texts and reference labels have been preserved; preparation decisions are recorded in the [experiment log](docs/EXPERIMENT_LOG.md).

## Data preparation

The selected dataset is Financial PhraseBank v1.0's `75_agree` variant, loaded from `Sentences_75Agree.txt` in the original archive. This choice balances dataset size with a stricter annotator-agreement requirement than `66_agree`. Dataset provenance, annotation guidelines, usage terms, and the archive checksum are documented in [data/README.md](data/README.md).

The original variant contains 3,453 rows. Five extra identical sentence-label occurrences, all neutral, were removed by keeping the first occurrence in source order. The prepared dataset contains 3,448 distinct sentences: 420 negative, 2,141 neutral, and 887 positive. No identical sentence texts have conflicting labels within this variant. The raw archive remains unchanged; source row indices and SHA-256 identifiers of exact sentence text provide traceability. These identifiers are not article IDs.

The audit of all four agreement variants covered class counts, missing or empty values, exact duplicates, capitalization/whitespace matching, near-duplicate candidates, cross-variant overlap, and available metadata. No additional duplicates were revealed by whitespace/capitalization matching. Near-duplicate wording was retained without rewriting or relabeling sentences.

An assisted development review inspected 100 distinct `75_agree` sentences sampled with seed 42: 33 negative, 33 neutral, and 34 positive. This approximately balanced sample provided class coverage rather than representing the natural class distribution. Reference labels were visible during review; the observations are not independent annotations or an annotation-accuracy measurement. Four uncertain assessments (review IDs 50, 57, 79, and 92) and text-quality flags were recorded without removing examples or changing labels. The review is saved in [development_sample_review.csv](data/processed/development_sample_review.csv).

## Splitting and model selection

Fixed sentence-level stratified random holdout assignments target 70% training, 15% validation, and 15% testing, using seed 42. Per-class validation and test quotas were calculated as 15% of each full deduplicated class count, rounded to whole sentences. Within each class, rows were sorted by their SHA-256 sentence identifier. A NumPy generator initialized with seed 42 sampled test examples from sentences outside the 100-example review, sampled validation examples from the remaining pool, and assigned the rest to training. Final row order was shuffled with seed 42.

| Split | Negative | Neutral | Positive | Total |
| --- | ---: | ---: | ---: | ---: |
| Training | 294 | 1,499 | 621 | 2,414 |
| Validation | 63 | 321 | 133 | 517 |
| Test | 63 | 321 | 133 | 517 |
| Total | 420 | 2,141 | 887 | 3,448 |

The realized shares are approximately 70.01%, 14.99%, and 14.99%; stratification preserves the original class proportions approximately rather than making the classes equal. The 100 reviewed sentences were restricted to development use: 80 are in training and 20 in validation, with none in test. This is a stratified random split with a development-only reservation. Near-duplicate counterparts of reviewed sentences were not automatically reserved.

Near-duplicate sentences are independent splitting units; no shared split groups or connected-pair constraints were applied. This permits recurring wording and writing patterns across splits. Of 31 previously flagged candidate pairs with both members in `75_agree`, seven cross training/validation and one crosses training/test; the remaining 23 stay within a split. These observations describe only candidates found by the prior character TF-IDF search at cosine similarity 0.90 or higher. Results may therefore be optimistic for substantially different news or independent events. Article and journalist identifiers are unavailable, so article-level or journalist-level separation cannot be established.

Use the saved [split assignments](data/processed/phrasebank_75_agree_splits.csv) for every approach rather than regenerating assignments per model. The [removed-row audit](data/processed/phrasebank_75_agree_removed_exact_duplicates.csv) and [near-duplicate split audit](data/processed/phrasebank_75_agree_near_duplicate_split_audit.csv) preserve the preparation and overlap evidence. Verification confirmed one assignment per distinct sentence, no exact sentence overlap between splits, preserved texts and labels, and exclusion of all reviewed sentences from test.

TF-IDF vocabulary/IDF estimation, Logistic Regression fitting, and FinBERT weight updates used training examples only. Validation guided dictionary thresholds, TF-IDF settings, and FinBERT checkpoint selection. Neither learned model was refitted on training plus validation. Selected methods and the common protocol were frozen before the final comparison on the same 517 test sentences.

Checkpoint provenance research selected `yiyanghkust/finbert-pretrain`, revision `88ab954a39ea6d3ce2b62cff086dd5ad1172c664`, for train-only sentiment fine-tuning. The release does not document PhraseBank sentiment fine-tuning, while its complete prior training history and possible sentence-level text overlap remain unaudited. A new split cannot erase prior exposure. The [Approach 3 record](docs/APPROACH_3_FINBERT.md) separates documented facts, uncertainty, and usage-term scope.

## Approach 1: Financial word-list baseline

The selected dictionary is the Loughran–McDonald Master Dictionary `1993-2025` release. Flags greater than zero produced 347 positive and 2,345 negative entries; category frequency columns were not used as weights. Sentence matching lowercases text, normalizes curly apostrophes, and extracts words with `[a-z]+(?:'[a-z]+)?`, preserving contractions and repeated occurrences without stemming.

The LM score is positive match count minus negative match count. The selected **direction fallback v1** applies only when both LM sentiment match lists are empty. It recognizes profit/profits/revenue/revenues and cost/costs/loss/losses followed by an optional has/have/had and one saved increase/decrease form. Profit/revenue increases contribute positively; cost/loss increases negatively; decreases reverse the signs. A limited negation skip rule makes the direction matcher abstain on specified negators and contractions; it does not provide general negation interpretation.

Positive/negative threshold magnitudes were each compared over 1 and 2 on validation. Selected thresholds are **(1, 1)**: scores at least 1 are positive, at most -1 negative, and zero neutral. A direction-replacement v2 experiment produced identical validation predictions, so v1 was retained. The dictionary has no fitted classifier weights. Resource fingerprint, exact patterns, development results, and final test results are in [Approach 1](docs/APPROACH_1_FINANCIAL_DICTIONARY.md).

## Approach 2: TF-IDF with Logistic Regression

A scikit-learn pipeline fitted `TfidfVectorizer` and multinomial Logistic Regression on 2,414 training sentences only. Lowercase word features use `(?u)\b\w+(?:['’]\w+)*\b` to retain contractions and numeric tokens. There is no stop-word removal, stemming, or lemmatization. The representation uses raw term frequency, smoothed IDF, and L2 normalization.

The validation comparison crossed word unigrams or unigrams plus bigrams with **C = 0.1, 0.5, 1, 5, 10, 15, 20**, giving 14 candidates. The grid expanded after validation inspection, so it was adaptive rather than entirely prespecified. Validation macro-F1 selected **`word_only_C20`**, with 6,621 features. The classifier uses lbfgs, effective L2 regularization, an intercept, class_weight=None, and max_iter=1000. The saved pipeline remains its original training-only fit.

The complete tuning table, actual saved parameters, six-case validation review, global coefficients, and one validation-case score decomposition are in [Approach 2](docs/APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md). Final test error observations did not change the selected pipeline.

## Approach 3: Pretrained financial-language model

The financial-language initialization is **`yiyanghkust/finbert-pretrain`** at revision **`88ab954a39ea6d3ce2b62cff086dd5ad1172c664`**. Loading it into `BertForSequenceClassification` initialized a fresh three-class sentiment head; both encoder and head were fine-tuned on training data. Label IDs are negative = 0, neutral = 1, positive = 2.

The pinned tokenizer retains its saved normalization and special tokens. Training/validation length inspection informed a practical cap of **160 tokens including special tokens** (training maximum 134, validation maximum 76). Dynamic padding extends each batch to its longest input. Test token lengths were inspected only after the protocol freeze.

The selected fresh run used three epochs, AdamW, initial learning rate 2e-5 with linear decay and no warmup, weight decay 0.01, training batch size 4 with accumulation over 4 batches (nominal effective batch 16), evaluation batch size 4, and model/data seeds 42. Computation used float32 on Apple MPS; no fp16/bf16, class weighting, or resampling was applied. Validation was evaluated after each epoch without weight updates, and macro-F1 selected **epoch 2, checkpoint-302**. No refit on training plus validation followed selection.

An interrupted attempt and a warm-start recovery preceded the selected fresh run. They are retained as disclosed development history and excluded from the reported three-epoch model; previously viewed validation information remains part of the development history. [Approach 3](docs/APPROACH_3_FINBERT.md) records full settings, provenance, exclusions, and limitations.

## Metrics and error analysis

The shared `evaluate_predictions` function reports **macro-F1 as the primary metric**, giving each class equal weight, plus accuracy, per-class precision/recall/F1/support, and confusion matrices. Class order is negative, neutral, positive; undefined metrics use `zero_division=0`; matrix rows are actual labels and columns predicted labels. The always-neutral reference was chosen from training labels, not test labels.

The common evaluator is defined in [02_baselines.ipynb](notebooks/02_baselines.ipynb) and copied into later notebooks. The editable package does not currently provide a reusable evaluation module. Development tuning tables and final test results are kept separate.

Qualitative development analysis covered dictionary matches and changed predictions, six selected TF-IDF validation errors, and six sampled FinBERT validation errors. TF-IDF interpretation also examined all class coefficients and reconstructed one validation sentence's three class scores. The later targeted test review is described below; none of these assisted, label-visible reviews is independent annotation.

## Frozen final evaluation and test results

The [common evaluation protocol](docs/FINAL_EVALUATION_PROTOCOL.md) was frozen at **2026-11-29T16:14:51.555957-05:00 (America/New_York)**, before test prediction and test-token-length inspection. Its SHA-256 is `3bb389a0a274ed75be53ffacbef01d1743d5c1930bf39a2cef71434f79a69779`.

In [05_final_evaluation.ipynb](notebooks/05_final_evaluation.ipynb), the saved dictionary rules, TF-IDF pipeline, and local FinBERT export each reproduced **517/517 saved validation predictions with zero mismatches**. Summary/per-class metrics matched at `rtol=atol=1e-12`, and confusion-matrix counts matched exactly. The [preflight report](outputs/runs/preflight_20261129_155743_851481/preflight_report.json), [13-file artifact manifest](outputs/runs/preflight_20261129_155743_851481/artifact_manifest.json), and [freeze record with reviewed function definitions](outputs/runs/preflight_20261129_155743_851481/freeze_record.json) preserve the checks.

The unchanged selected methods and always-neutral reference were then evaluated on the **same 517 test sentence IDs**: 63 negative, 321 neutral, and 133 positive. Original saved order, texts, labels, and split seed 42 were retained. Every comparator returned one valid label per sentence; no test rows were excluded and no training, refitting, calibration, or test-based setting selection was performed. The prediction function accepted only sentence IDs and text; reference labels were attached afterward for scoring.

FinBERT used only the local selected model/tokenizer, MPS float32, evaluation mode without gradients, sequential batches of 4, dynamic padding, and the unchanged 160-token cap. Token lengths were audited without truncation after freeze: maximum **77** including special tokens, **0/517 truncated (0.00%)**. No rows were removed and the cap was not adjusted.

| Method | Validation accuracy | Validation macro-F1 | Test accuracy | Test macro-F1 |
| --- | ---: | ---: | ---: | ---: |
| Majority reference, always neutral | 0.620890 | 0.255370 | 0.620890 | 0.255370 |
| LM + direction fallback v1, thresholds (1, 1) | 0.702128 | 0.589695 | 0.705996 | 0.587558 |
| Word-only TF-IDF + Logistic Regression, C=20 | 0.854932 | 0.809966 | 0.816248 | 0.738575 |
| FinBERT, selected epoch 2 | 0.930368 | 0.911983 | 0.936170 | 0.922534 |

The final test correct/error counts are 321/196 for the neutral reference, 365/152 for the dictionary, 422/95 for TF-IDF, and 484/33 for FinBERT. FinBERT ranks first on this fixed comparison. Ranking alone does not establish statistical significance or superiority on article-independent or substantially different news.

### Targeted cross-method test review

The [saved six-case test review](outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) was selected **after the fixed test comparison**, with reference labels visible. Seed 42 sampled two rows from each explicitly chosen category after sorting candidates by sentence ID:

| Targeted category | Eligible rows | Sampled |
| --- | ---: | ---: |
| Actual positive; dictionary predicts neutral; FinBERT correct | 76 | 2 |
| Actual negative; TF-IDF predicts a nonnegative class; FinBERT correct | 25 | 2 |
| Actual neutral; FinBERT predicts positive | 16 | 2 |

The six sentence IDs are distinct. The review records assistant-aided observations, the sampling method and pool sizes, and the source prediction-file fingerprint. Original texts, labels, predictions, rules, and model settings were preserved. This is targeted, label-visible descriptive analysis; it is not independent annotation, an accuracy estimate, or a representative sample of all errors. The full 517-sentence evaluation supplies the performance estimates. No new feature-contribution or neural internal-attribution analysis was performed for these test cases.

| Source row | Reference | Dictionary | TF-IDF | FinBERT | Observation |
| ---: | --- | --- | --- | --- | --- |
| 659 | positive | neutral | positive | positive | Finnair's 32.6% Asian-sector growth: Reported business growth supports the positive reference; it falls outside the narrow dictionary direction patterns. |
| 366 | positive | neutral | positive | positive | Expected EPS of EUR 0.56, up from EUR 0.38: An explicit favourable EPS comparison is missed by the dictionary; its fallback does not parse EPS/up-from comparisons. |
| 3450 | negative | negative | neutral | negative | London shares ended lower despite a bank-stock rebound: The overall price decline remains negative despite the rebound clause; TF-IDF predicts neutral. |
| 3212 | negative | negative | neutral | negative | Little overall change alongside sharp falls and disappointing reports: Named companies fall sharply on disappointing reports despite little overall market change; TF-IDF predicts neutral. |
| 2239 | neutral | neutral | neutral | positive | Reiterated global handset-sales forecast of 915 million units: No increase, upward revision, or favourable financial effect is stated; FinBERT assigns positive sentiment. |
| 801 | neutral | neutral | neutral | positive | Unspecified measure attributed primarily to the employment situation: The measure and its financial effect are unspecified; above all means primarily. FinBERT assigns positive sentiment. |

The dictionary misses in these examples involve reported growth and an explicit EPS increase. The TF-IDF misses involve negative information alongside a rebound or little overall change. FinBERT's two selected errors assign positive sentiment to neutral statements with no stated improvement or favourable financial effect. These are observations about sentence evidence, not verified feature or neural internal causes.

### Interpretation limits

- The saved split permits recurring near-duplicate wording: seven flagged pairs cross training/validation and one crosses training/test. Article/journalist independence is not established.
- Financial-language checkpoint research is complete, but complete absence of prior PhraseBank exposure or pretraining text overlap is not established. Hosted checkpoint-weight license scope remains documented as unresolved in Approach 3; the educational-use decision is not author confirmation.
- The TF-IDF grid and other development inspections used validation adaptively. The selected validation scores are development evidence, not independent final estimates.
- One fixed split and one selected fresh FinBERT seed do not establish stability across seeds, statistical significance, or performance on future news. The targeted six-case review does not estimate error-pattern prevalence.
- Retained labels are original references, including previously flagged uncertain development examples. No test-guided relabeling or exclusion was performed.

## Reproducibility

The actual project root is `/Users/iangoh/Desktop/CS150 - final project/Application`, using Python 3.12.0, uv, a local `.venv`, and the `Python (CS150 Financial Sentiment)` kernel. Recorded principal versions are NumPy 2.5.4, pandas 3.1.0, scikit-learn 1.9.1, joblib 1.6.0, torch 2.15.0, Transformers 5.24.1, and Accelerate 1.16.0; `uv.lock` preserves the dependency set. The user reported an M2 MacBook Air with 16 GB unified memory.

[01_dataset_audit.ipynb](notebooks/01_dataset_audit.ipynb) records audit/preparation; [02_baselines.ipynb](notebooks/02_baselines.ipynb), [03_tfidf_logreg.ipynb](notebooks/03_tfidf_logreg.ipynb), and [04_finbert.ipynb](notebooks/04_finbert.ipynb) record development; [05_final_evaluation.ipynb](notebooks/05_final_evaluation.ipynb) records replay checks, freeze, final prediction/scoring, exports, review, and figures.

- [Final experiment configuration](outputs/runs/final_evaluation_20261129_161451_555957/experiment_config.json): four comparators, fixed settings, environment, 14 result-file fingerprints, and eight supporting-record fingerprints.
- [Full-precision test comparison](outputs/runs/final_evaluation_20261129_161451_555957/test_comparison.csv) and [all 517 test rows, original metadata/labels, four predictions, and truncation flags](outputs/runs/final_evaluation_20261129_161451_555957/test_predictions.csv).
- [Targeted six-case test review with notes and sampling details](outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv).
- Overall comparison figure: [PNG](outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) and [PDF](outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf).
- Archived [frozen protocol](outputs/runs/final_evaluation_20261129_161451_555957/FINAL_EVALUATION_PROTOCOL.md), [selected-method record](outputs/runs/final_evaluation_20261129_161451_555957/frozen_methods.json), [artifact manifest](outputs/runs/final_evaluation_20261129_161451_555957/artifact_manifest.json), [freeze record](outputs/runs/final_evaluation_20261129_161451_555957/freeze_record.json), and [preflight report](outputs/runs/final_evaluation_20261129_161451_555957/preflight_report.json).

The final configuration has SHA-256 `0805d19cc4601dce35ac44bb1754f684ebaf10bb441993ee9968fbdebbf5334c`. Its 14 result CSVs retain full precision, while displayed report tables are rounded. Eight supporting records include copies of the frozen protocol, method selection, manifest, freeze/preflight records, and selected configurations. The six-case review and figure files are derived analysis artifacts alongside these official results.

The final folder's timestamp identifies **protocol freeze**, not prediction start or elapsed runtime. Final prediction runtime was not recorded. The observed TF-IDF fit time and FinBERT training-call runtime have different scopes and are not a controlled hardware benchmark.

Raw/processed data and generated outputs are Git-ignored. Frozen protocol copies, selected artifacts, and earlier run configurations are preserved. This documentation update inspected existing files and recomputed checksums/counts; it did not execute notebooks, perform new checkpoint inference/training, install packages, download resources, or regenerate data.

## Remaining deliverables and execution limits

The modelling, development selection, final test evaluation, targeted review, and figure exports are complete. Remaining work is the final report, presentation, and code-submission preparation.

The [notebook guide](notebooks/README.md) records interactive-state/cell-order limitations observed by source inspection. A full fresh-kernel Run All has not been validated, and the editable package is still a scaffold. Submission preparation should address notebook order, resource/artifact availability, and root-path instructions while preserving the frozen scientific records. These documentation changes do not claim that the current code-only ZIP is a standalone executable reproduction.
