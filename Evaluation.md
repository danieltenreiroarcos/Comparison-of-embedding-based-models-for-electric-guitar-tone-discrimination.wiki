# Evaluation Methodology

## Task Formulation

The task is framed as similarity-based retrieval.

Given a query embedding:

1. Compute cosine similarity against validation embeddings.
2. Rank samples.
3. Evaluate retrieval accuracy.

---

## Metrics

- **Top-1 Accuracy**  
  Correct if the most similar sample belongs to the same class.

- **Top-5 Accuracy**  
  Correct if at least one of the five most similar samples belongs to the same class.

---

## Latent Space Analysis

- t-SNE visualization
- Confusion matrices
- Cluster separability inspection

All evaluations are performed exclusively on the validation split.