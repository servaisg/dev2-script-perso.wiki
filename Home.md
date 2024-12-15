# Automatisation d’un système de gestion d’inventaire
## Contexte
Une entreprise locale vous fournit des fichiers CSV contenant des informations sur ses stocks (nom du produit, quantité, prix unitaire, catégorie, ...). Chaque fichier correspond à une catégorie ou un département. Elle souhaite :

* Consolider ces fichiers en une base unique.
* Rechercher des informations rapidement (par produit, catégorie, prix, etc.).
* Générer un rapport récapitulatif exportable.

La mission est de développer une solution (en ligne de commande uniquement) qui répond à ces besoins.

## Fonctionnalités

### Importation et Consolidation des Données

* Importer des fichiers CSV au format UTF-8 avec un séparateur `;`, en vérifiant la présence des colonnes obligatoires (nom du produit, quantité, prix, catégorie).
* Créer une base de données SQLite pour stocker les données consolidées, avec un index sur le nom du produit pour des recherches rapides.

### Recherche et Analyse

* Rechercher un produit par son nom exact ou par mot-clé, avec un temps de réponse inférieur à 2 secondes.
* Générer un rapport CSV contenant le nom du produit, la quantité en stock, le prix unitaire et la catégorie, trié par catégorie.
* Identifier les produits à faible stock : Identifier les produits dont la quantité est inférieure à un seuil défini (par exemple, 10 unités) et générer un rapport hebdomadaire.

### Mise à jour et Gestion de l'Inventaire

* Mettre à jour les quantités : Modifier la quantité d'un produit en stock, avec un historique des modifications pour des raisons d'audit.
* Ajouter un nouveau produit : Ajouter un nouveau produit à la base de données, en vérifiant que toutes les informations obligatoires sont fournies.
* Supprimer un produit : Supprimer un produit de la base de données, uniquement si aucune commande en cours ne le concerne.

### Interface Utilisateur

* Fournir une interface en ligne de commande intuitive avec une aide contextuelle pour chaque commande.
* Permettre d'exporter les données de la base de données dans différents formats (CSV, JSON, Excel).

### Sécurité et Maintenance

* Effectuer une sauvegarde quotidienne de la base de données.
* Enregistrer toutes les actions de l'utilisateur (import, export, modifications) dans un fichier journal.

**Exemple de commandes en ligne de commande:**

* `import_csv ventes_janvier.csv`
* `search produit_x`
* `update_quantity produit_y 50`
* `report_low_stock`

