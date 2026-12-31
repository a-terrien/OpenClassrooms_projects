# Projets OpenClassrooms – Data Scientist

Ce dépôt réunit les projets que j'ai réalisés pendant le parcours Data Scientist d'OpenClassrooms. Chaque projet a son propre dépôt, avec le code, la présentation (sauf pour le projet 7) et un README qui explique comment le relancer.

| Projet | Sujet | Méthodes principales | Résultat |
|---|---|---|---|
| [2](https://github.com/a-terrien/DS_Master_project_2) | Choisir les pays où développer une offre d'éducation en ligne (données de la Banque mondiale) | Nettoyage, analyse exploratoire | Deux pistes : de petits pays européens à niveau de vie élevé, ou des pays très peuplés comme l'Inde, l'Indonésie et les États-Unis |
| [3](https://github.com/a-terrien/DS_Master_project_3) | Étudier la faisabilité d'une application de santé publique (Open Food Facts) | Nettoyage, imputation, ANOVA, ACP | Application faisable, à condition d'améliorer le nettoyage des données |
| [4](https://github.com/a-terrien/DS_Master_project_4) | Prédire la consommation d'énergie et le rejet de CO2 des bâtiments de Seattle | Régression, Random Forest | R² d'environ 0,74 ; plus faible sur des bâtiments inconnus (0,68 pour l'énergie, 0,51 pour le CO2) |
| [5](https://github.com/a-terrien/DS_Master_project_5) | Segmenter les clients d'un site e-commerce (Olist) | KMeans, DBSCAN, stabilité dans le temps | 7 groupes de clients, stables dans le temps |
| [6](https://github.com/a-terrien/DS_Master_project_6) | Classer automatiquement des produits à partir de leur texte et de leur image (Flipkart) | TF-IDF, Word2Vec, BERT, USE, SIFT, CNN | Texte sans supervision : ARI de 0,78 avec USE. Images avec supervision : 86 à 88 % de bonnes réponses |
| [7](https://github.com/a-terrien/credit-scoring-dashboard) | Évaluer le risque de défaut d'un crédit et expliquer la décision (Home Credit) | HistGradientBoosting, SHAP, MLflow, FastAPI, Dash | AUC de 0,785 et coût métier réduit de 39 %. API et tableau de bord en ligne |
| [8](https://github.com/a-terrien/DS_Master_project_8) | Traiter des images de fruits dans le cloud | PySpark, AWS EMR, MobileNetV2, ACP | Chaîne complète exécutée sur AWS, avec une version locale pour la vérifier sans compte |

## Par où commencer

- **Lire sans rien installer** : ouvrez un projet, puis ses notebooks. Les résultats y sont déjà affichés.
- **Relancer un projet** : suivez son README. Chaque projet a son propre environnement, car les versions de Python et des bibliothèques diffèrent.

## Tout télécharger

```bash
git clone --recursive https://github.com/a-terrien/OpenClassrooms_projects.git
```

Le téléchargement occupe environ 730 Mo. L'option `--recursive` est nécessaire, car les projets sont des sous-modules Git. Le bouton **Download ZIP** de cette page donnerait des dossiers vides : téléchargez alors chaque projet depuis son propre dépôt.

Certaines données trop volumineuses sont à télécharger à part. Chaque README indique lesquelles.

## Corrections de décembre 2026

J'ai relu les projets en décembre 2026. Les présentations sont restées dans leur version d'origine. Les erreurs trouvées sont décrites dans la partie « Erratum » de chaque README, avec leur effet sur les conclusions.
