# N8n---public-automation

Резервные копии и конфигурация n8n-автоматизаций.

Сервер с n8n можно потерять в любой момент — этот репозиторий существует
для того, чтобы восстановление занимало двадцать минут, а не начиналось с нуля.

## Что где лежит

| Путь | Что это |
|---|---|
| [`workflows/`](workflows/) | JSON-копии всех workflow, готовые к импорту в n8n |
| [`WORKFLOW_AUDIT.md`](WORKFLOW_AUDIT.md) | Разбор рабочих ботов: триггеры, таблицы, логика |
| [`EMAIL_DIGEST.md`](EMAIL_DIGEST.md) | Дайджест важной почты в Telegram — как устроен и как настраивается |
| [`deploy/`](deploy/) | Docker Compose + Caddy и пошаговая инструкция по развёртыванию |

## Быстрое восстановление

```bash
git clone https://github.com/ilnur849/n8n---public-automation.git
cd n8n---public-automation/deploy
cp .env.example .env && nano .env
docker compose up -d
```

Дальше — импорт workflow и ввод ключей: см. [`deploy/README.md`](deploy/README.md).

## Про безопасность

В файлах **нет паролей, токенов и API-ключей** — n8n хранит их отдельно и в
экспорт не отдаёт. Поэтому репозиторий можно спокойно хранить и переносить,
но при восстановлении подключения (OpenAI, Telegram, Google) вводятся заново.
