# Шаг 06. Вход и базовые шаблоны

## Задача

Сделай регистрацию, вход, выход и общий каркас HTML.

## Куда класть код

- `accounts/forms.py` — форма регистрации
- `accounts/views.py` — функции `register`, `login_view`, `logout_view`
- `accounts/urls.py` — адреса приложения accounts; этот файл нужно создать самому
- `config/urls.py` — подключить `accounts.urls`
- `config/settings.py` — `LOGIN_URL`, `LOGIN_REDIRECT_URL`, `LOGOUT_REDIRECT_URL`
- `templates/base.html` — общий HTML-каркас всех страниц
- `templates/accounts/login.html` — форма входа
- `templates/accounts/register.html` — форма регистрации
- `static/css/app.css` — минимальные стили шапки и форм

## Что должно получиться

Настройки в `config/settings.py`:

```python
# Гостя без входа отправлять на страницу логина
LOGIN_URL = "accounts:login"

# После входа вести на список пространств
LOGIN_REDIRECT_URL = "spaces:list"

# После выхода вести на логин
LOGOUT_REDIRECT_URL = "accounts:login"
```

Пока списка пространств нет, временно можно редиректить на `/admin/`. Тогда в сдаче явно напиши, что редирект временный. На шаге 07 редирект обязан вести на `spaces:list`.

Подключение адресов в `config/urls.py`:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    # Все адреса из accounts/urls.py будут начинаться с /accounts/
    path("accounts/", include("accounts.urls")),
]
```

URL приложения `accounts`:

| name | path | view | шаблон |
| --- | --- | --- | --- |
| `accounts:register` | `register/` | `register` | `templates/accounts/register.html` |
| `accounts:login` | `login/` | `login_view` | `templates/accounts/login.html` |
| `accounts:logout` | `logout/` | `logout_view` | отдельный шаблон не нужен, это POST |

Формы:

- регистрация: `username`, `display_name`, `password1`, `password2`;
- вход: стандартная `AuthenticationForm`.

`templates/base.html`:

- шапка с названием DevBook;
- ссылки «Войти» / «Регистрация» для гостя;
- имя пользователя и «Выйти» для авторизованного;
- блок `content`;
- подключение `static/css/app.css`.

Выход делай POST-формой с CSRF.

Коммит: `feat(accounts,ui): регистрация, вход и базовый шаблон`.

## Сначала прочитай / посмотри

- [Django Girls: шаблоны](https://tutorial.djangogirls.org/ru/django_templates/)
- [Django: вход пользователя](https://docs.djangoproject.com/en/5.2/topics/auth/default/#auth-web-requests)
- [Django: формы](https://docs.djangoproject.com/en/5.2/topics/forms/)

## Пример из другого проекта

[Django: использование встроенных auth views](https://docs.djangoproject.com/en/5.2/topics/auth/default/#module-django.contrib.auth.views)

Можно опереться на `LoginView`, но имена URL и шаблонов всё равно берутся из этого шага. Если пишешь функции `login_view` и `logout_view`, так тоже правильно.

## Ограничения

- Восстановление пароля не делаем.
- Сторонний пакет регистрации не подключаем.
- Class-based views для пространств и страниц не начинаем: их ещё нет.

## Как проверить

```bash
# Запустить сайт и открыть страницы в браузере
python manage.py runserver
```

1. Гость открывает `/accounts/register/`, создаёт пользователя, входит.
2. Выход работает.
3. Неверный пароль показывает ошибку формы.
4. `base.html` общий для логина и регистрации.

## Сдача

```text
Шаг 06 готов.
Коммит: feat(accounts,ui): регистрация, вход и базовый шаблон
Регистрация, вход и выход проверены в браузере.
```
