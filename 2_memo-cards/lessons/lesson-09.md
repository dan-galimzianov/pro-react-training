# Урок 09: Адаптивный дизайн и тёмная тема

## Цель урока

Сделать приложение адаптивным для всех устройств и добавить тёмную тему с сохранением настроек.

---

## Теория

### CSS переменные

```css
:root {
  --primary: #6366F1;
  --background: #F8FAFC;
}

.element {
  color: var(--primary);
  background: var(--background);
}
```

### Тёмная тема через атрибут

```css
[data-theme="dark"] {
  --background: #0F172A;
  --text-primary: #F1F5F9;
}
```

### Media queries

```css
/* Desktop → Tablet → Mobile */
@media (max-width: 768px) { /* планшет */ }
@media (max-width: 480px) { /* телефон */ }
```

---

## Пошаговый план реализации

### Шаг 1: Система CSS переменных

**Что нужно сделать:**
1. Создай переменные в `index.css`

**Пример:**
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  /* Цвета */
  --primary: #6366F1;
  --primary-dark: #4F46E5;
  --secondary: #10B981;
  --danger: #EF4444;
  --background: #F8FAFC;
  --surface: #FFFFFF;
  --text-primary: #1E293B;
  --text-secondary: #64748B;
  --border: #E2E8F0;

  /* Размеры */
  --border-radius: 12px;
  --spacing-sm: 1rem;
  --spacing-md: 1.5rem;
  --spacing-lg: 2rem;

  /* Тени */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
}

/* Тёмная тема */
[data-theme="dark"] {
  --background: #0F172A;
  --surface: #1E293B;
  --text-primary: #F1F5F9;
  --text-secondary: #94A3B8;
  --border: #334155;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: var(--background);
  color: var(--text-primary);
  transition: background 0.3s, color 0.3s;
}
```

---

### Шаг 2: Компонент ThemeToggle

**Что нужно сделать:**
1. Создай `components/ThemeToggle.jsx`

**Пример:**
```jsx
import { useState, useEffect } from 'react'
import './ThemeToggle.css'

function ThemeToggle() {
  const [isDark, setIsDark] = useState(false)

  useEffect(() => {
    const savedTheme = localStorage.getItem('theme')
    if (savedTheme) {
      setIsDark(savedTheme === 'dark')
      document.documentElement.setAttribute('data-theme', savedTheme)
    } else {
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
      setIsDark(prefersDark)
      document.documentElement.setAttribute('data-theme', prefersDark ? 'dark' : 'light')
    }
  }, [])

  const toggleTheme = () => {
    const newTheme = isDark ? 'light' : 'dark'
    setIsDark(!isDark)
    document.documentElement.setAttribute('data-theme', newTheme)
    localStorage.setItem('theme', newTheme)
  }

  return (
    <button className="theme-toggle" onClick={toggleTheme} aria-label="Toggle theme">
      {isDark ? '☀️' : '🌙'}
    </button>
  )
}

export default ThemeToggle
```

**CSS (ThemeToggle.css):**
```css
.theme-toggle {
  position: fixed;
  top: 1rem;
  right: 1rem;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: var(--surface);
  border: 2px solid var(--border);
  box-shadow: var(--shadow-md);
  font-size: 1.5rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  z-index: 100;
}

.theme-toggle:hover {
  transform: scale(1.1) rotate(15deg);
  box-shadow: var(--shadow-lg);
}
```

---

### Шаг 3: Обновление цветов в компонентах

**Что нужно сделать:**
1. Замени жёсткие цвета на переменные во всех CSS файлах

**Замены:**
| Было | Стало |
|------|-------|
| `background: white` | `background: var(--surface)` |
| `color: #1E293B` | `color: var(--text-primary)` |
| `color: #64748B` | `color: var(--text-secondary)` |
| `border: 1px solid #E2E8F0` | `border: 1px solid var(--border)` |

---

### Шаг 4: Адаптивные стили App

**Что нужно сделать:**
1. Добавь media queries в App.css

