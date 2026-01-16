# Урок 10: Оптимизация и деплой

## Цель урока

Оптимизировать производительность приложения и задеплоить его на GitHub Pages.

---

## Теория

### Оптимизация в React

| Инструмент | Что делает |
|------------|-----------|
| `React.memo` | Мемоизирует компонент |
| `useCallback` | Мемоизирует функцию |
| `useMemo` | Мемоизирует результат вычисления |

### Когда использовать

```jsx
// React.memo — для компонентов
export default React.memo(Component)

// useCallback — для функций-пропсов
const handleClick = useCallback(() => { ... }, [deps])

// useMemo — для тяжёлых вычислений
const result = useMemo(() => heavyCalc(), [deps])
```

### Error Boundary

Ловит ошибки в дочерних компонентах и показывает fallback UI.

---

## Пошаговый план реализации

### Шаг 1: React.memo для компонентов

**Что нужно сделать:**
1. Оберни часто рендерящиеся компоненты в React.memo

**Пример:**
```jsx
import React from 'react'

function FlashCard({ card, isLearned }) {
  // компонент
}

export default React.memo(FlashCard)
```

**Компоненты для мемоизации:**
- FlashCard
- ProgressBar
- Statistics
- Navigation

---

### Шаг 2: useCallback для функций

**Что нужно сделать:**
1. Оберни callback-функции в useCallback

**Пример:**
```jsx
import { useCallback } from 'react'

// Добавление карточки
const handleAddCard = useCallback((newCard) => {
  setCards(prev => [...prev, newCard])
  setShowAddModal(false)
}, [])

// Удаление карточки
const handleDeleteCard = useCallback((cardId) => {
  if (window.confirm('Удалить?')) {
    setCards(prev => prev.filter(c => c.id !== cardId))
    setLearnedCards(prev => prev.filter(id => id !== cardId))
  }
}, [])

// Навигация
const handleNext = useCallback(() => {
  setIsFlipped(false)
  setCurrentIndex(prev => Math.min(prev + 1, cards.length - 1))
}, [cards.length])

const handlePrevious = useCallback(() => {
  setIsFlipped(false)
  setCurrentIndex(prev => Math.max(prev - 1, 0))
}, [])
```

---

### Шаг 3: useMemo для вычислений

**Что нужно сделать:**
1. Мемоизируй тяжёлые вычисления

**Пример:**
```jsx
import { useMemo } from 'react'

const currentCard = useMemo(
  () => cards[currentIndex],
  [cards, currentIndex]
)

const progressPercentage = useMemo(() => {
  if (cards.length === 0) return 0
  return Math.round((learnedCards.length / cards.length) * 100)
}, [learnedCards.length, cards.length])

const cardsStats = useMemo(() => {
  const now = Date.now()
  return {
    total: cards.length,
    new: cards.filter(c => c.stats.correctCount === 0 && c.stats.incorrectCount === 0).length,
    difficult: cards.filter(c => {
      const total = c.stats.correctCount + c.stats.incorrectCount
      return total > 0 && c.stats.correctCount / total < 0.5
    }).length,
    review: cards.filter(c => c.stats.nextReview && c.stats.nextReview <= now).length
  }
}, [cards])
```

---

### Шаг 4: Error Boundary

**Что нужно сделать:**
1. Создай `components/ErrorBoundary.jsx`

**Пример:**
```jsx
import React from 'react'
import './ErrorBoundary.css'

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props)
    this.state = { hasError: false, error: null }
  }

  static getDerivedStateFromError(error) {
    return { hasError: true }
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo)
    this.setState({ error })
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <div className="error-content">
            <h1>Что-то пошло не так</h1>
            <p>Произошла ошибка. Попробуйте перезагрузить страницу.</p>
            <button onClick={() => window.location.reload()}>
              Перезагрузить
            </button>
          </div>
        </div>
      )
    }
    return this.props.children
  }
}

export default ErrorBoundary
```

**Использование в main.jsx:**
```jsx
import ErrorBoundary from './components/ErrorBoundary'

<ErrorBoundary>
  <App />
</ErrorBoundary>
```

---

### Шаг 5: Настройка Vite для деплоя

**Что нужно сделать:**
1. Обнови `vite.config.js`

