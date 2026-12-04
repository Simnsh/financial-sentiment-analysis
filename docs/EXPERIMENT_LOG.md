# Experiment Log

## 2026-11-03 Environment setup

Configured Python 3.12, a project-local virtual environment managed by uv, and
Jupyter notebooks alongside an editable `src/financial_sentiment` package.
Dependency versions are recorded in `uv.lock`. The initial random seed is 42,
recorded in `configs/experiment.toml`. The environment-check notebook uses three
synthetic sentences only to exercise the tools; it is not an evaluation dataset.
Dataset auditing and all three sentiment approaches are pending.

Verification completed: all 108 installed packages passed the dependency
compatibility check, the lockfile matched the project configuration, and all
four code cells in `notebooks/00_environment_check.ipynb` executed successfully
through the registered project kernel. The executed notebook contains both a
table and a chart and is saved locally at
`outputs/runs/environment-check.ipynb` (ignored by Git).

Initial interpreter: Python 3.12.0. Key installed versions: NumPy 2.5.4,
pandas 3.1.0, scikit-learn 1.9.1, Matplotlib 3.11.2, seaborn 0.13.2,
JupyterLab 4.6.5, and ipykernel 7.4.0. The full dependency set is in `uv.lock`.

## 2026-11-04 Dataset audit: counts and class balance

Loaded the four Financial PhraseBank v1.0 agreement variants directly from the
original ZIP. The notebook's count table, percentage table, and stacked bar chart
show the following results.

| Agreement variant | Negative | Neutral | Positive | Total |
| --- | ---: | ---: | ---: | ---: |
| 50_agree | 604 | 2,879 | 1,363 | 4,846 |
| 66_agree | 514 | 2,535 | 1,168 | 4,217 |
| 75_agree | 420 | 2,146 | 887 | 3,453 |
| all_agree | 303 | 1,391 | 570 | 2,264 |

These match the per-variant counts reported in the dataset card. The archive
README's overall figure of 4,840 remains a discrepancy to investigate.

Class percentages, rounded to one decimal place:

| Agreement variant | Negative (%) | Neutral (%) | Positive (%) |
| --- | ---: | ---: | ---: |
| 50_agree | 12.5 | 59.4 | 28.1 |
| 66_agree | 12.2 | 60.1 | 27.7 |
| 75_agree | 12.2 | 62.1 | 25.7 |
| all_agree | 13.4 | 61.4 | 25.2 |

Neutral is the largest class in every variant, accounting for 59.4-62.1% of
examples. Negative is the smallest class, accounting for 12.2-13.4%. Increasing
agreement reduces the number of examples but does not remove the class
imbalance. The class proportions are fairly similar across variants, so class
balance alone does not determine the subset choice.

Evaluation implications: retain macro-F1 as the primary metric, report per-class
performance, and include a majority-class baseline. Consider class proportions
when creating splits while keeping duplicate passages together.

The final agreement variant and split assignments have not been selected. These
variants overlap and will not be treated as independent training, validation,
and test sets.

Next: check repeated sentences, duplicate sentence-label pairs, and sentences
with conflicting labels before deciding how to prepare the data.

## 2026-11-05 Dataset audit: duplicates, normalization, and overlap

Reviewed the outputs from [the dataset-audit notebook](../notebooks/01_dataset_audit.ipynb).
The checks below compare sentence texts and their reference labels. Distinct
sentence counts exclude repeated occurrences; raw row counts include them.

### Exact duplicates and conflicting labels

| Variant | Distinct sentences | Repeated sentence groups | Extra sentence rows | Extra identical sentence-label rows | Sentences with conflicting labels |
| --- | ---: | ---: | ---: | ---: | ---: |
| 50_agree | 4,838 | 8 | 8 | 6 | 2 |
| 66_agree | 4,211 | 6 | 6 | 6 | 0 |
| 75_agree | 3,448 | 5 | 5 | 5 | 0 |
| all_agree | 2,259 | 5 | 5 | 5 | 0 |

A repeated group is one distinct sentence occurring multiple times. Extra rows
count occurrences beyond the first. Identical sentence-label repetitions are
separate from identical sentences associated with different labels.

Two exact sentence texts in 50_agree have both positive and neutral labels:

