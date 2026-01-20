# Урок 4: Ветки (Branches)

> **Время:** 30 минут
> **Сложность:** Средне
> **Предыдущий урок:** [Основные понятия](./03-basic-concepts.md)
> **Следующий урок:** [GitHub](./05-github.md)

---

## Что такое ветка?

**Ветка** — это независимая линия разработки.

### Аналогия: Параллельные вселенные

Представь фильм с альтернативными концовками:

```
                    ┌─► Концовка A: Герой побеждает
Основной сюжет ─────┤
                    └─► Концовка B: Герой проигрывает
```

В Git так же:

```
                    ┌─► feature-login (новая фича)
main ───────────────┤
                    └─► fix-bug (исправление бага)
```

Ты можешь работать над разными задачами **параллельно**, не мешая друг другу.

---

## Зачем нужны ветки?

### Без веток (плохо)

```
Вася: Добавляю авторизацию...
Петя: Чиню баг...
Вася: Моё сломалось!
Петя: И у меня!
```

Все работают в одном месте → конфликты и хаос.

### С ветками (хорошо)

```
main ─────────────────────────────────────►
        │                           │
        └── feature-auth ───────────┘  (Вася)
        │                      │
        └── fix-bug ───────────┘       (Петя)
```

Каждый работает в своей ветке → потом сливаем в main.

---

## Главные ветки в проекте

### main (или master)

- **Главная** ветка
- Здесь **стабильный** код
- То, что работает на продакшене
- Напрямую сюда **не коммитят**

### dev (development)

- Ветка **разработки**
- Сюда сливают готовые фичи
- Менее стабильная чем main
- Используется не во всех проектах

### feature/* (фича-ветки)

- Для **новых функций**
- Примеры: `feature/login`, `feature/cart`, `feature/search`
- Создаются от dev или main
- После завершения сливаются обратно

### fix/* или bugfix/*

- Для **исправления багов**
- Примеры: `fix/login-error`, `bugfix/cart-crash`

### hotfix/*

- **Срочные** исправления на продакшене
- Создаются от main
- Сразу сливаются в main

---

## Визуализация веток

```
main     ●───●───●───────────●───●───●  (стабильный код)
              │             ↗
dev      ●───●───●───●───●───●          (разработка)
              │       ↗   ↗
feature/     ●───●───●   │              (новая фича)
login                    │
                         │
fix/bug                  ●───●          (исправление)
```

**Стрелки** — это merge (слияние веток).

---

## Работа с ветками

### Посмотреть все ветки

```bash
git branch
```

```
* main
```

Звёздочка `*` показывает текущую ветку.

### Создать новую ветку

```bash
git branch feature/hello
```

### Переключиться на ветку

```bash
git checkout feature/hello
```

Или создать и сразу переключиться:

```bash
git checkout -b feature/hello
```

### Проверить на какой ветке

```bash
git branch
```

```
  main
* feature/hello
```

---

## Практика: Создаём фичу

### Шаг 1: Подготовка

Используй репозиторий из прошлого урока или создай новый:

```bash
mkdir branch-practice
cd branch-practice
git init
echo "# My Project" > README.md
git add .
git commit -m "Initial commit"
```

### Шаг 2: Создай ветку для фичи

```bash
git checkout -b feature/greeting
```

### Шаг 3: Работай в ветке

```bash
# Создай файл
echo "console.log('Hello!');" > greeting.js

# Добавь и закоммить
git add greeting.js
git commit -m "Add greeting function"

# Ещё изменения
echo "console.log('Goodbye!');" >> greeting.js
git add greeting.js
git commit -m "Add goodbye function"
```

### Шаг 4: Посмотри историю

```bash
git log --oneline
```

```
c3d4e5f Add goodbye function
b2c3d4e Add greeting function
a1b2c3d Initial commit
```

### Шаг 5: Вернись в main

```bash
git checkout main
```

### Шаг 6: Проверь — файла нет!

```bash
ls
```

```
README.md
```

`greeting.js` существует только в ветке `feature/greeting`!

---

