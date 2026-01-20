# Урок 6: TypeScript — типы

> **Время:** 25 минут
> **Цель:** Понять зачем нужен TypeScript и как читать типы

---

## Что такое TypeScript?

**TypeScript** — JavaScript с типами.

```typescript
// JavaScript — без типов
const price = 450;
const title = "Квартира";

// TypeScript — с типами
const price: number = 450;
const title: string = "Квартира";
```

---

## Зачем нужны типы?

### Без TypeScript:

```javascript
function calculateTotal(price, days) {
    return price * days;
}

// Ошибка — передали строку вместо числа
calculateTotal("450", 30);  // "450450450..." — баг!
```

### С TypeScript:

```typescript
function calculateTotal(price: number, days: number): number {
    return price * days;
}

calculateTotal("450", 30);  // ❌ Ошибка! TypeScript не даст
calculateTotal(450, 30);    // ✅ 13500
```

### Преимущества:

```
✓ Ошибки видны ДО запуска кода
✓ Автодополнение в редакторе
✓ Документация в коде
✓ AI лучше понимает код
```

---

## Базовые типы

```typescript
// Примитивы
const name: string = "Нячанг";
const price: number = 450;
const available: boolean = true;

// Массивы
const rooms: number[] = [1, 2, 3];
const cities: string[] = ["Нячанг", "Ханой"];

// Объект
const apartment: {
    title: string;
    price: number;
} = {
    title: "Квартира",
    price: 450
};

// Функция
const greet = (name: string): string => {
    return `Привет, ${name}`;
};
```

---

## Interface — описание объекта

```typescript
interface Apartment {
    id: string;
    title: string;
    price: number;
    rooms: number;
    available: boolean;
}

// Теперь используем
const apartment: Apartment = {
    id: "1",
    title: "Квартира в центре",
    price: 450,
    rooms: 2,
    available: true
};

// В функции
function displayApartment(apt: Apartment) {
    console.log(apt.title);
}
```

### Опциональные поля:

```typescript
interface Apartment {
    id: string;
    title: string;
    price: number;
    description?: string;  // Необязательное поле
    discount?: number;     // Может быть undefined
}
```

### Расширение interface:

```typescript
interface BaseEntity {
    id: string;
    createdAt: Date;
}

interface Apartment extends BaseEntity {
    title: string;
    price: number;
}

// Apartment теперь включает: id, createdAt, title, price
```

---

## Type — альтернатива interface

```typescript
// Type для объекта (почти как interface)
type Apartment = {
    id: string;
    title: string;
    price: number;
};

// Type для примитивов
type ID = string;
type Price = number;

// Union type — одно ИЛИ другое
type Status = "available" | "occupied" | "reserved";

// Использование
const status: Status = "available";  // ✅
const status: Status = "unknown";    // ❌ Ошибка
```

### Interface vs Type:

```typescript
// Interface — для объектов, можно расширять
interface User {
    name: string;
}

// Type — для всего, объединения
type ID = string | number;
type Response = Success | Error;
```

---

## Типы для React

### Props компонента:

```tsx
interface ApartmentCardProps {
    title: string;
    price: number;
    image: string;
    onFavorite?: () => void;
}

const ApartmentCard = ({ title, price, image, onFavorite }: ApartmentCardProps) => {
    return (
        <div>
            <img src={image} alt={title} />
            <h2>{title}</h2>
            <p>${price}/месяц</p>
            {onFavorite && (
                <button onClick={onFavorite}>❤️</button>
            )}
        </div>
    );
};
```

### Children:

```tsx
interface LayoutProps {
    children: React.ReactNode;
}

const Layout = ({ children }: LayoutProps) => {
    return (
        <div className="layout">
            {children}
        </div>
    );
};
```

### События:

