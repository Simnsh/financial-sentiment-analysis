# CS150 Financial Sentiment Analysis

Updated: November 29, 2026.

This project compares a financial dictionary, TF-IDF with Logistic Regression, and fine-tuned FinBERT for classifying English financial **sentences** as **negative**, **neutral**, or **positive**. Development selection, the frozen final test comparison, and a targeted qualitative test review are complete.

## Experimental question

How do a financial word-list baseline, TF-IDF with Logistic Regression, and a pretrained financial-language model compare in classifying financial sentences as positive, negative, or neutral?

## Approaches

1. **Financial dictionary:** Loughran–McDonald plus direction fallback v1, threshold magnitudes (1, 1). The fallback applies only when neither LM sentiment category matches.
2. **TF-IDF with Logistic Regression:** selected training-only `word_only_C20` pipeline, using word unigrams and C=20. Fourteen unigram/bigram and C configurations were compared on validation; the grid expanded during development.
3. **FinBERT fine-tuning:** `yiyanghkust/finbert-pretrain` at revision `88ab954a39ea6d3ce2b62cff086dd5ad1172c664`, with a fresh three-class sentiment head and encoder fine-tuned on training examples. Validation macro-F1 selected fresh-run epoch 2.

An **always-neutral reference**, chosen from training-label counts, accompanies the three main methods. Detailed method, development, provenance, and final-test records are in [Approach 1](docs/APPROACH_1_FINANCIAL_DICTIONARY.md), [Approach 2](docs/APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md), and [Approach 3](docs/APPROACH_3_FINBERT.md).

## Data and evaluation

The selected dataset is Financial PhraseBank v1.0's **`75_agree`** variant. Removing five extra identical sentence-label occurrences from 3,453 raw rows, keeping first source occurrences, leaves **3,448 distinct sentences**. Original texts and labels are preserved. Labels follow the investor perspective and only explicitly stated sentence information; sector attribution and stock-return prediction are outside this task. See [data documentation](data/README.md) for provenance and usage terms.

The saved sentence-level stratified random assignments target **70/15/15**, with seed **42**:

| Split | Negative | Neutral | Positive | Total |
| --- | ---: | ---: | ---: | ---: |
| Training | 294 | 1,499 | 621 | **2,414** |
| Validation | 63 | 321 | 133 | **517** |
| Test | 63 | 321 | 133 | **517** |

All 100 label-visible development-review examples remain outside test: 80 training and 20 validation. Near-duplicate sentences were retained and split independently, without shared groups. Of 31 retained flagged pairs, seven cross training/validation, one crosses training/test, and 23 stay within a split. Recurring wording can make results optimistic for substantially different news. Article and journalist IDs are unavailable.

Reuse the [saved assignments](data/processed/phrasebank_75_agree_splits.csv), SHA-256 `5bc2e0900dff47f370f121f49b82cbf183f3d6a1fd430b9cdf9dee44beed8c21`. TF-IDF vocabulary/IDF estimation, Logistic Regression fitting, and FinBERT weight updates used training examples only. Validation guided rule thresholds, hyperparameters, and epoch selection. Neither learned model was refitted on training plus validation.

The [common protocol](docs/FINAL_EVALUATION_PROTOCOL.md) was frozen at **2026-11-29T16:14:51.555957-05:00 (America/New_York)**, after all three methods reproduced 517/517 saved validation predictions and their saved metrics. Final prediction used the same 517 test IDs for all four comparators, with no fitting or test-guided selection. Macro-F1 is primary; accuracy, per-class precision/recall/F1/support, and confusion matrices are also saved. Label order is negative, neutral, positive; matrix rows are actual and columns predicted; undefined metrics use `zero_division=0`.

FinBERT checkpoint research is complete. No PhraseBank sentiment fine-tuning is documented for the selected pretraining release, but complete absence of prior exposure or pretraining text overlap is **not established**. A new project split cannot erase prior checkpoint exposure.

## Current status

The environment, data audit, fixed preparation/splits, all three development experiments, local saved-artifact replay, protocol freeze, final test evaluation, six-case targeted test review, configuration/fingerprint exports, and overall comparison figures are complete. Remaining work is the final report, presentation, and submission-code preparation.

The notebooks retain interactive development and recovery cells. Their saved outputs were checked, but a complete fresh-kernel Run All of the development notebooks has not been verified. See [notebook execution notes](notebooks/README.md) before attempting a replay.

## Final test results

All rows use the same 517 sentences. Display values are rounded; the [comparison CSV](outputs/runs/final_evaluation_20261129_161451_555957/test_comparison.csv) retains full precision.

