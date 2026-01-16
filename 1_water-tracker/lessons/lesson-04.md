# Урок 4: Сохранение данных в localStorage

## Цель урока

Научиться сохранять данные в localStorage и использовать хук `useEffect` для синхронизации состояния с браузерным хранилищем.

## Проблема текущего решения

Сейчас при перезагрузке страницы все данные о выпитой воде теряются. Давайте исправим это, сохраняя данные в localStorage браузера!

## Что такое localStorage?

**localStorage** - это встроенное API браузера, которое позволяет хранить данные локально в браузере пользователя. Данные сохраняются даже после закрытия браузера.

**Основные методы:**
- `localStorage.setItem(key, value)` - сохранить данные
- `localStorage.getItem(key)` - получить данные
- `localStorage.removeItem(key)` - удалить данные

**Важно:** localStorage может хранить только строки, поэтому нужно использовать `JSON.stringify()` и `JSON.parse()`.

## Что такое useEffect?

**useEffect** - это React-хук для выполнения побочных эффектов (side effects):
- Запросы к API
- Работа с localStorage
- Подписки на события
- Таймеры

**Синтаксис:**
```javascript
useEffect(() => {
  // Код, который выполнится после рендера
}, [зависимости])
```

**Массив зависимостей:**
- `[]` - выполнится один раз при монтировании
- `[value]` - выполнится при изменении `value`
- Без массива - выполнится после каждого рендера

## Шаг 1: Импортируем useEffect

### Задача 1.1: Добавьте импорт

Откройте `src/App.jsx` и обновите импорт из React:

```javascript
import { useState, useEffect } from 'react'
```

Теперь у нас есть доступ к обоим хукам: `useState` и `useEffect`.

## Шаг 2: Загружаем данные из localStorage при запуске

### Задача 2.1: Создайте функцию для загрузки данных

Перед функцией `App`, создайте вспомогательную функцию `getInitialWaterValue`:

1. Функция должна получить данные из localStorage с ключом `'waterTracker'`
2. Если данные есть, преобразуйте строку в число с помощью `JSON.parse()`
3. Если данных нет (null), верните 0

**Структура:**
```javascript
const getInitialWaterValue = () => {
  const saved = localStorage.getItem('waterTracker')
  if (saved !== null) {
    return JSON.parse(saved)
  }
  return 0
}
```

### Задача 2.2: Используйте функцию при инициализации состояния

Измените создание состояния `totalWater`:

1. Вместо `useState(0)` используйте `useState(getInitialWaterValue())`
2. Теперь при первой загрузке приложение проверит localStorage

**Важно:** `useState` может принимать функцию, которая вычислит начальное значение.

## Шаг 3: Сохраняем данные при каждом изменении

### Задача 3.1: Создайте useEffect для сохранения

После создания состояния и констант, добавьте `useEffect`:

1. Используйте синтаксис: `useEffect(() => { ... }, [totalWater])`
2. Внутри useEffect вызовите `localStorage.setItem('waterTracker', JSON.stringify(totalWater))`
3. Массив зависимостей `[totalWater]` означает, что эффект выполнится каждый раз при изменении `totalWater`

**Структура:**
```javascript
useEffect(() => {
  // Сохраняем totalWater в localStorage
}, [totalWater])
```

**Почему JSON.stringify?**
localStorage принимает только строки, поэтому число нужно преобразовать в строку.

## Шаг 4: Проверка работы

### Задача 4.1: Тестируем сохранение

1. Откройте приложение в браузере
2. Добавьте несколько стаканов воды
3. Перезагрузите страницу (F5 или Cmd+R)
4. Данные должны сохраниться!

### Задача 4.2: Проверьте localStorage в DevTools

Откройте Developer Tools (F12) и проверьте:

1. Перейдите на вкладку **Application** (в Chrome) или **Storage** (в Firefox)
2. Слева найдите **Local Storage** → ваш домен
3. Вы должны увидеть ключ `waterTracker` со значением

## Шаг 5: Добавляем индикатор последнего обновления

Давайте покажем пользователю, когда последний раз обновлялись данные.

### Задача 5.1: Добавьте состояние для времени

Создайте новое состояние `lastUpdated`:

1. Используйте `useState(new Date().toLocaleTimeString())`
2. Это сохранит текущее время в формате HH:MM:SS

### Задача 5.2: Обновляйте время при изменении воды

Измените функции `handleAddWater` и `handleReset`:

1. После вызова `setTotalWater` добавьте вызов `setLastUpdated(new Date().toLocaleTimeString())`
2. Теперь время будет обновляться при каждом изменении

### Задача 5.3: Отобразите время обновления

В JSX, после прогресс-контейнера, добавьте:

1. Параграф с классом `last-updated`
2. Текст: `Последнее обновление: {lastUpdated}`

### Задача 5.4: Стилизуйте индикатор

В `App.css` добавьте стиль для `.last-updated`:

1. Размер шрифта: 0.8rem
2. Цвет: #999
3. Стиль шрифта: italic (курсив)
4. Верхний отступ: 1rem

