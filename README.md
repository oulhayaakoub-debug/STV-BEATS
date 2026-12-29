# STV-BEATS — Automatic Text Summarization

![Python](https://img.shields.io/badge/Python-3.10--3.12-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red?logo=pytorch)
![Streamlit](https://img.shields.io/badge/Streamlit-Application-red?logo=streamlit)
![NLP](https://img.shields.io/badge/NLP-Text%20Summarization-green)
![Status](https://img.shields.io/badge/Status-Academic%20Project-blue)

## Présentation

STV-BEATS est un projet académique de résumé automatique de textes réalisé dans le cadre du module NLP du Master Sciences des Données et Intelligence Artificielle (SDIA).

Le projet propose une réimplémentation pédagogique de l'article scientifique :

> M. Tomer, M. Kumar. STV-BEATS: Skip Thought Vector and Bi-Encoder based Automatic Text Summarizer. Knowledge-Based Systems 240 (2022), 108108.

Il comprend également une contribution développée par notre équipe, appelée **SkipFlow**, ainsi qu'une interface interactive Streamlit.

## Auteurs

- YAAKOUB OULHA
- Mohamed KOUSSAIR
- Mohamed ZAHAR

**Formation :** Master SDIA

## Objectifs

- Comprendre le processus complet du traitement automatique du langage naturel.
- Réimplémenter une méthode scientifique de résumé automatique.
- Comparer les représentations vectorielles classiques et neuronales.
- Générer des résumés extractifs et abstractifs.
- Évaluer les résultats avec les métriques ROUGE.
- Expérimenter une méthode de sélection de phrases appelée SkipFlow.
- Visualiser les étapes du pipeline avec Streamlit.

## Architecture du projet

```mermaid
flowchart TD
    A[Articles CNN / Daily Mail] --> B[Nettoyage et prétraitement]
    B --> C[Représentations vectorielles]
    C --> D[Skip-Thought Vectors]
    D --> E[Autoencodeur LSTM]
    E --> F[Résumé extractif]
    F --> G[SkipFlow]
    G --> H[Bi-encodeur GRU avec attention]
    H --> I[Résumé abstractif]
    F --> J[Évaluation ROUGE]
    I --> J
    J --> K[Visualisation Streamlit]
```

Ce schéma présente une vue simplifiée du pipeline.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Programmation | Python |
| Traitement du langage | NLTK, spaCy |
| Machine Learning | scikit-learn |
| Deep Learning | PyTorch, LSTM, GRU |
| Représentation vectorielle | TF-IDF, Word2Vec, CBOW, Skip-Thought |
| Interface | Streamlit |
| Entraînement | Google Colab, Kaggle |
| Évaluation | ROUGE-1, ROUGE-2, ROUGE-Lsum |

## Pipeline NLP

1. Collecte et chargement des données.
2. Nettoyage et normalisation.
3. Segmentation et tokenisation.
4. Stemming et lemmatisation.
5. Représentations One-Hot, BoW et TF-IDF.
6. Word2Vec : CBOW et Skip-gram.
7. Génération des Skip-Thought Vectors.
8. Encodage avec un autoencodeur LSTM.
9. Génération du résumé extractif.
10. Sélection des phrases avec SkipFlow.
11. Génération du résumé abstractif.
12. Évaluation avec ROUGE.

## Contribution de notre équipe : SkipFlow

SkipFlow vise à améliorer la sélection des phrases en exploitant les informations d'enchaînement du discours provenant des décodeurs Skip-Thought.

Il introduit notamment :

- Un seuil de nouveauté auto-calibré.
- Une matrice de transition entre les phrases.
- Une sélection combinant pertinence, nouveauté et cohérence.
- Une analyse de provenance et de fidélité des mots générés.

Cette contribution a été expérimentée dans le cadre du projet académique. Une revue scientifique exhaustive reste nécessaire pour établir sa nouveauté dans la littérature.

## Versions expérimentales

| Version | Données d'entraînement | Environnement |
|---|---:|---|
| V1 | 20 000 articles | Google Colab T4 |
| V2 | 100 000 articles | Kaggle, 2 GPU T4 |
| V3 finale | 249 337 articles | Kaggle, 2 GPU T4 |

Les poids de ces modèles ne sont pas inclus dans ce dépôt public léger.

## Résultats expérimentaux

Résultats rapportés par notre équipe pour la version V3, sur 2 000 articles de test CNN/DailyMail.

Les scores ROUGE sont exprimés en pourcentage F1.

| Méthode | ROUGE-1 | ROUGE-2 | ROUGE-Lsum |
|---|---:|---:|---:|
| Lead-3 | 40,43 | 17,66 | 36,50 |
| STV-BEATS + SkipFlow extractif | 40,26 | 17,48 | 36,35 |
| STV-BEATS extractif | 36,28 | 14,40 | 32,59 |
| SkipFlow sans bonus de position | 36,00 | 14,24 | 32,36 |
| TF-IDF centroïde | 34,62 | 13,78 | 30,88 |
| STV-BEATS + SkipFlow abstractif | 37,44 | 13,44 | 30,83 |
| STV-BEATS abstractif | 37,19 | 13,13 | 30,53 |
| Résultats publiés dans l'article | 45,53 | 23,52 | 39,10 |

### Interprétation

SkipFlow améliore les scores de notre réimplémentation extractive et abstractive.

Cependant, la baseline Lead-3 reste légèrement supérieure à notre modèle extractif final.

Les résultats publiés dans l'article sont indiqués à titre de référence. Ils ne constituent pas une reproduction exacte de nos expériences.

## Structure du dépôt

```text
STV-BEATS/
├── stvbeats/
│   ├── config.py
│   ├── data.py
│   ├── preprocessing.py
│   ├── representations.py
│   ├── skip_thought.py
│   ├── autoencoder.py
│   ├── extractive.py
│   ├── skipflow.py
│   ├── abstractive.py
│   ├── evaluation.py
│   ├── pipeline.py
│   └── report.py
├── tests/
├── app.py
├── run_pipeline.py
├── STV_BEATS_colab.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Prérequis recommandés : Python 3.10 à 3.12.

### Créer un environnement virtuel sous Windows

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Installer les dépendances

```powershell
python -m pip install -r requirements.txt
```

### Lancer l'interface Streamlit

Après avoir préparé les modèles et les ressources nécessaires :

```powershell
python -m streamlit run app.py
```

Adresse locale :

http://localhost:8501

Le dépôt ne fournit pas les poids entraînés. Certaines fonctionnalités ou le lancement complet de l'application peuvent nécessiter des ressources supplémentaires.

## Tests

```powershell
python -m pytest tests
```

Version légère testée avec succès sous Windows 11, Python 3.11.9 et Pytest 9.2.0 : 11 tests réussis sur 11 (100 %), en 21,50 secondes. Vérification des dépendances : aucun conflit détecté par pip check. Les tests ne couvrent pas l'exécution complète des modèles entraînés.

## Données et modèles

Pour limiter la taille du dépôt et respecter les droits de redistribution, les éléments suivants ne sont pas inclus :

- Dataset CNN/DailyMail.
- Poids PyTorch entraînés.
- Vecteurs CBOW binaires.
- Checkpoints des versions V1, V2 et V3.
- Fichiers de résultats volumineux.

Les ressources devront être récupérées depuis des sources autorisées ou générées par entraînement.

Le notebook `STV_BEATS_colab.ipynb` correspond au travail d'entraînement de la version V1.

## Perspectives

- Améliorer la qualité des résumés générés.
- Réduire la redondance entre les phrases.
- Approfondir l'analyse de fidélité.
- Améliorer la reproductibilité.
- Enrichir la documentation et les démonstrations.

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-YAAKOUB%20OULHA-blue?logo=linkedin)](https://www.linkedin.com/in/yaakoub-oulha-533920376)

## Référence scientifique

Tomer, M. & Kumar, M. (2022).
STV-BEATS: Skip Thought Vector and Bi-Encoder based Automatic Text Summarizer.
Knowledge-Based Systems, 240, 108108.

---

Projet académique — Master SDIA — Traitement automatique du langage naturel.

