# Урок 08: Режим обучения

## Цель урока

Создать режим обучения с системой оценки знаний и алгоритмом интервального повторения.

---

## Теория

### Интервальное повторение

Метод обучения, где интервалы между повторениями увеличиваются с каждым успехом:

```
1-й правильный → через 1 день
2-й правильный → через 3 дня
3-й правильный → через 7 дней
Ошибка → через 1 час
```

### Структура статистики карточки

```javascript
stats: {
  correctCount: 0,      // правильных ответов
  incorrectCount: 0,    // ошибок
  lastReviewed: null,   // когда повторяли
  nextReview: null      // когда повторять
}
```

### Фильтры карточек

| Режим | Условие |
|-------|---------|
| Новые | `correctCount === 0 && incorrectCount === 0` |
| Сложные | `successRate < 50%` |
| Повторение | `nextReview <= Date.now()` |

---

## Пошаговый план реализации

### Шаг 1: Расширяем модель карточки

**Что нужно сделать:**
1. Добавь поле `stats` к каждой карточке в `data/cards.js`
2. Обнови `getInitialCards` для миграции старых карточек

**Пример:**
```javascript
// В data/cards.js
export const defaultCards = [
  {
    id: 1,
    question: 'Что такое React?',
    answer: 'JavaScript-библиотека для UI',
    stats: {
      correctCount: 0,
      incorrectCount: 0,
      lastReviewed: null,
      nextReview: null
    }
  },
  // ...
]

// В App.jsx - миграция
const getInitialCards = () => {
  const saved = localStorage.getItem('memoCards')
  if (saved) {
    try {
      const cards = JSON.parse(saved)
      return cards.map(card => ({
        ...card,
        stats: card.stats || {
          correctCount: 0,
          incorrectCount: 0,
          lastReviewed: null,
          nextReview: null
        }
      }))
    } catch (error) {
      console.error('Ошибка загрузки:', error)
    }
  }
  return defaultCards
}
```

---

### Шаг 2: Состояния для режима обучения

**Что нужно сделать:**
1. Добавь три состояния в App.jsx

**Пример:**
```jsx
const [studyMode, setStudyMode] = useState(false)
const [studyDeck, setStudyDeck] = useState([])
const [studyIndex, setStudyIndex] = useState(0)
```

---

### Шаг 3: Алгоритм расчёта интервала

**Что нужно сделать:**
1. Создай функцию `calculateNextReview`

**Пример:**
```javascript
const calculateNextReview = (stats, isCorrect) => {
  const oneDay = 24 * 60 * 60 * 1000
  const oneHour = 60 * 60 * 1000

  if (!isCorrect) {
    return Date.now() + oneHour
  }

  const intervals = [oneDay, 3 * oneDay, 7 * oneDay, 14 * oneDay, 30 * oneDay]
  const level = Math.min(stats.correctCount, intervals.length - 1)
  return Date.now() + intervals[level]
}
```

---

### Шаг 4: Функция запуска обучения

**Что нужно сделать:**
1. Создай функцию `startStudyMode` с фильтрами

**Пример:**
```javascript
const startStudyMode = (filterType) => {
  let deck = []

  switch (filterType) {
    case 'new':
      deck = cards.filter(c =>
        c.stats.correctCount === 0 && c.stats.incorrectCount === 0
      )
      break
    case 'difficult':
      deck = cards.filter(c => {
        const total = c.stats.correctCount + c.stats.incorrectCount
        if (total === 0) return false
        return c.stats.correctCount / total < 0.5
      })
      break
    case 'review':
      deck = cards.filter(c =>
        c.stats.nextReview && c.stats.nextReview <= Date.now()
      )
      break
    default:
      deck = [...cards]
  }

  // Перемешиваем
  deck.sort(() => Math.random() - 0.5)

  if (deck.length === 0) {
    alert('Нет карточек для этого режима')
    return
  }

  setStudyDeck(deck)
  setStudyIndex(0)
  setStudyMode(true)
}
```

---

### Шаг 5: Функция обработки ответа

**Что нужно сделать:**
1. Создай функцию `handleAnswer`

