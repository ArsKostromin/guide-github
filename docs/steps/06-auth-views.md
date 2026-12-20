# Шаг 06. Вход и базовые шаблоны

## Задача

Сделай регистрацию, вход, выход и общий каркас HTML.

## Куда класть код

- `accounts/forms.py`
- `accounts/views.py`
- `accounts/urls.py`
- `config/urls.py`
- `config/settings.py`
- `templates/base.html`
- `templates/accounts/login.html`
- `templates/accounts/register.html`
- `static/css/app.css`

## Что должно получиться

Настройки:

```python
LOGIN_URL = "accounts:login"
LOGIN_REDIRECT_URL = "spaces:list"
LOGOUT_REDIRECT_URL = "accounts:login"
```

Пока списка пространств нет, временно можно редиректить на `/admin/`. Тогда в сдаче явно напиши, что редирект временный. На шаге 07 редирект обязан вести на `spaces:list`.

URL приложения `accounts`:

| name | path | view |
| --- | --- | --- |
| `accounts:register` | `register/` | `register` |
| `accounts:login` | `login/` | `login_view` |
| `accounts:logout` | `logout/` | `logout_view` |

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
