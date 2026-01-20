# Урок 7: Как всё связано

> **Время:** 20 минут
> **Цель:** Увидеть полную картину frontend-разработки

---

## Полный стек

```
┌─────────────────────────────────────────────────────────────┐
│                   FRONTEND STACK                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Next.js                                                    │
│   └── React                                                  │
│       └── TypeScript                                         │
│           └── JavaScript                                     │
│               └── HTML + CSS (Tailwind)                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Что за что отвечает:

| Технология | Роль |
|------------|------|
| **HTML** | Структура страницы |
| **CSS/Tailwind** | Стили и внешний вид |
| **JavaScript** | Логика и интерактивность |
| **TypeScript** | Типы и проверка ошибок |
| **React** | Компоненты и состояние |
| **Next.js** | Роутинг, SSR, API |

---

## Пример: Карточка квартиры

### Полный код компонента:

```tsx
// components/ApartmentCard.tsx

'use client';

import { useState } from 'react';
import Image from 'next/image';
import Link from 'next/link';

// TypeScript — типы
interface ApartmentCardProps {
    id: string;
    title: string;
    price: number;
    image: string;
    rooms: number;
    district: string;
}

// React — компонент
export default function ApartmentCard({
    id,
    title,
    price,
    image,
    rooms,
    district
}: ApartmentCardProps) {
    // React — состояние
    const [isFavorite, setIsFavorite] = useState(false);

    // JavaScript — обработчик
    const handleFavorite = () => {
        setIsFavorite(!isFavorite);
    };

    // JSX — HTML + CSS (Tailwind)
    return (
        <article className="bg-white rounded-lg shadow-md overflow-hidden">
            {/* Next.js — оптимизированные картинки */}
            <Image
                src={image}
                alt={title}
                width={400}
                height={300}
                className="w-full h-48 object-cover"
            />

            <div className="p-4">
                {/* HTML — структура */}
                <h2 className="text-xl font-bold mb-2">{title}</h2>

                <div className="flex gap-2 text-gray-600 mb-4">
                    <span>{rooms} комнат</span>
                    <span>•</span>
                    <span>{district}</span>
                </div>

                <div className="flex justify-between items-center">
                    <span className="text-2xl font-bold text-blue-600">
                        ${price}/мес
                    </span>

                    <div className="flex gap-2">
                        {/* React — событие */}
                        <button
                            onClick={handleFavorite}
                            className="p-2 rounded-full hover:bg-gray-100"
                        >
                            {isFavorite ? '❤️' : '🤍'}
                        </button>

                        {/* Next.js — навигация */}
                        <Link
                            href={`/apartments/${id}`}
                            className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600"
                        >
                            Подробнее
                        </Link>
                    </div>
                </div>
            </div>
        </article>
    );
}
```

---

## Пример: Страница каталога

```tsx
// app/apartments/page.tsx

import { Metadata } from 'next';
import ApartmentCard from '@/components/ApartmentCard';

// Next.js — SEO
export const metadata: Metadata = {
    title: 'Квартиры в Нячанге | Аренда',
    description: 'Снять квартиру в Нячанге. 100+ вариантов.'
};

// TypeScript — тип данных
interface Apartment {
    id: string;
    title: string;
    price: number;
    image: string;
    rooms: number;
    district: string;
}

// JavaScript — загрузка данных
async function getApartments(): Promise<Apartment[]> {
    const res = await fetch('https://api.example.com/apartments', {
        next: { revalidate: 60 }  // Next.js — кэш 60 секунд
    });
    return res.json();
}

// React — компонент страницы
export default async function ApartmentsPage() {
    const apartments = await getApartments();

    return (
        <main className="container mx-auto px-4 py-8">
            <h1 className="text-3xl font-bold mb-8">
                Квартиры в Нячанге
            </h1>

            {/* CSS Grid через Tailwind */}
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                {apartments.map(apartment => (
                    <ApartmentCard
                        key={apartment.id}
                        {...apartment}
                    />
                ))}
            </div>
        </main>
    );
}
```

---

## Пример: API endpoint

```tsx
// app/api/apartments/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { db } from '@/lib/db';

