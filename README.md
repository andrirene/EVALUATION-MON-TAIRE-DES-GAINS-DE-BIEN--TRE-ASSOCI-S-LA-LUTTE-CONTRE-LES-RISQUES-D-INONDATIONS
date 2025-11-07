
#  Évaluation monétaire des gains de bien-être associés à la lutte contre les risques d’inondations à Angers

### Projet — Économie de l’Environnement (Université d’Angers, 2024-2025)

---

## 👥 Auteurs
- **Ande Irène**
- **Habonimana Kétia**
- **Mahamat Tissoro Moussa**

---

## Objectif du projet

Ce travail s’inscrit dans une démarche d’évaluation économique du **consentement à payer (CAP)** des habitants d’Angers pour réduire les risques d’inondation.  
L’objectif principal est de comprendre **dans quelle mesure les Angevins sont disposés à contribuer financièrement** aux politiques locales de prévention, et **quels facteurs influencent cette décision**.

---

## Méthodologie

L’approche repose sur une **analyse empirique en deux volets** :

### 1. Analyse descriptive et exploratoire
- Étude statistique des données issues d’une **enquête menée auprès des habitants d’Angers**.  
- Visualisation des tendances du CAP selon les **profils socio-économiques, la perception du risque, et l’expérience d’inondation**.
- Application d’une **Analyse des Correspondances Multiples (ACM)** pour identifier les variables les plus liées à la disposition à payer.

### 2. Modélisation économétrique en deux étapes
Étant donné la présence de nombreuses valeurs nulles dans le CAP (individus refusant de payer), une **régression linéaire simple** aurait produit des estimations biaisées.  
Pour pallier ce problème, l’étude adopte un **modèle à deux étapes inspiré de Mullahy (1986)** :

#### Étape 1 — Modèle Logit :
Modélisation de la **probabilité d’accepter de payer (CAP > 0)**.  
Variable dépendante : `CAP_bin` (1 si l’individu accepte de payer, 0 sinon).  
Ce modèle identifie les **facteurs qui influencent la décision de contribution**.

#### Étape 2 — Modèle linéaire conditionnel :
Modélisation du **montant du CAP**, uniquement pour les individus ayant déclaré une contribution positive.  
Ce modèle mesure **l’intensité de la contribution**, conditionnellement à la volonté de payer.

---

## Principaux résultats

###  Étape 1 — Modèle Logit
- Le **fait d’avoir déjà subi une inondation** augmente significativement la probabilité de payer (p = 0.066).  
  → Les individus concernés sont plus enclins à financer des mesures de protection.
- La **sensibilité au changement climatique** est un facteur clé : les personnes se déclarant « sensibles » ou « très sensibles » présentent une probabilité beaucoup plus élevée de vouloir contribuer (p < 0.01).  
- Le **sentiment de vulnérabilité** augmente la probabilité de participation : les individus vulnérables ont **9,11 fois plus de chances** de contribuer que les autres.  
- Le **revenu** influence positivement le CAP : les personnes ayant un revenu compris entre **1 000 et 2 000 €** ont 13 fois plus de chances d’accepter de payer.

### Étape 2 — Modèle linéaire conditionnel
- Le modèle présente un **R² ajusté de 0,59**, indiquant que près de **60 % de la variation du CAP** est expliquée par les variables retenues.  
- Les personnes **ayant déjà subi une inondation** paient en moyenne **42,15 € de plus** que les autres.  
- Celles qui se sentent **vulnérables** paient en moyenne **53,97 € de plus**.  
- La **sensibilité au changement climatique** accroît le CAP d’environ **35,44 €**.  
- À l’inverse, les individus estimant leur logement menacé dans les 10 prochaines années déclarent un **CAP inférieur d’environ 44 €**, possiblement par méfiance ou résignation.  
- L’assurance contre les inondations réduit légèrement le CAP (–16,40 €), suggérant un **effet de substitution** : les assurés considèrent que la prise en charge relève de leur couverture.  
- Les effets du **revenu** et de **l’âge** sont positifs mais statistiquement faibles, ce qui pourrait être lié à la **taille restreinte de l’échantillon**.

---

## Interprétation générale

Ces résultats confirment que le **comportement face au risque d’inondation** dépasse la seule logique économique.  
La **perception du risque**, la **vulnérabilité perçue**, et la **sensibilité environnementale** jouent un rôle central dans la décision de contribuer financièrement.  
L’étude montre également que l’expérience vécue renforce la conscience du risque et stimule la volonté d’agir.

Les variables économiques (revenu, âge) apparaissent moins déterminantes que prévu, mais leur effet tend à devenir plus visible dans des échantillons plus larges.  
Enfin, la présence d’un grand nombre de valeurs nulles dans le CAP reflète une **méfiance institutionnelle** et un **manque de confiance** dans l’efficacité des politiques locales de prévention.



## 📂 Structure du dépôt

```bash
📁 Evaluation_inondations_Angers/
├── 📄 README.md                     # Présentation du projet
├── 📄 Synthese_Cap_Inondations_Angers.docx  # Rapport complet
├── 📊 data/                         # Données d’enquête et codes de variables
├── 📈 scripts_R/                    # Scripts R : descriptives, ACM, Logit, régression
└── 📎 annexes/   
