# Dashboard Ventes (Power BI)

## Objectif
Analyser les ventes et le profit par région, catégorie et produit.

## Aperçu
![Dashboard](images/dashboard.png)

## Données
`sales_dataset_powerbi.xlsx` : 100 commandes, de janvier à juin 2023.
Aucune valeur manquante ni doublon.

## Outils
Power Query (typage des colonnes), Power BI, DAX (`Total Sales`, `Total Profit`).

## Résultats
- CA total : 101 339. Profit total : 16 560. Marge : 16,3 %.
- **East** réalise le plus de ventes (29 187). **West** génère le plus de profit (5 019, soit 30 %).
- **Tech** apporte le plus de profit (10 382), mais **Furniture** a une marge un peu plus élevée (16,7 % contre 16,1 %).
- **Phone** est le produit qui rapporte le plus (3 587). **Printer** rapporte le moins (1 687).
- Aucune commande n'est à perte.
- Le profit est fortement lié aux ventes (corrélation 0,83), très peu à la quantité (0,09).

## Recommandations
1. Développer les ventes de Phone et Chair, qui ont les meilleures marges (environ 18 %).
2. Examiner les prix et les coûts de Tablet, qui a la marge la plus faible (14,5 %) malgré le CA le plus élevé.

## Fichiers
- `dashboard.pbix` : le rapport Power BI
- `data/sales_dataset_powerbi.xlsx` : les données

## Auteur
Mohammed Amtiou
