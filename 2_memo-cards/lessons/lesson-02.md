# Урок 02: useState и интерактивность

## Цель урока

Создать интерактивную карточку, которая переворачивается по клику, используя хук `useState` для управления состоянием.

---

## Теория

### Что такое состояние (state)?

Состояние — это данные компонента, которые могут меняться. Когда состояние изменяется, React автоматически перерисовывает компонент.

### Синтаксис useState

```jsx
const [value, setValue] = useState(initialValue)
```

- `value` — текущее значение состояния
- `setValue` — функция для изменения значения
- `initialValue` — начальное значение

### Почему нельзя менять напрямую?

```jsx
// Неправильно — React не узнает об изменении
isFlipped = true

// Правильно — React перерисует компонент
setIsFlipped(true)
```

### Условный рендеринг

Тернарный оператор позволяет показывать разный контент:

```jsx
{isFlipped ? <Ответ /> : <Вопрос />}
```

---

## Пошаговый план реализации

### Шаг 1: Импорт useState

**Что нужно сделать:**
1. Открой `src/App.jsx`
2. Добавь импорт useState

**Пример:**
```jsx
import { useState } from 'react'
import './App.css'
```

---

### Шаг 2: Создание состояния

**Что нужно сделать:**
1. Внутри функции App, перед return, создай состояние `isFlipped`
2. Начальное значение — `false` (карточка показывает вопрос)

**Пример:**
```jsx
function App() {
  const [isFlipped, setIsFlipped] = useState(false)

  return (
    // ...
  )
}
```

---

### Шаг 3: Создание данных карточки

**Что нужно сделать:**
1. Создай объект card с полями question и answer
2. Размести его внутри функции App, после состояния

**Пример:**
```jsx
const card = {
  question: 'Что такое React?',
  answer: 'JavaScript-библиотека для создания пользовательских интерфейсов'
}
```

---

### Шаг 4: Функция переворота

**Что нужно сделать:**
1. Создай функцию handleFlip
2. Функция должна переключать isFlipped на противоположное значение

**Пример:**
```jsx
const handleFlip = () => {
  setIsFlipped(!isFlipped)
}
```

**Важно:** Оператор `!` инвертирует boolean: `!false` → `true`, `!true` → `false`

---

### Шаг 5: JSX разметка карточки

**Что нужно сделать:**
1. Создай div с классом "card"
2. Добавь обработчик onClick
3. Используй условный рендеринг для показа вопроса или ответа

**Пример:**
```jsx
return (
  <div className="App">
    <h1>Memo Cards</h1>

    <div className="card" onClick={handleFlip}>
      <div className="card-content">
        {isFlipped ? (
          <div className="card-answer">
            <h3>Ответ:</h3>
            <p>{card.answer}</p>
          </div>
        ) : (
          <div className="card-question">
            <h3>Вопрос:</h3>
            <p>{card.question}</p>
          </div>
        )}
      </div>
      <p className="card-hint">Нажми на карточку</p>
    </div>
  </div>
)
```

---

### Шаг 6: Базовые стили карточки

**Что нужно сделать:**
1. Открой `src/App.css`
2. Добавь стили для карточки

**CSS:**
```css
.card {
  max-width: 500px;
  margin: 2rem auto;
  background: white;
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 12px rgba(0, 0, 0, 0.15);
}
```

---

### Шаг 7: Стили контента

**Что нужно сделать:**
1. Добавь стили для внутренней части карточки
2. Используй flexbox для центрирования

**CSS:**
```css
.card-content {
  min-height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.card-question, .card-answer {
  width: 100%;
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
}

.card-question {
  background: #EEF2FF;
}

.card-answer {
  background: #DCFCE7;
}

.card-question h3, .card-answer h3 {
  color: #6366F1;
  margin-bottom: 1rem;
}

.card-hint {
  margin-top: 1.5rem;
  color: #94A3B8;
  font-size: 0.9rem;
  font-style: italic;
  text-align: center;
}
```

---

### Шаг 8: Проверка работы

**Что нужно сделать:**
1. Сохрани файлы
2. Открой браузер
3. Проверь, что карточка переворачивается по клику

**Ожидаемое поведение:**
- Карточка показывает вопрос на голубом фоне
- При клике появляется ответ на зелёном фоне
- При наведении карточка приподнимается

---

## Проверь себя

- [ ] useState импортирован из react
- [ ] Состояние isFlipped создано с начальным значением false
- [ ] Функция handleFlip переключает isFlipped
- [ ] Карточка реагирует на клик
- [ ] Вопрос и ответ отображаются на разных фонах
- [ ] При наведении есть hover-эффект

---

## Частые ошибки

### Вызов функции вместо передачи
```jsx
// Неправильно — функция вызовется сразу
<div onClick={handleFlip()}>

// Правильно — передаём ссылку на функцию
<div onClick={handleFlip}>
```

### Прямое изменение состояния
```jsx
// Неправильно — React не увидит изменение
isFlipped = !isFlipped

// Правильно — используем setter
setIsFlipped(!isFlipped)
```

### Забытые фигурные скобки
```jsx
// Неправильно — JSX воспримет как текст
{isFlipped ? <A /> : <B />}

// Правильно — JavaScript внутри JSX
{isFlipped ? <A /> : <B />}
```

---

## Что дальше

В **Уроке 03** мы добавим красивую 3D анимацию переворота карточки с помощью CSS transforms.
