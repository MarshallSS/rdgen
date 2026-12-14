# Власний RustDesk + брендований клієнт: Synology + Cloudflare Tunnel

Як у Hospital ERP: усе працює на Synology, назовні виходить через Cloudflare Tunnel.
Прокидати порти на роутері не потрібно.

Схема:

```
клієнт RustDesk ──wss──► rustdesk.dserver.kyiv.ua ─┐
браузер/GitHub ──https─► rdgen.dserver.kyiv.ua ────┤ Cloudflare Tunnel
                                                    ▼
                    Synology: rustdesk-proxy (nginx)
                      :8089  /ws/id → hbbs:21118, /ws/relay → hbbr:21119
                      :8088  → rdgen:8000 (пароль на форму)
```

Тунель пропускає лише HTTP/WebSocket, тому клієнт збирається з опцією
`allow-websocket=Y` і ходить на сервер через 443. Прямих P2P-з'єднань не буде —
весь трафік іде через relay, тож картинка може бути трохи повільнішою, ніж у звичайного RustDesk.

## 1. GitHub (один раз)

1. https://github.com/MarshallSS/rdgen → вкладка **Actions** → зелена кнопка
   **I understand my workflows, go ahead and enable them**.
2. Токен: https://github.com/settings/personal-access-tokens/new
   - Repository access: **Only select repositories** → `rdgen`
   - Permissions: **Actions** = Read and write, **Workflows** = Read and write
   - Скопіюйте токен — він піде в `.env`.
3. Settings → Secrets and variables → Actions → **New repository secret**:
   - `GENURL` = `https://rdgen.dserver.kyiv.ua`
   - `ZIP_PASSWORD` = довгий випадковий пароль (той самий піде в `.env`)

## 2. Файли на Synology

По SSH:

```bash
sudo mkdir -p /volume1/docker/rustdesk && cd /volume1/docker/rustdesk
BASE=https://raw.githubusercontent.com/MarshallSS/rdgen/master/deploy
sudo curl -fsSLO $BASE/docker-compose.yml
sudo curl -fsSLO $BASE/nginx.conf
sudo curl -fsSL  $BASE/.env.example -o .env
sudo vi .env        # заповнити GHBEARER, RDGEN_SECRET_KEY, ZIP_PASSWORD
```

Пароль на вебформу RDGen (замініть `ВАШ_ПАРОЛЬ`):

```bash
sudo docker run --rm httpd:alpine htpasswd -nbB admin 'ВАШ_ПАРОЛЬ' | sudo tee .htpasswd
```

## 3. Запуск

**Container Manager → Проєкт → Створити**: назва `rustdesk`, шлях `/docker/rustdesk`,
«Використати наявний docker-compose.yml» → Готово.
(Або по SSH: `sudo docker compose up -d`.)

Ключ сервера (знадобиться для клієнта):

```bash
sudo cat /volume1/docker/rustdesk/rustdesk-data/id_ed25519.pub
```

## 4. Cloudflare Tunnel

Cloudflare Zero Trust → Networks → Tunnels. Можна додати в тунель, який уже
працює на Synology, або створити новий `rustdesk`. **Public Hostname → Add**:

| Subdomain | Domain | Type | URL |
|---|---|---|---|
| `rustdesk` | `dserver.kyiv.ua` | HTTP | `<IP Synology>:8089` |
| `rdgen` | `dserver.kyiv.ua` | HTTP | `<IP Synology>:8088` |

`<IP Synology>` — локальна адреса NAS (та сама, що для ERP, напр. `10.100.116.99`).
Якщо cloudflared на Synology запущений з `network_mode: host`, можна писати `localhost`.

Важливо: на `rustdesk.dserver.kyiv.ua` **не** вмикати Cloudflare Access —
він ламає WebSocket-з'єднання клієнтів.

## 5. Генерація клієнта

Відкрити https://rdgen.dserver.kyiv.ua (логін `admin` + ваш пароль) і заповнити:

- **Name / Logo / Icon** — назва програми, логотип і іконка (PNG)
- **Host** — `rustdesk.dserver.kyiv.ua` (без порту)
- **Key** — вміст `id_ed25519.pub`
- **Custom / Override settings** — додати `allow-websocket=Y`
- платформи: Windows, Android, Linux…

Збірка ~30–45 хв, хід видно на сторінці та в GitHub → Actions.

## Примітки

- Якщо контейнер rdgen не стартує з помилкою `exec format error` (Synology на ARM) —
  напишіть, переведемо на локальну збірку образу.
- Оновлення RDGen: на GitHub у форку **Sync fork**; потім
  `sudo docker compose pull && sudo docker compose up -d`.
- Нова версія клієнта — просто згенерувати ще раз.