1. "TELECOMWORLDWIRE-7 April 2006-TJ Group Plc sells stake in Morning Digital Design Oy Finnish IT company TJ Group Plc said on Friday 7 April that it had signed an agreement on selling its shares of Morning Digital Design Oy to Edita Oyj ."
   The loaded 50_agree row indices are 78 and 79.
2. "The Group 's business is balanced by its broad portfolio of sports and presence in all major markets ."
   The loaded 50_agree row indices are 788 and 789.

Each appears only with a positive label in 66_agree, and neither appears in
75_agree or all_agree. These indices locate rows in the loaded table, not source
article identifiers. No reference label has been adjudicated or replaced.

All five inspected duplicate groups in 75_agree contain two occurrences with the
same neutral label. Their adjacency in the file does not establish adjacency in
an original article; the cause of the duplication is unknown.

Accounting observation: 4,846 raw rows minus six extra identical sentence-label
rows equals 4,840 distinct sentence-label pairs, numerically matching the archive
README's overall count. This is a possible explanation of the count difference,
not confirmation of the release's historical counting procedure. There are still
only 4,838 distinct sentence texts because two texts have conflicting labels.

### Capitalization and whitespace normalization

Created comparison keys using `" ".join(sentence.split()).casefold()`. This
collapses whitespace, trims leading and trailing whitespace, and ignores case.
Original sentence text and labels were preserved; punctuation was retained.

| Variant | Distinct original texts | Distinct comparison keys | Additional duplicate rows | Groups with different original texts | Conflicting key groups |
| --- | ---: | ---: | ---: | ---: | ---: |
| 50_agree | 4,838 | 4,838 | 0 | 0 | 2 |
| 66_agree | 4,211 | 4,211 | 0 | 0 | 0 |
| 75_agree | 3,448 | 3,448 | 0 | 0 | 0 |
| all_agree | 2,259 | 2,259 | 0 | 0 | 0 |

Normalization revealed no additional duplicate groups or label conflicts. The
existing exact duplicates remain. This check does not establish the absence of
near duplicates involving punctuation changes, wording changes, or paraphrases.

### Overlap and containment between variants

Exact sentence sets are strictly nested:

`all_agree` is a subset of `75_agree`, which is a subset of `66_agree`, which is
a subset of `50_agree`.

| Variant pair | Shared distinct sentences | Different label sets |
| --- | ---: | ---: |
| 50_agree / 66_agree | 4,211 | 2 |
| 50_agree / 75_agree | 3,448 | 0 |
| 50_agree / all_agree | 2,259 | 0 |
| 66_agree / 75_agree | 3,448 | 0 |
| 66_agree / all_agree | 2,259 | 0 |
| 75_agree / all_agree | 2,259 | 0 |

The two different label sets in the first comparison correspond to the known
50_agree conflicts: positive and neutral versus positive alone. No other shared
sentence has a different label set in these pairwise comparisons.

### Implications and next steps

The variants will not be used as independent training and test datasets because
they share sentences. Before constructing splits, choose and document whether to
remove identical duplicates or retain them in the same split. Any retained
occurrences of a sentence must stay together. An explicit policy is also needed
if the selected data includes conflicting reference labels.

The final variant, duplicate-handling policy, and split assignments remain
pending. Next, check missing or empty sentences and labels, then inspect a
reproducible development sample of approximately 100 sentences to inform the
dataset choice and preparation rules.

## 2026-11-07 Dataset audit: missing values and source metadata

Reviewed the reported quality-check outputs and the archive inspection from
[the dataset-audit notebook](../notebooks/01_dataset_audit.ipynb).

### Missing, empty, and unexpected values

Checked the four loaded tables for missing sentences and labels, empty or
whitespace-only strings, and nonempty labels outside `negative`, `neutral`,
and `positive`.

| Variant | Missing sentences | Empty sentences | Missing labels | Empty labels | Unexpected labels |
| --- | ---: | ---: | ---: | ---: | ---: |
| 50_agree | 0 | 0 | 0 | 0 | 0 |
| 66_agree | 0 | 0 | 0 | 0 | 0 |
| 75_agree | 0 | 0 | 0 | 0 | 0 |
| all_agree | 0 | 0 | 0 | 0 | 0 |

