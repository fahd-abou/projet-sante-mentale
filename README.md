# Indicateurs économiques et santé mentale

**Does a country's wealth explain the prevalence of anxiety and depression?**
Statistical analysis of socio-economic indicators and mental health across
56 countries over 10 years.

Étude du lien entre richesse, inégalités et prévalence de l'anxiété et de la
dépression, à partir de données agrégées par pays.

## Objectif

Tester l'hypothèse intuitive selon laquelle la pauvreté et les inégalités
favorisent les troubles mentaux. Le projet couvre la construction de la base
de données, l'analyse exploratoire, l'inférence statistique et l'interprétation.

## Données

56 pays, 10 ans. Indicateurs socio-économiques : PIB par habitant (PPA),
taux d'inflation, taux de chômage, indice de Gini. Indicateurs de santé
mentale : prévalences d'anxiété et de dépression.

## Méthode

- Base MySQL de 5 tables normalisées, modèle conceptuel et logique (MCD/MOD)
  conçu avec Mocodo
- Requêtes SQL de jointure, d'agrégation et de contrôle qualité
- Analyse univariée puis bivariée sous R (dplyr, tidyr, ggplot2)
- Segmentation des pays en deux groupes par la médiane du PIB par habitant
- Test du χ² d'ANOVA pour comparer les prévalences entre les deux groupes

## Résultat

Les pays à PIB élevé présentent des prévalences d'anxiété et de dépression
significativement **plus élevées** que les pays à PIB faible — résultat
contraire à l'hypothèse initiale, probablement lié à un biais de diagnostic
et de déclaration. Le taux de chômage ne montre aucun lien mesurable avec la
santé mentale au niveau national.

## Stack

`R 4.5` · `RStudio` · `R Markdown` · `MySQL` · `phpMyAdmin` · `Mocodo`
Packages : `RMySQL`, `dplyr`, `tidyr`, `ggplot2`, `knitr`

## Contenu du dépôt

- `rapport_projet.pdf` — rapport complet (35 p.)

Les scripts R et les requêtes SQL seront ajoutés prochainement.

## Contexte

Projet académique réalisé en équipe de 4 dans le cadre des UE *Bases de
données* et *Sciences des données 2*, Université Paul-Valéry Montpellier 3.
Mon rôle : requêtes R et SQL, rédaction du rapport.# projet-sante-mentale
