# Власний RustDesk + генератор брендованих клієнтів (VPS)

Сервер RustDesk (hbbs/hbbr) і RDGen на одному VPS. Лише для власного використання.

## 0. DNS

Два A-записи на IP VPS:

- `rustdesk.dserver.kyiv.ua` — сервер RustDesk
- `rdgen.dserver.kyiv.ua` — вебформа генератора

## 1. GitHub (один раз)

1. Форк `MarshallSS/rdgen` — вже є.
2. https://github.com/MarshallSS/rdgen/actions → **Enable Actions** (якщо просить).
3. Токен: https://github.com/settings/personal-access-tokens/new
   - Repository access: **Only select repositories** → `rdgen`
   - Permissions: **Actions** = Read and write, **Workflows** = Read and write
4. Settings → Secrets and variables → Actions → **New repository secret**:
   - `GENURL` = `https://rdgen.dserver.kyiv.ua`
   - `ZIP_PASSWORD` = довгий випадковий рядок
     (`python3 -c 'import secrets; print(secrets.token_hex(50))'`)

## 2. VPS

```bash
sudo mkdir -p /opt/rustdesk && cd /opt/rustdesk
sudo git clone https://github.com/MarshallSS/rdgen.git src
sudo cp src/deploy/docker-compose.yml src/deploy/.env.example .
sudo cp .env.example .env && sudo nano .env     # GHBEARER, RDGEN_SECRET_KEY, ZIP_PASSWORD
sudo docker compose up -d
```

Фаєрвол (ufw):

```bash
sudo ufw allow 21115:21119/tcp
sudo ufw allow 21116/udp
```

Ключ сервера (знадобиться для клієнта):

```bash
cat /opt/rustdesk/rustdesk-data/id_ed25519.pub
```

## 3. Reverse proxy для RDGen (nginx)

```bash
sudo cp /opt/rustdesk/src/deploy/nginx-rdgen.conf /etc/nginx/sites-available/rdgen
sudo ln -s /etc/nginx/sites-available/rdgen /etc/nginx/sites-enabled/
sudo apt install -y apache2-utils
sudo htpasswd -c /etc/nginx/.rdgen_htpasswd admin
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d rdgen.dserver.kyiv.ua
```

Форма закрита паролем, бо RDGen не має власного входу, а кожна збірка
витрачає ваш GitHub-токен. Відкриті лише адреси, на які стукають збірки з GitHub Actions.

Якщо на VPS замість nginx стоїть Caddy/Traefik — логіка та сама:
`127.0.0.1:8000`, basic auth на все, крім
`/updategh /save_custom_client /get_png /get_zip /cleanzip`.

## 4. Генерація клієнта

Відкрити https://rdgen.dserver.kyiv.ua і заповнити:

- **Name / Logo / Icon** — назва програми, логотип і іконка (PNG)
- **Host** — `rustdesk.dserver.kyiv.ua`
- **Key** — вміст `id_ed25519.pub`
- платформи: Windows, Android, Linux…

Збірка ~30–45 хв, хід видно на сторінці та в GitHub → Actions.

## Оновлення

- RDGen: на GitHub у форку **Sync fork**, на VPS `docker compose pull && docker compose up -d`.
- Нова версія клієнта — просто згенерувати ще раз.