Missing values were checked with `isna()`. Empty strings were checked after
trimming whitespace, with missing values excluded from that category. Nonempty,
nonmissing labels were compared with the three allowed labels. No loaded rows
were identified for removal by these checks.

Scope: the loading code skips completely blank source lines, so these counts
apply to the loaded records and do not count any skipped blank lines. Passing
these checks does not resolve the previously identified duplicates or conflicting
reference labels, nor does it establish that every sentiment label is correct.

### Source metadata availability

The relevant archive contents are `License.txt`, `README.txt`, and the four
`Sentences_*Agree.txt` files. No separate article-metadata file is supplied.
The bundled README specifies `sentence@sentiment` records, and the inspected
original records follow that structure.

| Information | Availability in this release |
| --- | --- |
| Sentence text | Supplied in each record |
| Sentiment label | Supplied in each record |
| Agreement variant | Available from the containing filename |
| Source article ID | Not supplied as a structured field |
| Per-sentence publication date | Not supplied as a structured field |
| Per-sentence news source or source URL | Not supplied as a structured field |
| Individual annotator votes or IDs | Not supplied for individual records |

The README describes 16 annotators and five to eight judgments per sentence,
but those are general documentation details, not per-record annotation data.
Dates or company names appearing in sentence text are not separate metadata
fields. Pandas row indices identify positions in our loaded tables, not source
articles. The README's version date describes the release documentation, not the
publication dates of the news sentences.

### Evaluation implications and next steps

The missing/empty-value and metadata inspection checklist item is complete.
Source-article grouping cannot be implemented directly from this archive because
article identifiers are unavailable. Grouping exact and identified near-duplicate
sentences can reduce shared-text leakage, but cannot guarantee that every
sentence from the same original article stays within one split. Record this
limitation in Methods when documenting the final split procedure.

No raw records or reference labels were changed by these checks. The final
variant, duplicate/conflict policy, and split assignments remain pending.
Next: finish the broader near-duplicate checks, then review approximately 100
reproducibly sampled development examples before finalizing data preparation.

## 2026-11-07 Near-duplicate candidate review

Searched 4,838 distinct sentence texts from `50_agree` using character TF-IDF
(`char_wb`, 3-5 characters, lowercase) and cosine similarity. The initial review
cutoff was 0.90. Self-comparisons and reversed copies of pairs were excluded.

Reviewed all 49 flagged pairs. Six pairs had different label sets: 4, 11, 12,
17, 18, and 19. The other 43 had matching label sets. These are pair counts,
not counts of distinct sentences or a dataset-wide annotation-error rate.

The review identified apparently equivalent wording, partial overlaps,
substantive factual differences, and cases with insufficient context. High
similarity and matching sentiment labels do not establish redundancy. In
particular, some candidates differ in company descriptions, dates, lists,
amounts, or directions of financial change.

Saved the detailed review in
[data/processed/near_duplicate_review.csv](../data/processed/near_duplicate_review.csv).
The file preserves pair IDs, complete sentence texts, similarity scores, both
reference-label sets, label-set difference flags, provisional per-pair notes,
review status, and pending data actions. Verified that the saved CSV contains
49 rows, a note for every pair, and the six differing-label pairs listed above.
The CSV is stored in the Git-ignored processed-data directory.

Original sentences and reference labels remain unchanged. The immediate policy
is to preserve and flag the six differing-label pairs rather than automatically
relabeling or removing them. Final data actions remain pending. Check flagged
examples' membership in the selected subset before finalizing handling and split
grouping; confirmed retained near-duplicate groups should stay within one split.

The search does not guarantee detection of every paraphrase or candidate below
the chosen cutoff. These notes are provisional assessments reviewed in chat,
not independent human reannotation or a completed relabeling exercise.

Next: review approximately 100 reproducibly sampled development examples, then
use the audit evidence to justify the final subset and preparation rules. Final
split design must also account for pretrained-checkpoint training exposure.


## 2026-11-14 Dataset audit: 100-example development review

Completed the assisted review of 100 distinct sentences using
[the dataset-audit notebook](../notebooks/01_dataset_audit.ipynb). The saved
observations are in
[data/processed/development_sample_review.csv](../data/processed/development_sample_review.csv),
which is stored locally in the Git-ignored processed-data directory.

### Sampling and review procedure