**Пример:**
```css
.App {
  max-width: 1000px;
  margin: 0 auto;
  padding: var(--spacing-lg);
  text-align: center;
}

.App h1 {
  color: var(--primary);
  font-size: 2.5rem;
  margin-bottom: var(--spacing-sm);
}

/* Планшет */
@media (max-width: 768px) {
  .App {
    padding: var(--spacing-md);
  }
  .App h1 {
    font-size: 2rem;
  }
}

/* Мобильный */
@media (max-width: 480px) {
  .App {
    padding: var(--spacing-sm);
  }
  .App h1 {
    font-size: 1.75rem;
  }
}
```

---

### Шаг 5: Адаптивные карточки

**Что нужно сделать:**
1. Добавь media queries в FlashCard.css

**Пример:**
```css
@media (max-width: 768px) {
  .card {
    height: 300px;
  }
}

@media (max-width: 480px) {
  .card {
    height: 250px;
  }
  .card-face {
    padding: 1.5rem;
  }
  .card-face h3 {
    font-size: 1.2rem;
  }
  .card-face p {
    font-size: 1rem;
  }
}
```

---

### Шаг 6: Адаптивные модалы

**Что нужно сделать:**
1. На мобильных модал появляется снизу

**Пример:**
```css
/* Мобильный — модал снизу */
@media (max-width: 480px) {
  .modal-overlay {
    padding: 0;
    align-items: flex-end;
  }
  .modal-content {
    border-radius: var(--border-radius) var(--border-radius) 0 0;
    max-height: 90vh;
  }
}
```

---

### Шаг 7: Touch-friendly стили

**Что нужно сделать:**
1. Увеличь размер кнопок для touch-устройств

**Пример:**
```css
/* Touch-устройства */
@media (hover: none) {
  button {
    min-height: 44px;
    min-width: 44px;
  }

  .nav-button:hover {
    transform: none;
  }

  .nav-button:active {
    transform: scale(0.95);
  }
}
```

---

### Шаг 8: Интеграция ThemeToggle

**Что нужно сделать:**
1. Добавь компонент в App.jsx

**Пример:**
```jsx
import ThemeToggle from './components/ThemeToggle'

function App() {
  return (
    <div className="App">
      <ThemeToggle />
      <h1>Memo Cards</h1>
      {/* остальной контент */}
    </div>
  )
}
```

---

## Проверь себя

- [ ] Тёмная тема переключается кнопкой
- [ ] Тема сохраняется после перезагрузки
- [ ] При первом входе определяется системная тема
- [ ] На планшете (768px) уменьшаются отступы
- [ ] На телефоне (480px) модал появляется снизу
- [ ] Кнопки удобного размера на touch-устройствах
- [ ] Плавные переходы при смене темы

---

## Частые ошибки

### Забыли обновить цвета в компонентах
```css
/* Неправильно — не работает с тёмной темой */
.card { background: white; }

/* Правильно */
.card { background: var(--surface); }
```

### Hover на touch-устройствах
```css
/* Неправильно — "залипает" после тапа */
button:hover { transform: scale(1.1); }

/* Правильно */
@media (hover: hover) {
  button:hover { transform: scale(1.1); }
}
@media (hover: none) {
  button:active { transform: scale(0.95); }
}
```

### Маленькие кнопки на мобильных
```css
/* Неправильно — неудобно нажимать */
button { padding: 0.25rem; }

/* Правильно — минимум 44px */
button {
  padding: 0.75rem 1.5rem;
  min-height: 44px;
}
```

### Тема не сохраняется
```jsx
// Неправильно — забыли сохранить
const toggleTheme = () => {
  setIsDark(!isDark)
  document.documentElement.setAttribute('data-theme', isDark ? 'light' : 'dark')
}

// Правильно
const toggleTheme = () => {
  const newTheme = isDark ? 'light' : 'dark'
  setIsDark(!isDark)
  document.documentElement.setAttribute('data-theme', newTheme)
  localStorage.setItem('theme', newTheme) // Сохраняем!
}
```

---

## Что дальше

В **Уроке 10** мы оптимизируем производительность приложения и задеплоим его на GitHub Pages.
