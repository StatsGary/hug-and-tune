# hug-and-tune

Hugging Face fine-tuning projects: hands-on Google Colab tutorials that take a model from raw data to a documented, published checkpoint on the [Hugging Face Hub](https://huggingface.co/StatsGary).

Each notebook is a self-contained tutorial. It explains every step, evaluates the model honestly against a baseline, and generates its own model card from the run's results.

## Notebooks

| # | Notebook | Published model (Hugging Face) | What it covers | Fine-tuned from | Data | Open |
|---|---|---|---|---|---|---|
| 01 | Sentence embedding fine-tuning | [`StatsGary/all-MiniLM-L6-v2-allnli-mnrl`](https://huggingface.co/StatsGary/all-MiniLM-L6-v2-allnli-mnrl) | Contrastive fine-tuning with Multiple Negatives Ranking Loss. Evaluation as semantic search (NDCG@10, MRR@10, Accuracy@k), a leakage audit, paired bootstrap confidence intervals and an STS-B regression check | [`all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | [AllNLI](https://huggingface.co/datasets/sentence-transformers/all-nli), [STS-B](https://huggingface.co/datasets/sentence-transformers/stsb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1d6H-Sdb9AXgmh5eCBxJg2CAFew7QnFes) |
| 02 | Cross-encoder reranker | [`StatsGary/ms-marco-MiniLM-L6-v2-allnli-reranker`](https://huggingface.co/StatsGary/ms-marco-MiniLM-L6-v2-allnli-reranker) | Retrieve-then-rerank: a bi-encoder fetches the top 20 and a cross-encoder reorders them. Binary cross-entropy with hard-negative mining, a three-way comparison (retriever only vs. base vs. fine-tuned reranker), hard-negative accuracy, paired bootstrap confidence intervals and an STS-B regression check | [`ms-marco-MiniLM-L-6-v2`](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2) | [AllNLI](https://huggingface.co/datasets/sentence-transformers/all-nli) (pair-class), [STS-B](https://huggingface.co/datasets/sentence-transformers/stsb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1FIvrlsFg_utNe_YnqWOUYhzjZgW1icjK) |
| 03 | Structured JSON output (LoRA) | [`StatsGary/qwen2.5-0.5b-ticket-json-lora`](https://huggingface.co/StatsGary/qwen2.5-0.5b-ticket-json-lora) (LoRA adapter) | Teaching a small LLM to answer in a strict JSON schema with LoRA and TRL's `SFTTrainer`. Seeded synthetic data with held-out topics *and* phrasings, a leakage audit, a tested scorer (strict JSON, schema validity, exact match, per-field accuracy), an untuned baseline, paired bootstrap confidence intervals and a per-template error analysis | [`Qwen2.5-0.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) | Synthetic support tickets, generated in the notebook (no external data) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13g_7nerwbckgMbQ9jKkShs4eMgKFt0nC) |
| 04 | Tool calling (LoRA) | [`StatsGary/qwen2.5-0.5b-tool-calling-lora`](https://huggingface.co/StatsGary/qwen2.5-0.5b-tool-calling-lora) (LoRA adapter) | Teaching a small LLM to route a request to one of four tools with correctly typed JSON arguments, or to abstain when no tool fits. Tools defined as JSON Schema and used both to prompt and to validate, seeded synthetic data with held-out cities, topics and sentence templates, a leakage audit, a unit-tested scorer (routing, schema validity, exact match, false and missed calls), an untuned baseline, paired bootstrap confidence intervals, a per-template error analysis and a safe-execution gate that only dispatches validated calls to harmless stubs | [`Qwen2.5-0.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) | Synthetic tool requests generated in the notebook (no private data) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1caLnCL64hLS9e3Ty__lfQ9eErn5DGqKT) |
| 05 | Prompt-injection detector | [`StatsGary/distilbert-prompt-injection-detector`](https://huggingface.co/StatsGary/distilbert-prompt-injection-detector) | Fine-tuning an encoder to flag instructions injected for an LLM, whether sent directly or hidden inside documents and tool outputs. Seeded synthetic data with held-out attack phrasings, goals and document types, benign hard negatives that use attack vocabulary, a leakage audit, unit-tested metrics (precision, recall, F1, false-positive rate, ROC-AUC), a keyword-filter baseline, thresholds chosen on validation, paired bootstrap confidence intervals, error analysis by kind of text and a 32-example hand-written test set | [`distilbert-base-uncased`](https://huggingface.co/distilbert/distilbert-base-uncased) | Synthetic requests, documents and injections generated in the notebook (no private data) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Q9CuPsZRIHssreUA4i0vqV4TBYUzGYA_) |
| 06 | Speech recognition, UK and Ireland accents | [`StatsGary/wav2vec2-large-uk-ireland-accents`](https://huggingface.co/StatsGary/wav2vec2-large-uk-ireland-accents) | Adapting a CTC speech recogniser to Scottish, Northern English and Irish accents. Speaker-disjoint splits, a fully held-out Midlands accent, test sentences kept out of training, audio decoded and resampled by hand, word and character error rate written and unit-tested from scratch, paired bootstrap confidence intervals, a LibriSpeech forgetting check, per-accent and per-speaker error analysis, and a comparison showing a stronger base model beats fine-tuning a weaker one | [`wav2vec2-large-960h-lv60-self`](https://huggingface.co/facebook/wav2vec2-large-960h-lv60-self) | [UK and Ireland English dialects](https://huggingface.co/datasets/ylacombe/english_dialects) (CC BY-SA 4.0), [LibriSpeech](https://huggingface.co/datasets/openslr/librispeech_asr) test.clean | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1AvtFNLvcTXHVnCotniOzP5NB0MYsEXn2) |

## Running a notebook

1. Click **Open in Colab**. The notebooks are shared view-only, so choose *File → Save a copy in Drive* to get your own editable copy.
2. Choose a GPU runtime: *Runtime → Change runtime type → T4 GPU*.
3. Run the cells in order, or use *Runtime → Run all*.
4. To publish to the Hub, add a Hugging Face **write** token to Colab Secrets as `HF_TOKEN`, then set `PUSH = True` (the notebook says where: the final cell in 01 and 02, the configuration cell from 03 onwards).

## Conventions

Every notebook in this repo follows the same pattern:

- **One configuration cell** near the top holds every setting you might change.
- **Fixed random seeds**, with library versions and hardware recorded, so runs are reproducible.
- **A baseline first.** The base model is scored before training, with the same code used afterwards.
- **Separate data splits.** Training data fits the model, a dev split is used only for monitoring, and a test split gives the headline numbers, evaluated once.
- **An auto-generated model card.** The README pushed to the Hub is filled in from the run's own `metrics.json`, so every number matches the published checkpoint.
- **Public data only.** These are educational prototypes. Don't use private or patient data.

## Adding a notebook

Add a row to the table above with the next number (`07`, `08`, …), your published Hugging Face model (or *Not yet published*), a short description, the base model it was fine-tuned from, the datasets, and the Colab link. To make a badge, replace `FILE_ID` in this snippet with the notebook's Drive ID:

```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/FILE_ID)
```

Then share the notebook as *Anyone with the link can view* (in Colab: **Share → General access → Anyone with the link**, role **Viewer**), so the badge works for everyone. All notebooks listed above are shared this way.