| Method | Test accuracy | Test macro-F1 | Correct / 517 | Errors |
| --- | ---: | ---: | ---: | ---: |
| Majority reference, always neutral | 0.620890 | 0.255370 | 321 | 196 |
| LM + direction fallback v1, thresholds (1, 1) | 0.705996 | 0.587558 | 365 | 152 |
| Word-only TF-IDF + Logistic Regression, C=20 | 0.816248 | 0.738575 | 422 | 95 |
| FinBERT, selected epoch 2 | 0.936170 | 0.922534 | 484 | 33 |

FinBERT ranks first on this fixed sentence-level comparison. Interpret the result with the retained near-duplicate wording, adaptive validation development, single-run training, and unaudited checkpoint-exposure limitations. The comparison alone establishes neither statistical significance nor article-level independence.

The [six-case test review](outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) contains two dictionary positive misses corrected by FinBERT, two TF-IDF negative misses corrected by FinBERT, and two FinBERT neutral-to-positive errors. Sampling used seed 42 within deliberately chosen categories after sorting by sentence ID. It is assisted, label-visible descriptive review with original labels preserved, not independent annotation or an accuracy estimate.

Final local evidence:

- [Experiment configuration](outputs/runs/final_evaluation_20261129_161451_555957/experiment_config.json), [all test predictions](outputs/runs/final_evaluation_20261129_161451_555957/test_predictions.csv), and [output guide](outputs/README.md).
- Comparison chart: [PNG](outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) / [PDF](outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf).
- [Preflight report](outputs/runs/preflight_20261129_155743_851481/preflight_report.json), [selected-artifact manifest](outputs/runs/preflight_20261129_155743_851481/artifact_manifest.json), and [freeze record](outputs/runs/preflight_20261129_155743_851481/freeze_record.json).
- FinBERT used local saved weights/tokenizer, MPS float32, batch size 4, dynamic padding, and a fixed 160-token cap. **0/517 test sentences were truncated**.

## Set up and run

The project uses Python 3.12, [uv](https://docs.astral.sh/uv/), a project-local `.venv`, `pyproject.toml`, `uv.lock`, and an editable `src/financial_sentiment` package. The current project environment is already configured. For a fresh setup, use the actual Application folder:

```bash
cd "/Users/iangoh/Desktop/CS150 - final project/Application"
uv sync --locked
uv run python -m ipykernel install --sys-prefix --name cs150-financial-sentiment --display-name "Python (CS150 Financial Sentiment)"
uv run jupyter lab
```

Select **Python (CS150 Financial Sentiment)**. For VS Code, open the Application folder and select its `.venv/bin/python` interpreter. The [environment-check notebook](notebooks/00_environment_check.ipynb) uses synthetic examples, not evaluation data.

For existing results, read the saved CSVs rather than rerunning training or regenerating assignments. The current notebooks use the explicit Application `PROJECT_ROOT`; the run records contain absolute local artifact paths. A submission used on another machine needs matching resources/artifacts and appropriate root-path configuration. Raw data, model weights, and run outputs are Git-ignored and are not automatically included in a code-only ZIP. The [notebook guide](notebooks/README.md) documents current execution limitations.

## Project organization

| Location | Purpose |
| --- | --- |
| [notebooks/](notebooks/README.md) | Interactive audit, development, final evaluation, and figure-generation records |
| `src/financial_sentiment/` | Editable package scaffold; current method/evaluation functions are defined in notebooks |
| `configs/experiment.toml` | Initial seed, label order, and metric defaults |
| [data/](data/README.md) | Dataset/dictionary provenance and local raw/processed resources |
| [outputs/](outputs/README.md) | Saved runs, selected artifacts, final results, analysis, and figures |
| [METHODS.md](METHODS.md) | Implemented methods, common protocol, results, and limitations |
| [docs/EXPERIMENT_LOG.md](docs/EXPERIMENT_LOG.md#2026-11-29-final-evaluation-and-test-error-review) | Dated decisions and evidence, including the final evaluation |
| [docs/FINAL_EVALUATION_PROTOCOL.md](docs/FINAL_EVALUATION_PROTOCOL.md) | Frozen evaluation rules; preserve its recorded fingerprint |

Recorded principal versions: Python 3.12.0, NumPy 2.5.4, pandas 3.1.0, scikit-learn 1.9.1, joblib 1.6.0, PyTorch 2.15.0, Transformers 5.24.1, and Accelerate 1.16.0. Plotting uses Matplotlib 3.11.2 and seaborn 0.13.2 in the existing environment; `uv.lock` records the dependency set. FinBERT ran on the user's Apple M2 MacBook Air with 16 GB unified memory.
