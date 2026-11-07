# Data

This project will use financial passages with human positive, negative, and
neutral sentiment labels to compare three classification approaches. Financial
PhraseBank v1.0 is the initial dataset under review; the final subset and split
assignments will be chosen after the audit.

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
| Local verification date | 2026-11-04 |
| Language | English |
| Reference labels | `positive`, `negative`, `neutral` |
| License | Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported (CC BY-NC-SA 3.0), confirmed in the bundled `License.txt` |
| Current status | Archive present and checksum verified; extraction and dataset audit pending |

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
It reports 16 annotators and five to eight judgments per sentence. The audit will
inspect how this perspective handles neutral statements and mixed evidence.

The archive uses `sentence@sentiment` text records. The raw labels are strings;
any numeric mapping introduced by our code will be documented explicitly.

## Agreement variants

The archive contains four variants. Counts below are reported by the Hugging Face
dataset card, not yet measured by our audit.

| Archive member within FinancialPhraseBank-v1.0/ | Agreement variant | Reported examples |
| --- | --- | ---: |
| `Sentences_50Agree.txt` | 50% | 4,846 |
| `Sentences_66Agree.txt` | 66% | 4,217 |
| `Sentences_75Agree.txt` | 75% | 3,453 |
| `Sentences_AllAgree.txt` | 100% | 2,264 |

The bundled README describes 4,840 sentences overall, whereas the dataset card
reports 4,846 for the 50% variant. We will count the actual records during the
audit and document the discrepancy. These overlapping variants are not separate
training, validation, and test sets. The 75% variant is a candidate, not a final
selection.

## Storage and preparation

- Preserve the ZIP and extracted original files under `raw/financial_phrasebank/`.
- Save cleaned tables, stable example identifiers, and split assignments under
  `processed/` without overwriting the raw files.
- Keep `raw/` and `processed/` excluded from Git; version the preparation code and
  this documentation.
- Record encoding, parsing rules, missing values, duplicate handling, class
  distribution, available metadata, and the chosen subset during the audit.
- Save the exploration in a notebook and decisions in
  [the experiment log](../docs/EXPERIMENT_LOG.md).

## Citation

Malo et al. (2014). *Good debt or bad debt: Detecting semantic orientations in
economic texts*. Journal of the Association for Information Science and
Technology, 65(4), 782-796.
[Published article](https://doi.org/10.1002/asi.23062).

The archive cites the earlier 2013 in-press version.
[Author manuscript](https://arxiv.org/abs/1307.5336).
