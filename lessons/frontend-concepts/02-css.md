# Урок 2: CSS — стили

> **Время:** 30 минут
> **Цель:** Понять как CSS стилизует HTML

---

## Что такое CSS?

**CSS** (Cascading Style Sheets) — язык для описания внешнего вида HTML.

```
HTML = ЧТО на странице (структура)
CSS  = КАК это выглядит (стили)
```

---

## Анатомия CSS-правила

```css
селектор {
    свойство: значение;
    свойство: значение;
}

Пример:
h1 {
    color: blue;
    font-size: 24px;
}
```

---

## Селекторы

### Базовые селекторы:

```css
/* По тегу */
p { color: black; }

/* По классу */
.card { background: white; }

/* По ID */
#header { height: 60px; }

/* Все элементы */
* { margin: 0; }
```

### Комбинированные:

```css
/* Потомок (любой уровень) */
.card p { color: gray; }

/* Прямой потомок */
.card > p { color: gray; }

/* Несколько классов */
.btn.primary { background: blue; }

/* Несколько селекторов */
h1, h2, h3 { font-weight: bold; }
```

### Псевдоклассы:

```css
/* При наведении */
.btn:hover { background: darkblue; }

/* Первый элемент */
li:first-child { font-weight: bold; }

/* Чётные элементы */
tr:nth-child(even) { background: #f5f5f5; }
```

---

## Основные свойства

### Текст:

```css
.text {
    color: #333;              /* Цвет текста */
    font-size: 16px;          /* Размер */
    font-weight: bold;        /* Жирность */
    font-family: Arial;       /* Шрифт */
    text-align: center;       /* Выравнивание */
    line-height: 1.5;         /* Межстрочный интервал */
}
```

### Фон и границы:

```css
.box {
    background: #fff;                    /* Цвет фона */
    background-image: url('bg.jpg');     /* Картинка */
    border: 1px solid #ddd;              /* Граница */
    border-radius: 8px;                  /* Скругление */
}
```

### Размеры и отступы:

```css
.box {
    width: 100%;              /* Ширина */
    height: 200px;            /* Высота */
    padding: 16px;            /* Внутренний отступ */
    margin: 20px;             /* Внешний отступ */
}
```

---

## Box Model — модель блока

```
┌─────────────────────────────────────────────────┐
│                    margin                        │
│   ┌─────────────────────────────────────────┐   │
│   │              border                      │   │
│   │   ┌─────────────────────────────────┐   │   │
│   │   │          padding                 │   │   │
│   │   │   ┌─────────────────────────┐   │   │   │
│   │   │   │        content          │   │   │   │
│   │   │   └─────────────────────────┘   │   │   │
│   │   └─────────────────────────────────┘   │   │
│   └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

```css
.box {
    width: 200px;
    padding: 20px;
    border: 2px solid black;
    margin: 10px;
}

/* Реальная ширина = 200 + 20*2 + 2*2 = 244px */

/* Чтобы padding и border входили в width: */
box-sizing: border-box;
```

---

## Flexbox — гибкие layouts

**Flexbox** — способ выстраивать элементы в ряд или колонку.

```css
.container {
    display: flex;
    justify-content: center;     /* По горизонтали */
    align-items: center;         /* По вертикали */
    gap: 16px;                   /* Расстояние между */
}
```

### Направление:

```css
flex-direction: row;           /* В ряд (по умолчанию) */
flex-direction: column;        /* В колонку */
```

### Выравнивание:

```css
justify-content: flex-start;   /* В начало */
justify-content: center;       /* По центру */
justify-content: flex-end;     /* В конец */
justify-content: space-between;/* Равномерно с краями */
justify-content: space-around; /* Равномерно с отступами */
```

### Пример:

```css
/* Шапка: лого слева, меню справа */
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

---

## Grid — сетка

**Grid** — двумерная сетка для сложных layouts.

```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);  /* 3 колонки */
    gap: 20px;
}
```

