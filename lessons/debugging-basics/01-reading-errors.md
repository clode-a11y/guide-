# Урок 1: Чтение ошибок

> **Время:** 20 минут
> **Цель:** Научиться понимать сообщения об ошибках

---

## Анатомия ошибки

```
Error: Cannot read properties of undefined (reading 'name')
    at UserCard (UserCard.tsx:15:23)
    at renderWithHooks (react-dom.development.js:16305)
    at mountIndeterminateComponent (react-dom.development.js:20074)
```

### Разбираем:

```
1. Тип ошибки:     Error: Cannot read properties of undefined
2. Что случилось:  (reading 'name')
3. Где:            at UserCard (UserCard.tsx:15:23)
                   ↑ функция   ↑ файл    ↑ строка:колонка
4. Stack trace:    Цепочка вызовов
```

---

## Типы ошибок JavaScript

### SyntaxError — ошибка синтаксиса:

```javascript
// Забыл закрыть скобку
const x = {
    name: "test"
// } ← забыл

// SyntaxError: Unexpected end of input
```

### TypeError — ошибка типа:

```javascript
// Вызов не-функции
const x = null;
x.toString();

// TypeError: Cannot read properties of null (reading 'toString')
```

### ReferenceError — не существует:

```javascript
console.log(undefinedVariable);

// ReferenceError: undefinedVariable is not defined
```

---

## Ошибки TypeScript

```typescript
// Неправильный тип
const price: number = "450";
// Type 'string' is not assignable to type 'number'

// Несуществующее свойство
interface User { name: string }
const user: User = { name: "Миша" };
console.log(user.age);
// Property 'age' does not exist on type 'User'
```

---

## Ошибки React

### Component ошибки:

```
Warning: Each child in a list should have a unique "key" prop.
→ Забыл добавить key в map()

Error: Objects are not valid as a React child
→ Пытаешься рендерить объект вместо строки

Error: Rendered more hooks than during the previous render
→ Хуки внутри условия или цикла
```

### Как исправить:

```jsx
// Добавить key
{items.map(item => (
    <div key={item.id}>{item.name}</div>
))}

// Рендерить строку, не объект
<p>{user.name}</p>  // ✓ строка
<p>{user}</p>       // ✗ объект

// Хуки только на верхнем уровне
const [state, setState] = useState();  // ✓ вне условий
```

---

## Ошибки Next.js

```
Error: Hydration failed because the initial UI does not match
→ Разница между сервером и клиентом

Error: You're importing a component that needs useState.
   It only works in a Client Component
→ Забыл 'use client'

Error: Cannot access [something] before initialization
→ Circular dependency
```

---

## Как читать stack trace

```
Error: Something went wrong
    at fetchData (api.ts:25:10)      ← Где произошла ошибка
    at getApartments (page.tsx:12:5) ← Кто вызвал
    at async Page (page.tsx:8:3)     ← Кто вызвал того
```

**Читай сверху вниз:** первая строка — место ошибки.

---

## Алгоритм отладки

```
1. ПРОЧИТАЙ сообщение об ошибке
2. НАЙДИ файл и строку
3. ПОСМОТРИ код в этом месте
4. ПРОВЕРЬ что переменные определены
5. ДОБАВЬ console.log если непонятно
6. ИСПРАВЬ ошибку
7. ПРОВЕРЬ что работает
```

---

## Итоги

Ты узнал:
- [x] Структуру сообщения об ошибке
- [x] Типы ошибок JavaScript
- [x] Ошибки React и Next.js
- [x] Как читать stack trace

---

➡️ [Урок 2: DevTools браузера](./02-devtools.md)
