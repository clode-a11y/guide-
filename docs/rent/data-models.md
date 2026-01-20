# Data Models

## Entities

### District

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| name_ru | string | Name in Russian |
| name_en | string | Name in English |
| name_vn | string | Name in Vietnamese |
| description_ru | string? | Optional description RU |
| description_en | string? | Optional description EN |
| description_vn | string? | Optional description VN |
| cover_image | string | Cover image URL |
| sort_order | integer | Display order on homepage |
| is_active | boolean | Show/hide on site |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### Building (ЖК / Жилой комплекс)

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| district_id | UUID | FK → District |
| name_ru | string | Название (Sun City, Gold Coast) |
| name_en | string | Name in English |
| slug | string | URL-friendly name |
| description_ru | text? | Описание комплекса |
| description_en | text? | Description |
| address | string | Адрес комплекса |
| latitude | decimal | Координаты |
| longitude | decimal | |
| cover_image | string? | Фото комплекса |
| year_built | integer? | Год постройки |
| total_floors | integer? | Этажность |
| has_pool | boolean | Бассейн |
| has_gym | boolean | Спортзал |
| has_security | boolean | Охрана 24/7 |
| has_parking | boolean | Парковка |
| is_active | boolean | Показывать на сайте |
| sort_order | integer | Порядок сортировки |
| created_at | timestamp | |
| updated_at | timestamp | |

**Примеры ЖК в Нячанге:**
- Sun City, Gold Coast, Muong Thanh
- An Vien, VCN Tower, Panorama
- CT1, CT2, I-Tower

---

### Apartment

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| district_id | UUID | FK → District |
| building_id | UUID? | FK → Building (опционально) |
| title_ru | string | Title in Russian |
| title_en | string | Title in English |
| title_vn | string | Title in Vietnamese |
| description_ru | text | Full description RU |
| description_en | text | Full description EN |
| description_vn | text | Full description VN |
| property_type | enum | Тип жилья |
| price_usd | decimal | Price per month in USD |
| price_vnd | decimal | Price per month in VND |
| price_rub | decimal | Price per month in RUB |
| rooms | integer | Number of rooms (0 = studio) |
| min_rental_days | integer | Минимальный срок аренды (дни) |
| deposit_amount | decimal? | Сумма депозита |
| deposit_type | enum? | Тип депозита |
| area_sqm | decimal | Area in square meters |
| floor | integer | Floor number |
| total_floors | integer | Total floors in building |
| address | string | Address (may be partial for privacy) |
| latitude | decimal | For map |
| longitude | decimal | For map |
| status | enum | available, occupied, reserved |
| available_from | date? | If occupied, when available |
| video_call_available | boolean | Can do video showing |
| viewing_available | boolean | Can do in-person viewing |
| video_url | string? | Ссылка на видео (YouTube) |
| tour_3d_url | string? | Ссылка на 3D-тур (Matterport) |
| is_active | boolean | Show/hide on site |
| photos_updated_at | timestamp | Когда обновляли фото |
| status_updated_at | timestamp | Когда обновляли статус |
| views_count | integer | Счётчик просмотров |
| created_at | timestamp | |
| updated_at | timestamp | |

**property_type enum:**
- `studio` — студия
- `1br` — 1 спальня
- `2br` — 2 спальни
- `3br` — 3+ спален
- `villa` — вилла
- `house` — дом
- `room` — комната
- `apart_hotel` — апарт-отель
- `hostel` — хостел

**Status enum:**
- `available` — can move in now
- `occupied` — someone lives there, available from date
- `reserved` — temporarily reserved

**deposit_type enum:**
- `none` — без депозита
- `week_1` — 1 неделя
- `week_2` — 2 недели
- `month_1` — 1 месяц
- `custom` — своя сумма (deposit_amount)

---

### ApartmentImage

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| apartment_id | UUID | FK → Apartment |
| image_url | string | Image URL |
| sort_order | integer | Display order |
| is_cover | boolean | Main image for card |
| created_at | timestamp | |

---

### Amenity

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| name_ru | string | Name in Russian |
| name_en | string | Name in English |
| name_vn | string | Name in Vietnamese |
| icon | string | Icon name or URL |
| category | enum | general, kitchen, bathroom, building |

**Examples:** WiFi, Air Conditioning, Washing Machine, Pool, Gym, Parking, Balcony, Sea View

---

### ApartmentAmenity

| Field | Type | Description |
|-------|------|-------------|
| apartment_id | UUID | FK → Apartment |
| amenity_id | UUID | FK → Amenity |

Many-to-many junction table.

---

