# Analyse exploratoire des taxis jaunes de New York (2017)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dioufmame/Portofolio/blob/main/projets/automatidata-nyc-taxi-eda/automatidata_eda_nyc_taxi.ipynb)

Analyse exploratoire (EDA) de 22 699 courses de taxis jaunes à New York, réalisée pour le compte fictif de la New York City Taxi and Limousine Commission (TLC).

Projet de fin de cours du **Google Advanced Data Analytics Professional Certificate** (cours « Go Beyond the Numbers: Translate Data into Insights »), retravaillé pour mon portfolio : nettoyage des données, correction du biais des pourboires, visualisations accessibles et recommandations.

👉 **[Voir le notebook](automatidata_eda_nyc_taxi.ipynb)** : le code, les graphiques et les interprétations s'affichent directement sur GitHub, sans rien installer.

---

## Question business
À quoi ressemble une course de taxi jaune à New York, et comment la demande et les revenus varient-ils dans le temps et selon les zones ?

## Principaux résultats
- **Qualité des données :** aucune valeur manquante, mais 239 courses incohérentes sur 22 699 (1,1 %) : montants négatifs (tous des paiements gratuits ou en litige), distances ou durées nulles, 0 passager, courses de près de 24 h dont le compteur n'a pas été arrêté, code tarifaire invalide. Elles sont retirées avant l'analyse.
- **Course typique courte et peu chère :** 1,6 mile, 11 minutes et 11,80 $ en médiane. Environ 6 % des courses dépassent 10 miles.
- **Pourboires :** enregistrés uniquement pour les paiements par carte (67 % des courses). Pourboire médian de 2 $, soit 22 % du tarif ; quasi identique selon le fournisseur et peu sensible au nombre de passagers.
- **Temporalité :** creux en juillet-septembre et en février ; demande environ 14 % plus forte du mercredi au samedi que le lundi et le dimanche ; pic de 18 h à 20 h, creux de 3 h à 5 h.
- **Géographie :** avec un seuil de 20 courses, les zones de dépose les plus éloignées sont les aéroports de Newark (18 miles en moyenne) et de JFK (16,5 miles, forfait fixe de 52 $). Les 20 zones les plus fréquentées concentrent 53 % des déposes.

## Démarche
1. **Qualité des données** : recensement des anomalies et nettoyage documenté.
2. **Distributions et valeurs aberrantes** : box plots et histogrammes de la durée, de la distance et du montant.
3. **Pourboires** : analyse limitée aux paiements par carte, seuls à enregistrer les pourboires.
4. **Évolution dans le temps** : courses et chiffre d'affaires par mois, par jour et par heure, carte thermique jour × heure.
5. **Géographie** : fréquentation et distance moyenne par zone de dépose, avec un seuil minimal de courses.
6. **Relation distance / montant** : nuage de points et corrélation.

## Contenu du dépôt
```
projets/automatidata-nyc-taxi-eda/
├── README.md                          ← ce fichier
├── automatidata_eda_nyc_taxi.ipynb    ← l'analyse complète
├── requirements.txt                   ← bibliothèques Python nécessaires
├── .gitignore
└── data/
    ├── LISEZMOI.md                    ← description et source des données
    └── 2017_Yellow_Taxi_Trip_Data.csv ← les données (22 699 courses)
```

## Reproduire l'analyse

**Option 1 : en ligne, sans rien installer**
Cliquez sur le bouton **Open in Colab** en haut de cette page, puis sur *Exécution > Tout exécuter*.

**Option 2 : sur votre ordinateur**
Prérequis : Python 3.8 ou plus récent.
```bash
git clone https://github.com/Dioufmame/Portofolio.git
cd Portofolio/projets/automatidata-nyc-taxi-eda
pip install -r requirements.txt
jupyter notebook automatidata_eda_nyc_taxi.ipynb
```
Puis, dans Jupyter : *Kernel > Restart & Run All*.

## Données
[NYC Open Data – 2017 Yellow Taxi Trip Data](https://data.cityofnewyork.us/Transportation/2017-Yellow-Taxi-Trip-Data/biws-g3hs), publiées par la TLC. L'échantillon de 22 699 courses a été fourni dans le cadre du certificat.

## Outils
Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Auteur
**Mame Abdoulaye Diouf**, Data Scientist