**Пример:**
```javascript
const handleAnswer = (isCorrect) => {
  const currentCard = studyDeck[studyIndex]
  const now = Date.now()

  // Обновляем статистику
  setCards(cards.map(card => {
    if (card.id === currentCard.id) {
      const newStats = {
        ...card.stats,
        correctCount: card.stats.correctCount + (isCorrect ? 1 : 0),
        incorrectCount: card.stats.incorrectCount + (isCorrect ? 0 : 1),
        lastReviewed: now,
        nextReview: calculateNextReview(card.stats, isCorrect)
      }
      return { ...card, stats: newStats }
    }
    return card
  }))

  // Переходим к следующей карточке
  if (studyIndex < studyDeck.length - 1) {
    setStudyIndex(studyIndex + 1)
  } else {
    alert(`Сессия завершена! Изучено: ${studyDeck.length} карточек`)
    setStudyMode(false)
  }
}
```

---

### Шаг 6: Компонент StudyCard

**Что нужно сделать:**
1. Создай `components/StudyCard.jsx`

**Пример:**
```jsx
import { useState } from 'react'
import './StudyCard.css'

function StudyCard({ card, onAnswer, currentIndex, total }) {
  const [showAnswer, setShowAnswer] = useState(false)

  const handleAnswer = (isCorrect) => {
    onAnswer(isCorrect)
    setShowAnswer(false)
  }

  return (
    <div className="study-card-container">
      <div className="study-progress">{currentIndex + 1} / {total}</div>

      <div className="study-card">
        {!showAnswer ? (
          <>
            <h3>Вопрос:</h3>
            <p>{card.question}</p>
            <button
              className="show-answer-btn"
              onClick={() => setShowAnswer(true)}
            >
              Показать ответ
            </button>
          </>
        ) : (
          <>
            <h3>Ответ:</h3>
            <p>{card.answer}</p>
            <div className="answer-buttons">
              <button
                className="answer-btn incorrect"
                onClick={() => handleAnswer(false)}
              >
                ❌ Не знаю
              </button>
              <button
                className="answer-btn correct"
                onClick={() => handleAnswer(true)}
              >
                ✓ Знаю
              </button>
            </div>
          </>
        )}
      </div>

      <div className="card-stats-info">
        <span>Правильных: {card.stats.correctCount}</span>
        <span>Ошибок: {card.stats.incorrectCount}</span>
      </div>
    </div>
  )
}

export default StudyCard
```

**CSS (StudyCard.css):**
```css
.study-card-container {
  max-width: 600px;
  margin: 2rem auto;
}

.study-progress {
  text-align: center;
  color: #64748B;
  font-size: 1.2rem;
  margin-bottom: 1rem;
}

.study-card {
  background: white;
  border-radius: 16px;
  padding: 3rem 2rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  min-height: 300px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.study-card h3 {
  color: #6366F1;
  margin-bottom: 1rem;
}

.study-card p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.show-answer-btn {
  padding: 1rem 2rem;
  background: #6366F1;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
}

.show-answer-btn:hover {
  background: #4F46E5;
  transform: translateY(-2px);
}

.answer-buttons {
  display: flex;
  gap: 1rem;
}

.answer-btn {
  padding: 1rem 2rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  color: white;
  cursor: pointer;
  transition: all 0.3s;
}

.answer-btn.correct {
  background: #10B981;
}

.answer-btn.correct:hover {
  background: #059669;
  transform: scale(1.05);
}

.answer-btn.incorrect {
  background: #EF4444;
}

.answer-btn.incorrect:hover {
  background: #DC2626;
  transform: scale(1.05);
}

.card-stats-info {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-top: 1rem;
  color: #64748B;
  font-size: 0.9rem;
}
```

---

### Шаг 7: Селектор режимов

**Что нужно сделать:**
1. Создай `components/StudyModeSelector.jsx`

**Пример:**
```jsx
import './StudyModeSelector.css'

function StudyModeSelector({ onSelectMode, cardsStats }) {
  const modes = [
    { id: 'all', title: 'Все карточки', icon: '📚', count: cardsStats.total },
    { id: 'new', title: 'Новые', icon: '🆕', count: cardsStats.new },
    { id: 'difficult', title: 'Сложные', icon: '🔥', count: cardsStats.difficult },
    { id: 'review', title: 'Повторение', icon: '🔄', count: cardsStats.review }
  ]

  return (
    <div className="study-mode-selector">
      <h2>Выберите режим обучения</h2>
      <div className="mode-grid">
        {modes.map(mode => (
          <button
            key={mode.id}
            className="mode-card"
            onClick={() => onSelectMode(mode.id)}
            disabled={mode.count === 0}
          >
            <span className="mode-icon">{mode.icon}</span>
            <span className="mode-title">{mode.title}</span>
            <span className="mode-count">{mode.count} карточек</span>
          </button>
        ))}
      </div>
    </div>
  )
}

export default StudyModeSelector
```

