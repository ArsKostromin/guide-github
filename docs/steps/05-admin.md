# Шаг 05. Админка

## Задача

Зарегистрируй модели в админке Django, чтобы данные можно было создавать руками до появления своих экранов.

## Куда класть код

- `accounts/admin.py` — как показывать `User`
- `spaces/admin.py` — как показывать `Space` и `SpaceMembership`
- `pages/admin.py` — как показывать `Page`, `PageRevision` и `Comment`

Модели в `models.py` на этом шаге не меняй.

## Что должно получиться

| Модель | `list_display` | Файл |
| --- | --- | --- |
| `User` | `username`, `display_name`, `is_staff` | `accounts/admin.py` |
| `Space` | `name`, `slug`, `owner`, `created_at` | `spaces/admin.py` |
| `SpaceMembership` | `space`, `user`, `role`, `created_at` | `spaces/admin.py` |
| `Page` | `title`, `space`, `parent`, `status`, `updated_at` | `pages/admin.py` |
| `PageRevision` | `page`, `author`, `created_at` | `pages/admin.py` |
| `Comment` | `page`, `author`, `created_at` | `pages/admin.py` |

Для `Space` добавь `prepopulated_fields = {"slug": ("name",)}`.  
Для `Page` добавь `list_filter` по `space` и `status`.  
Для `SpaceMembership` добавь `list_filter` по `role`.

Пример каркаса для одного файла:

```python
# spaces/admin.py
from django.contrib import admin
from .models import Space, SpaceMembership

@admin.register(Space)
class SpaceAdmin(admin.ModelAdmin):
    # Колонки в списке пространств
    list_display = ("name", "slug", "owner", "created_at")
    # slug сам заполняется из name, пока печатаешь название
    prepopulated_fields = {"slug": ("name",)}
```

Остальные модели зарегистрируй так же, колонки бери из таблицы выше.

Запуск для проверки:

```bash
# Учебный сервер. Потом открой http://127.0.0.1:8000/admin/
python manage.py runserver
```

Коммит: `feat(admin): регистрация моделей в админке`.

## Сначала прочитай / посмотри

- [Django Girls: админка](https://tutorial.djangogirls.org/ru/django_admin/)
- [Официальный туториал, часть 2, раздел про admin](https://docs.djangoproject.com/en/5.2/intro/tutorial02/#introducing-the-django-admin)
- [Django: ModelAdmin](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/#modeladmin-objects)

## Пример из другого проекта

[django-wiki / `src/wiki/admin.py`](https://github.com/django-wiki/django-wiki/blob/main/src/wiki/admin.py)

Смотри регистрацию моделей и `list_display`. Формы, виджеты редактора и MPTT из этого файла не переносим.

## Ограничения

- Свои HTML-экраны на этом шаге не делаем.
- Кастомный `AdminSite` не создаём: оставляем стандартный `/admin/`.

## Как проверить

1. Запусти сервер.
2. Войди в `/admin/`.
3. Создай пространство, membership, страницу, ревизию и комментарий.
4. Убедись, что списки показывают колонки из таблицы выше.

## Сдача

```text
Шаг 05 готов.
Коммит: feat(admin): регистрация моделей в админке
В /admin/ видны все модели, тестовые записи создаются.
```
