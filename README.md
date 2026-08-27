# 🚚 Dashboard Logistique — Chaîne d'Approvisionnement (Tableau)

Dashboard Tableau analysant la performance logistique d'un réseau de distribution en Afrique de l'Ouest : ponctualité des livraisons, coûts de transport, et taux de casse par transporteur.

**Contexte fictif :** une entreprise de distribution multi-pays souhaite évaluer la performance de ses 5 transporteurs partenaires et identifier les axes d'amélioration de sa chaîne logistique.

---

## ⚠️ Point important sur ce fichier

Contrairement aux autres projets du portfolio (R, Python, SQL, QGIS), Tableau est un logiciel propriétaire que je n'ai pas pu exécuter pour tester ce fichier avant de te le livrer. J'ai construit le classeur (`livraisons_logistique.twbx`) directement dans son format technique, mais **je ne peux pas garantir à 100% qu'il s'ouvre sans accroc du premier coup** — contrairement à tous les autres livrables de ce portfolio qui ont été testés en conditions réelles.

**Ce qui est garanti fonctionnel** : le fichier de données `.hyper` a été créé et **relu avec succès** (6000 lignes vérifiées).

**Si le fichier `.twbx` ne s'ouvre pas correctement**, voir le plan de secours ci-dessous — la reconstruction manuelle prend 10-15 minutes en suivant les étapes exactes.

---

## 🧱 Contenu du repository

```
tableau-logistics-dashboard/
├── data/
│   └── livraisons_logistique.csv       # Données brutes (6000 livraisons)
├── outputs/
│   ├── logistique_dashboard.twbx       # Classeur Tableau complet (données + dashboard)
│   └── livraisons_logistique.hyper     # Extraction de données (testée et validée)
└── README.md
```

---

## 🗂️ Le jeu de données

6000 livraisons (2024-2025), entre 5 entrepôts (Dakar, Thiès, Abidjan, Bamako, Lomé) et 11 destinations, via 5 transporteurs partenaires, avec délais prévus/réels, coûts de transport, et incidents (casse).

---

## 🔧 Plan de secours — reconstruction manuelle rapide

Si `logistique_dashboard.twbx` pose problème à l'ouverture :

1. Ouvrir Tableau Desktop → **Connexion à un fichier** → choisir `data/livraisons_logistique.csv`
2. Créer 3 champs calculés (clic droit dans le panneau Données → Créer → Champ calculé) :
   - `Taux Livraison Temps` = `AVG([On Time Delivery])` (format en pourcentage)
   - `Taux Casse` = `AVG([Damaged Shipment])` (format en pourcentage)
   - `Retard Moyen` = `AVG([Delay Days])`
3. Créer 4 feuilles :
   - **Ponctualité par Transporteur** : `Carrier` en lignes, `Taux Livraison Temps` en colonnes → graphique à barres
   - **Coût par Destination** : `Destination` en lignes, `SUM(Freight Cost Xof)` en colonnes → graphique à barres
   - **Évolution Mensuelle** : `Order Date` (mois continu) en colonnes, `CNT(Order ID)` en lignes → graphique en courbe
   - **Casse par Catégorie** : `Product Category` en lignes, `Taux Casse` en colonnes → graphique à barres
4. Créer un nouveau Tableau de bord, glisser les 4 feuilles dedans, organiser en grille 2×2

---

## 📊 Résultats attendus

- Taux de livraison à temps global : **~54%**
- **RapidCargo** est le transporteur le plus fiable (~68% à temps)
- **Logistique Sahel** est le moins fiable (~39% à temps)

---

## 👤 Auteur

**Bakary TOURE** — Data Analyst Junior
[Portfolio](https://tourebakary29.github.io/) · [LinkedIn](https://linkedin.com/in/bakary-toure) · [GitHub](https://github.com/tourebakary29)
