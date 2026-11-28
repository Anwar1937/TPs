# TP2 — Modèles génératifs avec PyTorch (MNIST)

Contenu : `TP2_Modeles_Generatifs.ipynb` (classifieur, auto-encodeur, VAE).

## Installation (UV)
```bash
uv sync                      # crée .venv et installe les dépendances de pyproject.toml
```
Ou, depuis un dossier vide :
```bash
uv init --python=3.11
uv venv
source .venv/bin/activate    # Windows : .venv\Scripts\activate
uv add ipykernel torch torchvision torcheval matplotlib scikit-learn
```

## Exécution
Ouvrir le notebook dans VS Code, choisir le noyau `.venv`, puis « Run All ».
MNIST est téléchargé automatiquement dans `./data` au premier lancement.
