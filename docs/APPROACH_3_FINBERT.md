# Approach 3: FinBERT fine-tuned for financial sentence sentiment

Updated: November 29, 2026.

**Status:** Checkpoint research, the selected fresh fine-tuning run, validation-based epoch selection, saved-model replay, frozen final test evaluation, and qualitative reviews are complete. The selected model remains **epoch 2 of `finbert_20261126_135008_495283`**, initialized from the pinned `yiyanghkust/finbert-pretrain` release. Validation accuracy / macro-F1 remain **0.930368 / 0.911983** (481 correct, 36 errors). Final test accuracy / macro-F1 are **0.936170 / 0.922534**: **484 correct and 33 errors out of 517 sentences**. The selected weights were not updated after development selection.

Implementation: [04_finbert.ipynb](../notebooks/04_finbert.ipynb). Related records: [Approach 1](APPROACH_1_FINANCIAL_DICTIONARY.md) and [Approach 2](APPROACH_2_TFIDF_LOGISTIC_REGRESSION.md). The user ran the notebook cells, package installation, downloads, training, and exports; this record was updated by inspecting the saved artifacts without executing a notebook or model.

## Task and fixed data

Classify English financial sentences as negative, neutral, or positive using Financial PhraseBank's investor perspective and only explicitly stated sentence information. This is sentence sentiment classification; sector attribution and stock-return prediction are outside this experiment.

The source is Financial PhraseBank v1.0 `75_agree`. Five extra identical sentence-label occurrences were removed, keeping first source occurrences and leaving 3,448 distinct retained sentences. Original texts and reference labels remain unchanged.

Reuse [the saved sentence-level assignments](../data/processed/phrasebank_75_agree_splits.csv), with fixed seed 42 and stratified 70/15/15 targets:

| Split                  | Negative | Neutral | Positive | Total |
| ---------------------- | -------: | ------: | -------: | ----: |
| Training               |      294 |   1,499 |      621 | 2,414 |
| Validation             |       63 |     321 |      133 |   517 |
| Test, final evaluation |       63 |     321 |      133 |   517 |

Split-file SHA-256: `5bc2e0900dff47f370f121f49b82cbf183f3d6a1fd430b9cdf9dee44beed8c21`.

The Approach 3 development notebook checks this checksum and retains only training and validation rows for development; the later common test workflow is in [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb). Reading the shared CSV passes through test rows, but does not retain them as a test dataset, inspect their sentence lengths, or generate test predictions. There is no resplitting or seed change. The selected model is trained only on the training split; it has not been refitted on training plus validation.

The prior assisted 100-example development review was label-visible: 80 examples are training, 20 validation, and none test. It is not independent annotation or an accuracy result. Original labels, including uncertain review IDs 50, 57, 79, and 92, remain preserved.

## Checkpoint provenance and route selection

### Candidates researched

The name FinBERT is used by distinct research projects and does not identify a unique checkpoint, training history, or evaluation protocol. Three candidate releases were considered:

| Checkpoint and recorded revision                                             | Documented training/task                                                                                                                                                        | Role in this project                                                                                              |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `yiyanghkust/finbert-pretrain` at `88ab954a39ea6d3ce2b62cff086dd5ad1172c664` | Financial-language pretraining; the source configuration declares `BertForMaskedLM`. No PhraseBank sentiment fine-tuning is documented for this release.                        | **Selected initialization:** add a fresh three-class head and fine-tune on our training split.                    |
| `yiyanghkust/finbert-tone` at `4921590d3c0c3832c0efea24c8381ce0bda7844b`     | Financial-language pretraining followed by sentiment fine-tuning on 10,000 manually annotated analyst-report sentences. Existing output IDs: 0 neutral, 1 positive, 2 negative. | Researched alternative for transfer evaluation of an existing classifier; not the source of the reported results. |
| `ProsusAI/finbert` at `0bc2ac10dda6929bcb1f77ccc43c7ec5c424f031`             | BERT adapted on Reuters TRC2 financial text and sentiment-fine-tuned on Financial PhraseBank. Existing output IDs: 0 positive, 1 negative, 2 neutral.                           | Known PhraseBank-exposed classifier; not selected for the main comparison.                                        |

