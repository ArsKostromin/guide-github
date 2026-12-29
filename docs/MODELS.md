# Модели DevBook

Имена моделей, полей и связей фиксированы. На ревью сверяем этот файл.

Пользователь проекта — `accounts.User`. Во всех `ForeignKey` на пользователя используй `settings.AUTH_USER_MODEL`.

## `accounts.User`

Файл: `accounts/models.py`  
Базовый класс: `django.contrib.auth.models.AbstractUser`

| Поле | Тип | Параметры |
| --- | --- | --- |
| `display_name` | `CharField` | `max_length=80`, `blank=True` |

Остальные поля приходят из `AbstractUser`: `username`, `password`, `email` и служебные поля Django.

Метод `__str__`: вернуть `display_name`, если оно заполнено, иначе `username`.

В `config/settings.py` обязательно:

```python
# Без этой строки Django создаст стандартного User, и потом модели придётся ломать
AUTH_USER_MODEL = "accounts.User"
```

Эту настройку ставим **до** первой команды `migrate`.

## `spaces.Space`

Файл: `spaces/models.py`

| Поле | Тип | Параметры |
| --- | --- | --- |
| `name` | `CharField` | `max_length=120` |
| `slug` | `SlugField` | `max_length=140`, `unique=True` |
| `description` | `TextField` | `blank=True` |
| `owner` | `ForeignKey` | `settings.AUTH_USER_MODEL`, `on_delete=CASCADE`, `related_name="owned_spaces"` |
| `created_at` | `DateTimeField` | `auto_now_add=True` |
| `updated_at` | `DateTimeField` | `auto_now=True` |

`Meta.ordering`: `["name"]`  
`__str__`: `name`

## `spaces.SpaceMembership`

Файл: `spaces/models.py`

| Поле | Тип | Параметры |
| --- | --- | --- |
| `space` | `ForeignKey` | `Space`, `on_delete=CASCADE`, `related_name="memberships"` |
| `user` | `ForeignKey` | `settings.AUTH_USER_MODEL`, `on_delete=CASCADE`, `related_name="space_memberships"` |
| `role` | `CharField` | `max_length=16`, choices ниже, `default="viewer"` |
| `created_at` | `DateTimeField` | `auto_now_add=True` |

Роли. Эти константы живут в `spaces/models.py` рядом с `SpaceMembership`:

```python
# Владелец пространства: участники, настройки, все страницы
ROLE_OWNER = "owner"
# Редактор: создаёт и правит страницы
ROLE_EDITOR = "editor"
# Читатель: видит только опубликованные страницы
ROLE_VIEWER = "viewer"
```

`Meta.constraints`: уникальная пара `(space, user)`, имя ограничения `unique_space_user`.  
`Meta.ordering`: `["space_id", "user_id"]`  
`__str__`: `"<username> @ <space.slug> (<role>)"`

## `pages.Page`

Файл: `pages/models.py`

| Поле | Тип | Параметры |
| --- | --- | --- |
| `space` | `ForeignKey` | `spaces.Space`, `on_delete=CASCADE`, `related_name="pages"` |
| `parent` | `ForeignKey` | `"self"`, `on_delete=CASCADE`, `null=True`, `blank=True`, `related_name="children"` |
| `title` | `CharField` | `max_length=200` |
| `slug` | `SlugField` | `max_length=220` |
| `content` | `TextField` | `blank=True`, хранит markdown |
| `author` | `ForeignKey` | `settings.AUTH_USER_MODEL`, `on_delete=SET_NULL`, `null=True`, `related_name="pages"` |
| `status` | `CharField` | `max_length=16`, choices `draft` / `published`, `default="draft"` |
| `created_at` | `DateTimeField` | `auto_now_add=True` |
| `updated_at` | `DateTimeField` | `auto_now=True` |

Статусы. Эти константы живут в `pages/models.py` рядом с `Page`:

```python
# Черновик: видят owner и editor
STATUS_DRAFT = "draft"
# Опубликовано: видят все участники пространства
STATUS_PUBLISHED = "published"
```

`Meta.constraints`: уникальная пара `(space, slug)`, имя `unique_space_page_slug`.  
`Meta.ordering`: `["title"]`  
`__str__`: `title`

Метод `clean()`:

- если `parent` задан, `parent.space_id` должен совпадать с `space_id`;
- страница не может быть родителем самой себе.

Slug страницы уникален внутри пространства. В разных пространствах одинаковый `slug` допустим.

## `pages.PageRevision`

Файл: `pages/models.py`

| Поле | Тип | Параметры |
| --- | --- | --- |
| `page` | `ForeignKey` | `Page`, `on_delete=CASCADE`, `related_name="revisions"` |
| `title` | `CharField` | `max_length=200` |
| `content` | `TextField` | `blank=True` |
| `author` | `ForeignKey` | `settings.AUTH_USER_MODEL`, `on_delete=SET_NULL`, `null=True`, `related_name="page_revisions"` |
| `note` | `CharField` | `max_length=200`, `blank=True` |
| `created_at` | `DateTimeField` | `auto_now_add=True` |

`Meta.ordering`: `["-created_at"]`  
`__str__`: `"<page.slug> @ <created_at>"`

Ревизия хранит снимок `title` и `content` на момент сохранения. Текущий текст страницы остаётся в `Page`.

## `pages.Comment`

Файл: `pages/models.py`

| Поле | Тип | Параметры |
| --- | --- | --- |
| `page` | `ForeignKey` | `Page`, `on_delete=CASCADE`, `related_name="comments"` |
| `author` | `ForeignKey` | `settings.AUTH_USER_MODEL`, `on_delete=CASCADE`, `related_name="page_comments"` |
| `body` | `TextField` | без `blank=True` |
| `created_at` | `DateTimeField` | `auto_now_add=True` |
| `updated_at` | `DateTimeField` | `auto_now=True` |

`Meta.ordering`: `["created_at"]`  
`__str__`: `"Comment by <author> on <page>"`

## Связи коротко

```text
User 1──* Space                 # один пользователь может владеть несколькими пространствами
User *──* Space                 # членство: пользователь входит в пространство через SpaceMembership
Space 1──* Page                 # в пространстве много страниц
Page 1──* Page                  # parent → children: дерево страниц
Page 1──* PageRevision          # у страницы много снимков истории
Page 1──* Comment               # у страницы много комментариев
User 1──* Page                  # автор страницы
User 1──* Comment               # автор комментария
```

## Миграции

- Модели `accounts` — шаг 02.
- Модели `spaces` — шаг 03.
- Модели `pages` — шаг 04.
- После шага 04 схема данных первой версии считается закрытой. Новые поля без отдельного решения ревьюера не добавляем.