## Важные концепции

### 1. useEffect с зависимостями

```javascript
// Выполнится один раз при монтировании:
useEffect(() => { ... }, [])

// Выполнится при изменении totalWater:
useEffect(() => { ... }, [totalWater])

// Выполнится после каждого рендера:
useEffect(() => { ... })
```

### 2. localStorage API

```javascript
// Сохранение (только строки!):
localStorage.setItem('key', 'value')

// Получение:
const value = localStorage.getItem('key')

// Удаление:
localStorage.removeItem('key')
```

### 3. JSON.stringify и JSON.parse

```javascript
// Преобразование в строку для сохранения:
localStorage.setItem('number', JSON.stringify(123))

// Преобразование обратно в число:
const number = JSON.parse(localStorage.getItem('number'))
```

### 4. Ленивая инициализация useState

```javascript
// ❌ Функция вызывается при каждом рендере:
const [value, setValue] = useState(expensiveFunction())

// ✅ Функция вызывается только один раз:
const [value, setValue] = useState(() => expensiveFunction())

// или передаем функцию напрямую:
const [value, setValue] = useState(expensiveFunction)
```

## Порядок выполнения

Когда компонент монтируется:
1. **Инициализация состояния**: вызывается `getInitialWaterValue()`, загружаются данные из localStorage
2. **Первый рендер**: компонент отрисовывается с начальными данными
3. **useEffect**: после рендера выполняется эффект (но в данном случае данные уже в localStorage)

Когда пользователь нажимает кнопку:
1. **Обработчик**: вызывается `handleAddWater`
2. **Обновление состояния**: `setTotalWater` изменяет значение
3. **Ре-рендер**: компонент перерисовывается с новым значением
4. **useEffect**: после рендера срабатывает эффект и сохраняет новое значение в localStorage

## Задание для самостоятельной работы

1. **Добавьте сохранение дневной цели:**
   - Создайте состояние для `dailyGoal` вместо константы
   - Сохраняйте его в localStorage с ключом `'dailyGoal'`
   - Добавьте input для изменения цели

2. **Добавьте кнопку "Очистить данные":**
   - Создайте функцию, которая вызывает `localStorage.removeItem('waterTracker')`
   - Сбрасывайте состояние в 0
   - Стилизуйте кнопку отдельно (например, серым цветом)

3. **Добавьте счетчик дней подряд:**
   - Сохраняйте в localStorage дату последнего обновления
   - Если дата сегодняшняя - увеличивайте счетчик
   - Если дата вчерашняя - продолжайте счетчик
   - Если дата старее - сбрасывайте счетчик

4. **Покажите уведомление при сохранении:**
   - Добавьте состояние `showSaved` (boolean)
   - При изменении данных устанавливайте его в `true`
   - Используйте `setTimeout` в useEffect, чтобы через 2 секунды вернуть в `false`
   - Условно рендерите маленькое сообщение "Сохранено ✓"

## Частые ошибки

### Ошибка 1: Забыли JSON.stringify

```javascript
// ❌ Неправильно - сохранит "[object Object]":
localStorage.setItem('data', { value: 123 })

// ✅ Правильно:
localStorage.setItem('data', JSON.stringify({ value: 123 }))
```

### Ошибка 2: Не проверили null

```javascript
// ❌ Неправильно - JSON.parse(null) вернет null:
const value = JSON.parse(localStorage.getItem('key'))

// ✅ Правильно - проверка на null:
const saved = localStorage.getItem('key')
const value = saved !== null ? JSON.parse(saved) : 0
```

### Ошибка 3: Бесконечный цикл в useEffect

```javascript
// ❌ Неправильно - изменяет состояние внутри эффекта с этим состоянием в зависимостях:
useEffect(() => {
  setTotalWater(totalWater + 1)
}, [totalWater])

// ✅ Правильно - только читаем и сохраняем:
useEffect(() => {
  localStorage.setItem('water', JSON.stringify(totalWater))
}, [totalWater])
```

### Ошибка 4: Забыли массив зависимостей

```javascript
// ❌ Будет сохранять при каждом рендере (неэффективно):
useEffect(() => {
  localStorage.setItem('water', JSON.stringify(totalWater))
})

// ✅ Сохраняет только при изменении totalWater:
useEffect(() => {
  localStorage.setItem('water', JSON.stringify(totalWater))
}, [totalWater])
```

## Что нового мы узнали?

- Работа с localStorage API
- Использование хука useEffect для побочных эффектов
- Преобразование данных с JSON.stringify и JSON.parse
- Ленивая инициализация useState с функцией
- Массив зависимостей в useEffect
- Порядок выполнения жизненного цикла компонента

## Что дальше?

В следующем уроке мы создадим историю записей за день - научимся работать с массивами в состоянии и рендерить списки!

---

**Предыдущий урок:** [Урок 3: Добавление стаканов воды с объемом](./lesson-03.md)
**Следующий урок:** [Урок 5: История записей](./lesson-05.md)