### Пример: Каталог квартир

```css
.apartments-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 24px;
}
```

---

## Адаптивность — Media Queries

```css
/* Базовые стили (mobile first) */
.card {
    width: 100%;
}

/* Планшет */
@media (min-width: 768px) {
    .card {
        width: 50%;
    }
}

/* Десктоп */
@media (min-width: 1024px) {
    .card {
        width: 33.33%;
    }
}
```

---

## Tailwind CSS

**Tailwind** — CSS-фреймворк с утилитарными классами.

### Вместо CSS:

```css
/* Обычный CSS */
.btn {
    background-color: blue;
    color: white;
    padding: 8px 16px;
    border-radius: 4px;
}
```

### Пишем классы прямо в HTML:

```html
<!-- Tailwind -->
<button class="bg-blue-500 text-white px-4 py-2 rounded">
    Кнопка
</button>
```

### Основные классы Tailwind:

| Класс | CSS |
|-------|-----|
| `p-4` | `padding: 1rem` |
| `m-4` | `margin: 1rem` |
| `px-4` | `padding-left/right: 1rem` |
| `mt-4` | `margin-top: 1rem` |
| `w-full` | `width: 100%` |
| `h-screen` | `height: 100vh` |
| `bg-blue-500` | `background: синий` |
| `text-white` | `color: white` |
| `text-lg` | `font-size: 1.125rem` |
| `font-bold` | `font-weight: bold` |
| `rounded` | `border-radius: 0.25rem` |
| `flex` | `display: flex` |
| `grid` | `display: grid` |
| `hidden` | `display: none` |

### Адаптивность в Tailwind:

```html
<div class="w-full md:w-1/2 lg:w-1/3">
    <!--
    Мобильный: 100%
    Планшет (md): 50%
    Десктоп (lg): 33%
    -->
</div>
```

### Hover и состояния:

```html
<button class="bg-blue-500 hover:bg-blue-600 focus:ring-2">
    Кнопка
</button>
```

---

## Пример: Карточка на Tailwind

```html
<article class="bg-white rounded-lg shadow-md overflow-hidden">
    <img
        src="/photo.jpg"
        alt="Квартира"
        class="w-full h-48 object-cover"
    />

    <div class="p-4">
        <h2 class="text-xl font-bold mb-2">
            2-комнатная в центре
        </h2>

        <p class="text-gray-600 mb-4">
            Район: Центр
        </p>

        <div class="flex justify-between items-center">
            <span class="text-2xl font-bold text-blue-600">
                $450/мес
            </span>

            <button class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">
                Подробнее
            </button>
        </div>
    </div>
</article>
```

---

## Проверь себя

**1. CSS отвечает за:**
- a) Структуру страницы
- b) Внешний вид страницы
- c) Логику
- d) Данные

**2. Селектор `.card` выбирает:**
- a) Тег card
- b) Элементы с классом card
- c) Элемент с id card
- d) Все элементы

**3. Flexbox используется для:**
- a) Стилизации текста
- b) Выстраивания элементов в ряд/колонку
- c) Анимаций
- d) Загрузки шрифтов

**4. В Tailwind класс `p-4` означает:**
- a) Position
- b) Padding
- c) Paragraph
- d) Primary

<details>
<summary>Показать ответы</summary>

1. **b)** Внешний вид страницы
2. **b)** Элементы с классом card
3. **b)** Выстраивания элементов в ряд/колонку
4. **b)** Padding

</details>

---

## Итоги

Ты узнал:
- [x] Что такое CSS и как писать правила
- [x] Селекторы (теги, классы, ID)
- [x] Основные свойства (цвет, размеры, отступы)
- [x] Box Model
- [x] Flexbox и Grid
- [x] Tailwind CSS

---

## Следующий шаг

Теперь добавим интерактивность с JavaScript.

➡️ [Урок 3: JavaScript — логика](./03-javascript.md)