Primary sources: [HKUST pretrained model card](https://huggingface.co/yiyanghkust/finbert-pretrain) and [recorded revision](https://huggingface.co/yiyanghkust/finbert-pretrain/commit/88ab954a39ea6d3ce2b62cff086dd5ad1172c664); [HKUST tone card at the recorded revision](https://huggingface.co/yiyanghkust/finbert-tone/blob/4921590d3c0c3832c0efea24c8381ce0bda7844b/README.md); [Prosus model card](https://huggingface.co/ProsusAI/finbert) and [authors' repository](https://github.com/ProsusAI/finBERT).

The HKUST source card describes **4.9 billion pretraining tokens**: 2.5B from corporate reports (10-K/10-Q), 1.3B from earnings-call transcripts, and 1.1B from analyst reports. The authors' paper describes the pretraining corpora and separate downstream experiments on PhraseBank, AnalystTone, and FiQA. PhraseBank was therefore used within that research program; this does not establish that every released checkpoint contains PhraseBank-fine-tuned weights. [Yang, Uy, and Huang (2020), Sections 3-5](https://arxiv.org/html/2006.08097v1).

**Known facts and uncertainty:** Prosus explicitly documents PhraseBank sentiment supervision. HKUST's tone release documents analyst-report supervision, and its pretraining release is presented as a language model for downstream adaptation. The latter release gives stronger control over this project's supervised label exposure. However, a model card's silence is not proof of no exposure, no sentence-level pretraining overlap audit was performed, and the complete training history of the downloaded weights has not been independently certified. The architecture/load report alone cannot establish absence of prior exposure.

**Selected route:** financial-language pretraining by the original authors, followed by project-specific sentiment fine-tuning of the encoder and a new classifier using only our training examples. Using an existing sentiment classifier unchanged would instead measure transfer from its prior sentiment supervision. A new project split cannot erase a downloaded model's previous exposure to sentences or labels. In particular, the project's reserved rows would not establish independent unseen-example performance for the PhraseBank-trained Prosus classifier. The saved assignments remain unchanged; no alternative evaluation dataset was substituted.

### Usage terms

The [HKUST authors' repository](https://github.com/yya518/FinBERT) carries Apache-2.0 and the model card invites academic citation and downstream fine-tuning. The inspected Hugging Face release does not explicitly name a model-weight license, so its precise weight-license scope remains unresolved. The user chose to proceed for this educational project; no checkpoint-specific written clarification from an author is recorded. This record does not infer unrestricted rights from educational use or label the hosted weights definitively Apache-2.0.

For the unselected Prosus alternative, the [model card](https://huggingface.co/ProsusAI/finbert) specifies CC BY-NC-SA 4.0 for weights, while the [repository notice](https://github.com/ProsusAI/finBERT#important-licensing-notice) distinguishes its Apache-2.0 code license from model weights and training data.

## Implemented method

### Environment and hardware

Project root: `/Users/iangoh/Desktop/CS150 - final project/Application`. The existing `uv` project uses `pyproject.toml`, `uv.lock`, the local `.venv`, and the `Python (CS150 Financial Sentiment)` kernel. The user added `torch`, `transformers`, and `accelerate` with `uv add`; no second implementation was created in the Codex working directory.

Environment recorded in the final run configuration:

| Component               | Recorded value                           |
| ----------------------- | ---------------------------------------- |
| Python                  | 3.12.0, native arm64                     |
| macOS                   | 26.5                                     |
| PyTorch (`torch`)       | 2.15.0                                   |
| Transformers            | 5.24.1                                   |
| Accelerate              | 1.16.0                                   |
| NumPy                   | 2.5.4                                    |
| pandas                  | 3.1.0                                    |
| scikit-learn            | 1.9.1                                    |
| Training device / dtype | Apple GPU through `mps`; `torch.float32` |

The user's hardware report identified an M2 MacBook Air with 16 GB unified memory, an 8-core CPU, and a 10-core GPU. PyTorch reported MPS built and available. A four-example forward check on the GPU produced finite loss and logits of shape `(4, 3)` without updating weights. Hardware identifiers are not needed for reproducibility and are not recorded here. No peak-memory benchmark was performed.

### Tokenization and model initialization

- Both source model and tokenizer use the pinned HKUST pretraining revision above.
- `BertTokenizer` converts exact stored sentence texts into model inputs. Its saved configuration enables lowercasing; no additional custom cleaning, stop-word removal, or stemming was introduced.
- The project inspected token lengths on training and validation only, with special tokens included:

| Split      | Mean tokens | Median | Maximum | Over 128 tokens |
| ---------- | ----------: | -----: | ------: | --------------: |
| Training   |   29.899337 |     27 |     134 |               1 |
| Validation |   30.934236 |     28 |      76 |               0 |

- Tokenization uses `add_special_tokens=True`, `truncation=True`, `max_length=160`, and `padding=False`. Dynamic batch padding via `DataCollatorWithPadding` pads only to the longest sentence in each batch. The 160-token cap covers all observed development sentences; it is a practical choice rather than an optimized or required length. No development sentence exceeds it. Test lengths were not inspected when choosing the cap; the later post-freeze audit is recorded below.
- Input fields are `input_ids`, `attention_mask`, and `token_type_ids`, with integer class targets under `labels`. The four-example batch check had input shape `(4, 35)` and label shape `(4,)`.
- `BertForSequenceClassification` loads the pretrained encoder and creates a fresh three-class sentiment head. Pretraining prediction/sentence-relationship heads were reported unused, and the classifier weight and bias were newly initialized; these were expected task-head changes. There were no reported missing encoder weights.
- Our new mapping is **negative = 0, neutral = 1, positive = 2**. It was explicitly set and saved; it is not copied from either existing sentiment classifier.
- The resulting model has **109,754,115 parameters**, all trainable. The saved configuration has 12 encoder layers, hidden size 768, 12 attention heads, vocabulary size 30,873, and 512 position embeddings. Hidden and attention dropout are 0.1.

### Training, validation, and checkpoint selection

One hyperparameter configuration and a three-epoch selection rule were recorded before training. Encoder and classifier weights are updated on the 2,414 training examples only. Validation labels guide checkpoint selection, not gradient updates. There was no FinBERT learning-rate/batch-size grid, early-stopping callback, class resampling, or class weighting in this experiment.

| Setting                          | Value                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------ |
| Epoch budget                     | 3 complete training passes                                                           |
| Optimizer                        | PyTorch AdamW (`adamw_torch`)                                                        |
| Initial learning rate / schedule | `2e-5`; linear decay; zero warmup steps                                              |
| Weight decay                     | 0.01                                                                                 |
| Adam betas / epsilon             | `(0.9, 0.999)` / `1e-8`                                                              |
| Training batch size              | 4 per device                                                                         |
| Gradient accumulation            | 4 batches; effective batch size 16 except a smaller final group                      |
| Evaluation batch size            | 4                                                                                    |
| Gradient clipping                | Maximum norm 1.0                                                                     |
| Objective                        | Single-label cross-entropy; label smoothing 0                                        |
| Model/data seeds                 | 42 / 42; seed set before fresh head initialization                                   |
| Precision                        | Float32; `fp16=False`, `bf16=False`                                                  |
| Evaluation and checkpoint saving | After each epoch                                                                     |
| Selection                        | Highest validation macro-F1; earlier epoch retained if tied; no tie occurred         |
| Final model loading              | `load_best_model_at_end=True`                                                        |
| Checkpoint retention             | `save_total_limit=2`                                                                 |
| Data loading / logs              | Random training sampling; workers 0; pinned memory off; log every 25 optimizer steps |
| External reporting / uploads     | Disabled                                                                             |

The saved JSON includes all actual `TrainingArguments` defaults as well as the planned settings. There are **151 optimizer steps per epoch and 453 total**. Fixed seeds do not guarantee identical results across hardware/software; `full_determinism=False` is recorded.

The shared `evaluate_predictions` function was copied from Approach 2 (originally defined in Approach 1). It returns accuracy/macro-F1, per-class precision/recall/F1/support, and a confusion matrix, with label order `['negative', 'neutral', 'positive']`, `zero_division=0`, rows actual, and columns predicted. The Trainer adapter converts logits to class IDs by `argmax`, maps IDs to string labels, and uses that function. A synthetic three-example adapter check gave accuracy and macro-F1 of 1.0; this was a software check, not a model result. No reusable package-level evaluator is assumed.

## Interrupted attempt, recovery run, and selected fresh run

The training history includes an error and a recovery that must not be conflated with the planned experiment:

1. **Interrupted attempt:** `finbert_20261126_123556_012383`. One epoch and 151 optimizer steps completed. First-epoch validation inference ran, but metric calculation failed with `NameError: evaluate_predictions is not defined`. No completed validation score or checkpoint was recorded for this attempt. Its model weights had already changed.
2. **Warm-start recovery run:** `finbert_20261126_133348_153036`. The missing evaluator was defined and checked, but a fresh Trainer was initially created around the already updated model. Three further epochs selected recovery epoch 2 at macro-F1 **0.9175450933166026**. A fresh Trainer did not reset the model weights: this had the earlier epoch plus additional training, with a new optimizer/schedule. It is preserved as recovery history and **excluded from the planned three-epoch comparison**.
3. **Fresh run used for all current Approach 3 results:** `finbert_20261126_135008_495283`. The original pinned encoder was reloaded, the classifier was freshly initialized after seed 42, and a new Trainer/output folder was created. The three-epoch experiment then completed. Saved notebook execution counts show model loading before Trainer construction and training. Selection uses this run, even though the recovery run had a higher observed validation score.

This reset addressed training-state reuse; it did not make the broader development process blind to previously viewed validation information. The earlier observations are disclosed rather than treating this as the only validation exposure.

## Epoch results and selected validation performance

The fresh run's exported epoch results are:

| Epoch | Optimizer step | Validation loss | Validation accuracy | Validation macro-F1 |
| ----- | -------------: | --------------: | ------------------: | ------------------: |
| 1     |            151 |        0.222045 |            0.912959 |            0.895739 |
| **2** |        **302** |    **0.255362** |        **0.930368** |        **0.911983** |
| 3     |            453 |        0.315128 |            0.926499 |            0.907705 |

**Selection:** `checkpoint-302`, epoch 2, with full-precision accuracy **0.9303675048355899** and macro-F1 **0.911983076021154**. Epoch 1 had the lowest validation loss, but macro-F1 was the declared selection metric. Epoch 3's lower macro-F1 does not justify automatically training additional epochs. The epoch-display training losses are periodic logging-window values and are not presented here as full-epoch means.

The Trainer-reported `train_runtime` is **529.0961 seconds**, approximately 8 minutes 49 seconds, for this training call with its validation/checkpoint work. It excludes the earlier attempts and prior environment/model preparation. This is one observed run, not a hardware benchmark or pure GPU-compute measurement; its scope differs from Approach 2's pipeline-fit timing.

Selected per-class validation results:

| Class    | Precision |   Recall |       F1 | Support |
| -------- | --------: | -------: | -------: | ------: |
| Negative |  0.876923 | 0.904762 | 0.890625 |      63 |
| Neutral  |  0.956250 | 0.953271 | 0.954758 |     321 |
| Positive |  0.893939 | 0.887218 | 0.890566 |     133 |

Selected confusion matrix:

| Actual / Predicted | Negative | Neutral | Positive |
| ------------------ | -------: | ------: | -------: |
| Negative           |       57 |       2 |        4 |
| Neutral            |        5 |     306 |       10 |
| Positive           |        3 |      12 |      118 |

The diagonal totals **481/517 correct**, leaving **36 errors**. Positive recall is 118/133 = 88.72%; positive precision is 118/132 = 89.39%. The largest single confusion is positive to neutral (12 sentences). These are validation development results, not final test estimates.

### Comparison with the other selected approaches

| Method                                        | Validation accuracy | Validation macro-F1 |
| --------------------------------------------- | ------------------: | ------------------: |
| LM + direction fallback v1, thresholds (1, 1) |            0.702128 |            0.589695 |
| Word-only TF-IDF + Logistic Regression, C=20  |            0.854932 |            0.809966 |
| FinBERT, selected fresh-run epoch 2           |        **0.930368** |        **0.911983** |

FinBERT exceeds the selected TF-IDF model by **0.102017 macro-F1** and approximately **7.54 percentage points of accuracy**, with 39 more correct predictions overall (481 versus 442). That net count does not establish which individual errors were corrected or introduced. The table compares selected development configurations, with different prior knowledge and selection histories, and does not establish statistical significance or general superiority on unseen news. Approach 1/2 results and artifacts remain unchanged.

## Six-case validation error review

All 36 errors were saved. Six were sampled uniformly from the error table using `random_state=42`, without stratifying by confusion category. Their saved review-case order, exact texts, sentence IDs, original labels, predictions, and notes are preserved in the exports.

| Case | Source row index | Reference / Prediction | Observation                                                                                                                                                                                           |
| ---- | ---------------: | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    |             1217 | Neutral / Positive     | Future nuclear/hydro conditions and a "good year" are mentioned, but an explicit financial benefit is not stated. The positive output overinterprets the sentence.                                    |
| 2    |             1387 | Positive / Neutral     | NAVTEQ's commanding lead and possible navigation-data leadership describe favorable competitive strength that the model missed.                                                                       |
| 3    |               28 | Positive / Neutral     | The portfolio's fair value doubled after the Kapiteeli acquisition. This supports the positive reference but does not establish organic growth or profitability; the numerical formatting is unusual. |
| 4    |             1171 | Positive / Neutral     | Convenience and proximity to residential areas describe a favorable mall location. Sales/profit effects are not explicitly stated, so the financial implication is less direct.                       |
| 5    |             3042 | Neutral / Negative     | "Challenge" describes making an artistic piece look raw, rather than an adverse financial development.                                                                                                |
| 6    |             3360 | Negative / Positive    | Market share explicitly shrank from 48% to 47.59%, a decline of 0.41 percentage points. The prediction reverses the stated direction.                                                                 |

The sample contains three positive-to-neutral errors, two neutrals assigned directional sentiment, and one negative-to-positive error. This is an assistant-assisted, label-visible development review, not independent annotation, an accuracy estimate, or a measurement of pattern prevalence across all errors. No sentence or reference label was changed. The more indirect implications in cases 3/4 are recorded as interpretive limitations rather than a basis for relabeling.

Possible lexical cues such as "good" and "challenge" are hypotheses for further investigation, not verified causal explanations of model decisions. No attention, attribution, or coefficient-style analysis was performed for FinBERT, and this sample does not establish general negation or numerical-reasoning ability. Model settings were not revised following this selected-run error review.

## Frozen final test evaluation (November 29, 2026)

The [common evaluation protocol](../docs/FINAL_EVALUATION_PROTOCOL.md) was frozen at **2026-11-29T16:14:51.555957-05:00 (America/New_York)**, before test prediction and test-token-length inspection. Its SHA-256 is `3bb389a0a274ed75be53ffacbef01d1743d5c1930bf39a2cef71434f79a69779`.

In [05_final_evaluation.ipynb](../notebooks/05_final_evaluation.ipynb), the saved dictionary rules, TF-IDF pipeline, and local FinBERT export each reproduced **517/517 saved validation predictions with zero mismatches**. Summary/per-class metrics matched at `rtol=atol=1e-12`, and confusion-matrix counts matched exactly. The [preflight report](../outputs/runs/preflight_20261129_155743_851481/preflight_report.json), [13-file artifact manifest](../outputs/runs/preflight_20261129_155743_851481/artifact_manifest.json), and [freeze record with reviewed function definitions](../outputs/runs/preflight_20261129_155743_851481/freeze_record.json) preserve the checks.

The unchanged selected methods and always-neutral reference were then evaluated on the **same 517 test sentence IDs**: 63 negative, 321 neutral, and 133 positive. Original saved order, texts, labels, and split seed 42 were retained. Every comparator returned one valid label per sentence; no test rows were excluded and no training, refitting, calibration, or test-based setting selection was performed. The prediction function accepted only sentence IDs and text; reference labels were attached afterward for scoring.

Both the model and tokenizer were loaded from the local `selected_model/` export with `local_files_only=True`. Prediction used Apple MPS, float32, evaluation mode and `torch.no_grad()`, sequential batches of **4**, dynamic padding, special tokens, and the unchanged **160-token** cap. Class IDs remained negative = 0, neutral = 1, positive = 2, with maximum-logit prediction.

The selected weights and `checkpoint-302/model.safetensors` have the same SHA-256, `f455bf533e7f67cb6618e4908553a953130a60df988dbb6650ef9466484c5b8b`. The final result uses the selected fresh run rather than the excluded warm-start recovery.

Full-precision test accuracy is **0.9361702127659575** and macro-F1 is **0.9225342190016104**.

| Class    | Precision |   Recall |       F1 | Support |
| -------- | --------: | -------: | -------: | ------: |
| Negative |  0.892308 | 0.920635 | 0.906250 |      63 |
| Neutral  |  0.974110 | 0.937695 | 0.955556 |     321 |
| Positive |  0.874126 | 0.939850 | 0.905797 |     133 |

| Actual / Predicted | Negative | Neutral | Positive |
| ------------------ | -------: | ------: | -------: |
| Negative           |       58 |       3 |        2 |
| Neutral            |        4 |     301 |       16 |
| Positive           |        3 |       5 |      125 |

The diagonal totals **484/517 correct**, with **33 errors**. Negative recall is **58/63 = 92.06%**, neutral recall is **301/321 = 93.77%**, and positive recall is **125/133 = 93.98%**. Positive precision is **125/143 = 87.41%**: 18 positive predictions have another reference class, including **16 neutral sentences**. Neutral to positive is the largest remaining confusion.

Test macro-F1 is approximately **0.010551 above** the selected validation value. No additional training or setting selection followed this result; the scores concern different sentence sets.

### Test token-length audit

Lengths were measured only after protocol freeze, using the saved tokenizer with special tokens, no padding, and no truncation. The longest test sentence has **77 tokens**. **0/517 sentences (0.00%)** exceed 160, so none was truncated. A length of exactly 160 would not count as truncation. All 517 rows remain in the evaluation denominator; the cap was not changed after this audit.

### Common final comparison

| Method                                        | Test accuracy | Test macro-F1 | Correct / 517 | Errors |
| --------------------------------------------- | ------------: | ------------: | ------------: | -----: |
| Majority reference, always neutral            |      0.620890 |      0.255370 |           321 |    196 |
| LM + direction fallback v1, thresholds (1, 1) |      0.705996 |      0.587558 |           365 |    152 |
| Word-only TF-IDF + Logistic Regression, C=20  |      0.816248 |      0.738575 |           422 |     95 |
| FinBERT, selected epoch 2                     |      0.936170 |      0.922534 |           484 |     33 |

FinBERT has the highest test accuracy and macro-F1 in this fixed comparison. Its macro-F1 advantage over TF-IDF is approximately **0.183959**, with **62 additional correct predictions** (484 versus 422). This is a point comparison on the saved sentence-level split, with the prior-exposure and near-duplicate limitations below; it does not establish statistical significance or general superiority on independent news.

### Six-case targeted test review

| Source row | Reference | Dictionary | TF-IDF   | FinBERT  | Observation                                                                                                                                                                                 |
| ---------: | --------- | ---------- | -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|        659 | positive  | neutral    | positive | positive | Finnair's 32.6% Asian-sector growth: Reported business growth supports the positive reference; it falls outside the narrow dictionary direction patterns.                                   |
|        366 | positive  | neutral    | positive | positive | Expected EPS of EUR 0.56, up from EUR 0.38: An explicit favourable EPS comparison is missed by the dictionary; its fallback does not parse EPS/up-from comparisons.                         |
|       3450 | negative  | negative   | neutral  | negative | London shares ended lower despite a bank-stock rebound: The overall price decline remains negative despite the rebound clause; TF-IDF predicts neutral.                                     |
|       3212 | negative  | negative   | neutral  | negative | Little overall change alongside sharp falls and disappointing reports: Named companies fall sharply on disappointing reports despite little overall market change; TF-IDF predicts neutral. |
|       2239 | neutral   | neutral    | neutral  | positive | Reiterated global handset-sales forecast of 915 million units: No increase, upward revision, or favourable financial effect is stated; FinBERT assigns positive sentiment.                  |
|        801 | neutral   | neutral    | neutral  | positive | Unspecified measure attributed primarily to the employment situation: The measure and its financial effect are unspecified; above all means primarily. FinBERT assigns positive sentiment.  |

Cases 1–2 show dictionary misses corrected by both learned models; cases 3–4 show TF-IDF misses matched by the dictionary and FinBERT. In cases 5–6, both simpler methods match the neutral reference while FinBERT predicts positive. These observations describe the sentence evidence and outputs, not verified neural internal causes.

The [saved six-case test review](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv) was selected **after the fixed test comparison**, with reference labels visible. Seed 42 sampled two rows from each explicitly chosen category after sorting candidates by sentence ID:

| Targeted category                                                     | Eligible rows | Sampled |
| --------------------------------------------------------------------- | ------------: | ------: |
| Actual positive; dictionary predicts neutral; FinBERT correct         |            76 |       2 |
| Actual negative; TF-IDF predicts a nonnegative class; FinBERT correct |            25 |       2 |
| Actual neutral; FinBERT predicts positive                             |            16 |       2 |

The six sentence IDs are distinct. The review records assistant-aided observations, the sampling method and pool sizes, and the source prediction-file fingerprint. Original texts, labels, predictions, rules, and model settings were preserved. This is targeted, label-visible descriptive analysis; it is not independent annotation, an accuracy estimate, or a representative sample of all errors. The full 517-sentence evaluation supplies the performance estimates. No new feature-contribution or neural internal-attribution analysis was performed for these test cases.

## Saved evidence

Selected run: **November 26, 2026**, under `outputs/runs/finbert_20261126_135008_495283/`. The notebook run-folder timestamp was 13:50:08; the configuration was exported at 19:13:21 UTC (14:13:21 America/New_York). Paths below are relative to the Application folder. Generated data/run outputs are Git-ignored; this record preserves the key method and findings independently of them.

- [Experiment configuration](../outputs/runs/finbert_20261126_135008_495283/experiment_config.json): source/revision, dataset checksum, all actual training arguments, planned settings, initialization/recovery notes, selection, environment, and metric definitions.
- [Training history](../outputs/runs/finbert_20261126_135008_495283/training_history.csv): periodic training logs, all three epoch validation results, and Trainer runtime.
- [All 517 validation predictions](../outputs/runs/finbert_20261126_135008_495283/validation_predictions.csv): source row indices, SHA-256 sentence IDs, exact original sentences/labels, predictions, and correctness.
- [Validation summary](../outputs/runs/finbert_20261126_135008_495283/validation_summary.csv), [per-class metrics](../outputs/runs/finbert_20261126_135008_495283/validation_per_class.csv), and [confusion matrix](../outputs/runs/finbert_20261126_135008_495283/validation_confusion_matrix.csv).
- [All 36 errors](../outputs/runs/finbert_20261126_135008_495283/validation_errors.csv), [six-case sample](../outputs/runs/finbert_20261126_135008_495283/validation_error_sample.csv), and [sample with qualitative review notes](../outputs/runs/finbert_20261126_135008_495283/selected_error_review.csv).
- [Three-method validation comparison](../outputs/runs/finbert_20261126_135008_495283/selected_methods_validation_comparison.csv), read from the selected experiments' saved configurations after checking their recorded split-file checksums.
- [Selected epoch-2 checkpoint state](../outputs/runs/finbert_20261126_135008_495283/checkpoint-302/trainer_state.json) and [final epoch-3 checkpoint state](../outputs/runs/finbert_20261126_135008_495283/checkpoint-453/trainer_state.json). Both checkpoint folders contain model, tokenizer, optimizer/scheduler, RNG state, and training-argument files. Retention kept the selected epoch 2 and latest epoch 3; epoch 1 is represented in logs rather than a retained checkpoint folder.
- Selected export in `selected_model/`: [weights](../outputs/runs/finbert_20261126_135008_495283/selected_model/model.safetensors), [model configuration](../outputs/runs/finbert_20261126_135008_495283/selected_model/config.json), [tokenizer](../outputs/runs/finbert_20261126_135008_495283/selected_model/tokenizer.json), [tokenizer configuration](../outputs/runs/finbert_20261126_135008_495283/selected_model/tokenizer_config.json), and [binary training arguments](../outputs/runs/finbert_20261126_135008_495283/selected_model/training_args.bin). Readable actual arguments are also in `experiment_config.json`.

The selected model's weights occupy **439,039,996 bytes** in one safetensors file. Its SHA-256 is `f455bf533e7f67cb6618e4908553a953130a60df988dbb6650ef9466484c5b8b`. The selected export was explicitly reloaded locally in the separate final-evaluation notebook and reproduced all 517 saved validation predictions with zero mismatches. The preflight/freeze records below preserve this completed reuse check; inference did not resume a Trainer or optimizer.

### Development-export verification (November 26, 2026)

Checks on the saved exports confirmed:

- The assignment-file checksum matches the experiment configuration. All 517 FinBERT validation predictions retain the assigned validation sentence IDs, exact texts, original labels, and source row indices; SHA-256 sentence IDs match the exact text.
- Counts derived from saved predictions reproduce 481 correct, 36 errors, all summary/per-class metrics, and every confusion-matrix cell.
- The error export matches the incorrect predictions; all six reviewed cases match the sampled rows, preserve labels, and appear in the error export.
- The three epoch log entries agree with the checkpoint states; epoch 2/step 302 is selected by macro-F1, and training ended at epoch 3/step 453.
- The selected export's model weights, model configuration, tokenizer, and tokenizer configuration are byte-for-byte identical to the corresponding epoch-2 files.
- The selected dictionary, TF-IDF, and FinBERT prediction exports use the same 517 validation sentence IDs, exact texts, and reference labels. Their saved metrics and the three-method comparison agree with those predictions.

That development-export audit read existing JSON/CSV/model files and computed checksums/counts. They did not execute notebook cells, load a model for inference, train anything, download checkpoints, modify data, or evaluate test predictions. Binary training-argument/optimizer files were not deserialized for this review.

### Final evaluation artifacts and documentation verification

- [Final experiment configuration](../outputs/runs/final_evaluation_20261129_161451_555957/experiment_config.json): four comparators, fixed settings, environment, 14 result-file fingerprints, and eight supporting-record fingerprints.
- [Full-precision test comparison](../outputs/runs/final_evaluation_20261129_161451_555957/test_comparison.csv) and [all 517 test rows, original metadata/labels, four predictions, and truncation flags](../outputs/runs/final_evaluation_20261129_161451_555957/test_predictions.csv).
- Selected-method [test summary](../outputs/runs/final_evaluation_20261129_161451_555957/finbert/test_summary.csv), [per-class metrics](../outputs/runs/final_evaluation_20261129_161451_555957/finbert/test_per_class.csv), and [confusion matrix](../outputs/runs/final_evaluation_20261129_161451_555957/finbert/test_confusion_matrix.csv).
- [Targeted six-case test review with notes and sampling details](../outputs/runs/final_evaluation_20261129_161451_555957/analysis/test_case_review.csv).
- Overall comparison figure: [PNG](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.png) and [PDF](../outputs/runs/final_evaluation_20261129_161451_555957/figures/test_method_comparison.pdf).
- Archived [frozen protocol](../outputs/runs/final_evaluation_20261129_161451_555957/FINAL_EVALUATION_PROTOCOL.md), [selected-method record](../outputs/runs/final_evaluation_20261129_161451_555957/frozen_methods.json), [artifact manifest](../outputs/runs/final_evaluation_20261129_161451_555957/artifact_manifest.json), [freeze record](../outputs/runs/final_evaluation_20261129_161451_555957/freeze_record.json), and [preflight report](../outputs/runs/final_evaluation_20261129_161451_555957/preflight_report.json).

The final configuration has SHA-256 `0805d19cc4601dce35ac44bb1754f684ebaf10bb441993ee9968fbdebbf5334c`. Read-only documentation checks verified all 14 recorded result-file fingerprints, all eight supporting-record fingerprints, the 13 selected-artifact fingerprints, the frozen protocol copies, original test-row alignment/texts/labels, every saved test metric/matrix, and the six reviewed rows and sampling flags. The user executed the model and notebook work; this documentation synchronization did not run a notebook, perform new inference or training, install dependencies, or download resources.

## Limitations and remaining work

- Prior supervised PhraseBank exposure is not documented for the selected pretraining release, but absence of exposure is not proven. Possible pretraining text overlap and the authors' broader PhraseBank development experiments remain disclosed. The project split does not by itself establish complete independence from external pretraining or research choices.
- Weight-license scope remains unresolved as described above. The educational-use decision is not recorded as author confirmation or unrestricted redistribution permission.
- Validation was used for epoch selection, token-length decisions, and qualitative inspection, and was also encountered during the disclosed recovery history. These scores are development results. One selected hyperparameter configuration and one fresh seed do not establish optimal settings, stability across seeds, statistical significance, or performance on future news.
- Neutral remains the largest class. On the final test set, negative/positive F1 are about 0.91, below neutral F1 of about 0.96; report per-class metrics and macro-F1 alongside accuracy. Contextual pretraining does not guarantee correct interpretation of financial direction, numerical comparisons, mixed evidence, or nonfinancial word senses.
- The six validation errors and six targeted cross-method test cases are small, label-visible samples. Their interpretations are not causal explanations of neural computation or exhaustive evidence for particular failure modes. No independent reannotation was performed.
- The explicit split policy retains near-duplicate sentences as independent units. Of 31 flagged retained pairs, seven cross training/validation, one crosses training/test (pair 36), and 23 stay within a split. No `split_group_id` or connected-pair constraints were introduced. Article/journalist IDs are unavailable. Recurring wording can make results optimistic for substantially different news; this is separate from checkpoint exposure.
- The 160-token cap was chosen using development lengths. The post-freeze test audit found 0/517 truncated sentences; that observation did not change the cap or exclude any test example.
- Runtime is a single training-call observation on the stated Mac. Memory use and repeated-run timing were not benchmarked. Final test prediction runtime was not recorded; neither the run-folder identifier nor file timestamps supply an elapsed-time benchmark. The completed local reload check verifies validation-label reproducibility in the recorded environment, not bitwise-identical logits or portability across hardware.

The selected Approach 3 experiment, common test evaluation, saved-artifact checks, figure exports, and targeted test review are complete. Preserve the selected epoch-2 weights, the original training-only TF-IDF fit, dictionary rules, and fixed assignments. Remaining work concerns the final report, presentation, and code-submission preparation. Current project Markdown records were synchronized on November 29, 2026; frozen protocol copies and earlier run configurations remain historical records.

## Explanation

I used yiyanghkust/finbert-pretrain, a financial-language model pretrained by other researchers and published on Hugging Face. I added a three-class sentiment classifier and fine-tuned—further trained—the encoder and classifier using our 2,414 training sentences. Validation macro-F1 selected epoch 2, and the selected model was then evaluated on the 517 reserved test sentences.

BERT is a language model that represents words using their surrounding context. Its name stands for Bidirectional Encoder Representations from Transformers.
