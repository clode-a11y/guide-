# Урок 2: Установка и настройка Git

> **Время:** 20 минут
> **Сложность:** Легко
> **Предыдущий урок:** [Что такое Git](./01-what-is-git.md)
> **Следующий урок:** [Основные понятия](./03-basic-concepts.md)

---

## Шаг 1: Проверь, есть ли Git

Открой терминал (командную строку) и введи:

```bash
git --version
```

### Если видишь версию — Git уже установлен!

```
git version 2.39.0
```

Переходи к [Шаг 3: Настройка](#шаг-3-настройка-git).

### Если видишь ошибку — нужно установить

```
git: command not found
```

Переходи к Шаг 2.

---

## Шаг 2: Установка Git

### Windows

**Вариант А: Скачать установщик**
1. Иди на https://git-scm.com/download/win
2. Скачай установщик
3. Запусти, жми "Next" везде (настройки по умолчанию ОК)
4. Готово!

**Вариант Б: Через winget (Windows 10/11)**
```bash
winget install Git.Git
```

---

### macOS

**Вариант А: Через Homebrew (рекомендую)**
```bash
# Если нет Homebrew — сначала установи его:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Потом установи Git:
brew install git
```

**Вариант Б: Xcode Command Line Tools**
```bash
xcode-select --install
```

---

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install git
```

### Linux (Fedora)

```bash
sudo dnf install git
```

---

## Шаг 3: Настройка Git

После установки нужно сказать Git кто ты.

### Установи имя

```bash
git config --global user.name "Твоё Имя"
```

Пример:
```bash
git config --global user.name "Ivan Petrov"
```

### Установи email

```bash
git config --global user.email "твой@email.com"
```

Пример:
```bash
git config --global user.email "ivan@gmail.com"
```

> **Важно:** Используй тот же email, что будешь использовать на GitHub!

---

## Шаг 4: Проверь настройки

```bash
git config --list
```

Должно показать:
```
user.name=Ivan Petrov
user.email=ivan@gmail.com
```

Или проверь по отдельности:
```bash
git config user.name
git config user.email
```

---

## Что такое терминал?

**Терминал** (командная строка) — это способ управлять компьютером текстом.

### Как открыть терминал

| ОС | Как открыть |
|----|-------------|
| **Windows** | Поиск → "cmd" или "PowerShell" или "Git Bash" |
| **macOS** | Cmd+Space → "Terminal" |
| **Linux** | Ctrl+Alt+T |

### Базовые команды терминала

| Команда | Что делает | Пример |
|---------|------------|--------|
| `cd` | Перейти в папку | `cd Documents` |
| `cd ..` | Подняться на уровень вверх | `cd ..` |
| `ls` (Mac/Linux) | Показать файлы | `ls` |
| `dir` (Windows) | Показать файлы | `dir` |
| `pwd` | Показать текущую папку | `pwd` |
| `mkdir` | Создать папку | `mkdir my-project` |

### Пример навигации

```bash
# Ты в домашней папке
pwd
# /Users/ivan

# Перейди в Documents
cd Documents

# Проверь где ты
pwd
# /Users/ivan/Documents

# Создай папку для проекта
mkdir my-first-project

# Перейди в неё
cd my-first-project

# Проверь
pwd
# /Users/ivan/Documents/my-first-project
```

---

## Практика

### Задание 1: Проверь Git

1. Открой терминал
2. Введи `git --version`
3. Запиши версию: __________

### Задание 2: Настрой Git

1. Установи своё имя:
```bash
git config --global user.name "Твоё Имя"
```

2. Установи email:
```bash
git config --global user.email "твой@email.com"
```

3. Проверь:
```bash
git config --list
```

### Задание 3: Создай папку для проектов

```bash
# Перейди в Documents (или другую папку)
cd ~/Documents

# Создай папку projects
mkdir projects

# Перейди в неё
cd projects

# Проверь что ты внутри
pwd
```

---

## Вопросы для проверки

### Вопрос 1
Какой командой проверить установлен ли Git?

### Вопрос 2
Зачем нужно настраивать user.name и user.email?

### Вопрос 3
Что делает команда `cd`?

### Вопрос 4
Как создать новую папку через терминал?

---

## Проверь себя

**1. Команда для проверки версии Git:**
- a) `git version`
- b) `git --version`
- c) `git -v`
- d) `version git`

**2. Флаг `--global` означает:**
- a) Настройка только для текущего проекта
- b) Настройка для всех проектов на компьютере
- c) Настройка для GitHub
- d) Настройка для интернета

**3. `cd ..` делает:**
- a) Создаёт папку
- b) Удаляет папку
- c) Переходит в папку выше
- d) Показывает файлы

<details>
<summary>Показать ответы</summary>

1. **b)** `git --version`
2. **b)** Настройка для всех проектов на компьютере
3. **c)** Переходит в папку выше

</details>

---

## Шпаргалка

```bash
# Проверить версию Git
git --version

# Настроить имя
git config --global user.name "Имя"

# Настроить email
git config --global user.email "email@example.com"

# Посмотреть все настройки
git config --list

# Навигация в терминале
cd folder        # перейти в папку
cd ..            # вверх на уровень
cd ~             # в домашнюю папку
pwd              # где я сейчас
ls               # показать файлы (Mac/Linux)
dir              # показать файлы (Windows)
mkdir name       # создать папку
```

---

## Итоги урока

Ты научился:
- [x] Проверять установлен ли Git
- [x] Устанавливать Git на свою ОС
- [x] Настраивать имя и email
- [x] Базовые команды терминала

---

## Следующий шаг

Git установлен и настроен! Теперь изучим основные понятия.

➡️ [Урок 3: Основные понятия](./03-basic-concepts.md)
