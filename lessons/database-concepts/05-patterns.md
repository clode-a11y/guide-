# Урок 5: Практические паттерны

> **Время:** 20 минут
> **Цель:** Изучить типичные паттерны работы с данными

---

## Паттерн 1: Мультиязычность

Хранение текста на нескольких языках в JSON:

```prisma
model Apartment {
    id    String @id @default(uuid())
    title Json   // { ru: "Квартира", en: "Apartment" }
}
```

### Хелпер для получения:

```typescript
// lib/i18n.ts

type LocalizedString = {
    ru: string;
    en: string;
};

export function getLocalized(
    data: LocalizedString,
    locale: 'ru' | 'en' = 'ru'
): string {
    return data[locale] || data.ru;
}

// Использование
const title = getLocalized(apartment.title, 'en');
```

---

## Паттерн 2: Soft Delete

Не удалять записи, а помечать как удалённые:

```prisma
model Apartment {
    id        String    @id @default(uuid())
    title     String
    deletedAt DateTime? // null = не удалено
}
```

### Операции:

```typescript
// "Удалить"
await db.apartment.update({
    where: { id },
    data: { deletedAt: new Date() }
});

// Получить активные
const apartments = await db.apartment.findMany({
    where: { deletedAt: null }
});

// Восстановить
await db.apartment.update({
    where: { id },
    data: { deletedAt: null }
});
```

---

## Паттерн 3: Пагинация

### Offset-based (простая):

```typescript
async function getApartments(page: number, perPage: number = 10) {
    const [data, total] = await Promise.all([
        db.apartment.findMany({
            skip: (page - 1) * perPage,
            take: perPage,
            orderBy: { createdAt: 'desc' }
        }),
        db.apartment.count()
    ]);

    return {
        data,
        pagination: {
            page,
            perPage,
            total,
            totalPages: Math.ceil(total / perPage)
        }
    };
}
```

### Cursor-based (для бесконечного скролла):

```typescript
async function getApartments(cursor?: string, limit: number = 10) {
    const data = await db.apartment.findMany({
        take: limit + 1,  // +1 чтобы узнать есть ли ещё
        cursor: cursor ? { id: cursor } : undefined,
        orderBy: { createdAt: 'desc' }
    });

    const hasMore = data.length > limit;
    if (hasMore) data.pop();  // Убираем лишний

    return {
        data,
        nextCursor: hasMore ? data[data.length - 1].id : null
    };
}
```

---

## Паттерн 4: Фильтры

```typescript
interface ApartmentFilters {
    districtId?: string;
    priceMin?: number;
    priceMax?: number;
    rooms?: number;
    amenities?: string[];
}

async function getApartments(filters: ApartmentFilters) {
    return db.apartment.findMany({
        where: {
            // Базовые фильтры
            districtId: filters.districtId,
            rooms: filters.rooms,

            // Диапазон цены
            price: {
                gte: filters.priceMin,
                lte: filters.priceMax
            },

            // Фильтр по удобствам (все указанные)
            ...(filters.amenities?.length && {
                amenities: {
                    some: {
                        amenityId: { in: filters.amenities }
                    }
                }
            }),

            // Только доступные
            available: true,
            deletedAt: null
        },
        include: {
            district: true,
            photos: { take: 1 }
        },
        orderBy: { createdAt: 'desc' }
    });
}
```

---

## Паттерн 5: Избранное

```prisma
model Favorite {
    id          String    @id @default(uuid())
    userId      String
    apartmentId String
    createdAt   DateTime  @default(now())

    user        User      @relation(fields: [userId], references: [id])
    apartment   Apartment @relation(fields: [apartmentId], references: [id])

    @@unique([userId, apartmentId])
}
```

### Операции:

```typescript
// Добавить в избранное
async function addFavorite(userId: string, apartmentId: string) {
    return db.favorite.upsert({
        where: {
            userId_apartmentId: { userId, apartmentId }
        },
        create: { userId, apartmentId },
        update: {}  // Ничего не менять если уже есть
    });
}

// Удалить из избранного
async function removeFavorite(userId: string, apartmentId: string) {
    return db.favorite.delete({
        where: {
            userId_apartmentId: { userId, apartmentId }
        }
    });
}

// Получить избранное пользователя
async function getUserFavorites(userId: string) {
    return db.favorite.findMany({
        where: { userId },
        include: {
            apartment: {
                include: {
                    district: true,
                    photos: { take: 1 }
                }
            }
        },
        orderBy: { createdAt: 'desc' }
    });
}

// Проверить в избранном ли
async function isFavorite(userId: string, apartmentId: string) {
    const favorite = await db.favorite.findUnique({
        where: {
            userId_apartmentId: { userId, apartmentId }
        }
    });
    return !!favorite;
}
```

---

## Паттерн 6: Счётчики

### Виртуальные (вычисляемые):

```typescript
const apartment = await db.apartment.findUnique({
    where: { id },
    include: {
        _count: {
            select: {
                favorites: true,
                photos: true
            }
        }
    }
});

// apartment._count.favorites = 15
// apartment._count.photos = 8
```

### Материализованные (хранятся):

```prisma
model Apartment {
    id             String @id @default(uuid())
    favoritesCount Int    @default(0)
}
```

```typescript
// Обновлять при изменении
await db.$transaction([
    db.favorite.create({
        data: { userId, apartmentId }
    }),
    db.apartment.update({
        where: { id: apartmentId },
        data: { favoritesCount: { increment: 1 } }
    })
]);
```

---

## Паттерн 7: Полнотекстовый поиск

### Простой (LIKE):

```typescript
const apartments = await db.apartment.findMany({
    where: {
        OR: [
            { title: { contains: query, mode: 'insensitive' } },
            { description: { contains: query, mode: 'insensitive' } }
        ]
    }
});
```

### PostgreSQL Full Text Search:

```typescript
const apartments = await db.$queryRaw`
    SELECT * FROM "Apartment"
    WHERE to_tsvector('russian', title->>'ru' || ' ' || description->>'ru')
    @@ plainto_tsquery('russian', ${query})
`;
```

---

## Паттерн 8: Оптимистичные обновления

На фронтенде показываем результат сразу, не дожидаясь сервера:

```typescript
// React компонент
const [isFavorite, setIsFavorite] = useState(false);

const toggleFavorite = async () => {
    // 1. Сразу обновляем UI
    setIsFavorite(!isFavorite);

    try {
        // 2. Отправляем на сервер
        await fetch('/api/favorites', {
            method: isFavorite ? 'DELETE' : 'POST',
            body: JSON.stringify({ apartmentId })
        });
    } catch {
        // 3. Откатываем если ошибка
        setIsFavorite(isFavorite);
    }
};
```

---

## Итоги курса Database Concepts

Ты изучил:
- [x] Что такое база данных
- [x] Типы связей между таблицами
- [x] CRUD операции
- [x] Prisma ORM
- [x] Практические паттерны

---

## Следующий курс

Теперь изучим как работают API.

➡️ [API Concepts](../api-concepts/README.md)