Used `75_agree` as a provisional review source, not a finalized dataset choice.
Removed exact repeated sentence texts from the temporary sampling pool, leaving
3,448 distinct sentences. Sampled within each sentiment class and shuffled the
combined sample with random seed 42.

| Reference label | Sampled sentences |
| --- | ---: |
| Negative | 33 |
| Neutral | 33 |
| Positive | 34 |
| Total | 100 |

The sample deliberately provides approximately equal class coverage; it does not
represent the naturally neutral-heavy class distribution. Sampling details and
source row indices are retained in the CSV, along with SHA-256 identifiers of
exact sentence text. These identifiers are not source article IDs.

Read each sentence with its reference label visible, using the source's
investor-oriented perspective and the information explicitly stated in the
sentence. Recorded context sufficiency, label plausibility, sentiment phenomena,
and explanatory notes. All 100 rows have `review_complete=True` and
`review_method=assisted_review_in_chat`.

### Recorded assessments and uncertain cases

| Review field | Recorded value | Examples |
| --- | --- | ---: |
| Label assessment | Plausible | 96 |
| Label assessment | Uncertain | 4 |
| Context sufficiency | Yes | 87 |
| Context sufficiency | Partial | 13 |

The context and label-assessment counts describe separate fields and overlap.
Partial-context review IDs are 5, 38, 39, 42, 50, 54, 57, 59, 63, 73, 79, 86,
and 92. Missing context can limit interpretation without making the reference
label implausible.

| Review ID | Original label | Reason for uncertainty |
| --- | --- | --- |
| 50 | Negative | A lower reported fair-value change may indicate a smaller valuation gain; it does not establish that property values themselves fell. |
| 57 | Negative | The storm-related power outage is adverse, but the sentence identifies no company or explicit financial consequence. Investor-oriented relevance is uncertain. |
| 79 | Positive | Employee enthusiasm expresses positive emotion, but the competition and its financial relevance are unspecified. |
| 92 | Positive | The sale-and-leaseback agreement is reported without proceeds, costs, gains, or an explicit financial benefit. A favorable financial effect is not established by the sentence alone. |

These flags document uncertainty, not confirmed annotation errors or replacement
labels. All original sentences and reference labels were preserved; no sampled
example was removed or relabeled.

### Findings from the sentence review

- Directional comparisons matter more than the presence of a positive financial
  term alone. Declining profit can support negative sentiment even while the
  company remains profitable (for example, IDs 45 and 85). Profit-to-loss and
  loss-to-profit transitions require interpreting both the numbers and their
  signs (for example, IDs 89 and 93).
- Mixed evidence and the sentiment target matter. In ID 16, the surprise profit
  decline explicitly overshadows favorable order information. In ID 87, the
  company's shares fall while broader market indices rise. In ID 23, denial of
  compensation is unfavorable to the companies seeking payment, while the
  city's financial implication differs.
- Forecasts, estimates, analyst opinions, and management claims can express
  financial sentiment without being verified outcomes. ID 98 confirms existing
  guidance but still predicts lower revenue; unchanged guidance is not
  automatically neutral.
- Many neutral examples describe company activities, appointments, schedules,
  financial amounts, or financing arrangements without establishing improvement
  or deterioration. Product adjectives, medical terms, renewable materials, and
  currency exposure do not by themselves determine financial sentiment.
- Contract wins, acquisitions, expansion, and favorable recognition often make
  positive labels plausible, but profitability or a direct financial benefit is
  not always stated. Positive emotional language and positive investor-oriented
  sentiment also need to be distinguished, as illustrated by ID 79.
- Some sentences depend on omitted referents or comparison details. ID 44 states
  that profit and revenue increased but provides only the earlier amounts, so
  the direction is explicit while the increase sizes cannot be calculated.
- Text-quality issues warrant separate flags: apparently corrupted place or
  company names (IDs 6 and 24), malformed currency text (IDs 19, 43, and 95),
  an absent currency unit (ID 26), and an apparently omitted magnitude unit
  (ID 62). ID 64 also repeats headline information within one record. No text
  repairs were applied, and the underlying causes have not been established.

### Verification, limitations, and next steps

Verified the saved CSV contains 100 distinct review IDs covering 1-100, 100
unique sentence identifiers, completed review fields, and the four uncertain
assessments listed above. Recomputed sentence hashes and checked every sampled
sentence and reference label against its recorded row in the original
`Sentences_75Agree.txt` file; all matched.

