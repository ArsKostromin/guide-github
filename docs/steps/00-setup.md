# Шаг 00. Окружение

## Задача

Подготовь локальное окружение для Django-проекта. Сам проект на этом шаге ещё не создаём.

## Что сделать

1. Проверь Python:

```bash
python3 --version
```

Нужна версия 3.12 или новее.

2. Создай каталог проекта рядом с гайдом или в месте, о котором договоришься с ревьюером. Имя каталога: `devbook`.

3. Внутри `devbook` создай виртуальное окружение и поставь Django:

```bash
cd devbook
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "Django==5.2.20"
python -m django --version
```

Ожидаемый ответ последней команды: `5.2.20`.

4. Создай `.gitignore`:

```text
.venv/
__pycache__/
*.py[cod]
db.sqlite3
*.sqlite3
.env
```

5. Инициализируй локальный git:

```bash
git init
git add .gitignore
git commit -m "step 00: setup"
```

Remote не добавляй.

## Сначала прочитай / посмотри

- [Установка Django](https://docs.djangoproject.com/en/5.2/topics/install/)
- [Django Girls: установка, коротко про venv](https://tutorial.djangogirls.org/ru/installation/)

## Как проверить

```bash
source .venv/bin/activate
python -m django --version
git status
git remote -v
```

`git remote -v` должен быть пустым.

## Сдача

```text
Шаг 00 готов.
Python: <версия>
Django: 5.2.20
Каталог проекта: <путь>
Remote нет.
```
