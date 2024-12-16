# Fonctionnalités SMART du programme

Voici les fonctionnalités définies selon l'approche SMART (Spécifiques, Mesurables, Atteignables, Pertinentes et Temporellement définies) :

---

## 1. Consolidation de fichiers CSV

- **Spécifique** : Combiner plusieurs fichiers CSV fournis par l'utilisateur en un seul fichier consolidé.
- **Mesurable** : Vérifier que tous les fichiers en entrée sont lus, et que le fichier de sortie contient exactement la somme des lignes des fichiers d'entrée.
- **Atteignable** : Prendre en charge n'importe quel nombre de fichiers CSV valides, même s'ils sont vides ou partiellement remplis.
- **Pertinent** : Automatiser le processus de consolidation pour éviter un travail manuel fastidieux.
- **Temporel** : Le processus doit s'exécuter en moins de 5 secondes pour 10 fichiers CSV de taille standard (1000 lignes chacun).

---

## 2. Génération de rapports

- **Spécifique** : Produire différents types de rapports (`summary`, `detailed`, etc.) en fonction des options spécifiées.
- **Mesurable** : Générer un fichier rapport contenant les informations demandées (nombre de lignes, statistiques, etc.).
- **Atteignable** : Supporter les formats standards pour les rapports (CSV, JSON, ou affichage terminal).
- **Pertinent** : Fournir des données lisibles pour aider les utilisateurs à prendre des décisions basées sur leurs données.
- **Temporel** : Générer un rapport complet en moins de 2 secondes pour des ensembles de données de 1000 lignes.

---

## 3. Recherches automatisées

- **Spécifique** : Effectuer une recherche dans les données en fonction de mots-clés ou de requêtes.
- **Mesurable** : Retrouver toutes les lignes pertinentes dans un fichier CSV correspondant à la requête utilisateur.
- **Atteignable** : Supporter les requêtes simples (texte exact) et étendre à des recherches avancées (expressions régulières) si nécessaire.
- **Pertinent** : Accélérer l'identification de données importantes sans devoir examiner manuellement un fichier.
- **Temporel** : Retourner les résultats en moins d'une seconde pour un fichier de 1000 lignes.

---

## 4. Documentation claire

- **Spécifique** : Fournir une documentation facile à suivre pour l'installation, l'utilisation et les tests.
- **Mesurable** : Contenir un README avec des exemples d'utilisation pour chaque fonctionnalité clé.
- **Atteignable** : Écrire la documentation en Markdown avec des étapes claires et des instructions.
- **Pertinent** : Permettre aux utilisateurs de tirer rapidement parti du programme sans assistance.
- **Temporel** : Livrer la documentation avec chaque version stable du programme.

---

Ces fonctionnalités assurent que le programme est pratique, fiable et bien documenté pour répondre aux besoins des utilisateurs.
