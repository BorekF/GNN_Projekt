# Graph Neural Networks (MPNN) - LogP Prediction

This project explores different GNN architectures and pooling strategies for predicting the LogP coefficient of molecules. The code is modularized, and the experiment results are documented in a readable notebook.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BorekF/GNN_Projekt/blob/main/01_Eksperymenty.ipynb)

## Project Structure
- `01_Eksperymenty.ipynb` - the main notebook with the experiments, plots, and findings.
- `models/` - folder containing the GNN architecture (MPNN, pooling).
- `data_processing.py` - script responsible for fetching the data and converting SMILES strings into PyTorch Geometric graphs.
- `trainer.py` - a general-purpose training loop for the models.

## Google Colab
The notebook is set up to run directly in Google Colab. The first code cell automatically clones this repository (to get access to the `.py` modules) and installs all required packages from `requirements.txt`.

## Local Installation
To run the project on your own machine:
```bash
git clone https://github.com/BorekF/GNN_Projekt.git
cd GNN_Projekt
pip install -r requirements.txt
jupyter notebook 01_Eksperymenty.ipynb
```

## Main Findings
Model trained on the full dataset (~266k molecules) and evaluated on a separate, held-out test set: sum-based pooling clearly outperforms mean pooling — MAE drops from 0.74 to 0.56, about a 24% improvement. This makes sense because LogP is itself computed as a sum of per-atom contributions. Adding more layers (5 instead of 3) didn't help further. Full comparison and training curves are in the notebook.
