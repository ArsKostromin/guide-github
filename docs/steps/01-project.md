# Шаг 01. Каркас проекта

## Задача

Создай Django-проект и три пустых приложения. Модели на этом шаге не пишем.

## Куда класть код

Рабочий каталог: `devbook/` внутри клона этого репозитория, рядом с `.venv` из шага 00. Ветка шага: `step-01`, её создай от свежего `main` после merge шага 00.

После шага внутри `devbook/` должно быть так:

```text
devbook/
├── manage.py                 # команды Django: check, runserver
├── requirements.txt          # Django, markdown, bleach
├── .gitignore                # уже был с шага 00
├── config/                   # настройки сайта
│   ├── settings.py           # сюда добавляешь приложения, templates, static
│   └── urls.py               # корневые адреса, пока почти пустой
├── accounts/                 # пустое приложение пользователя
├── spaces/                   # пустое приложение пространств
├── pages/                    # пустое приложение страниц
├── templates/                # HTML появится позже, папки создаём сейчас
│   ├── accounts/
│   ├── spaces/
│   ├── pages/
│   └── includes/
└── static/
    └── css/
        └── app.css           # пока пустой файл стилей
```

Полная карта файлов: [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md). На этом шаге `models.py` ещё не заполняем.

## Что сделать

Сначала подготовь ветку:

```bash
# Команды git выполняй из корня репозитория guide-github/
git checkout main
git pull origin main
git checkout -b step-01

# Дальше команды Django выполняй из devbook/
cd devbook
source .venv/bin/activate
```

Из каталога `devbook`, с активным `.venv`:

```bash
# Создать Django-проект. Пакет настроек называется config.
# Точка в конце значит: положить проект в текущую папку, не создавать лишний каталог
django-admin startproject config .

# Создать три приложения рядом с manage.py
python manage.py startapp accounts
python manage.py startapp spaces
python manage.py startapp pages

# Создать папки для HTML и CSS. Сами страницы появятся на шагах 06–11
mkdir -p templates/accounts templates/spaces templates/pages templates/includes static/css

# Создать пустой CSS-файл, чтобы путь из ARCHITECTURE уже существовал
touch static/css/app.css
```

Точка в `startproject config .` важна: пакет `config` появляется в текущем каталоге, рядом с `manage.py`.

В `config/settings.py`:

1. Добавь приложения в `INSTALLED_APPS`:

```python
# Наши приложения. Без этих строк Django не увидит accounts, spaces и pages
"accounts",
"spaces",
"pages",
```

2. В `TEMPLATES[0]["DIRS"]` укажи `BASE_DIR / "templates"`.
3. Добавь `STATICFILES_DIRS = [BASE_DIR / "static"]`.

Фрагмент `settings.py` должен выглядеть так:

```python
# BASE_DIR — это папка devbook/, где лежит manage.py
BASE_DIR = Path(__file__).resolve().parent.parent

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Наши приложения
    "accounts",
    "spaces",
    "pages",
]

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        # Искать HTML сначала в devbook/templates/
        "DIRS": [BASE_DIR / "templates"],
        "APP_DIRS": True,
        # ... остальные ключи Django оставь как были
    },
]

# Искать CSS в devbook/static/
STATICFILES_DIRS = [BASE_DIR / "static"]
```

Создай `requirements.txt`. В самом файле только пакеты, без комментариев:

```text
Django==5.2.20
markdown==3.8
bleach==6.2.0
```

Что означает каждая строка:

- `Django==5.2.20` — фреймворк проекта
- `markdown==3.8` — превратить markdown страницы в HTML, понадобится на шаге 08
- `bleach==6.2.0` — очистить HTML после markdown, понадобится на шаге 08

Пакеты `markdown` и `bleach` поставь сейчас, использовать их будем с шага 08:

```bash
# Поставить все пакеты из requirements.txt в текущее окружение
python -m pip install -r requirements.txt
```

Проверь каркас:

```bash
# Проверить, что Django принимает настройки и приложения
python manage.py check

# Запустить учебный сервер. Остановка: Ctrl+C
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
# Настройки валидны
python manage.py check

# Все нужные папки на месте
ls config accounts spaces pages templates static/css
```

## Сдача

```text
Шаг 01 готов.
Коммит: feat(config): каркас проекта и приложения accounts, spaces, pages
python manage.py check проходит.
Стартовая страница Django открывается.
```
