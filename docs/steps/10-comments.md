# Шаг 10. Комментарии

## Задача

Добавь комментарии на страницу документа.

## Куда класть код

- `pages/forms.py`
- `pages/views.py`
- `templates/pages/detail.html`

Отдельный URL для комментария не обязателен. Комментарий можно принимать POST-запросом на `pages:detail`. Если делаешь отдельный URL, имя: `pages:comment_create`, путь: `/s/<space_slug>/p/<page_slug>/comments/`.

## Что должно получиться

- Форма комментария: одно поле `body`.
- Комментарий может оставить любой участник пространства, у которого есть доступ к странице.
- Список комментариев на `pages/detail.html` под текстом страницы, порядок `created_at` по возрастанию.
- Автор комментария — текущий пользователь.
- Пустой комментарий форма не принимает.

Коммит: `step 10: comments`.

## Сначала прочитай / посмотри

- [Django: формы в view](https://docs.djangoproject.com/en/5.2/topics/forms/#the-view)
- [MDN: модели, связь один-ко-многим](https://developer.mozilla.org/ru/docs/Learn_web_development/Extensions/Server-side/Django/Models)

## Пример из другого проекта

[PacktPublishing / Django-3-by-Example / `blog/models.py`](https://github.com/PacktPublishing/Django-3-by-Example/blob/master/Chapter02/mysite/blog/models.py)

Смотри модель `Comment` и `related_name="comments"`. У нас автор — пользователь системы, поля `name` и `email` из того примера не нужны.

## Ограничения

- Редактирование и удаление комментариев в v1 не делаем.
- Вложенные ответы не делаем.

## Как проверить

1. Участник открывает опубликованную страницу и пишет комментарий.
2. Комментарий появляется внизу с именем автора.
3. Гость комментарий оставить не может.

## Сдача

```text
Шаг 10 готов.
Коммит: step 10: comments
Комментарий сохраняется и виден на странице.
```
