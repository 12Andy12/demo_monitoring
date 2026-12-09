# demo_monitoring

Общие Prometheus, Loki и Grafana для сервисов хоста.

Сеть `observability` создаётся этим compose. Prometheus и Loki доступны только в ней: порты на хост не публикуются. Alloy сервисов обращается к ним по именам `prometheus` и `loki`. Grafana подключена к той же сети и дополнительно к `edge` под именем `grafana`. Публикация Grafana выполняется граничным прокси из `demo_infrastructure`.

Сбор метрик с сервисов не выполняется. Prometheus принимает remote write (`/api/v1/write`). Логи поступают в Loki через push API. Источники данных Grafana заданы в `grafana-datasources.yml` и подключаются при старте.

Срок хранения метрик — `PROMETHEUS_RETENTION` (в примере 15 дней). Срок хранения логов — 7 дней, значение задано в `loki-config.yml`.

## Запуск

Сначала граничный прокси: он создаёт сеть `edge`. Затем этот compose.

```bash
cd demo_infrastructure && docker compose up -d
cd demo_monitoring && docker compose up -d
```

Скопировать `.env.example` в `.env`. Пароль Grafana записывается в volume при первом запуске. Изменение `GRAFANA_ADMIN_PASSWORD` существующий volume не обновляет.

В локальной среде интерфейс доступен по http://monitor.localhost/. Имя разрешается на хосте с соответствующей записью.

В промышленной среде `GRAFANA_ROOT_URL` и `GRAFANA_DOMAIN` должны совпадать с `MONITOR_SITE` инфраструктуры (`https://monitor.devlinks.ru`). Для HTTPS задаётся `GRAFANA_COOKIE_SECURE=true`.

Для остановки используется `docker compose stop`. Команда `docker compose down` удаляет сеть `observability` при подключённых к ней контейнерах Alloy.
