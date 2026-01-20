# Урок 3: CRUD операции

> **Время:** 20 минут
> **Цель:** Понять основные операции с данными

---

## Что такое CRUD?

**CRUD** — четыре базовые операции с данными:

| Буква | Операция | SQL | Prisma |
|-------|----------|-----|--------|
| **C** | Create (создать) | INSERT | create |
| **R** | Read (читать) | SELECT | findMany, findUnique |
| **U** | Update (обновить) | UPDATE | update |
| **D** | Delete (удалить) | DELETE | delete |

---

## Create — создание

### SQL:

```sql
INSERT INTO apartments (title, price, district_id)
VALUES ('Квартира в центре', 450, 'district-1');
```

### Prisma:

```typescript
const apartment = await db.apartment.create({
    data: {
        title: 'Квартира в центре',
        price: 450,
        districtId: 'district-1'
    }
});
```

### Создание со связями:

```typescript
const apartment = await db.apartment.create({
    data: {
        title: 'Квартира в центре',
        price: 450,
        district: {
            connect: { id: 'district-1' }  // Связать с существующим
        },
        photos: {
            create: [                       // Создать новые
                { url: '/photo1.jpg' },
                { url: '/photo2.jpg' }
            ]
        }
    }
});
```

---

## Read — чтение

### SQL:

```sql
-- Все записи
SELECT * FROM apartments;

-- С условием
SELECT * FROM apartments WHERE price < 500;

-- Одна запись
SELECT * FROM apartments WHERE id = 'apt-1';
```

### Prisma — все записи:

```typescript
const apartments = await db.apartment.findMany();
```

### Prisma — с фильтрами:

```typescript
const apartments = await db.apartment.findMany({
    where: {
        price: { lte: 500 },      // price <= 500
        districtId: 'district-1'
    },
    orderBy: {
        price: 'asc'              // Сортировка
    },
    take: 10,                     // Лимит
    skip: 0                       // Смещение (пагинация)
});
```

### Prisma — одна запись:

```typescript
const apartment = await db.apartment.findUnique({
    where: { id: 'apt-1' }
});

// Или первая подходящая
const apartment = await db.apartment.findFirst({
    where: { price: { lte: 400 } }
});
```

### Prisma — со связями:

```typescript
const apartment = await db.apartment.findUnique({
    where: { id: 'apt-1' },
    include: {
        district: true,           // Включить район
        photos: true,             // Включить фото
        _count: {
            select: { favorites: true }  // Посчитать избранные
        }
    }
});
```

---

## Update — обновление

### SQL:

```sql
UPDATE apartments
SET price = 500, title = 'Новое название'
WHERE id = 'apt-1';
```

### Prisma:

```typescript
const updated = await db.apartment.update({
    where: { id: 'apt-1' },
    data: {
        price: 500,
        title: 'Новое название'
    }
});
```

### Обновление нескольких:

```typescript
const updated = await db.apartment.updateMany({
    where: {
        districtId: 'district-1'
    },
    data: {
        available: true
    }
});
// Вернёт { count: 15 } — количество обновлённых
```

---

## Delete — удаление

### SQL:

```sql
DELETE FROM apartments WHERE id = 'apt-1';
```

### Prisma:

```typescript
const deleted = await db.apartment.delete({
    where: { id: 'apt-1' }
});
```

### Удаление нескольких:

```typescript
const deleted = await db.apartment.deleteMany({
    where: {
        available: false
    }
});
// Вернёт { count: 5 }
```

---

## Фильтры в Prisma

### Сравнение:

```typescript
where: {
    price: { equals: 450 },     // = 450
    price: { gt: 400 },         // > 400
    price: { gte: 400 },        // >= 400
    price: { lt: 500 },         // < 500
    price: { lte: 500 },        // <= 500
    price: { not: 450 },        // != 450
}
```

### Диапазон:

```typescript
where: {
    price: {
        gte: 400,
        lte: 600
    }
}
// 400 <= price <= 600
```

### Строки:

```typescript
where: {
    title: { contains: 'центр' },     // Содержит
    title: { startsWith: 'Квар' },    // Начинается с
    title: { endsWith: 'нге' },       // Заканчивается на
    email: { mode: 'insensitive' }    // Без учёта регистра
}
```

### Логические операторы:

```typescript
where: {
    AND: [
        { price: { gte: 400 } },
        { price: { lte: 600 } }
    ]
}

where: {
    OR: [
        { districtId: 'district-1' },
        { districtId: 'district-2' }
    ]
}

where: {
    NOT: {
        available: false
    }
}
```

### Проверка связей:

```typescript
where: {
    district: {
        slug: 'center'           // Фильтр по связанной таблице
    },
    photos: {
        some: {}                 // Есть хотя бы одно фото
    }
}
```

---

## Пагинация

```typescript
const page = 2;
const perPage = 10;

const apartments = await db.apartment.findMany({
    skip: (page - 1) * perPage,  // Пропустить (2-1)*10 = 10
    take: perPage,                // Взять 10

    orderBy: { createdAt: 'desc' }
});

// Общее количество для пагинации
const total = await db.apartment.count();
```

---

## Транзакции

**Транзакция** — группа операций, которые выполняются вместе.

```typescript
// Если одна операция упадёт — отменятся все
const result = await db.$transaction([
    db.apartment.update({
        where: { id: 'apt-1' },
        data: { available: false }
    }),
    db.booking.create({
        data: {
            apartmentId: 'apt-1',
            userId: 'user-1',
            startDate: new Date()
        }
    })
]);
```

---

## Проверь себя

**1. CRUD расшифровывается как:**
- a) Copy, Run, Update, Delete
- b) Create, Read, Update, Delete
- c) Check, Remove, Update, Debug
- d) Create, Remove, Use, Delete

**2. `findMany` в Prisma это:**
- a) Create
- b) Read
- c) Update
- d) Delete

**3. `{ price: { gte: 400 } }` означает:**
- a) price = 400
- b) price > 400
- c) price >= 400
- d) price < 400

**4. Транзакция нужна чтобы:**
- a) Ускорить запросы
- b) Выполнить несколько операций атомарно
- c) Создать индекс
- d) Удалить таблицу

<details>
<summary>Показать ответы</summary>

1. **b)** Create, Read, Update, Delete
2. **b)** Read
3. **c)** price >= 400
4. **b)** Выполнить несколько операций атомарно

</details>

---

## Итоги

Ты узнал:
- [x] Что такое CRUD
- [x] Как создавать записи (create)
- [x] Как читать данные (findMany, findUnique)
- [x] Как обновлять (update, updateMany)
- [x] Как удалять (delete, deleteMany)
- [x] Фильтры и пагинация

---

## Следующий шаг

Теперь подробнее изучим Prisma ORM.

➡️ [Урок 4: Prisma ORM](./04-prisma.md)
