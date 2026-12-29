# Шаг 04. Модели страниц

## Задача

Напиши модели страниц, ревизий и комментариев.

## Куда класть код

Только файл `pages/models.py`. После миграции появится файл в `pages/migrations/`.

## Что должно получиться

Три модели по [`docs/MODELS.md`](../MODELS.md):

1. `Page` — страница пространства, markdown в `content`, дерево через `parent`.
2. `PageRevision` — снимок заголовка и текста.
3. `Comment` — комментарий к странице.

Обязательно:

- `Page.parent` ссылается на `"self"`;
- slug уникален внутри пространства;
- `Page.clean()` проверяет, что родитель из того же пространства и что страница не ссылается на себя;
- статусы `draft` и `published`;
- у ревизии есть `note`.

После моделей:

```bash
# Создать миграцию по моделям pages
python manage.py makemigrations pages

# Создать таблицы Page, PageRevision и Comment
python manage.py migrate
```

Коммит: `feat(pages): модели Page, PageRevision и Comment`.

## Сначала прочитай / посмотри

- [Django Girls: модели](https://tutorial.djangogirls.org/ru/django_models/)
- [Django: связь модели с самой собой](https://docs.djangoproject.com/en/5.2/ref/models/fields/#foreignkey)
- [Django: валидация модели, метод `clean`](https://docs.djangoproject.com/en/5.2/ref/models/instances/#validating-objects)

В статье Django Girls модель одна — `Post`. Нам нужны три связанные модели и дерево страниц.

## Пример из другого проекта

Связь «запись → комментарий» и статус публикации:

[PacktPublishing / Django-3-by-Example / `blog/models.py`](https://github.com/PacktPublishing/Django-3-by-Example/blob/master/Chapter02/mysite/blog/models.py)

Смотри `Post.status`, `Comment.post`, `related_name="comments"`.

Ревизии wiki-статьи:

[django-wiki / `src/wiki/models/article.py`](https://github.com/django-wiki/django-wiki/blob/main/src/wiki/models/article.py)

Смотри класс `ArticleRevision`: ссылка на статью, `title`, `content`, пользователь, даты. Остальной файл большой: сигналы, кэш и права оттуда не переносим.

Дерево страниц:

[django-wiki / `src/wiki/models/urlpath.py`](https://github.com/django-wiki/django-wiki/blob/main/src/wiki/models/urlpath.py)

Смотри поле `parent`. У django-wiki дерево сложнее и завязано на MPTT. Мы делаем обычный `ForeignKey("self")`.

## Ограничения

- Все три модели живут в `pages/models.py`.
- Пакет MPTT не подключай.
- Текущий текст страницы хранится в `Page`. Ревизия — история, её пишет шаг 09. На этом шаге достаточно модели.

## Как проверить

```bash
python manage.py check
python manage.py migrate
# Оболочка, чтобы руками создать объекты
python manage.py shell
```

В shell:

1. Создай страницу в пространстве.
2. Создай дочернюю страницу с `parent`.
3. Попробуй назначить родителем страницу из другого пространства и вызови `full_clean()` — должна быть ошибка валидации.
4. Создай `PageRevision` и `Comment`.

## Сдача

```text
Шаг 04 готов.
Коммит: feat(pages): модели Page, PageRevision и Comment
Миграции применились.
Проверил дерево, ревизию, комментарий и clean() у Page.
```
