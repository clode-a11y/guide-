# Урок 7: Работа в команде

> **Время:** 30 минут
> **Сложность:** Средне
> **Предыдущий урок:** [Pull Requests](./06-pull-requests.md)
> **Следующий урок:** — (Курс завершён!)

---

## Git Flow — стандартный рабочий процесс

Когда работаешь в команде, все следуют одному процессу.

### Схема Git Flow

```
main     ●━━━━━━━━━━━●━━━━━━━━━━━●━━━━━━━━━━━●  (production)
          ↑           ↑           ↑
dev      ●───●───●───●───●───●───●───●───●───●  (разработка)
              │       ↗       │       ↗
feature/     ●───●───●       │       │         (фичи)
login                        │       │
                             │       │
feature/                     ●───●───●         (фичи)
cart
```

### Правила

| Ветка | Для чего | Кто мёржит |
|-------|----------|------------|
| `main` | Продакшен код | Только тимлид |
| `dev` | Разработка | После PR и ревью |
| `feature/*` | Новые фичи | Автор создаёт PR |
| `fix/*` | Баги | Автор создаёт PR |
| `hotfix/*` | Срочные фиксы | В main напрямую |

---

## Ежедневный рабочий процесс

### Утро: Начало работы

```bash
# 1. Перейди в dev
git checkout dev

# 2. Скачай последние изменения
git pull

# 3. Создай ветку для своей задачи
git checkout -b feature/user-profile
```

### Днём: Работа над задачей

```bash
# Пишешь код...

# Делаешь коммиты по ходу
git add .
git commit -m "Add profile page layout"

# Ещё код...

git add .
git commit -m "Add profile form validation"
```

### Вечер: Сохраняем работу

```bash
# Запуши ветку на GitHub
git push origin feature/user-profile
```

### Когда задача готова

```bash
# 1. Убедись что всё закоммичено
git status

# 2. Запуши финальные изменения
git push origin feature/user-profile

# 3. Создай Pull Request на GitHub
#    feature/user-profile → dev
```

---

## Синхронизация с командой

### Проблема: Пока ты работал, другие тоже пушили

```
dev (на GitHub):    A --- B --- C --- D
                              ↑
                         новые коммиты от коллег

твоя ветка:         A --- B --- X --- Y
                              ↑
                         твои коммиты
```

### Решение: Обнови свою ветку

```bash
# Способ 1: Merge (проще)
git checkout feature/user-profile
git merge dev

# Способ 2: Rebase (чище история)
git checkout feature/user-profile
git rebase dev
```

### Рекомендация

Обновляй ветку **каждый день**:

```bash
git checkout dev
git pull
git checkout feature/user-profile
git merge dev
```

---

## Разрешение конфликтов в команде

### Когда возникают конфликты

```
Вася изменил:    login.js строка 10: "Hello, User!"
Петя изменил:    login.js строка 10: "Welcome back!"
```

### Как решать

1. **Поговори с коллегой** — чья версия правильная?
2. **Выбери лучший вариант** или объедини оба
3. **Закоммить решение**

```bash
# После ручного разрешения конфликта
git add login.js
git commit -m "Resolve merge conflict in login.js"
```

---

## Правила хорошего тона

### Коммиты

**Хорошо:**
```
✅ Add user registration form
✅ Fix validation error on login page
✅ Update README with setup instructions
```

**Плохо:**
```
❌ fix
❌ WIP
❌ asdf
❌ final final FINAL
```

### Ветки

**Хорошо:**
```
✅ feature/user-registration
✅ fix/login-validation-error
✅ hotfix/payment-crash
```

**Плохо:**
```
❌ my-branch
❌ test123
❌ new
```

### Pull Requests

**Хорошо:**
- Понятный заголовок
- Описание что сделано и зачем
- Скриншоты (если UI)
- Маленький размер (легче ревьюить)

**Плохо:**
- "Fix stuff"
- Пустое описание
- 50 файлов за раз

---

## Инструменты для команды

### GitHub Issues

Задачи и баги:

```
Issue #42: Добавить кнопку "Выйти"
- Описание задачи
- Кто делает
- Срок
```

В коммите можешь сослаться:
```bash
git commit -m "Add logout button (closes #42)"
```

### GitHub Projects

Канбан-доска:

```
┌─────────────┬─────────────┬─────────────┐
│   To Do     │ In Progress │    Done     │
├─────────────┼─────────────┼─────────────┤
│ #45 Footer  │ #42 Logout  │ #40 Header  │
│ #46 Search  │ #43 Profile │ #41 Login   │
│             │             │             │
└─────────────┴─────────────┴─────────────┘
```

