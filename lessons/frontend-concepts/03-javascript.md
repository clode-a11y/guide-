# Урок 3: JavaScript — логика

> **Время:** 35 минут
> **Цель:** Понять основы JavaScript и как он работает

---

## Что такое JavaScript?

**JavaScript** — язык программирования для веб-страниц.

```
HTML = Структура (что)
CSS  = Стили (как выглядит)
JS   = Логика (как работает)
```

JavaScript делает страницы **интерактивными**:
- Реакция на клики
- Отправка форм
- Загрузка данных
- Анимации

---

## Где выполняется JavaScript

```
┌───────────────────────────────────────────────────┐
│                    БРАУЗЕР                         │
│                                                   │
│   ┌─────────────────────────────────────────┐    │
│   │           JavaScript Engine              │    │
│   │              (V8, SpiderMonkey)          │    │
│   │                                          │    │
│   │   Выполняет твой JavaScript код          │    │
│   └─────────────────────────────────────────┘    │
│                                                   │
└───────────────────────────────────────────────────┘

                        ↕

┌───────────────────────────────────────────────────┐
│                    СЕРВЕР (Node.js)               │
│                                                   │
│   JavaScript также может работать на сервере     │
│                                                   │
└───────────────────────────────────────────────────┘
```

---

## Переменные

```javascript
// let — можно изменять
let count = 0;
count = 1;  // ✅ можно

// const — нельзя изменять
const name = "Нячанг";
name = "Ханой";  // ❌ ошибка

// var — устаревший способ, не используй
```

### Типы данных:

```javascript
// Строка
const city = "Нячанг";

// Число
const price = 450;

// Булево (да/нет)
const available = true;

// Массив (список)
const rooms = [1, 2, 3];

// Объект
const apartment = {
    title: "Квартира в центре",
    price: 450,
    rooms: 2
};

// null и undefined
const empty = null;        // Явно пустое
let notDefined;            // undefined по умолчанию
```

---

## Функции

```javascript
// Обычная функция
function greet(name) {
    return "Привет, " + name;
}

// Стрелочная функция (современный способ)
const greet = (name) => {
    return "Привет, " + name;
};

// Короткая запись (если одна строка)
const greet = (name) => "Привет, " + name;

// Вызов функции
greet("Миша");  // "Привет, Миша"
```

### Функции с несколькими параметрами:

```javascript
const calculatePrice = (basePrice, days) => {
    return basePrice * days;
};

calculatePrice(450, 30);  // 13500
```

---

## Условия

```javascript
const price = 450;

if (price < 400) {
    console.log("Дёшево");
} else if (price < 600) {
    console.log("Средняя цена");
} else {
    console.log("Дорого");
}

// Тернарный оператор (короткий if)
const label = price < 400 ? "Дёшево" : "Дорого";
```

### Операторы сравнения:

| Оператор | Значение |
|----------|----------|
| `===` | Строго равно |
| `!==` | Строго не равно |
| `<` | Меньше |
| `>` | Больше |
| `<=` | Меньше или равно |
| `>=` | Больше или равно |
| `&&` | И (оба условия) |
| `\|\|` | Или (хотя бы одно) |

---

## Массивы

```javascript
const apartments = ["Центр", "Европа", "Винком"];

// Доступ по индексу (с 0)
apartments[0];  // "Центр"
apartments[1];  // "Европа"

// Длина массива
apartments.length;  // 3

// Добавить элемент
apartments.push("Пляж");

// Удалить последний
apartments.pop();
```

### Перебор массива:

```javascript
const prices = [400, 450, 500];

// forEach — для каждого элемента
prices.forEach(price => {
    console.log(price);
});

// map — создать новый массив
const doubled = prices.map(price => price * 2);
// [800, 900, 1000]

// filter — отфильтровать
const cheap = prices.filter(price => price < 450);
// [400]

// find — найти один элемент
const found = prices.find(price => price === 450);
// 450
```

---

## Объекты