This was an assisted development review with reference labels visible, not blind
independent annotation, adjudication, or model evaluation. The 96 plausible and
four uncertain assessments are descriptive review counts, not model accuracy,
inter-annotator agreement, or a dataset-wide annotation-error rate. The context
and phenomena tags are provisional review judgments rather than an independently
validated annotation scheme.

The 100-example review checklist item is complete. The final agreement variant,
text-preparation rules, duplicate/conflict handling, and split assignments remain
pending. Preserve the uncertainty and text-quality flags when making those
choices; they do not automatically justify exclusion or correction. Reserve the
reviewed sentences and any retained members of their confirmed duplicate groups
for development use outside the final test set when constructing splits; this
reservation has not yet been implemented. Check pretrained-checkpoint training
exposure separately when finalizing the evaluation design.

Next: choose and justify the final dataset subset using the audit evidence,
finalize preparation and grouping rules, then construct and verify the splits.


## 2026-11-14 Dataset selection: 75_agree

Selected Financial PhraseBank v1.0's `75_agree` variant
(`Sentences_75Agree.txt`) as the main dataset for the project's three financial
sentiment approaches: a financial dictionary, TF-IDF with Logistic Regression,
and FinBERT. This finalizes the agreement-variant choice; preparation rules and
split assignments still need to be finalized.

### Evidence and reasons

| Audited property | 66_agree | Selected: 75_agree |
| --- | ---: | ---: |
| Original rows | 4,217 | 3,453 |
| Distinct sentence texts | 4,211 | 3,448 |
| Extra identical sentence-label rows | 6 | 5 |
| Identical sentence texts with conflicting labels | 0 | 0 |

Chose `75_agree` to balance dataset size with a stricter annotator-agreement
requirement. It retains 3,448 distinct sentences while requiring stronger
agreement than `66_agree`. The larger variant contains all selected texts with
matching labels, plus 763 additional distinct sentences that did not meet the
stricter requirement. We accept the smaller pool in exchange for that stronger
agreement criterion; this does not establish that `75_agree` will produce better
model performance.

The completed 100-example development review was sampled from `75_agree`, so
its observations directly inform preparation of the selected data. The audit
also found no identical sentence texts with conflicting labels within this
variant. These findings support the choice but do not imply that the dataset is
free of ambiguous labels or near duplicates.

### Limitations and preparation still required

Higher annotator agreement does not guarantee correctness. Keep the assisted
review's four uncertain assessments (IDs 50, 57, 79, and 92), partial-context
flags, and text-quality observations available when documenting limitations.
No sentence or reference label is changed or excluded by this selection decision.

After excluding exact repeated occurrences for counting, the selected variant
contains 420 negative, 2,141 neutral, and 887 positive sentences. Neutral accounts
for about 62.1% of distinct texts, so the subset choice does not resolve class
imbalance. Retain macro-F1 as the primary metric, per-class reporting, and a
majority-class baseline.

The five extra identical rows have been identified, but the final policy for
removing or grouping them has not yet been implemented. Finalize exact- and
near-duplicate handling, preserve the original reference labels, and construct
splits that keep retained duplicate groups together. Reserve the reviewed
examples and their retained confirmed duplicate-group counterparts for
development use outside the final test set. Resolve pretrained-checkpoint
training exposure as part of the evaluation design.

Next: finalize preparation and duplicate-grouping rules for `75_agree`, then
create and verify training, validation, and test assignments.


## 2026-11-14 Data preparation: exact duplicates and stratified random splits

Completed exact-duplicate removal and created fixed training, validation, and
test assignments for `75_agree` in
[the dataset-audit notebook](../notebooks/01_dataset_audit.ipynb).

### Exact-duplicate removal

Started with 3,453 original rows. Removed five extra identical sentence-label
occurrences, keeping the first occurrence in source order. All five removed rows
had neutral labels; their zero-based source row indices were 774, 959, 1545,
1682, and 2196. This leaves 3,448 distinct sentences: 420 negative, 2,141 neutral,
and 887 positive.

The selected variant contains no identical sentence texts with conflicting
labels. Retained sentence texts and reference labels match the original archive.
The raw ZIP and source tables were preserved. The four uncertain reviewed
examples were retained with their original reference labels.

