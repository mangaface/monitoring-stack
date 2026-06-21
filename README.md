# Monitoring Stack

Учебный проект для знакомства с Docker Compose, Prometheus, Alertmanager, Grafana и базовыми принципами мониторинга.

## Состав проекта

* Prometheus — сбор и хранение метрик.
* Node Exporter — экспорт системных метрик.
* Alertmanager — обработка и маршрутизация алертов.
* Grafana — визуализация метрик и дашборды.

## Структура проекта

```text
monitoring-stack/
├── .env.example
├── .gitignore
├── README.md
├── alertmanager
│   └── alertmanager.yml
├── compose.yaml
├── grafana
└── prometheus
    ├── alerts.yml
    └── prometheus.yml
```

## Запуск

Запустить стек:

```bash
docker compose up -d
```

Остановить стек:

```bash
docker compose down
```

Полностью удалить контейнеры и данные:

```bash
docker compose down -v
```

## Доступные сервисы

| Сервис       | URL                   |
| ------------ | --------------------- |
| Prometheus   | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana      | http://localhost:3000 |

## Grafana

При первом запуске используются стандартные учетные данные:

```text
Логин: admin
Пароль: admin
```

После первого входа Grafana предложит сменить пароль администратора.

## Подключение Prometheus к Grafana

1. Открыть Grafana.
2. Перейти в Connections → Data Sources.
3. Добавить источник данных Prometheus.
4. В качестве URL указать вместо localhost имя контейнера Prometheus. 

5. Нажать Save & Test.

При успешном подключении Grafana сможет получать метрики из Prometheus.

## Импорт дашборда

Для визуализации метрик Node Exporter использовался готовый дашборд сообщества Grafana:

```text
Dashboard ID: 1860
```

Импорт:

1. Dashboards → Import.
2. Указать ID: 1860.
3. Выбрать источник данных Prometheus.
4. Нажать Import.

## Настроенные алерты

### InstanceDown

Алерт срабатывает, если цель мониторинга недоступна более одной минуты.

Пример проверки:

```bash
docker stop monitoring-stack-node-exporter-1
```

Через минуту в Prometheus и Alertmanager должен появиться алерт InstanceDown.

## Важно

Проект разрабатывался на Windows с использованием Docker Desktop.

Node Exporter запущен внутри контейнера Docker и собирает метрики контейнерного окружения, а не самой операционной системы Windows.

Для мониторинга хостовой системы потребуется отдельная настройка экспортера или использование Linux-хоста.

## Используемые технологии

* Docker
* Docker Compose
* Prometheus
* Alertmanager
* Grafana
* Node Exporter

## Цель проекта

потыкать мониторинг :3
