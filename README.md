# Projet-Stats-Pollution-Air
Étude statistique et modélisation prédictive des émissions mondiales de CO2 (1990-2050).
Ce dépôt contient les livrables d'un projet de recherche et de modélisation statistique mené dans le cadre du cours **TP Statistiques**  
## Objectifs de l'Étude
L'objectif principal est d'analyser l'historique des émissions mondiales de CO2 (données de la Banque Mondiale de 1990 à 2020) afin de construire des modèles mathématiques capables de projeter les tendances de pollution atmosphérique jusqu'en 2050.

## Méthodologie Mathématique & Résultats
* **Modélisation comparative** : Ajustement des données initiales via la **Loi logistique de Verhulst** et la **Loi de Gumbel** (valeurs extrêmes).
* **Sélection du modèle** : Le modèle de Verhulst a été retenu pour les projections car son résidu ($R = 0.000588$) est inférieur à celui de la loi de Gumbel ($R^2 = 0.000619$).
* **Prévisions (2024-2050)** : Les projections estiment que les émissions mondiales moyennes de CO2 pourraient atteindre $2\,000\,000\text{ kt}$ d'ici 2050.
* **Quantification de l'incertitude** : Calcul d'intervalles de confiance à 95% à l'aide de la distribution de Student pour évaluer la fiabilité des prévisions futures.

##  Outils & Technologies
* **Statistiques** : Régression logistique, lois de distribution, estimation de paramètres, intervalles de confiance.
* **Rédaction Scientifique** : Écriture et mise en page sous **LaTeX** (Rapport d'article et support visuel Beamer).

## Contenu du Dépôt
* `Rapport_Pollution.tex` : Code source LaTeX de l'article complet.
* `Rapport_Pollution.pdf` : Rapport d'étude compilé prêt à la lecture.
* `Presentation_Beamer.pdf` : Support visuel utilisé lors de la soutenance orale.
