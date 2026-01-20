# Урок 3: Основные понятия Git

> **Время:** 30 минут
> **Сложность:** Легко
> **Предыдущий урок:** [Установка и настройка](./02-installation.md)
> **Следующий урок:** [Ветки](./04-branches.md)

---

## Три состояния файла в Git

В Git файл может находиться в трёх состояниях:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  РАБОЧАЯ    │     │  STAGING    │     │  РЕПОЗИТОРИЙ│
│  ДИРЕКТОРИЯ │ ──► │  AREA       │ ──► │  (ИСТОРИЯ)  │
│             │     │  (Индекс)   │     │             │
│  Изменения  │     │  Готово к   │     │  Сохранено  │
│  в файлах   │     │  коммиту    │     │  навсегда   │
└─────────────┘     └─────────────┘     └─────────────┘
      │                   │                   │
   git add            git commit         История
```

### Аналогия: Отправка посылки

| Git | Почта |
|-----|-------|
| Рабочая директория | Вещи дома |
| Staging area | Вещи в коробке |
| Commit | Посылка отправлена |

1. **Вещи дома** — ты что-то изменил в файлах
2. **Вещи в коробке** — отобрал что хочешь отправить (`git add`)
3. **Посылка отправлена** — зафиксировал изменения (`git commit`)

---

## Создаём первый репозиторий

### Шаг 1: Создай папку проекта

```bash
mkdir my-first-repo
cd my-first-repo
```

### Шаг 2: Инициализируй Git

```bash
git init
```

Ты увидишь:
```
Initialized empty Git repository in /path/to/my-first-repo/.git/
```

Теперь эта папка — репозиторий! Git создал скрытую папку `.git` где хранит всё.

### Шаг 3: Проверь статус

```bash
git status
```

```
On branch main
No commits yet
nothing to commit (create/copy files and use "git add" to track)
```

Перевод:
- `On branch main` — ты на ветке main
- `No commits yet` — ещё нет сохранений
- `nothing to commit` — нечего сохранять

---

## Первый коммит

### Шаг 1: Создай файл

```bash
echo "Hello, Git!" > hello.txt
```

Или создай файл вручную с текстом "Hello, Git!"

### Шаг 2: Проверь статус

```bash
git status
```

```
On branch main
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hello.txt

nothing added to commit but untracked files present
```

**Untracked files** — файлы, которые Git видит, но ещё не отслеживает.

### Шаг 3: Добавь файл в staging

```bash
git add hello.txt
```

### Шаг 4: Проверь статус снова

```bash
git status
```

```
On branch main
No commits yet
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   hello.txt
```

Теперь файл **в staging** — готов к коммиту!

### Шаг 5: Сделай коммит

```bash
git commit -m "Add hello.txt file"
```

```
[main (root-commit) a1b2c3d] Add hello.txt file
 1 file changed, 1 insertion(+)
 create mode 100644 hello.txt
```

**Готово! Первый коммит сделан!**

---

## Что означает сообщение коммита?

```
git commit -m "Add hello.txt file"
              ↑
         Сообщение коммита
```

Сообщение описывает ЧТО ты сделал. Это важно:
- Для тебя через месяц
- Для других разработчиков
- Для истории проекта

### Хорошие сообщения:
```
✅ Add user registration form
✅ Fix bug in login validation
✅ Update README with installation steps
✅ Remove unused CSS styles
```

### Плохие сообщения:
```
❌ fix
❌ update
❌ asdfgh
❌ changes
❌ .
```

---

## Смотрим историю

```bash
git log
```

```
commit a1b2c3d4e5f6g7h8i9j0 (HEAD -> main)
Author: Ivan Petrov <ivan@gmail.com>
Date:   Mon Jan 15 10:30:00 2025 +0300

    Add hello.txt file
```

Краткая версия:
```bash
git log --oneline
```

```
a1b2c3d Add hello.txt file
```

---

## Добавляем ещё изменения

### Измени файл

Открой `hello.txt` и добавь вторую строку:
```
Hello, Git!
This is my first repository.
```

### Проверь статус

```bash
git status
```

```
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
        modified:   hello.txt
```

**modified** — файл изменён, но изменения не в staging.

### Посмотри что изменилось

```bash
git diff
```

```diff
diff --git a/hello.txt b/hello.txt
--- a/hello.txt
+++ b/hello.txt
@@ -1 +1,2 @@
 Hello, Git!
