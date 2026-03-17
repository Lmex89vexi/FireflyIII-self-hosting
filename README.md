version: '3.8'
services:
  app:
    image: fireflyiii/core:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - TZ=America/Merida
      - APP_KEY=***GENERATE: head -c32 /dev/urandom | tr -dc A-Za-z0-9***
      - APP_URL=https://***TU_DOMINIO***
      - TRUSTED_PROXIES=**
      - SESSION_SECURE_COOKIE=false
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=firefly
      - DB_USERNAME=***CHANGE_ME***
      - DB_PASSWORD=***CHANGE_ME***
    volumes:
      - firefly_upload:/var/www/html/storage/upload
      - firefly_export:/var/www/html/storage/export
    depends_on:
      - db

  db:
    image: mariadb:lts
    restart: unless-stopped
    environment:
      - TZ=America/Merida
      - MYSQL_ROOT_PASSWORD=***CHANGE_ME***
      - MYSQL_DATABASE=firefly
      - MYSQL_USER=***CHANGE_ME***
      - MYSQL_PASSWORD=***CHANGE_ME***
    volumes:
      - firefly_db:/var/lib/mysql

volumes:
  firefly_upload:
  firefly_export:
  firefly_db:



NGNIX PROXY SERVER

location / {
    proxy_pass http://***FIREFLY_IP:8080***;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port 443;
    proxy_hide_header Content-Security-Policy;
    proxy_pass_request_headers on;
    proxy_cookie_path / "/; Secure; HttpOnly; SameSite=None";
    proxy_buffer_size 16k;
    proxy_buffers 32 4k;
    proxy_busy_buffers_size 64k;
    proxy_read_timeout 300s;
    client_max_body_size 64M;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $http_upgrade;
}


# Copia a .env y llena
APP_KEY=GENERATE_NEW_32CHARS
DB_PASSWORD=STRONG_RANDOM
MYSQL_ROOT_PASSWORD=STRONG_RANDOM
MYSQL_PASSWORD=STRONG_RANDOM
APP_URL=https://tu-dominio.com




# 1. Generar APP_KEY (32 chars)
head /dev/urandom | LC_ALL=C tr -dc 'A-Za-z0-9' | head -c 32 ; echo

# 2. Deploy
docker compose up -d
docker compose logs -f app

# 3. Clear cache post-NPM
docker compose exec app php artisan config:clear
docker compose exec app php artisan cache:clear


1. Genera APP_KEY: head /dev/urandom | tr -dc A-Za-z0-9 | head -c32
2. Copia .env.example → .env → llena secrets
3. docker compose up -d
4. NPM: Advanced arriba, Block Exploits OFF
5. https://tu-dominio → setup wizard
6. Abacus iOS: Personal Token desde /profile



