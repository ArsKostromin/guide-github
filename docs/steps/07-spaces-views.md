# Шаг 07. Экраны пространств

## Задача

Сделай список пространств, создание пространства и управление участниками.

## Куда класть код

- `spaces/views.py` — функции списка, создания, страницы пространства и участников
- `spaces/urls.py` — адреса пространств; файл создай сам
- `spaces/forms.py` — форма пространства и форма добавления участника
- `spaces/permissions.py` — проверки членства и роли; файл создай сам
- `config/urls.py` — подключить `spaces.urls` на корень `/`
- `templates/spaces/list.html` — список пространств
- `templates/spaces/detail.html` — страница одного пространства
- `templates/spaces/form.html` — создание пространства
- `templates/spaces/members.html` — участники и форма добавления

## Что должно получиться

`spaces/permissions.py` содержит функции:

- `get_membership(user, space)` — membership или `None`;
- `require_membership(user, space)` — membership или исключение, которое view превратит в 404;
- `require_role(user, space, roles)` — проверка роли.

Подключение в `config/urls.py`:

```python
# Адреса пространств начинаются с корня сайта: /
path("", include("spaces.urls")),
```

URL:

| name | path | кто | шаблон |
| --- | --- | --- | --- |
| `spaces:list` | `/` | авторизованный | `templates/spaces/list.html` |
| `spaces:create` | `/spaces/new/` | авторизованный | `templates/spaces/form.html` |
| `spaces:detail` | `/s/<slug>/` | участник | `templates/spaces/detail.html` |
| `spaces:members` | `/s/<slug>/members/` | владелец | `templates/spaces/members.html` |

Правила:

- все эти view требуют вход;
- при создании пространства slug строится из `name` через `django.utils.text.slugify`; если slug занят, добавь суффикс `-2`, `-3` и так далее;
- создатель становится `owner` и в `Space.owner`, и в `SpaceMembership`;
- список показывает пространства, где текущий пользователь есть в membership;
- владелец добавляет участника по `username` и выбирает роль `editor` или `viewer`;
- владельца через эту форму не назначаем;
- страница пространства пока показывает название, описание и заготовку под дерево страниц: текст «Страницы появятся на шаге 08».

`LOGIN_REDIRECT_URL` должен вести на `spaces:list`.

Коммит: `feat(spaces,ui): список, создание пространства и участники`.

## Сначала прочитай / посмотри

- [Официальный туториал, часть 3: views и URL](https://docs.djangoproject.com/en/5.2/intro/tutorial03/)
- [Django: декоратор `login_required`](https://docs.djangoproject.com/en/5.2/topics/auth/default/#the-login-required-decorator)
- [Django: `get_object_or_404`](https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/#get-object-or-404)

## Пример из другого проекта

[Официальный туториал Django, `polls/views.py` в части 3](https://docs.djangoproject.com/en/5.2/intro/tutorial03/#write-views-that-actually-do-something)

Смотри, как view достаёт объект, кладёт его в шаблон и возвращает `render`. Логику пространств пиши по этому шагу.

## Ограничения

- Удаление пространства не делаем.
- Смену slug не делаем.
- Приглашения по email не делаем: только существующий `username`.

## Как проверить

1. Пользователь A создаёт пространство `Team`.
2. Пользователь B не видит `Team` в списке и не открывает `/s/team/`.
3. A добавляет B как `viewer`.
4. B видит пространство.
5. B не открывает `/s/team/members/`.

## Сдача

```text
Шаг 07 готов.
Коммит: feat(spaces,ui): список, создание пространства и участники
Проверил создание пространства, список и добавление участника.
```
