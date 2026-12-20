# Шаг 01. Каркас проекта

## Задача

Создай Django-проект и три пустых приложения. Модели на этом шаге не пишем.

## Куда класть код

Рабочий каталог: `devbook/` внутри клона этого репозитория, рядом с `.venv` из шага 00. Ветка шага: `step-01`, её создай от свежего `main` после merge шага 00.

Итоговая структура — как в [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md), пока без наполнения `models.py`.

## Что сделать

Из каталога `devbook`, с активным `.venv`:

```bash
django-admin startproject config .
python manage.py startapp accounts
python manage.py startapp spaces
python manage.py startapp pages
mkdir -p templates/accounts templates/spaces templates/pages templates/includes static/css
touch static/css/app.css
```

Точка в `startproject config .` важна: пакет `config` появляется в текущем каталоге, рядом с `manage.py`.

В `config/settings.py`:

1. Добавь приложения в `INSTALLED_APPS`:

```python
"accounts",
"spaces",
"pages",
```

2. В `TEMPLATES[0]["DIRS"]` укажи `BASE_DIR / "templates"`.
3. Добавь `STATICFILES_DIRS = [BASE_DIR / "static"]`.

Создай `requirements.txt`:

```text
Django==5.2.20
markdown==3.8
bleach==6.2.0
```

Пакеты `markdown` и `bleach` поставь сейчас, использовать их будем с шага 08:

```bash
python -m pip install -r requirements.txt
```

Проверь каркас:

```bash
python manage.py check
python manage.py runserver
```

На `http://127.0.0.1:8000/` должна открыться стартовая страница Django. После проверки останови сервер.

Коммит: `feat(config): каркас проекта и приложения accounts, spaces, pages`.

## Сначала прочитай / посмотри

- [Официальный туториал Django, часть 1](https://docs.djangoproject.com/en/5.2/intro/tutorial01/)
- [Django Girls: как работает Django](https://tutorial.djangogirls.org/ru/how_django_works/)

В туториале проект называется `mysite`. У нас пакет называется `config`. Команду `startproject` выполняй как в этом шаге.

## Пример из другого проекта

Посмотри раскладку файлов учебного блога:

[PacktPublishing / Django-3-by-Example / Chapter02 / mysite](https://github.com/PacktPublishing/Django-3-by-Example/tree/master/Chapter02/mysite)

Смотри, где лежат `manage.py`, пакет настроек и приложение `blog`. Имена у нас свои: `config`, `accounts`, `spaces`, `pages`.

## Ограничения

- Пакет настроек: только `config`.
- Приложения: только `accounts`, `spaces`, `pages`.
- `migrate` на этом шаге не запускай: кастомный пользователь появится на шаге 02.

## Как проверить

```bash
python manage.py check
ls config accounts spaces pages templates static/css
```

## Сдача

```text
Шаг 01 готов.
Коммит: feat(config): каркас проекта и приложения accounts, spaces, pages
python manage.py check проходит.
Стартовая страница Django открывается.
```
