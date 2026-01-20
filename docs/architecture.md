# Архитектура портала

Единое приложение Next.js для всех разделов портала.

---

## Структура проекта

```
nha-trang/
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── (public)/             # Публичные страницы
│   │   │   ├── layout.tsx        # Layout с Header/Footer
│   │   │   ├── page.tsx          # Главная страница
│   │   │   │
│   │   │   ├── apartments/       # 🏠 Аренда жилья
│   │   │   │   ├── page.tsx      # Каталог
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx  # Детальная страница
│   │   │   │
│   │   │   ├── visa/             # 🛂 Визы
│   │   │   │   ├── page.tsx      # Главная визового раздела
│   │   │   │   └── [country]/
│   │   │   │       └── page.tsx  # Страница страны
│   │   │   │
│   │   │   ├── map/              # 🗺 Карта
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── transfer/         # 🚗 Трансферы
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── favorites/        # ❤️ Избранное
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   └── search/           # 🔍 Поиск
│   │   │       └── page.tsx
│   │   │
│   │   ├── (admin)/              # Админка (отдельный layout)
│   │   │   ├── layout.tsx        # Layout админки
│   │   │   └── admin/
│   │   │       ├── page.tsx      # Dashboard
│   │   │       ├── apartments/   # Управление квартирами
│   │   │       ├── districts/    # Управление районами
│   │   │       ├── buildings/    # Управление ЖК
│   │   │       ├── visa/         # Управление визами
│   │   │       ├── requests/     # Заявки
│   │   │       └── import/       # Импорт из TG
│   │   │
│   │   ├── api/                  # API Routes
│   │   │   ├── apartments/
│   │   │   ├── districts/
│   │   │   ├── buildings/
│   │   │   ├── amenities/
│   │   │   ├── favorites/
│   │   │   ├── requests/
│   │   │   ├── visa/
│   │   │   └── auth/
│   │   │
│   │   ├── layout.tsx            # Root layout
│   │   └── globals.css
│   │
│   ├── components/               # React компоненты
│   │   ├── shared/               # Общие для всех разделов
│   │   ├── apartments/           # Только для аренды
│   │   ├── visa/                 # Только для виз
│   │   ├── map/                  # Только для карты
│   │   └── admin/                # Только для админки
│   │
│   ├── lib/                      # Утилиты и хелперы
│   │   ├── api/                  # API клиенты
│   │   ├── db/                   # Prisma клиент
│   │   ├── utils/                # Утилиты
│   │   └── validations/          # Zod схемы
│   │
│   ├── hooks/                    # React хуки
│   │
│   ├── types/                    # TypeScript типы
│   │
│   ├── i18n/                     # Переводы
│   │   ├── ru.json
│   │   ├── en.json
│   │   └── vn.json
│   │
│   └── styles/                   # Стили
│
├── prisma/
│   └── schema.prisma             # Схема БД
│
├── public/
│   └── images/
│
├── docs/                         # Документация
│
└── tasks/                        # Задания для команды
```

---

## Общие компоненты (shared)

Компоненты используемые во всех разделах:

```
src/components/shared/
├── layout/
│   ├── Header.tsx                # Шапка сайта
│   ├── Footer.tsx                # Подвал
│   ├── MobileMenu.tsx            # Мобильное меню
│   └── Sidebar.tsx               # Сайдбар (админка)
│
├── navigation/
│   ├── Logo.tsx                  # Логотип
│   ├── NavLink.tsx               # Ссылка навигации
│   ├── LanguageSwitcher.tsx      # RU / EN / VN
│   └── CurrencySwitcher.tsx      # USD / VND / RUB
│
├── ui/
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Select.tsx
│   ├── Checkbox.tsx
│   ├── Modal.tsx
│   ├── Dropdown.tsx
│   ├── Toast.tsx
│   ├── LoadingSpinner.tsx
│   ├── EmptyState.tsx
│   ├── Badge.tsx
│   └── Card.tsx
│
├── forms/
│   ├── FormField.tsx
│   ├── FormError.tsx
│   └── PhoneInput.tsx
│
├── media/
│   ├── ImageSlider.tsx
│   ├── Lightbox.tsx
│   └── ImageUpload.tsx
│
└── contact/
    ├── FloatingContact.tsx       # Плавающая кнопка
    ├── TelegramButton.tsx
    └── WhatsAppButton.tsx
```

