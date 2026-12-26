# particle-transformer-from-scratch

> **Work in progress.**

A Transformer built from scratch, step by step, in PyTorch, for the classification of particle physics events. This is a feasibility study for a thesis project.

The goal is to understand every component by writing it by hand: no high-level Transformer libraries (e.g. Hugging Face `transformers`) or ready-made Transformer modules are used.

## Structure

| Folder | Content |
| --- | --- |
| `src/` | Source code |
| `notebooks/` | Notes and experiments in Jupyter |
| `notes/` | Theory notes in Markdown |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On a Linux machine without a GPU, install the smaller CPU-only build of PyTorch before the requirements:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
```
