# SaaS multi-tenant : jalon 1

Déploiement d'un cluster Spark et analyses batch de commandes de livraison (parties 1 à 3), réalisés dans le cadre du module Écosystème Big Data 2 (EMSI, 2026/2027).

**Binôme :** Mohamed Ait kajate et Yasser El Yemni

| Partie | Contenu | Code |
|---|---|---|
| 1. Cluster | Spark standalone (1 Master, 2 Workers), Kafka, MinIO, JupyterLab et History Server sous Docker Compose | [`part1_cluster.py`](jalon-1/src/part1_cluster.py) |
| 2. RDD | Chiffre d'affaires et panier moyen par marché, top 5 des restaurants, lineage | [`part2_rdd.py`](jalon-1/src/part2_rdd.py) |
| 3. DataFrames et SQL | Jointure broadcast, comparaison UDF / expression native, mesures RDD / DataFrame / SQL, écriture Parquet partitionnée | [`part3_sql.py`](jalon-1/src/part3_sql.py) |

Le [rapport (PDF)](jalon-1/report/rapport-jalon1.pdf) détaille la démarche et les résultats.

## Lancement

Prérequis : Windows avec PowerShell, Docker Desktop démarré et un accès Internet au premier lancement.

```powershell
.\jalon-1\run.ps1 -Build
```

Le script crée un fichier `jalon-1/.env` avec des secrets aléatoires s'il n'existe pas, construit les images, démarre les services, prépare les données, puis exécute les trois parties, la validation et la collecte des preuves. Retirer `-Build` une fois les images construites.

Pour arrêter les services en conservant les données :

```powershell
docker compose --project-directory jalon-1 down
```

## Interfaces

| Service | Adresse |
|---|---|
| Spark Master | http://localhost:8080 |
| Spark History Server | http://localhost:18080 |
| JupyterLab | http://localhost:8888/lab |
| Console MinIO | http://localhost:9001 |

Le jeton JupyterLab et les identifiants MinIO se trouvent dans `jalon-1/.env`, qui n'est pas versionné.

## Données

Le projet utilise [DoorDash ETA Prediction, version 1](https://www.kaggle.com/datasets/dharun4772/doordash-eta-prediction) (Kaggle, licence MIT déclarée). Le CSV est téléchargé au lancement et son SHA-256 est vérifié. La préparation produit 50 000 événements, dont 1 000 doublons ajoutés volontairement, pour 200 restaurants.

Les villes sont des marchés anonymisés (`Market-1` à `Market-6`). Les identifiants de clients et de livreurs sont simulés, et les distances sont absentes de la source. Voir [DATASET.md](DATASET.md) pour la correspondance des champs et les limites.

## Résultats

Exécution enregistrée le 14 novembre 2026 :

- 25 004 événements `DELIVERED` pour 688 952,30 USD, doublons inclus.
- Totaux identiques entre RDD, DataFrame, SQL et un calcul Python indépendant de Spark ([validation](jalon-1/results/validation.json)).
- 50 000 lignes écrites puis relues en Parquet dans `s3a://lake/silver/orders_history/`, partitionnées par `city`.

| Calcul | Médiane de 3 mesures (s) |
|---|---|
| RDD | 0,922 |
| DataFrame | 0,575 |
| SQL | 0,759 |
| UDF Python | 0,868 |
| Expression native | 0,592 |

RDD, DataFrame et SQL calculent le chiffre d'affaires par marché ; UDF et expression native calculent les classes de distance. Le volume est faible et tout tourne sur une seule machine : ces durées ne se généralisent pas.

## Organisation de `jalon-1/`

| Dossier | Contenu |
|---|---|
| `src/` | Préparation des données, analyses, validation et collecte des preuves |
| `notebooks/` | [Notebook du jalon](jalon-1/notebooks/jalon1.ipynb) |
| `docker/` | Images Spark et MinIO |
| `data/` | Référentiel des restaurants et manifeste de génération |
| `results/` | Résultats, plan d'exécution, mesures et versions |
| `evidence/` | Captures des interfaces et inventaires |
| `report/` | Rapport en Markdown et PDF |
| `tools/` | Génération du rapport |

## Versions

Spark 3.5.6, Scala 2.12, Python 3.8.10, Hadoop S3A 3.3.4, Kafka 3.9.1, MinIO RELEASE.2025-04-22T22-12-26Z. La liste complète est dans [`versions.json`](jalon-1/results/versions.json).
