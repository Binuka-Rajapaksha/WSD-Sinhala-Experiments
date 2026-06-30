# Sinhala WSD — Experiments

Code for the experiments in *Transformer-Based Sinhala Word Sense Disambiguation:
A Sentence-Pair Approach in a Low-Resource Setting*. This repository contains the
baseline, transformer, and large language model experiments for Sinhala Word Sense
Disambiguation (WSD), formulated as a binary sentence-pair classification task.

The dataset used by this code is available in the companion repository:
**[sinhala-wsd-dataset](https://github.com/Binuka-Rajapaksha/WSD-Sinhala-Dataset)**.

## Repository structure

| File | Description |
|------|-------------|
| `notebooks/baselines.ipynb` | Traditional and trivial baselines: Random, Majority class, Most Frequent Sense (MFS), and Simplified Lesk. |
| `notebooks/encoders.ipynb` | Fine-tuning and evaluation of the transformer encoders (SinBERT, XLM-RoBERTa), including multi-seed runs and McNemar's test. |
| `notebooks/llms.ipynb` | Zero-shot and few-shot evaluation of large language models (Gemini, GPT, Llama, SinLlama). |

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

The notebooks were developed and run in Google Colab. To run them:

1. Update the data paths at the top of each notebook to point to your dataset location.
2. For `llms.ipynb`, set your API keys as environment secrets (see below).

## API keys

The LLM notebook requires API access for the commercial models. **Do not hardcode keys.**
Set them as environment variables or Colab secrets:

- `GEMINI_API_KEY` — for Gemini
- `OPENAI_API_KEY` — for GPT models
- `HF_TOKEN` — for Hugging Face model access (Llama, SinLlama)

In Colab, add these under the "Secrets" tab. The notebook reads them via
`userdata.get(...)`; no keys are stored in the code.

## Reproducibility

- Encoder experiments use three random seeds (42, 1, 123) and report mean ± standard deviation.
- All systems are evaluated on the same held-out test set under an identical per-pair
  binary protocol.
- Hyperparameters are specified at the top of `encoders.ipynb`.
