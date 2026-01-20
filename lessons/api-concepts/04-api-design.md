# Урок 4: Проектирование API

> **Время:** 20 минут
> **Цель:** Изучить лучшие практики проектирования API

---

## Принципы хорошего API

```
1. Понятные URL (ресурсы)
2. Правильные HTTP методы
3. Консистентные ответы
4. Понятные ошибки
5. Версионирование
```

---

## URL — ресурсы

### Хорошо:

```
GET  /api/apartments           ← Множественное число
GET  /api/apartments/123       ← ID ресурса
GET  /api/apartments/123/photos ← Вложенные ресурсы
POST /api/apartments           ← Создание
```

### Плохо:

```
GET  /api/getApartments        ← Глагол в URL
GET  /api/apartment/123        ← Единственное число
POST /api/createApartment      ← Глагол + единственное
GET  /api/apartments/delete/123 ← Действие в URL
```

---

## Формат ответов

### Успешный ответ:

```json
{
    "data": { ... },
    "meta": {
        "timestamp": "2024-01-15T10:30:00Z"
    }
}
```

### Список с пагинацией:

```json
{
    "data": [ ... ],
    "pagination": {
        "page": 1,
        "perPage": 10,
        "total": 100,
        "totalPages": 10
    }
}
```

### Ошибка:

```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Неправильные данные",
        "details": [
            {
                "field": "price",
                "message": "Должно быть положительным числом"
            }
        ]
    }
}
```

---

## Фильтрация, сортировка, пагинация

### Фильтрация:

```
GET /api/apartments?district=center&priceMin=400&priceMax=600
GET /api/apartments?rooms=2&available=true
```

### Сортировка:

```
GET /api/apartments?sort=price&order=asc
GET /api/apartments?sort=-createdAt  ← Минус = desc
```

### Пагинация:

```
GET /api/apartments?page=2&limit=10
GET /api/apartments?offset=20&limit=10
```

### Поиск:

```
GET /api/apartments?search=центр
GET /api/apartments?q=море
```

---

## Правила именования

### URL:

```
✓ /api/apartments          ← kebab-case, множественное
✓ /api/user-profiles       ← kebab-case
✗ /api/userProfiles        ← camelCase
✗ /api/Apartments          ← PascalCase
```

### JSON поля:

```json
// camelCase
{
    "firstName": "Миша",
    "lastName": "Петров",
    "createdAt": "2024-01-15",
    "districtId": "d-1"
}

// Не snake_case (хотя тоже допустимо)
{
    "first_name": "Миша",
    "last_name": "Петров"
}
```

---

## Версионирование

### В URL:

```
/api/v1/apartments
/api/v2/apartments
```

### В заголовке:

```
Accept: application/vnd.api+json; version=2
```

### Когда новая версия:

```
✓ Удаление полей
✓ Изменение типов
✓ Изменение структуры

✗ Добавление полей (обратно совместимо)
✗ Добавление endpoints
```

---

## Безопасность

### Rate Limiting:

```typescript
// Ограничение запросов
// 100 запросов в минуту

const rateLimit = new Map();

export async function middleware(request) {
    const ip = request.ip;
    const count = rateLimit.get(ip) || 0;

    if (count > 100) {
        return new Response('Too Many Requests', { status: 429 });
    }

    rateLimit.set(ip, count + 1);
}
```

### Валидация:

```typescript
// Всегда валидируй входные данные!
const result = schema.safeParse(body);
if (!result.success) {
    return NextResponse.json({ error: 'Invalid' }, { status: 422 });
}
```

### Санитизация:

```typescript
// Не доверяй пользовательским данным
const title = sanitize(body.title);  // Очистка от XSS
```

---

## Документация API

### OpenAPI / Swagger:

```yaml
# openapi.yaml
paths:
  /api/apartments:
    get:
      summary: Список квартир
      parameters:
        - name: district
          in: query
          type: string
        - name: limit
          in: query
          type: integer
      responses:
        200:
          description: Список квартир
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Apartment'
```

### Markdown документация:

```markdown
## GET /api/apartments

Получить список квартир.

### Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| district | string | Фильтр по району |
| limit | number | Лимит (default: 10) |

### Ответ

\`\`\`json
{
    "data": [...],
    "pagination": {...}
}
\`\`\`
```

---

## Чеклист хорошего API

```
□ URL описывают ресурсы (существительные)
□ Правильные HTTP методы
□ Консистентный формат ответов
□ Понятные коды ошибок
□ Пагинация для списков
□ Валидация входных данных
□ Документация
□ Версионирование (если нужно)
□ Rate limiting
□ Авторизация защищённых endpoints
```

---

## Итоги курса API Concepts

Ты изучил:
- [x] Что такое REST API
- [x] Структуру запросов и ответов
- [x] Создание API в Next.js
- [x] Лучшие практики проектирования

---

## Следующий курс

Теперь изучим основы дизайна.

➡️ [Design Basics](../design-basics/README.md)