// TypeScript — типы
interface ApartmentFilters {
    district?: string;
    priceMin?: number;
    priceMax?: number;
    rooms?: number;
}

// Next.js — API Route
export async function GET(request: NextRequest) {
    // JavaScript — получение параметров
    const { searchParams } = new URL(request.url);

    const filters: ApartmentFilters = {
        district: searchParams.get('district') || undefined,
        priceMin: searchParams.get('priceMin')
            ? Number(searchParams.get('priceMin'))
            : undefined,
        priceMax: searchParams.get('priceMax')
            ? Number(searchParams.get('priceMax'))
            : undefined,
    };

    // Prisma — запрос к базе
    const apartments = await db.apartment.findMany({
        where: {
            district: filters.district,
            price: {
                gte: filters.priceMin,
                lte: filters.priceMax,
            },
        },
        orderBy: { createdAt: 'desc' },
    });

    // Next.js — ответ
    return NextResponse.json({
        data: apartments,
        count: apartments.length,
    });
}
```

---

## Структура проекта

```
src/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Общий layout
│   ├── page.tsx                  # Главная
│   ├── apartments/
│   │   ├── page.tsx              # Каталог
│   │   └── [id]/
│   │       └── page.tsx          # Детальная
│   └── api/
│       └── apartments/
│           └── route.ts          # API
│
├── components/                   # React компоненты
│   ├── ui/                       # Базовые (Button, Input)
│   │   ├── Button.tsx
│   │   └── Input.tsx
│   └── features/                 # Фичи
│       ├── ApartmentCard.tsx
│       └── SearchForm.tsx
│
├── lib/                          # Утилиты
│   ├── db.ts                     # Prisma клиент
│   └── utils.ts                  # Хелперы
│
├── types/                        # TypeScript типы
│   └── apartment.ts
│
└── styles/
    └── globals.css               # Глобальные стили + Tailwind
```

---

## Поток данных

```
┌─────────────────────────────────────────────────────────────┐
│                     ПОТОК ДАННЫХ                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   1. Пользователь открывает /apartments                      │
│         ↓                                                    │
│   2. Next.js вызывает page.tsx (Server Component)            │
│         ↓                                                    │
│   3. getApartments() загружает данные                        │
│         ↓                                                    │
│   4. API /api/apartments запрашивает базу                    │
│         ↓                                                    │
│   5. Prisma получает данные из PostgreSQL                    │
│         ↓                                                    │
│   6. Данные возвращаются как JSON                            │
│         ↓                                                    │
│   7. React рендерит компоненты с данными                     │
│         ↓                                                    │
│   8. Tailwind применяет стили                                │
│         ↓                                                    │
│   9. HTML отправляется в браузер                             │
│         ↓                                                    │
│   10. Пользователь видит страницу                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Чеклист понимания

После этого курса ты должен понимать:

```
□ HTML — теги, структура, семантика
□ CSS — селекторы, свойства, Flexbox, Tailwind
□ JavaScript — переменные, функции, массивы, async
□ React — компоненты, props, state, useEffect
□ Next.js — страницы, layout, API Routes
□ TypeScript — типы, interface, generics
```

---

## Как использовать эти знания

### Когда читаешь код:

```
1. Определи технологию (React? Next.js?)
2. Найди компоненты
3. Посмотри props и types
4. Проследи поток данных
5. Пойми что делает каждая часть
```

### Когда даёшь задачу AI:

```
"Создай компонент ApartmentCard

Props:
- title: string
- price: number
- image: string

Использует:
- Next.js Image
- Tailwind для стилей
- useState для избранного"
```

---

## Итоги курса Frontend Concepts

Ты изучил:
- [x] HTML — структура веб-страниц
- [x] CSS и Tailwind — стилизация
- [x] JavaScript — логика и интерактивность
- [x] React — компонентный подход
- [x] Next.js — fullstack фреймворк
- [x] TypeScript — типизация
- [x] Как всё работает вместе

---

## Следующий курс

Теперь изучим как работают базы данных.

➡️ [Database Concepts](../database-concepts/README.md)