---

## Компоненты по разделам

### Apartments (Аренда)

```
src/components/apartments/
├── ApartmentCard.tsx
├── ApartmentGrid.tsx
├── ApartmentGallery.tsx
├── SearchBar.tsx
├── FilterBar.tsx
├── FilterDropdown.tsx
├── SortDropdown.tsx
├── StatusBadge.tsx
├── PriceDisplay.tsx
├── FavoriteButton.tsx
├── BookingCard.tsx
├── AmenitiesList.tsx
├── BuildingInfo.tsx
├── SimilarApartments.tsx
├── PhotoFreshness.tsx
├── DistrictSection.tsx
├── HorizontalSlider.tsx
└── ViewingRequestModal.tsx
```

### Visa (Визы)

```
src/components/visa/
├── CountrySelector.tsx
├── VisaCalculator.tsx
├── VisaRequirements.tsx
├── DocumentChecklist.tsx
├── VisaTypeCard.tsx
├── ApplicationForm.tsx
├── PriceTable.tsx
└── FAQSection.tsx
```

### Map (Карта)

```
src/components/map/
├── MapContainer.tsx
├── MapMarker.tsx
├── MapPopup.tsx
├── MapFilters.tsx
├── MapBottomSheet.tsx
├── PlaceCard.tsx
├── CategoryFilter.tsx
└── SearchOnMap.tsx
```

---

## Общие хуки

```
src/hooks/
├── useLanguage.ts          # Текущий язык + переключение
├── useCurrency.ts          # Текущая валюта + переключение
├── useFavorites.ts         # Избранное (localStorage + API)
├── useAuth.ts              # Авторизация
├── useToast.ts             # Уведомления
├── useMediaQuery.ts        # Responsive
├── useDebounce.ts          # Debounce для поиска
└── useInfiniteScroll.ts    # Бесконечный скролл
```

---

## Общие типы

```typescript
// src/types/common.ts

export interface LocalizedString {
  ru: string;
  en: string;
  vn?: string;
}

export type Language = 'ru' | 'en' | 'vn';
export type Currency = 'USD' | 'VND' | 'RUB';

export interface Pagination {
  page: number;
  limit: number;
  total: number;
  total_pages: number;
}

export interface ApiError {
  error: string;
  details?: Record<string, string>;
}

export interface User {
  id: string;
  email: string;
  name: string | null;
  auth_provider: 'email' | 'google' | 'apple';
  language: Language;
  currency: Currency;
  created_at: string;
}
```

---

## Контексты

```
src/contexts/
├── LanguageContext.tsx     # Язык интерфейса
├── CurrencyContext.tsx     # Валюта цен
├── AuthContext.tsx         # Авторизация
├── FavoritesContext.tsx    # Избранное
└── ToastContext.tsx        # Уведомления
```

### Пример использования

```tsx
// src/app/(public)/layout.tsx

import { LanguageProvider } from '@/contexts/LanguageContext';
import { CurrencyProvider } from '@/contexts/CurrencyContext';
import { FavoritesProvider } from '@/contexts/FavoritesContext';
import { ToastProvider } from '@/contexts/ToastContext';
import { Header } from '@/components/shared/layout/Header';
import { Footer } from '@/components/shared/layout/Footer';
import { FloatingContact } from '@/components/shared/contact/FloatingContact';

export default function PublicLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <LanguageProvider>
      <CurrencyProvider>
        <FavoritesProvider>
          <ToastProvider>
            <Header />
            <main>{children}</main>
            <Footer />
            <FloatingContact />
          </ToastProvider>
        </FavoritesProvider>
      </CurrencyProvider>
    </LanguageProvider>
  );
}
```

