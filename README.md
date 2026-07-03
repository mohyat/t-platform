# T-Platform 🚀

Popolnoma self-hosted, open-source poslovna platforma.

## 🎯 Komponente
- 📁 **Nextcloud** – Datoteke, dokumenti, AI obdelava
- 🛒 **WordPress + WooCommerce** – Spletna stran in trgovina
- 🎧 **Zammad** – Helpdesk in uporabniška podpora
- 🤖 **AI Integracije** – Lokalni LLM (Ollama) ali cloud API

Vse teče v Dockerju, 100% self-hosted, odprtokodno.

## 📁 Struktura
/opt/t-platform/
├── docker-compose.yml
├── README.md
├── TODO.md
├── ARCHITECTURE.md
├── INSTALLATION.md
├── nextcloud/
├── wordpress/
├── zammad/
└── nginx/

## 🚀 Hitri zagon
cd /opt/t-platform
docker compose up -d

## 📄 Licenca
AGPLv3 / GPLv2 / GPLv3 (odvisno od komponente)

## 👥 Avtor
- **mohyat**
