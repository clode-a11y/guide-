# Урок 1: HTML — структура страницы

> **Время:** 25 минут
> **Цель:** Понять что такое HTML и как он работает

---

## Что такое HTML?

**HTML** (HyperText Markup Language) — язык разметки для создания структуры веб-страниц.

```
HTML определяет ЧТО на странице:
- Это заголовок
- Это параграф
- Это картинка
- Это кнопка
```

---

## Анатомия HTML-элемента

```html
<тег атрибут="значение">содержимое</тег>

Пример:
<a href="https://google.com">Ссылка</a>
│  │                        │      │
│  └─ атрибут               │      └─ закрывающий тег
│                           └─ содержимое
└─ открывающий тег
```

### Самозакрывающиеся теги:

```html
<img src="photo.jpg" />
<br />
<input type="text" />
```

---

## Структура HTML-документа

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Название страницы</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Здесь содержимое страницы -->
    <h1>Привет, мир!</h1>
</body>
</html>
```

### Что где:

| Часть | Для чего |
|-------|----------|
| `<!DOCTYPE html>` | Говорит браузеру что это HTML5 |
| `<html>` | Корневой элемент |
| `<head>` | Метаданные (не видны) |
| `<body>` | Содержимое страницы (видно) |

---

## Основные теги

### Текст

```html
<h1>Заголовок 1 уровня</h1>
<h2>Заголовок 2 уровня</h2>
<h3>Заголовок 3 уровня</h3>

<p>Это параграф текста.</p>

<strong>Жирный текст</strong>
<em>Курсив</em>

<br> <!-- Перенос строки -->
```

### Ссылки и картинки

```html
<a href="https://google.com">Ссылка на Google</a>
<a href="/apartments">Внутренняя ссылка</a>

<img src="photo.jpg" alt="Описание картинки" />
```

### Списки

```html
<!-- Маркированный -->
<ul>
    <li>Пункт 1</li>
    <li>Пункт 2</li>
</ul>

<!-- Нумерованный -->
<ol>
    <li>Первый</li>
    <li>Второй</li>
</ol>
```

### Контейнеры

```html
<div>Блочный контейнер</div>
<span>Строчный контейнер</span>
```

---

## Семантические теги

**Семантика** — теги со смыслом, не просто контейнеры.

```html
<header>Шапка сайта</header>
<nav>Навигация</nav>
<main>Основной контент</main>
<article>Статья</article>
<section>Секция</section>
<aside>Боковая панель</aside>
<footer>Подвал сайта</footer>
```

### Зачем семантика?

```
1. SEO — поисковики лучше понимают структуру
2. Доступность — скринридеры для слепых
3. Читаемость — код понятнее
```

### Сравнение:

```html
<!-- Плохо (div-спагетти) -->
<div class="header">
    <div class="nav">...</div>
</div>
<div class="content">...</div>
<div class="footer">...</div>

<!-- Хорошо (семантика) -->
<header>
    <nav>...</nav>
</header>
<main>...</main>
<footer>...</footer>
```

---

## Формы

```html
<form action="/submit" method="POST">
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="password">Пароль:</label>
    <input type="password" id="password" name="password">

    <select name="city">
        <option value="nhatrang">Нячанг</option>
        <option value="hanoi">Ханой</option>
    </select>

    <textarea name="message" rows="4"></textarea>

    <button type="submit">Отправить</button>
</form>
```

### Типы input:

| Тип | Для чего |
|-----|----------|
| `text` | Обычный текст |
| `email` | Email с валидацией |
| `password` | Скрытый пароль |
| `number` | Числа |
| `tel` | Телефон |
| `checkbox` | Галочка |
| `radio` | Выбор одного |
| `file` | Загрузка файла |

---

## Атрибуты

### Общие атрибуты:

| Атрибут | Для чего |
|---------|----------|
| `id` | Уникальный идентификатор |
| `class` | CSS-класс |
| `style` | Inline стили |
| `title` | Подсказка при наведении |

### Атрибуты данных:

```html
<div data-apartment-id="123" data-price="500">
    Квартира
</div>
```

Доступ из JavaScript:
```javascript
element.dataset.apartmentId  // "123"
element.dataset.price        // "500"
```

---

## Пример: Карточка квартиры

```html
<article class="apartment-card">
    <img
        src="/photos/apt-1.jpg"
        alt="Квартира в центре Нячанга"
    />

    <div class="apartment-info">
        <h2>2-комнатная в центре</h2>
        <p class="price">$450/месяц</p>
        <p class="location">Район: Центр</p>

        <ul class="features">
            <li>2 комнаты</li>
            <li>Wi-Fi</li>
            <li>Кондиционер</li>
        </ul>

        <a href="/apartments/1" class="btn">
            Подробнее
        </a>
    </div>
</article>
```

---

## Проверь себя

**1. HTML определяет:**
- a) Стили страницы
- b) Структуру страницы
- c) Логику страницы
- d) Анимации

**2. Тег `<head>` содержит:**
- a) Видимый контент
- b) Метаданные страницы
- c) Футер
- d) Картинки

**3. Семантический тег `<nav>` используется для:**
- a) Текста
- b) Навигации
- c) Картинок
- d) Форм

**4. Атрибут `alt` у картинки нужен для:**
- a) Ссылки
- b) Описания (доступность и SEO)
- c) Стилей
- d) Размера

<details>
<summary>Показать ответы</summary>

1. **b)** Структуру страницы
2. **b)** Метаданные страницы
3. **b)** Навигации
4. **b)** Описания (доступность и SEO)

</details>

---

## Итоги

Ты узнал:
- [x] Что такое HTML и для чего он нужен
- [x] Структура HTML-документа
- [x] Основные теги (текст, ссылки, списки)
- [x] Семантические теги
- [x] Как работают формы

---

## Следующий шаг

Теперь научимся стилизовать HTML с помощью CSS.

➡️ [Урок 2: CSS — стили](./02-css.md)
