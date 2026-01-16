# Урок 05: Сохранение в localStorage

## Цель урока

Сохранить данные приложения в браузере, чтобы карточки и прогресс не исчезали после перезагрузки.

---

## Теория

### Что такое localStorage?

localStorage — встроенное API браузера для хранения данных. Данные сохраняются даже после закрытия браузера.

### Основные методы

```javascript
localStorage.setItem('key', 'value')  // Сохранить
localStorage.getItem('key')           // Получить
localStorage.removeItem('key')        // Удалить
localStorage.clear()                  // Очистить всё
```

### Ограничение

localStorage хранит только строки. Для объектов используй JSON:

```javascript
// Сохранение
localStorage.setItem('cards', JSON.stringify(cards))

// Загрузка
const cards = JSON.parse(localStorage.getItem('cards'))
```

### Ленивая инициализация

```jsx
// Функция вызовется только один раз при первом рендере
const [cards, setCards] = useState(getInitialCards)
```

---

## Пошаговый план реализации

### Шаг 1: Функция загрузки карточек

**Что нужно сделать:**
1. Создай функцию getInitialCards вне компонента
2. Загружай данные из localStorage с обработкой ошибок

**Пример:**
```jsx
const getInitialCards = () => {
  const saved = localStorage.getItem('memoCards')
  if (saved) {
    try {
      return JSON.parse(saved)
    } catch (error) {
      console.error('Ошибка загрузки:', error)
    }
  }
  return defaultCards
}
```

---

### Шаг 2: Состояние карточек

**Что нужно сделать:**
1. Преврати cards в состояние
2. Используй функцию для инициализации

**Пример:**
```jsx
import { defaultCards } from './data/cards'

const [cards, setCards] = useState(getInitialCards)
```

---

### Шаг 3: Автосохранение карточек

**Что нужно сделать:**
1. Добавь useEffect для сохранения при изменении cards

**Пример:**
```jsx
useEffect(() => {
  localStorage.setItem('memoCards', JSON.stringify(cards))
}, [cards])
```

---

### Шаг 4: Загрузка изученных карточек

**Что нужно сделать:**
1. Создай функцию getLearnedCards
2. Обнови инициализацию learnedCards

**Пример:**
```jsx
const getLearnedCards = () => {
  const saved = localStorage.getItem('learnedCards')
  if (saved) {
    try {
      return JSON.parse(saved)
    } catch (error) {
      console.error('Ошибка загрузки:', error)
    }
  }
  return []
}

const [learnedCards, setLearnedCards] = useState(getLearnedCards)
```

---

### Шаг 5: Автосохранение изученных

**Что нужно сделать:**
1. Добавь useEffect для сохранения learnedCards

**Пример:**
```jsx
useEffect(() => {
  localStorage.setItem('learnedCards', JSON.stringify(learnedCards))
}, [learnedCards])
```

---

### Шаг 6: Сохранение индекса

**Что нужно сделать:**
1. Создай функцию getInitialIndex
2. Добавь сохранение currentIndex

**Пример:**
```jsx
const getInitialIndex = () => {
  const saved = localStorage.getItem('currentIndex')
  if (saved) {
    const index = parseInt(saved, 10)
    if (index >= 0) return index
  }
  return 0
}

const [currentIndex, setCurrentIndex] = useState(getInitialIndex)

useEffect(() => {
  localStorage.setItem('currentIndex', currentIndex.toString())
}, [currentIndex])
```

---

### Шаг 7: Блок статистики

**Что нужно сделать:**
1. Вычисли статистику
2. Добавь JSX для отображения

**Пример:**
```jsx
const totalCards = cards.length
const learnedCount = learnedCards.length
const progressPercentage = totalCards > 0
  ? Math.round((learnedCount / totalCards) * 100)
  : 0
```

**JSX:**
```jsx
<div className="statistics">
  <div className="stat-item">
    <div className="stat-value">{totalCards}</div>
    <div className="stat-label">Всего</div>
  </div>
  <div className="stat-item">
    <div className="stat-value">{learnedCount}</div>
    <div className="stat-label">Изучено</div>
  </div>
  <div className="stat-item">
    <div className="stat-value">{progressPercentage}%</div>
    <div className="stat-label">Прогресс</div>
  </div>
</div>
```

**CSS:**
```css
.statistics {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin: 2rem auto;
}

.stat-item {
  text-align: center;
}

.stat-value {
  font-size: 2rem;
  font-weight: 700;
  color: #6366F1;
}

.stat-label {
  font-size: 0.9rem;
  color: #64748B;
}
```

---

### Шаг 8: Кнопка сброса

**Что нужно сделать:**
1. Создай функцию handleReset с подтверждением
2. Добавь кнопку

**Пример:**
```jsx
const handleReset = () => {
  if (window.confirm('Сбросить все данные?')) {
    localStorage.clear()
    window.location.reload()
  }
}
```

**JSX:**
```jsx
<button className="reset-button" onClick={handleReset}>
  Сбросить данные
</button>
```

**CSS:**
```css
.reset-button {
  display: block;
  margin: 1rem auto;
  padding: 0.5rem 1rem;
  background: #EF4444;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.reset-button:hover {
  background: #DC2626;
}
```

---

## Проверь себя

- [ ] После перезагрузки открывается та же карточка
- [ ] Изученные карточки сохраняются
- [ ] Статистика отображается корректно
- [ ] В DevTools → Application → Local Storage видны данные
- [ ] Кнопка сброса очищает данные

---

## Частые ошибки

### Сохранение объекта без stringify
```jsx
// Неправильно — сохранится "[object Object]"
localStorage.setItem('cards', cards)

// Правильно
localStorage.setItem('cards', JSON.stringify(cards))
```

### Парсинг без try-catch
```jsx
// Неправильно — может упасть при невалидном JSON
const data = JSON.parse(localStorage.getItem('key'))

// Правильно — обрабатываем ошибку
try {
  const data = JSON.parse(localStorage.getItem('key'))
} catch (e) {
  return defaultValue
}
```

### Вызов функции при инициализации
```jsx
// Неправильно — функция вызывается при каждом рендере
useState(getInitialCards())

// Правильно — функция вызовется один раз
useState(getInitialCards)
```

---

## Что дальше

В **Уроке 06** мы разобьём приложение на отдельные компоненты и научимся передавать данные через props.
