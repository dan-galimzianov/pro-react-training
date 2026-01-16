# Урок 06: Компонентная архитектура

## Цель урока

Разбить монолитный App.jsx на переиспользуемые компоненты и научиться передавать данные через props.

---

## Теория

### Зачем разбивать на компоненты?

| Монолит | Компоненты |
|---------|------------|
| Файл на 500+ строк | Маленькие файлы |
| Сложно переиспользовать | Легко переиспользовать |
| Сложно тестировать | Легко тестировать |
| Трудно читать | Понятная структура |

### Smart vs Dumb компоненты

**Smart (умные):**
- Содержат логику и состояние
- Пример: App

**Dumb (глупые):**
- Только отображение
- Получают всё через props
- Пример: FlashCard, ProgressBar

### Передача данных

```jsx
// Родитель передаёт данные
<Child name="React" onClick={handleClick} />

// Ребёнок получает через props
function Child({ name, onClick }) {
  return <button onClick={onClick}>{name}</button>
}
```

---

## Пошаговый план реализации

### Шаг 1: Структура папок

**Что нужно сделать:**
1. Создай папку `src/components`
2. Каждый компонент — отдельный файл

**Структура:**
```
src/
├── components/
│   ├── FlashCard.jsx
│   ├── FlashCard.css
│   ├── ProgressBar.jsx
│   ├── ProgressBar.css
│   ├── Navigation.jsx
│   ├── Navigation.css
│   ├── Statistics.jsx
│   └── Statistics.css
├── App.jsx
└── App.css
```

---

### Шаг 2: Компонент FlashCard

**Что нужно сделать:**
1. Создай `components/FlashCard.jsx`
2. Перенеси логику карточки

**Props:**
- `card` — объект с question и answer
- `isLearned` — изучена ли карточка

**Пример:**
```jsx
import { useState } from 'react'
import './FlashCard.css'

function FlashCard({ card, isLearned }) {
  const [isFlipped, setIsFlipped] = useState(false)

  const handleFlip = () => setIsFlipped(!isFlipped)

  return (
    <div className="card-container">
      <div
        className={`card ${isFlipped ? 'flipped' : ''} ${isLearned ? 'learned' : ''}`}
        onClick={handleFlip}
      >
        <div className="card-face card-front">
          <h3>Вопрос:</h3>
          <p>{card.question}</p>
        </div>
        <div className="card-face card-back">
          <h3>Ответ:</h3>
          <p>{card.answer}</p>
        </div>
      </div>
    </div>
  )
}

export default FlashCard
```

---

### Шаг 3: Компонент ProgressBar

**Что нужно сделать:**
1. Создай `components/ProgressBar.jsx`
2. Перенеси прогресс-бар

**Props:**
- `current` — текущий номер
- `total` — всего элементов

**Пример:**
```jsx
import './ProgressBar.css'

function ProgressBar({ current, total }) {
  const percentage = total > 0 ? Math.round((current / total) * 100) : 0

  return (
    <div className="progress-indicator">
      <span>Карточка {current} из {total}</span>
      <div className="progress-bar">
        <div className="progress-fill" style={{ width: `${percentage}%` }} />
      </div>
    </div>
  )
}

export default ProgressBar
```

---

### Шаг 4: Компонент Navigation

**Что нужно сделать:**
1. Создай `components/Navigation.jsx`
2. Перенеси кнопки навигации

**Props:**
- `onPrevious` — callback для "Предыдущая"
- `onNext` — callback для "Следующая"
- `canGoPrevious` — boolean
- `canGoNext` — boolean

**Пример:**
```jsx
import './Navigation.css'

function Navigation({ onPrevious, onNext, canGoPrevious, canGoNext }) {
  return (
    <div className="navigation-buttons">
      <button
        className="nav-button"
        onClick={onPrevious}
        disabled={!canGoPrevious}
      >
        ← Предыдущая
      </button>
      <button
        className="nav-button"
        onClick={onNext}
        disabled={!canGoNext}
      >
        Следующая →
      </button>
    </div>
  )
}

export default Navigation
```

---

### Шаг 5: Компонент Statistics

**Что нужно сделать:**
1. Создай `components/Statistics.jsx`
2. Перенеси блок статистики

**Props:**
- `totalCards` — number
- `learnedCount` — number
- `progressPercentage` — number

**Пример:**
```jsx
import './Statistics.css'

function Statistics({ totalCards, learnedCount, progressPercentage }) {
  return (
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
  )
}

export default Statistics
```

---

### Шаг 6: Перенос CSS

**Что нужно сделать:**
1. Перенеси стили каждого компонента в отдельный CSS файл
2. Импортируй CSS в соответствующий компонент

---

### Шаг 7: Обновление App.jsx

**Что нужно сделать:**
1. Импортируй все компоненты
2. Замени JSX на компоненты с props

**Пример:**
```jsx
import FlashCard from './components/FlashCard'
import ProgressBar from './components/ProgressBar'
import Navigation from './components/Navigation'
import Statistics from './components/Statistics'

function App() {
  // ... состояния и функции ...

  return (
    <div className="App">
      <h1>Memo Cards</h1>

      <Statistics
        totalCards={cards.length}
        learnedCount={learnedCards.length}
        progressPercentage={progressPercentage}
      />

      <ProgressBar
        current={currentIndex + 1}
        total={cards.length}
      />

      <FlashCard
        card={currentCard}
        isLearned={learnedCards.includes(currentCard.id)}
      />

      <Navigation
        onPrevious={handlePrevious}
        onNext={handleNext}
        canGoPrevious={currentIndex > 0}
        canGoNext={currentIndex < cards.length - 1}
      />
    </div>
  )
}
```

---

### Шаг 8: Удаление дублирующего кода

**Что нужно сделать:**
1. Удали из App.jsx код, который перенёс в компоненты
2. Удали состояние isFlipped (теперь в FlashCard)
3. Удали лишние стили из App.css

---

## Проверь себя

- [ ] Каждый компонент в отдельном файле
- [ ] CSS импортирован в каждый компонент
- [ ] Приложение работает как раньше
- [ ] App.jsx стал короче и читабельнее
- [ ] Компоненты получают данные через props

---

## Частые ошибки

### Забыли экспортировать компонент
```jsx
// Добавь в конец файла
export default ComponentName
```

### Мутация props
```jsx
// Неправильно — props read-only
props.card.question = 'new'

// Правильно — используй callback
onUpdate({ ...card, question: 'new' })
```

### Слишком много props
Если props больше 5-7, объедини связанные в объект.

---

## Что дальше

В **Уроке 07** мы добавим CRUD операции — создание, редактирование и удаление карточек через модальные окна.
