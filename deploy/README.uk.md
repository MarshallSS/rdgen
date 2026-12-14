# Власний RustDesk + генератор брендованих клієнтів на Synology

RustDesk-сервер (hbbs/hbbr) + RDGen на Synology (Container Manager). Лише для власного використання.

## 0. Доступ з інтернету

Synology стоїть за роутером, тому:

1. **Публічна адреса.** Перевірте, що у провайдера біла IP (не CGNAT): IP у веб-інтерфейсі роутера
   має збігатися з https://ifconfig.me. Якщо IP динамічна — DDNS
   (Панель керування → Зовнішній доступ → DDNS, напр. `xxx.synology.me`).
2. **DNS.** Два записи на домашню IP (A) або на DDNS-ім'я (CNAME):
   - `rustdesk.dserver.kyiv.ua`
   - `rdgen.dserver.kyiv.ua`
3. **Прокидання портів на роутері → IP Synology:**

   | Порт | Протокол | Для чого |
   |---|---|---|
   | 21115–21119 | TCP | RustDesk |
   | 21116 | UDP | RustDesk |
   | 443 | TCP | RDGen (HTTPS) |
   | 80 | TCP | лише для отримання сертифіката Let's Encrypt |

4. Якщо на Synology увімкнений фаєрвол (Панель керування → Безпека → Брандмауер) —
   дозволити ті самі порти.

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

Увімкнути SSH (Панель керування → Термінал і SNMP), зайти по SSH і виконати:

```bash
sudo mkdir -p /volume1/docker/rustdesk && cd /volume1/docker/rustdesk
BASE=https://raw.githubusercontent.com/MarshallSS/rdgen/master/deploy
sudo curl -fsSLO $BASE/docker-compose.yml
sudo curl -fsSLO $BASE/nginx.conf
sudo curl -fsSL  $BASE/.env.example -o .env
sudo vi .env        # заповнити GHBEARER, RDGEN_SECRET_KEY, ZIP_PASSWORD
```

(Або те саме через File Station: створити папку `docker/rustdesk`, завантажити туди
три файли з GitHub і перейменувати `.env.example` → `.env`.)

Пароль на вебформу RDGen (замініть `ВАШ_ПАРОЛЬ`):

```bash
sudo docker run --rm httpd:alpine htpasswd -nbB admin 'ВАШ_ПАРОЛЬ' | sudo tee .htpasswd
```

## 3. Запуск

**Container Manager → Проєкт → Створити**:
- Назва: `rustdesk`
- Шлях: `/docker/rustdesk`
- Джерело: «Використати наявний docker-compose.yml»
- Далі → Готово.

(Або по SSH: `sudo docker compose up -d`.)

Ключ сервера (знадобиться для клієнта):

```bash
sudo cat /volume1/docker/rustdesk/rustdesk-data/id_ed25519.pub
```

## 4. HTTPS для RDGen

1. **Сертифікат:** Панель керування → Безпека → Сертифікат → Додати →
   Let's Encrypt → домен `rdgen.dserver.kyiv.ua`.
2. **Зворотний проксі:** Панель керування → Портал входу → Додатково →
   Зворотний проксі → Створити:
   - Джерело: HTTPS, `rdgen.dserver.kyiv.ua`, порт 443
   - Призначення: HTTP, `localhost`, порт **8088**
3. Сертифікат → Налаштування → для `rdgen.dserver.kyiv.ua` вибрати щойно створений сертифікат.

## 5. Генерація клієнта

Відкрити https://rdgen.dserver.kyiv.ua (логін `admin` + ваш пароль) і заповнити:

- **Name / Logo / Icon** — назва програми, логотип і іконка (PNG)
- **Host** — `rustdesk.dserver.kyiv.ua`
- **Key** — вміст `id_ed25519.pub`
- платформи: Windows, Android, Linux…

Збірка ~30–45 хв, хід видно на сторінці та в GitHub → Actions.

## Примітки

- Якщо Synology на ARM-процесорі і контейнер rdgen не стартує (помилка `exec format error`) —
  напишіть, переведемо на локальну збірку образу.
- Оновлення RDGen: на GitHub у форку **Sync fork**; у Container Manager → Проєкт → rustdesk →
  Дія → Зібрати/Оновити (або `sudo docker compose pull && sudo docker compose up -d`).
- Нова версія клієнта — просто згенерувати ще раз.
