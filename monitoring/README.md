# Мониторинг учебной VM

Prometheus v3.13.5, Grafana 13.2.4-ubuntu, Node Exporter v1.10.2, cAdvisor v0.60.4 и отдельный monitoring-demo.
Службы мониторинга доступны только на 127.0.0.1 VM; UFW и приложение предыдущих работ не изменяются.

## Запуск на VM
```bash
mkdir -p ~/monitoring
# Перенести compose.yml, prometheus.yml, datasources.yml в ~/monitoring
cd ~/monitoring
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```
Нужны rootful Docker, каталог /var/lib/docker и Docker Compose V2 >=2.15. Для нового стенда рекомендуются 2 CPU и 4 GiB RAM. Фактический учебный эксперимент выполнен на 2 CPU и 2 GiB RAM.

## Доступ с управляющего узла
```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops@VM_HOST
```
Prometheus: http://127.0.0.1:9090 ; Grafana: http://127.0.0.1:3000
На новом экземпляре Grafana войти admin/admin и сменить пароль. На учебном стенде пароль уже изменён и в Git не хранится.
Источник Prometheus создаётся provisioning-файлом с UID prometheus-lab. Импортировать dashboard.json через Dashboards / New / Import.
Дашборд содержит 5 панелей: CPU и RAM VM, CPU и RAM контейнеров, Targets; диапазон 15 минут, обновление 15 секунд.

## Эксперименты
Нагрузка запускается только в monitoring-demo на 120 секунд с 64 MiB выделенной памяти. Лимиты контейнера: 0.5 CPU и 128 MiB RAM.
Остановка и запуск node-exporter воспроизводят переход up: 1 -> 0 -> 1.
После down/up дашборд, пароль и историческая точка Prometheus сохранены.
JSON содержит конфигурацию визуализации, а не исторические метрики.

## Остановка
```bash
cd ~/monitoring
sudo docker compose down
```
Закрыть SSH-туннель. Не добавлять -v: именованные тома prometheus-data и grafana-data нужны до защиты.
Для защиты повторить up -d и открыть туннель. Не использовать docker system prune.
