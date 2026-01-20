# Урок 4: Типичные ошибки

> **Время:** 25 минут
> **Цель:** Знать частые ошибки и их решения

---

## 1. Cannot read properties of undefined

```
TypeError: Cannot read properties of undefined (reading 'name')
```

### Причина:

```javascript
const user = undefined;
console.log(user.name);  // Ошибка!
```

### Решение:

```javascript
// Optional chaining
console.log(user?.name);

// Или проверка
if (user) {
    console.log(user.name);
}

// Или значение по умолчанию
console.log(user?.name ?? 'Нет имени');
```

---

## 2. Hydration mismatch

```
Error: Hydration failed because the initial UI does not match
```

### Причина:

```jsx
// Сервер и клиент рендерят разное
function Component() {
    return <p>{new Date().toLocaleString()}</p>;  // Разное время!
}
```

### Решение:

```jsx
'use client';

function Component() {
    const [date, setDate] = useState<string>();

    useEffect(() => {
        setDate(new Date().toLocaleString());
    }, []);

    return <p>{date}</p>;
}
```

---

## 3. Missing 'use client'

```
Error: You're importing a component that needs useState.
It only works in a Client Component.
```

### Решение:

```jsx
'use client';  // Добавить в начало файла

import { useState } from 'react';

export function Counter() {
    const [count, setCount] = useState(0);
    // ...
}
```

---

## 4. Missing key prop

```
Warning: Each child in a list should have a unique "key" prop.
```

### Причина:

```jsx
{items.map(item => (
    <div>{item.name}</div>  // Нет key!
))}
```

### Решение:

```jsx
{items.map(item => (
    <div key={item.id}>{item.name}</div>  // Добавили key
))}
```

---

## 5. async params в Next.js 14

```
Error: Cannot access 'id' before initialization
```

### Причина (Next.js 14+):

```tsx
// Старый синтаксис не работает
export default function Page({ params }) {
    const id = params.id;  // Ошибка!
}
```

### Решение:

```tsx
interface Props {
    params: Promise<{ id: string }>;
}

export default async function Page({ params }: Props) {
    const { id } = await params;  // await!
    // ...
}
```

---

## 6. CORS ошибка

```
Access to fetch at 'https://api.example.com'
has been blocked by CORS policy
```

### Причина:

Браузер блокирует запросы к другому домену.

### Решение:

```typescript
// В API route добавить заголовки
return new Response(JSON.stringify(data), {
    headers: {
        'Access-Control-Allow-Origin': '*',
        'Content-Type': 'application/json'
    }
});

// Или использовать прокси через свой API
// /api/proxy → внешний API
```

---

## 7. Module not found

```
Error: Module not found: Can't resolve '@/components/Button'
```

### Возможные причины:

```
1. Опечатка в пути
2. Файл не существует
3. Неправильный регистр (Linux чувствителен)
4. Не настроен @ alias
```

### Решение:

```json
// tsconfig.json
{
    "compilerOptions": {
        "paths": {
            "@/*": ["./src/*"]
        }
    }
}
```

---

## 8. 404 на API

```
GET /api/apartments 404 (Not Found)
```

### Причины:

```
1. Файл не в правильной папке
2. Не экспортируется функция GET/POST
3. Опечатка в пути
```

### Проверь:

```
app/
└── api/
    └── apartments/
        └── route.ts   ← Правильный путь

// route.ts
export async function GET() { ... }  // Именно GET
```

---

## 9. Prisma: Record not found

```
Error: No Apartment found
```

### Решение:

```typescript
const apartment = await db.apartment.findUnique({
    where: { id }
});

if (!apartment) {
    return NextResponse.json(
        { error: 'Not found' },
        { status: 404 }
    );
}
```

---

## 10. Infinite loop

```
Warning: Maximum update depth exceeded
```

### Причина:

```jsx
useEffect(() => {
    setData(fetchData());  // Меняет state
}, [data]);  // Зависит от data → бесконечный цикл!
```

### Решение:

```jsx
useEffect(() => {
    fetchData().then(setData);
}, []);  // Пустой массив — один раз
```

---

## Чеклист отладки

```
□ Прочитал полное сообщение об ошибки
□ Нашёл файл и строку
□ Проверил что переменные определены
□ Добавил console.log для проверки
□ Проверил Network в DevTools
□ Проверил Console в DevTools
□ Очистил кэш и перезапустил
□ Описал проблему для AI
```

---

## Итоги курса Debugging Basics

Ты изучил:
- [x] Как читать ошибки
- [x] DevTools браузера
- [x] Как описывать проблемы
- [x] Типичные ошибки и решения

---

## Поздравляем!

Ты прошёл все курсы:

```
✅ Git и GitHub
✅ Smart Vibe Coding
✅ Web Basics
✅ Frontend Concepts
✅ Database Concepts
✅ API Concepts
✅ Design Basics
✅ Debugging Basics
```

Теперь ты готов работать с AI над реальными проектами!