### Защита веток (Branch Protection)

Настрой в GitHub:
- Нельзя пушить в main напрямую
- Нужен минимум 1 approve
- Все проверки должны пройти

---

## Типичные ошибки новичков

### Ошибка 1: Работать в main

```bash
# ❌ Плохо
git checkout main
# ... пишу код ...
git push  # Сломал всем!

# ✅ Хорошо
git checkout -b feature/my-task
# ... пишу код ...
```

### Ошибка 2: Забывать pull

```bash
# ❌ Плохо
git checkout dev
# ... работаю неделю без pull ...
git push  # Куча конфликтов!

# ✅ Хорошо
git pull  # Каждое утро!
```

### Ошибка 3: Огромные PR

```bash
# ❌ Плохо
# PR с 50 файлами — никто не хочет ревьюить

# ✅ Хорошо
# Маленькие PR по 5-10 файлов
```

### Ошибка 4: Игнорировать ревью

```bash
# ❌ Плохо
Ревьюер: "Тут баг"
Ты: *игнор* *мёрж*

# ✅ Хорошо
Ревьюер: "Тут баг"
Ты: "Спасибо, исправил!"
```

---

## Практика: Командный сценарий

Представь что ты в команде. Выполни задание:

### Задание 1: Получи задачу

```
Задача: Добавить страницу "О нас"
Ветка: feature/about-page
```

### Задание 2: Начни работу

```bash
# Обнови dev
git checkout dev
git pull

# Создай ветку
git checkout -b feature/about-page
```

### Задание 3: Напиши код

```bash
# Создай файл
echo "<h1>About Us</h1>" > about.html

# Закоммить
git add about.html
git commit -m "Add about page"
```

### Задание 4: Запуши и создай PR

```bash
git push origin feature/about-page
# Открой GitHub → создай PR → feature/about-page → dev
```

### Задание 5: Смёрджи (после "ревью")

На GitHub нажми Merge.

```bash
# Обнови локальный dev
git checkout dev
git pull

# Удали ветку
git branch -d feature/about-page
```

---

## Финальная шпаргалка

```bash
# === НАЧАЛО ДНЯ ===
git checkout dev
git pull

# === НОВАЯ ЗАДАЧА ===
git checkout -b feature/task-name

# === РАБОТА ===
git add .
git commit -m "Описание изменений"

# === КОНЕЦ ДНЯ ===
git push origin feature/task-name

# === ЗАДАЧА ГОТОВА ===
# 1. Создай PR на GitHub
# 2. Дождись ревью
# 3. Исправь замечания
# 4. Merge

# === ПОСЛЕ MERGE ===
git checkout dev
git pull
git branch -d feature/task-name
```

---

## Итоги курса

Поздравляю! Ты прошёл курс Git и GitHub!

### Что ты теперь умеешь:

- [x] Понимать зачем нужен Git
- [x] Устанавливать и настраивать Git
- [x] Создавать репозитории
- [x] Делать коммиты
- [x] Работать с ветками
- [x] Пушить на GitHub
- [x] Создавать Pull Requests
- [x] Участвовать в код ревью
- [x] Работать в команде

### Что дальше?

1. **Практикуйся** — создавай свои проекты на GitHub
2. **Читай чужой код** — клонируй интересные проекты
3. **Участвуй в Open Source** — отправляй PR в чужие проекты
4. **Изучай продвинутые темы:**
   - `git rebase`
   - `git cherry-pick`
   - `git stash`
   - GitHub Actions (CI/CD)

---

## Полезные ссылки

- [Git Book (официальная книга)](https://git-scm.com/book/ru/v2)
- [GitHub Docs](https://docs.github.com)
- [Learn Git Branching (интерактив)](https://learngitbranching.js.org/)
- [Oh Shit, Git!?! (как исправить ошибки)](https://ohshitgit.com/ru)

---

## Сертификат

```
╔════════════════════════════════════════════════════╗
║                                                    ║
║              СЕРТИФИКАТ                            ║
║                                                    ║
║     _________________________________              ║
║                  (твоё имя)                        ║
║                                                    ║
║     успешно прошёл курс                            ║
║                                                    ║
║         "Git и GitHub для начинающих"              ║
║                                                    ║
║     и теперь умеет работать с системой             ║
║     контроля версий как настоящий                  ║
║     разработчик!                                   ║
║                                                    ║
║     Дата: _______________                          ║
║                                                    ║
╚════════════════════════════════════════════════════╝
```
