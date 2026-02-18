# MERT Experiments

## 1. Baseline

Notebook:
- `01_mert_base_egfx.ipynb`

Uses pretrained MERT (MERT-v1-330M) in frozen configuration.
Global embeddings are extracted using temporal pooling.

---

## 2. Fine-Tuning

Notebook:
- `02_mert_finetuning.ipynb`

Partial fine-tuning is performed.
Only selected layers are updated.

---

## 3. Embedding Extraction (Fine-Tuned)

Notebook:
- `03_mert_embeddings_from_finetuned.ipynb`

Embeddings are generated and saved for later evaluation.

---

## 4. Evaluation

Notebook:
- `04_mert_results_from_embeddings.ipynb`

Includes:

- Top-1 accuracy
- Top-5 accuracy
- Confusion matrix
- t-SNE visualization
- Projected vs raw embedding comparison