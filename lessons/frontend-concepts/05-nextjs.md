# Урок 5: Next.js — фреймворк

> **Время:** 30 минут
> **Цель:** Понять что такое Next.js и как он расширяет React

---

## Что такое Next.js?

**Next.js** — фреймворк для React от Vercel.

### React vs Next.js:

| React | Next.js |
|-------|---------|
| Библиотека для UI | Полноценный фреймворк |
| Нужно настраивать роутинг | Роутинг "из коробки" |
| Только клиентский рендеринг | SSR, SSG, ISR |
| Нет backend | API Routes встроены |
| Нужен bundler | Всё настроено |

### Next.js = React + всё что нужно

```
Next.js включает:
✓ Роутинг (страницы)
✓ SSR/SSG (серверный рендеринг)
✓ API Routes (backend)
✓ Оптимизация изображений
✓ Шрифты
✓ SEO
```

---

## App Router — структура проекта

Next.js 14+ использует **App Router**:

```
src/
├── app/
│   ├── layout.tsx        # Общий layout
│   ├── page.tsx          # Главная (/)
│   ├── loading.tsx       # Индикатор загрузки
│   ├── error.tsx         # Страница ошибки
│   │
│   ├── apartments/
│   │   ├── page.tsx      # /apartments
│   │   └── [id]/
│   │       └── page.tsx  # /apartments/123
│   │
│   └── api/
│       └── apartments/
│           └── route.ts  # API endpoint
│
├── components/
│   └── ...
│
└── lib/
    └── ...
```

---

## Страницы (Pages)

### Базовая страница:

```tsx
// app/page.tsx — Главная (/)

export default function HomePage() {
    return (
        <main>
            <h1>Добро пожаловать</h1>
        </main>
    );
}
```

### Вложенные страницы:

```
app/
├── page.tsx              →  /
├── about/
│   └── page.tsx          →  /about
├── apartments/
│   ├── page.tsx          →  /apartments
│   └── [id]/
│       └── page.tsx      →  /apartments/123
```

### Динамические страницы:

```tsx
// app/apartments/[id]/page.tsx

interface Props {
    params: Promise<{ id: string }>;
}

export default async function ApartmentPage({ params }: Props) {
    const { id } = await params;

    // Загрузить данные
    const apartment = await getApartment(id);

    return (
        <article>
            <h1>{apartment.title}</h1>
            <p>{apartment.price}$/месяц</p>
        </article>
    );
}
```

---

## Layout — общий шаблон

```tsx
// app/layout.tsx

export default function RootLayout({
    children
}: {
    children: React.ReactNode
}) {
    return (
        <html lang="ru">
            <body>
                <header>Шапка</header>
                <main>{children}</main>
                <footer>Подвал</footer>
            </body>
        </html>
    );
}
```

### Вложенные layouts:

```tsx
// app/apartments/layout.tsx

export default function ApartmentsLayout({
    children
}: {
    children: React.ReactNode
}) {
    return (
        <div className="apartments-layout">
            <aside>Фильтры</aside>
            <div>{children}</div>
        </div>
    );
}
```

---

## Server Components vs Client Components

### Server Components (по умолчанию):

```tsx
// Выполняется на сервере
// Может напрямую обращаться к базе данных
// Не может использовать useState, useEffect

export default async function ApartmentsList() {
    const apartments = await db.apartment.findMany();

    return (
        <ul>
            {apartments.map(apt => (
                <li key={apt.id}>{apt.title}</li>
            ))}
        </ul>
    );
}
```

### Client Components:

```tsx
'use client';  // Директива — это клиентский компонент

import { useState } from 'react';

export default function Counter() {
    const [count, setCount] = useState(0);

    return (
        <button onClick={() => setCount(count + 1)}>
            {count}
        </button>
    );
}
```

### Когда что использовать:

| Server Component | Client Component |
|------------------|------------------|
| Загрузка данных | useState, useEffect |
| Доступ к базе | События (onClick) |
| Секретные ключи | Интерактивность |
| SEO-контент | Формы |

---

## API Routes

Backend прямо в Next.js:

```tsx
// app/api/apartments/route.ts

import { NextRequest, NextResponse } from 'next/server';

// GET /api/apartments
export async function GET(request: NextRequest) {
    const apartments = await db.apartment.findMany();
    return NextResponse.json(apartments);
}

// POST /api/apartments
export async function POST(request: NextRequest) {
    const body = await request.json();
    const apartment = await db.apartment.create({
        data: body
    });
    return NextResponse.json(apartment, { status: 201 });
}
```

### Динамические API:

```tsx
// app/api/apartments/[id]/route.ts

interface Props {
    params: Promise<{ id: string }>;
}

export async function GET(request: NextRequest, { params }: Props) {
    const { id } = await params;
    const apartment = await db.apartment.findUnique({
        where: { id }
    });

    if (!apartment) {
        return NextResponse.json(
            { error: 'Not found' },
            { status: 404 }
        );
    }

    return NextResponse.json(apartment);
}
```

---

## Загрузка данных

### На сервере (рекомендуется):

```tsx
// Server Component — данные загружаются на сервере

async function getApartments() {
    const res = await fetch('https://api.example.com/apartments');
    return res.json();
}

export default async function ApartmentsPage() {
    const apartments = await getApartments();

    return (
        <div>
            {apartments.map(apt => (
                <Card key={apt.id} {...apt} />
            ))}
        </div>
    );
}
```

### На клиенте:

```tsx
'use client';

import { useState, useEffect } from 'react';

export default function ApartmentsList() {
    const [apartments, setApartments] = useState([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        fetch('/api/apartments')
            .then(res => res.json())
            .then(data => {
                setApartments(data);
                setLoading(false);
            });
    }, []);

    if (loading) return <p>Загрузка...</p>;

    return (
        <div>
            {apartments.map(apt => (
                <Card key={apt.id} {...apt} />
            ))}
        </div>
    );
}
```

---

## Навигация

### Компонент Link:

```tsx
import Link from 'next/link';

export default function Navigation() {
    return (
        <nav>
            <Link href="/">Главная</Link>
            <Link href="/apartments">Каталог</Link>
            <Link href="/apartments/123">Квартира 123</Link>
        </nav>
    );
}
```

### Программная навигация:

```tsx
'use client';

import { useRouter } from 'next/navigation';

export default function SearchForm() {
    const router = useRouter();

    const handleSubmit = (e) => {
        e.preventDefault();
        router.push('/apartments?search=центр');
    };

    return <form onSubmit={handleSubmit}>...</form>;
}
```

---

## Метаданные (SEO)

```tsx
// app/apartments/page.tsx

import { Metadata } from 'next';

export const metadata: Metadata = {
    title: 'Квартиры в Нячанге | Аренда',
    description: 'Снять квартиру в Нячанге. 100+ вариантов.',
    openGraph: {
        title: 'Квартиры в Нячанге',
        images: ['/og-image.jpg'],
    },
};

export default function ApartmentsPage() {
    return <div>...</div>;
}
```

### Динамические метаданные:

```tsx
export async function generateMetadata({ params }): Promise<Metadata> {
    const apartment = await getApartment(params.id);

    return {
        title: apartment.title,
        description: apartment.description,
    };
}
```

---

## Проверь себя

**1. Next.js это:**
- a) База данных
- b) Фреймворк для React
- c) CSS-библиотека
- d) Браузер

**2. App Router определяет роуты через:**
- a) Конфигурационный файл
- b) Структуру папок
- c) База данных
- d) DNS

**3. 'use client' означает:**
- a) Серверный компонент
- b) Клиентский компонент
- c) API endpoint
- d) База данных

**4. API Routes находятся в:**
- a) app/api/
- b) src/api/
- c) pages/
- d) public/

<details>
<summary>Показать ответы</summary>

1. **b)** Фреймворк для React
2. **b)** Структуру папок
3. **b)** Клиентский компонент
4. **a)** app/api/

</details>

---

## Итоги

Ты узнал:
- [x] Что такое Next.js и чем он лучше React
- [x] App Router — структура на основе папок
- [x] Server vs Client Components
- [x] API Routes — backend в Next.js
- [x] Загрузка данных на сервере
- [x] Навигация (Link, useRouter)
- [x] Метаданные для SEO

---

## Следующий шаг

Теперь изучим TypeScript — типизацию для JavaScript.

➡️ [Урок 6: TypeScript — типы](./06-typescript.md)
