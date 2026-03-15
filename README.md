# 🚗 Analyse et Classification des Accidents Corporels en France (2019)

Projet de Data Science réalisé dans le cadre du cours **AAS - Licence 3 Informatique (UFR MIM)**. Analyse complète d'un jeu de données réel avec nettoyage, exploration, modélisation Machine Learning et interprétation des résultats.

---

## 📋 Objectifs du Projet

- **Nettoyer** un dataset réel complexe (valeurs manquantes, outliers, doublons)
- **Analyser** les facteurs de risque des accidents corporels de la circulation
- **Modéliser** la gravité des accidents avec des algorithmes de Machine Learning
- **Interpréter** les résultats pour des recommandations pratiques en sécurité routière
- **Visualiser** les insights clés avec des graphiques pertinents

---

## 🎯 Contexte et Dataset

**Source :** Base BAAC (Bulletins d'Analyse des Accidents Corporels) - [data.gouv.fr](https://www.data.gouv.fr)  
**Année :** 2019  
**Origine :** Observatoire National Interministériel de la Sécurité Routière (ONISR)

### Structure des données
Le dataset est composé de **4 fichiers CSV fusionnés** :
- `caracteristiques-2019.csv` : Date, heure, localisation, météo (58 840 accidents)
- `lieux-2019.csv` : Type de route, profil, surface (58 840 lignes)
- `vehicules-2019.csv` : Type de véhicule, obstacles, manœuvre (100 710 véhicules)
- `usagers-2019.csv` : Âge, sexe, **gravité**, équipements sécurité (132 977 usagers)

### Variable cible : `grav` (gravité)
- **1** = Indemne (41.6%)
- **2** = Tué - décès sous 30 jours (2.6%)
- **3** = Blessé hospitalisé > 24h (15.7%)
- **4** = Blessé léger < 24h (40.1%)

**Tâche :** Classification multi-classe (4 classes)

---

## 🛠️ Technologies Utilisées

### Langage et environnement
- **Python 3.x**
- **Jupyter Notebook**

### Bibliothèques principales
| Bibliothèque | Version | Usage |
|--------------|---------|-------|
| `pandas` | 2.3.3 | Manipulation et nettoyage des données |
| `numpy` | 2.3.4 | Calculs numériques et matrices |
| `matplotlib` | 3.10.7 | Visualisations statiques |
| `seaborn` | 0.13.2 | Visualisations statistiques avancées |
| `scikit-learn` | - | Modèles ML, preprocessing, métriques |
| `xgboost` | - | Algorithme de boosting |

---

## 📂 Structure du Projet
```
projet/
│
├── data/                          # Données sources
│   ├── caracteristiques-2019.csv
│   ├── lieux-2019.csv
│   ├── usagers-2019.csv
│   ├── vehicules-2019.csv
│   └── 2019.csv                   # (optionnel, fichier fusionné)
│
├── accidents_2019.ipynb           # Notebook Jupyter principal (39 cellules)
│
├── rapport.pdf                    # Rapport final (3 pages)
│
└── README.md                      # Ce fichier
```

---

## 🔧 Méthodologie

### 1️⃣ **Nettoyage des Données** (Data Cleaning)
- ✅ Détection et traitement de **7 colonnes** avec valeurs manquantes
- ✅ Suppression de **3 colonnes** avec >90% de données manquantes
- ✅ Suppression de **101 doublons** complets
- ✅ Détection et suppression de **6 949 outliers** (5.23%) : âges > 100 ans, coordonnées GPS aberrantes
- ✅ Standardisation des formats : coordonnées GPS (virgule → point), heures (HH:MM → int)
- ✅ Remplacement codes spéciaux (-1) par mode/médiane

### 2️⃣ **Feature Engineering**
Création de **4 nouvelles variables** :
- `age` = année accident - année naissance
- `tranche_horaire` = Matin / Après-midi / Soir / Nuit
- `saison` = Hiver / Printemps / Été / Automne
- `weekend` = 0 (semaine) / 1 (weekend)

### 3️⃣ **Analyse Exploratoire (EDA)**
- 📊 **12 visualisations** générées (barplots, heatmap, boxplots, histogrammes)
- 📈 Statistiques descriptives complètes
- 🔗 Matrice de corrélation (17×17)
- 🔍 Analyse temporelle (heures, saisons, weekend)
- 👤 Analyse par profil usager (âge, sexe, catégorie)
- 🌍 Analyse géographique (agglomération, type de route)

### 4️⃣ **Modélisation Machine Learning**

#### Préparation
- **Split :** 80% train (100 822 samples) / 20% test (25 206 samples)
- **Stratification :** conservation de la distribution des classes
- **Encodage :** LabelEncoder pour 3 variables catégorielles
- **Normalisation :** StandardScaler pour XGBoost

#### Modèles testés

| Modèle | Accuracy | F1-weighted | F1-macro | ROC-AUC |
|--------|----------|-------------|----------|---------|
| **Random Forest** | 66.9% | 66.5% | 53.3% | 0.8217 |
| **XGBoost** | **67.8%** | **66.6%** | 50.5% | **0.8254** |

**Meilleur modèle :** XGBoost (accuracy globale + ROC-AUC)

#### Performances par classe (Random Forest)

| Classe | Precision | Recall | F1-score | Support |
|--------|-----------|--------|----------|---------|
| Indemne | 74% | 82% | 78% | 10 487 |
| **Tué** | **33%** | **16%** | **22%** ⚠️ | 649 |
| Blessé hosp. | 46% | 54% | 49% | 3 915 |
| Blessé léger | 70% | 59% | 64% | 10 155 |

**Défi majeur :** Classe "Tué" minoritaire (2.6%) difficile à prédire → 84% d'erreurs

---

## 📊 Résultats Clés & Insights

### 🔝 Top 5 Facteurs Prédictifs (Feature Importance)
1. **Âge** (7.6%) : facteur #1
2. **Ceinture sécurité** `secu1` (7.1%)
3. **Type de véhicule** `catv` (5.7%)
4. **Ceinture passager** `secu2` (4.4%)
5. **Obstacle** `obs` (4.3%)

### 🚨 Facteurs de Risque Identifiés
- ⚠️ **Nuit sans éclairage** : taux de mortalité ×3
- ⚠️ **Piétons** : 5× plus de risque de décès que conducteurs
- ⚠️ **Hors agglomération** : accidents +150% plus graves
- ⚠️ **Jeunes (18-25 ans)** : surreprésentés dans accidents graves
- ⚠️ **Seniors (>70 ans)** : vulnérabilité accrue

### ⏰ Analyse Temporelle
- **Pics d'accidents :** 8h et 17-18h (trajets domicile-travail)
- **Weekend vs semaine :** pas de différence significative
- **Saisons :** impact négligeable

### 🎯 Visualisations Générées
1. Distribution de la variable cible (barplot + pie chart)
2. Gravité par tranche horaire
3. Gravité par saison
4. Distribution par heure de la journée
5. Gravité weekend vs semaine
6. Gravité par sexe
7. Gravité par catégorie d'usager
8. Distribution de l'âge par gravité
9. Boxplot âge par gravité
10. Gravité par luminosité
11. Gravité par type de collision
12. Gravité en/hors agglomération
13. Gravité par catégorie de route
14. **Matrice de corrélation** (heatmap 17×17)
15. **Matrices de confusion** (Random Forest + XGBoost)
16. Comparaison des modèles (barplots)
17. Feature importance (top 20)
18. Confusions les plus fréquentes

---

## 💡 Recommandations Pratiques

### Pour améliorer le modèle
1. **Rééchantillonnage SMOTE** pour classe minoritaire "Tué"
2. **Optimisation hyperparamètres** (GridSearchCV, RandomSearchCV)
3. **Coût d'erreur différencié** : pénaliser davantage erreurs sur "Tué"
4. **Features d'interaction** : âge × luminosité, catv × agglomération
5. **Deep Learning** : réseaux de neurones pour capturer relations non-linéaires complexes

### Pour la sécurité routière
1. 💡 **Éclairage public** : renforcer sur routes départementales/nationales
2. 👨‍🎓 **Jeunes conducteurs** : campagnes de prévention ciblées 18-25 ans
3. 🚶 **Protection piétons** : passages surélevés, signalisation renforcée en agglomération
4. 🔒 **Ceinture de sécurité** : contrôles accrus (facteur prédictif #1)
5. 🛣️ **Routes hors agglomération** : séparateurs centraux, zones de récupération
6. 🏍️ **2-roues motorisés** : équipements protecteurs obligatoires renforcés

---

## 🚀 Installation et Utilisation

### Prérequis
```bash
Python 3.x
Jupyter Notebook
```

### Installation des dépendances
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### Exécution
```bash
# Lancer Jupyter Notebook
jupyter notebook

# Ouvrir accidents_2019.ipynb
# Exécuter toutes les cellules : Cell > Run All
```

---

## 📄 Livrables

1. **Notebook Jupyter** (`accidents_2019.ipynb`) : 39 cellules commentées, code reproductible
2. **Rapport PDF** (`rapport.pdf`) : 3 pages, synthèse complète des résultats
3. **Données sources** : 4 fichiers CSV (non inclus dans ce repo pour raisons de taille, disponibles sur data.gouv.fr)

---

## 📈 Métriques d'Évaluation

### Classification
- ✅ **Accuracy** : 67.8% (XGBoost)
- ✅ **F1-score weighted** : 66.6%
- ✅ **F1-score macro** : 50.5%
- ✅ **ROC-AUC** : 0.8254
- ✅ **Matrices de confusion** : 2 visualisations
- ✅ **Classification report** : precision/recall/f1 par classe

---

## 🎓 Auteur

**[Ton Nom]**  
Licence 3 Informatique - UFR MIM  
Cours : Apprentissage Automatique Supervisé (AAS)  
Janvier 2026

---

## 📝 Licence

Projet académique réalisé dans un cadre éducatif.  
Données sources : [data.gouv.fr](https://www.data.gouv.fr) - Licence Ouverte / Open Licence

---

## 🙏 Remerciements

- **data.gouv.fr** : pour la mise à disposition des données BAAC
- **ONISR** : Observatoire National Interministériel de la Sécurité Routière
- **Enseignants UFR MIM** : pour l'encadrement du projet

---

## 📞 Contact

Pour toute question sur ce projet : elyesbelhouari1@gmail.com

---

**⭐ Si ce projet vous a été utile, n'hésitez pas à le star !**
