# commandes-spark

Étude de cas PySpark : ventes et livraisons d'une entreprise de e-commerce qui livre en Île-de-France avec sa propre flotte.
Le notebook [`notebooks/exercice_livraisons.ipynb`](notebooks/exercice_livraisons.ipynb) contient l'énoncé et les réponses :

1. Chargement (schémas explicites, lecture de toutes les traces GPS)
2. Vérification de la donnée (journal des événements)
3. Lignes de commande et montants
4. Détection des entrepôts à partir des traces GPS
5. Découpage des tournées en livraisons, rattachement des signatures et des échecs
6. Distances parcourues
7. Ventes (CA, paniers, tops)
8. Qualité de service (délais, tentatives, motifs d'échec)
9. Table `clients`
10. Data visualisation (heatmaps, carte choroplèthe, treemap)
11. Sauvegarde Parquet et modélisation de collections MongoDB

## Lancer l'environnement

Prérequis : Docker et Docker Compose.

```bash
docker compose up -d --build
```

| Adresse | Service |
|---|---|
| http://localhost:8888 | JupyterLab (notebooks dans `notebooks/`) |
| http://localhost:8080 | Master Spark |
| http://localhost:4040 | Spark UI de la session ouverte |
| http://localhost:18080 | Spark History |
| `mongodb://mongo:27017` | MongoDB (depuis les conteneurs) |

Arrêt : `docker compose down` (ajouter `-v` pour supprimer aussi le volume MongoDB).

## Arborescence

```
conf/        configuration Spark (spark-defaults.conf, log4j2.properties), montée dans tous les conteneurs
data/        données d'entrée (montées en lecture seule dans /work/data)
docker/      image Spark 3.5.7 + Python (pandas, JupyterLab, matplotlib, seaborn, plotly, pymongo)
events/      journaux d'événements Spark (Spark History) — non versionnés
notebooks/   le notebook de l'étude de cas
resultats/   sorties du notebook (Parquet, treemap HTML) — non versionnées
```

## Données

| Fichier | Contenu |
|---|---|
| `data/produits.csv` | catalogue : `produit_id, nom, categorie, sous_categorie, prix, poids_kg` |
| `data/commandes.csv` | journal des commandes, un événement par ligne : `commande_id, client_id, horodatage, evenement, livreur_id, detail` |
| `data/vehicules/<vehicule>/<AAAA-MM>.csv` | trace GPS de chaque véhicule, un point par minute |
| `data/communes.csv` / `data/communes.geojson` | centres et contours des communes de Paris et de la petite couronne |