```tsx
interface FormProps {
    onSubmit: (data: FormData) => void;
}

const Form = ({ onSubmit }: FormProps) => {
    const handleSubmit = (e: React.FormEvent) => {
        e.preventDefault();
        // ...
    };

    const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
        console.log(e.target.value);
    };

    return <form onSubmit={handleSubmit}>...</form>;
};
```

---

## Generics — обобщённые типы

```typescript
// Функция работает с любым типом
function getFirst<T>(items: T[]): T {
    return items[0];
}

getFirst<string>(["a", "b"]);  // "a" (string)
getFirst<number>([1, 2, 3]);   // 1 (number)

// TypeScript сам определяет тип
getFirst(["a", "b"]);  // "a" (string)
```

### В React:

```tsx
interface ListProps<T> {
    items: T[];
    renderItem: (item: T) => React.ReactNode;
}

function List<T>({ items, renderItem }: ListProps<T>) {
    return (
        <ul>
            {items.map((item, i) => (
                <li key={i}>{renderItem(item)}</li>
            ))}
        </ul>
    );
}

// Использование
<List
    items={apartments}
    renderItem={(apt) => <span>{apt.title}</span>}
/>
```

---

## API типы

```typescript
// Типы для API
interface ApartmentsResponse {
    data: Apartment[];
    pagination: {
        page: number;
        total: number;
        perPage: number;
    };
}

// Fetch с типами
async function getApartments(): Promise<ApartmentsResponse> {
    const res = await fetch('/api/apartments');
    return res.json();
}

// Использование
const response = await getApartments();
response.data.forEach(apt => {
    console.log(apt.title);  // TypeScript знает что это string
});
```

---

## Полезные утилиты типов

```typescript
interface Apartment {
    id: string;
    title: string;
    price: number;
}

// Partial — все поля опциональны
type ApartmentUpdate = Partial<Apartment>;
// { id?: string; title?: string; price?: number }

// Pick — выбрать поля
type ApartmentPreview = Pick<Apartment, 'title' | 'price'>;
// { title: string; price: number }

// Omit — исключить поля
type ApartmentCreate = Omit<Apartment, 'id'>;
// { title: string; price: number }

// Required — все поля обязательны
type RequiredApartment = Required<Apartment>;
```

---

## Как читать типы

```typescript
// Читай как предложение:
interface Props {
    title: string;           // title — это строка
    price: number;           // price — это число
    rooms?: number;          // rooms — это число или undefined
    onFavorite: () => void;  // onFavorite — функция без параметров и результата
    onClick: (id: string) => void;  // onClick — функция принимающая id
}

// Promise<T> — промис возвращающий T
async function getData(): Promise<Apartment[]> { ... }

// T | null — либо T, либо null
const apartment: Apartment | null = null;
```

---

## Проверь себя

**1. TypeScript нужен для:**
- a) Стилей
- b) Проверки типов
- c) Базы данных
- d) Роутинга

**2. Interface описывает:**
- a) Стили компонента
- b) Структуру объекта
- c) API endpoint
- d) CSS-класс

**3. `title?: string` означает:**
- a) title обязательный
- b) title может быть undefined
- c) title — это число
- d) title — это массив

**4. `Promise<Apartment[]>` означает:**
- a) Массив промисов
- b) Промис возвращающий массив Apartment
- c) Один Apartment
- d) Ошибка

<details>
<summary>Показать ответы</summary>

1. **b)** Проверки типов
2. **b)** Структуру объекта
3. **b)** title может быть undefined
4. **b)** Промис возвращающий массив Apartment

</details>

---

## Итоги

Ты узнал:
- [x] Что такое TypeScript и зачем нужен
- [x] Базовые типы (string, number, boolean, array)
- [x] Interface и Type
- [x] Типы для React-компонентов
- [x] Generics
- [x] Утилиты типов (Partial, Pick, Omit)

---

## Следующий шаг

Теперь соберём всё вместе и посмотрим как это работает.

➡️ [Урок 7: Как всё связано](./07-putting-together.md)
