# Шаг 02. Пользователь

## Задача

Напиши кастомную модель пользователя и примени первые миграции.

## Куда класть код

- `accounts/models.py`
- `accounts/admin.py`
- `config/settings.py`

## Что должно получиться

Модель `User` по спецификации [`docs/MODELS.md`](../MODELS.md):

- наследник `AbstractUser`;
- поле `display_name`;
- `__str__` возвращает отображаемое имя.

В `config/settings.py`:

```python
AUTH_USER_MODEL = "accounts.User"
```

Эту строку добавь **до** первого `migrate`.

В `accounts/admin.py` зарегистрируй `User` через `django.contrib.auth.admin.UserAdmin`. Добавь `display_name` в форму пользователя: расширь `UserAdmin.fieldsets` и `add_fieldsets` либо используй `UserAdmin` с дополнительным полем. Минимально достаточно, чтобы `display_name` было видно в админке.

Затем:

```bash
python manage.py makemigrations accounts
python manage.py migrate
python manage.py createsuperuser
```

Коммит: `feat(accounts): кастомная модель User`.

## Сначала прочитай / посмотри

- [Django: свой User](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#substituting-a-custom-user-model)
- [Django: AbstractUser](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#extending-the-existing-user-model)

Читай раздел про `AbstractUser`. Вариант с `AbstractBaseUser` в этом проекте не используем.

## Пример из другого проекта

Документация Django показывает короткий каркас:

```python
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    pass
```

Нам нужен тот же каркас плюс поле `display_name` из [`docs/MODELS.md`](../MODELS.md).

Дополнительно можно открыть обсуждение подстановки модели:

[Django docs: Substituting a custom User model](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#substituting-a-custom-user-model)

## Ограничения

- Логин остаётся по `username`.
- Email как логин не делаем.
- Регистрацию и шаблоны входа оставь на шаг 06.

## Как проверить

```bash
python manage.py check
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Открой `/admin/`, войди суперпользователем, убедись что пользователь открывается и поле `display_name` доступно.

## Сдача

```text
Шаг 02 готов.
Коммит: feat(accounts): кастомная модель User
Миграции на чистой базе прошли.
Суперпользователь входит в /admin/.
```
