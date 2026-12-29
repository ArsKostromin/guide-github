# Шаг 03. Модели пространств

Это образец того, как выглядит задача в DevBook: что сделать, куда положить код, что прочитать, какой чужой файл открыть, как проверить.

## Задача

Напиши модели пространств.

## Куда класть код

Только файл `spaces/models.py`. После `makemigrations` появится ещё файл в `spaces/migrations/` — его тоже коммить.

Другие приложения на этом шаге не трогай. Представления и шаблоны ещё не нужны.

## Что должно получиться

Две модели, поля как в [`docs/MODELS.md`](../MODELS.md):

1. `Space` — пространство знаний.
2. `SpaceMembership` — участник пространства и его роль.

Обязательно:

- `ForeignKey` на пользователя через `settings.AUTH_USER_MODEL`;
- `related_name` как в спецификации;
- роли `owner`, `editor`, `viewer`;
- уникальность пары `(space, user)`;
- `__str__` у обеих моделей.

После моделей выполни из `devbook/`:

```bash
# Создать миграцию по новым моделям spaces
python manage.py makemigrations spaces

# Создать таблицы Space и SpaceMembership в базе
python manage.py migrate
```

Файл миграции из `spaces/migrations/` входит в сдачу.

## Сначала прочитай / посмотри

Короткая статья:

- [Модели Django — Django Girls](https://tutorial.djangogirls.org/ru/django_models/)

Связи между моделями:

- [MDN: модели Django](https://developer.mozilla.org/ru/docs/Learn_web_development/Extensions/Server-side/Django/Models)

`ForeignKey` и `unique`:

- [Django: поля моделей](https://docs.djangoproject.com/en/5.2/ref/models/fields/)
- [Django: ограничения](https://docs.djangoproject.com/en/5.2/ref/models/constraints/)

Разбор первой модели:

- [SelfEdu: что такое БД, SQL и ORM](https://proproprogs.ru/django4/django4-chto-takoe-bd-sql-i-orm-sozdanie-pervoy-modeli)

## Пример из другого проекта

Открой файл:

[PacktPublishing / Django-3-by-Example / `blog/models.py`](https://github.com/PacktPublishing/Django-3-by-Example/blob/master/Chapter02/mysite/blog/models.py)

Смотри только приёмы:

- класс модели наследуется от `models.Model`;
- `author = models.ForeignKey(...)`;
- `related_name="blog_posts"` и `related_name="comments"`;
- `on_delete=models.CASCADE`;
- `status` через `choices`;
- `class Meta` и `__str__`.

В том файле блог: `Post` и `Comment`. У нас пространство и участник. Имена, поля и связи бери из [`docs/MODELS.md`](../MODELS.md). Пакет `taggit` из примера не подключай.

## Ограничения

- Модели называются `Space` и `SpaceMembership`.
- Поле роли называется `role`.
- Отдельное приложение для участников не создавай.
- Стандартный `User` напрямую не импортируй: только `settings.AUTH_USER_MODEL`.

## Как проверить

```bash
# Модели и настройки без ошибок
python manage.py check

# Если модель поменял ещё раз — новая миграция
python manage.py makemigrations spaces

# Таблицы на месте
python manage.py migrate

# Открыть интерактивную оболочку Django
python manage.py shell
```

В shell создай пользователя, пространство и membership. Повторная membership с той же парой `(space, user)` должна дать ошибку уникальности.

## Сдача

Напиши ревьюеру:

```text
Шаг 03 готов.
Коммит: feat(spaces): модели Space и SpaceMembership
Миграции применились.
В shell создал Space и SpaceMembership.
```

Ревьюер сверяет модели с [`docs/MODELS.md`](../MODELS.md) и чеклистом [`docs/REVIEW.md`](../REVIEW.md).
