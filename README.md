# Tardis : retards des trains

Projet Data réalisé en binôme pendant la première année du Bachelor Informatique à Epitech Nancy.

## Présentation

Analyse de données de ponctualité ferroviaire. Ce dépôt contient **ma partie** : le notebook de chargement, de nettoyage et de statistiques descriptives.

## Problématique

Les données brutes contiennent des doublons, des valeurs manquantes et des formats hétérogènes. Elles doivent être fiabilisées avant toute analyse ou prédiction.

## Objectif

Produire un jeu de données propre et typé, utilisable pour étudier le retard moyen des trains à l'arrivée.

## Fonctionnalités

- Suppression des lignes en double et des colonnes de commentaires ;
- traitement des valeurs manquantes ;
- conversion des virgules décimales, des dates et des types ;
- création des variables `month` et `year` ;
- export du jeu nettoyé (`cleaned_dataset.csv`) ;
- statistiques sur le retard à l'arrivée : moyenne, médiane, écart type, extrêmes et taux de ponctualité.

## Technologies

Python, pandas, Jupyter.

## Architecture

```text
project_dataset.csv  →  tardis_nettoyage.ipynb  →  cleaned_dataset.csv  →  statistiques
```

## Mon rôle

J'ai écrit le notebook présent ici. Le projet d'équipe comprenait aussi des modèles de régression et un tableau de bord Streamlit, dont la version finale a été déposée par mon binôme ; ils ne sont pas inclus.

À titre de contexte, la Random Forest de l'équipe obtenait un R² d'environ 0,27 et une erreur absolue moyenne d'environ 2,2 minutes : la prédiction restait faible.

## Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| Nombres écrits avec une virgule | Remplacement par un point puis conversion |
| Dates écrites avec différents séparateurs | Harmonisation puis conversion avec pandas |
| Valeurs manquantes | Suppression ou remplacement selon l'étape |

## Installation

```bash
pip install pandas jupyter
```

Le fichier de données `project_dataset.csv`, fourni pour le projet, **n'est pas inclus**. Sans lui, le notebook ne peut pas être exécuté.

## Utilisation

Placez le fichier de données à côté du notebook, puis :

```bash
jupyter notebook tardis_nettoyage.ipynb
```

## Perspectives d'amélioration

- Regrouper le nettoyage dans des fonctions réutilisables ;
- éviter de remplacer les valeurs manquantes par zéro avant d'avoir étudié leur signification ;
- ajouter des graphiques commentés ;
- tester de nouvelles variables pour améliorer la prédiction.