---

## База данных (Prisma)

Все модели в одной схеме:

```prisma
// prisma/schema.prisma

// ==================== ОБЩЕЕ ====================

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String?
  password_hash String?
  auth_provider AuthProvider @default(email)
  language      Language  @default(ru)
  currency      Currency  @default(USD)
  role          Role      @default(user)

  favorites     Favorite[]
  viewing_requests ViewingRequest[]

  created_at    DateTime  @default(now())
  updated_at    DateTime  @updatedAt
}

// ==================== АРЕНДА ====================

model District { ... }
model Building { ... }
model Apartment { ... }
model Amenity { ... }
model ApartmentAmenity { ... }
model ApartmentImage { ... }
model Favorite { ... }
model ViewingRequest { ... }
model UpdateRequest { ... }
model ViewHistory { ... }

// ==================== ВИЗЫ ====================

model Country { ... }
model VisaType { ... }
model VisaRequirement { ... }
model VisaApplication { ... }

// ==================== КАРТА ====================

model Place { ... }
model PlaceCategory { ... }
model PlaceReview { ... }

// ==================== ИМПОРТ ====================

model ParsingSource { ... }
model ImportedPost { ... }

// ==================== ENUMS ====================

enum Language {
  ru
  en
  vn
}

enum Currency {
  USD
  VND
  RUB
}

enum Role {
  user
  admin
}

enum AuthProvider {
  email
  google
  apple
}
```

---

## API структура

```
src/app/api/
│
├── apartments/
│   ├── route.ts              # GET (list), POST (create)
│   └── [id]/
│       ├── route.ts          # GET, PUT, DELETE
│       ├── images/
│       │   └── route.ts      # POST (upload)
│       └── request-update/
│           └── route.ts      # POST
│
├── districts/
│   ├── route.ts
│   └── [id]/
│       └── route.ts
│
├── buildings/
│   ├── route.ts
│   └── [id]/
│       └── route.ts
│
├── amenities/
│   ├── route.ts
│   └── [id]/
│       └── route.ts
│
├── favorites/
│   ├── route.ts              # GET, POST (sync)
│   └── [apartment_id]/
│       └── route.ts          # POST (add), DELETE (remove)
│
├── viewing-requests/
│   ├── route.ts              # GET (admin), POST (create)
│   └── [id]/
│       └── route.ts          # PUT (update status)
│
├── visa/
│   ├── countries/
│   │   ├── route.ts
│   │   └── [code]/
│   │       └── route.ts
│   ├── calculate/
│   │   └── route.ts          # POST (калькулятор)
│   └── applications/
│       ├── route.ts
│       └── [id]/
│           └── route.ts
│
├── places/
│   ├── route.ts
│   └── [id]/
│       └── route.ts
│
├── auth/
│   ├── register/
│   │   └── route.ts
│   ├── login/
│   │   └── route.ts
│   ├── google/
│   │   └── route.ts
│   ├── apple/
│   │   └── route.ts
│   └── me/
│       └── route.ts
│
└── import/
    ├── sources/
    │   ├── route.ts
    │   └── [id]/
    │       └── route.ts
    └── posts/
        ├── route.ts
        └── [id]/
            ├── route.ts
            └── publish/
                └── route.ts
```

---

## Навигация между разделами

### Header навигация

```tsx
const navigation = [
  { name: 'Главная', href: '/' },
  { name: 'Аренда', href: '/apartments' },
  { name: 'Карта', href: '/map' },
  { name: 'Визы', href: '/visa' },
  { name: 'Трансферы', href: '/transfer' },
];
```

### Кросс-ссылки между разделами

```
Квартира → "Показать на карте" → /map?lat=X&lng=Y
Квартира → "Заказать трансфер" → /transfer?from=airport&to=apartment_id
Виза → "Нужна страховка?" → /insurance
Виза → "Заказать трансфер" → /transfer
Карта → Клик на квартиру → /apartments/[id]
```

---

## i18n (Мультиязычность)

### Структура переводов

