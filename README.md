# FeedFlow — Docker Edition

Versione containerizzata di FeedFlow. Non richiede PHP, Composer o Node.js installati sul tuo sistema — gira tutto dentro Docker.
## Requisiti
- **Docker Desktop**
- **Git**
### 1. Clona il repository
### 2. Configura il file `.env`

```bash
cp .env.docker.example .env
```
Genera una chiave univoca per la tua installazione:

```bash
docker compose run --rm app php artisan key:generate
```
### 3. Avvia i container

```bash
docker compose up --build
```

> Impiega qualche minuto al primo avvio  
### 4.Database

Apri un **secondo terminale** nella stessa cartella ed esegui:

```bash
docker compose exec app touch storage/database.sqlite
docker compose exec app php artisan migrate --force
docker compose exec app npm run build
```
### 5. Apri il browser

http://localhost:8080


## Versione senza Docker
(https://github.com/nicola98loiodice/social_dashboard)
