# Playbook: ClickHouse, Vector, LightHouse

## Что делает playbook

Playbook разворачивает три сервиса на разных группах хостов:

- **ClickHouse**: добавляет репозиторий, устанавливает пакеты, перезапускает сервис, создаёт БД `logs`.
- **Vector**: скачивает и распаковывает архив, создаёт конфиг из шаблона, ставит systemd‑сервис и запускает.
- **LightHouse**: скачивает статику, настраивает nginx для отдачи UI и запускает веб‑сервер.

## Инвентори

Файл: `playbook/inventory/prod.yml`

Группы хостов:

- `clickhouse`
- `vector`
- `lighthouse`

## Параметры (переменные)

ClickHouse (`playbook/group_vars/clickhouse/vars.yml`):

- `clickhouse_version`
- `clickhouse_packages`

Vector (`playbook/group_vars/vector/vars.yml`):

- `vector_version`
- `vector_install_dir`
- `vector_config_dir`
- `vector_archive`
- `vector_download_url`

LightHouse (`playbook/group_vars/lighthouse/vars.yml`):

- `lighthouse_version`
- `lighthouse_repo`
- `lighthouse_archive`
- `lighthouse_download_url`
- `lighthouse_install_dir`
- `lighthouse_archive_dir`

## Теги

Можно запускать выборочно:

- `clickhouse` — задачи установки ClickHouse
- `vector` — задачи установки Vector
- `lighthouse` — задачи установки LightHouse

Пример:

```bash
ansible-playbook -i inventory/prod.yml site.yml --tags lighthouse
```

## Запуск

Проверка без изменений:

```bash
ansible-playbook -i inventory/prod.yml site.yml --check
```

Применение с diff:

```bash
ansible-playbook -i inventory/prod.yml site.yml --diff
```

Проверка идемпотентности:

```bash
ansible-playbook -i inventory/prod.yml site.yml --diff
```


# Скриншоты выполнения

![скриншот](img/1.png)
![скриншот](img/2.png)
![скриншот](img/3.png)
