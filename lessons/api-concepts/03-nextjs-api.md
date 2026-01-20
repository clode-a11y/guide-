# Урок 3: API в Next.js

> **Время:** 25 минут
> **Цель:** Научиться создавать API в Next.js

---

## Route Handlers

В Next.js 14+ API создаётся через **Route Handlers**:

```
app/
└── api/
    ├── apartments/
    │   ├── route.ts          →  /api/apartments
    │   └── [id]/
    │       └── route.ts      →  /api/apartments/:id
    │
    └── users/
        └── route.ts          →  /api/users
```

---

## Базовый пример

```typescript
// app/api/apartments/route.ts

import { NextRequest, NextResponse } from 'next/server';

// GET /api/apartments
export async function GET(request: NextRequest) {
    const apartments = [
        { id: '1', title: 'Квартира 1', price: 450 },
        { id: '2', title: 'Квартира 2', price: 500 }
    ];

    return NextResponse.json(apartments);
}

// POST /api/apartments
export async function POST(request: NextRequest) {
    const body = await request.json();

    // Валидация, сохранение в БД...

    return NextResponse.json(
        { id: '3', ...body },
        { status: 201 }
    );
}
```

---

## Доступ к параметрам

### Query параметры:

```typescript
// GET /api/apartments?district=center&limit=10

export async function GET(request: NextRequest) {
    const { searchParams } = new URL(request.url);

    const district = searchParams.get('district');  // "center"
    const limit = searchParams.get('limit');        // "10"

    // Используем для фильтрации...
}
```

### URL параметры:

```typescript
// app/api/apartments/[id]/route.ts
// GET /api/apartments/123

interface Props {
    params: Promise<{ id: string }>;
}

export async function GET(
    request: NextRequest,
    { params }: Props
) {
    const { id } = await params;  // "123"

    // Получаем квартиру по id...
}
```

---

## Полный CRUD пример

### GET (список):

```typescript
// app/api/apartments/route.ts

import { db } from '@/lib/db';

export async function GET(request: NextRequest) {
    const { searchParams } = new URL(request.url);

    const district = searchParams.get('district');
    const limit = parseInt(searchParams.get('limit') || '10');
    const page = parseInt(searchParams.get('page') || '1');

    const where = {
        ...(district && { districtId: district }),
        deletedAt: null
    };

    const [data, total] = await Promise.all([
        db.apartment.findMany({
            where,
            include: { district: true },
            take: limit,
            skip: (page - 1) * limit,
            orderBy: { createdAt: 'desc' }
        }),
        db.apartment.count({ where })
    ]);

    return NextResponse.json({
        data,
        pagination: {
            page,
            perPage: limit,
            total,
            totalPages: Math.ceil(total / limit)
        }
    });
}
```

### POST (создание):

```typescript
export async function POST(request: NextRequest) {
    try {
        const body = await request.json();

        // Валидация
        if (!body.title || !body.price) {
            return NextResponse.json(
                { error: 'title и price обязательны' },
                { status: 400 }
            );
        }

        const apartment = await db.apartment.create({
            data: {
                title: body.title,
                price: body.price,
                districtId: body.districtId
            }
        });

        return NextResponse.json(apartment, { status: 201 });

    } catch (error) {
        return NextResponse.json(
            { error: 'Ошибка сервера' },
            { status: 500 }
        );
    }
}
```

### GET (один):

```typescript
// app/api/apartments/[id]/route.ts

export async function GET(
    request: NextRequest,
    { params }: { params: Promise<{ id: string }> }
) {
    const { id } = await params;

    const apartment = await db.apartment.findUnique({
        where: { id },
        include: {
            district: true,
            photos: true
        }
    });

    if (!apartment) {
        return NextResponse.json(
            { error: 'Не найдено' },
            { status: 404 }
        );
    }

    return NextResponse.json(apartment);
}
```

### PUT (обновление):

```typescript
export async function PUT(
    request: NextRequest,
    { params }: { params: Promise<{ id: string }> }
) {
    const { id } = await params;
    const body = await request.json();

    try {
        const apartment = await db.apartment.update({
            where: { id },
            data: body
        });

        return NextResponse.json(apartment);

    } catch (error) {
        return NextResponse.json(
            { error: 'Не найдено' },
            { status: 404 }
        );
    }
}
```

### DELETE:

```typescript
export async function DELETE(
    request: NextRequest,
    { params }: { params: Promise<{ id: string }> }
) {
    const { id } = await params;

    try {
        // Soft delete
        await db.apartment.update({
            where: { id },
            data: { deletedAt: new Date() }
        });

        return new NextResponse(null, { status: 204 });

    } catch (error) {
        return NextResponse.json(
            { error: 'Не найдено' },
            { status: 404 }
        );
    }
}
```

---

## Валидация с Zod

```typescript
import { z } from 'zod';

const CreateApartmentSchema = z.object({
    title: z.object({
        ru: z.string().min(1),
        en: z.string().min(1)
    }),
    price: z.number().positive(),
    rooms: z.number().int().min(1).max(10),
    districtId: z.string().uuid()
});

export async function POST(request: NextRequest) {
    const body = await request.json();

    const result = CreateApartmentSchema.safeParse(body);

    if (!result.success) {
        return NextResponse.json(
            {
                error: 'Ошибка валидации',
                details: result.error.issues
            },
            { status: 422 }
        );
    }

    const apartment = await db.apartment.create({
        data: result.data
    });

    return NextResponse.json(apartment, { status: 201 });
}
```

---

## Авторизация

```typescript
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';

export async function POST(request: NextRequest) {
    // Проверяем авторизацию
    const session = await getServerSession(authOptions);

    if (!session) {
        return NextResponse.json(
            { error: 'Unauthorized' },
            { status: 401 }
        );
    }

    // Проверяем права
    if (session.user.role !== 'admin') {
        return NextResponse.json(
            { error: 'Forbidden' },
            { status: 403 }
        );
    }

    // Продолжаем...
}
```

---

## Обработка ошибок

```typescript
// lib/api-error.ts

export class ApiError extends Error {
    constructor(
        public statusCode: number,
        message: string
    ) {
        super(message);
    }
}

// В route handler:
export async function GET(request: NextRequest) {
    try {
        // Логика...

    } catch (error) {
        if (error instanceof ApiError) {
            return NextResponse.json(
                { error: error.message },
                { status: error.statusCode }
            );
        }

        console.error(error);
        return NextResponse.json(
            { error: 'Internal Server Error' },
            { status: 500 }
        );
    }
}
```

---

## Проверь себя

**1. Route Handlers в Next.js находятся в:**
- a) pages/api/
- b) app/api/
- c) src/routes/
- d) api/

**2. Для получения query параметров используется:**
- a) request.query
- b) request.params
- c) new URL(request.url).searchParams
- d) request.body

**3. Статус 201 возвращается при:**
- a) Ошибке
- b) Успешном создании
- c) Удалении
- d) Обновлении

**4. Zod используется для:**
- a) Стилей
- b) Валидации данных
- c) Роутинга
- d) Авторизации

<details>
<summary>Показать ответы</summary>

1. **b)** app/api/
2. **c)** new URL(request.url).searchParams
3. **b)** Успешном создании
4. **b)** Валидации данных

</details>

---

## Итоги

Ты узнал:
- [x] Как создавать Route Handlers
- [x] Как получать параметры (query, URL)
- [x] Полный CRUD пример
- [x] Валидация с Zod
- [x] Авторизация в API

---

## Следующий шаг

Теперь изучим лучшие практики проектирования API.

➡️ [Урок 4: Проектирование API](./04-api-design.md)
