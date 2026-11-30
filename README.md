# Combien vaut un appartement à Troyes ?

Petit projet de data : prédire le prix d'un appartement à Troyes à partir de **500 ventes réelles** (2024-2025).

Démo en ligne : le lien est dans la description du dépôt, en haut à droite.

## Les données

La base publique **DVF** (Demandes de valeurs foncières), publiée par l'État sur data.gouv.fr : chaque vente immobilière passée chez un notaire, avec son prix, sa surface et sa position.

- Ventes 2024 et 2025 du département de l'Aube, filtrées sur Troyes.
- Je garde les ventes d'**un seul appartement** (sans maison ni commerce dans la même vente).
- Je retire les valeurs aberrantes (surface hors 10-200 m², prix au m² hors 500-5 000 €).
- Il reste 1 556 ventes, dans lesquelles je tire **500 ventes au hasard**.
- Troyes n'a qu'un code postal, donc je calcule la distance à l'hôtel de ville : **centre-ville = moins de 800 m**.

## Les modèles

400 ventes pour entraîner, 100 pour tester (jamais vues par le modèle).

| Modèle | Erreur moyenne | Erreur médiane |
|---|---:|---:|
| Régression linéaire (surface) | 24 065 € | 21,0 % |
| **Régression linéaire (surface + centre-ville)** | **22 686 €** | **19,6 %** |
| Forêt aléatoire (surface, pièces, distance) | 23 209 € | 19,8 % |

Le modèle le plus simple fait aussi bien que la forêt aléatoire, et on peut lire sa formule :

- prix ≈ 10 745 € + **1 608 € × surface** dans le centre-ville
- prix ≈ 10 745 € + **1 279 € × surface** ailleurs à Troyes

Exemple : un 50 m² vaut environ 91 000 € dans le centre et 75 000 € ailleurs.

## Limites

Le modèle se trompe d'environ 20 % en médiane. Il ne connaît ni l'état de l'appartement, ni l'étage, ni le DPE, ni la rue exacte. Prochaine étape : ajouter le quartier et plus de ventes.

## Fichiers

- `prix_apparts_troyes.ipynb` : le notebook complet (chargement, nettoyage, modèles, graphiques). Il s'ouvre dans Google Colab et télécharge lui-même les données.
- `index.html` : la page de démo (GitHub Pages).
- `requirements.txt` : les bibliothèques Python utilisées.

Données : DVF géolocalisées, DGFiP / Etalab, Licence Ouverte.

Donald MOBARA MOUIGOUM, étudiant ingénieur à l'EPF Troyes.
