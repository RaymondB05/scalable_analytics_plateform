# Scalable Analytics Platform

Ce projet est une plateforme d'analytics multi-couches pour la gestion de données historiques et de flux temps réel, avec ingestion batch/streaming, stockage S3/MinIO, et modélisation Data Warehouse.

## Structure du projet
- `jobs/` : scripts Spark (batch, transform, streaming)
- `kafka/` : scripts Kafka (producteur, consumer)
- `warehouse/` : DDL SQL (modèle étoile)
- `docs/` : documentation (optimisations, gouvernance)
- `data/` : données locales (raw, bronze, silver, gold)
- `architecture/` : diagrammes d'architecture
- `.github/workflows/` : CI/CD

## Lancement rapide
1. Cloner le repo
2. Lancer `docker-compose up` pour démarrer Kafka, MinIO, Postgres
3. Exécuter les scripts Spark et Kafka selon les instructions

Voir la documentation pour plus de détails.