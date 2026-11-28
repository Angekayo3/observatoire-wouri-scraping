# observatoire-wouri-scraping
Projet d'automatisation de la collecte de données, d'audit du catalogue, de rapprochement de factures et de veille de vulnérabilités (CVE / CERT-FR) pour le Système d'Information de la Librairie Wouri.

---

## 📌 Présentation du Projet

Ce projet s'inscrit dans le cadre du TP individuel (*Année Universitaire 2026-2027 - M1 KEYCE*).  
Il consiste à concevoir un observatoire quotidien automatisé à l'aide de scripts Python éthiques, résilients et conformes aux exigences techniques et légales (notamment la **Loi n° 2024/017** sur la protection des données personnelles).

### Objectifs par mission :
- **Mission 1 : Cadrage & Socle technique** — Cartographie des sources, client HTTP conforme avec gestion du rate limiting (`HTTP 429`), extraction/sauvegarde des jetons de contrôle (`controles`), et schémas **Pydantic** (CERT-FR & Wouri).
- **Mission 2 : Scraper de Catalogue** — Parcours des 20 pages du catalogue (400 livres), extraction JSON-LD / HTML, validation Pydantic et export simultané JSONL / SQLite.
- **Mission 3 : Espace Client & Inventaire DSI** — Automatisation de l'authentification via **Playwright**, parsing de factures PDF et capture des logs d'accès.
- **Mission 4 : Rapprochement & Rapport** — Audit d'écart de prix, analyse des composants obsolètes/CVE et génération du rapport quotidien.

---

##  Architecture du Projet

```text
├── .env                  # Secrets & identifiants (NON suivi par Git)
├── .env.example          # Modèle de configuration pour l'environnement
├── .gitignore            # Exclusions Git (secrets, venv, DB, logs)
├── config.py             # Chargement des variables d'environnement
├── database.py           # Gestion SQLite & table 'controles'
├── models.py             # Modèles Pydantic de validation (Wouri, CERT-FR, CVE)
├── http_client.py        # Client HTTP avec User-Agent, gestion HTTP 429 & jetons
├── mission1_cadrage.py   # Script de cadrage et test d'extraction CERT-FR
└── README.md             # Documentation du projet
