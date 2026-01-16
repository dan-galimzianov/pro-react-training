# Урок 05: AbortController и Race Condition

## Цель урока

Понять проблему Race Condition и научиться решать её с помощью AbortController. После урока приложение будет корректно обрабатывать любую последовательность запросов.

---

## Теория

### Проблема: Race Condition (гонка состояний)

Даже с debounce у нас есть серьёзная проблема. Представь ситуацию:

```
Время:  0мс     100мс    200мс    800мс    1200мс
        │        │        │        │        │
        ▼        ▼        ▼        ▼        ▼
Ввод:   "Том"             "Круз"
        │                 │
        └─ Запрос A ──────┴─ Запрос B ─────┐
                                           │
                          Ответ B ─────────┤ (сервер ответил быстро)
                                           │
        Ответ A ───────────────────────────┘ (сервер тормозил)
```

**Что произойдёт:**
1. Пользователь ввёл "Том" → ушёл запрос A
2. Пользователь исправил на "Круз" → ушёл запрос B
3. Запрос B вернулся первым → показали "Круз" ✓
4. Запрос A вернулся позже → **перезаписали результаты на "Том"** ✗

Пользователь видит результаты для "Том", хотя в поле написано "Круз"!

### Почему ответы приходят не по порядку?

Сеть непредсказуема:
- Разная нагрузка на сервер в момент запроса
- Разные маршруты сетевых пакетов
- Случайные задержки на промежуточных узлах
- Кэширование на разных уровнях

### Решение: AbortController

**AbortController** — это Web API для отмены асинхронных операций. Он решает две проблемы сразу:

1. **Экономит ресурсы** — отменённый запрос не нагружает сеть и сервер
2. **Предотвращает Race Condition** — старые запросы не могут перезаписать новые данные

### Как работает AbortController?

```jsx
// 1. Создаём контроллер
const controller = new AbortController()

// 2. Передаём signal в fetch
fetch(url, { signal: controller.signal })

// 3. Когда нужно отменить
controller.abort()
```

После вызова `abort()`:
- Запрос прерывается
- fetch возвращает rejected Promise с ошибкой `AbortError`
- Браузер освобождает сетевое соединение

### AbortController + useEffect = защита от Race Condition

Ключевая идея: **отменять предыдущий запрос при каждом новом**.

```jsx
useEffect(() => {
  const controller = new AbortController()

  fetch(url, { signal: controller.signal })
    .then(/* обработка */)

  // Cleanup вызывается ПЕРЕД следующим эффектом
  return () => controller.abort()
}, [dependency])
```

**Как это решает Race Condition:**
1. Пользователь ввёл "Том" → эффект запустился → запрос A
2. Пользователь ввёл "Круз" → cleanup отменил запрос A → новый эффект → запрос B
3. Запрос A отменён, его ответ никогда не придёт
4. Только запрос B вернёт данные

---

## Пошаговый план реализации

### Шаг 1: Создание AbortController в useEffect

**Что нужно сделать:**
1. Найди useEffect, который выполняет fetch
2. В начале эффекта создай экземпляр AbortController

**Пример:**
```jsx
useEffect(() => {
  const controller = new AbortController()

  // ... остальной код
}, [debouncedQuery])
```

---

### Шаг 2: Передача signal в fetch

**Что нужно сделать:**
1. Добавь второй аргумент в fetch — объект с опциями
2. Передай `signal` из контроллера

**До:**
```jsx
fetch(url)
```

**После:**
```jsx
fetch(url, { signal: controller.signal })
```

---

### Шаг 3: Отмена в функции очистки

**Что нужно сделать:**
1. Верни функцию очистки из useEffect
2. В этой функции вызови `controller.abort()`

**Пример:**
```jsx
useEffect(() => {
  const controller = new AbortController()

  fetch(url, { signal: controller.signal })
    .then(/* ... */)

  return () => {
    controller.abort()
  }
}, [debouncedQuery])
```

**Когда вызывается cleanup:**
- Перед следующим запуском эффекта (зависимость изменилась)
- При размонтировании компонента

---

### Шаг 4: Обработка AbortError

**Проблема:** при отмене fetch выбрасывает ошибку. Если не обработать её отдельно, пользователь увидит "ложную" ошибку.

**Что нужно сделать:**
1. В блоке catch проверь тип ошибки
2. Если `AbortError` — игнорируй (это ожидаемое поведение)
3. Другие ошибки — обрабатывай как обычно

**Пример с .then()/.catch():**
```jsx
fetch(url, { signal: controller.signal })
  .then(res => res.json())
  .then(data => setActors(data))
  .catch(err => {
    if (err.name === 'AbortError') {
      return // Запрос отменён — это нормально
    }
    setError('Не удалось загрузить данные')
  })
```

**Пример с async/await:**
```jsx
try {
  const response = await fetch(url, { signal: controller.signal })
  const data = await response.json()
  setActors(data)
} catch (err) {
  if (err.name === 'AbortError') {
    return
  }
  setError('Ошибка загрузки')
}
```

---

