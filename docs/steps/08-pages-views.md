# Шаг 08. Экраны страниц

## Задача

Сделай дерево страниц, просмотр, создание и редактирование. Markdown нужно превратить в HTML.

## Куда класть код

- `pages/views.py` — создание, просмотр и правка страницы
- `pages/urls.py` — адреса страниц; файл создай сам
- `pages/forms.py` — форма страницы
- `pages/markdown.py` — функция `render_markdown`; файл создай сам
- `config/urls.py` или `spaces/urls.py` — подключение `pages.urls`
- `templates/pages/detail.html` — просмотр страницы
- `templates/pages/form.html` — создание и редактирование
- `templates/includes/page_tree.html` — дерево страниц
- `templates/spaces/detail.html` — сюда вставь дерево вместо заглушки шага 07

## Что должно получиться

`pages/markdown.py`:

```python
def render_markdown(text: str) -> str:
    # 1. markdown превращает текст страницы в HTML
    # 2. bleach вырезает опасные теги
    # 3. view отдаёт в шаблон уже очищенную строку
    ...
```

Многоточие в файл не пиши: это место для твоего кода.

- функция `render_markdown(text: str) -> str`;
- markdown → HTML через пакет `markdown`;
- HTML очищается через `bleach`;
- в шаблоне безопасный вывод только после этой функции.

URL:

| name | path | кто | шаблон |
| --- | --- | --- | --- |
| `pages:create` | `/s/<space_slug>/pages/new/` | `owner`, `editor` | `templates/pages/form.html` |
| `pages:detail` | `/s/<space_slug>/p/<page_slug>/` | участник; черновик — `owner` и `editor` | `templates/pages/detail.html` |
| `pages:edit` | `/s/<space_slug>/p/<page_slug>/edit/` | `owner`, `editor` | `templates/pages/form.html` |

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
