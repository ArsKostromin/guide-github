# Шаг 08. Экраны страниц

## Задача

Сделай дерево страниц, просмотр, создание и редактирование. Markdown нужно превратить в HTML.

## Куда класть код

- `pages/views.py`
- `pages/urls.py`
- `pages/forms.py`
- `pages/markdown.py`
- `config/urls.py` или `spaces/urls.py` — подключение `pages.urls`
- `templates/pages/detail.html`
- `templates/pages/form.html`
- `templates/includes/page_tree.html`
- `templates/spaces/detail.html`

## Что должно получиться

`pages/markdown.py`:

- функция `render_markdown(text: str) -> str`;
- markdown → HTML через пакет `markdown`;
- HTML очищается через `bleach`;
- в шаблоне безопасный вывод только после этой функции.

URL:

| name | path | кто |
| --- | --- | --- |
| `pages:create` | `/s/<space_slug>/pages/new/` | `owner`, `editor` |
| `pages:detail` | `/s/<space_slug>/p/<page_slug>/` | участник; черновик — `owner` и `editor` |
| `pages:edit` | `/s/<space_slug>/p/<page_slug>/edit/` | `owner`, `editor` |

Форма страницы: `title`, `parent`, `content`, `status`.  
`slug` строится из `title` так же, как slug пространства, уникальность внутри текущего `space`.

Дерево:

- в `page_tree.html` покажи корневые страницы пространства и их `children`;
- достаточно двух уровней вложенности в шаблоне: корень и дети; более глубокий уровень можно вывести тем же шаблоном рекурсивно, это плюс, но не обязательное требование шага;
- читатель в дереве видит опубликованные страницы;
- редактор и владелец видят ещё черновики.

Страница пространства теперь показывает дерево слева или сверху и текст «Выберите страницу».

Коммит: `feat(pages,ui): дерево, просмотр и правка страниц`.

## Сначала прочитай / посмотри

- [Django: шаблоны и наследование](https://docs.djangoproject.com/en/5.2/ref/templates/language/#template-inheritance)
- [Документация пакета Markdown](https://python-markdown.github.io/)
- [Документация bleach](https://bleach.readthedocs.io/en/latest/)

## Пример из другого проекта

Рендер markdown в wiki:

[django-wiki / `src/wiki/models/article.py`](https://github.com/django-wiki/django-wiki/blob/main/src/wiki/models/article.py)

Смотри метод `Article.render`: markdown превращается в HTML в одном месте. Кэш и плагины оттуда не переносим. У нас рендер живёт в `pages/markdown.py`.

Форма и вывод записи:

[Packt / `blog/models.py`](https://github.com/PacktPublishing/Django-3-by-Example/blob/master/Chapter02/mysite/blog/models.py) — поле `body` как длинный текст. У нас это `Page.content`.

## Ограничения

- HTML из markdown без `bleach` в шаблон не отдавай.
- Редактор WYSIWYG не подключай: достаточно `textarea`.
- Историю ревизий на этом шаге ещё не пишем.

## Как проверить

1. Редактор создаёт корневую страницу и дочернюю.
2. Страница открывается по slug.
3. Markdown вида `# Заголовок` и список отображаются как HTML.
4. Читатель не открывает черновик.
5. Читатель не видит кнопку создания страницы.

## Сдача

```text
Шаг 08 готов.
Коммит: feat(pages,ui): дерево, просмотр и правка страниц
Проверил дерево, markdown, черновик и права на создание.
```
