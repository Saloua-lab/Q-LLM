# Prédiction de notes : kNN, LLM et fusion

## Installation

Python 3.9 ou plus récent.

```bash
pip install jupyter numpy pandas pyarrow scikit-learn scipy datasets sentence-transformers pennylane xgboost torch transformers accelerate bitsandbytes sentencepiece tqdm
```

## Données

À décompresser ainsi (`DEPOT/` est la racine de ce dépôt) :

```text
yelp_dataset/yelp_academic_dataset_review.json     ← à côté de DEPOT/
DEPOT/
├── notebooks/
├── data_movielens/ml-latest-small/                ← ratings.csv, movies.csv
├── data_hetrec2011/                               ← user_ratedmovies.dat, movies.dat, movie_genres.dat
└── data_bookcrossing/Books Data with Category Language and Summary/Preprocessed_data.csv
```

## Exécution

Lancer chaque notebook en entier (**Run All**), dans cet ordre :

| Notebook | Rôle |
|---|---|
| `00_donnees_et_decoupage` | Nettoie et découpe les données |
| `01_recherche_et_knn` | Cherche les voisins |
| `02b_selection_qubo_qaoa` | Sélectionne des voisins variés |
| `03_llm_logits` | Interroge Mistral (**GPU d'au moins 16 Go**) |
| `04_fusion` | Compare les modèles de fusion |

Les résultats sont dans `outputs/`.

## À savoir

- Garder les mêmes `DATASETS` et `SEED` dans tous les notebooks.
- Si le 03 tourne sur une autre machine, y copier `cache/`, puis rapporter `cache/logits/`.
- Après un changement de nettoyage ou de découpage : supprimer `cache/` et tout relancer.