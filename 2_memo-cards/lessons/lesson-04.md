# Урок 04: Коллекция карточек и навигация

## Цель урока

Создать коллекцию карточек с навигацией кнопками и клавиатурой, добавить индикатор прогресса.

---

## Теория

### Работа с массивами в React

```jsx
const cards = [{ id: 1, question: '...' }, { id: 2, question: '...' }]
const [currentIndex, setCurrentIndex] = useState(0)
const currentCard = cards[currentIndex]
```

### Функциональное обновление

Когда новое значение зависит от предыдущего, используй функциональное обновление:

```jsx
// Плохо — может быть race condition
setIndex(currentIndex + 1)

// Хорошо — всегда актуальное значение
setIndex(prev => prev + 1)
```

### useEffect для событий

```jsx
useEffect(() => {
  const handler = (e) => { /* ... */ }
  window.addEventListener('keydown', handler)
  return () => window.removeEventListener('keydown', handler)
}, [])
```

Cleanup функция (return) предотвращает утечки памяти.

---

## Пошаговый план реализации

### Шаг 1: Массив карточек

**Что нужно сделать:**
1. Замени одну карточку на массив
2. Импортируй данные из файла `data/cards.js`

**Пример:**
```jsx
import { defaultCards } from './data/cards'

function App() {
  const cards = defaultCards
  // ...
}
```

---

### Шаг 2: Состояние для индекса

**Что нужно сделать:**
1. Создай состояние currentIndex
2. Получи текущую карточку по индексу

**Пример:**
```jsx
const [currentIndex, setCurrentIndex] = useState(0)
const currentCard = cards[currentIndex]
```

---

### Шаг 3: Функции навигации

**Что нужно сделать:**
1. Создай handleNext — переход к следующей карточке
2. Создай handlePrevious — переход к предыдущей

**Пример:**
```jsx
const handleNext = () => {
  setIsFlipped(false)
  setCurrentIndex(prev => {
    if (prev < cards.length - 1) return prev + 1
    return prev
  })
}

const handlePrevious = () => {
  setIsFlipped(false)
  setCurrentIndex(prev => {
    if (prev > 0) return prev - 1
    return prev
  })
}
```

---

### Шаг 4: Индикатор прогресса

**Что нужно сделать:**
1. Добавь счётчик "Карточка X из Y"
2. Добавь визуальный прогресс-бар

**JSX:**
```jsx
<div className="progress-indicator">
  <span>Карточка {currentIndex + 1} из {cards.length}</span>
  <div className="progress-bar">
    <div
      className="progress-fill"
      style={{ width: `${((currentIndex + 1) / cards.length) * 100}%` }}
    />
  </div>
</div>
```

**CSS:**
```css
.progress-indicator {
  max-width: 500px;
  margin: 0 auto 1rem;
  text-align: center;
}

.progress-indicator span {
  color: #64748B;
  font-size: 0.9rem;
}

.progress-bar {
  height: 6px;
  background: #E2E8F0;
  border-radius: 3px;
  margin-top: 0.5rem;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #6366F1 0%, #8B5CF6 100%);
  transition: width 0.3s ease;
}
```

---

### Шаг 5: Кнопки навигации

**Что нужно сделать:**
1. Добавь кнопки "Предыдущая" и "Следующая"
2. Отключай кнопки на границах массива

**JSX:**
```jsx
<div className="navigation-buttons">
  <button
    className="nav-button"
    onClick={handlePrevious}
    disabled={currentIndex === 0}
  >
    ← Предыдущая
  </button>
  <button
    className="nav-button"
    onClick={handleNext}
    disabled={currentIndex === cards.length - 1}
  >
    Следующая →
  </button>
</div>
```

**CSS:**
```css
.navigation-buttons {
  display: flex;
  gap: 1rem;
  max-width: 500px;
  margin: 1.5rem auto 0;
}

.nav-button {
  flex: 1;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 500;
  background: #6366F1;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.nav-button:hover:not(:disabled) {
  background: #4F46E5;
}

.nav-button:disabled {
  background: #CBD5E1;
  cursor: not-allowed;
}
```

---

### Шаг 6: Управление с клавиатуры

**Что нужно сделать:**
1. Импортируй useEffect
2. Добавь обработчик клавиш

**Пример:**
```jsx
import { useState, useEffect } from 'react'

// В компоненте:
useEffect(() => {
  const handleKeyDown = (e) => {
    if (e.key === 'ArrowLeft') handlePrevious()
    if (e.key === 'ArrowRight') handleNext()
    if (e.key === ' ') {
      e.preventDefault()
      handleFlip()
    }
  }

  window.addEventListener('keydown', handleKeyDown)
  return () => window.removeEventListener('keydown', handleKeyDown)
}, [currentIndex, isFlipped])
```

**Важно:** Добавь зависимости, чтобы обработчики использовали актуальные значения.

---

### Шаг 7: Отслеживание изученных

**Что нужно сделать:**
1. Создай состояние для изученных карточек
2. Добавь функцию переключения статуса

**Пример:**
```jsx
const [learnedCards, setLearnedCards] = useState([])

const handleToggleLearned = () => {
  const cardId = currentCard.id
  if (learnedCards.includes(cardId)) {
    setLearnedCards(learnedCards.filter(id => id !== cardId))
  } else {
    setLearnedCards([...learnedCards, cardId])
  }
}

const isLearned = learnedCards.includes(currentCard.id)
```

---

### Шаг 8: Кнопка "Изучено"

**Что нужно сделать:**
1. Добавь кнопку с условным стилем
2. Меняй текст в зависимости от статуса

**JSX:**
```jsx
<button
  className={`learned-button ${isLearned ? 'learned' : ''}`}
  onClick={handleToggleLearned}
>
  {isLearned ? '✓ Изучено' : 'Отметить как изученное'}
</button>
```

**CSS:**
```css
.learned-button {
  width: 100%;
  max-width: 500px;
  margin: 1rem auto 0;
  display: block;
  padding: 0.75rem;
  font-size: 1rem;
  font-weight: 500;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  background: white;
  color: #6366F1;
  border: 2px solid #6366F1;
}

.learned-button.learned {
  background: #10B981;
  color: white;
  border-color: #10B981;
}
```

---

## Проверь себя

- [ ] Карточки переключаются кнопками
- [ ] Прогресс-бар отображает текущую позицию
- [ ] Кнопка "Предыдущая" отключена на первой карточке
- [ ] Кнопка "Следующая" отключена на последней
- [ ] Стрелки клавиатуры работают
- [ ] Пробел переворачивает карточку
- [ ] Кнопка "Изучено" меняет состояние

---

## Частые ошибки

### Выход за границы массива
Всегда проверяй границы перед изменением индекса.

### Забыли cleanup в useEffect
Без `return () => removeEventListener()` слушатели накапливаются.

### Устаревшие значения в обработчике
Добавь зависимости в useEffect или используй функциональное обновление.

---

## Что дальше

В **Уроке 05** мы добавим сохранение данных в localStorage — карточки и прогресс будут сохраняться между сессиями.