### Split policy and reproducible procedure

Selected a sentence-level stratified random holdout split, targeting 70%
training, 15% validation, and 15% testing, with seed 42. Near-duplicate sentences
were retained as independent examples without shared split groups or a
requirement that connected pairs stay together. The evaluation is intended to
allow recurring wording and writing patterns across splits, as may occur in a
similar news environment. The archive does not supply journalist or article IDs,
so this is not an evaluation of generalization to unseen journalists or articles.

Calculated validation and test quotas separately for each sentiment class as
15% of the full deduplicated class count, rounded to whole sentences. Sorted each
class by its SHA-256 sentence identifier, then used a NumPy generator initialized
with seed 42 to sample test sentences from examples outside the 100-example
review. Sampled validation sentences from each class's remaining pool and
assigned the rest to training. Shuffled final row order using seed 42.

The 100 reviewed sentences were reserved for training or validation; 80 entered
training and 20 entered validation. None entered testing. This reservation
applies to the reviewed texts themselves; near-duplicate counterparts are not
automatically reserved. The result is a stratified random split with a
development-only reservation, not an unrestricted random split of every row.

| Split | Negative | Neutral | Positive | Total | Share of retained data (%) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 294 | 1,499 | 621 | 2,414 | 70.01 |
| Validation | 63 | 321 | 133 | 517 | 14.99 |
| Test | 63 | 321 | 133 | 517 | 14.99 |
| Total | 420 | 2,141 | 887 | 3,448 | 100.00 |

The displayed shares are rounded. Stratification preserves approximately the
original class proportions; it does not balance the classes to equal sizes.
These assignments will be reused across all three sentiment approaches.

### Near-duplicate overlap audit

Of the 49 previously reviewed candidate pairs, 31 have both sentence texts in
`75_agree`. The audit retains their existing pair IDs, texts, labels, similarity
scores, and notes, and adds each member's split assignment and boundary flags.
All 31 retained pairs have matching reference labels.

| Relationship between pair members | Candidate pairs |
| --- | ---: |
| Same split | 23 |
| Training / validation | 7 |
| Training / test | 1 |
| Validation / test | 0 |
| Total | 31 |

The eight cross-split pair IDs are 21, 22, 24, 28, 33, 36, 42, and 48. Pair 36
is the sole pair crossing the test boundary: sentence A is in test and sentence B
is in training. It describes closely overlapping Ruukki wagon-part contract
information, with an additional geographic description in one version. The
other seven crossing pairs span training and validation. Counts describe
candidate pairs, not necessarily distinct events or redundant records.

These assignments deliberately permit near-duplicate overlap. Results may be
optimistic for substantially different news or independent events because
closely related wording can occur across splits. This audit covers only the
previously flagged pairs from the character TF-IDF search at cosine similarity
0.90 or higher; it does not establish that all other cross-split examples are
independent. The split was not adjusted based on the observed overlap counts.

### Saved artifacts and verification

Saved the following local CSVs in the Git-ignored processed-data directory:

- [Split assignments](../data/processed/phrasebank_75_agree_splits.csv): all 3,448 retained sentences with source row indices, reference labels, sentence identifiers, review-reservation flags, split assignments, source variant, and seed.
- [Removed exact repetitions](../data/processed/phrasebank_75_agree_removed_exact_duplicates.csv): the five removed occurrences with original text, labels, and source row indices.
- [Near-duplicate split audit](../data/processed/phrasebank_75_agree_near_duplicate_split_audit.csv): all 31 retained candidate pairs and their observed split relationships.

Verified the saved files against the original `Sentences_75Agree.txt` records and
the existing development and near-duplicate review CSVs. Checks confirmed the
exact five repeated occurrences were removed, retained texts and labels were
unchanged, sentence identifiers match recomputed hashes, every retained sentence
has exactly one valid split assignment, and no exact sentence is shared across
splits. Confirmed all 100 reviewed examples remain outside test and all 31
pair-level split assignments and boundary flags match the saved sentence table.

Exact-duplicate handling and split generation are complete. Load these saved
assignments for subsequent experiments. Fit learned preprocessing, including
TF-IDF vocabulary and IDF weights, on training data only; use validation data for
settings and tuning, and retain the test assignments for final evaluation.
Pretrained-checkpoint training exposure remains a separate evaluation issue to
resolve before interpreting FinBERT test results.