**Пример:**
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/memo-cards/', // Имя репозитория!
  build: {
    outDir: 'dist',
    sourcemap: false
  }
})
```

**Важно:** `base` должен соответствовать имени репозитория на GitHub с `/` в начале и конце.

---

### Шаг 6: Установка gh-pages

**Что нужно сделать:**
1. Установи пакет и добавь скрипты

**Команда:**
```bash
npm install --save-dev gh-pages
```

**package.json:**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  }
}
```

---

### Шаг 7: Создание репозитория на GitHub

**Что нужно сделать:**
1. Создай репозиторий и запуши код

**Команды:**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/memo-cards.git
git branch -M main
git push -u origin main
```

---

### Шаг 8: Деплой

**Что нужно сделать:**
1. Запусти деплой и настрой GitHub Pages

**Команда:**
```bash
npm run deploy
```

**Настройка GitHub Pages:**
1. Открой репозиторий → Settings → Pages
2. Source: выбери ветку `gh-pages`
3. Folder: `/ (root)`
4. Save

**URL приложения:**
```
https://username.github.io/memo-cards/
```

---

## Проверь себя

- [ ] Компоненты обёрнуты в React.memo
- [ ] Функции обёрнуты в useCallback
- [ ] Вычисления обёрнуты в useMemo
- [ ] Error Boundary показывает fallback при ошибке
- [ ] `base` в vite.config.js соответствует репозиторию
- [ ] Приложение открывается по URL GitHub Pages
- [ ] Все стили и ресурсы загружаются

---

## Частые ошибки

### Пустая страница после деплоя
```javascript
// Неправильно — нет слешей
base: 'memo-cards'

// Правильно
base: '/memo-cards/'
```

### Забыли зависимости в useCallback
```jsx
// Неправильно — устаревшие значения
const handleNext = useCallback(() => {
  if (currentIndex < cards.length - 1) {
    setCurrentIndex(currentIndex + 1)
  }
}, []) // Пустые зависимости!

// Правильно — функциональное обновление
const handleNext = useCallback(() => {
  setCurrentIndex(prev => Math.min(prev + 1, cards.length - 1))
}, [cards.length])
```

### Чрезмерная оптимизация
```jsx
// Не нужно — простое вычисление
const double = useMemo(() => count * 2, [count])

// useMemo для тяжёлых операций
const filtered = useMemo(
  () => cards.filter(c => c.stats.correctCount > 5),
  [cards]
)
```

### Error Boundary не ловит async ошибки
```jsx
// Error Boundary НЕ ловит:
// - Ошибки в event handlers
// - Асинхронный код (setTimeout, fetch)
// - Ошибки в самом Error Boundary

// Используй try-catch для async:
const fetchData = async () => {
  try {
    const data = await api.getData()
  } catch (error) {
    setError(error)
  }
}
```

---

## Чек-лист перед деплоем

### Функциональность
- [ ] Все фичи работают
- [ ] localStorage сохраняет данные
- [ ] Нет ошибок в консоли

### Производительность
- [ ] React.memo на компонентах
- [ ] useCallback на функциях
- [ ] useMemo на вычислениях

### Адаптивность
- [ ] Работает на Desktop
- [ ] Работает на Tablet
- [ ] Работает на Mobile

### Деплой
- [ ] `base` правильный в vite.config.js
- [ ] gh-pages ветка создана
- [ ] GitHub Pages включён

---

## Поздравляем!

Вы создали полноценное React-приложение:

- useState, useEffect, useCallback, useMemo
- Компонентная архитектура
- CRUD операции
- Режим обучения с интервальным повторением
- Сохранение в localStorage
- Адаптивный дизайн и тёмная тема
- Оптимизация производительности
- Деплой на GitHub Pages

**Это production-ready проект для портфолио!**

---

## Что дальше

### Backend интеграция
- Firebase / Supabase для хранения
- Авторизация пользователей
- Синхронизация между устройствами

### Продвинутые фичи
- Импорт/экспорт карточек
- Категории и теги
- Поиск и фильтрация

### Mobile
- React Native для iOS/Android
- PWA с оффлайн режимом

---

## Полезные ресурсы

- [React Docs](https://react.dev/)
- [Vite Docs](https://vitejs.dev/)
- [GitHub Pages](https://pages.github.com/)
- [Web.dev](https://web.dev/) — лучшие практики от Google
