# Embedding, Clustering and Vectorization Workshop

**Student Name:** Alamir Ibrahim

**Student Id:** 9104960

**Course:** PROG8245-26F-Sec1-Machine Learning Programming



## Summary

This workshop compares two families of word embeddings on one knowledge corpus:

- **Word2Vec** (predictive model): CBOW and Skip-gram, trained with gensim.
- **GloVe** (count-based model): implemented from scratch with NumPy (co-occurrence matrix, weighted least-squares objective, AdaGrad training).

**Use case:** related-term discovery (query expansion) for a search tool over a scholarly knowledge base.

The notebook `EmbeddingClusteringVectorizationWorkshop.ipynb` contains:
1. Document collection, tokenizer and normalization pipeline
2. Word2Vec models (CBOW and Skip-gram)
3. GloVe model (from scratch) with its training-loss plot
4. Comparison of the embeddings: nearest-neighbor tables, neighbor overlap, similarity correlation, PCA plots, K-Means clusters and a dendrogram
5. A table comparing Word2Vec against GloVe for the use case
6. Markdown talking points for every major step and a conclusions section

## Dataset

- **Name:** Brown Corpus, category `learned` (80 scholarly and scientific documents, roughly 180,000 words).
- **Source:** loaded through NLTK (`nltk.download("brown")`); NLTK data index: https://www.nltk.org/nltk_data/
- **Original work:** W. N. Francis and H. Kučera, Brown University, 1961 (revised 1979).
- **License / terms:** the corpus is distributed with NLTK for research and educational use. See the `README` file inside the downloaded `nltk_data/corpora/brown/` folder for the exact terms. The data is not stored in this repository.
- **Own corpus option:** put `.txt` files in a `corpus/` folder and set `USE_OWN_CORPUS = True` in the notebook.

## Setup

```powershell
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name workshop-venv
jupyter notebook EmbeddingClusteringVectorizationWorkshop.ipynb      # or open in VS Code and select the .venv kernel
```

NLTK data (`punkt_tab`, `stopwords`, `brown`) is downloaded by the first code cell. Internet access is needed once.

**Optional:** download `glove.6B.zip` from https://nlp.stanford.edu/projects/glove/ and place `glove.6B.50d.txt` next to the notebook to add pretrained GloVe to the comparison. The notebook skips this step if the file is missing.

Training on the Brown subset takes a few minutes on a laptop CPU (GloVe is the slowest part, about 50 epochs).

## Repository layout

| Path | Purpose |
|---|---|
| `EmbeddingClusteringVectorizationWorkshop.ipynb` | Workshop notebook (code, markdown, talking points, comparison table) |
| `README.md` | This file |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Excludes the virtual environment, NLTK data, GloVe files and saved models |

## Reproducibility

Seeds are fixed (`SEED = 42`), Word2Vec uses `workers=1`, and both models share the same normalized sentences and vocabulary (`min_count=5`). Exact neighbor lists can still differ slightly across library versions.
