# Урок 06: AbortController — универсальный инструмент отмены

## Цель урока

Понять, что AbortController — это не только про fetch. Научиться использовать его для отмены любых асинхронных операций: работы с базами данных, таймеров, event listeners и собственных функций.

---

## Теория

### AbortController — это паттерн, а не только API для fetch

В прошлом уроке мы использовали AbortController с fetch. Но это лишь один из многих сценариев.

**AbortController — это универсальный механизм:**
- `AbortController` — объект, который может "отправить сигнал отмены"
- `AbortSignal` — сигнал, который можно передать в любую функцию
- Любой код может подписаться на этот сигнал и отреагировать на отмену

### Где ещё работает AbortController?

| API | Поддержка signal |
|-----|-----------------|
| `fetch()` | ✓ Встроено |
| `addEventListener()` | ✓ Встроено |
| `setTimeout()` / `setInterval()` | Можно реализовать |
| IndexedDB | Можно реализовать |
| WebSocket | Можно реализовать |
| Любая своя async-функция | Можно реализовать |

### Зачем это нужно?

1. **Единый паттерн** — один подход для всех асинхронных операций
2. **Композиция** — один signal может отменить несколько операций
3. **Интеграция с React** — cleanup в useEffect работает одинаково для всего

---

## Пошаговый план реализации

### Шаг 1: AbortController с addEventListener

Браузерный `addEventListener` нативно поддерживает signal.

**Проблема без signal:**
```jsx
useEffect(() => {
  const handleResize = () => console.log('resize')
  window.addEventListener('resize', handleResize)

  return () => {
    window.removeEventListener('resize', handleResize) // Нужно хранить ссылку!
  }
}, [])
```

**С AbortController:**
```jsx
useEffect(() => {
  const controller = new AbortController()

  window.addEventListener('resize', () => {
    console.log('resize')
  }, { signal: controller.signal })

  return () => controller.abort() // Автоматически удалит listener
}, [])
```

**Преимущества:**
- Не нужно хранить ссылку на функцию
- Можно использовать анонимные функции
- Один `abort()` удалит все listeners с этим signal

**Что нужно сделать:**
1. Попробуй добавить отслеживание resize окна в приложении
2. Используй AbortController вместо removeEventListener

---

### Шаг 2: Несколько listeners — один signal

Один AbortController может управлять несколькими подписками.

**Пример:**
```jsx
useEffect(() => {
  const controller = new AbortController()
  const { signal } = controller

  window.addEventListener('resize', handleResize, { signal })
  window.addEventListener('scroll', handleScroll, { signal })
  document.addEventListener('keydown', handleKeydown, { signal })

  return () => controller.abort() // Удалит ВСЕ три listener'а
}, [])
```

**Что нужно сделать:**
1. Добавь несколько event listeners в одном useEffect
2. Отмени их все одним вызовом abort()

---

### Шаг 3: AbortController с setTimeout

setTimeout не поддерживает signal напрямую, но мы можем создать обёртку.

**Проблема:**
```jsx
useEffect(() => {
  const timerId = setTimeout(() => {
    // Этот код может выполниться после размонтирования!
    setData(newData)
  }, 5000)

  return () => clearTimeout(timerId)
}, [])
```

**Решение с signal:**
```jsx
function delay(ms, signal) {
  return new Promise((resolve, reject) => {
    const timerId = setTimeout(resolve, ms)

    signal?.addEventListener('abort', () => {
      clearTimeout(timerId)
      reject(new DOMException('Aborted', 'AbortError'))
    })
  })
}
```

**Использование:**
```jsx
useEffect(() => {
  const controller = new AbortController()

  delay(5000, controller.signal)
    .then(() => setData(newData))
    .catch(err => {
      if (err.name === 'AbortError') return
      // Обработка других ошибок
    })

  return () => controller.abort()
}, [])
```

**Что нужно сделать:**
1. Создай функцию `delay(ms, signal)` в файле `src/utils/delay.js`
2. Используй её вместо setTimeout в useEffect

---

### Шаг 4: Создание отменяемой функции

Любую async-функцию можно сделать отменяемой, если передать в неё signal.

**Структура отменяемой функции:**
```jsx
async function myAsyncOperation(params, signal) {
  // 1. Проверка в начале
  if (signal?.aborted) {
    throw new DOMException('Aborted', 'AbortError')
  }

  // 2. Подписка на отмену
  signal?.addEventListener('abort', () => {
    // Очистка ресурсов при отмене
  })

  // 3. Проверки в процессе выполнения
  const result = await someOperation()

  if (signal?.aborted) {
    throw new DOMException('Aborted', 'AbortError')
  }

  return result
}
```

**Что нужно сделать:**
1. Изучи структуру отменяемой функции
2. Подумай, где в твоём коде можно применить этот паттерн

---

### Шаг 5: Пример — отменяемая работа с IndexedDB

IndexedDB не поддерживает signal, но мы можем добавить эту логику сами.

**Пример функции поиска в IndexedDB:**
```jsx
async function searchInDB(query, signal) {
  // Проверка на отмену перед началом
  if (signal?.aborted) {
    throw new DOMException('Aborted', 'AbortError')
  }

  return new Promise((resolve, reject) => {
    const request = indexedDB.open('myDB')

    // Подписка на отмену
    signal?.addEventListener('abort', () => {
      // IndexedDB транзакции нельзя отменить,
      // но можно проигнорировать результат
      reject(new DOMException('Aborted', 'AbortError'))
    })

    request.onsuccess = (event) => {
      // Проверка перед использованием результата
      if (signal?.aborted) {
        reject(new DOMException('Aborted', 'AbortError'))
        return
      }

      const db = event.target.result
      // ... работа с базой
      resolve(results)
    }

    request.onerror = () => reject(request.error)
  })
}
```

