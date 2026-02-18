# PANNs Experiments

## 1. Baseline

Notebook:
- `01_PANNs_base_egfx.ipynb`

Uses pretrained CNN14 in frozen configuration.
Global embeddings extracted via temporal pooling.

---

## 2. Fine-Tuning

Notebook:
- `02_PANNs_finetune_only.ipynb`

Partial fine-tuning of the CNN architecture.

---

## 3. Embedding Extraction (Fine-Tuned)

Notebook:
- `03_PANNs_embeddings_from_finetuned.ipynb`

Generates embeddings from the fine-tuned model.

---

## 4. Evaluation

Notebook:
- `04_PANNs_results_from_embeddings.ipynb`

Includes:

- Top-1 / Top-5 retrieval
- Confusion matrix
- t-SNE visualization
- Projected vs raw comparison