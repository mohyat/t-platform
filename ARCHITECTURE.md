# 🏗️ T-Platform - Tehnična arhitektura

## Pregled sistema

T-Platform je sestavljen iz treh glavnih komponent, ki med seboj komunicirajo preko REST API-jev.

## Komponente

### 1. Nextcloud (Zaledni sistem)
- **Namen:** Upravljanje datotek, dokumentov, AI obdelava
- **Tehnologije:** PHP 8.x, MariaDB 10.11, Redis
- **AI funkcionalnosti:** Context Chat (RAG), OCR, povzemanje, generiranje besedila
- **Lokalni LLM:** Ollama
- **Port:** 8080

### 2. WordPress + WooCommerce (Spletna stran in trgovina)
- **Namen:** Javna predstavitev, blog, spletna trgovina
- **Tehnologije:** PHP 8.x, MariaDB 10.11
- **Ključni vtičniki:** WooCommerce, Yoast SEO, Wordfence
- **Port:** 80

### 3. Zammad (Helpdesk)
- **Namen:** Uporabniška podpora, ticketing, chat
- **Tehnologije:** Ruby on Rails, PostgreSQL 15, Elasticsearch 7.x, Redis
- **Funkcionalnosti:** E-mail, live chat, telefonija, AI predlaganje odgovorov
- **Port:** 3000

## Integracije

### Nextcloud ↔ Zammad
- Zammad dostopa do dokumentov v Nextcloudu
- Nextcloud AI obdeluje dokumente za Zammad
- Avtomatsko shranjevanje konverzacij

### WooCommerce ↔ Nextcloud
- Avtomatsko shranjevanje računov v Nextcloud
- Sinhronizacija slik izdelkov

### WooCommerce ↔ Zammad
- Povezava naročil s tiketi
- Avtomatsko ustvarjanje tiketov za reklamacije

### WordPress ↔ Zammad
- Live chat integracija
- Kontaktni obrazci → avtomatski tiketi

## Omrežna arhitektura

Vsi kontejnerji so v istem Docker omrežju (t-platform_default) in komunicirajo preko internih IP naslovov.

- **Nextcloud:** 172.20.0.10
- **Nextcloud DB:** 172.20.0.11
- **WordPress:** 172.20.0.20
- **WordPress DB:** 172.20.0.21
- **Zammad:** 172.20.0.30
- **Zammad DB:** 172.20.0.31
- **Elasticsearch:** 172.20.0.32
- **Redis:** 172.20.0.40
- **Nginx:** 172.20.0.50

## Varnost
- Vsi sistemi za reverse proxy (Nginx)
- Samo HTTPS (SSL/TLS)
- Firewall (samo odprti potrebni porti)
- 2FA za administrativne dostope

## Backup strategija
- **Frekvenca:** Dnevno
- **Hramba:** Lokalno + off-site
- **Retencija:** 30 dni

## Monitoring
- Uptime Kuma za uptime monitoring
- Metrike: CPU, RAM, disk, HTTP response times
- Alerti za nedelovanje sistemov
