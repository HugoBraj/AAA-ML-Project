# Prédiction de maladie cardiovasculaire

Projet du cours *Apprentissage Automatique* (IMT Atlantique, 3A) : classification de la présence d'une maladie cardiovasculaire à partir du dataset [Cardiovascular Disease](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset) de Kaggle.

- `notebooks/cardio_project.ipynb` : le notebook du projet
- `notebooks/what_did_not_work.ipynb` : les essais abandonnés, avec la raison de l'abandon
- `data/cardio_train.csv` : le CSV original de Kaggle, non modifié

## Lancer le notebook sur Colab

Ouvrir directement : [cardio_project.ipynb sur Colab](https://colab.research.google.com/github/HugoBraj/AAA-ML-Project/blob/main/notebooks/cardio_project.ipynb), puis *Exécution > Tout exécuter*. Les données sont chargées depuis ce repo, il n'y a rien à installer.

## Lancer le notebook en local

```bash
git clone https://github.com/HugoBraj/AAA-ML-Project.git
cd AAA-ML-Project
python3 -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

Ensuite, au choix :

```bash
# ouvrir le notebook dans VS Code et choisir le noyau .venv
code notebooks/cardio_project.ipynb

# ou dans le navigateur
pip install jupyterlab
jupyter lab notebooks/cardio_project.ipynb

# ou l'exécuter entièrement sans l'ouvrir
jupyter nbconvert --to notebook --execute --inplace notebooks/cardio_project.ipynb
```

## Utilisation IA

Nous avons utilisé l'assistant [Claude Code](https://claude.com/claude-code) :

- Explication de notions et de l'API scikit-learn (pipelines, validation croisée imbriquée…).

- Reformulation et correction orthographique des analyses.