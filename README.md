# Cross-Country Road Damage Generalization

This repository contains a road damage detection/classification project built for cross-country generalization experiments.

## Overview

- `project.ipynb` is the main analysis notebook for model training, evaluation, and results visualization.
- `requirements.txt` lists dependencies required to reproduce the environment.
- `data/processed/manifest.csv` contains the processed dataset manifest.
- `outputs/` contains generated results, model checkpoints, and evaluation artifacts.

## Setup

1. Create a Python virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

- Open `project.ipynb` in Jupyter Notebook or JupyterLab.
- Run the notebook cells to reproduce training and evaluation results.

## Notes

- Model checkpoint files (`*.pt`) are configured for Git LFS in `.gitattributes`.
- The `outputs/` directory is ignored by `.gitignore` to avoid committing large generated artifacts.

## GitHub

Repository: https://github.com/AhmadSavaiz03/cross-country-road-damage-generalization
