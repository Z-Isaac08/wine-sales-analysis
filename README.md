# 🍷 Analyse des Ventes en Ligne - Marchand de Vins

[![R Version](https://img.shields.io/badge/R-4.0%2B-blue)](https://www.r-project.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

> **Projet académique M1 CSIA** - Statistique, R & Python
> Analyse de données d'un marchand de vins dans le cadre de sa transformation digitale

## 👥 Auteurs

- **TIA Boh Djemila**
- **N'CHO Sem Isaac**

## 📋 Description du Projet

Ce projet vise à accompagner un marchand de vins dans sa **transformation digitale** en résolvant plusieurs problématiques :

- Déconnexion entre l'ERP et le site internet (CMS)
- Impossibilité d'analyser les ventes en ligne
- Absence de vision consolidée des performances produits
- Détection d'erreurs potentielles de saisie des prix

## 🎯 Objectifs

1. **Rapprocher** les données ERP et CMS via une table de correspondance
2. **Calculer** le chiffre d'affaires par produit et total
3. **Détecter** les valeurs aberrantes (outliers) sur les prix
4. **Modéliser** le prix en fonction des caractéristiques produits (régression linéaire)
5. **Segmenter** les vins en profils homogènes (clustering K-means)

## 📁 Structure du Projet

```
wine-sales-analysis/
│
├── DEVOIR_M1CSIA_NCHO_TIA.Rmd    ← Code R Markdown
├── README.md                      ← Documentation
├── LICENSE                        ← Licence MIT
├── .gitignore                     ← Config Git
│
└── data/
   ├── erp.xlsx                   ← Données ERP
   ├── web.xlsx                   ← Données web
   └── liaison.xlsx               ← Correspondance
```

## 🛠️ Technologies Utilisées

### Langages et Environnement

- **R 4.0+**
- **RStudio**
- **R Markdown**

### Librairies R

```r
library(tidyverse)      # Manipulation de données
library(readxl)         # Lecture Excel
library(factoextra)     # Visualisation clustering
```

## 🚀 Installation et Utilisation

### Prérequis

- R version ≥ 4.0
- RStudio (recommandé)

### Installation des packages

```r
install.packages(c("tidyverse", "readxl", "factoextra"))
```

### Exécution

1. **Cloner le dépôt** :

   ```bash
   git clone https://github.com/Z-Isaac08/wine-sales-analysis
   cd wine-sales-analysis
   ```

2. **Les fichiers de données sont déjà inclus** dans le dossier `data/` :
   - `erp.xlsx` - Données ERP (fictives)
   - `web.xlsx` - Données web (fictives)
   - `liaison.xlsx` - Table de correspondance (fictive)

   ⚠️ **Note** : Ces données sont et ont été créées à des fins pédagogiques.

3. **Ouvrir et exécuter** :
   ```r
   # Dans RStudio, ouvrir DEVOIR_M1CSIA_NCHO_TIA.Rmd
   # Cliquer sur "Knit" pour générer le PDF
   ```

## 📊 Méthodologie

### 1. Rapprochement des Données

Fusion des 3 sources de données :

- **ERP** : Informations produits (prix, stock, caractéristiques)
- **Web** : Données de ventes en ligne (SKU, quantités vendues)
- **Liaison** : Table de correspondance product_id ↔ SKU

### 2. Analyse du Chiffre d'Affaires

Calcul du CA par produit et identification des best-sellers

### 3. Détection des Outliers

**Méthodes statistiques** :

- Z-score (|Z| > 2)
- Interquartiles (IQR)

**Méthodes graphiques** :

- Scatter plot
- Boxplot

### 4. Régression Linéaire

```
Prix = β₀ + β₁ × total_sales + β₂ × stock_quantity
```

**Évaluation** : R² sur train (80%) et test (20%)

### 5. Clustering K-Means

Segmentation des vins avec optimisation du nombre de clusters :

- Méthode du Coude
- Score de Silhouette
- R² (variance expliquée)

## 📈 Résultats Clés

Les résultats détaillés sont disponibles dans le rapport PDF généré.

### Variables Principales

| Variable         | Description     | Type    |
| ---------------- | --------------- | ------- |
| `product_id`     | Identifiant ERP | Char    |
| `id_web` / `sku` | Référence web   | Char    |
| `price`          | Prix (FCFA)     | Numeric |
| `total_sales`    | Ventes          | Numeric |
| `stock_quantity` | Stock           | Numeric |
| `CA_produit`     | CA              | Numeric |

## 🔍 Recommandations

1. **Court terme** : Corriger les prix aberrants, connecter ERP-CMS
2. **Moyen terme** : Campagnes marketing par cluster
3. **Long terme** : Système de recommandation, dashboard interactif

## 📄 Licence

Ce projet est sous licence MIT.

## 🎓 Contexte Académique

**Formation** : Master 1 CSIA - ESATIC
**Cours** : Statistique, R & Python
**Année** : 2024-2025

---

<div align="center">

**⭐ N'hésitez pas à mettre une étoile si ce projet vous inspire !**

Made with ❤️ and R

</div>