**Использование в React:**
```jsx
useEffect(() => {
  const controller = new AbortController()

  searchInDB(query, controller.signal)
    .then(results => setData(results))
    .catch(err => {
      if (err.name === 'AbortError') return
      setError(err.message)
    })

  return () => controller.abort()
}, [query])
```

---

### Шаг 6: Комбинация fetch + собственные операции

Реальные сценарии часто комбинируют несколько операций.

**Пример: загрузка данных + обработка:**
```jsx
async function fetchAndProcess(url, signal) {
  // Этап 1: Загрузка (fetch сам поддерживает signal)
  const response = await fetch(url, { signal })
  const data = await response.json()

  // Проверка между этапами
  if (signal?.aborted) {
    throw new DOMException('Aborted', 'AbortError')
  }

  // Этап 2: Тяжёлая обработка
  const processed = await heavyProcessing(data, signal)

  return processed
}

async function heavyProcessing(data, signal) {
  const results = []

  for (const item of data) {
    // Проверка на каждой итерации
    if (signal?.aborted) {
      throw new DOMException('Aborted', 'AbortError')
    }

    results.push(await processItem(item))
  }

  return results
}
```

**Что нужно сделать:**
1. Подумай, есть ли в твоём приложении тяжёлые операции после fetch
2. Добавь проверки signal в эти операции

---

### Шаг 7: Хелпер для проверки отмены

Чтобы не писать одинаковый код, создай хелпер.

**Что нужно сделать:**
1. Создай файл `src/utils/abort.js`
2. Добавь вспомогательные функции

**Пример хелперов:**
```jsx
// Проверка и выброс ошибки
export function throwIfAborted(signal) {
  if (signal?.aborted) {
    throw new DOMException('Aborted', 'AbortError')
  }
}

// Проверка без выброса
export function isAborted(signal) {
  return signal?.aborted === true
}

// Создание AbortError
export function createAbortError(message = 'Aborted') {
  return new DOMException(message, 'AbortError')
}
```

**Использование:**
```jsx
import { throwIfAborted } from './utils/abort'

async function myOperation(signal) {
  throwIfAborted(signal)
  const data = await fetch(url, { signal })
  throwIfAborted(signal)
  return process(data)
}
```

---

### Шаг 8: AbortController.timeout() — автоматическая отмена по времени

Современные браузеры поддерживают статический метод для создания signal с таймаутом.

**Пример:**
```jsx
// Отменить через 5 секунд
const signal = AbortSignal.timeout(5000)

fetch(url, { signal })
  .then(res => res.json())
  .catch(err => {
    if (err.name === 'TimeoutError') {
      console.log('Запрос превысил таймаут')
    }
  })
```

**Комбинация с ручной отменой:**
```jsx
// Отменить по кнопке ИЛИ через 10 секунд
const controller = new AbortController()
const timeoutSignal = AbortSignal.timeout(10000)

const combinedSignal = AbortSignal.any([
  controller.signal,
  timeoutSignal
])

fetch(url, { signal: combinedSignal })

// Пользователь нажал "Отмена"
controller.abort()
```

**Что нужно сделать:**
1. Добавь таймаут для запросов в приложении
2. Покажи пользователю сообщение, если запрос слишком долгий

---

## Проверь себя

После выполнения всех шагов:

- [ ] Понимаешь, что AbortController — универсальный паттерн
- [ ] Умеешь использовать signal с addEventListener
- [ ] Можешь создать отменяемую обёртку для setTimeout
- [ ] Понимаешь структуру отменяемой async-функции
- [ ] Знаешь про AbortSignal.timeout() и AbortSignal.any()

---

## Итоговая архитектура приложения

После всех уроков структура проекта:

```
find-actors/
├── db.json
├── package.json
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   ├── api/
│   │   └── actors.js          # API с поддержкой signal
│   ├── components/
│   │   ├── SearchInput.jsx
│   │   ├── ActorsList.jsx
│   │   └── ActorCard.jsx
│   ├── hooks/
│   │   ├── useDebounce.js
│   │   └── useActorsSearch.js # Хук с AbortController
│   └── utils/
│       ├── delay.js           # Отменяемый setTimeout
│       └── abort.js           # Хелперы для работы с signal
```

---

## Резюме тренажёра

Ты изучил полный цикл работы с асинхронными данными в React:

| Урок | Тема | Проблема → Решение |
|------|------|-------------------|
| 01 | JSON Server | Нет бэкенда → Фейковый API |
| 02 | Controlled Components | React не знает о вводе → Состояние |
| 03 | useEffect + fetch | Запросы при рендере → Эффекты |
| 04 | Debounce | Слишком много запросов → Задержка |
| 05 | AbortController + Race Condition | Устаревшие данные → Отмена |
| 06 | Универсальный AbortController | Только fetch → Любые операции |

---

## Что дальше?

**Для углубления знаний:**
- Изучи библиотеку TanStack Query (React Query) — она решает все эти проблемы "из коробки"
- Посмотри на SWR от Vercel — альтернативный подход
- Попробуй добавить кэширование результатов

**Для расширения приложения:**
- Добавь страницу с детальной информацией об актёре
- Реализуй фильтрацию по жанрам фильмов
- Добавь пагинацию результатов
- Сохраняй историю поиска в localStorage
