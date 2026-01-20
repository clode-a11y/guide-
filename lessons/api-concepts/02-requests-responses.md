# Урок 2: Запросы и ответы

> **Время:** 25 минут
> **Цель:** Понять структуру HTTP запросов и ответов

---

## Анатомия HTTP запроса

```
┌─────────────────────────────────────────────────────────────┐
│                     HTTP REQUEST                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   POST /api/apartments HTTP/1.1        ← Строка запроса     │
│                                                              │
│   Host: nhatrang.com                   ← Заголовки          │
│   Content-Type: application/json       │                    │
│   Authorization: Bearer token123       │                    │
│   Accept: application/json             ↓                    │
│                                                              │
│   {                                    ← Тело (body)        │
│       "title": "Квартира",                                  │
│       "price": 450                                          │
│   }                                                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Анатомия HTTP ответа

```
┌─────────────────────────────────────────────────────────────┐
│                     HTTP RESPONSE                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   HTTP/1.1 201 Created                 ← Статус             │
│                                                              │
│   Content-Type: application/json       ← Заголовки          │
│   Cache-Control: no-cache              │                    │
│   X-Request-Id: abc123                 ↓                    │
│                                                              │
│   {                                    ← Тело (body)        │
│       "id": "apt-1",                                        │
│       "title": "Квартира",                                  │
│       "price": 450                                          │
│   }                                                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Headers — заголовки

### Заголовки запроса:

| Header | Описание | Пример |
|--------|----------|--------|
| `Content-Type` | Формат тела | `application/json` |
| `Accept` | Какой формат хочу | `application/json` |
| `Authorization` | Авторизация | `Bearer token123` |
| `Cookie` | Куки | `session=abc` |
| `User-Agent` | Информация о клиенте | `Mozilla/5.0...` |

### Заголовки ответа:

| Header | Описание | Пример |
|--------|----------|--------|
| `Content-Type` | Формат тела | `application/json` |
| `Cache-Control` | Кэширование | `max-age=3600` |
| `Set-Cookie` | Установить куку | `session=xyz` |
| `Location` | Редирект | `/apartments/123` |

---

## Статус-коды

### 2xx — Успех

| Код | Название | Когда |
|-----|----------|-------|
| **200** | OK | Успешный GET, PUT |
| **201** | Created | Успешный POST |
| **204** | No Content | Успешный DELETE |

### 4xx — Ошибка клиента

| Код | Название | Когда |
|-----|----------|-------|
| **400** | Bad Request | Неправильные данные |
| **401** | Unauthorized | Не авторизован |
| **403** | Forbidden | Нет прав |
| **404** | Not Found | Не найдено |
| **409** | Conflict | Конфликт (уже существует) |
| **422** | Unprocessable Entity | Ошибка валидации |

### 5xx — Ошибка сервера

| Код | Название | Когда |
|-----|----------|-------|
| **500** | Internal Server Error | Ошибка на сервере |
| **502** | Bad Gateway | Проблема с прокси |
| **503** | Service Unavailable | Сервис недоступен |

---

## Body — тело запроса/ответа

### Отправка данных (POST, PUT):

```javascript
fetch('/api/apartments', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        title: 'Квартира',
        price: 450
    })
});
```

### Получение данных:

```javascript
const response = await fetch('/api/apartments');
const data = await response.json();

// data = [{ id: "1", title: "Квартира", ... }, ...]
```

---

## Формат ответа API

### Успешный ответ (один объект):

```json
{
    "data": {
        "id": "apt-1",
        "title": "Квартира",
        "price": 450
    }
}
```

### Успешный ответ (список):

```json
{
    "data": [
        { "id": "apt-1", "title": "Квартира 1" },
        { "id": "apt-2", "title": "Квартира 2" }
    ],
    "pagination": {
        "page": 1,
        "perPage": 10,
        "total": 100,
        "totalPages": 10
    }
}
```

### Ответ с ошибкой:

```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Неправильные данные",
        "details": [
            { "field": "price", "message": "Должно быть числом" }
        ]
    }
}
```

---

## Fetch API

### GET запрос:

```javascript
// Простой
const response = await fetch('/api/apartments');
const data = await response.json();

// С параметрами
const params = new URLSearchParams({
    district: 'center',
    limit: '10'
});
const response = await fetch(`/api/apartments?${params}`);
```

### POST запрос:

```javascript
const response = await fetch('/api/apartments', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        title: 'Новая квартира',
        price: 450
    })
});

if (response.ok) {
    const data = await response.json();
    console.log('Создано:', data);
} else {
    const error = await response.json();
    console.error('Ошибка:', error);
}
```

### С обработкой ошибок:

```javascript
async function createApartment(data) {
    try {
        const response = await fetch('/api/apartments', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        });

        if (!response.ok) {
            const error = await response.json();
            throw new Error(error.message);
        }

        return await response.json();
    } catch (error) {
        console.error('Ошибка:', error);
        throw error;
    }
}
```

---

## CORS

**CORS** (Cross-Origin Resource Sharing) — безопасность при запросах между разными доменами.

```
frontend.com  →  api.backend.com
    ↑                   │
    └───── CORS ────────┘
```

### Ошибка CORS:

```
Access to fetch at 'https://api.backend.com'
from origin 'https://frontend.com'
has been blocked by CORS policy
```

### Решение (на сервере):

```javascript
// Next.js API Route
export async function GET() {
    return new Response(JSON.stringify(data), {
        headers: {
            'Access-Control-Allow-Origin': '*',
            'Content-Type': 'application/json'
        }
    });
}
```

---

## Проверь себя

**1. Content-Type: application/json означает:**
- a) Картинка
- b) Данные в формате JSON
- c) HTML
- d) Текст

**2. Код 201 означает:**
- a) Ошибка
- b) Ресурс создан
- c) Не найдено
- d) Редирект

**3. Код 401 означает:**
- a) Успех
- b) Не авторизован
- c) Не найдено
- d) Ошибка сервера

**4. CORS это:**
- a) Формат данных
- b) Защита при запросах между доменами
- c) HTTP метод
- d) База данных

<details>
<summary>Показать ответы</summary>

1. **b)** Данные в формате JSON
2. **b)** Ресурс создан
3. **b)** Не авторизован
4. **b)** Защита при запросах между доменами

</details>

---

## Итоги

Ты узнал:
- [x] Структуру HTTP запроса и ответа
- [x] Заголовки (headers)
- [x] Статус-коды
- [x] Формат тела запроса/ответа
- [x] Fetch API
- [x] Что такое CORS

---

## Следующий шаг

Теперь создадим API в Next.js.

➡️ [Урок 3: API в Next.js](./03-nextjs-api.md)
