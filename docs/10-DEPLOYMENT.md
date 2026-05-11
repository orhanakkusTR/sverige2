# 10 — Deployment

DigitalOcean üzerinde production deployment. Docker tabanlı, Caddy reverse proxy ile.

## Mimari

```
┌────────────────────────────────────────────────┐
│  DigitalOcean Droplet (Stockholm)               │
│  4 GB RAM / 2 vCPU / 80 GB SSD — $24/ay        │
│  Ubuntu 24.04 LTS                              │
│                                                 │
│  ┌─────────┐    ┌─────────────────┐            │
│  │  Caddy  │───▶│  Next.js app    │            │
│  │  :443   │    │  :3000          │            │
│  └─────────┘    └─────────────────┘            │
└────────────────────────────────────────────────┘
              │
              ▼
┌────────────────────────────────┐
│  DO Managed PostgreSQL          │
│  Stockholm, 1 GB / 1 vCPU       │
│  $15/ay                         │
└────────────────────────────────┘
              │
              ▼
┌────────────────────────────────┐
│  DO Spaces (S3 uyumlu)          │
│  $5/ay — 250GB storage          │
│  Görseller, backup              │
└────────────────────────────────┘

Toplam: ~$44/ay ≈ 480 SEK/ay
```

## Adım 1: DigitalOcean Kaynaklar

### Droplet
1. Create → Droplets
2. Region: **Stockholm**
3. Image: Ubuntu 24.04 LTS
4. Plan: Basic, Regular SSD, 4 GB / 2 vCPU ($24/ay)
5. SSH key ekle
6. Hostname: `medborgarskap-prod-01`
7. Backups: ✓ ($4.80/ay)

### Managed PostgreSQL
1. Create → Databases → PostgreSQL 16
2. Region: Stockholm
3. Plan: Basic, 1 GB / 1 vCPU ($15/ay)
4. DB adı: `medborgarskap_prod`
5. Trusted sources: Droplet IP

### Spaces
1. Create → Spaces
2. Region: Stockholm
3. CDN aktif
4. İsim: `medborgarskap-content`
5. Access Key oluştur

### Domain (Cloudflare veya DO DNS)
- A: `@` → Droplet IP
- A: `www` → Droplet IP
- CNAME: `cdn` → Spaces CDN endpoint

## Adım 2: Sunucu Kurulumu

```bash
ssh root@<DROPLET_IP>

apt update && apt upgrade -y
apt install -y curl git ufw fail2ban

# Güvenlik duvarı
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable

# Non-root user
adduser deploy
usermod -aG sudo deploy
rsync -av --chown=deploy:deploy ~/.ssh /home/deploy/

# Root login devre dışı
# /etc/ssh/sshd_config:
#   PermitRootLogin no
#   PasswordAuthentication no
systemctl restart ssh

# Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker deploy

# Docker compose
sudo curl -SL "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64" \
  -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

## Adım 3: Proje Dosyaları

### Dockerfile

```dockerfile
FROM node:20-alpine AS base

FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npx prisma generate
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma

USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

CMD ["node", "server.js"]
```

`next.config.ts`: `output: "standalone"` aktif.

### docker-compose.prod.yml

```yaml
version: "3.9"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: medborgarskap:latest
    container_name: medborgarskap-app
    restart: unless-stopped
    environment:
      NODE_ENV: production
      DATABASE_URL: ${DATABASE_URL}
      NEXTAUTH_URL: ${NEXTAUTH_URL}
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
      STRIPE_PUBLISHABLE_KEY: ${STRIPE_PUBLISHABLE_KEY}
      STRIPE_WEBHOOK_SECRET: ${STRIPE_WEBHOOK_SECRET}
      RESEND_API_KEY: ${RESEND_API_KEY}
      SPACES_KEY: ${SPACES_KEY}
      SPACES_SECRET: ${SPACES_SECRET}
      SPACES_BUCKET: ${SPACES_BUCKET}
      SPACES_REGION: ${SPACES_REGION}
      SENTRY_DSN: ${SENTRY_DSN}
    ports:
      - "127.0.0.1:3000:3000"
    networks:
      - web

  caddy:
    image: caddy:2-alpine
    container_name: medborgarskap-caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - web

networks:
  web:

volumes:
  caddy_data:
  caddy_config:
```

### Caddyfile

```
medborgarskapsprov.se, www.medborgarskapsprov.se {
    redir https://medborgarskapsprov.se{uri} permanent

    reverse_proxy app:3000 {
        header_up Host {host}
        header_up X-Real-IP {remote}
        header_up X-Forwarded-For {remote}
        header_up X-Forwarded-Proto {scheme}
    }

    encode gzip zstd

    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        Permissions-Policy "camera=(), microphone=(), geolocation=()"
    }

    log {
        output file /var/log/caddy/access.log
        format json
    }
}
```

### .env.production

```env
DATABASE_URL=postgresql://doadmin:PASSWORD@db-host.db.ondigitalocean.com:25060/medborgarskap_prod?sslmode=require

