Nettoyeur Emails

Description

Ce mini-projet simule le travail d'un analyste cybersécurité chargé de nettoyer et vérifier une base de données d'adresses e-mail.

Le script lit un fichier texte contenant plusieurs adresses e-mail, analyse chaque ligne et classe les adresses en deux catégories :

- Emails valides
- Emails suspects

Un rapport est ensuite généré automatiquement.

Fonctionnalités

- Lecture sécurisée d'un fichier texte
- Gestion des erreurs avec "try/except"
- Nettoyage des espaces inutiles
- Vérification de la présence du symbole "@"
- Détection de mots suspects dans les adresses
- Génération automatique d'un rapport
- Comptage des emails valides et bloqués

Logique de détection

Un email est considéré comme valide si :

- Il contient le symbole "@"
- Il ne contient pas le mot suspect défini dans le script

Dans le cas contraire, il est marqué comme bloqué.

Exemple de sortie

jean@gmail.com --> Email valide
spam_temp@gmail.com --> Email bloqué
admin@yahoo.com --> Email valide

Compétences travaillées

- Python
- Manipulation de fichiers
- Conditions
- Boucles
- Gestion des erreurs
- Analyse de données textuelles
- Automatisation

Contexte pédagogique

Projet réalisé dans le cadre de mon parcours autodidacte en cybersécurité afin de renforcer mes compétences en automatisation et en traitement de données.# Nettoyeur-de-base-de-donn-es
