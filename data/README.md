# Data

Updated: November 29, 2026.

The project uses Financial PhraseBank v1.0, selected variant **75_agree**, for English sentence sentiment classification into negative, neutral, or positive. Audit, exact-duplicate removal, fixed split preparation, and final evaluation are complete. Original retained texts and labels are unchanged.

## Dataset record

| Item | Recorded value |
| --- | --- |
| Dataset | Financial PhraseBank |
| Release | v1.0; the bundled README lists 2013-07-19 as its last-modified date |
| Distribution | `takala/financial_phrasebank` on Hugging Face |
| Archive | `FinancialPhraseBank-v1.0.zip` |
| Local archive | `raw/financial_phrasebank/FinancialPhraseBank-v1.0.zip` |
| Size verified locally | 681,890 bytes |
| Download date | Not recorded |
| Local verification date | 2026-11-04; archive checksum rechecked 2026-11-29 |
| Language | English |
| Reference labels | `positive`, `negative`, `neutral` |
| License | Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported (CC BY-NC-SA 3.0), confirmed in the bundled `License.txt` |
| Current status | Archive/source variants audited; 75_agree selected; prepared split reused for completed final evaluation |

Sources:

- [Dataset card](https://huggingface.co/datasets/takala/financial_phrasebank)
- [Archive page](https://huggingface.co/datasets/takala/financial_phrasebank/blob/main/data/FinancialPhraseBank-v1.0.zip)
- [Direct archive download](https://huggingface.co/datasets/takala/financial_phrasebank/resolve/main/data/FinancialPhraseBank-v1.0.zip)
- [License text](https://creativecommons.org/licenses/by-nc-sa/3.0/)

## Archive verification

The local archive's SHA-256 matches the value published on the archive page:

```text
0e1a06c4900fdae46091d031068601e3773ba067c7cecb5b0da1dcba5ce989a6
```

To repeat the check, run from the Application folder:

```bash
shasum -a 256 data/raw/financial_phrasebank/FinancialPhraseBank-v1.0.zip
```

The checksum identifies the exact bytes used even if the download URL changes
later. The archive was already present when documented; its actual download date
has not been inferred from file timestamps.

## Labels and annotation perspective

The bundled README describes human judgments of financial sentiment from an
investor's perspective, using the information explicitly stated in each sentence.
It reports 16 annotators and five to eight judgments per sentence. The completed audit and label-visible development review documented neutral statements, mixed evidence, uncertainty, and text-quality flags without relabeling.

The archive uses `sentence@sentiment` text records. The raw labels are strings;
the fine-tuned FinBERT mapping is negative = 0, neutral = 1, positive = 2. The dictionary and TF-IDF pipeline return string labels.

## Agreement variants

The archive contains four overlapping agreement variants. The local audit measured the raw row counts below, matching the dataset card.

| Archive member within FinancialPhraseBank-v1.0/ | Agreement variant | Locally measured raw rows |
| --- | --- | ---: |
| `Sentences_50Agree.txt` | 50% | 4,846 |
| `Sentences_66Agree.txt` | 66% | 4,217 |
| `Sentences_75Agree.txt` | 75% | 3,453 |
| `Sentences_AllAgree.txt` | 100% | 2,264 |

The bundled README describes 4,840 sentences overall, while 50_agree has 4,846 raw rows. The audit found 4,840 distinct sentence-label pairs but 4,838 distinct sentence texts because two texts have conflicting labels. This arithmetic is a possible explanation of the release discrepancy, not confirmation of its historical counting procedure. The overlapping variants are not separate training, validation, and test sets. **75_agree is the selected variant**; the two 50_agree label conflicts are absent from it.

## Storage and preparation

- Preserve the ZIP and source files under `raw/financial_phrasebank/`. The audit reads ZIP members as ISO-8859-1, splits each nonblank record at its last `@`, and strips the label field. Canonical sentence text is preserved.
- The selected 75_agree source has 3,453 rows. Remove only the five extra identical sentence-label occurrences, keeping first source occurrences: zero-based source rows **774, 959, 1545, 1682, 2196**. All removed occurrences are neutral.
- Retain **3,448 distinct sentences**: 420 negative, 2,141 neutral, 887 positive. Do not rewrite or relabel them.
- Reuse [`processed/phrasebank_75_agree_splits.csv`](processed/phrasebank_75_agree_splits.csv), SHA-256 `5bc2e0900dff47f370f121f49b82cbf183f3d6a1fd430b9cdf9dee44beed8c21`. Seed 42 targets a stratified 70/15/15 sentence-level split.
- Preserve [the removed-row audit](processed/phrasebank_75_agree_removed_exact_duplicates.csv) and [near-duplicate split audit](processed/phrasebank_75_agree_near_duplicate_split_audit.csv). Source row indices and exact-text SHA-256 IDs identify retained records, not original articles.
- Keep raw/processed data Git-ignored; version the notebook procedure and this documentation. Existing saved assignments are the authoritative input for all completed methods.

| Split | Negative | Neutral | Positive | Total |
| --- | ---: | ---: | ---: | ---: |
| Training | 294 | 1,499 | 621 | 2,414 |
| Validation | 63 | 321 | 133 | 517 |
| Test | 63 | 321 | 133 | 517 |

The [100-example development review](processed/development_sample_review.csv) was assisted and label-visible: 80 examples entered training, 20 validation, none test. Uncertain review IDs 50, 57, 79, and 92 and all original labels were preserved.

Near-duplicate sentences were deliberately retained as independent splitting units, without shared groups: of 31 retained flagged pairs, seven cross training/validation, one crosses training/test (pair 36), and 23 stay within a split. Article and journalist IDs are unavailable. This policy permits recurring wording and may make results optimistic for substantially different news.

## Dictionary resource

The dictionary method uses `raw/loughran_mcdonald/Loughran-McDonald_MasterDictionary_1993-2025.csv`, SHA-256 `e2d1328682bab7d2187684fb9f5420bb730401c9eefc00daf835edd203f4859d`. Positive/negative flags greater than zero produce 347 positive and 2,345 negative words. Source provenance and the recorded academic-use/commercial-licensing statement are in [Approach 1](../docs/APPROACH_1_FINANCIAL_DICTIONARY.md); these records do not establish unrestricted redistribution rights.

## Evaluation and review status

The [common protocol](../docs/FINAL_EVALUATION_PROTOCOL.md) was frozen before final test prediction. All four comparators used the same 517 test rows without resplitting, exclusions, or changed labels. Saved outputs and metadata are described in [the output guide](../outputs/README.md); [the six-case post-test review](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) is targeted, assistant-aided, and label-visible. It does not replace the source labels.

The [dataset-audit notebook](../notebooks/01_dataset_audit.ipynb), [Methods notes](../METHODS.md), and [experiment log](../docs/EXPERIMENT_LOG.md) preserve the preparation evidence. Model checkpoint exposure is a separate limitation documented in [Approach 3](../docs/APPROACH_3_FINBERT.md); keeping data in a new project split cannot establish no prior model exposure.

## Citation

Malo et al. (2014). *Good debt or bad debt: Detecting semantic orientations in
economic texts*. Journal of the Association for Information Science and
Technology, 65(4), 782-796.
[Published article](https://doi.org/10.1002/asi.23062).

The archive cites the earlier 2013 in-press version.
[Author manuscript](https://arxiv.org/abs/1307.5336).
