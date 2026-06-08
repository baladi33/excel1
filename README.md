# 📊 Projet d’Analyse des Ventes & Dashboard Excel / Power BI

## 📌 Contexte du projet

Dans ce projet, nous agissons en tant qu’**analyste de données** chargé de transformer des fichiers Excel bruts en analyses fiables et en un **dashboard interactif professionnel**.

L’objectif est de suivre et analyser les principaux indicateurs de performance :

* Chiffre d’affaires (CA)
* Ventes et volumes
* Panier moyen
* Délai de livraison
* Taux de satisfaction client
* Performance des produits et régions

Le projet couvre toute la chaîne analytique :

✔ Nettoyage des données
✔ Préparation et structuration
✔ Consolidation avec Power Query
✔ Analyse via TCD
✔ Visualisation et dashboard interactif

---

# 🎯 Objectifs du projet

* Vérifier et préparer les fichiers Excel
* Combiner les données avec Power Query
* Créer des Tableaux Croisés Dynamiques (TCD)
* Développer des graphiques interactifs
* Mettre en place des segments et filtres dynamiques
* Gérer les erreurs et automatiser l’actualisation des données
* Construire un dashboard professionnel et lisible

---

# 📂 Étape 1 : Préparation des fichiers Excel

## Actions principales :

* Rassembler les fichiers Excel (par année)
* Vérifier la cohérence des colonnes :

  * Date de vente
  * Produit
  * Région
  * Chiffre d’affaires
  * Quantité vendue
  * Panier moyen
  * Source de trafic
  * Délai de livraison
  * Retour produit
  * Satisfaction client

## Nettoyage initial :

* Harmonisation des noms de colonnes
* Correction des formats (dates, nombres, texte)
* Suppression des incohérences

---

# 🔄 Étape 2 : Combinaison avec Power Query

## Processus :

* Importation des fichiers Excel dans Power Query
* Uniformisation des types de données
* Fusion de tous les fichiers en une table unique
* Nettoyage des données :

  * Suppression des doublons
  * Remplacement des valeurs nulles
  * Correction des erreurs

## Résultat :

📌 Une table consolidée nommée **"Données"**

---

# 📊 Étape 3 : Création des Tableaux Croisés Dynamiques (TCD)

## KPI analysés :

* Évolution du chiffre d’affaires
* Ventes par produit
* Ventes par région
* Nombre de ventes par produit
* Délai de livraison moyen
* Taux de livraison à temps
* Taux de retour produit
* Taux de satisfaction client
* Source de trafic
* Panier moyen

## Bonnes pratiques :

* Vérifier les totaux
* Uniformiser les formats monétaires
* Appliquer une mise en forme claire

---

# 📈 Étape 4 : Visualisations et graphiques

## Graphiques à créer :

* 📉 Évolution des ventes dans le temps
* 🌍 Ventes par région
* 📦 CA par produit
* 🛒 Nombre de ventes par produit
* 🚚 Délai moyen de livraison
* 🔁 Taux de retour produit
* 😊 Satisfaction client
* 📊 Source de trafic

## KPI principaux :

* Chiffre d’affaires total
* Panier moyen
* Meilleur produit
* Unités vendues

## Design recommandé :

* Suppression des éléments inutiles (grilles, axes secondaires)
* Ajout d’étiquettes claires
* Harmonisation des couleurs
* Mise en valeur des KPI principaux
* Utilisation d’icônes et formes modernes

---

# 🧩 Étape 5 : Structure du Dashboard

## Organisation :

* KPI en haut du dashboard
* Graphiques centraux
* Filtres sur le côté

## Design :

* Utilisation de conteneurs
* Arrière-plan propre et professionnel
* Couleurs cohérentes et modernes
* Hiérarchisation visuelle des informations

---

# 🏆 Étape 6 : Indicateurs clés (KPI)

## 💰 Chiffre d’affaires

* Affichage simplifié
* Format monétaire (0 décimale)
* Suppression des axes inutiles

## 🛒 Panier moyen

* Graphique cohérent avec CA
* Mise en forme uniforme
* Ajout de cadres esthétiques

## ⭐ Meilleur produit

* Identification du produit le plus performant
* Mise en évidence avec texte en gras
* Couleur distinctive (or recommandé)

---

# 🎛️ Étape 7 : Filtres et segments

## Segments ajoutés :

* Année
* Produit
* Région
* Source de trafic

## Fonctionnalités :

* Connexion à tous les TCD
* Multi-sélection (Ctrl)
* Masquage des valeurs vides
* Filtres dynamiques interactifs

---

# ⚠️ Étape 8 : Gestion des erreurs

* Correction des erreurs de TCD
* Utilisation de `SIERREUR()` pour éviter les valeurs nulles
* Vérification des totaux et MAX()
* Tests avec différents filtres

---

# 🔄 Étape 9 : Actualisation des données

## Processus :

* Ajout de nouveaux fichiers dans le dossier source
* Actualisation des requêtes Power Query
* Mise à jour automatique des TCD et graphiques

## Vérifications :

* Cohérence des KPI
* Fonctionnement des segments
* Mise à jour des graphiques

---

# 🛠️ Technologies utilisées

* Microsoft Excel
* Power Query
* Tableaux Croisés Dynamiques (TCD)
* Power BI (optionnel)
* Visualisation de données

---

# 🚀 Résultat final

Un **dashboard interactif professionnel** permettant :

* Le suivi des ventes en temps réel
* L’analyse des performances produits et régions
* Le suivi de la satisfaction client
* L’aide à la prise de décision stratégique

---

# 👨‍💻 Auteur

**Zoubair Baladi**
Data Analyst | Business Intelligence | Excel | Power BI | Python
