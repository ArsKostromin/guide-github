# DevBook

DevBook — внутренняя база знаний команды. По смыслу это документы из Kaiten или wiki у репозитория на GitHub: пространства, дерево страниц, markdown, участники и история правок.

Этот репозиторий — **гайд**. Код проекта пишет исполнитель. Архитектуру, имена приложений, пути файлов и модели задаём мы. Ревьюер принимает каждый шаг отдельно.

На GitHub пока ничего не выкладываем. Работаем локально.

## Кто что делает

| Роль | Задача |
| --- | --- |
| Исполнитель | Идёт по шагам строго по порядку, сдаёт шаг на ревью, правит замечания |
| Ревьюер | Сверяет шаг с гайдом и чеклистом в [`docs/REVIEW.md`](docs/REVIEW.md) |

Правила работы: [`docs/HOW_WE_WORK.md`](docs/HOW_WE_WORK.md).  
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
| 00 | [Окружение](docs/steps/00-setup.md) | Python, venv, Django 5.2 LTS, локальный git |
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

## С чего начать исполнителю

1. Прочитай [`docs/HOW_WE_WORK.md`](docs/HOW_WE_WORK.md).
2. Прочитай [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) целиком.
3. Открой [`docs/steps/00-setup.md`](docs/steps/00-setup.md) и сделай только его.
