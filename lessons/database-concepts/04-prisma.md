# Урок 4: Prisma ORM

> **Время:** 25 минут
> **Цель:** Понять как работает Prisma и зачем она нужна

---

## Что такое Prisma?

**Prisma** — ORM для работы с базами данных.

**ORM** (Object-Relational Mapping) — преобразует данные из базы в объекты JavaScript.

### Без ORM:

```javascript
// Пишем SQL вручную
const result = await sql`
    SELECT * FROM apartments
    WHERE district_id = ${districtId}
    ORDER BY price ASC
`;
```

### С Prisma:

```typescript
// Типизированный JavaScript
const apartments = await db.apartment.findMany({
    where: { districtId },
    orderBy: { price: 'asc' }
});
```

### Преимущества Prisma:

```
✓ Автодополнение в редакторе
✓ TypeScript типы автоматически
✓ Миграции базы данных
✓ Защита от SQL-инъекций
✓ Понятный API
```

---

## Структура Prisma

```
project/
├── prisma/
│   ├── schema.prisma    # Схема базы данных
│   └── migrations/      # История изменений
│
├── lib/
│   └── db.ts           # Клиент Prisma
│
└── .env                # DATABASE_URL
```

---

## schema.prisma

Описание всех таблиц и связей:

```prisma
// prisma/schema.prisma

// Настройки
generator client {
    provider = "prisma-client-js"
}

datasource db {
    provider = "postgresql"
    url      = env("DATABASE_URL")
}

// Модели (таблицы)
model District {
    id         String      @id @default(uuid())
    name       Json        // { ru: "Центр", en: "Center" }
    slug       String      @unique
    createdAt  DateTime    @default(now())

    apartments Apartment[]
}

model Apartment {
    id          String    @id @default(uuid())
    title       Json      // { ru: "...", en: "..." }
    description Json?
    price       Int
    rooms       Int
    available   Boolean   @default(true)
    createdAt   DateTime  @default(now())
    updatedAt   DateTime  @updatedAt

    district    District  @relation(fields: [districtId], references: [id])
    districtId  String

    photos      Photo[]
    amenities   ApartmentAmenity[]
    favorites   Favorite[]

    @@index([districtId])
    @@index([price])
}
```

---

## Типы полей

| Prisma | PostgreSQL | Описание |
|--------|------------|----------|
| `String` | VARCHAR | Строка |
| `Int` | INTEGER | Целое число |
| `Float` | DOUBLE | Дробное |
| `Boolean` | BOOLEAN | true/false |
| `DateTime` | TIMESTAMP | Дата и время |
| `Json` | JSONB | JSON объект |

### Модификаторы:

```prisma
model Example {
    id        String   @id @default(uuid())  // Primary Key
    email     String   @unique               // Уникальное
    name      String?                        // Может быть null
    createdAt DateTime @default(now())       // По умолчанию
    updatedAt DateTime @updatedAt            // Авто-обновление
}
```

---

## Prisma Client

### Инициализация:

```typescript
// lib/db.ts

import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as {
    prisma: PrismaClient | undefined;
};

export const db = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== 'production') {
    globalForPrisma.prisma = db;
}
```

### Использование:

```typescript
import { db } from '@/lib/db';

// Теперь можно
const apartments = await db.apartment.findMany();
```

---

## Миграции

**Миграция** — изменение структуры базы данных.

### Создать миграцию:

```bash
npx prisma migrate dev --name add_apartments
```

### Что происходит:

```
1. Prisma сравнивает schema.prisma с базой
2. Генерирует SQL для изменений
3. Сохраняет в prisma/migrations/
4. Применяет к базе данных
5. Обновляет Prisma Client
```

### Файл миграции:

```sql
-- prisma/migrations/20240115_add_apartments/migration.sql

CREATE TABLE "Apartment" (
    "id" TEXT NOT NULL,
    "title" JSONB NOT NULL,
    "price" INTEGER NOT NULL,
    "districtId" TEXT NOT NULL,
    CONSTRAINT "Apartment_pkey" PRIMARY KEY ("id")
);

CREATE INDEX "Apartment_districtId_idx" ON "Apartment"("districtId");
```