+This is my first repository.
```

- Строки с `+` — добавлены
- Строки с `-` — удалены

### Добавь и закоммить

```bash
git add hello.txt
git commit -m "Add description to hello.txt"
```

### Посмотри историю

```bash
git log --oneline
```

```
b2c3d4e Add description to hello.txt
a1b2c3d Add hello.txt file
```

Два коммита! История растёт.

---

## Добавляем несколько файлов

### Создай ещё файлы

```bash
echo "# My Project" > README.md
echo "node_modules" > .gitignore
```

### Добавь все файлы сразу

```bash
git add .
```

Точка `.` означает "все файлы в текущей папке".

### Закоммить

```bash
git commit -m "Add README and .gitignore"
```

---

## Команда git add — варианты

| Команда | Что добавляет |
|---------|---------------|
| `git add file.txt` | Конкретный файл |
| `git add .` | Все файлы в текущей папке |
| `git add *.js` | Все .js файлы |
| `git add src/` | Все файлы в папке src |
| `git add -A` | Вообще всё (включая удаления) |

---

## .gitignore — игнорируем файлы

Некоторые файлы НЕ нужно добавлять в Git:
- `node_modules/` — зависимости (скачиваются заново)
- `.env` — секреты и пароли
- `*.log` — логи
- `.DS_Store` — системные файлы Mac

Создай файл `.gitignore`:

```
# Зависимости
node_modules/

# Секреты
.env
.env.local

# Логи
*.log

# Системные файлы
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
```

Git будет игнорировать эти файлы.

---

## Практика

### Задание 1: Создай репозиторий

```bash
# 1. Создай папку
mkdir git-practice
cd git-practice

# 2. Инициализируй Git
git init

# 3. Проверь статус
git status
```

### Задание 2: Первые коммиты

```bash
# 1. Создай index.html
echo "<!DOCTYPE html><html><body>Hello</body></html>" > index.html

# 2. Добавь в staging
git add index.html

# 3. Сделай коммит
git commit -m "Create index.html"

# 4. Создай style.css
echo "body { background: blue; }" > style.css

# 5. Добавь и закоммить
git add style.css
git commit -m "Add styles"

# 6. Посмотри историю
git log --oneline
```

### Задание 3: Измени и сравни

```bash
# 1. Измени style.css — поменяй цвет на red
echo "body { background: red; }" > style.css

# 2. Посмотри разницу
git diff

# 3. Добавь и закоммить
git add style.css
git commit -m "Change background to red"

# 4. Посмотри историю
git log --oneline
```

---

## Вопросы для проверки

### Вопрос 1
Что делает команда `git init`?

### Вопрос 2
Для чего нужна staging area (индекс)?

### Вопрос 3
Чем отличается `git add` от `git commit`?

### Вопрос 4
Что показывает команда `git diff`?

### Вопрос 5
Зачем нужен файл `.gitignore`?

---

## Проверь себя

**1. `git init` делает:**
- a) Создаёт коммит
- b) Создаёт репозиторий
- c) Скачивает проект
- d) Удаляет Git

**2. После `git add` файл попадает в:**
- a) Репозиторий
- b) GitHub
- c) Staging area
- d) Корзину

**3. `git status` показывает:**
- a) Историю коммитов
- b) Текущее состояние репозитория
- c) Разницу между файлами
- d) Список веток

**4. `.gitignore` нужен чтобы:**
- a) Удалять файлы
- b) Игнорировать файлы при коммите
- c) Создавать файлы
- d) Переименовывать файлы

<details>
<summary>Показать ответы</summary>

1. **b)** Создаёт репозиторий
2. **c)** Staging area
3. **b)** Текущее состояние репозитория
4. **b)** Игнорировать файлы при коммите

</details>

---

## Шпаргалка

```bash
# Создать репозиторий
git init

# Проверить статус
git status

# Добавить файл в staging
git add filename
git add .              # все файлы

# Сделать коммит
git commit -m "Сообщение"

# Посмотреть историю
git log
git log --oneline      # кратко

# Посмотреть изменения
git diff               # что изменилось
git diff --staged      # что в staging
```

---

## Итоги урока

Ты научился:
- [x] Создавать репозиторий (`git init`)
- [x] Проверять статус (`git status`)
- [x] Добавлять файлы в staging (`git add`)
- [x] Делать коммиты (`git commit`)
- [x] Смотреть историю (`git log`)
- [x] Смотреть изменения (`git diff`)
- [x] Игнорировать файлы (`.gitignore`)

---

## Следующий шаг

Теперь узнаем про ветки — одну из главных фич Git!

➡️ [Урок 4: Ветки (branches)](./04-branches.md)
