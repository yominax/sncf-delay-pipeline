# 🚆 SNCF Delay Data Pipeline

Projet de data engineering complet pour le traitement, l’analyse et la visualisation des retards et incidents SNCF.  
Réalisé avec Airflow, Databricks, Delta Lake, dbt, Power BI/Fabric.

## Objectifs
- Ingestion automatisée des données SNCF
- Nettoyage & enrichissement (Spark)
- Modélisation analytique (dbt)
- Dashboard d’analyse des retards

## Stack utilisée
- Apache Airflow
- Databricks / Spark
- Delta Lake
- dbt
- Power BI ou Fabric

## Structure du repo
sncf-delay-pipeline/
├── dags/               # Pipelines Airflow
├── data/
│   ├── raw/            # Données brutes (CSV)
│   ├── bronze/         # Données ingérées
│   ├── silver/         # Données nettoyées
│   └── gold/           # Données prêtes pour BI
├── notebooks/          # Notebooks Databricks ou Spark
├── dbt/                # Projet dbt
├── docs/               # Documentation, diagrammes
├── tests/              # Tests de qualité
└── README.md
