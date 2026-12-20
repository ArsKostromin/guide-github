# Архитектура DevBook

Этот файл — закон проекта. Если шаг и этот файл расходятся, сначала пиши ревьюеру. Самостоятельно «улучшать» каркас нельзя.

## Продукт

DevBook хранит знания команды.

- **Пространство** (`Space`) — контейнер, как пространство в Kaiten или wiki одного репозитория.
- **Страница** (`Page`) — документ в markdown. Страницы образуют дерево через `parent`.
- **Участник** (`SpaceMembership`) — пользователь внутри пространства с ролью.
- **Ревизия** (`PageRevision`) — снимок страницы после сохранения.
- **Комментарий** (`Comment`) — обсуждение страницы.

В первой версии нет канбана, realtime-редактирования, загрузки файлов и публичного справочного центра.

## Стек

| Что | Решение |
| --- | --- |
| Язык | Python 3.12 или новее |
| Фреймворк | Django 5.2.20 |
| База | SQLite, файл `db.sqlite3` |
| UI | Шаблоны Django + один CSS-файл |
| Markdown | пакет `markdown` |
| HTML после markdown | пакет `bleach` |
| Представления | функции во `views.py`, без class-based views |
| API | нет |
| Фронтенд-сборка | нет |

## Где лежит код исполнителя

Гайд лежит отдельно. Django-проект исполнитель создаёт в каталоге `devbook/` рядом с этим README или в любом локальном каталоге, который он укажет ревьюеру. Внутри `devbook/` структура фиксирована:

```text
devbook/
├── manage.py
├── requirements.txt
├── .gitignore
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── accounts/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── admin.py
│   └── apps.py
├── spaces/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── admin.py
│   ├── permissions.py
│   └── apps.py
├── pages/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── admin.py
│   ├── markdown.py
│   └── apps.py
├── templates/
│   ├── base.html
│   ├── accounts/
│   │   ├── login.html
│   │   └── register.html
│   ├── spaces/
│   │   ├── list.html
│   │   ├── detail.html
│   │   ├── form.html
│   │   └── members.html
│   ├── pages/
│   │   ├── detail.html
│   │   ├── form.html
│   │   ├── history.html
│   │   └── search.html
│   └── includes/
│       └── page_tree.html
└── static/
    └── css/
        └── app.css
```

Пакет настроек называется `config`. Имя `mysite` из туториала Django не используем.

Приложения создаются командой `startapp` и лежат в корне `devbook/`, рядом с `manage.py`.

## Приложения

| Приложение | Ответственность |
| --- | --- |
| `accounts` | Кастомный пользователь, регистрация, вход, выход |
| `spaces` | Пространства, участники, роли, проверки доступа |
| `pages` | Страницы, дерево, markdown, ревизии, комментарии, поиск |

Проверки ролей живут в `spaces/permissions.py`. Преобразование markdown в HTML живёт в `pages/markdown.py`.

## URL

Корневой `config/urls.py` подключает:

```text
/admin/                 админка Django
/accounts/              accounts.urls
/                       spaces.urls
/s/<slug>/pages/        pages.urls, include внутри spaces или отдельным include
```

Итоговые адреса:

| Имя URL | Путь | Кто видит |
| --- | --- | --- |
| `spaces:list` | `/` | авторизованный пользователь |
| `spaces:create` | `/spaces/new/` | авторизованный пользователь |
| `spaces:detail` | `/s/<space_slug>/` | участник пространства |
| `spaces:members` | `/s/<space_slug>/members/` | владелец |
| `pages:create` | `/s/<space_slug>/pages/new/` | редактор и владелец |
| `pages:detail` | `/s/<space_slug>/p/<page_slug>/` | участник; черновик — редактор и владелец |
| `pages:edit` | `/s/<space_slug>/p/<page_slug>/edit/` | редактор и владелец |
| `pages:history` | `/s/<space_slug>/p/<page_slug>/history/` | участник |
| `pages:search` | `/s/<space_slug>/search/` | участник |
| `accounts:register` | `/accounts/register/` | гость |
| `accounts:login` | `/accounts/login/` | гость |
| `accounts:logout` | `/accounts/logout/` | авторизованный пользователь |

Пространство в URL всегда идёт через `space_slug`. Страница внутри пространства — через `page_slug`.

## Роли

| Роль | Код в базе | Права |
| --- | --- | --- |
| Владелец | `owner` | всё внутри пространства, участники, настройки |
| Редактор | `editor` | создавать и править страницы, комментировать |
| Читатель | `viewer` | читать опубликованные страницы, комментировать |

Создатель пространства сразу получает роль `owner`.  
Черновик видят владелец и редактор.  
Читатель видит только `status=published`.

## Шаблоны

Все страницы наследуют `templates/base.html`.  
Дерево страниц — отдельный шаблон `templates/includes/page_tree.html`.  
Имена шаблонов совпадают с таблицей файлов выше.

## Настройки, которые нельзя забыть

В `config/settings.py`:

- `AUTH_USER_MODEL = "accounts.User"`
- `LOGIN_URL = "accounts:login"`
- `LOGIN_REDIRECT_URL = "spaces:list"`
- `LOGOUT_REDIRECT_URL = "accounts:login"`
- `TEMPLATES[0]["DIRS"]` содержит `BASE_DIR / "templates"`
- `STATICFILES_DIRS` содержит `BASE_DIR / "static"`
- язык можно оставить `en-us` на первых шагах; `ru-ru` допустим после шага 06

## Что сознательно не делаем в v1

- REST API и JavaScript-приложение
- PostgreSQL
- загрузка картинок
- теги
- публичные страницы без входа
- смена slug после создания
