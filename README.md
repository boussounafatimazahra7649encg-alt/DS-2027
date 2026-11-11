# Projet 04 — Échanges commerciaux Maroc–France

- `Projet_04.ipynb` : notebook principal contenant l'extraction des données depuis l'API UN Comtrade, le nettoyage, l'analyse exploratoire, les visualisations et la modélisation prédictive.
- `requirements.txt` : bibliothèques Python nécessaires à l'exécution du projet (pandas, numpy, requests, matplotlib, seaborn, scikit-learn, jupyter).
- `Rapport_Projet_04.pdf` : rapport final présentant la méthodologie, l'analyse des échanges commerciaux, les résultats des modèles et les conclusions. 
- `figures/` : graphiques produits durant l'analyse exploratoire et la modélisation.

**Source des données :** UN Comtrade API — https://comtradeapi.un.org/

**Paramètres d'extraction :**
- Pays déclarant : Maroc (504).
- Pays partenaire : France (251).
- Produits : TOTAL.
- Flux : Exportations (X) et Importations (M).
- Période : 2010–2024.
- Fréquence : annuelle.

**Méthodologie :** analyse exploratoire des échanges commerciaux, étude de la balance commerciale et prévision de la valeur des échanges à t+1.

**Modèles étudiés :** Naïf (Persistence), Ridge Regression et Random Forest Regressor.

**Évaluation :** comparaison sur un jeu de validation et évaluation finale sur un jeu de test indépendant à l'aide des métriques MAE, RMSE et WAPE.

**Résultat principal :** Ridge obtient les meilleures performances sur le jeu de validation (MAE : 0,846 milliard USD ; WAPE : 12,418 %). Sur le test final, son WAPE atteint 31,42 %, ce qui souligne les limites de généralisation du modèle.

**Limites :** nombre réduit d'observations annuelles, données agrégées au niveau TOTAL et sensibilité des échanges aux évolutions économiques.
