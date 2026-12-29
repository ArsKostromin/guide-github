# Git: ветки, коммиты, ревью

Репозиторий один: [ArsKostromin/guide-github](https://github.com/ArsKostromin/guide-github).

Исполнитель работает в своей ветке. В `main` попадает только то, что принял ревьюер.

## Роли

| Кто | Что делает в git |
| --- | --- |
| Исполнитель | Клонирует репозиторий, коммитит в свою ветку, открывает Pull Request в `main` |
| Ревьюер (`ArsKostromin`) | Смотрит PR, просит правки или делает merge в `main` |

Прямой `git push origin main` исполнителю запрещён.

## Один раз: клонировать репозиторий

Нужен свой GitHub-аккаунт и SSH-ключ, добавленный в этот аккаунт.

```bash
# Скачать репозиторий с GitHub. Появится папка guide-github/
git clone git@github.com:ArsKostromin/guide-github.git

# Зайти в корень репозитория: здесь лежат README.md, docs/ и позже devbook/
cd guide-github

# Переключиться на основную ветку, от которой начинаются все шаги
git checkout main

# Забрать свежие коммиты с GitHub, если ревьюер уже что-то принял
git pull origin main
```

Код Django лежит в каталоге `devbook/` внутри этого же репозитория.

## Каждый шаг

Перед шагом обнови `main` и создай ветку шага:

```bash
# Вернуться на основную ветку
git checkout main

# Подтянуть принятые шаги
git pull origin main

# Создать свою ветку шага и сразу на неё перейти
# Для шага 01 имя будет step-01, для шага 02 — step-02
git checkout -b step-00
```

Имя ветки совпадает с номером шага: `step-00`, `step-01`, `step-02`.

Сообщение коммита оформляй по [`COMMITS.md`](COMMITS.md).

После работы:

```bash
# Положить изменённые файлы в коммит
git add .

# Проверить, что в коммит не попали .venv, db.sqlite3 и прочий мусор
git status

# Записать коммит. Текст внутри EOF — сообщение по COMMITS.md
git commit -m "$(cat <<'EOF'
chore(setup): окружение Django 5.2

Создан каталог devbook, venv и .gitignore

Шаг 00
EOF
)"

# Отправить свою ветку на GitHub. В main этот push не идёт
git push -u origin step-00
```

Потом на GitHub: **Compare & pull request**. Base: `main`. Compare: `step-00`.

В описании PR:

```text
Шаг 00 готов.
Проверил: python -m django --version
```

## Если ревьюер просит правки

Оставайся в той же ветке:

```bash
# Открыть ветку того шага, который сейчас на ревью
git checkout step-00

# Здесь правишь файлы по замечаниям ревьюера

# Снова добавить изменения
git add .

# Новый коммит с типом fix, не новый feat
git commit -m "$(cat <<'EOF'
fix(setup): путь к .gitignore

Файл лежит в devbook/.gitignore

Продолжение коммита a1b2c3d4
Шаг 00
EOF
)"

# Дослать правки в ту же ветку. Открытый PR обновится сам
git push
```

Новый PR не открывай: GitHub сам добавит коммиты в уже открытый.

## После merge

```bash
# Вернуться на main
git checkout main

# Забрать шаг, который ревьюер только что принял
git pull origin main

# Создать ветку следующего шага уже от свежего main
git checkout -b step-01
```

Следующий шаг начинается только от свежего `main`.

## Что делает ревьюер

1. Открывает Pull Request исполнителя.
2. Смотрит diff и чеклист [`REVIEW.md`](REVIEW.md).
3. Если есть замечания — пишет их в PR, merge не делает.
4. Если шаг принят — **Merge pull request**.
5. После merge `main` содержит принятый шаг.