### ViewingRequest

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| apartment_id | UUID | FK → Apartment |
| name | string | Client name |
| phone | string | Client phone |
| messenger | enum | whatsapp, telegram, zalo |
| request_type | enum | viewing, video_call |
| preferred_date | date? | Preferred date |
| preferred_time | string? | Preferred time |
| message | text? | Additional message |
| status | enum | new, contacted, completed, cancelled |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### Review (Future — не MVP)

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| apartment_id | UUID | FK → Apartment |
| author_name | string | Имя автора |
| rating | integer | Оценка 1-5 |
| text_ru | text? | Текст отзыва RU |
| text_en | text? | Текст отзыва EN |
| stay_period | string? | "Январь 2025" |
| is_published | boolean | Опубликован |
| created_at | timestamp | |

> **Примечание:** Отзывы убраны из MVP. Добавим позже при необходимости.

---

### User

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| email | string | Email |
| password_hash | string? | Хеш пароля (если email регистрация) |
| auth_provider | enum | Способ регистрации |
| auth_provider_id | string? | ID в провайдере (Google/Apple) |
| name | string? | Имя |
| language | enum | ru, en, vn |
| created_at | timestamp | |
| updated_at | timestamp | |

**auth_provider enum:**
- `email` — Email + пароль
- `google` — Google OAuth
- `apple` — Apple OAuth

---

### Favorite

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID? | FK → User (если залогинен) |
| session_id | string? | ID сессии (если не залогинен) |
| apartment_id | UUID | FK → Apartment |
| created_at | timestamp | |

> При регистрации: favorites с session_id переносятся на user_id

---

### ViewHistory

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID? | FK → User (если залогинен) |
| session_id | string? | ID сессии (если не залогинен) |
| apartment_id | UUID | FK → Apartment |
| viewed_at | timestamp | |

> Хранить последние 30 просмотров на пользователя/сессию

---

### UpdateRequest (Запрос на обновление)

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| apartment_id | UUID | FK → Apartment |
| ip_address | string | Для rate limiting |
| status | enum | pending, done |
| created_at | timestamp | |

---

### ParsingSource (Источник парсинга)

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| type | enum | Тип источника (telegram, zalo) |
| identifier | string | @username или ID |
| title | string | Название канала/группы |
| is_active | boolean | Включён ли парсинг |
| total_posts | integer | Всего постов |
| imported_posts | integer | Импортировано |
| last_parsed_at | timestamp | |
| last_message_id | string | Для инкрементального парсинга |
| created_at | timestamp | |

**type enum:**
- `telegram` — Telegram канал/группа
- `zalo` — Zalo группа

---

### ImportedPost (Импортированный пост)

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| source_id | UUID | FK → ParsingSource |
| message_id | string | ID поста в источнике |
| message_url | string | Ссылка на оригинал |
| raw_text | text | Оригинальный текст |
| raw_photos | json | TG URLs фото |
| ai_parsed | json | Распознанные данные |
| ai_confidence | decimal | 0.0 - 1.0 |
| ai_warnings | json | Что не распознано |
| uploaded_photos | json | Cloudinary URLs |
| status | enum | pending, published, rejected |
| apartment_id | UUID? | FK если опубликовано |
| created_at | timestamp | |
| processed_at | timestamp? | |

**ai_parsed структура:**
```json
{
  "title": "Студия в Gold Coast",
  "type": "studio",
  "district_id": "uuid",
  "building_id": "uuid",
  "price_usd": 450,
  "area_sqm": 35,
  "floor": 15,
  "amenities": ["wifi", "ac", "balcony"]
}
```

---

## Relationships

```
District 1 ←→ N Building
District 1 ←→ N Apartment
Building 1 ←→ N Apartment
Apartment 1 ←→ N ApartmentImage
Apartment 1 ←→ N UpdateRequest
Apartment 1 ←→ N ViewingRequest
Apartment 1 ←→ N Favorite
Apartment 1 ←→ N ViewHistory
Apartment N ←→ N Amenity (via ApartmentAmenity)
User 1 ←→ N Favorite
User 1 ←→ N ViewHistory
ParsingSource 1 ←→ N ImportedPost
ImportedPost 1 ←→ 1 Apartment (optional)
```

## Computed Fields

### Apartment
- `display_price` — цена с учётом валюты пользователя
- `is_fresh` — фото обновлены менее 7 дней назад
- `days_since_update` — дней с последнего обновления фото

### Building
- `apartments_count` — количество квартир в ЖК
- `available_count` — количество свободных

### District
- `apartments_count` — количество квартир в районе
- `price_range` — диапазон цен (мин-макс)
