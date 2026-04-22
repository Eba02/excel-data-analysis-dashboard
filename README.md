# Excel Dashboard — Analyse des ventes de formations (2019–2022)

## Overview
Ce projet présente une analyse des ventes de formations réalisée sur Excel, avec un **dashboard de pilotage** permettant de suivre :
- le **chiffre d’affaires (CA)**,
- le **volume vendu** (nombre de formations vendues),
- la performance **par année** et **par formation**,
- et l’évolution globale sur 2019–2022.

L’objectif est de produire un livrable clair et exploitable comme en contexte entreprise : **KPIs, visualisation, interprétation et recommandations.**

---

## Dashboard
![Dashboard](dashboard.png)

Note de périmètre : les données 2022 ne contiennent que les formations **A, B, C, D** (absence de **E** et **F**).  
 Cela impacte la comparaison année/année : la baisse 2022 peut être **réelle** et/ou liée à un **changement de périmètre/catalogue** ou de collecte.

---

## Aperçu des données (extrait)

| Année | Nom des formations | Montant des ventes | Nbre Formations vendues |
|------:|--------------------|-------------------:|------------------------:|
| 2019  | Formation A        | 5 800              | 10                      |
| 2019  | Formation B        | 16 200             | 20                      |
| 2019  | Formation C        | 4 500              | 10                      |
| 2019  | Formation D        | 6 840              | 9                       |
| 2019  | Formation E        | 16 320             | 24                      |
| 2019  | Formation F        | 14 500             | 29                      |
| 2020  | Formation A        | 7 200              | 12                      |
| 2020  | Formation B        | 24 600             | 30                      |
| 2020  | Formation C        | 6 720              | 14                      |
| 2020  | Formation D        | 10 710             | 14                      |
| 2020  | Formation E        | 22 080             | 32                      |
| 2020  | Formation F        | 16 320             | 32                      |
| 2021  | Formation A        | 5 490              | 9                       |
| 2021  | Formation B        | 20 625             | 25                      |
| 2021  | Formation C        | 7 840              | 16                      |
| 2021  | Formation D        | 13 090             | 17                      |
| 2021  | Formation E        | 25 715             | 37                      |
| 2021  | Formation F        | 17 850             | 35                      |
| 2022  | Formation A        | 7 320              | 12                      |
| 2022  | Formation B        | 23 240             | 18                      |
| 2022  | Formation C        | 7 920              | 16                      |
| 2022  | Formation D        | 11 550             | 15                      |

---

## Dataset
Source : onglet `données` du fichier Excel.

**Champs disponibles :**
- `Année`
- `Nom des formations`
- `Montant des ventes` (CA)
- `Nbre Formations vendues` (Volume)

---

## Méthodologie (Excel)
- Structuration des données dans une table exploitable
- Analyse via **Tableaux Croisés Dynamiques (TCD)** :
  - Synthèse **par année**
  - Synthèse **par formation**
- Construction d’un **dashboard** (onglet `Tableau de bord`) :
  - graphique CA
  - graphique volume
  - répartition annuelle 
  - comparaison CA par année (barres horizontales)

---

## KPI globaux (2019–2022)
- **CA total : 292 430**
- **Volume total : 436**
- **Panier moyen estimé : ~670,71 / formation** (CA / volume)

---

## Interprétation du dashboard 

### 1) Volume vendu par formation
Le graphique **“Nombre de formations vendues”** montre un volume principalement tiré par :
- **Formation F (96)** : meilleure performance volume
- **Formation B (93)** et **Formation E (93)** : volumes très élevés également  
À l’inverse :
- **Formation A (43)** est la moins vendue

---

### 2) Chiffre d’affaires par formation
Le graphique **“Montant des ventes réalisées”** met en évidence :
- **Formation B (84 665)** = #1 en CA → produit “premium”
- **Formation E (64 115)** et **Formation F (48 670)** = contributions majeures
- **A (25 810)** et **C (26 980)** = faibles contributions

**Lecture data/business :**
- Le CA est **concentré** sur quelques formations : B + E + F pèsent lourd.
- B combine généralement **valeur** + **performance commerciale** → formation stratégique.

---

### 3) Volume vendu par année
Le graphique annuel montre :
- **2021 : 139** (pic)
- **2020 : 134**
- **2019 : 102**
- **2022 : 61** (forte baisse)

---

### 4) CA par année
Le graphique **“Montant des ventes réalisées par an”** indique :
- **2019 : 64 160**
- **2020 : 87 630** (croissance)
- **2021 : 90 610** (stabilisation)
- **2022 : 50 030** (rupture)

---

## Recommandations (orientées décision)

### A) Fiabiliser l’interprétation 2022
- Vérifier si l’absence de **E/F** en 2022 est :
  - un arrêt réel de commercialisation,
  - ou une anomalie de données (collecte, extraction, saisie).
- Produire une comparaison “à périmètre constant” (A–D seulement sur 2019–2022) pour mesurer la tendance réelle.

### B) Stratégie produit / ventes
- **Prioriser Formation B** (CA le plus élevé) : focus commercial + segmentation + argumentaire premium.
- **Capitaliser sur F** (volume élevé) : upsell (packs, modules avancés) pour augmenter le panier moyen.
- **Améliorer A et C** : audit contenu/prix, tests marketing, repositionnement (ou rationalisation si peu rentable).

---

## Structure du fichier
- `données` : base source
- `Année` : synthèse TCD par année
- `Formation` : synthèse TCD par formation
- `Tableau de bord` : dashboard final

---

## Comment reproduire l’analyse
1. Ouvrir `training_sales_dashboard_2019_2022.xlsx` (ou le nom de ton fichier)
2. Aller sur `Tableau de bord`
3. Actualiser les données si nécessaire : **Données → Actualiser tout**
4. Explorer les onglets `Année` et `Formation` pour les détails

---

## Compétences mobilisées
- Nettoyage / structuration de données dans Excel
- Tableaux croisés dynamiques (agrégation, KPI, comparaisons)
- Data visualization (dashboard)
- Analyse business : mix produit, lecture YoY, interprétation à périmètre variable
