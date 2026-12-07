# Classification du cancer du sein par ANN et méthode de Taguchi

Projet académique de machine learning consacré à la classification des tumeurs du jeu **Wisconsin Diagnostic Breast Cancer (WDBC)** en deux catégories : bénigne (*B*) ou maligne (*M*). Le travail compare un réseau de neurones artificiels de référence à des modèles optimisés par recherche aléatoire et par plans d'expériences Taguchi.

> **Important :** ce projet est réalisé à des fins pédagogiques. Il ne constitue pas un outil de diagnostic médical.

## Aperçu du pipeline

![Schéma du pipeline de machine learning](Pipeline%20ML.PNG)

## Objectifs

- Explorer et vérifier le jeu de données WDBC.
- Construire un classifieur ANN reproductible avec prétraitement adapté.
- Comparer une configuration de référence (*Baseline*), une recherche aléatoire d'hyperparamètres (*Tuning*) et l'approche Taguchi.
- Évaluer les modèles avec des métriques adaptées à la classification binaire et à la détection des cas malins.
- Documenter les limites des comparaisons statistiques et éviter les fuites entre entraînement, validation et test.

## Données

Le projet utilise le jeu WDBC du **UCI Machine Learning Repository** : 569 observations, 30 caractéristiques numériques calculées à partir d'images de noyaux cellulaires, un identifiant et une cible diagnostique. Le jeu contient 357 cas bénins et 212 cas malins.

Le notebook vérifie la structure, les étiquettes, les dimensions et la provenance des données. Il ne remplace pas silencieusement une source indisponible par une autre : si le téléchargement officiel échoue, l'exécution demande une source locale explicite.

## Méthodologie

1. Exploration descriptive des données et de leurs distributions.
2. Découpage stratifié en ensembles d'entraînement, de validation et de test (70 %, 15 % et 15 %).
3. Standardisation des variables et entraînement d'un ANN avec arrêt précoce (*early stopping*).
4. Comparaison des configurations :
   - **Baseline** : réseau de référence ;
   - **Tuning** : recherche aléatoire de 30 configurations, évaluées sur la validation ;
   - **Taguchi L9** : plan d'expériences orthogonal, analysé de façon descriptive ;
   - **Taguchi L27** : plan complémentaire utilisé pour une analyse additionnelle.
5. Validation croisée stratifiée répétée (5 plis × 3 répétitions) sur l'ensemble d'entraînement, puis évaluation finale sur le test indépendant.

Les métriques comprennent l'accuracy, la précision, le rappel et le F1 de la classe maligne, ainsi que l'aire sous la courbe ROC (ROC-AUC). Les analyses tiennent également compte des faux négatifs, de la variabilité entre graines et des comparaisons appariées. Les résultats publiés dans l'article de référence sont distingués des résultats produits par cette implémentation.

## Fichiers du projet

| Fichier | Description |
|---|---|
| [`Breast_Cancer_ANN_Taguchi_Project_FINAL.ipynb`](Breast_Cancer_ANN_Taguchi_Project_FINAL.ipynb) | Notebook source : démarche, code et analyses. |
| [`Breast_Cancer_ANN_Taguchi_Project_FINAL_executed.ipynb`](Breast_Cancer_ANN_Taguchi_Project_FINAL_executed.ipynb) | Version exécutée, avec sorties et visualisations enregistrées. |
| [`Pipeline ML.PNG`](Pipeline%20ML.PNG) | Illustration du pipeline du projet. |

Les rapports PDF et DOCX du projet ne sont pas inclus dans ce dépôt.

## Exécution

Ouvrir l'un des notebooks dans Jupyter ou Google Colab et exécuter les cellules dans l'ordre. Pour recalculer les expériences, modifier `RECOMPUTE` dans le notebook selon les indications qui y figurent. L'exécution complète peut prendre environ 10 à 15 minutes sur CPU.

Dépendances principales :

- Python
- TensorFlow / Keras
- NumPy et pandas
- scikit-learn
- Matplotlib et Seaborn
- SciPy

## Résultats et interprétation

Le notebook exécuté contient les métriques calculées, les matrices de confusion, les courbes ROC et les analyses de stabilité. La Baseline obtient, sur son évaluation du test à la graine 42, une accuracy de **97,67 %** et détecte **31 des 32** cas malins du test. Ce chiffre décrit cette configuration et cette graine ; il ne suffit pas à démontrer qu'un modèle est supérieur aux autres. Le notebook détaille les comparaisons répétées et leurs limites.

## Référence

Rahman et al. (2021). *PeerJ Computer Science*, 7:e344. Article de référence étudié dans le projet.

Jeu de données : *Wisconsin Diagnostic Breast Cancer* (WDBC), UCI Machine Learning Repository.
