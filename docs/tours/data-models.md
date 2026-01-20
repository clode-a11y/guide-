# Data Models — Визовый сайт

## Модели

- [Country](#country-страна)
- [VisaRequirement](#visarequirement-требования)
- [Service](#service-услуга)
- [Order](#order-заявка)
- [Article](#article-статья)
- [FAQ](#faq)
- [Settings](#settings-настройки)

---

## Country (Страна)

Информация о стране и её визовых требованиях.

```typescript
interface Country {
  id: string

  // Основное
  code: string              // ISO код (RU, UA, US)
  nameRu: string            // "Россия"
  nameEn: string            // "Russia"
  flag: string              // Emoji флаг 🇷🇺

  // Визовые требования
  visaType: 'visa_free' | 'evisa' | 'voa' | 'consular'
  maxDays: number           // Макс. дней пребывания

  // Для отображения
  isPopular: boolean        // Показывать в топе
  order: number             // Порядок сортировки

  isActive: boolean
  createdAt: Date
  updatedAt: Date
}
```

### Примеры

```javascript
const countries = [
  { code: "RU", nameRu: "Россия", flag: "🇷🇺", visaType: "visa_free", maxDays: 45, isPopular: true },
  { code: "UA", nameRu: "Украина", flag: "🇺🇦", visaType: "evisa", maxDays: 90, isPopular: true },
  { code: "KZ", nameRu: "Казахстан", flag: "🇰🇿", visaType: "visa_free", maxDays: 30, isPopular: true },
  { code: "US", nameRu: "США", flag: "🇺🇸", visaType: "evisa", maxDays: 90, isPopular: false },
]
```

---

## VisaRequirement (Детальные требования)

Подробная информация о визовых требованиях для страны.

```typescript
interface VisaRequirement {
  id: string
  countryId: string         // Ссылка на Country

  // Тип визы
  visaType: 'visa_free' | 'evisa' | 'voa' | 'consular'

  // Условия
  maxDays: number           // Максимум дней
  multipleEntry: boolean    // Мультивъезд?
  extensible: boolean       // Можно продлить?

  // Стоимость
  officialPrice: number     // Официальная цена ($)
  processingDays: number    // Дней на оформление

  // Документы (JSON массив)
  documents: string[]       // ["Паспорт 6+ мес", "Фото 4x6", ...]

  // Дополнительная информация
  notes: string             // Markdown текст с особенностями
  warnings: string[]        // Предупреждения

  // Пункты въезда
  allowedPorts: string[]    // ["HAN", "SGN", "CXR", ...]

  createdAt: Date
  updatedAt: Date
}
```

---

## Service (Услуга)

Услуги, которые мы продаём.

```typescript
interface Service {
  id: string

  // Основное
  slug: string              // "evisa-help", "transfer-airport"
  nameRu: string            // "Помощь с E-Visa"
  nameEn: string            // "E-Visa Assistance"
  descriptionRu: string     // Описание услуги
  descriptionEn: string

  // Категория
  category: 'visa' | 'transfer' | 'insurance' | 'other'

  // Цены
  basePrice: number         // Базовая цена (себестоимость)
  commission: number        // Наша комиссия
  currency: string          // "USD"

  // Сроки
  processingTime: string    // "1-2 дня", "мгновенно"

  // Что входит
  includes: string[]        // ["Проверка документов", "Заполнение анкеты", ...]

  // Отображение
  icon: string              // Иконка
  order: number             // Порядок
  isPopular: boolean        // Показывать как "Популярное"

  isActive: boolean
  createdAt: Date
  updatedAt: Date
}
```

### Стандартные услуги

```javascript
const services = [
  {
    slug: "evisa-help",
    nameRu: "Помощь с E-Visa",
    category: "visa",
    basePrice: 25,
    commission: 15,
    processingTime: "3-5 дней",
    includes: ["Проверка документов", "Заполнение анкеты", "Отслеживание статуса"]
  },
  {
    slug: "voa-invitation",
    nameRu: "Приглашение для Visa on Arrival",
    category: "visa",
    basePrice: 25,
    commission: 20,
    processingTime: "1-2 дня"
  },
  {
    slug: "urgent-visa",
    nameRu: "Срочное оформление визы",
    category: "visa",
    basePrice: 50,
    commission: 30,
    processingTime: "24 часа"
  },
  {
    slug: "airport-transfer",
    nameRu: "Трансфер из аэропорта",
    category: "transfer",
    basePrice: 15,
    commission: 10,
    processingTime: "мгновенно"
  },
  {
    slug: "travel-insurance",
    nameRu: "Туристическая страховка",
    category: "insurance",
    basePrice: 0,
    commission: 0, // Партнёрская программа
    processingTime: "мгновенно"
  }
]
```

---

## Order (Заявка)

Заявка на услугу от клиента.

```typescript
interface Order {
  id: string
  orderNumber: string       // "ORD-2025-001"

  // Услуга
  serviceId: string

  // Клиент
  client: {
    name: string
    email?: string
    phone?: string
    telegram?: string
  }

  // Детали заявки
  citizenship: string       // Код страны (RU, UA...)
  entryDate?: Date          // Дата въезда
  exitDate?: Date           // Дата выезда
  persons: number           // Количество человек
  airport?: string          // Аэропорт (для трансфера)
  hotelAddress?: string     // Адрес отеля

  // Паспортные данные (для визы)
  passportData?: {
    fullName: string
    passportNumber: string
    birthDate: Date
    expiryDate: Date
  }

  // Файлы
  files?: {
    passportScan?: string   // URL файла
    photo?: string
  }

  // Статус
  status: 'new' | 'processing' | 'completed' | 'cancelled'

  // Финансы
  totalPrice: number
  isPaid: boolean

  // Заметки
  clientComment?: string
  adminComment?: string

  // Источник
  source: 'website' | 'telegram' | 'manual'

  createdAt: Date
  updatedAt: Date
}
```

---

## Article (Статья)

Статьи блога.

```typescript
interface Article {
  id: string

  slug: string              // URL-friendly

  // Контент
  titleRu: string
  titleEn: string
  contentRu: string         // Markdown
  contentEn: string
  excerptRu: string         // Краткое описание
  excerptEn: string

  // Категория
  category: 'visa' | 'documents' | 'tips' | 'news'
  tags: string[]

  // SEO
  metaTitle?: string
  metaDescription?: string

  // Изображение
  coverImage?: string

  // Публикация
  isPublished: boolean
  publishedAt?: Date

  // Статистика
  views: number
  readingTime: number       // Минуты

  createdAt: Date
  updatedAt: Date
}
```

---

## FAQ

Часто задаваемые вопросы.

```typescript
interface FAQ {
  id: string

  questionRu: string
  questionEn: string
  answerRu: string          // Markdown
  answerEn: string

  category: 'visa' | 'documents' | 'payment' | 'other'

  order: number
  isActive: boolean

  createdAt: Date
  updatedAt: Date
}
```

---

## Settings (Настройки)

Глобальные настройки сайта.

```typescript
interface Settings {
  id: string
  key: string               // Уникальный ключ
  value: string             // JSON значение
  updatedAt: Date
}
```

### Ключи настроек

```javascript
const settings = {
  // Контакты
  "contact.telegram": "@nhatrang_visa",
  "contact.whatsapp": "+84123456789",
  "contact.email": "visa@nhatrang.com",

  // Telegram бот
  "telegram.bot_token": "xxx",
  "telegram.chat_id": "xxx",

  // Комиссии по умолчанию
  "commission.default": "15",

  // Тексты
  "text.hero_title": "Виза во Вьетнам",
  "text.hero_subtitle": "Помощь с оформлением...",
}
```

---

## Связи между моделями

```
Country (1) ──────< (1) VisaRequirement
Service (1) ──────< (N) Order
```

---

## API Endpoints

### Публичные
```
GET  /api/countries              - Список стран
GET  /api/countries/:code        - Требования для страны
GET  /api/services               - Список услуг
POST /api/orders                 - Создать заявку (→ Telegram)
GET  /api/articles               - Статьи блога
GET  /api/articles/:slug         - Одна статья
GET  /api/faq                    - FAQ
```

### Админские
```
# Страны
PUT  /api/admin/countries/:code  - Обновить требования

# Услуги
GET  /api/admin/services         - Список услуг
POST /api/admin/services         - Создать услугу
PUT  /api/admin/services/:id     - Обновить услугу

# Заявки
GET  /api/admin/orders           - Список заявок
PUT  /api/admin/orders/:id       - Обновить статус

# Контент
POST /api/admin/articles         - Создать статью
PUT  /api/admin/articles/:id     - Обновить статью
POST /api/admin/faq              - Создать FAQ
PUT  /api/admin/faq/:id          - Обновить FAQ

# Настройки
GET  /api/admin/settings         - Все настройки
PUT  /api/admin/settings         - Обновить настройки
```

---

## Интеграция с Telegram

При создании заявки:

```typescript
async function sendToTelegram(order: Order) {
  const message = `
🆕 Новая заявка #${order.orderNumber}

📋 Услуга: ${order.service.nameRu}
🌍 Гражданство: ${order.citizenship}
📅 Дата въезда: ${order.entryDate}
👥 Человек: ${order.persons}

👤 Клиент: ${order.client.name}
📱 Telegram: ${order.client.telegram}
📧 Email: ${order.client.email}

💰 Сумма: $${order.totalPrice}

💬 Комментарий:
${order.clientComment || '—'}
  `

  await fetch(`https://api.telegram.org/bot${BOT_TOKEN}/sendMessage`, {
    method: 'POST',
    body: JSON.stringify({
      chat_id: CHAT_ID,
      text: message,
      parse_mode: 'HTML'
    })
  })
}
```
