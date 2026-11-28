# TP3 — RAG Multi Modal Agentique

**Module :** IA Générative Multi Modale (5 IADADA – EMSI)  
**Enseignant :** Pr. Mohamed YOUSSFI

## Contenu
- `TP3_RAG_Multimodal_Agentique.ipynb` : notebook complet couvrant :
  1. Extraction des textes et images depuis un document PDF (`PyMuPDF` / `fitz`) vers `resultats_pdf/`
  2. Génération d'embeddings multimodaux (dimension 512) avec **CLIP** (`open_clip`, `ViT-B-32`, `laion2b_s34b_b79k`) et normalisation L2
  3. Indexation persistante dans **ChromaDB** (`chroma_pdf/`)
  4. Recherche sémantique multimodale (*Text-to-Text*, *Text-to-Image*, *Image-to-Text*, *Image-to-Image*)
  5. Couche agentique **ReAct** (*Reasoning → Action → Observation*) avec décomposition en sous-requêtes et synthèse texte + références visuelles.

## Installation (UV)
```bash
uv python pin 3.11
uv sync
```

## Configuration LLM (optionnel)
Copier `.env.example` vers `.env` et renseigner `OPENAI_API_KEY` (ou un endpoint compatible OpenAI comme Ollama).  
Sans clé API configurée, le notebook bascule automatiquement sur un moteur ReAct local de repli qui exécute réellement les sous-requêtes sur l'outil `RetrieverTool` (ChromaDB + CLIP) afin de permettre une exécution complète hors ligne.

## Exécution
Ouvrir `TP3_RAG_Multimodal_Agentique.ipynb` dans VS Code, sélectionner le noyau `.venv`, puis **Run All**.
