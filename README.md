# NDJAMBA_ANDUNE_DERRICK_LAB01 — UPL Mining Data Platform

**LAB-01 : Infrastructure Setup — Configuration & Validation**

| | |
|---|---|
| Étudiant | NDJAMBA ANDUNE Derrick |
| Matricule | 2025020187 |
| Cours | Datawarehouse — Modélisation multidimensionnelle |
| Titulaire | Prof. Dahouda MWAMBA KASONGO |
| Université | Université Protestante de Lubumbashi (UPL) |

## Environnement

- Hôte : PC HP sous Windows (DESKTOP-H4OBTBR), Oracle VirtualBox, SQL Server Express (instance `SQLEXPRESS`) et SSMS.
- Machine virtuelle **Dwh-lab1** : Ubuntu Server 24.04.5 LTS, nom d'hôte `dwh-lab`, utilisateur `derrick`.
- Réseau : carte 1 en NAT (10.0.2.15), carte 2 en réseau privé hôte (`enp0s8`, adresse prévue 192.168.56.10).
- Logiciels : Python 3.11.18, Kedro 1.9.0, Docker 29.1.3, Docker Compose 2.40.3, MinIO, ODBC Driver 18 for SQL Server, PostgreSQL 16.16.

## Contenu du dépôt

```
NDJAMBA_ANDUNE_DERRICK_LAB01/
├── Rapport_LAB01.pdf          rapport technique (sections 2.1 à 2.7)
├── README.md                  ce fichier
├── requirements.txt           bibliothèques Python du projet
├── .env.example               modèle de configuration, sans aucun secret
├── .gitignore                 exclut .env, .venv*, data/
├── docker-compose.yml         service MinIO (ports 9000 et 9001)
├── .vscode/settings.json      réglages de l'éditeur (fichiers .sql en mode SQL)
├── Scripts/
│   ├── test_minio.py          vérifie les buckets upl-bronze, upl-silver, upl-gold
│   └── test_sqlserver.py      teste la connexion à UPL_DWH avec le login upl_etl
├── SQL/
│   └── 01_create_upl_dwh_and_upl_etl.sql   crée la base UPL_DWH et le login upl_etl
└── Screenshots/               captures utilisées dans le rapport (figures 1 à 24)
```

## État d'avancement

| Composant | État |
|---|---|
| Ubuntu Server 24.04.5, disque étendu à 57 Go | Terminé |
| Python 3.11.18 et environnement virtuel | Terminé |
| Kedro 1.9.0 et projet initialisé | Terminé |
| Docker, MinIO et buckets Bronze / Silver / Gold | Terminé |
| Cartes réseau VirtualBox (NAT + réseau privé hôte) | Terminé |
| Pilote ODBC Driver 18 et pyodbc | Terminé |
| Adresse fixe 192.168.56.10 sur enp0s8 (netplan) | À corriger |
| SQL Server : port 1433, authentification mixte, pare-feu  commande |manquant
| Base UPL_DWH et login upl_etl  (script prêt dans SQL/) |difficulté
| Tests `nc -zv 192.168.56.1 1433` et `python Scripts/test_sqlserver.py` |connexion 

## Utilisation

```bash
cp .env.example .env              # puis renseigner les valeurs dans .env (jamais publié)
docker compose up -d              # démarre MinIO
python3.11 -m venv .venv_lab
source .venv_lab/bin/activate
pip install -r requirements.txt
python Scripts/test_minio.py
python Scripts/test_sqlserver.py
```

## Sécurité

Aucun mot de passe, jeton ou secret ne figure dans ce dépôt, dans le rapport ou dans les captures. Le fichier `.env` réel reste sur le serveur ; seul `.env.example` est publié.
