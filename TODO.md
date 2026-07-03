# 📋 T-Platform - Projektni načrt

## 🎯 Glavni cilji

### Faza 1: Osnovna infrastruktura ✅ (V TEKU)
- [x] Izbira tehnologij in arhitekture
- [x] Načrtovanje integracij med sistemi
- [x] Priprava Proxmox VM z Dockerjem
- [x] Ustvarjanje GitHub repozitorija
- [x] Kloniranje repota na VM
- [x] Ustvarjanje strukture direktorijev
- [x] Namestitev Nextcloud (Docker)
- [ ] Nakup domene in hostinga
- [ ] Konfiguracija firewall in varnosti
- [ ] Testiranje Nextcloud funkcionalnosti

### Faza 2: Nextcloud - AI in napredne funkcije 📁
- [ ] Konfiguracija Redis caching
- [ ] Namestitev AI modulov (Context Chat, OCR, povzemanje)
- [ ] Namestitev lokalnega LLM (Ollama) ali konfiguracija zunanjega API
- [ ] Testiranje AI funkcionalnosti
- [ ] Dokumentacija Nextcloud setupa

### Faza 3: WordPress + WooCommerce 🛒
- [ ] Namestitev WordPress (Docker)
- [ ] Konfiguracija podatkovne baze (MariaDB)
- [ ] Izbira in namestitev teme
- [ ] Namestitev WooCommerce vtičnika
- [ ] Konfiguracija trgovine (kategorije, izdelki, DDV)
- [ ] Plačilni gatewayi (Stripe, PayPal, bančno nakazilo)
- [ ] Konfiguracija dostave (Pošta Slovenije, DPD, GLS)
- [ ] SEO optimizacija (Yoast SEO ali Rank Math)
- [ ] Varnostne nastavitve (Wordfence)
- [ ] Testiranje nakupovalnega procesa

### Faza 4: Zammad (Helpdesk) 🎧
- [ ] Namestitev Zammad (Docker Compose)
- [ ] Konfiguracija PostgreSQL baze
- [ ] Namestitev in konfiguracija Elasticsearch
- [ ] Nastavitev e-mail integracije (IMAP/SMTP)
- [ ] Konfiguracija uporabnikov in agentov
- [ ] Ustvarjanje baz znanja (FAQ, navodila)
- [ ] Konfiguracija live chat na spletni strani
- [ ] Nastavitev avtomatizacij (SLA, eskalacije)
- [ ] Konfiguracija AI integracije (OpenAI ali lokalni LLM)
- [ ] Testiranje helpdesk funkcionalnosti

### Faza 5: Integracije med sistemi 🔗
- [ ] Nextcloud ↔ Zammad (API povezava, shranjevanje konverzacij)
- [ ] WooCommerce ↔ Nextcloud (shranjevanje računov, sinhronizacija slik)
- [ ] WooCommerce ↔ Zammad (povezava naročil s tiketi)
- [ ] WordPress ↔ Zammad (live chat, kontaktni obrazci)
- [ ] Testiranje vseh integracij

### Faza 6: AI avtomatizacije 🤖
- [ ] AI chatbot za podporo strankam
- [ ] AI obdelava dokumentov (povzemanje, OCR, tagiranje)
- [ ] AI za trgovino (opisi izdelkov, predlogi)
- [ ] Testiranje in optimizacija AI modelov

### Faza 7: Varnost in backup 🔒
- [ ] SSL certifikati (Let's Encrypt)
- [ ] Firewall konfiguracija (UFW)
- [ ] Fail2Ban za zaščito pred brute-force
- [ ] 2FA za vse administrativne dostope
- [ ] Avtomatski backup baz podatkov in datotek
- [ ] Testiranje obnovitve iz backupa
- [ ] Monitoring (Uptime Kuma)

### Faza 8: Optimizacija in performance ⚡
- [ ] Nextcloud optimizacija (Redis, OPcache)
- [ ] WordPress optimizacija (caching, CDN)
- [ ] Zammad optimizacija (Elasticsearch tuning)
- [ ] Load testing

### Faza 9: Dokumentacija in training 📚
- [ ] Uporabniška dokumentacija
- [ ] Administratorska dokumentacija
- [ ] Razvojna dokumentacija (API, custom moduli)

### Faza 10: Lansiranje 🚀
- [ ] Končno testiranje
- [ ] Domain DNS konfiguracija
- [ ] Go-live!
- [ ] Monitoring in feedback

## 📅 Časovni načrt

| Faza | Trajanje | Status |
|------|----------|--------|
| Faza 1: Infrastruktura | 1 teden | ✅ V TEKU |
| Faza 2: Nextcloud AI | 1-2 tedna | ⏳ Čaka |
| Faza 3: WordPress + WooCommerce | 2-3 tedne | ⏳ Čaka |
| Faza 4: Zammad | 1-2 tedna | ⏳ Čaka |
| Faza 5: Integracije | 2-3 tedne | ⏳ Čaka |
| Faza 6: AI avtomatizacije | 2-3 tedne | ⏳ Čaka |
| Faza 7: Varnost in backup | 1 teden | ⏳ Čaka |
| Faza 8: Optimizacija | 1-2 tedna | ⏳ Čaka |
| Faza 9: Dokumentacija | 1 teden | ⏳ Čaka |
| Faza 10: Lansiranje | 1 teden | ⏳ Čaka |

**Skupaj:** ~3-4 mesece do popolnega lansiranja

## 🔄 Posodobitve

Zadnja posodobitev: **3. julij 2026**
