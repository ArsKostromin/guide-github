# DevBook

DevBook — внутренняя база знаний команды. По смыслу это документы из Kaiten или wiki у репозитория на GitHub: пространства, дерево страниц, markdown, участники и история правок.

Этот репозиторий — **гайд и рабочая папка проекта**: [ArsKostromin/guide-github](https://github.com/ArsKostromin/guide-github). Код проекта пишет исполнитель в каталоге `devbook/`. Архитектуру, имена приложений, пути файлов и модели задаём мы.

Исполнитель коммитит в свою ветку и открывает Pull Request. Ревьюер смотрит PR и только после принятия делает merge в `main`.

## Кто что делает

| Роль | Задача |
| --- | --- |
| Исполнитель | Клонирует этот репозиторий, идёт по шагам, пушит коммиты в свою ветку, открывает PR |
| Ревьюер | Смотрит PR, сверяет шаг с гайдом и чеклистом в [`docs/REVIEW.md`](docs/REVIEW.md), пропускает принятое в `main` |

Правила работы: [`docs/HOW_WE_WORK.md`](docs/HOW_WE_WORK.md).  
Git и ветки: [`docs/GIT.md`](docs/GIT.md).  
Оформление коммитов: [`docs/COMMITS.md`](docs/COMMITS.md).  
Каркас проекта: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).  
Схема данных: [`docs/MODELS.md`](docs/MODELS.md).

## Как выглядит задача

Каждый шаг устроен одинаково:

1. Что сделать.
2. Куда класть файлы.
3. Короткая статья или видео по теме.
4. Пример из другого проекта — смотреть идею, код DevBook писать по нашей спецификации.
5. Как проверить.
6. Что сдать на ревью.

Пример формулировки шага:

> **Напиши модели.**
>
> Файлы: `spaces/models.py`.
>
> Статья: [Модели Django — Django Girls](https://tutorial.djangogirls.org/ru/django_models/).
>
> Видео / разбор: [Что такое БД, SQL и ORM. Создание первой модели](https://proproprogs.ru/django4/django4-chto-takoe-bd-sql-i-orm-sozdanie-pervoy-modeli).
>
> Пример из другого проекта: [`blog/models.py` из Django 3 by Example](https://github.com/PacktPublishing/Django-3-by-Example/blob/master/Chapter02/mysite/blog/models.py).  
> Смотри, как объявлены `Post`, `Comment`, `ForeignKey`, `related_name` и `__str__`. Поля и имена моделей бери из [`docs/MODELS.md`](docs/MODELS.md).

Полный текст этого шага: [`docs/steps/03-spaces-models.md`](docs/steps/03-spaces-models.md).

## Порядок шагов

Исполнитель открывает только текущий шаг. Следующий шаг начинается после ревью.

| Шаг | Файл | Результат |
| --- | --- | --- |
| 00 | [Окружение](docs/steps/00-setup.md) | Клон репозитория, Python, venv, Django 5.2 LTS, ветка `step-00` |
| 01 | [Каркас проекта](docs/steps/01-project.md) | `devbook/`, пакет `config`, пустые приложения |
| 02 | [Пользователь](docs/steps/02-accounts.md) | Кастомная модель `User`, первая миграция |
| 03 | [Модели пространств](docs/steps/03-spaces-models.md) | `Space`, `SpaceMembership` |
| 04 | [Модели страниц](docs/steps/04-pages-models.md) | `Page`, `PageRevision`, `Comment` |
| 05 | [Админка](docs/steps/05-admin.md) | Модели видны в `/admin/` |
| 06 | [Вход и шаблоны](docs/steps/06-auth-views.md) | Регистрация, логин, базовый шаблон |
| 07 | [Пространства](docs/steps/07-spaces-views.md) | Список, создание, участники |
| 08 | [Страницы](docs/steps/08-pages-views.md) | Дерево, просмотр, создание, правка |
| 09 | [История](docs/steps/09-revisions.md) | Ревизии при каждом сохранении |
| 10 | [Комментарии](docs/steps/10-comments.md) | Комментарии на странице |
| 11 | [Поиск и права](docs/steps/11-search-permissions.md) | Поиск внутри пространства, роли |

## Что получится в конце

- Регистрация и вход.
- Пространство знаний со slug в URL.
- Роли: владелец, редактор, читатель.
- Дерево страниц с markdown.
- Черновик и опубликованная страница.
- История версий.
- Комментарии.
- Поиск по страницам пространства.

Стек: Python 3.12+, Django 5.2.20 LTS, SQLite, шаблоны Django. Без React, без DRF, без Docker.

## Карта этого репозитория

После клонирования у тебя будет такая папка. Пока шаги 00–01 не сделаны, каталога `devbook/` ещё нет: его создаёшь ты.

```text
guide-github/                 # корень репозитория, здесь лежит гайд
├── README.md                 # вход: кто что делает и порядок шагов
├── docs/                     # все правила и задания
│   ├── HOW_WE_WORK.md        # как сдавать шаг и чего нельзя делать самому
│   ├── GIT.md                # clone, ветка, push, Pull Request
│   ├── COMMITS.md            # как писать сообщение коммита
│   ├── ARCHITECTURE.md       # какие папки и файлы должны появиться в devbook/
│   ├── MODELS.md             # какие модели, поля и связи писать
│   ├── REVIEW.md             # чеклист ревьюера
│   └── steps/                # задания по одному шагу
│       ├── 00-setup.md
│       └── ...
└── devbook/                  # Django-проект, его создаёт исполнитель с шага 00
```

Код Django пишется только внутри `devbook/`. Файлы в `docs/` не переписывай: это задания, не код проекта.

## С чего начать исполнителю

1. Прочитай [`docs/HOW_WE_WORK.md`](docs/HOW_WE_WORK.md), [`docs/GIT.md`](docs/GIT.md) и [`docs/COMMITS.md`](docs/COMMITS.md).
2. Прочитай [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) целиком.
3. Открой [`docs/steps/00-setup.md`](docs/steps/00-setup.md) и сделай только его.
