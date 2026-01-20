# Урок 4: React — компоненты

> **Время:** 30 минут
> **Цель:** Понять как работает React и компонентный подход

---

## Что такое React?

**React** — библиотека для создания пользовательских интерфейсов.

### Главная идея:

```
Вместо:  Одна большая HTML-страница
React:   Много маленьких компонентов
```

### Преимущества:

```
✓ Переиспользование — компонент пишется один раз
✓ Читаемость — маленькие понятные блоки
✓ Обновление — меняется только нужная часть страницы
```

---

## Компонент

**Компонент** — функция, которая возвращает JSX (похоже на HTML).

```jsx
// Простой компонент
function Button() {
    return <button>Нажми меня</button>;
}

// Стрелочная функция (чаще используется)
const Button = () => {
    return <button>Нажми меня</button>;
};

// Использование
<Button />
```

### JSX — HTML в JavaScript:

```jsx
const Card = () => {
    return (
        <div className="card">
            <h2>Заголовок</h2>
            <p>Описание</p>
        </div>
    );
};
```

**Отличия от HTML:**
- `class` → `className`
- `for` → `htmlFor`
- Закрывающие теги обязательны: `<img />`, `<br />`

---

## Props — параметры компонента

**Props** — данные, которые передаются в компонент.

```jsx
// Компонент принимает props
const Greeting = (props) => {
    return <h1>Привет, {props.name}!</h1>;
};

// Использование
<Greeting name="Миша" />
// Результат: <h1>Привет, Миша!</h1>
```

### Деструктуризация props:

```jsx
const Greeting = ({ name, age }) => {
    return (
        <div>
            <h1>Привет, {name}!</h1>
            <p>Тебе {age} лет</p>
        </div>
    );
};

<Greeting name="Миша" age={25} />
```

### Пример: Карточка квартиры

```jsx
const ApartmentCard = ({ title, price, rooms, image }) => {
    return (
        <article className="card">
            <img src={image} alt={title} />
            <h2>{title}</h2>
            <p>{rooms} комнат</p>
            <p className="price">${price}/месяц</p>
        </article>
    );
};

// Использование
<ApartmentCard
    title="Квартира в центре"
    price={450}
    rooms={2}
    image="/photo.jpg"
/>
```

---

## State — состояние компонента

**State** — данные, которые могут меняться и влияют на отображение.

```jsx
import { useState } from 'react';

const Counter = () => {
    // useState возвращает [значение, функцию-изменения]
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>Счётчик: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                +1
            </button>
        </div>
    );
};
```

### Как это работает:

```
1. useState(0) — начальное значение 0
2. count — текущее значение
3. setCount — функция для изменения
4. При изменении — компонент перерисовывается
```

### Пример: Переключатель избранного

```jsx
const FavoriteButton = () => {
    const [isFavorite, setIsFavorite] = useState(false);

    return (
        <button onClick={() => setIsFavorite(!isFavorite)}>
            {isFavorite ? '❤️' : '🤍'}
        </button>
    );
};
```

---

## События

```jsx
const Form = () => {
    const [value, setValue] = useState('');

    const handleSubmit = (e) => {
        e.preventDefault();  // Не перезагружать страницу
        console.log('Отправлено:', value);
    };

    return (
        <form onSubmit={handleSubmit}>
            <input
                value={value}
                onChange={(e) => setValue(e.target.value)}
            />
            <button type="submit">Отправить</button>
        </form>
    );
};
```

### Популярные события:

| React | HTML | Когда |
|-------|------|-------|
| `onClick` | onclick | Клик |
| `onChange` | onchange | Изменение |
| `onSubmit` | onsubmit | Отправка формы |
| `onMouseOver` | onmouseover | Наведение |

---

## useEffect — побочные эффекты

**useEffect** — выполняет код при определённых условиях.

```jsx
import { useState, useEffect } from 'react';

const ApartmentsList = () => {
    const [apartments, setApartments] = useState([]);
    const [loading, setLoading] = useState(true);

    // Выполняется при монтировании компонента
    useEffect(() => {
        const fetchData = async () => {
            const response = await fetch('/api/apartments');
            const data = await response.json();
            setApartments(data);
            setLoading(false);
        };

        fetchData();
    }, []);  // [] — выполнить один раз

    if (loading) return <p>Загрузка...</p>;

    return (
        <div>
            {apartments.map(apt => (
                <ApartmentCard key={apt.id} {...apt} />
            ))}
        </div>
    );
};
```

### Зависимости useEffect:

```jsx
// Выполняется один раз при монтировании
useEffect(() => { ... }, []);

// Выполняется при изменении value
useEffect(() => { ... }, [value]);

// Выполняется при каждом рендере (редко нужно)
useEffect(() => { ... });
```

---

## Списки и key

При рендере списков нужен уникальный `key`:

```jsx
const ApartmentsList = ({ apartments }) => {
    return (
        <div>
            {apartments.map(apartment => (
                <ApartmentCard
                    key={apartment.id}  // Уникальный ключ!
                    title={apartment.title}
                    price={apartment.price}
                />
            ))}
        </div>
    );
};
```

**Зачем key?** React использует его для оптимизации обновлений.

---

## Условный рендеринг

```jsx
const StatusBadge = ({ isAvailable }) => {
    // Тернарный оператор
    return (
        <span className={isAvailable ? 'green' : 'red'}>
            {isAvailable ? 'Свободна' : 'Занята'}
        </span>
    );
};

// С && (если условие true — показать)
const Card = ({ apartment }) => {
    return (
        <div>
            <h2>{apartment.title}</h2>
            {apartment.discount && (
                <span className="badge">Скидка!</span>
            )}
        </div>
    );
};
```

---

## Структура компонентов

```
src/
├── components/
│   ├── ui/                    # Базовые компоненты
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   └── Card.tsx
│   │
│   └── features/              # Компоненты-фичи
│       ├── ApartmentCard.tsx
│       ├── SearchForm.tsx
│       └── FavoriteButton.tsx
│
└── app/
    └── page.tsx               # Страница
```

---

## Проверь себя

**1. Компонент в React это:**
- a) HTML-тег
- b) Функция возвращающая JSX
- c) CSS-класс
- d) База данных

**2. Props это:**
- a) Стили компонента
- b) Данные переданные в компонент
- c) Состояние
- d) Событие

**3. useState нужен для:**
- a) Стилей
- b) Данных которые могут меняться
- c) Роутинга
- d) API запросов

**4. key в списках нужен для:**
- a) Стилей
- b) Оптимизации React
- c) SEO
- d) Безопасности

<details>
<summary>Показать ответы</summary>

1. **b)** Функция возвращающая JSX
2. **b)** Данные переданные в компонент
3. **b)** Данных которые могут меняться
4. **b)** Оптимизации React

</details>

---

## Итоги

Ты узнал:
- [x] Что такое React и компоненты
- [x] JSX — HTML в JavaScript
- [x] Props — параметры компонента
- [x] State — изменяемые данные
- [x] События (onClick, onChange)
- [x] useEffect — побочные эффекты
- [x] Списки и key

---

## Следующий шаг

Теперь изучим Next.js — фреймворк на базе React.

➡️ [Урок 5: Next.js — фреймворк](./05-nextjs.md)
