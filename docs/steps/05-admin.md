# Шаг 05. Админка

## Задача

Зарегистрируй модели в админке Django, чтобы данные можно было создавать руками до появления своих экранов.

## Куда класть код

- `accounts/admin.py`
- `spaces/admin.py`
- `pages/admin.py`

## Что должно получиться

| Модель | `list_display` |
| --- | --- |
| `User` | `username`, `display_name`, `is_staff` |
| `Space` | `name`, `slug`, `owner`, `created_at` |
| `SpaceMembership` | `space`, `user`, `role`, `created_at` |
| `Page` | `title`, `space`, `parent`, `status`, `updated_at` |
| `PageRevision` | `page`, `author`, `created_at` |
| `Comment` | `page`, `author`, `created_at` |

Для `Space` добавь `prepopulated_fields = {"slug": ("name",)}`.  
Для `Page` добавь `list_filter` по `space` и `status`.  
Для `SpaceMembership` добавь `list_filter` по `role`.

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
