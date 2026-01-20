# API Endpoints — Аренда жилья

> **Задание:** Заполни все секции по примеру. Примеры уже сделаны — их НЕ нужно удалять.

---

## Оглавление

1. [Квартиры (Apartments)](#1-квартиры-apartments)
2. [Районы (Districts)](#2-районы-districts)
3. [ЖК (Buildings)](#3-жк-buildings)
4. [Удобства (Amenities)](#4-удобства-amenities)
5. [Избранное (Favorites)](#5-избранное-favorites)
6. [Заявки (Requests)](#6-заявки-requests)
7. [Импорт из Telegram](#7-импорт-из-telegram)
8. [Пользователи (Users)](#8-пользователи-users)

---

## 1. Квартиры (Apartments)

### GET /api/apartments

**Описание:** Получить список квартир с фильтрацией и пагинацией

**Query параметры:**

| Параметр | Тип | Обязательный | Описание | Пример |
|----------|-----|--------------|----------|--------|
| page | number | нет | Номер страницы | 1 |
| limit | number | нет | Кол-во на странице (default: 20) | 20 |
| district_id | string | нет | ID района | "uuid-123" |
| building_id | string | нет | ID ЖК | "uuid-456" |
| price_min | number | нет | Мин. цена USD | 300 |
| price_max | number | нет | Макс. цена USD | 800 |
| rooms | string | нет | Кол-во комнат (comma-separated) | "0,1,2" |
| status | string | нет | Статус | "available" |
| amenities | string | нет | ID удобств (comma-separated) | "uuid-1,uuid-2" |
| sort | string | нет | Сортировка | "price_asc" |

**Варианты сортировки (sort):**
- `recommended` (default)
- `price_asc`
- `price_desc`
- `newest`

**Ответ: 200 OK**

```json
{
  "data": [
    {
      "id": "uuid-123",
      "title": {
        "ru": "Студия с видом на море",
        "en": "Studio with sea view"
      },
      "slug": "studio-gold-coast-15",
      "property_type": "studio",
      "price_usd": 450,
      "price_vnd": 11250000,
      "price_rub": 45000,
      "rooms": 0,
      "area_sqm": 35,
      "floor": 15,
      "status": "available",
      "available_from": null,
      "video_call_available": true,
      "photos_updated_at": "2025-01-15T10:00:00Z",
      "district": {
        "id": "uuid-district",
        "name": { "ru": "Европа", "en": "Europa" },
        "slug": "europa"
      },
      "building": {
        "id": "uuid-building",
        "name": "Gold Coast",
        "slug": "gold-coast"
      },
      "cover_image": "https://cdn.example.com/photo1.jpg",
      "images_count": 15
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 47,
    "total_pages": 3
  }
}
```

---

### GET /api/apartments/:id

**Описание:** Получить полную информацию о квартире

**Параметры пути:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| id | string | ID или slug квартиры |

**Ответ: 200 OK**

```json
{
  "id": "uuid-123",
  "title": {
    "ru": "Студия с видом на море в Gold Coast",
    "en": "Studio with sea view in Gold Coast"
  },
  "slug": "studio-gold-coast-15",
  "description": {
    "ru": "Уютная студия с панорамным видом...",
    "en": "Cozy studio with panoramic view..."
  },
  "property_type": "studio",
  "price_usd": 450,
  "price_vnd": 11250000,
  "price_rub": 45000,
  "rooms": 0,
  "area_sqm": 35,
  "floor": 15,
  "total_floors": 25,
  "status": "available",
  "available_from": null,
  "min_rental_days": 30,
  "deposit_type": "month_1",
  "deposit_amount": null,
  "video_call_available": true,
  "video_url": "https://youtube.com/watch?v=xxx",
  "tour_3d_url": "https://my.matterport.com/xxx",
  "photos_updated_at": "2025-01-15T10:00:00Z",
  "views_count": 234,
  "location": {
    "address": "Tran Phu 25, Nha Trang",
    "lat": 12.2451,
    "lng": 109.1943
  },
  "district": {
    "id": "uuid-district",
    "name": { "ru": "Европа", "en": "Europa" },
    "slug": "europa"
  },
  "building": {
    "id": "uuid-building",
    "name": "Gold Coast",
    "slug": "gold-coast",
    "year_built": 2019,
    "floors": 25,
    "amenities": ["pool", "gym", "security", "parking"],
    "image": "https://cdn.example.com/building.jpg"
  },
  "images": [
    {
      "id": "img-1",
      "url": "https://cdn.example.com/photo1.jpg",
      "is_cover": true
    },
    {
      "id": "img-2",
      "url": "https://cdn.example.com/photo2.jpg",
      "is_cover": false
    }
  ],
  "amenities": [
    { "id": "am-1", "name": { "ru": "Wi-Fi", "en": "Wi-Fi" }, "icon": "wifi" },
    { "id": "am-2", "name": { "ru": "Кондиционер", "en": "AC" }, "icon": "ac" }
  ],
  "similar_apartments": [
    { "id": "uuid-456", "title": "...", "price_usd": 480, "cover_image": "..." }
  ],
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-15T10:00:00Z"
}
```

**Ответ: 404 Not Found**

```json
{
  "error": "Apartment not found"
}
```

---

### POST /api/apartments (Admin)

**Описание:** Создать новую квартиру

**Заголовки:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Тело запроса:**

```json
{
  "title": {
    "ru": "Студия с видом на море",
    "en": "Studio with sea view"
  },
  "description": {
    "ru": "Описание...",
    "en": "Description..."
  },
  "property_type": "studio",
  "price_usd": 450,
  "rooms": 0,
  "area_sqm": 35,
  "floor": 15,
  "district_id": "uuid-district",
  "building_id": "uuid-building",
  "status": "available",
  "min_rental_days": 30,
  "deposit_type": "month_1",
  "video_call_available": true,
  "location": {
    "address": "Tran Phu 25",
    "lat": 12.2451,
    "lng": 109.1943
  },
  "amenity_ids": ["am-1", "am-2", "am-3"]
}
```

**Ответ: 201 Created**

```json
{
  "id": "uuid-new",
  "slug": "studio-gold-coast-15",
  "message": "Apartment created successfully"
}
```

---

### PUT /api/apartments/:id (Admin)

**Описание:** Обновить квартиру

<!--
ЗАДАНИЕ: Опиши этот эндпоинт по аналогии с POST
- Какие поля можно обновлять?
- Как обновляется photos_updated_at?
-->

---

### DELETE /api/apartments/:id (Admin)

**Описание:** Удалить квартиру

<!--
ЗАДАНИЕ: Опиши этот эндпоинт
- Что происходит с фото при удалении?
- Soft delete или hard delete?
-->

---

### POST /api/apartments/:id/images (Admin)

**Описание:** Загрузить фото для квартиры

<!--
ЗАДАНИЕ: Опиши этот эндпоинт
- Формат: multipart/form-data
- Какие поля?
- Как отметить главное фото?
-->

---

### POST /api/apartments/:id/request-update

**Описание:** Запросить обновление информации о квартире

**Тело запроса:** пустое или опционально:

```json
{
  "comment": "Хочу увидеть актуальные фото"
}
```

**Ответ: 200 OK**

```json
{
  "message": "Update request sent"
}
```

**Ответ: 429 Too Many Requests** (если уже запрашивал сегодня)

```json
{
  "error": "You can only request update once per day"
}
```

---

## 2. Районы (Districts)

### GET /api/districts

**Описание:** Получить список всех районов

<!--
ЗАДАНИЕ: Опиши этот эндпоинт по примеру выше
- Какие поля возвращаются?
- Есть ли пагинация?
- Есть ли сортировка?
-->

---

### GET /api/districts/:id

**Описание:** Получить информацию о районе

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/districts (Admin)

**Описание:** Создать район

<!-- ЗАДАНИЕ: Опиши -->

---

### PUT /api/districts/:id (Admin)

**Описание:** Обновить район

<!-- ЗАДАНИЕ: Опиши -->

---

### DELETE /api/districts/:id (Admin)

**Описание:** Удалить район

<!-- ЗАДАНИЕ: Опиши -->

---

## 3. ЖК (Buildings)

### GET /api/buildings

**Описание:** Получить список ЖК

**Query параметры:**

| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| district_id | string | нет | Фильтр по району |

<!-- ЗАДАНИЕ: Допиши ответ -->

---

### GET /api/buildings/:id

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/buildings (Admin)

<!-- ЗАДАНИЕ: Опиши -->

---

### PUT /api/buildings/:id (Admin)

<!-- ЗАДАНИЕ: Опиши -->

---

### DELETE /api/buildings/:id (Admin)

<!-- ЗАДАНИЕ: Опиши -->

---

## 4. Удобства (Amenities)

### GET /api/amenities

**Описание:** Получить список всех удобств

<!-- ЗАДАНИЕ: Опиши. Подсказка: удобства группируются по категориям -->

---

### POST /api/amenities (Admin)

<!-- ЗАДАНИЕ: Опиши -->

---

### PUT /api/amenities/:id (Admin)

<!-- ЗАДАНИЕ: Опиши -->

---

### DELETE /api/amenities/:id (Admin)

<!-- ЗАДАНИЕ: Опиши -->

---

## 5. Избранное (Favorites)

### GET /api/favorites

**Описание:** Получить избранные квартиры пользователя

**Заголовки:**
```
Authorization: Bearer <token>  (опционально)
```

**Query параметры:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| ids | string | Список ID через запятую (для неавторизованных) |

<!--
ЗАДАНИЕ: Опиши ответ
Подсказка:
- Если есть токен — берём из БД
- Если нет токена — используем ids из query (localStorage на фронте)
-->

---

### POST /api/favorites/:apartment_id

**Описание:** Добавить в избранное

<!-- ЗАДАНИЕ: Опиши -->

---

### DELETE /api/favorites/:apartment_id

**Описание:** Удалить из избранного

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/favorites/sync

**Описание:** Синхронизировать localStorage с БД при регистрации

<!--
ЗАДАНИЕ: Опиши
Подсказка: Принимает массив apartment_ids из localStorage
-->

---

## 6. Заявки (Requests)

### POST /api/viewing-requests

**Описание:** Создать заявку на осмотр квартиры

**Тело запроса:**

```json
{
  "apartment_id": "uuid-123",
  "name": "Иван Петров",
  "phone": "+7 999 123 45 67",
  "messenger": "telegram",
  "preferred_date": "2025-02-15",
  "comment": "Хочу посмотреть вечером",
  "is_video_call": false
}
```

<!-- ЗАДАНИЕ: Опиши ответ -->

---

### GET /api/viewing-requests (Admin)

**Описание:** Получить список заявок

<!--
ЗАДАНИЕ: Опиши
Подсказка: фильтрация по статусу, пагинация
-->

---

### PUT /api/viewing-requests/:id (Admin)

**Описание:** Обновить статус заявки

<!-- ЗАДАНИЕ: Опиши -->

---

### GET /api/update-requests (Admin)

**Описание:** Получить запросы на обновление квартир

<!-- ЗАДАНИЕ: Опиши -->

---

## 7. Импорт из Telegram

### GET /api/parsing-sources (Admin)

**Описание:** Получить список источников парсинга (TG каналы, Zalo)

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/parsing-sources (Admin)

**Описание:** Добавить источник парсинга

<!-- ЗАДАНИЕ: Опиши -->

---

### GET /api/imported-posts (Admin)

**Описание:** Получить импортированные посты для модерации

<!--
ЗАДАНИЕ: Опиши
Подсказка:
- Фильтр по confidence (low/medium/high)
- Фильтр по статусу (pending/approved/rejected)
-->

---

### PUT /api/imported-posts/:id (Admin)

**Описание:** Обновить импортированный пост (одобрить/отклонить)

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/imported-posts/:id/publish (Admin)

**Описание:** Опубликовать пост как квартиру

<!-- ЗАДАНИЕ: Опиши -->

---

## 8. Пользователи (Users)

### POST /api/auth/register

**Описание:** Регистрация пользователя

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/auth/login

**Описание:** Вход по email/паролю

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/auth/google

**Описание:** Вход через Google OAuth

<!-- ЗАДАНИЕ: Опиши -->

---

### POST /api/auth/apple

**Описание:** Вход через Apple OAuth

<!-- ЗАДАНИЕ: Опиши -->

---

### GET /api/auth/me

**Описание:** Получить текущего пользователя

<!-- ЗАДАНИЕ: Опиши -->

---

### PUT /api/auth/me

**Описание:** Обновить профиль

<!-- ЗАДАНИЕ: Опиши -->

---

## Общие правила

### Коды ответов

| Код | Описание |
|-----|----------|
| 200 | OK — успешный GET, PUT |
| 201 | Created — успешный POST |
| 204 | No Content — успешный DELETE |
| 400 | Bad Request — ошибка валидации |
| 401 | Unauthorized — нет токена |
| 403 | Forbidden — нет прав |
| 404 | Not Found — не найдено |
| 429 | Too Many Requests — rate limit |
| 500 | Server Error — ошибка сервера |

### Формат ошибок

```json
{
  "error": "Описание ошибки",
  "details": {
    "field": "Ошибка конкретного поля"
  }
}
```

### Авторизация

Для защищённых эндпоинтов (Admin):
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

---

## Чеклист

Когда закончишь, проверь:

- [ ] Все эндпоинты имеют описание
- [ ] Все параметры документированы
- [ ] Есть примеры запросов
- [ ] Есть примеры ответов (успех и ошибки)
- [ ] Указаны коды ответов
