# Reproducibility

To reproduce the full pipeline:

## Baseline

1. Run baseline notebook.
2. Save embeddings.

## Fine-Tuning (Optional)

1. Run fine-tuning notebook.
2. Generate new embeddings.
3. Run evaluation notebook.

---

## Embeddings → Evaluation Separation

Embedding generation and evaluation are decoupled.

This allows:

- Recomputing metrics without reprocessing audio.
- Comparing multiple configurations efficiently.