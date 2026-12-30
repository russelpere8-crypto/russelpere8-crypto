# 👋 Bienvenue sur mon profil GitHub !

## 👨‍💻 À propos de moi

Étudiant en 3ᵉ année de cycle ingénieur à **l'ESIGELEC**, je me spécialise progressivement dans le **Data Engineering, le Big Data, le Machine Learning et l'Intelligence Artificielle**.

Je conçois des projets techniques qui couvrent plusieurs dimensions de l'ingénierie logicielle et de la donnée :

- Architecture et orchestration de pipelines ETL/ELT.
- Ingestion, transformation et traitement de données batch et streaming.
- Conception d'entrepôts de données et modélisation dimensionnelle.
- Développement de systèmes de Machine Learning et MLOps.
- Conception d'applications basées sur les LLM, le RAG et les agents IA.
- Industrialisation et conteneurisation de solutions avec Docker.

🎯 **Mon objectif :** trouver une alternance en Data Engineering, Data Engineering orienté IA ou Intelligence Artificielle afin de participer au développement de solutions data concrètes et évolutives.

---

## 🛠️ Technologies & compétences

**Langages**
- Python
- SQL

**Data Engineering & Big Data**
- Apache Kafka
- Apache Spark Structured Streaming
- ETL / ELT
- Apache Airflow
- dbt
- Data Warehousing
- Modélisation dimensionnelle

**Bases de données**
- PostgreSQL
- MySQL
- Qdrant

**Machine Learning & MLOps**
- Scikit-learn
- MLflow
- FastAPI
- Pytest
- GitHub Actions
- Évaluation et optimisation de modèles

**Intelligence Artificielle**
- LLM
- RAG (Retrieval-Augmented Generation)
- Embeddings et recherche vectorielle
- Agents IA et systèmes multi-agents
- Automatisation avec n8n

**Visualisation**
- Power BI
- Deneb / Vega-Lite

**Infrastructure & outils**
- Docker
- Git & GitHub
- Linux
- uv

**Cloud**
- Microsoft Azure — apprentissage en cours

---

## 🚀 Projets réalisés

### 1. ChurnOps — Plateforme MLOps de prédiction du churn

**Python · Scikit-learn · MLflow · FastAPI · Docker · Pytest · GitHub Actions**

Développement d'une solution de Machine Learning industrialisée permettant de prédire le risque de désabonnement des clients.

**Réalisations :**
- Préparation des données et entraînement de plusieurs modèles.
- Comparaison des performances et sélection du modèle final.
- Optimisation du seuil de classification à 0,65 pour trouver un compromis adapté entre précision et détection des clients susceptibles de partir.
- Suivi des expériences et des modèles avec MLflow.
- Exposition des prédictions via une API REST FastAPI.
- Validation des données entrantes avec Pydantic (19 caractéristiques).
- Conteneurisation de l'application avec Docker.
- Tests automatisés avec Pytest et intégration continue avec GitHub Actions.

**Résultats du modèle final :**
- Accuracy : 77,15 %
- Precision : 55,88 %
- Recall : 66,04 %
- F1-score : 60,54 %
- ROC-AUC : 83,21 %

