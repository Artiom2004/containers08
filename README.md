# Лабораторная работа №8: Непрерывная интеграция с GitHub Actions

Rojcov Artiom I-2402

---

## Цель

Научиться настраивать непрерывную интеграцию с помощью GitHub Actions на базе контейнеров.

## Задание

Создать PHP веб-приложение, написать тесты и настроить автоматический запуск тестов через GitHub Actions.

---

### Структура проекта

Создал репозиторий `containers08` и следующую структуру файлов:

```
containers08/
├── site/
│   ├── modules/
│   │   ├── database.php
│   │   └── page.php
│   ├── templates/
│   │   └── index.tpl
│   ├── styles/
│   │   └── style.css
│   ├── config.php
│   └── index.php
├── sql/
│   └── schema.sql
├── tests/
│   ├── testframework.php
│   └── tests.php
├── .github/
│   └── workflows/
│       └── main.yml
└── Dockerfile
```

### Веб-приложение

Написал класс `Database` в `modules/database.php` — он работает с SQLite и умеет создавать, читать, обновлять и удалять записи. Класс `Page` в `modules/page.php` загружает шаблон и подставляет в него данные.

В `sql/schema.sql` создал таблицу `page` и добавил три тестовые записи.

### Тесты

В папке `tests/` написал тесты для всех методов класса `Database` и класса `Page`. Тесты проверяют подключение к базе, создание/чтение/обновление/удаление записей и количество строк в таблице.

### Dockerfile

```dockerfile
FROM php:7.4-fpm as base

RUN apt-get update && \
    apt-get install -y sqlite3 libsqlite3-dev && \
    docker-php-ext-install pdo_sqlite

VOLUME ["/var/www/db"]

COPY sql/schema.sql /var/www/db/schema.sql

RUN cat /var/www/db/schema.sql | sqlite3 /var/www/db/db.sqlite && \
    chmod 777 /var/www/db/db.sqlite && \
    rm -rf /var/www/db/schema.sql

COPY site /var/www/html
```

### GitHub Actions

Создал файл `.github/workflows/main.yml`. При каждом пуше в `main` он: собирает образ → создаёт контейнер → копирует тесты внутрь → запускает их → удаляет контейнер.

После пуша перешёл во вкладку **Actions** в репозитории — все тесты прошли успешно (зелёная галочка).

---

## Ответы на вопросы

**Что такое непрерывная интеграция?**  
Это практика, при которой код автоматически проверяется и тестируется при каждом изменении. Позволяет быстро находить ошибки, не дожидаясь ручной проверки.

**Для чего нужны юнит-тесты? Как часто их запускать?**  
Юнит-тесты проверяют отдельные функции и методы — чтобы убедиться, что каждая часть кода работает правильно. Запускать нужно при каждом изменении кода, то есть при каждом коммите или пуше.

**Что изменить в `main.yml` для запуска тестов при Pull Request?**  
Добавить `pull_request` в блок `on`:
```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
```

**Что добавить для удаления образов после тестов?**  
Добавить шаг в конец `jobs`:
```yaml
- name: Remove the Docker image
  run: docker rmi containers08
```

---

## Источники

1. Документация GitHub Actions — https://docs.github.com/en/actions
2. Документация Docker — https://docs.docker.com/
3. PHP SQLite — https://www.php.net/manual/en/book.sqlite3.php
