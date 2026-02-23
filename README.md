# Prédiction des gains d’introduction en bourse (IPO) avec PyTorch

## Résumé
Dans ce projet, j’ai construit un modèle de deep learning avec PyTorch pour prédire si une introduction en bourse (IPO) sera rentable lors de son premier jour de cotation sur le marché indien.

- J’ai exploré et préparé un dataset financier réel contenant des informations sur les souscriptions d’IPO et leurs performances au listing.  
- J’ai normalisé les variables numériques afin d’améliorer la stabilité et la convergence du modèle.  
- J’ai construit un réseau de neurones pour un problème de classification binaire (IPO rentable vs non rentable).  
- J’ai entraîné le modèle avec PyTorch en utilisant Binary Cross Entropy Loss et l’optimiseur Adam.  
- J’ai appliqué des techniques de régularisation (Batch Normalization, Dropout) et un early stopping pour limiter l’overfitting.  
- J’ai évalué le modèle avec une matrice de confusion, la précision, le recall et l’accuracy sur un jeu de test indépendant.  
- J’ai interprété les résultats dans un contexte business afin de comprendre l’impact des erreurs de prédiction pour une société d’investissement.  

Ce projet m’a permis de pratiquer un workflow complet de deep learning appliqué à un cas réel de finance, depuis le prétraitement des données jusqu’à l’analyse métier des résultats.

## Prochaines étapes
- Tester différentes architectures de réseaux de neurones (plus profondes ou plus larges).  
- Ajuster les hyperparamètres comme le learning rate, le batch size ou la patience de l’early stopping.  
- Expérimenter différents seuils de classification pour mieux équilibrer précision et recall selon l’objectif business.  
- Comparer les performances avec des modèles plus simples (régression logistique, Random Forest).  
- Explorer davantage les tendances temporelles et les comportements des investisseurs dans les données IPO.  
- Améliorer la présentation du projet pour une utilisation portfolio et communication métier.

Ces améliorations permettront d’augmenter la robustesse du modèle et sa pertinence dans un contexte décisionnel.

---

## Dataset

Le dataset utilisé n'est pas fourni directement mais provient du projet guidé Dataquest :

https://app.dataquest.io/

Il contient notamment :

- Date de cotation de l’IPO  
- Taille de l’émission  
- Niveaux de souscription par différents types d’investisseurs (institutionnels, particuliers, HNI)  
- Prix d’émission  
- Pourcentage de gain au listing (variable cible)

---

## Résultats du modèle

- Validation accuracy : 67.97 %
- Test accuracy : 65.63 %
- Precision : 72.4 %
- Recall : 60.0 %

Les performances test proches des performances validation indiquent une bonne capacité de généralisation du modèle.

---

## Technologies et installation

**Technologies utilisées :** Python, PyTorch, NumPy, Pandas, scikit-learn, matplotlib, seaborn, Neural Networks, DataLoader

**Instructions pour reproduire le projet :**
1. Cloner le dépôt : `git clone https://github.com/Sami-Bo/predicting_listing_gains.git`
2. Installer les librairies nécessaires : `pip install torch pandas numpy scikit-learn matplotlib seaborn`
3. Ouvrir le notebook : `Jupyter Notebook` ou `VS Code`
4. Exécuter les cellules dans l’ordre pour reproduire l’entraînement et l’évaluation du modèle
