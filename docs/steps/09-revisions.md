# Шаг 09. История страницы

## Задача

При каждом сохранении страницы пиши ревизию и покажи историю.

## Куда класть код

- `pages/views.py`
- `pages/urls.py`
- `pages/forms.py`
- `templates/pages/form.html`
- `templates/pages/history.html`
- `templates/pages/detail.html`

## Что должно получиться

- В форму редактирования добавь необязательное поле `note`.
- После успешного создания страницы создаётся первая `PageRevision`.
- После успешного сохранения правок создаётся новая `PageRevision` с текущими `title`, `content`, `author` и `note`.
- URL истории: `pages:history` → `/s/<space_slug>/p/<page_slug>/history/`.
- Историю видит любой участник, у которого есть доступ к самой странице.
- На странице истории список ревизий: дата, автор, заметка, заголовок.
- Откат к старой ревизии в v1 не делаем. На detail страницы нужна ссылка «История».

Коммит: `step 09: revisions`.

## Сначала прочитай / посмотри

- [Django: создание объектов в ORM](https://docs.djangoproject.com/en/5.2/topics/db/queries/#creating-objects)
- [Django Girls: ORM](https://tutorial.djangogirls.org/ru/django_orm/)

## Пример из другого проекта

[django-wiki / `src/wiki/models/article.py`](https://github.com/django-wiki/django-wiki/blob/main/src/wiki/models/article.py)

Смотри `ArticleRevision` и идею `add_revision`: новое сохранение добавляет снимок, текущий текст статьи остаётся доступен отдельно. Сигналы из django-wiki не копируем. Ревизию создаём явно во view после `form.save()`.

## Ограничения

- Ревизию пишет view, сигналы Django не используем.
- Поля `Page` по-прежнему хранят актуальный текст.

## Как проверить

1. Создай страницу — в истории одна запись.
2. Измени текст с заметкой «уточнил установку» — в истории две записи, свежая сверху.
3. Читатель открывает историю опубликованной страницы.

## Сдача

```text
Шаг 09 готов.
Коммит: step 09: revisions
После двух сохранений в истории две ревизии.
```
