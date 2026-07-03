# 🚀 T-Platform - Navodila za namestitev

## Predpogoji

### Strežnik
- **OS:** Debian 12 (Trixie)
- **CPU:** 4+ vCPU
- **RAM:** 16+ GB
- **Disk:** 100+ GB SSD
- **Docker:** 29.x+
- **Docker Compose:** 5.x+

## 1. Namestitev Nextcloud

Ukaz:
cd /opt/t-platform
docker compose up -d nextcloud nextcloud_db

Dostop: http://<IP>:8080

## 2. Namestitev WordPress + WooCommerce

Ukaz:
docker compose up -d wordpress wordpress_db

Dostop: http://<IP>:80

## 3. Namestitev Zammad

Ukaz:
docker compose up -d zammad zammad_db zammad_elasticsearch redis

Dostop: http://<IP>:3000

## 4. Reverse Proxy (Nginx)

Konfiguracija v nginx/conf.d/ za subdomene:
- cloud.t-platform.si → Nextcloud
- www.t-platform.si → WordPress
- support.t-platform.si → Zammad

## 5. SSL certifikati

Ukaz:
apt install certbot -y
certbot --nginx -d cloud.t-platform.si -d www.t-platform.si -d support.t-platform.si

## Troubleshooting

### Preveri loge
docker compose logs -f nextcloud
docker compose logs -f wordpress
docker compose logs -f zammad

### Restart kontejnerjev
docker compose restart

### Popoln reset (POZOR: izbriše vse podatke!)
docker compose down -v
rm -rf nextcloud/* wordpress/* zammad/*
docker compose up -d