### Шаг 5: Дополнительная защита флагом

AbortController решает проблему в 99% случаев. Но для полной надёжности добавим флаг — на случай если между `abort()` и фактической отменой успеет проскочить ответ.

**Что нужно сделать:**
1. Добавь переменную-флаг `ignore`
2. В cleanup установи `ignore = true`
3. Перед обновлением состояния проверяй флаг

**Пример:**
```jsx
useEffect(() => {
  let ignore = false
  const controller = new AbortController()

  fetch(url, { signal: controller.signal })
    .then(res => res.json())
    .then(data => {
      if (!ignore) {
        setActors(data)
      }
    })
    .catch(err => {
      if (err.name === 'AbortError') return
      if (!ignore) {
        setError('Ошибка')
      }
    })

  return () => {
    ignore = true
    controller.abort()
  }
}, [debouncedQuery])
```

---

### Шаг 6: Полная реализация useEffect

Соберём всё вместе с обработкой loading и error.

**Что нужно сделать:**
1. Объедини все предыдущие шаги
2. Добавь управление состоянием загрузки
3. Обработай случай пустого запроса

**Структура:**
```jsx
useEffect(() => {
  let ignore = false
  const controller = new AbortController()

  const fetchActors = async () => {
    // Проверка на пустой запрос
    if (!debouncedQuery.trim()) {
      setActors([])
      return
    }

    try {
      setIsLoading(true)
      setError(null)

      const response = await fetch(
        `http://localhost:3001/actors?q=${debouncedQuery}`,
        { signal: controller.signal }
      )
      const data = await response.json()

      if (!ignore) {
        setActors(data)
      }
    } catch (err) {
      if (err.name === 'AbortError') return

      if (!ignore) {
        setError('Не удалось загрузить данные')
      }
    } finally {
      if (!ignore) {
        setIsLoading(false)
      }
    }
  }

  fetchActors()

  return () => {
    ignore = true
    controller.abort()
  }
}, [debouncedQuery])
```

---

### Шаг 7: Проверка работы в DevTools

**Что нужно сделать:**
1. Открой вкладку Network в DevTools браузера
2. Добавь задержку в JSON Server: `--delay 1000`
3. Быстро меняй поисковый запрос

**Что ты должен увидеть:**
- Запросы появляются в списке
- При новом вводе предыдущие запросы получают статус `(canceled)`
- Только последний запрос завершается успешно

---

### Шаг 8: Вынесение в кастомный хук

**Что нужно сделать:**
1. Создай файл `src/hooks/useActorsSearch.js`
2. Перенеси всю логику поиска

**Структура хука:**
```jsx
function useActorsSearch(query) {
  const [actors, setActors] = useState([])
  const [isLoading, setIsLoading] = useState(false)
  const [error, setError] = useState(null)

  const debouncedQuery = useDebounce(query, 300)

  useEffect(() => {
    // Вся логика из шага 6
  }, [debouncedQuery])

  return { actors, isLoading, error }
}
```

**Использование в App:**
```jsx
function App() {
  const [searchQuery, setSearchQuery] = useState('')
  const { actors, isLoading, error } = useActorsSearch(searchQuery)

  // JSX
}
```

---

## Проверь себя

После выполнения всех шагов:

- [ ] AbortController создаётся в каждом эффекте
- [ ] Signal передаётся в fetch
- [ ] Запрос отменяется в функции очистки
- [ ] AbortError обрабатывается отдельно
- [ ] Добавлен флаг `ignore` для дополнительной защиты
- [ ] В Network видно отменённые запросы

---

## Визуализация решения

**Без AbortController:**
```
Запрос A ────────────────────────► Ответ A → setActors(A) 😱
Запрос B ──────► Ответ B → setActors(B)
```

**С AbortController:**
```
Запрос A ────✗ (отменён)
Запрос B ──────► Ответ B → setActors(B) ✓
```

---

## Частые ошибки

### TypeError: Failed to fetch
Это может быть замаскированный AbortError. Проверь обработку ошибок.

### Состояние обновляется после отмены
Добавь проверку флага `ignore` перед каждым `setState`.

### Запросы не отменяются
Убедись, что создаёшь **новый** контроллер в каждом эффекте, а не переиспользуешь один.

### isLoading застревает в true
При отмене не обновляй `isLoading` — следующий эффект уже установил его в `true`.

---

## Debounce + AbortController = полная защита

Они работают вместе, каждый делает своё:

| Техника | Что делает | Пример |
|---------|------------|--------|
| **Debounce** | Уменьшает количество запросов | 10 нажатий → 1 запрос |
| **AbortController** | Отменяет устаревшие запросы | 2 запроса → 1 ответ |

**Без debounce:** 10 запросов отправлено, 9 отменено = лишний трафик
**С debounce + AbortController:** 1-2 запроса = минимум ресурсов

---

## Что дальше

В **Уроке 06** мы узнаем, что AbortController работает не только с fetch — его можно использовать с любыми асинхронными операциями: базами данных, таймерами, event listeners и собственными функциями.
