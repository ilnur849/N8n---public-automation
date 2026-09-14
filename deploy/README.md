# Как поднять n8n заново

Инструкция на случай, когда сервер стёрли или переезжаешь на новый.
Всё, что нужно, лежит в этом репозитории — боты восстанавливаются из папки
`workflows/`.

---

## ⚠️ Сначала проверь порт 443

n8n открывается по HTTPS, а это порт **443**. У тебя на сервере стоит
AmneziaVPN, и её маскировка (xray) умеет занимать тот же порт — в твоих
заметках были строки вида:

```
iptables -t nat -D PREROUTING -p tcp --dport 443 -j REDIRECT --to-ports 8443
systemctl disable --now xray-443-redirect.service
```

Это как раз про перенаправление 443 → 8443 для Amnezia. Если оно включено,
Caddy не сможет получить сертификат и сайт не откроется.

Проверить, занят ли порт:

```bash
sudo ss -tlnp | grep -E ':(80|443)\s'
sudo iptables -t nat -L PREROUTING -n --line-numbers | grep 443
```

Возможные варианты:

| Что видишь | Что делать |
|---|---|
| 80 и 443 свободны | Всё хорошо, продолжай по инструкции |
| 443 занят / есть REDIRECT на 8443 | Либо отключить редирект (команды выше), либо поставить n8n **на отдельный сервер** |

**Мой совет:** VPN — вещь, которая должна работать всегда. Ставить n8n рядом с
ней на один сервер рискованно: любая перенастройка портов роняет либо одно,
либо другое. Отдельный Hetzner CX22 (~4 €/мес) снимает проблему целиком.

---

## Шаг 1. Домен

Направь A-запись домена на IP сервера. Например `n8n.ilnur849.ru` → `IP`.

> Отдельное напоминание: тебе дважды писал Beget, что домен `ilnur849.ru`
> нужно подтвердить через Госуслуги (требование закона с 01.09.2026).
> Пока не подтвердишь — домен могут разделегировать, и n8n перестанет открываться.

## Шаг 2. Скопировать файлы на сервер

```bash
git clone https://github.com/ilnur849/n8n---public-automation.git
cd n8n---public-automation/deploy
```

## Шаг 3. Настройки

```bash
cp .env.example .env
openssl rand -hex 24          # скопируй результат
nano .env                     # вставь ключ в N8N_ENCRYPTION_KEY и укажи домен
```

**Ключ `N8N_ENCRYPTION_KEY` сохрани в менеджер паролей.** Им шифруются все
токены внутри n8n. Потеряешь — придётся заново вводить все пароли и ключи.

## Шаг 4. Запуск

```bash
docker compose up -d
docker compose logs -f caddy   # видно, как получается сертификат
```

Через минуту открывай `https://твой-домен` — n8n предложит создать аккаунт.

## Шаг 5. Вернуть ботов

В n8n: **Workflows → ⋯ → Import from File** и загрузить по очереди каждый файл
из папки `workflows/`:

| Файл | Бот |
|---|---|
| `0agBm7DpGvO4DQyV-lichnyy-ii-copy.json` | ЛИЧНЫЙ ИИ copy |
| `TZFYKJEtAs0GlXMq-...zametki2.json` | ЛИЧНЫЙ ИИ copy 2 |
| `jcs1lrry12aMb9hM-gabdelhakim.json` | ГабдельХаким |
| `9vCigPN2NIbD3upm-marsel-abyy.json` | Марсель абый |
| `92h2wpEcVKmga60U-azat.json` | Азат |
| `CGHQ6DISDahwFeX4-sirina.json` | Сирина |
| `EFp36cQQRuzuBqkB-aydar.json` | Айдар |
| `email-digest-telegram.json` | Дайджест важной почты (новый) |

## Шаг 6. Подключения (credentials)

Секретов в бэкапах нет — это сделано намеренно, чтобы файлы можно было
безопасно хранить в git. Поэтому ключи вводятся заново, **один раз**:

| Что | Где взять |
|---|---|
| OpenAI | platform.openai.com → API keys |
| Telegram-боты | @BotFather → токен каждого бота |
| Google (Sheets, Calendar, Drive) | Google Cloud Console → OAuth client |
| Google (**Gmail**) | тот же OAuth client, но при подключении **обязательно отметить доступ к Gmail** |

> У старого Google-подключения доступа к Gmail не было — только Sheets, Calendar
> и Drive. Для дайджеста почты нужно отдельное подключение **Gmail OAuth2**.

После ввода ключей открой каждый workflow и проверь, что во всех нодах выбрано
нужное подключение (красных значков быть не должно). Затем включи тумблер
**Active**.

---

## Обслуживание

**Обновить n8n:**
```bash
docker compose pull && docker compose up -d
```

**Бэкап (делай перед каждым обновлением):**
```bash
docker run --rm -v deploy_n8n_data:/data -v $(pwd):/backup alpine \
  tar czf /backup/n8n-backup-$(date +%F).tar.gz -C /data .
```

**Выгрузить workflow в этот репозиторий** (чтобы бэкап всегда был свежим) —
в n8n создай API-ключ (**Settings → n8n API**) и запусти:
```bash
export N8N_API_KEY=...
curl -sS -H "X-N8N-API-KEY: $N8N_API_KEY" https://твой-домен/api/v1/workflows
```

**Главное правило:** держи копию `workflows/` в git. Сервер можно потерять в
любой момент — репозиторий переживёт это.
