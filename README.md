# NoSQL Security Lab — MongoDB

> **Module :** Cybersécurité NoSQL · **Formation :** Ingénierie Cybersécurité 2ème année  
> **Étudiante :** Asma Daoui · **Établissement :** EDIA — UEMF Fès

---

## Contenu du projet

```
project/
│   TP1/
│   TP2/
│   TP3/
│   TP4/
│   screenshots/
├── docs/
│   └── rapport_final.tex       ← Code LaTeX du rapport final
├── docker-compose.yml          ← Environnement reproductible
├── README.md                   ← Ce fichier
└── requirements.txt            
```

---

## Prérequis

| Outil | Version minimale | Usage |
|-------|-----------------|-------|
| Docker | 24+ | Conteneurs MongoDB |
| Docker Compose | 2.20+ | Orchestration |
| mongosh | 2.x | Shell interactif |
| Node.js | 18+ | API séance 4 |
| TeX Live / MiKTeX | 2023+ | Compilation LaTeX |

---

## Démarrage rapide

### 1. Cloner et lancer l'environnement

```bash
# Démarrer MongoDB + API sécurisée
docker compose up -d

# Vérifier que les services sont sains
docker compose ps

# Logs en temps réel
docker compose logs -f
```

### 2. Connexion à MongoDB

```bash
# Via mongosh (admin)
docker exec -it mongo-soc-api mongosh \
  "mongodb://adminSoc:Passw0rd_S3cure!@localhost:27017/admin"

# Vérification
db.runCommand({ ping: 1 })  # → { ok: 1 }
```

### 3. Initialisation de la base soc_lite

```bash
# Copier et exécuter le script de seed
docker cp init-scripts/seed.js mongo-soc-api:/tmp/seed.js
docker exec -it mongo-soc-api mongosh \
  "mongodb://adminSoc:Passw0rd_S3cure!@localhost:27017/admin" \
  /tmp/seed.js
```

### 4. API Node.js

```bash
# Test nominal (API sécurisée sur port 3000)
curl -s -X POST http://localhost:3000/logs/search \
  -H "Content-Type: application/json" \
  -d '{"src_ip":"192.168.1.10"}' | python -m json.tool

# Lancer aussi l'API vulnérable (pour les démos de séance 4)
docker compose --profile vuln up -d api-vuln
```

---

## Structure des bases de données

### Base `noseclab` (Séance 1)

| Collection | Documents | Description |
|-----------|-----------|-------------|
| `security_logs` | 12 | Logs SOC : login, scan, escalade |

### Base `soc_lite` (Séances 2, 3, 4)

| Collection | Documents | Description |
|-----------|-----------|-------------|
| `users` | 4 | Analystes SOC avec rôles |
| `security_logs` | 11+ | Logs temps-réel enrichis |
| `incidents` | 3 | Incidents avec MITRE ATT&CK |
| `ids_alerts` | 5 | Alertes IDS (SID, sensor, action) |

---

## Comptes MongoDB (Séance 3)

| Compte | Base authDB | Rôle | Usage |
|--------|-------------|------|-------|
| `adminSoc` | `admin` | `root` | Administration uniquement |
| `soc_app` | `soc_lite` | `readWrite` | Application de collecte |
| `soc_analyst_ro` | `soc_lite` | `read` | Analyste lecture seule |
| `soc_manager` | `soc_lite` | `incidentManager` (custom) | Gestion incidents |

---

## Endpoints API (Séance 4)

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `POST` | `/auth/login` | Authentification (vulnérable / sécurisée) |
| `POST` | `/logs/search` | Recherche de logs par IP |
| `POST` | `/users/update-email` | Mise à jour email (test Mass Assignment) |

---

## Compiler le rapport LaTeX

```bash
cd docs/

# Compilation complète (2 passes pour la TOC)
pdflatex rapport_final.tex
pdflatex rapport_final.tex

# Avec latexmk (automatique)
latexmk -pdf rapport_final.tex

# Nettoyer les fichiers auxiliaires
latexmk -c
```

## Nettoyage

```bash
# Arrêter et supprimer les conteneurs
docker compose down

# Supprimer aussi les volumes (EFFACE LES DONNÉES)
docker compose down -v

# Suppression complète
docker system prune --volumes
```

---

## Références

- [Documentation MongoDB 7](https://www.mongodb.com/docs/v7.0/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [CWE-943 : NoSQL Injection](https://cwe.mitre.org/data/definitions/943.html)
- [OWASP NoSQL Injection](https://owasp.org/www-project-web-security-testing-guide/)
