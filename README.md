# Machine Learning - Devoir (2025/2026)

## Présentation

Ce projet a été réalisé dans le cadre du module **Les bases de Machine Learning**.

Le travail est composé de deux notebooks :

- **devoir_regression.ipynb** : étude d'un problème de régression.
- **devoir_classification.ipynb** : étude d'un problème de classification.

Chaque notebook comprend une solution utilisant **TensorFlow/Keras** ainsi qu'une implémentation développée avec **NumPy** afin de mieux comprendre le fonctionnement des algorithmes de Machine Learning.

---

# Objectifs du projet

Les principaux objectifs de ce devoir sont :

- Comprendre les étapes d'un projet de Machine Learning.
- Préparer les données avant l'entraînement.
- Construire un réseau de neurones simple.
- Réaliser l'entraînement d'un modèle.
- Évaluer les performances obtenues.
- Développer certains modèles sans utiliser les bibliothèques de Machine Learning.
- Comparer les résultats obtenus avec ceux de scikit-learn.

---

# Organisation du projet

```
Projet_Machine_Learning/
│
├── devoir_regression.ipynb
├── devoir_classification.ipynb
├── README.md
```

---

# Bibliothèques utilisées

Les notebooks utilisent principalement les bibliothèques suivantes :

- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow / Keras
- Scikit-learn (uniquement pour la comparaison)

---

# Description des notebooks

## 1. Régression

Le notebook **devoir_regression.ipynb** traite un problème de régression.

Les différentes étapes réalisées sont :

- génération du dataset ;
- préparation des données ;
- création d'un réseau de neurones ;
- entraînement du modèle ;
- réalisation des prédictions ;
- évaluation des performances ;
- implémentation d'une régression linéaire sans utiliser scikit-learn ;
- comparaison des résultats.

---

## 2. Classification

Le notebook **devoir_classification.ipynb** traite un problème de classification binaire à partir du dataset Diabetes.

Les étapes principales sont :

- chargement des données ;
- préparation des variables ;
- création du modèle ;
- entraînement ;
- prédiction ;
- évaluation ;
- implémentation d'une régression logistique avec NumPy ;
- comparaison avec scikit-learn.

---

# Questions du cours

## Pourquoi préparer les données ?

La préparation des données est une étape importante avant l'entraînement. Elle consiste à organiser les variables d'entrée (**X**) et la variable cible (**y**) afin que le modèle puisse apprendre correctement.

---

## Pourquoi séparer les données ?

Le dataset est divisé en deux parties :

- **Training Set** : utilisé pour entraîner le modèle.
- **Test Set** : utilisé pour évaluer le modèle.

Cette méthode permet de vérifier si le modèle fonctionne correctement sur de nouvelles données.

---

## Pourquoi utiliser un réseau de neurones simple ?

Les deux exercices portent sur des problèmes relativement simples. Un réseau composé uniquement d'une couche de sortie est donc suffisant pour réaliser les prédictions demandées.

---

## Quelle fonction d'activation est utilisée ?

Deux fonctions d'activation sont utilisées selon le problème :

### Régression

Une fonction **Linear** est utilisée car la sortie est une valeur numérique continue.

### Classification

Une fonction **Sigmoid** est utilisée car elle retourne une probabilité comprise entre 0 et 1.

---

## Quel est le rôle de l'optimiseur Adam ?

Adam permet de mettre à jour automatiquement les poids du réseau afin de diminuer progressivement l'erreur pendant l'entraînement.

---

## Quel est le rôle de la fonction `fit()` ?

La fonction `fit()` entraîne le modèle. À chaque époque, les paramètres sont modifiés afin d'améliorer les prédictions du réseau de neurones.

---

## Pourquoi utiliser différentes fonctions de coût ?

Le choix dépend du type de problème.

### Pour la régression

La fonction **Mean Squared Error (MSE)** mesure l'écart entre les valeurs prédites et les valeurs réelles.

### Pour la classification

La fonction **Binary Crossentropy** est utilisée car elle est adaptée aux problèmes de classification binaire.

---

## Pourquoi utiliser plusieurs métriques ?

Les métriques permettent de mesurer la qualité des modèles.

### Régression

- Mean Squared Error (MSE)
- Coefficient de détermination (R²)

### Classification

- Accuracy
- Precision

Chaque métrique apporte une information différente sur les performances obtenues.

---

## Pourquoi développer un modèle sans bibliothèque ?

L'objectif est de comprendre les calculs réalisés automatiquement par TensorFlow ou scikit-learn.

Cette partie permet de mieux comprendre :

- le calcul des prédictions ;
- le calcul de l'erreur ;
- les gradients ;
- la descente de gradient ;
- la mise à jour des paramètres.

---

## Pourquoi comparer avec scikit-learn ?

Les résultats obtenus avec l'implémentation développée manuellement sont comparés avec ceux de scikit-learn afin de vérifier que les calculs sont corrects.

---

## Quand faut-il modifier les hyperparamètres ?

Lorsque les performances du modèle ne sont pas satisfaisantes, il est possible d'effectuer un **tuning** en modifiant :

- le nombre d'époques ;
- le taux d'apprentissage ;
- le nombre de neurones ;
- le nombre de couches cachées.

---

# Résultats

Les deux notebooks permettent d'obtenir des modèles capables de réaliser des prédictions avec de bonnes performances.

Les résultats sont analysés grâce aux différentes métriques calculées dans les notebooks ainsi qu'à la comparaison avec les modèles proposés par les bibliothèques de Machine Learning.

---

# Conclusion

Ce devoir m'a permis d'apprendre les principales étapes de la création d'un modèle de Machine Learning. J'ai découvert comment préparer les données, entraîner un réseau de neurones et évaluer ses performances. La réalisation des modèles sans utiliser directement les bibliothèques m'a également permis de mieux comprendre les calculs effectués pendant l'apprentissage. Enfin, la comparaison avec scikit-learn et TensorFlow a confirmé que les implémentations réalisées produisent des résultats cohérents.