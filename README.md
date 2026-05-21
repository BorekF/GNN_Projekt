# Graph Neural Networks (MPNN) - Predykcja LogP

Ten projekt bada zastosowanie różnych architektur i strategii poolingu w Graph Neural Networks (GNN) do przewidywania współczynnika LogP molekuł. Kod został zmodularyzowany, a wyniki eksperymentów opisano w czytelnym notatniku.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BorekF/GNN_Projekt/blob/main/01_Eksperymenty.ipynb)

> **Ważne:** Zmień `BorekF` w powyższym linku na swoją faktyczną nazwę użytkownika na GitHubie po utworzeniu repozytorium!
> Pamiętaj też, żeby podmienić go w pierwszej komórce notatnika `01_Eksperymenty.ipynb`.

## Struktura projektu
- `01_Eksperymenty.ipynb` - główny notatnik z przeprowadzonymi eksperymentami, wykresami i wnioskami.
- `models/` - folder zawierający architekturę GNN (MPNN, pooling).
- `data_processing.py` - skrypt odpowiedzialny za pobranie danych i zamianę formatu SMILES na grafy PyTorch Geometric.
- `trainer.py` - uniwersalna pętla ucząca dla modeli.

## Google Colab
Notatnik jest przygotowany do uruchomienia bezpośrednio w środowisku Google Colab. Pierwsza komórka z kodem automatycznie klonuje to repozytorium (by mieć dostęp do modułów `.py`) i instaluje wszystkie potrzebne pakiety z pliku `requirements.txt`.

## Instalacja lokalna
Aby uruchomić projekt na własnym komputerze:
```bash
git clone https://github.com/BorekF/GNN_Projekt.git
cd GNN_Projekt
pip install -r requirements.txt
jupyter notebook 01_Eksperymenty.ipynb
```

## Główne Wnioski
Podczas badań zauważono m.in., że do predykcji właściwości ekstensywnych (takich jak LogP), **Sum Pooling (Add)** sprawdza się znacznie lepiej niż Mean Pooling, ponieważ zachowuje informację o rozmiarze cząsteczki. Pełne porównanie (MSE, MAE) znajduje się na dole notatnika.