## 2026-11-29 Final evaluation and test error review

Completed the common final evaluation in [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb). This entry summarizes development completed after the November 14 data-preparation entry and records the later preflight, freeze, test scoring, review, and exports. Earlier dated proposals/statuses are retained as history; the November 14 independent near-duplicate split policy and the final frozen protocol govern the completed comparison.

### Selected development methods

- Dictionary: LM + direction fallback v1, threshold magnitudes (1, 1), selected on validation. The v2 replacement experiment tied v1 and was not selected. Original artifacts were saved November 15/20.
- TF-IDF + Logistic Regression: training-only `word_only_C20`, selected from 14 unigram/bigram and C configurations. The grid expanded after validation inspection. Original run: `tfidf_logreg_20261124_082605_574359`.
- FinBERT: pinned `yiyanghkust/finbert-pretrain` revision `88ab954a39ea6d3ce2b62cff086dd5ad1172c664`, fresh head/encoder fine-tuning on training only, fresh-run epoch 2 / checkpoint-302 selected by validation macro-F1. Earlier interrupted and warm-start recovery runs are disclosed and excluded. Original selected run: `finbert_20261126_135008_495283`.
- Additional reference: always neutral, chosen from training-label counts.

Detailed development histories remain in [Approach 1](APPROACH_1_FINANCIAL_DICTIONARY.md), [Approach 2](APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md), and [Approach 3](APPROACH_3_FINBERT.md).

### Saved-artifact replay and freeze

The [common evaluation protocol](../docs/FINAL_EVALUATION_PROTOCOL.md) was frozen at **2026-11-29T16:14:51.555957-05:00 (America/New_York)**, before test prediction and test-token-length inspection. Its SHA-256 is `3bb389a0a274ed75be53ffacbef01d1743d5c1930bf39a2cef71434f79a69779`.

In [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb), the saved dictionary rules, TF-IDF pipeline, and local FinBERT export each reproduced **517/517 saved validation predictions with zero mismatches**. Summary/per-class metrics matched at `rtol=atol=1e-12`, and confusion-matrix counts matched exactly. The [preflight report](../outputs/runs/preflight_20261129_155743_851481/preflight_report.json), [13-file artifact manifest](../outputs/runs/preflight_20261129_155743_851481/artifact_manifest.json), and [freeze record with reviewed function definitions](../outputs/runs/preflight_20261129_155743_851481/freeze_record.json) preserve the checks.

The unchanged selected methods and always-neutral reference were then evaluated on the **same 517 test sentence IDs**: 63 negative, 321 neutral, and 133 positive. Original saved order, texts, labels, and split seed 42 were retained. Every comparator returned one valid label per sentence; no test rows were excluded and no training, refitting, calibration, or test-based setting selection was performed. The prediction function accepted only sentence IDs and text; reference labels were attached afterward for scoring.

The frozen source definitions accept only sentence IDs/text for prediction and preserve per-method preprocessing. FinBERT loads local saved files only, uses MPS float32, evaluation mode without gradients, sequential batch size 4, dynamic padding, and max length 160. Selected weights match checkpoint-302 byte for byte. Neither learned model was refitted on training plus validation.

### Validation selection and final test comparison

| Method | Validation accuracy | Validation macro-F1 | Test accuracy | Test macro-F1 |
| --- | ---: | ---: | ---: | ---: |
| Majority reference, always neutral | 0.620890 | 0.255370 | 0.620890 | 0.255370 |
| LM + direction fallback v1, thresholds (1, 1) | 0.702128 | 0.589695 | 0.705996 | 0.587558 |
| Word-only TF-IDF + Logistic Regression, C=20 | 0.854932 | 0.809966 | 0.816248 | 0.738575 |
| FinBERT, selected epoch 2 | 0.930368 | 0.911983 | 0.936170 | 0.922534 |

| Method | Test accuracy | Test macro-F1 | Correct / 517 | Errors |
| --- | ---: | ---: | ---: | ---: |
| Majority reference, always neutral | 0.620890 | 0.255370 | 321 | 196 |
| LM + direction fallback v1, thresholds (1, 1) | 0.705996 | 0.587558 | 365 | 152 |
| Word-only TF-IDF + Logistic Regression, C=20 | 0.816248 | 0.738575 | 422 | 95 |
| FinBERT, selected epoch 2 | 0.936170 | 0.922534 | 484 | 33 |

