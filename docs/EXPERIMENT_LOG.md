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
