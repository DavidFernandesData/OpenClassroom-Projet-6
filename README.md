Projet 6 — Optimisez la gestion des données d’une boutique (BottleNeck) avec R ou Python




Contexte — Vous rejoignez BottleNeck, marchand de vin. Les données proviennent de plusieurs sources hétérogènes (ERP, site web/WordPress, table de liaison). Votre mission : agréger, fiabiliser et analyser les données d’octobre afin d’éclairer le CODIR sur le CA, les tops références, les anomalies de prix et la santé du stock.

🧭 Résumé exécutif

Phase 1 — Agrégation & qualité : rapprocher ERP ↔ site via table de liaison, corriger les incohérences (≥ 8 erreurs typiques), formaliser les règles de correction.

Phase 2 — Analyses CODIR : CA par produit & total, 20/80, détection outliers (Z‑score/IQR), contrôle prix (boxplot), marge, rotation & mois de stock, matrice de corrélations.

Livrables : notebook reproductible, figures, présentation, récapitulatif des corrections & points RGPD.

📦 Livrables

notebooks/bottleneck_octobre.ipynb ou notebooks/bottleneck_octobre.Rmd — pipeline complet (agrégation → EDA → analyses → exports).

data/ :

raw/erp.csv, raw/site.csv, raw/table_liaison.csv (sources brutes)

processed/ventes_octobre.csv, processed/stock_erp_agg.csv (après nettoyage)

figures/ : boxplots prix, barres Top produits, heatmap corrélations, etc.

slides/presentation_CODIR.pptx — ≤ 10 slides, ≤ 7 éléments/slide.

reports/rapport_corrections_rgpd.md — règles de nettoyage, erreurs détectées, traçabilité, conformité RGPD.

🔍 Données & périmètre

Exctraction au 31/10 ; ventes du 01/10 au 31/10.

Sources : ERP (référence produit, prix, état de stock), site Web (SKU, quantités vendues, descriptions), table de liaison (mapping SKU↔référence ERP).

Clés & jonctions : sku_site ↔ ref_erp via table_liaison (attention aux doublons/versions).

🧪 Phase 1 — Agrégation & qualité des données

Rapprocher site ↔ ERP via la table de liaison (LEFT/INNER JOIN selon besoin).

Diagnostiquer ≥ 8 erreurs (exemples) :

Saisie : espaces/majuscules/minuscules, SKU incohérents, accents.

Type : prix en texte, quantités en float, dates en string.

Calcul : CA produit ≠ prix * quantité ; marges négatives inattendues.

Jointure : clés manquantes, clés non uniques, références orphelines.

Qualité : prix = 0, stock négatif, dupliqués exacts/approx.

Corriger & formaliser : trimming, casting, dédup, imputation raisonnée, mapping de référence, règles de validation.

Journaliser : avant/après, volume de corrections, règles appliquées, exceptions.

📊 Phase 2 — Analyses pour le CODIR

Chiffre d’affaires :

par produit ;

total général.

Tops références & 20/80 : courbe de Pareto (cumul CA vs produits), top N par CA/volume.

Anomalies de prix :

Z‑score (µ±3σ) ou IQR (Q1−1,5×IQR ; Q3+1,5×IQR) ;

visuel boxplot ;

conclusion : « erreurs de prix » vs « mix produit haut de gamme ».

Stock & marge :

taux de marge = (prix_vente_HT − prix_achat_HT) / prix_vente_HT ;

rotation = ventes / stock_moyen ;

mois de stock = stock_actuel / ventes_mensuelles.

Corrélations (quantitatives) : prix, prix d’achat, stock, ventes, prix HT, taux de marge… (matrice Pearson + heatmap).

📚 Ressources

PJ : données d’octobre, modèle de présentation, notebook de départ.

Références : Rappels EDA, outliers (Z‑score & IQR), règles RGPD (minimisation, anonymisation, traçabilité).

👤 Auteur & licence

Auteur : David Fernandes — David.Fernandes.data@gmail.com

Licence : CC BY‑NC‑SA 4.0
