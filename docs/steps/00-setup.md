# Шаг 00. Окружение

## Задача

Склонируй этот репозиторий, подготовь окружение Django и сдай шаг через свою ветку. Сам Django-проект на этом шаге ещё не создаём.

После шага в репозитории должно появиться:

```text
guide-github/                 # корень, сюда клонируется репозиторий
├── README.md                 # уже есть, не трогай
├── docs/                     # уже есть, не трогай
└── devbook/                  # эту папку создаёшь ты
    ├── .venv/                # виртуальное окружение, в git не попадает
    └── .gitignore            # список того, что git должен игнорировать
```

`manage.py` и приложения появятся только на шаге 01.

## Что сделать

1. Склонируй репозиторий и создай ветку шага:

```bash
# Скачать репозиторий. Появится папка guide-github/
git clone git@github.com:ArsKostromin/guide-github.git

# Зайти в корень репозитория
cd guide-github

# Встать на основную ветку
git checkout main

# Забрать свежие коммиты с GitHub
git pull origin main

# Создать свою ветку этого шага и перейти на неё
git checkout -b step-00
```

Если GitHub попросит доступ, сначала добавь свой SSH-ключ в свой аккаунт и пришли ревьюеру свой GitHub-логин: без приглашения в репозиторий push не пройдёт.

2. Проверь Python:

```bash
# Показать версию Python. Нужна 3.12 или новее
python3 --version
```

3. Создай каталог Django-проекта внутри репозитория:

```bash
# Папка будущего Django-проекта внутри репозитория
mkdir devbook

# Все следующие команды этого шага выполняются уже внутри devbook/
cd devbook

# Создать виртуальное окружение в папке .venv
python3 -m venv .venv

# Включить окружение. В приглашении терминала должно появиться (.venv)
source .venv/bin/activate

# Обновить установщик пакетов внутри окружения
python -m pip install --upgrade pip

# Поставить именно Django 5.2.20, не последнюю случайную версию
python -m pip install "Django==5.2.20"

# Проверить, что Django виден из этого окружения
python -m django --version
```

Ожидаемый ответ последней команды: `5.2.20`.

4. Создай `devbook/.gitignore`:

```text
.venv/          # виртуальное окружение, у каждого своё
__pycache__/    # кэш Python
*.py[cod]       # скомпилированные файлы Python
db.sqlite3      # локальная база
*.sqlite3       # любые другие файлы SQLite
.env            # секреты, если появятся позже
```

Строки после `#` в сам файл `.gitignore` не копируй: git считает комментарием только строки, которые начинаются с `#`. Правильный файл:

```text
# Виртуальное окружение Python
.venv/

# Кэш и скомпилированные файлы Python
__pycache__/
*.py[cod]

# Локальная база SQLite
db.sqlite3
*.sqlite3

# Секреты
.env
```

5. Закоммить и отправь свою ветку:

```bash
# Вернуться в корень репозитория: git-команды выполняются отсюда
cd ..

# Добавить в коммит только .gitignore. Папку .venv git не возьмёт
git add devbook/.gitignore

# Проверить список файлов перед коммитом
git status

# Записать коммит по правилам docs/COMMITS.md
git commit -m "$(cat <<'EOF'
chore(setup): окружение Django 5.2

Создан каталог devbook, venv и .gitignore

Шаг 00
EOF
)"

# Отправить ветку step-00 на GitHub
git push -u origin step-00
```

`.venv` в коммит не попадает: его закрывает `.gitignore`.

6. Открой Pull Request из `step-00` в `main`. Подробности: [`docs/GIT.md`](../GIT.md).

## Сначала прочитай / посмотри

- [Установка Django](https://docs.djangoproject.com/en/5.2/topics/install/)
- [Django Girls: установка, коротко про venv](https://tutorial.djangogirls.org/ru/installation/)
- [GitHub: создать Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

## Как проверить

```bash
# Зайти в папку проекта
cd devbook

# Снова включить окружение, если терминал открыт заново
source .venv/bin/activate

# Django должен ответить 5.2.20
python -m django --version

# Какие файлы изменены
git status

# Должно напечатать step-00
git branch --show-current

# Должен быть origin на guide-github
git remote -v
```

Текущая ветка: `step-00`.  
Remote: `git@github.com:ArsKostromin/guide-github.git`.

## Сдача

Открой Pull Request в `main` и напиши:

```text
Шаг 00 готов.
Ветка: step-00
Python: <версия>
Django: 5.2.20
```