## Слияние веток (Merge)

Когда фича готова — сливаем её в main.

### Шаг 1: Перейди в main

```bash
git checkout main
```

### Шаг 2: Слей ветку

```bash
git merge feature/greeting
```

```
Updating a1b2c3d..c3d4e5f
Fast-forward
 greeting.js | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 greeting.js
```

### Шаг 3: Проверь

```bash
ls
```

```
README.md  greeting.js
```

Теперь `greeting.js` есть в main!

### Шаг 4: Удали ветку (опционально)

```bash
git branch -d feature/greeting
```

Ветка больше не нужна — фича в main.

---

## Конфликты при слиянии

Иногда Git не может автоматически слить изменения.

### Когда возникает конфликт?

Когда **два человека** изменили **одну строку** в файле.

```
main:            "Hello, World!"
feature/vasya:   "Hello, Vasya!"
feature/petya:   "Hello, Petya!"
```

Git не знает какую версию выбрать.

### Как выглядит конфликт

```
<<<<<<< HEAD
Hello, World!
=======
Hello, Vasya!
>>>>>>> feature/vasya
```

- `<<<<<<< HEAD` — твоя версия (куда сливаешь)
- `=======` — разделитель
- `>>>>>>> feature/vasya` — их версия

### Как решить конфликт

1. Открой файл
2. Удали маркеры (`<<<<`, `====`, `>>>>`)
3. Оставь правильную версию:
```
Hello, Vasya and Petya!
```
4. Добавь и закоммить:
```bash
git add .
git commit -m "Resolve merge conflict"
```

---

## Типичный рабочий процесс

```bash
# 1. Обнови main
git checkout main
git pull

# 2. Создай ветку для задачи
git checkout -b feature/new-button

# 3. Работай
# ... пишешь код ...
git add .
git commit -m "Add new button"

# 4. Когда готово — слей в main
git checkout main
git merge feature/new-button

# 5. Удали ветку
git branch -d feature/new-button
```

---

## Вопросы для проверки

### Вопрос 1
Что такое ветка в Git?

### Вопрос 2
Зачем нужна ветка `main`?

### Вопрос 3
Чем `feature` ветки отличаются от `fix` веток?

### Вопрос 4
Что такое merge (слияние)?

### Вопрос 5
Когда возникают конфликты при слиянии?

---

## Проверь себя

**1. Команда для создания новой ветки:**
- a) `git branch new-feature`
- b) `git create new-feature`
- c) `git new branch new-feature`
- d) `git add branch new-feature`

**2. `git checkout -b feature/login` делает:**
- a) Удаляет ветку
- b) Создаёт ветку и переключается на неё
- c) Сливает ветку
- d) Переименовывает ветку

**3. В какую ветку обычно сливают готовые фичи?**
- a) feature
- b) fix
- c) main или dev
- d) hotfix

**4. Конфликт возникает когда:**
- a) Создаёшь новую ветку
- b) Два человека изменили одну строку
- c) Делаешь коммит
- d) Удаляешь файл

<details>
<summary>Показать ответы</summary>

1. **a)** `git branch new-feature`
2. **b)** Создаёт ветку и переключается на неё
3. **c)** main или dev
4. **b)** Два человека изменили одну строку

</details>

---

## Шпаргалка

```bash
# Посмотреть ветки
git branch

# Создать ветку
git branch feature/name

# Переключиться на ветку
git checkout feature/name

# Создать и переключиться
git checkout -b feature/name

# Слить ветку в текущую
git merge feature/name

# Удалить ветку
git branch -d feature/name

# Посмотреть все ветки (включая remote)
git branch -a
```

---

## Итоги урока

Ты научился:
- [x] Понимать зачем нужны ветки
- [x] Создавать ветки (`git branch`)
- [x] Переключаться между ветками (`git checkout`)
- [x] Сливать ветки (`git merge`)
- [x] Понимать что такое конфликты

---

## Следующий шаг

Теперь научимся работать с GitHub — хранить код в облаке!

➡️ [Урок 5: GitHub](./05-github.md)
