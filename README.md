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

 observatoire-wouri/
├── .env                        # Vos secrets réels (EXCLU de Git via .gitignore)
├── .env.example                # Modèle de configuration sans valeurs sensibles (inclus dans Git)
├── .gitignore                  # Exclut .env, fiche.env, .venv/, data/, __pycache__/
├── README.md                   # Documentation d'installation, d'architecture et d'exécution
├── requirements.txt            # Dépendances Python du projet
├── main.py                     # Point d'entrée unique (orchestre la collecte complète de zéro)
│
├── config/
│   └── settings.py             # Chargement du .env, configuration du User-Agent, délais et URLs
│
├── models/
│   ├── __init__.py
│   ├── catalogue.py            # Modèle Pydantic pour la validation des livres (Mission 2)
│   ├── facture.py              # Modèle Pydantic pour les factures et lignes (Mission 3)
│   └── cert_fr.py              # Modèle Pydantic pour les avis CERT-FR (Volet IA)
│
├── collectors/
│   ├── __init__.py
│   ├── client_http.py          # Session requests avec User-Agent, Crawl-delay et gestion HTTP 429/Retry-After
│   ├── wouri_catalogue.py      # Scraping statique des 20 pages et 400 fiches + JSON-LD (Mission 2)
│   ├── wouri_prive.py          # Connexion Playwright, factures PDF, API inventaire et logs (Mission 3)
│   └── sources_publiques.py    # Collecteurs pour NVD, CERT-FR et endoflife.date (Volets IA/Cyber/ASI)
│
├── storage/
│   ├── __init__.py
│   ├── database.py             # Gestion SQLite (création tables dont controles(chemin, jeton, jour))
│   └── exporters.py            # Exports JSON Lines (.jsonl) et génération du rapport quotidien
│
├── analysis/
│   ├── __init__.py
│   ├── rapprochement.py        # Croisement ISBN factures/catalogue et détection d'écarts (Mission 4)
│   └── cyber_asi.py            # Analyse du log du 3 nov., détection robot, corrélation CVE/EOL
│
├── data/                       # Données générées à l'exécution (exclues ou gérées selon livrables)
│   ├── observatoire.db         # Base SQLite (contenant la table controles)
│   ├── factures_pdf/           # Factures PDF téléchargées
│   ├── logs_wouri/             # Journaux téléchargés (3 novembre et accès personnels)
│   └── exports/                # Fichiers .jsonl et rapport_quotidien.md / .pdf
│
└── docs/
    ├── rapport_final.md        # Rapport écrit (Mission 1 + réponses aux 8 questions)
    ├── carnet_de_bord.md       # Suivi des erreurs rencontrées et solutions apportées
    └── declaration_ia.md       # Journal d'utilisation des outils d'IA
