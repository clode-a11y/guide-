# Code Examples — Аренда жилья

> **Задание:** Добавь ещё примеры по аналогии с готовыми. Минимум 5 примеров API + 5 примеров компонентов.

---

## Оглавление

1. [TypeScript Types](#1-typescript-types)
2. [API Examples](#2-api-examples)
3. [Component Examples](#3-component-examples)
4. [Hooks Examples](#4-hooks-examples)
5. [Utils Examples](#5-utils-examples)

---

## 1. TypeScript Types

### Apartment

```typescript
// types/apartment.ts

export type PropertyType =
  | 'studio'
  | '1br'
  | '2br'
  | '3br'
  | 'villa'
  | 'house'
  | 'room'
  | 'apart_hotel'
  | 'hostel';

export type ApartmentStatus = 'available' | 'occupied' | 'reserved';

export type DepositType = 'none' | 'week_1' | 'week_2' | 'month_1' | 'custom';

export interface LocalizedString {
  ru: string;
  en: string;
  vn?: string;
}

export interface Location {
  address: string;
  lat: number;
  lng: number;
}

export interface ApartmentImage {
  id: string;
  url: string;
  is_cover: boolean;
}

export interface Apartment {
  id: string;
  title: LocalizedString;
  slug: string;
  description: LocalizedString;
  property_type: PropertyType;
  price_usd: number;
  price_vnd: number;
  price_rub: number;
  rooms: number;
  area_sqm: number;
  floor: number;
  total_floors: number;
  status: ApartmentStatus;
  available_from: string | null;
  min_rental_days: number;
  deposit_type: DepositType;
  deposit_amount: number | null;
  video_call_available: boolean;
  video_url: string | null;
  tour_3d_url: string | null;
  photos_updated_at: string;
  views_count: number;
  location: Location;
  district: District;
  building: Building;
  images: ApartmentImage[];
  amenities: Amenity[];
  created_at: string;
  updated_at: string;
}

// Для списка (без полного описания)
export interface ApartmentPreview {
  id: string;
  title: LocalizedString;
  slug: string;
  property_type: PropertyType;
  price_usd: number;
  price_vnd: number;
  price_rub: number;
  rooms: number;
  area_sqm: number;
  floor: number;
  status: ApartmentStatus;
  available_from: string | null;
  video_call_available: boolean;
  photos_updated_at: string;
  district: DistrictPreview;
  building: BuildingPreview;
  cover_image: string;
  images_count: number;
}
```

---

### District

```typescript
// types/district.ts

export interface District {
  id: string;
  name: LocalizedString;
  slug: string;
  description: LocalizedString;
  cover_image: string;
  apartments_count: number;
  sort_order: number;
}

export interface DistrictPreview {
  id: string;
  name: LocalizedString;
  slug: string;
}
```

---

### Building

```typescript
// types/building.ts

export interface Building {
  id: string;
  name: string;
  slug: string;
  district_id: string;
  address: string;
  lat: number;
  lng: number;
  year_built: number | null;
  floors: number | null;
  amenities: string[];
  image: string | null;
  apartments_count: number;
}

export interface BuildingPreview {
  id: string;
  name: string;
  slug: string;
}
```

---

### Amenity

```typescript
// types/amenity.ts

export type AmenityCategory = 'general' | 'kitchen' | 'bathroom' | 'building';

export interface Amenity {
  id: string;
  name: LocalizedString;
  icon: string;
  category: AmenityCategory;
}
```

---

### SearchFilters

```typescript
// types/search.ts

export interface SearchFilters {
  district_id?: string;
  building_id?: string;
  price_min?: number;
  price_max?: number;
  rooms?: number[];
  area_min?: number;
  area_max?: number;
  floor_min?: number;
  floor_max?: number;
  amenities?: string[];
  video_call_available?: boolean;
  status?: ApartmentStatus;
}

export type SortOption =
  | 'recommended'
  | 'price_asc'
  | 'price_desc'
  | 'newest';

export interface SearchParams extends SearchFilters {
  page?: number;
  limit?: number;
  sort?: SortOption;
}
```

---

### Viewing Request

```typescript
// types/viewing-request.ts

export type MessengerType = 'whatsapp' | 'telegram' | 'zalo';
export type RequestStatus = 'new' | 'in_progress' | 'completed' | 'cancelled';

export interface ViewingRequest {
  id: string;
  apartment_id: string;
  name: string;
  phone: string;
  messenger: MessengerType;
  preferred_date: string | null;
  comment: string | null;
  is_video_call: boolean;
  status: RequestStatus;
  created_at: string;
}

export interface CreateViewingRequest {
  apartment_id: string;
  name: string;
  phone: string;
  messenger: MessengerType;
  preferred_date?: string;
  comment?: string;
  is_video_call?: boolean;
}
```

---

<!-- ЗАДАНИЕ: Добавь типы для:
- User
- Favorite
- ImportedPost
- ParsingSource
- Pagination
- ApiError
-->

---

## 2. API Examples

### Получение списка квартир

```typescript
// lib/api/apartments.ts

import { ApartmentPreview, SearchParams, Pagination } from '@/types';

interface ApartmentsResponse {
  data: ApartmentPreview[];
  pagination: Pagination;
}

export async function getApartments(
  params: SearchParams = {}
): Promise<ApartmentsResponse> {
  const searchParams = new URLSearchParams();

  if (params.page) searchParams.set('page', String(params.page));
  if (params.limit) searchParams.set('limit', String(params.limit));
  if (params.district_id) searchParams.set('district_id', params.district_id);
  if (params.building_id) searchParams.set('building_id', params.building_id);
  if (params.price_min) searchParams.set('price_min', String(params.price_min));
  if (params.price_max) searchParams.set('price_max', String(params.price_max));
  if (params.rooms?.length) searchParams.set('rooms', params.rooms.join(','));
  if (params.sort) searchParams.set('sort', params.sort);

  const response = await fetch(`/api/apartments?${searchParams}`);

  if (!response.ok) {
    throw new Error('Failed to fetch apartments');
  }

  return response.json();
}
```

---

### Получение одной квартиры

```typescript
// lib/api/apartments.ts

import { Apartment } from '@/types';

export async function getApartment(idOrSlug: string): Promise<Apartment> {
  const response = await fetch(`/api/apartments/${idOrSlug}`);

  if (!response.ok) {
    if (response.status === 404) {
      throw new Error('Apartment not found');
    }
    throw new Error('Failed to fetch apartment');
  }

  return response.json();
}
```

---

### Создание заявки на осмотр

```typescript
// lib/api/viewing-requests.ts

import { CreateViewingRequest, ViewingRequest } from '@/types';

export async function createViewingRequest(
  data: CreateViewingRequest
): Promise<ViewingRequest> {
  const response = await fetch('/api/viewing-requests', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(data),
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.message || 'Failed to create request');
  }

  return response.json();
}
```

---

<!-- ЗАДАНИЕ: Добавь примеры для:
- getDistricts()
- getBuildings(districtId)
- getAmenities()
- addToFavorites(apartmentId)
- removeFromFavorites(apartmentId)
- getFavorites(ids?: string[])
- requestUpdate(apartmentId)
-->

---

## 3. Component Examples

### ApartmentCard

```tsx
// components/ApartmentCard.tsx

'use client';

import { useState } from 'react';
import Link from 'next/link';
import { ApartmentPreview } from '@/types';
import { ImageSlider } from './ImageSlider';
import { StatusBadge } from './StatusBadge';
import { FavoriteButton } from './FavoriteButton';
import { PriceDisplay } from './PriceDisplay';
import { useLanguage } from '@/hooks/useLanguage';

interface ApartmentCardProps {
  apartment: ApartmentPreview;
  isFavorite?: boolean;
  onFavoriteToggle?: (id: string) => void;
  variant?: 'default' | 'compact';
}

export function ApartmentCard({
  apartment,
  isFavorite = false,
  onFavoriteToggle,
  variant = 'default',
}: ApartmentCardProps) {
  const { locale } = useLanguage();
  const [isHovered, setIsHovered] = useState(false);

  const handleFavoriteClick = (e: React.MouseEvent) => {
    e.preventDefault();
    e.stopPropagation();
    onFavoriteToggle?.(apartment.id);
  };

  const propertyTypeLabels: Record<string, string> = {
    studio: 'Студия',
    '1br': '1 комната',
    '2br': '2 комнаты',
    '3br': '3 комнаты',
    villa: 'Вилла',
    house: 'Дом',
  };

  return (
    <Link href={`/apartments/${apartment.slug}`}>
      <article
        className="group rounded-xl overflow-hidden bg-white shadow-sm hover:shadow-md transition-shadow"
        onMouseEnter={() => setIsHovered(true)}
        onMouseLeave={() => setIsHovered(false)}
      >
        {/* Photo Slider */}
        <div className="relative aspect-[4/3]">
          <ImageSlider
            images={[apartment.cover_image]}
            showArrows={isHovered}
            showDots
          />

          {/* Status Badge */}
          <div className="absolute top-3 left-3">
            <StatusBadge
              status={apartment.status}
              availableFrom={apartment.available_from}
            />
          </div>

          {/* Favorite Button */}
          <div className="absolute top-3 right-3">
            <FavoriteButton
              isFavorite={isFavorite}
              onClick={handleFavoriteClick}
            />
          </div>

          {/* Video Call Badge */}
          {apartment.video_call_available && (
            <div className="absolute bottom-3 right-3 bg-white/90 rounded-full p-2">
              📹
            </div>
          )}
        </div>

        {/* Content */}
        <div className="p-4">
          <p className="text-sm text-gray-500">
            {propertyTypeLabels[apartment.property_type]} · {apartment.district.name[locale]}
          </p>

          <p className="text-sm text-gray-500">
            ЖК {apartment.building.name}
          </p>

          <div className="mt-2 flex items-center justify-between">
            <PriceDisplay
              priceUsd={apartment.price_usd}
              priceVnd={apartment.price_vnd}
              priceRub={apartment.price_rub}
            />
          </div>
        </div>
      </article>
    </Link>
  );
}
```

---

### StatusBadge

```tsx
// components/StatusBadge.tsx

import { ApartmentStatus } from '@/types';
import { formatDate } from '@/lib/utils';

interface StatusBadgeProps {
  status: ApartmentStatus;
  availableFrom?: string | null;
}

export function StatusBadge({ status, availableFrom }: StatusBadgeProps) {
  if (status === 'available') {
    return (
      <span className="px-2 py-1 bg-green-100 text-green-800 text-xs font-medium rounded-full">
        ✅ Свободна
      </span>
    );
  }

  if (status === 'reserved' && availableFrom) {
    return (
      <span className="px-2 py-1 bg-yellow-100 text-yellow-800 text-xs font-medium rounded-full">
        📅 С {formatDate(availableFrom)}
      </span>
    );
  }

  return (
    <span className="px-2 py-1 bg-gray-100 text-gray-600 text-xs font-medium rounded-full">
      ❌ Занята
    </span>
  );
}
```

---

### FavoriteButton

```tsx
// components/FavoriteButton.tsx

'use client';

import { useState } from 'react';
import { cn } from '@/lib/utils';

interface FavoriteButtonProps {
  isFavorite: boolean;
  onClick: (e: React.MouseEvent) => void;
  size?: 'sm' | 'md' | 'lg';
}

export function FavoriteButton({
  isFavorite,
  onClick,
  size = 'md',
}: FavoriteButtonProps) {
  const [isAnimating, setIsAnimating] = useState(false);

  const handleClick = (e: React.MouseEvent) => {
    setIsAnimating(true);
    onClick(e);
    setTimeout(() => setIsAnimating(false), 300);
  };

  const sizeClasses = {
    sm: 'w-8 h-8 text-lg',
    md: 'w-10 h-10 text-xl',
    lg: 'w-12 h-12 text-2xl',
  };

  return (
    <button
      type="button"
      onClick={handleClick}
      className={cn(
        'flex items-center justify-center rounded-full bg-white/90 hover:bg-white transition-colors',
        sizeClasses[size],
        isAnimating && 'animate-bounce'
      )}
      aria-label={isFavorite ? 'Удалить из избранного' : 'Добавить в избранное'}
    >
      {isFavorite ? '❤️' : '🤍'}
    </button>
  );
}
```

---

<!-- ЗАДАНИЕ: Добавь примеры для:
- PriceDisplay
- ImageSlider
- SearchBar
- FilterDropdown
- LoadingSpinner
- EmptyState
- Toast
-->

---

## 4. Hooks Examples

### useFavorites

```tsx
// hooks/useFavorites.ts

'use client';

import { useState, useEffect, useCallback } from 'react';

const STORAGE_KEY = 'apartment_favorites';

export function useFavorites() {
  const [favorites, setFavorites] = useState<string[]>([]);
  const [isLoaded, setIsLoaded] = useState(false);

  // Load from localStorage on mount
  useEffect(() => {
    const stored = localStorage.getItem(STORAGE_KEY);
    if (stored) {
      try {
        setFavorites(JSON.parse(stored));
      } catch (e) {
        console.error('Failed to parse favorites:', e);
      }
    }
    setIsLoaded(true);
  }, []);

  // Save to localStorage when favorites change
  useEffect(() => {
    if (isLoaded) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(favorites));
    }
  }, [favorites, isLoaded]);

  const addFavorite = useCallback((id: string) => {
    setFavorites((prev) => [...prev, id]);
  }, []);

  const removeFavorite = useCallback((id: string) => {
    setFavorites((prev) => prev.filter((fav) => fav !== id));
  }, []);

  const toggleFavorite = useCallback((id: string) => {
    setFavorites((prev) =>
      prev.includes(id)
        ? prev.filter((fav) => fav !== id)
        : [...prev, id]
    );
  }, []);

  const isFavorite = useCallback(
    (id: string) => favorites.includes(id),
    [favorites]
  );

  return {
    favorites,
    isLoaded,
    addFavorite,
    removeFavorite,
    toggleFavorite,
    isFavorite,
    count: favorites.length,
  };
}
```

---

### useApartments

```tsx
// hooks/useApartments.ts

'use client';

import { useState, useEffect } from 'react';
import { ApartmentPreview, SearchParams, Pagination } from '@/types';
import { getApartments } from '@/lib/api/apartments';

interface UseApartmentsResult {
  apartments: ApartmentPreview[];
  pagination: Pagination | null;
  isLoading: boolean;
  error: Error | null;
  refetch: () => void;
}

export function useApartments(params: SearchParams = {}): UseApartmentsResult {
  const [apartments, setApartments] = useState<ApartmentPreview[]>([]);
  const [pagination, setPagination] = useState<Pagination | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  const fetchData = async () => {
    setIsLoading(true);
    setError(null);

    try {
      const response = await getApartments(params);
      setApartments(response.data);
      setPagination(response.pagination);
    } catch (e) {
      setError(e instanceof Error ? e : new Error('Unknown error'));
    } finally {
      setIsLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, [JSON.stringify(params)]);

  return {
    apartments,
    pagination,
    isLoading,
    error,
    refetch: fetchData,
  };
}
```

---

<!-- ЗАДАНИЕ: Добавь примеры для:
- useCurrency() — переключение валют
- useLanguage() — переключение языков
- useSearchFilters() — управление фильтрами
- useInfiniteApartments() — бесконечный скролл
-->

---

## 5. Utils Examples

### formatPrice

```typescript
// lib/utils/format.ts

export type Currency = 'USD' | 'VND' | 'RUB';

export function formatPrice(
  amount: number,
  currency: Currency = 'USD'
): string {
  const formatters: Record<Currency, Intl.NumberFormat> = {
    USD: new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: 'USD',
      minimumFractionDigits: 0,
    }),
    VND: new Intl.NumberFormat('vi-VN', {
      style: 'currency',
      currency: 'VND',
      minimumFractionDigits: 0,
    }),
    RUB: new Intl.NumberFormat('ru-RU', {
      style: 'currency',
      currency: 'RUB',
      minimumFractionDigits: 0,
    }),
  };

  return formatters[currency].format(amount);
}

// Usage:
// formatPrice(450, 'USD')  → "$450"
// formatPrice(11250000, 'VND') → "11.250.000 ₫"
// formatPrice(45000, 'RUB') → "45 000 ₽"
```

---

### formatDate

```typescript
// lib/utils/format.ts

export function formatDate(
  date: string | Date,
  locale: string = 'ru'
): string {
  const d = typeof date === 'string' ? new Date(date) : date;

  return new Intl.DateTimeFormat(locale, {
    day: 'numeric',
    month: 'short',
  }).format(d);
}

// Usage:
// formatDate('2025-02-15', 'ru') → "15 фев."
// formatDate('2025-02-15', 'en') → "Feb 15"
```

---

### cn (classnames helper)

```typescript
// lib/utils/cn.ts

import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}

// Usage:
// cn('text-red-500', isActive && 'bg-blue-500', 'p-4')
```

---

<!-- ЗАДАНИЕ: Добавь примеры для:
- generateTelegramLink(apartment) — ссылка с предзаполненным сообщением
- generateWhatsAppLink(apartment) — ссылка WhatsApp
- isPhotoFresh(date) — проверка актуальности фото
- buildSearchUrl(filters) — построение URL с фильтрами
- parseSearchUrl(url) — парсинг фильтров из URL
-->

---

## Чеклист

Когда закончишь, проверь:

- [ ] Все типы описаны
- [ ] Минимум 5 примеров API
- [ ] Минимум 5 примеров компонентов
- [ ] Минимум 3 примера хуков
- [ ] Минимум 3 примера утилит
- [ ] Весь код с TypeScript типами
- [ ] Код отформатирован и читаем
