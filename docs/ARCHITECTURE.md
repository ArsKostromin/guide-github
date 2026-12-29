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

Исполнитель работает в клоне этого репозитория. Django-проект лежит в каталоге `devbook/` внутри репозитория. Все пути ниже считаются от `devbook/`, если не сказано иное.

Внутри `devbook/` структура фиксирована. Рядом с деревом — что лежит в каждой папке и в каждом файле.

```text
devbook/                      # корень Django-проекта; отсюда запускают manage.py
├── manage.py                 # точка входа: check, migrate, runserver, shell
├── requirements.txt          # список пакетов и точные версии
├── .gitignore                # что git не должен коммитить: venv, база, кэш
├── db.sqlite3                # файл базы; появляется после migrate, в git не кладём
├── .venv/                    # виртуальное окружение Python; в git не кладём
├── config/                   # настройки всего сайта, это не приложение
│   ├── __init__.py           # делает папку Python-пакетом
│   ├── settings.py           # INSTALLED_APPS, база, шаблоны, AUTH_USER_MODEL
│   ├── urls.py               # корневые адреса: /admin/, /accounts/, /
│   ├── asgi.py               # вход для ASGI-сервера, руками почти не трогаем
│   └── wsgi.py               # вход для WSGI-сервера, руками почти не трогаем
├── accounts/                 # приложение пользователя
│   ├── models.py             # модель User
│   ├── views.py              # register, login_view, logout_view
│   ├── urls.py               # адреса /accounts/register/, login/, logout/
│   ├── forms.py              # форма регистрации
│   ├── admin.py              # как User выглядит в /admin/
│   └── apps.py               # конфиг приложения AccountsConfig
├── spaces/                   # приложение пространств
│   ├── models.py             # Space и SpaceMembership
│   ├── views.py              # список, создание, страница пространства, участники
│   ├── urls.py               # адреса /, /spaces/new/, /s/<slug>/
│   ├── forms.py              # форма пространства и форма добавления участника
│   ├── admin.py              # Space и SpaceMembership в /admin/
│   ├── permissions.py        # get_membership, require_membership, require_role
│   └── apps.py               # конфиг приложения SpacesConfig
├── pages/                    # приложение страниц
│   ├── models.py             # Page, PageRevision, Comment
│   ├── views.py              # создание, просмотр, правка, история, поиск, комментарий
│   ├── urls.py               # адреса внутри /s/<space_slug>/
│   ├── forms.py              # форма страницы и форма комментария
│   ├── admin.py              # Page, PageRevision, Comment в /admin/
│   ├── markdown.py           # render_markdown(): markdown → безопасный HTML
│   └── apps.py               # конфиг приложения PagesConfig
├── templates/                # HTML-шаблоны всего сайта
│   ├── base.html             # общий каркас: шапка, блок content, CSS
│   ├── accounts/
│   │   ├── login.html        # форма входа
│   │   └── register.html     # форма регистрации
│   ├── spaces/
│   │   ├── list.html         # список пространств текущего пользователя
│   │   ├── detail.html       # страница пространства и дерево страниц
│   │   ├── form.html         # создание пространства
│   │   └── members.html      # список участников и форма добавления
│   ├── pages/
│   │   ├── detail.html       # текст страницы, комментарии, ссылка на историю
│   │   ├── form.html         # создание и редактирование страницы
│   │   ├── history.html      # список ревизий
│   │   └── search.html       # форма поиска и результаты
│   └── includes/
│       └── page_tree.html    # кусок HTML с деревом страниц, его подключают в detail
└── static/
    └── css/
        └── app.css           # единственный CSS-файл проекта
```

В каждом приложении Django ещё создаёт служебные файлы:

```text
accounts/
├── __init__.py               # делает папку Python-пакетом
├── tests.py                  # заготовка тестов, в v1 можно не заполнять
└── migrations/               # история изменений моделей
    └── __init__.py
```

То же самое появляется в `spaces/` и `pages/`. Файлы миграций руками не пишем: их создаёт `makemigrations`.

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
/admin/                 # админка Django, стандартный путь
/accounts/              # всё, что описано в accounts/urls.py
/                       # всё, что описано в spaces/urls.py
/s/<slug>/...           # страницы пространства: pages.urls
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

```python
# Пользователь проекта — наша модель, не стандартный django.contrib.auth.models.User
AUTH_USER_MODEL = "accounts.User"

# Куда отправить гостя, если страница требует вход
LOGIN_URL = "accounts:login"

# Куда попасть после успешного входа
LOGIN_REDIRECT_URL = "spaces:list"

# Куда попасть после выхода
LOGOUT_REDIRECT_URL = "accounts:login"
```

Ещё в том же файле:

- `TEMPLATES[0]["DIRS"]` содержит `BASE_DIR / "templates"` — Django ищет HTML в `devbook/templates/`
- `STATICFILES_DIRS` содержит `BASE_DIR / "static"` — Django ищет CSS в `devbook/static/`
- язык можно оставить `en-us` на первых шагах; `ru-ru` допустим после шага 06

## Что сознательно не делаем в v1

- REST API и JavaScript-приложение
- PostgreSQL
- загрузка картинок
- теги
- публичные страницы без входа
- смена slug после создания
