# Scaling-Laws-For-Transformers
```markdown
# SVG-Transformer: Scaling Laws & μP for Vector Graphics

This repository explores scaling laws for decoder-only Transformer language models trained on SVG (Scalable Vector Graphics) code. The project implements **Maximal Update Parameterization (μP)** to enable zero-shot hyperparameter transfer across model scales ranging from 1.3M to 88M parameters.

## 🚀 Overview
The goal of this project is to investigate the relationship between model size ($N$) and validation loss ($L$) in a structured, non-linguistic domain. Unlike natural language, SVG has strict syntactic rules and a hierarchical structure that allows for both quantitative (XML validation) and qualitative (rendering) evaluation.

### Key Features
- **Dataset:** ~100M tokens of cleaned SVG icons, emojis, and fonts.
- **Architecture:** Decoder-only Transformer (nanoGPT-based).
- **Optimization:** μP integration for stable scaling.
- **Scaling Law:** Analysis of the power-law fit $L(N) = aN^{-\alpha} + c$.

---

## 📁 Repository Structure
```text
├── model.py            # μP-enabled Transformer architecture (MuReadout)
├── train.py            # Training script with μP hyperparameter transfer
├── tokenizer.json      # BPE Tokenizer (Vocab size: 4096)
├── out-svg/            # Directory containing generated SVG samples
├── README.md           # This file
