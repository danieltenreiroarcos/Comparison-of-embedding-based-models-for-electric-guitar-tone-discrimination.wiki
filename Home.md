# Embedding-Based Models for Electric Guitar Tone Discrimination

This repository contains the experimental development of the Final Master’s Project focused on comparing deep learning-based audio representation models for electric guitar tone discrimination.

The goal is to evaluate how effectively pretrained embedding models capture timbral information related to:

- Pickup configuration
- Amplification
- Signal chain

The evaluation is formulated as a similarity-based retrieval task.

---

# 📑 Table of Contents

- [Dataset](Dataset)
- [Project Structure](Project-Structure)
- [MERT Experiments](MERT)
- [PANNs Experiments](PANNs)
- [Evaluation Methodology](Evaluation Methodology)
- [Reproducibility](Reproducibility)

---

## Models Evaluated

- **MERT** (MERT-v1-330M)
- **PANNs (CNN14)**

Both models are evaluated under:

- Frozen baseline configuration
- Partial fine-tuning
- Projected vs high-dimensional embeddings
- Strict train/validation separation

---

## Experimental Pipeline

1. Embedding extraction
2. Vector normalization
3. Cosine similarity computation
4. Top-K retrieval evaluation
5. Confusion matrix analysis
6. t-SNE latent space visualization

All metrics are computed exclusively on the validation set.