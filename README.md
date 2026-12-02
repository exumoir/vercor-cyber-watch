<div align="center">

# 🛡️ Vercor Cyber Watch

**Scanner DNS open-source pour l'audit de posture email (SPF · DMARC · MX)**

[![CI](https://github.com/TON-USER/vercor-cyber-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/TON-USER/vercor-cyber-watch/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg)](https://fastapi.tiangolo.com)
[![Security Policy](https://img.shields.io/badge/security-policy-red.svg)](SECURITY.md)

[Fonctionnalités](#-fonctionnalités) · [Installation](#-installation) · [Utilisation](#-utilisation) · [Roadmap](#-roadmap) · [Contribuer](CONTRIBUTING.md)

</div>

---

## 🎯 À propos

**Vercor Cyber Watch** est un moteur d'analyse DNS conçu pour auditer la configuration d'authentification email d'un domaine. Il détecte les faiblesses d'SPF, DMARC et MX, calcule un **score de risque expliqué** et fournit des **correctifs copier-coller** prêts à publier chez votre registrar.

### Pourquoi ce projet ?

- **87 %** des échecs de livraison d'emails viennent de mauvaises configurations d'authentification
- Seuls **13 %** des domaines français sont correctement protégés contre le spoofing (DMARC `p=reject`)
- Les outils existants affichent des diagnostics sans action → Vercor livre **le correctif avec le diagnostic**

## ✨ Fonctionnalités

| | Fonctionnalité | Statut |
|---|---|---|
| 🔍 | Résolution MX avec vérification A/AAAA | ✅ v0.2 |
| 📧 | Analyse SPF (présence, mécanisme `all`, doublons) | ✅ v0.2 |
| 🛡️ | Analyse DMARC (politique, alignement, `rua`) | ✅ v0.2 |
| 📊 | Score 0-100 expliqué, avec décomposition des pénalités | ✅ v0.2 |
| 🧑‍💼 | Mode **Dirigeant** / **Analyste** | ✅ v0.2 |
| 🔧 | Recommandations copier-coller | ✅ v0.2 |
| 🔐 | DKIM (sélection de sélecteurs, validation de clés) | 🚧 v0.3 |
| 📜 | Historique des scans (SQLite) | 🚧 v0.4 |
| 🌐 | Threat Intelligence (VirusTotal, AbuseIPDB) | 🚧 v0.5 |
| 🔑 | DNSSEC / MTA-STS / BIMI | 📅 v1.0 |

## 🏗️ Architecture


- **Backend** : FastAPI + Uvicorn
- **Frontend** : Jinja2 + HTMX (swap partiel) + Alpine.js (état réactif) + Tailwind CSS
- **DNS** : dnspython ≥ 2.9.0 (correction CVE-2026-114605)
- **Sécurité** : CSP stricte, rate-limit 20/min, `TrustedHostMiddleware`

## 🚀 Installation

### Prérequis

- Python **3.11+** (obligatoire pour les versions récentes de `dnspython`)
- Linux / macOS / WSL2

### Étapes

```bash
# 1. Cloner
git clone https://github.com/TON-USER/vercor-cyber-watch.git
cd vercor-cyber-watch

# 2. Environnement virtuel
python3 -m venv venv
source venv/bin/activate

# 3. Dépendances
pip install -r requirements.txt
pip install -e ".[dev]"

# 4. Lancer
python run.py