```javascript
const apartment = {
    id: 1,
    title: "Квартира в центре",
    price: 450,
    rooms: 2,
    amenities: ["Wi-Fi", "Кондиционер"]
};

// Доступ к свойствам
apartment.title;      // "Квартира в центре"
apartment["price"];   // 450

// Изменение
apartment.price = 500;

// Добавление
apartment.available = true;
```

### Деструктуризация:

```javascript
// Извлечение свойств
const { title, price } = apartment;
console.log(title);  // "Квартира в центре"
console.log(price);  // 450

// С массивами
const [first, second] = ["Центр", "Европа"];
console.log(first);  // "Центр"
```

---

## Асинхронность

JavaScript может выполнять операции "в фоне" не блокируя страницу.

### Promise и async/await:

```javascript
// Старый способ (Promise)
fetch('/api/apartments')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// Современный способ (async/await)
const loadApartments = async () => {
    try {
        const response = await fetch('/api/apartments');
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error(error);
    }
};
```

---

## События

JavaScript реагирует на действия пользователя:

```javascript
// Клик
button.addEventListener('click', () => {
    console.log('Кнопка нажата!');
});

// Ввод текста
input.addEventListener('input', (event) => {
    console.log(event.target.value);
});

// Отправка формы
form.addEventListener('submit', (event) => {
    event.preventDefault();  // Не перезагружать страницу
    console.log('Форма отправлена');
});
```

### Популярные события:

| Событие | Когда срабатывает |
|---------|-------------------|
| `click` | Клик мышкой |
| `submit` | Отправка формы |
| `input` | Ввод в поле |
| `change` | Изменение значения |
| `mouseover` | Наведение мыши |
| `keydown` | Нажатие клавиши |
| `load` | Страница загружена |

---

## Работа с DOM

**DOM** (Document Object Model) — представление HTML в JavaScript.

```javascript
// Найти элемент
const button = document.getElementById('myButton');
const cards = document.querySelectorAll('.card');
const header = document.querySelector('header');

// Изменить содержимое
element.textContent = 'Новый текст';
element.innerHTML = '<strong>HTML</strong>';

// Изменить стили
element.style.color = 'red';
element.style.display = 'none';

// Изменить классы
element.classList.add('active');
element.classList.remove('hidden');
element.classList.toggle('open');

// Создать элемент
const div = document.createElement('div');
div.textContent = 'Новый блок';
document.body.appendChild(div);
```

---

## Модули (import/export)

Современный JavaScript разбивается на модули:

```javascript
// utils.js — экспорт
export const formatPrice = (price) => {
    return `$${price}`;
};

export const calculateTotal = (price, days) => {
    return price * days;
};

// app.js — импорт
import { formatPrice, calculateTotal } from './utils.js';

formatPrice(450);  // "$450"
```

### Default export:

```javascript
// Button.js
export default function Button() {
    return <button>Клик</button>;
}

// App.js
import Button from './Button.js';
```

---

## Проверь себя

**1. `const` означает что переменную:**
- a) Можно изменять
- b) Нельзя изменять
- c) Можно удалить
- d) Она глобальная

**2. Стрелочная функция выглядит как:**
- a) `function name() {}`
- b) `const name = () => {}`
- c) `def name():`
- d) `func name() {}`

**3. `async/await` используется для:**
- a) Стилей
- b) Асинхронных операций
- c) Циклов
- d) Условий

**4. `map` у массива:**
- a) Удаляет элементы
- b) Создаёт новый массив с изменёнными элементами
- c) Сортирует
- d) Находит элемент

<details>
<summary>Показать ответы</summary>

1. **b)** Нельзя изменять
2. **b)** `const name = () => {}`
3. **b)** Асинхронных операций
4. **b)** Создаёт новый массив с изменёнными элементами

</details>

---

## Итоги

Ты узнал:
- [x] Что такое JavaScript и где он работает
- [x] Переменные и типы данных
- [x] Функции (обычные и стрелочные)
- [x] Условия и операторы
- [x] Массивы и их методы
- [x] Объекты и деструктуризация
- [x] Асинхронность (async/await)
- [x] События и DOM

---

## Следующий шаг

Теперь изучим React — библиотеку для создания интерфейсов.

➡️ [Урок 4: React — компоненты](./04-react.md)
