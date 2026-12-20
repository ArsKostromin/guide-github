# Шаг 00. Окружение

## Задача

Склонируй этот репозиторий, подготовь окружение Django и сдай шаг через свою ветку. Сам Django-проект на этом шаге ещё не создаём.

## Что сделать

1. Склонируй репозиторий и создай ветку шага:

```bash
git clone git@github.com:ArsKostromin/guide-github.git
cd guide-github
git checkout main
git pull origin main
git checkout -b step-00
```

Если GitHub попросит доступ, сначала добавь свой SSH-ключ в свой аккаунт и пришли ревьюеру свой GitHub-логин: без приглашения в репозиторий push не пройдёт.

2. Проверь Python:

```bash
python3 --version
```

Нужна версия 3.12 или новее.

3. Создай каталог Django-проекта внутри репозитория:

```bash
mkdir devbook
cd devbook
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "Django==5.2.20"
python -m django --version
```

Ожидаемый ответ последней команды: `5.2.20`.

4. Создай `devbook/.gitignore`:

```text
.venv/
__pycache__/
*.py[cod]
db.sqlite3
*.sqlite3
.env
```

5. Закоммить и отправь свою ветку:

```bash
cd ..
git add devbook/.gitignore
git status
git commit -m "$(cat <<'EOF'
chore(setup): окружение Django 5.2

Создан каталог devbook, venv и .gitignore

Шаг 00
EOF
)"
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
cd devbook
source .venv/bin/activate
python -m django --version
git status
git branch --show-current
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