**CSS (StudyModeSelector.css):**
```css
.study-mode-selector {
  max-width: 900px;
  margin: 2rem auto;
  padding: 2rem;
}

.study-mode-selector h2 {
  text-align: center;
  margin-bottom: 2rem;
  color: #1E293B;
}

.mode-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.mode-card {
  background: white;
  border: 2px solid #E2E8F0;
  border-radius: 12px;
  padding: 2rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.mode-card:hover:not(:disabled) {
  border-color: #6366F1;
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.2);
}

.mode-card:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.mode-icon {
  font-size: 3rem;
}

.mode-title {
  font-weight: 600;
  color: #1E293B;
}

.mode-count {
  color: #6366F1;
  font-weight: 500;
}
```

---

### Шаг 8: Интеграция в App.jsx

**Что нужно сделать:**
1. Добавь вычисление статистики и условный рендеринг

**Пример:**
```jsx
import StudyCard from './components/StudyCard'
import StudyModeSelector from './components/StudyModeSelector'

// Добавь состояние
const [showStudySelector, setShowStudySelector] = useState(false)

// Вычисли статистику перед return
const now = Date.now()
const cardsStats = {
  total: cards.length,
  new: cards.filter(c => c.stats.correctCount === 0 && c.stats.incorrectCount === 0).length,
  difficult: cards.filter(c => {
    const total = c.stats.correctCount + c.stats.incorrectCount
    return total > 0 && c.stats.correctCount / total < 0.5
  }).length,
  review: cards.filter(c => c.stats.nextReview && c.stats.nextReview <= now).length
}

// В JSX:
{!studyMode ? (
  <>
    <button
      className="study-mode-button"
      onClick={() => setShowStudySelector(!showStudySelector)}
    >
      🎓 {showStudySelector ? 'Отмена' : 'Начать обучение'}
    </button>

    {showStudySelector ? (
      <StudyModeSelector
        onSelectMode={(mode) => {
          startStudyMode(mode)
          setShowStudySelector(false)
        }}
        cardsStats={cardsStats}
      />
    ) : (
      // Обычный режим: Statistics, FlashCard и т.д.
    )}
  </>
) : (
  <>
    <button
      className="exit-study-btn"
      onClick={() => setStudyMode(false)}
    >
      ← Выйти
    </button>

    <StudyCard
      card={studyDeck[studyIndex]}
      onAnswer={handleAnswer}
      currentIndex={studyIndex}
      total={studyDeck.length}
    />
  </>
)}
```

---

## Проверь себя

- [ ] Кнопка "Начать обучение" показывает селектор режимов
- [ ] Каждый режим показывает количество карточек
- [ ] Режимы с 0 карточек недоступны
- [ ] StudyCard показывает вопрос, затем ответ
- [ ] Кнопки "Знаю" / "Не знаю" обновляют статистику
- [ ] После всех карточек — сообщение о завершении
- [ ] Статистика сохраняется в localStorage

---

## Частые ошибки

### Не сбрасывается showAnswer
```jsx
// Неправильно — следующая карточка сразу с ответом
const handleAnswer = (isCorrect) => {
  onAnswer(isCorrect)
}

// Правильно
const handleAnswer = (isCorrect) => {
  onAnswer(isCorrect)
  setShowAnswer(false)
}
```

### Деление на ноль
```jsx
// Неправильно — может быть NaN
const rate = correct / (correct + incorrect)

// Правильно
const total = correct + incorrect
if (total === 0) return false
const rate = correct / total
```

### Обновляем studyDeck вместо cards
```jsx
// Неправильно — cards не обновятся
setStudyDeck(studyDeck.map(...))

// Правильно — обновляем основной массив
setCards(cards.map(...))
```

### Выход за границы массива
```jsx
// Неправильно — ошибка на последней карточке
setStudyIndex(studyIndex + 1)

// Правильно
if (studyIndex < studyDeck.length - 1) {
  setStudyIndex(studyIndex + 1)
} else {
  finishStudySession()
}
```

---

## Что дальше

В **Уроке 09** мы сделаем приложение адаптивным для мобильных устройств и добавим тёмную тему.