```
src/i18n/
├── ru.json
├── en.json
└── vn.json
```

### Пример

```json
// ru.json
{
  "common": {
    "search": "Поиск",
    "filter": "Фильтры",
    "sort": "Сортировка",
    "loading": "Загрузка...",
    "error": "Ошибка",
    "notFound": "Не найдено"
  },
  "header": {
    "apartments": "Аренда",
    "map": "Карта",
    "visa": "Визы",
    "favorites": "Избранное"
  },
  "apartments": {
    "title": "Аренда квартир в Нячанге",
    "perMonth": "/ месяц",
    "available": "Свободна",
    "occupied": "Занята",
    "availableFrom": "С {date}"
  },
  "visa": {
    "title": "Визы во Вьетнам",
    "selectCountry": "Выберите страну",
    "calculate": "Рассчитать"
  }
}
```

### Использование

```tsx
import { useTranslation } from '@/hooks/useTranslation';

function ApartmentCard() {
  const { t } = useTranslation();

  return (
    <div>
      <span>{t('apartments.available')}</span>
      <span>{price} {t('apartments.perMonth')}</span>
    </div>
  );
}
```

---

## Добавление нового раздела

Чтобы добавить новый раздел (например, `/bikes`):

### 1. Создать страницы

```
src/app/(public)/bikes/
├── page.tsx
└── [id]/
    └── page.tsx
```

### 2. Создать компоненты

```
src/components/bikes/
├── BikeCard.tsx
├── BikeFilters.tsx
└── BikeBookingForm.tsx
```

### 3. Создать API

```
src/app/api/bikes/
├── route.ts
└── [id]/
    └── route.ts
```

### 4. Добавить модели в Prisma

```prisma
model Bike {
  id          String @id @default(cuid())
  name        Json   // LocalizedString
  type        BikeType
  price_day   Int
  // ...
}
```

### 5. Добавить типы

```typescript
// src/types/bikes.ts
export interface Bike { ... }
```

### 6. Добавить переводы

```json
// ru.json
{
  "bikes": {
    "title": "Аренда байков",
    "perDay": "/ день"
  }
}
```

### 7. Добавить в навигацию

```tsx
// Header.tsx
const navigation = [
  // ...
  { name: 'Байки', href: '/bikes' },
];
```

---

## Конвенции

### Именование файлов

| Тип | Паттерн | Пример |
|-----|---------|--------|
| Компонент | PascalCase | `ApartmentCard.tsx` |
| Хук | camelCase + use | `useFavorites.ts` |
| Утилита | camelCase | `formatPrice.ts` |
| Тип | camelCase | `apartment.ts` |
| API route | route.ts | `route.ts` |

### Именование компонентов

```tsx
// ✅ Хорошо
export function ApartmentCard() { }
export function VisaCalculator() { }

// ❌ Плохо
export function apartmentCard() { }
export function Visa_Calculator() { }
```

### Структура компонента

```tsx
// 1. Импорты
import { useState } from 'react';
import { Button } from '@/components/shared/ui/Button';
import { Apartment } from '@/types';

// 2. Типы пропсов
interface ApartmentCardProps {
  apartment: Apartment;
  onFavorite?: (id: string) => void;
}

// 3. Компонент
export function ApartmentCard({ apartment, onFavorite }: ApartmentCardProps) {
  // 4. Хуки
  const [isHovered, setIsHovered] = useState(false);

  // 5. Handlers
  const handleClick = () => { };

  // 6. Render
  return (
    <div>...</div>
  );
}
```

---

## Чеклист для нового раздела

- [ ] Создать папку страниц в `app/(public)/`
- [ ] Создать папку компонентов в `components/`
- [ ] Создать API routes в `app/api/`
- [ ] Добавить модели в `prisma/schema.prisma`
- [ ] Добавить типы в `types/`
- [ ] Добавить переводы в `i18n/`
- [ ] Добавить в навигацию Header
- [ ] Написать документацию в `docs/`
- [ ] Создать задание в `tasks/` (если нужно)
