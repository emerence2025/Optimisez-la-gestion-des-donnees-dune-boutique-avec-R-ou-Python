# Optimisez la gestion des données d'une boutique avec R ou Python

## Présentation du projet

Ce projet porte sur l'amélioration de la qualité des données et la fiabilisation des jointures dans le cadre de l'activité de BottleNeck, une entreprise spécialisée dans la vente de vins.

L'objectif est de renforcer la cohérence des données issues de plusieurs sources afin de produire des indicateurs commerciaux fiables, explicables et reproductibles.

## Contexte du travail

Ce dépôt concerne le projet initial OpenClassrooms – Projet 6, ainsi qu'un travail complémentaire réalisé ultérieurement pour approfondir et améliorer certains aspects de l'analyse.

Le travail complémentaire porte notamment sur les contrôles qualité, la validation des données et la sécurisation des jointures. Il ne doit pas être confondu avec le livrable initial du Projet 6.

## Objectifs

- Détecter les anomalies dans les données avant leur exploitation.
- Contrôler les identifiants, les doublons et les valeurs manquantes.
- Comparer les approches de validation avec Pandas et Pandera.
- Vérifier la correspondance et la cardinalité des jointures.
- Mesurer l'impact des choix de jointure sur les indicateurs commerciaux.
- Documenter les choix techniques, les résultats et les limites.

## Outils et technologies

- Python
- Pandas
- NumPy
- Pandera
- Google Colab

Great Expectations a également été étudié dans le cadre de la veille technologique, sans être testé sur les données BottleNeck.

## Sources de données

Le travail s'appuie sur trois sources :

- ERP : informations relatives aux produits et aux ventes.
- Web : données associées aux ventes en ligne.
- Liaison : fichier permettant de faire correspondre les références entre les systèmes.

## Principaux résultats du travail complémentaire

Le traitement contrôlé a permis d'obtenir :

- 714 produits rapprochés.
- Une ligne par `product_id` dans le résultat contrôlé.
- 5 751 quantités vendues sur ce périmètre.
- 143 680,10 € de chiffre d'affaires sur ce même périmètre.
- 25 produits sans vente conservés séparément.

Ces résultats concernent uniquement les produits rapprochés et contrôlés. Ils ne constituent pas une validation exhaustive du chiffre d'affaires total de l'entreprise.

## Documentation

📄 [Consulter la documentation du travail complémentaire d'amélioration](Documentation_BottleNeck_Travail.pdf)

Cette documentation présente le contexte, les objectifs, la méthodologie, les tests, les résultats, les limites et les recommandations.

## Environnement de travail

Projet réalisé dans Google Colab avec Python, Pandas, NumPy et Pandera.

Les propositions issues de l'utilisation de l'intelligence artificielle ont été examinées et confrontées aux tests et aux données disponibles.

---

*Projet réalisé dans le cadre de la formation Data Analyst – OpenClassrooms.*
