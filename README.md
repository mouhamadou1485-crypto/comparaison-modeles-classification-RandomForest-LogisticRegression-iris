# Étude comparative de modèles de classification sur Iris

## Présentation

Ce mini-projet de Machine Learning compare deux algorithmes de
classification supervisée : la régression logistique et Random Forest, à
partir du jeu de données Iris de `scikit-learn`.

Le problème est formulé comme une classification binaire : - `0` :
Setosa ; - `1` : Versicolor ou Virginica.

## Objectifs

-   Explorer et visualiser le jeu de données Iris.
-   Préparer les données pour l'apprentissage.
-   Entraîner et comparer une régression logistique et Random Forest.
-   Comparer les modèles avec deux puis quatre caractéristiques.
-   Étudier l'importance des variables.
-   Évaluer les modèles avec des métriques et une validation croisée.
-   Optimiser les hyperparamètres avec `GridSearchCV`.

## Méthodologie

1.  Exploration du dataset : dimensions, répartition des espèces,
    valeurs manquantes et distributions.
2.  Première expérimentation avec les deux caractéristiques des sépales.
3.  Comparaison des métriques, matrices de confusion et frontières de
    décision.
4.  Analyse de l'importance des quatre caractéristiques.
5.  Deuxième expérimentation avec les quatre caractéristiques.
6.  Validation croisée stratifiée à cinq plis.
7.  Optimisation des hyperparamètres des deux modèles.

## Résultats

Dans les expérimentations consignées dans le notebook, les six
configurations ont obtenu une accuracy de `1.00` sur le jeu de test.

  Configuration                       Caractéristiques   Accuracy
  --------------------------------- ------------------ ----------
  Régression logistique                              2       1.00
  Random Forest                                      2       1.00
  Régression logistique                              4       1.00
  Random Forest                                      4       1.00
  Régression logistique optimisée                    4       1.00
  Random Forest optimisé                             4       1.00

La validation croisée à cinq plis a également donné une accuracy moyenne
de `1.00` pour chacun des modèles, avec un écart-type de `0.00`.

### Hyperparamètres retenus

-   Régression logistique : `C = 0.01`, `solver = liblinear`.
-   Random Forest : `n_estimators = 50`, `max_depth = None`.

### Importance des caractéristiques selon Random Forest

  Caractéristique       Importance
  ------------------- ------------
  Petal width (cm)        0.428893
  Petal length (cm)       0.423651
  Sepal length (cm)       0.135464
  Sepal width (cm)        0.011992

Les deux caractéristiques liées aux pétales représentent ensemble
environ `85.03 %` de l'importance totale calculée par ce modèle.

## Technologies

-   Python
-   Jupyter Notebook
-   NumPy
-   pandas
-   Matplotlib
-   scikit-learn

## Structure conseillée du dépôt

``` text
comparaison-modeles-classification-iris/
├── notebook/
│   └── Comparaison_Regression_Logistique_Random_Forest.ipynb
├── rapport/
│   └── Mini_Projet_Classification_Iris_Rapport.docx
├── README.md
└── requirements.txt
```

## Installation

``` bash
pip install -r requirements.txt
```

## Exécution

``` bash
jupyter notebook
```

Ouvrir ensuite le notebook et exécuter les cellules dans l'ordre.

## Limites et précautions

-   Le problème étudié est une classification binaire : Setosa contre
    les deux autres espèces regroupées.
-   Le jeu de test contient 30 observations.
-   Une accuracy parfaite sur ce jeu de test ne garantit pas les mêmes
    performances sur d'autres données.
-   L'importance des variables décrit leur contribution dans le modèle
    Random Forest ; elle ne démontre pas une causalité.

## Conclusion

Ce mini-projet met en pratique les principales étapes d'un workflow de
classification supervisée : exploration, préparation, entraînement,
évaluation, validation croisée et optimisation. Il permet également
d'observer les différences entre une frontière de décision linéaire et
celles produites par Random Forest.
