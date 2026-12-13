# Santé mentale et vie étudiante

**Projet de Data Visualisation – Master 2 Data Science**  
Université Claude Bernard Lyon 1 – Année universitaire 2026–2027

## Présentation du projet

La santé mentale est un enjeu majeur dans la vie étudiante. Le stress lié aux études, le manque de sommeil, les difficultés financières et l'isolement social peuvent être associés à une dégradation du bien-être psychologique et avoir des répercussions sur le parcours universitaire.

Ce projet consiste à développer un **tableau de bord interactif** permettant d'explorer les facteurs associés à la santé mentale des étudiants et leurs relations avec la concentration, la motivation et les résultats académiques.

L'objectif est de rendre les données accessibles et compréhensibles grâce à des visualisations interactives.

## Objectifs

Le tableau de bord s'articule autour de trois objectifs principaux :

- **Identifier les facteurs associés au stress :** explorer les relations entre le niveau de stress, le sommeil, l'alimentation et la situation financière.
- **Étudier le lien entre santé mentale et études :** analyser les relations entre le bien-être psychologique, les difficultés de concentration, la motivation et les résultats académiques.
- **Comparer différents profils étudiants :** explorer les différences selon le genre, le niveau d'études, le domaine de formation et l'activité professionnelle.

## Sources de données

Le projet repose sur deux sources complémentaires.

### 1. Questionnaire réalisé par notre groupe

Un questionnaire anonyme intitulé « Santé mentale et vie étudiante », diffusé auprès de notre entourage étudiant.

- 55 réponses collectées.
- Collecte réalisée entre le 30 novembre et le 5 décembre 2026.
- Questions portant sur le stress, la santé mentale, les habitudes de vie, les études, la situation financière et l'environnement social.

### 2. Jeu de données Kaggle

[Student Mental Health Dataset – Kaggle](https://www.kaggle.com/datasets/shariful07/student-mental-health)

Ce jeu de données permet d'apporter un point de comparaison avec notre enquête, en tenant compte des différences de population et de méthodologie.

Les deux sources sont analysées séparément et comparées uniquement sur les variables réellement communes.

## Visualisations

Le tableau de bord propose une exploration de plusieurs dimensions de la vie étudiante :

- Indicateurs clés sur le stress et la santé mentale.
- Répartition des niveaux de stress.
- Santé mentale selon la situation financière.
- Impact de l'activité professionnelle sur la vie étudiante.
- Impact perçu des grèves universitaires.
- Exploration des profils à l'aide de filtres interactifs.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| HTML5 | Structure de l'interface |
| CSS3 | Mise en forme et design |
| JavaScript | Interactions et fonctionnalités |
| D3.js | Visualisations interactives |
| CSV | Stockage et manipulation des données |
| Python / Pandas | Nettoyage et préparation des données |
| Git / GitHub | Gestion du code et collaboration |

## Installation et lancement

Le projet est une application web statique.

1. Cloner le dépôt :

```bash
git clone URL_DU_DEPOT
```

2. Accéder au dossier :

```bash
cd NOM_DU_PROJET
```

3. Lancer le projet avec un serveur local, par exemple l'extension **Live Server** de Visual Studio Code.

Il est également possible de consulter directement la version déployée en ligne si GitHub Pages est activé.

## Confidentialité et limites

Les données collectées concernent un sujet sensible.

Plusieurs précautions sont prises :

- Les réponses au questionnaire sont anonymes.
- Seuls des résultats agrégés sont présentés.
- Les effectifs inférieurs à 5 sont masqués ou regroupés.
- Les questions sensibles restent facultatives.
- Les résultats correspondent à des perceptions déclarées et ne constituent pas des diagnostics médicaux.

L'échantillon étant limité à 55 répondants, les résultats ne peuvent pas être généralisés à l'ensemble de la population étudiante.

Le projet cherche à identifier des associations entre les facteurs étudiés, sans établir de relation de causalité.

## Équipe

Projet réalisé en binôme :

- **Bouchefa Kheira Dalia**
- **Ikhlef Imene**

Université Claude Bernard Lyon 1  
Master 2 Data Science – 2026–2027

---

*Projet universitaire réalisé dans le cadre de l'UE Data Visualisation.*
