# SVG-Transformer: Scaling Laws & μP for Vector Graphics

This repository investigates the scaling behaviors of decoder-only Transformer models trained on SVG (Scalable Vector Graphics) code. By implementing **Maximal Update Parameterization (μP)**, we demonstrate stable zero-shot hyperparameter transfer across model scales from 1.3M to 88M parameters.

## 🚀 Getting Started

### 1. Installation
Clone the repository and install the necessary dependencies:
```bash
git clone https://github.com/liyan-cheung/svg-transformer.git
cd svg-transformer
pip install torch mup wandb datasets tokenizers cairosvg lxml
```

### 2. Preprocessing
Run the preprocessing script to clean and normalize the SVG XML, train the BPE tokenizer (default vocabulary size: 4096), and filter sequences to a maximum context length of 1024 tokens:
```bash
python prepare.py
```

### 3. Training
Train models using μP to ensure stability at larger widths. Hyperparameters are inherited from the Tiny base model:
```bash
python train.py
```

### 4. Generation
Load the model checkpoint and `tokenizer.json`, then run the generation script to produce samples in the `out-svg/` directory. Use the validation script to check XML syntax and rendering capability:
```bash
python generate.py
python validate.py
```