NEXTAUTH_URL=https://medborgarskapsprov.se
NEXTAUTH_SECRET=<openssl rand -base64 32>

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

RESEND_API_KEY=re_...

SPACES_KEY=...
SPACES_SECRET=...
SPACES_BUCKET=medborgarskap-content
SPACES_REGION=fra1

SENTRY_DSN=https://...@sentry.io/...
SITE_URL=https://medborgarskapsprov.se
```

> **Önemli:** `.env.production` **GIT'E GİRMEZ**. Sunucuda manuel oluştur.

## Adım 4: İlk Deployment

```bash
cd /home/deploy
git clone <repo-url> medborgarskap
cd medborgarskap

nano .env.production  # Yukarıdaki içerikle

docker-compose -f docker-compose.prod.yml --env-file .env.production up -d --build

# Migration
docker-compose -f docker-compose.prod.yml exec app npx prisma migrate deploy

# Seed (sadece ilk kez)
docker-compose -f docker-compose.prod.yml exec app npm run seed
```

## Adım 5: SSL ve Domain

Caddy otomatik SSL alır (Let's Encrypt). DNS A record doğruysa:

```bash
curl -I https://medborgarskapsprov.se
# HTTP/2 200
```

## Adım 6: Stripe Webhook

1. Stripe Dashboard → Webhooks → Add endpoint
2. URL: `https://medborgarskapsprov.se/api/webhooks/stripe`
3. Events: `checkout.session.completed`, `charge.refunded`
4. Signing secret → `.env.production` güncelle
5. Restart:
```bash
docker-compose -f docker-compose.prod.yml --env-file .env.production up -d
```

## Güncelleme Akışı

### V1 — Manuel

```bash
# Yerelden
git push origin main

# Sunucuda
ssh deploy@server
cd /home/deploy/medborgarskap
git pull
docker-compose -f docker-compose.prod.yml --env-file .env.production up -d --build
docker-compose -f docker-compose.prod.yml exec app npx prisma migrate deploy
```

### Deploy Script

`scripts/deploy.sh`:

```bash
#!/bin/bash
set -e

echo "🚀 Pulling latest code..."
git pull

echo "🔨 Building containers..."
docker-compose -f docker-compose.prod.yml --env-file .env.production build

echo "🗃️  Running migrations..."
docker-compose -f docker-compose.prod.yml --env-file .env.production run --rm app npx prisma migrate deploy

echo "♻️  Restarting services..."
docker-compose -f docker-compose.prod.yml --env-file .env.production up -d

echo "🧹 Cleaning old images..."
docker image prune -f

echo "✅ Deploy complete!"
```

### V1.1 — GitHub Actions

`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: deploy
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /home/deploy/medborgarskap
            ./scripts/deploy.sh
```

## Backup

### Veritabanı

DO Managed PostgreSQL otomatik günlük backup (7 gün retention).

Haftalık manuel dump (uzun arşiv):

```bash
# crontab -e
0 3 * * 0 /home/deploy/scripts/db-backup.sh
```

`scripts/db-backup.sh`:

```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
BACKUP_FILE="/tmp/medborgarskap-${DATE}.sql.gz"

docker run --rm postgres:16 pg_dump "$DATABASE_URL" | gzip > "$BACKUP_FILE"

aws s3 cp "$BACKUP_FILE" "s3://medborgarskap-backups/db/" \
  --endpoint-url https://fra1.digitaloceanspaces.com

rm "$BACKUP_FILE"
```

### Spaces (görseller)

Versioning aktif et — yanlışlıkla silme koruması.

## Monitoring

### Sentry
- Frontend + backend hataları
- `@sentry/nextjs` paketi
- DSN env'e

### Uptime
- DigitalOcean Uptime (ücretsiz, 5 dk)
- Email alert: `support@medborgarskapsprov.se`

### Plausible
- Cloud: 9 USD/ay
- Veya self-hosted

### Logs
- Docker: `docker logs medborgarskap-app -f`
- Caddy: `/var/log/caddy/access.log`
- V1.1: Loki + Grafana

## Performans

### Next.js
- ISR revalidation
- `output: "standalone"` aktif
- Image optimization on

### PostgreSQL
- Connection pooling (PgBouncer)
- Slow query log: > 1 saniye

### Caddy
- Brotli + gzip
- Static asset cache: 1 yıl

## Yük Testi (Pre-launch)

```bash
k6 run --vus 50 --duration 30s loadtest.js
```

50 eşzamanlı kullanıcı. Hedef: < 500ms p95 response time.

## Felaket Senaryoları

### DB gitti
1. DO Managed PostgreSQL → Restore from backup
2. Yeni instance veya mevcut'a restore
3. App env güncelle, restart

### Droplet gitti
1. Yeni Droplet (otomatize edilebilir)
2. Git clone + .env restore
3. `docker-compose up`
4. DNS değişmediyse zaten çalışır

### Spaces gitti
1. Versioning'den restore
2. App değişiklik gerektirmez

## Sonraki Adım

`BUILD-STEPS.md` dosyasını oku → adım adım geliştirme planı.
