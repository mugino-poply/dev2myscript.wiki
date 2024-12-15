# Fonctionnalités du Programme

Ce programme de gestion de produits inclut les fonctionnalités suivantes, définies selon les critères SMART (Spécifiques, Mesurables, Atteignables, Réalistes, et Temporellement définies).

## Consolidation des Données de Produits

- **Spécifique** : Fusionner plusieurs fichiers CSV contenant des données de produits en un seul fichier consolidé.
- **Mesurable** : Le nombre de fichiers fusionnés et le nombre total de lignes dans le fichier de sortie.
- **Atteignable** : Implémentation via une fonction qui lit, traite et écrit les données.
- **Réaliste** : Utilisation de bibliothèques Python comme pandas pour gérer les fichiers CSV.
- **Temporel** : La consolidation doit se faire en quelques secondes à quelques minutes, selon la taille des fichiers.

## Recherche de Produits par Catégorie

- **Spécifique** : Rechercher et afficher les produits d'une catégorie spécifique à partir d'un fichier CSV.
- **Mesurable** : Le nombre de produits trouvés pour une catégorie donnée.
- **Atteignable** : Implémentation via une fonction de recherche filtrant les données par catégorie.
- **Réaliste** : Utilisation de pandas pour filtrer les DataFrames.
- **Temporel** : La recherche doit se faire en quelques secondes.

## Génération de Rapports Récapitulatifs

- **Spécifique** : Générer des rapports récapitulatifs avec des statistiques agrégées des produits.
- **Mesurable** : Le nombre de lignes dans le rapport et les statistiques calculées.
- **Atteignable** : Implémentation via une fonction qui analyse les données et génère un rapport.
- **Réaliste** : Utilisation de pandas pour l'analyse des données et la génération de rapports.
- **Temporel** : La génération du rapport doit se faire en quelques secondes à quelques minutes.

Ces fonctionnalités permettent une gestion efficace des données de produits, facilitant leur consolidation, leur recherche et leur analyse.