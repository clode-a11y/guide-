# Урок 5: GitHub — удалённые репозитории

> **Время:** 25 минут
> **Сложность:** Средне
> **Предыдущий урок:** [Ветки](./04-branches.md)
> **Следующий урок:** [Pull Requests](./06-pull-requests.md)

---

## Что такое GitHub?

**GitHub** — это сайт для хранения Git-репозиториев в облаке.

### Аналогия

| Локально | В облаке |
|----------|----------|
| Word документ | Google Docs |
| Фото на телефоне | Google Photos |
| **Git репозиторий** | **GitHub** |

### Зачем нужен GitHub?

1. **Бэкап** — код в облаке, не потеряешь
2. **Доступ отовсюду** — работай с любого компа
3. **Командная работа** — несколько человек на одном проекте
4. **Портфолио** — работодатели смотрят GitHub
5. **Open Source** — делись кодом с миром

---

## Регистрация на GitHub

### Шаг 1: Создай аккаунт

1. Иди на https://github.com
2. Нажми "Sign up"
3. Введи email, пароль, username
4. Подтверди email

### Шаг 2: Выбери username с умом!

Username будет в URL твоих проектов:
```
github.com/твой-username/проект
```

**Хорошо:**
- `ivanov`
- `ivan-petrov`
- `ivandev`

**Плохо:**
- `xXx_killer_xXx`
- `123456`
- `test123`

---

## Создаём репозиторий на GitHub

### Шаг 1: Нажми "New repository"

На главной странице GitHub нажми зелёную кнопку "New".

### Шаг 2: Заполни форму

| Поле | Что вводить |
|------|-------------|
| Repository name | `my-first-repo` |
| Description | Описание проекта (опционально) |
| Public / Private | Public (виден всем) |
| Initialize with README | **НЕ ставь галочку** (у нас уже есть локальный репо) |

### Шаг 3: Нажми "Create repository"

GitHub покажет инструкции — сейчас разберём их.

---

## Связываем локальный репозиторий с GitHub

У тебя есть:
- **Локальный репозиторий** — на компьютере
- **Удалённый репозиторий** — на GitHub

Нужно их связать.

### Шаг 1: Добавь remote

```bash
git remote add origin https://github.com/username/my-first-repo.git
```

- `origin` — это имя для удалённого репозитория (стандартное)
- URL — скопируй с GitHub

### Шаг 2: Проверь

```bash
git remote -v
```

```
origin  https://github.com/username/my-first-repo.git (fetch)
origin  https://github.com/username/my-first-repo.git (push)
```

---

## Push — отправляем код на GitHub

```bash
git push -u origin main
```

- `push` — отправить
- `-u` — запомнить связь (нужно только первый раз)
- `origin` — куда отправить
- `main` — какую ветку

### Первый раз попросит авторизацию

GitHub попросит логин/пароль или токен.

**Рекомендую настроить SSH или Personal Access Token** (см. раздел ниже).

### После успешного push

Открой GitHub в браузере — твой код там!

---

## Pull — скачиваем изменения с GitHub

Если кто-то другой запушил изменения (или ты с другого компа):

```bash
git pull
```

Это скачает последние изменения с GitHub.

---

## Clone — клонируем существующий репозиторий

Хочешь скачать чужой проект?

```bash
git clone https://github.com/username/repo-name.git
```

Это создаст папку с полной копией репозитория.

### Пример

```bash
# Клонируй популярный проект
git clone https://github.com/facebook/react.git

# Перейди в папку
cd react

# Посмотри историю
git log --oneline
```

---

## Настройка авторизации

### Вариант 1: Personal Access Token (проще)

1. GitHub → Settings → Developer settings → Personal access tokens
2. Generate new token
3. Выбери права (repo, workflow)
4. Скопируй токен
5. Используй токен вместо пароля при push

### Вариант 2: SSH ключи (удобнее)

```bash
# 1. Создай SSH ключ
ssh-keygen -t ed25519 -C "твой@email.com"

# 2. Жми Enter на все вопросы

# 3. Скопируй публичный ключ
cat ~/.ssh/id_ed25519.pub

# 4. Добавь в GitHub:
#    Settings → SSH and GPG keys → New SSH key
#    Вставь ключ

# 5. Проверь подключение
ssh -T git@github.com
```

После настройки SSH используй SSH URL:
```bash
git remote set-url origin git@github.com:username/repo.git
```

---

## README.md — лицо проекта

`README.md` — первое что видят на GitHub.

### Что писать в README

```markdown
# Название проекта

Краткое описание что это.

## Установка

```bash
npm install
```

## Использование

```bash
npm start
```

## Автор

Твоё имя
```

---

## Практика

### Задание 1: Создай репозиторий на GitHub

1. Зарегистрируйся на github.com
2. Создай новый репозиторий `git-practice`
3. **Не** ставь галочку "Initialize with README"

### Задание 2: Свяжи и запуши

```bash
# Используй репозиторий из прошлых уроков
cd git-practice

# Добавь remote
git remote add origin https://github.com/твой-username/git-practice.git

# Запуши
git push -u origin main
```

### Задание 3: Проверь на GitHub

Открой `https://github.com/твой-username/git-practice` — код должен быть там!

### Задание 4: Сделай изменение и запуши

```bash
# Измени README
echo "## Updated!" >> README.md

# Закоммить
git add README.md
git commit -m "Update README"

# Запуши
git push
```

Обнови страницу на GitHub — изменения появились!

---

## Вопросы для проверки

### Вопрос 1
Для чего нужен GitHub?

### Вопрос 2
Что делает команда `git push`?

### Вопрос 3
Что делает команда `git pull`?

### Вопрос 4
Что делает команда `git clone`?

### Вопрос 5
Что такое `origin`?

---

## Проверь себя

**1. `git remote add origin URL` делает:**
- a) Создаёт репозиторий на GitHub
- b) Связывает локальный репо с удалённым
- c) Скачивает репозиторий
- d) Удаляет remote

**2. `git push` отправляет:**
- a) Файлы на email
- b) Коммиты на GitHub
- c) Сообщения в чат
- d) Ошибки разработчикам

**3. `git clone` используется чтобы:**
- a) Создать пустой репозиторий
- b) Скопировать существующий репозиторий
- c) Удалить репозиторий
- d) Переименовать репозиторий

**4. README.md нужен для:**
- a) Хранения паролей
- b) Описания проекта
- c) Запуска кода
- d) Удаления файлов

<details>
<summary>Показать ответы</summary>

1. **b)** Связывает локальный репо с удалённым
2. **b)** Коммиты на GitHub
3. **b)** Скопировать существующий репозиторий
4. **b)** Описания проекта

</details>

---

## Шпаргалка

```bash
# Добавить удалённый репозиторий
git remote add origin URL

# Посмотреть remotes
git remote -v

# Отправить на GitHub
git push
git push -u origin main    # первый раз

# Скачать с GitHub
git pull

# Клонировать репозиторий
git clone URL

# Изменить URL remote
git remote set-url origin NEW_URL
```

---

## Итоги урока

Ты научился:
- [x] Создавать репозиторий на GitHub
- [x] Связывать локальный и удалённый репозиторий
- [x] Отправлять код на GitHub (`git push`)
- [x] Скачивать изменения (`git pull`)
- [x] Клонировать репозитории (`git clone`)

---

## Следующий шаг

Теперь узнаем про Pull Requests — как предлагать изменения в чужой код!

➡️ [Урок 6: Pull Requests](./06-pull-requests.md)