---

## Типичные операции

### Создать с вложенными данными:

```typescript
const apartment = await db.apartment.create({
    data: {
        title: { ru: 'Квартира', en: 'Apartment' },
        price: 450,
        district: {
            connect: { slug: 'center' }
        },
        photos: {
            create: [
                { url: '/photo1.jpg', order: 1 },
                { url: '/photo2.jpg', order: 2 }
            ]
        }
    },
    include: {
        district: true,
        photos: true
    }
});
```

### Получить со связями:

```typescript
const apartment = await db.apartment.findUnique({
    where: { id: 'apt-1' },
    include: {
        district: true,
        photos: {
            orderBy: { order: 'asc' }
        },
        amenities: {
            include: {
                amenity: true
            }
        },
        _count: {
            select: { favorites: true }
        }
    }
});
```

### Агрегация:

```typescript
// Средняя цена по районам
const stats = await db.apartment.groupBy({
    by: ['districtId'],
    _avg: { price: true },
    _count: true
});

// Общая статистика
const count = await db.apartment.count({
    where: { available: true }
});

const aggregate = await db.apartment.aggregate({
    _avg: { price: true },
    _min: { price: true },
    _max: { price: true }
});
```

---

## Prisma Studio

Визуальный редактор базы данных:

```bash
npx prisma studio
```

Открывается браузер с интерфейсом для просмотра и редактирования данных.

---

## Команды Prisma

| Команда | Что делает |
|---------|------------|
| `npx prisma generate` | Генерирует клиент |
| `npx prisma migrate dev` | Создаёт миграцию |
| `npx prisma migrate deploy` | Применяет миграции |
| `npx prisma db push` | Синхронизирует без миграции |
| `npx prisma db pull` | Импортирует схему из БД |
| `npx prisma studio` | Открывает редактор |
| `npx prisma db seed` | Запускает сидинг |

---

## Seed — начальные данные

```typescript
// prisma/seed.ts

import { db } from '../lib/db';

async function main() {
    // Создать районы
    await db.district.createMany({
        data: [
            { name: { ru: 'Центр', en: 'Center' }, slug: 'center' },
            { name: { ru: 'Европа', en: 'Europe' }, slug: 'europe' },
        ]
    });

    // Создать квартиры
    const center = await db.district.findUnique({
        where: { slug: 'center' }
    });

    await db.apartment.create({
        data: {
            title: { ru: 'Квартира в центре', en: 'Apartment in center' },
            price: 450,
            rooms: 2,
            districtId: center!.id
        }
    });
}

main()
    .catch(console.error)
    .finally(() => db.$disconnect());
```

---

## Проверь себя

**1. Prisma это:**
- a) База данных
- b) ORM для работы с БД
- c) Язык программирования
- d) Фреймворк

**2. schema.prisma описывает:**
- a) Стили
- b) Структуру базы данных
- c) API endpoints
- d) React компоненты

**3. Миграция это:**
- a) Перенос сервера
- b) Изменение структуры БД
- c) Бэкап данных
- d) Удаление таблиц

**4. `npx prisma studio` открывает:**
- a) Редактор кода
- b) Визуальный редактор БД
- c) Терминал
- d) Браузер

<details>
<summary>Показать ответы</summary>

1. **b)** ORM для работы с БД
2. **b)** Структуру базы данных
3. **b)** Изменение структуры БД
4. **b)** Визуальный редактор БД

</details>

---

## Итоги

Ты узнал:
- [x] Что такое Prisma и зачем нужна
- [x] Как описывать схему (schema.prisma)
- [x] Типы полей и модификаторы
- [x] Как работают миграции
- [x] Основные команды Prisma

---

## Следующий шаг

Теперь посмотрим практические паттерны работы с данными.

➡️ [Урок 5: Практические паттерны](./05-patterns.md)
