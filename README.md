# Домашнее задание к занятию «Prometheus»

Исполнитель: VO

---

## Задание 1

Установлен Prometheus.

Создан пользователь `prometheus`.

Файлы Prometheus размещены в целевых директориях:

* `/usr/local/bin/prometheus`
* `/usr/local/bin/promtool`
* `/etc/prometheus/prometheus.yml`
* `/var/lib/prometheus`

Создан systemd-сервис `prometheus.service`.

Prometheus успешно запускается и отображает статус через `systemctl`.

![Prometheus status](img/task1_prometheus_status.png)

---

## Задание 2

Установлен Node Exporter.

Файлы Node Exporter размещены в директории:

```bash
/etc/prometheus/node-exporter/
```

Создан systemd-сервис `node-exporter.service`.

Node Exporter успешно запускается и отображает статус через `systemctl`.

![Node Exporter status](img/task2_node_exporter_status.png)

---

## Задание 3

Node Exporter подключён к серверу Prometheus.

В файл конфигурации Prometheus добавлен endpoint Node Exporter:

```yaml
scrape_configs:
  - job_name: "prometheus"
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9090', 'localhost:9100']
```

Prometheus успешно перезапущен.

Во вкладке `Status → Configuration` видно обновлённую конфигурацию:

![Prometheus configuration](img/task3_prometheus_configuration.png)

Во вкладке `Status → Targets` видно два endpoint в состоянии `UP`:

* `localhost:9090`
* `localhost:9100`

![Prometheus targets](img/task3_prometheus_targets.png)

---

## Задание 4*

Установлена Grafana.

Grafana запущена как systemd-сервис `grafana-server`.

В интерфейсе Grafana настроен пользователь `VO`.

![Grafana user](img/task4_grafana_user.png)

---

## Задание 5*

Grafana интегрирована с Prometheus.

В Grafana добавлен источник данных Prometheus с адресом:

```bash
http://localhost:9090
```

Проверка подключения выполнена успешно.

![Grafana Prometheus datasource](img/task5_grafana_prometheus_datasource.png)
