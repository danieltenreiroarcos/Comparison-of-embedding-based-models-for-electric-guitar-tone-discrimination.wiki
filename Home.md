# Embedding-Based Models for Electric Guitar Tone Discrimination

This repository contains the experimental development of the Final Master’s Project focused on comparing deep learning-based audio representation models for electric guitar tone discrimination.

The goal is to evaluate how effectively pretrained embedding models capture timbral information related to:

- Pickup configuration
- Amplification
- Signal chain

The evaluation is formulated as a similarity-based retrieval task.

---

# 📑 Table of Contents

- [1. Dataset](Dataset)
- [2. Project Structure](Project-Structure)
- [3. Experiments](#experiments)
   - [3.1 MERT Experiments](MERT)
   - [3.2 PANNs Experiments](PANNs)
- [4. Evaluation Methodology](Evaluation-Methodology)
- [5. Reproducibility](Reproducibility)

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