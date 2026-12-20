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
git clone git@github.com:ArsKostromin/guide-github.git
cd guide-github
git checkout main
git pull origin main
```

Код Django лежит в каталоге `devbook/` внутри этого же репозитория.

## Каждый шаг

Перед шагом обнови `main` и создай ветку шага:

```bash
git checkout main
git pull origin main
git checkout -b step-00
```

Имя ветки совпадает с номером шага: `step-00`, `step-01`, `step-02`.

Сообщение коммита оформляй по [`COMMITS.md`](COMMITS.md).

После работы:

```bash
git add .
git status
git commit -m "$(cat <<'EOF'
chore(setup): окружение Django 5.2

Создан каталог devbook, venv и .gitignore

Шаг 00
EOF
)"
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
git checkout step-00
# правки
git add .
git commit -m "$(cat <<'EOF'
fix(setup): путь к .gitignore

Файл лежит в devbook/.gitignore

Продолжение коммита a1b2c3d4
Шаг 00
EOF
)"
git push
```

Новый PR не открывай: GitHub сам добавит коммиты в уже открытый.

## После merge

```bash
git checkout main
git pull origin main
git checkout -b step-01
```

Следующий шаг начинается только от свежего `main`.

## Что делает ревьюер

1. Открывает Pull Request исполнителя.
2. Смотрит diff и чеклист [`REVIEW.md`](REVIEW.md).
3. Если есть замечания — пишет их в PR, merge не делает.
4. Если шаг принят — **Merge pull request**.
5. После merge `main` содержит принятый шаг.
