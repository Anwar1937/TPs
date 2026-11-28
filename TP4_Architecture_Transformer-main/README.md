# TP4 — Architecture Transformer

**Module :** IA Générative Multi Modale (5 IADADA – EMSI)  
**Enseignant :** Pr. Mohamed YOUSSFI

## Contenu
- `TP4_Architecture_Transformer.ipynb` : notebook PyTorch et Hugging Face `transformers` couvrant les 6 parties :
  1. Préparation de la série temporelle sinusoïdale (`200` points, fenêtres glissantes de taille `10`, split train `[:150]` / test `[150:]`)
  2. Modèle `SimpleRNN` (`nn.RNN(1, 16)` + `nn.Linear(16, 1)`)
  3. Modèle `SimpleLSTM` (`nn.LSTM(1, 16)` + `nn.Linear(16, 1)`)
  4. Modèle `MiniTransformer` (`d_model=16`, `Embedding(10, 16)`, `TransformerEncoderLayer(nhead=2, dim_feedforward=32)`, `Linear(16, 1)`) + comparaison globale
  5. Modèle Transformer décodeur (attention causale) avec **`gpt2`**
  6. Modèle Transformer encodeur (attention bidirectionnelle) avec **`bert-base-multilingual-cased`** (Masked LM, `top_k=5`)
- `TP4_Architecture_Transformer.pdf` : export PDF du notebook exécuté pour soumission Classroom.

## Installation (UV)
```bash
uv python pin 3.11
uv sync
```

## Exécution
Ouvrir `TP4_Architecture_Transformer.ipynb` dans VS Code, sélectionner le noyau `.venv`, puis **Run All**.