Final per-class precision/recall/F1/support and matrices are saved for every comparator. The largest selected dictionary/TF-IDF confusions are positive to neutral (84 and 36); FinBERT's largest is neutral to positive (16). FinBERT's final negative/neutral/positive F1 values are 0.906250, 0.955556, and 0.905797.

Post-freeze untruncated-token inspection found a test maximum of **77**, including special tokens. **0/517 sentences (0.00%)** exceed 160. The cap stayed fixed, no rows were excluded, and original texts/labels and seed-42 assignments were unchanged. Final test prediction runtime was not recorded; the final-folder identifier comes from protocol freeze rather than elapsed execution time.

### Targeted six-case test review

The [saved six-case test review](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) was selected **after the fixed test comparison**, with reference labels visible. Seed 42 sampled two rows from each explicitly chosen category after sorting candidates by sentence ID:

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

The source rows are 659, 366, 3450, 3212, 2239, and 801. Saved notes discuss growth/EPS comparisons, mixed market/company statements, a repeated market-volume forecast, and an unspecified employment-related measure. They describe sentence evidence without claiming verified causal model attributions. No model/rule changes or relabeling followed this review.

### Saved evidence and documentation verification

- [Final experiment configuration](../outputs/runs/final_evaluation_20261129_161451_555957/experiment_config.json): four comparators, fixed settings, environment, 14 result-file fingerprints, and eight supporting-record fingerprints.
- [Full-precision test comparison](../outputs/runs/final_evaluation_20261129_161451_555957/test_comparison.csv) and [all 517 test rows, original metadata/labels, four predictions, and truncation flags](../outputs/runs/final_evaluation_20261129_161451_555957/test_predictions.csv).
- [Targeted six-case test review with notes and sampling details](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv).
- Overall comparison figure: [PNG](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) and [PDF](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf).
- Archived [frozen protocol](../outputs/runs/final_evaluation_20261129_161451_555957/FINAL_EVALUATION_PROTOCOL.md), [selected-method record](../outputs/runs/final_evaluation_20261129_161451_555957/frozen_methods.json), [artifact manifest](../outputs/runs/final_evaluation_20261129_161451_555957/artifact_manifest.json), [freeze record](../outputs/runs/final_evaluation_20261129_161451_555957/freeze_record.json), and [preflight report](../outputs/runs/final_evaluation_20261129_161451_555957/preflight_report.json).

The final configuration has SHA-256 `0805d19cc4601dce35ac44bb1754f684ebaf10bb441993ee9968fbdebbf5334c`. Documentation synchronization verified all 14 official result fingerprints, eight supporting-record fingerprints, and 13 selected-artifact fingerprints; reconstructed test summaries/per-class metrics and matrices from existing saved predictions; checked original test-row order/metadata/texts/labels and exact-text hashes; and checked all six review rows, categories, seeds, pool sizes, and preserved labels. The dataset archive checksum and locally measured variant row counts also match the earlier audit.

The user executed the notebooks and models. This documentation synchronization read existing files and computed checksums/counts; it did not execute notebooks, perform new inference/training, install dependencies, download checkpoints, or regenerate data. The frozen protocol, archived draft/frozen snapshots, original run configurations, notebooks, and model artifacts were preserved.

### Interpretation and remaining work

FinBERT ranks first on this fixed test comparison, with 484 correct versus TF-IDF's 422 and the dictionary's 365. These point estimates do not establish statistical significance, performance on independent articles, or absence of prior checkpoint exposure. The explicit near-duplicate retention policy, unaudited financial-language pretraining overlap, adaptive validation development, one selected fresh FinBERT seed, and targeted label-visible review remain limitations.

Model development, final evaluation, result/configuration exports, the six-case review, and the comparison figure are complete. Remaining deliverables are the final report, presentation, and submission-code preparation. Read-only source inspection found example/recovery cell-order dependencies and a staged preflight workflow; [the notebook guide](../notebooks/README.md) records them. No claim of a complete fresh-kernel Run All was made, and notebook code was not changed by this documentation update.