🔗 [Voir mes dépôts GitHub](https://github.com/russelpere8-crypto/ChurnOps)

### 2. PublicSpend Intelligence — Plateforme Data Engineering & Business Intelligence

**Python · PostgreSQL · dbt · Docker · Power BI · Deneb · Vega-Lite**

Conception d'une plateforme analytique consacrée à l'exploration des données de la commande publique française à partir des données ouvertes DECP.

**Réalisations :**
- Exploration et ingestion des données depuis l'API DECP.
- Contrôle de la qualité des données et détection des doublons.
- Nettoyage et préparation des données avec Python.
- Stockage des données dans PostgreSQL.
- Conception d'un entrepôt de données avec tables de faits, dimensions et table de liaison.
- Transformation des données avec dbt.
- Création de marts analytiques pour les acheteurs, fournisseurs, catégories CPV et dépenses annuelles.
- Développement d'un dashboard Power BI composé de visualisations animées avec Deneb et Vega-Lite.
- Analyse des dépenses publiques et comparaison des évolutions entre les années.

**Données utilisées :**
- DECP — Données essentielles de la commande publique.
- [Accéder aux données ouvertes](https://www.data.gouv.fr/datasets/donnees-essentielles-de-la-commande-publique)

🔗 [Voir le projet sur GitHub](https://github.com/russelpere8-crypto/PublicSpend-Intelligence)

### 3. EnergyPulse — Plateforme d'analyse et de prévision énergétique

**Python · Apache Airflow · PostgreSQL · Scikit-learn · Power BI · Docker**

Développement d'une plateforme de traitement et d'analyse des données énergétiques françaises permettant de suivre la consommation électrique et d'identifier des comportements inhabituels.

**Réalisations :**
- Collecte des données énergétiques depuis l'API RTE éCO2mix.
- Orchestration du pipeline de données avec Apache Airflow.
- Stockage et structuration des données dans PostgreSQL.
- Détection d'anomalies avec Machine Learning.
- Développement d'un modèle de prévision de la consommation électrique.
- Évaluation des performances avec MAE et RMSE.
- Création d'un dashboard Power BI avec plusieurs vues analytiques.

**Résultats :**
- 916 observations analysées.
- 28 anomalies détectées.
- MAE : 367,12 MW.
- RMSE : 481,97 MW.

🔗 [Voir le projet sur GitHub](https://github.com/russelpere8-crypto/EnergyPulse)

### 4. RAG Intelligent Documents — Assistant documentaire intelligent

**Python · FastAPI · Streamlit · Qdrant · Gemini · Docker**

Développement d'un système RAG permettant d'interroger des documents et d'obtenir des réponses contextualisées à partir de leur contenu.

**Réalisations :**
- Ingestion et extraction du contenu documentaire.
- Découpage des documents en segments exploitables.
- Génération d'embeddings.
- Indexation et recherche sémantique avec Qdrant.
- Récupération du contexte pertinent avant génération de la réponse.
- Intégration d'un LLM via l'API Gemini.
- Développement d'une API avec FastAPI et d'une interface avec Streamlit.

🔗 [Voir le projet sur GitHub](https://github.com/russelpere8-crypto/RAG-Intelligent-Documents)

### 5. StreamGuard — Pipeline Big Data de détection de fraudes en temps réel

**Python · Apache Kafka · Apache Spark Structured Streaming · PostgreSQL · Docker · Power BI**

Conception d'une architecture Big Data permettant de simuler, transporter et analyser des transactions bancaires en temps réel.

**Réalisations :**
- Génération de transactions synthétiques avec Python et Faker.
- Ingestion des événements via Apache Kafka.
- Traitement en streaming avec Spark Structured Streaming.
- Détection de transactions suspectes à partir de règles métier.
- Persistance des résultats dans PostgreSQL.
- Visualisation des données et des fraudes détectées avec Power BI.

**Résultats de la simulation :**
- 94 transactions générées.
- 33 transactions frauduleuses simulées.
- 32 fraudes détectées.

🔗 [Voir le projet sur GitHub](https://github.com/russelpere8-crypto/StreamGuard)

### 6. Kora Distribution — Système multi-agents de gestion de stock

**Python · n8n · PostgreSQL · Agents IA · Docker**

Développement d'une architecture multi-agents destinée à automatiser les opérations de gestion des stocks d'une entreprise de distribution.

**Réalisations :**
- Conception d'un agent superviseur et de plusieurs agents spécialisés.
- Automatisation de la gestion des stocks.
- Détection des ruptures et anticipation des besoins.
- Préparation des commandes fournisseurs.
- Import de mouvements de stock depuis des fichiers CSV.
- Génération de rapports et suivi des opérations.
- Mise en place d'une validation humaine avant les opérations sensibles.

🔗 [Voir le projet sur GitHub](https://github.com/russelpere8-crypto/kora-distribution-gestion-stock-multi-agents)

### 7. Olist — Retail Data Pipeline

**Python · SQL · MySQL · Power BI · Pytest**

Développement d'un pipeline ETL et d'un entrepôt de données à partir du jeu de données e-commerce Olist.

**Réalisations :**
- Extraction et chargement de données depuis plusieurs fichiers CSV.
- Nettoyage et transformation des données.
- Conception d'une modélisation dimensionnelle.
- Création de tables de faits et de dimensions.
- Construction d'indicateurs commerciaux.
- Développement d'un tableau de bord Power BI interactif.
- Tests automatisés avec Pytest.

🔗 [Voir le projet sur GitHub](https://github.com/russelpere8-crypto/Projet1-Retail-Data-Pipeline)

### 8. Agent coordinateur administratif — Assistant IA

**Python · LLM · Agents IA · n8n · Google Calendar · Gmail · Telegram**

Développement d'un assistant intelligent destiné à coordonner et automatiser certaines tâches administratives.

**Réalisations :**
- Intégration d'un agent IA capable de coordonner plusieurs tâches.
- Connexion à Google Calendar et Gmail.
- Interaction avec l'utilisateur via Telegram.
- Automatisation de workflows.
- Gestion des événements avec confirmation utilisateur.
- Génération d'un briefing quotidien.

🔗 [Retrouver le projet sur GitHub](https://github.com/russelpere8-crypto)

---

## 🏅 Certifications

### 🎓 CS50's Introduction to Programming with Python
**Harvard University — HarvardX**

<badge>Certification obtenue</badge>

Formation consacrée aux fondamentaux et aux concepts avancés de Python, notamment :

- Fonctions, variables et structures de contrôle.
- Exceptions et gestion des erreurs.
- Tests automatisés.
- Programmation orientée objet.
- Expressions régulières.
- Manipulation de fichiers.

**Credential ID :** `1eedb476-7bb2-416e-b95e-366aa87ba9c1`

🏅 [Vérifier mon certificat officiel](https://cs50.harvard.edu/certificates/1eedb476-7bb2-416e-b95e-366aa87ba9c1)

### ☁️ Microsoft Azure Data Fundamentals — DP-900
Préparation en cours.

---

## 📚 Actuellement en apprentissage

- Architecture avancée des systèmes Data Engineering.
- Optimisation des pipelines ETL/ELT.
- Traitement distribué et architectures Big Data.
- Machine Learning et industrialisation des modèles.
- Conception de systèmes RAG et d'agents autonomes.
- Microsoft Azure et services Cloud Data.

---

## 📫 Me contacter

Je suis ouvert aux échanges autour du Data Engineering, du Big Data, du Machine Learning et de l'Intelligence Artificielle, ainsi qu'aux opportunités d'alternance.

- 💻 GitHub : [@russelpere8-crypto](https://github.com/russelpere8-crypto)
- 💼 LinkedIn : [Mon profil LinkedIn](https://www.linkedin.com/)
- ✉️ Mail : [Mon Gmail](https://www.russelpere8@gmail.com/)

---

*Construire, expérimenter, automatiser et transformer les données en solutions concrètes. 🚀*


