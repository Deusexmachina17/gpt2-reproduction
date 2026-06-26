# GPT-2 (124M) — Reproduction from Scratch in PyTorch

A from-scratch reimplementation and training run of OpenAI's GPT-2 small (124M parameters), built in PyTorch and trained on the FineWeb-Edu dataset. The goal of this project was to reproduce the GPT-2 architecture and training pipeline end-to-end — tokenization, the transformer decoder, the training loop, and evaluation — rather than fine-tune an existing model.

<!-- Optional: add a "Open in Colab" badge. Replace the URL with your repo path after pushing. -->
<!-- [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/REPO/blob/main/NOTEBOOK_NAME.ipynb) -->

## Results

| Metric | Value |
|---|---|
| Parameters | 124M |
| Training steps | ~19,000 |
| Validation loss | ~11.0 → ~4.45 |
| HellaSwag accuracy | <!-- fill in your number --> |
| Dataset | FineWeb-Edu |
| Hardware | Google Colab (T4 GPU) |

<!-- Add your loss curve image here once you've exported it from the notebook:
![Training loss curve](assets/loss_curve.png)
-->

## What this implements

- **Model**: GPT-2 small architecture — token + positional embeddings, multi-head causal self-attention, MLP blocks with GELU, pre-norm layout, weight tying between the embedding and output projection.
- **Training**: AdamW optimizer with <!-- learning rate / schedule, e.g. cosine decay + warmup -->, gradient accumulation to reach the target effective batch size, mixed-precision training.
- **Data**: FineWeb-Edu, tokenized with the GPT-2 BPE tokenizer and streamed in shards.
- **Evaluation**: validation loss tracking and the HellaSwag benchmark for commonsense reasoning.

## Training configuration

<!-- Fill in the values you actually used so the run is reproducible: -->
- Context length: <!-- e.g. 1024 -->
- Batch size (effective): <!-- e.g. 0.5M tokens -->
- Learning rate / schedule: <!-- e.g. 6e-4, cosine decay, 715-step warmup -->
- Total tokens seen: <!-- e.g. ~10B -->
- Precision: <!-- e.g. bfloat16 / TF32 -->

## How to run

This project is contained in a single notebook.

1. Open the notebook in Google Colab (or Jupyter locally).
2. Select a GPU runtime (Colab: *Runtime → Change runtime type → T4 GPU*).
3. Run the cells top to bottom. The notebook handles data download, tokenization, training, and evaluation.

> **Note:** Trained checkpoints and the tokenized FineWeb-Edu data are not included in this repository due to size. <!-- If you upload weights to Hugging Face or a GitHub Release, link them here. -->

## Acknowledgements & references

- Andrej Karpathy's GPT / nanoGPT work, which this reproduction follows in spirit.
- Radford et al., *Language Models are Unsupervised Multitask Learners* (GPT-2).
- The FineWeb-Edu dataset (Hugging Face).

## License

<!-- Optional. MIT is a common, permissive choice for projects like this. -->
