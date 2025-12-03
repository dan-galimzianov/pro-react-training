# Урок 6: Компонентная архитектура

## Цель урока

Научиться разбивать монолитный компонент App на переиспользуемые части, понять принципы передачи данных через props и организовать чистую структуру проекта.

## Почему нужна компонентная архитектура?

**Проблемы монолита (весь код в одном файле):**
- 🔴 Сложно читать код (файл на 500+ строк)
- 🔴 Невозможно переиспользовать части кода
- 🔴 Сложно тестировать отдельные части
- 🔴 Трудно работать в команде (конфликты в git)
- 🔴 Медленный поиск нужного кода

**Преимущества компонентной архитектуры:**
- ✅ Каждый компонент решает одну задачу (Single Responsibility)
- ✅ Легко тестировать и переиспользовать
- ✅ Удобная навигация по коду
- ✅ Возможность параллельной разработки
- ✅ Изменения в одном компоненте не ломают другие

**Аналогия:** Представьте дом. Монолит - это одна огромная комната. Компоненты - это отдельные комнаты (кухня, спальня, ванная). В каждой комнате свое назначение, и их можно ремонтировать независимо.

## Принципы компонентной архитектуры

### 1. Single Responsibility (Одна ответственность)
Каждый компонент делает что-то одно и делает это хорошо.

### 2. Smart vs Dumb компоненты

**Smart (умные) компоненты:**
- Содержат логику и состояние
- Делают запросы к API
- Управляют другими компонентами
- Пример: `App`, `DashboardContainer`

**Dumb (глупые) компоненты:**
- Только отображение (presentation)
- Получают всё через props
- Не имеют собственного состояния (или минимум)
- Легко переиспользовать
- Пример: `Button`, `Card`, `ProgressBar`

### 3. Props flow down (Данные текут вниз)
- Родитель передает данные детям через props
- Дети НЕ могут изменять props напрямую
- Для обратной связи используются callback функции

## Планируем структуру

Разобьем наше приложение на компоненты:

1. **FlashCard** - отображение одной карточки с анимацией (Dumb)
2. **ProgressBar** - индикатор прогресса (Dumb)
3. **Navigation** - кнопки навигации (Dumb)
4. **Statistics** - блок статистики (Dumb)
5. **CardControls** - кнопка "Изучено" (Dumb)
6. **App** - главный контейнер с логикой (Smart)

## Шаг 1: Структура папок

### Задача 1.1: Создайте папку components

В директории `src/` создайте папку `components/`.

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
│   ├── Statistics.css
│   ├── CardControls.jsx
│   └── CardControls.css
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

**Проверьте себя:**
- Зачем каждому компоненту свой CSS файл?
- Можно ли хранить все компоненты в одном файле?

## Шаг 2: Компонент FlashCard

### Задача 2.1: Создайте FlashCard.jsx

Создайте файл `src/components/FlashCard.jsx`.

**Требования к компоненту:**

**Props (что принимает):**
- `card` - объект с полями `question` и `answer`
- `isLearned` - boolean, изучена ли карточка

**Собственное состояние:**
- `isFlipped` - boolean для управления переворотом

**Функциональность:**
- Функция `handleFlip` для переключения isFlipped
- onClick на карточке вызывает handleFlip

**Структура JSX:**
1. Контейнер с классом "card-container"
2. Карточка с классом "card"
   - Условные классы: `flipped` если isFlipped, `learned` если isLearned
   - onClick вызывает handleFlip
3. Две стороны: card-front и card-back (как в Уроке 3)
4. Подсказка "Нажми на карточку или пробел чтобы перевернуть"

**Подсказки:**
- Импортируйте useState
- Условные классы: `` `card ${isFlipped ? 'flipped' : ''} ${isLearned ? 'learned' : ''}` ``
- Не забудьте `export default FlashCard`

**Проверьте себя:**
- Почему isFlipped - состояние компонента, а isLearned - prop?
- Что произойдет, если не экспортировать компонент?
- Зачем класс 'learned'?

### Задача 2.2: Создайте FlashCard.css

Создайте файл `src/components/FlashCard.css`.

**Требования:**

Перенесите из `App.css` следующие стили:
- `.card-container`
- `.card` и `.card.flipped`
- `.card-face`, `.card-front`, `.card-back`
- `.card-hint`
- Все стили для h3 и p внутри карточки

**Дополнительно - стиль для изученной карточки:**

Для `.card.learned .card-front`:
- Фон: градиент от #10B981 к #059669 (зеленый)

**Подсказка:** Это тот же CSS из Урока 3, просто в отдельном файле

**Проверьте себя:**
- Почему CSS импортируется в компонент?
- Будут ли эти стили доступны другим компонентам?

### Задача 2.3: Используйте FlashCard в App

В `App.jsx`:

1. Импортируйте FlashCard:
   ```javascript
   import FlashCard from './components/FlashCard'
   ```

2. Замените разметку карточки на:
   ```javascript
   <FlashCard
     card={currentCard}
     isLearned={learnedCards.includes(currentCard.id)}
   />
   ```

3. Удалите состояние `isFlipped` из App (оно теперь в FlashCard)
4. Удалите функцию `handleFlip` из App

**Проверьте результат:**
- Карточка работает как раньше?
- Зеленый фон у изученной карточки?

## Шаг 3: Компонент ProgressBar

### Задача 3.1: Создайте ProgressBar.jsx

Создайте файл `src/components/ProgressBar.jsx`.

**Props:**
- `current` - текущий номер (number)
- `total` - всего элементов (number)

**Функциональность:**
- Вычислить процент: `(current / total) * 100`
- Округлить: `Math.round()`

**Структура JSX:**
1. Контейнер с классом "progress-indicator"
2. Span с текстом "Карточка {current} из {total}"
3. Div с классом "progress-bar"
4. Внутри - div с классом "progress-fill" и инлайн стилем width

**Подсказки:**
- `style={{ width: `${процент}%` }}`
- Проверка на деление на 0: `total > 0 ? ... : 0`

**Проверьте себя:**
- Почему этот компонент Dumb?
- Что вернет компонент, если total === 0?

### Задача 3.2: Создайте ProgressBar.css

Создайте файл и перенесите стили:
- `.progress-indicator`
- `.progress-indicator span`
- `.progress-bar`
- `.progress-fill`

### Задача 3.3: Используйте ProgressBar в App

Замените разметку прогресса на:
```javascript
<ProgressBar
  current={currentIndex + 1}
  total={cards.length}
/>
```

## Шаг 4: Компонент Navigation

### Задача 4.1: Создайте Navigation.jsx

**Props:**
- `onPrevious` - callback для кнопки "Предыдущая"
- `onNext` - callback для кнопки "Следующая"
- `canGoPrevious` - boolean, можно ли назад
- `canGoNext` - boolean, можно ли вперед

**Структура JSX:**
- Контейнер с классом "navigation-buttons"
- Две кнопки с классом "nav-button"
- Атрибут disabled на основе can* props

**Подсказки:**
- `disabled={!canGoPrevious}`
- Текст кнопок: "← Предыдущая" и "Следующая →"

**Проверьте себя:**
- Почему мы передаем can* флаги, а не вычисляем их внутри?
- Что такое callback prop?

### Задача 4.2: Создайте Navigation.css

Перенесите стили:
- `.navigation-buttons`
- `.nav-button`
- `.nav-button:hover:not(:disabled)`
- `.nav-button:disabled`

### Задача 4.3: Используйте Navigation в App

```javascript
<Navigation
  onPrevious={handlePrevious}
  onNext={handleNext}
  canGoPrevious={currentIndex > 0}
  canGoNext={currentIndex < cards.length - 1}
/>
```

## Шаг 5: Компонент Statistics

### Задача 5.1: Создайте Statistics.jsx

**Props:**
- `totalCards` - number
- `learnedCount` - number
- `progressPercentage` - number

**Структура JSX:**
- Контейнер с классом "statistics"
- Три блока с классом "stat-item"
- Каждый блок: stat-value и stat-label

**Проверьте себя:**
- Где вычисляется progressPercentage: в App или в Statistics?
- Почему?

### Задача 5.2: Создайте Statistics.css

Перенесите стили для:
- `.statistics`
- `.stat-item`
- `.stat-value`
- `.stat-label`

### Задача 5.3: Используйте Statistics в App

```javascript
<Statistics
  totalCards={cards.length}
  learnedCount={learnedCards.length}
  progressPercentage={progressPercentage}
/>
```

## Шаг 6: Компонент CardControls

### Задача 6.1: Создайте CardControls.jsx

**Props:**
- `isLearned` - boolean
- `onToggleLearned` - callback функция
- `onReset` - callback для кнопки сброса

**Структура JSX:**
- Контейнер с классом "card-controls"
- Кнопка "Изучено" с классом "learned-button"
  - Условный класс "learned" если isLearned
  - Текст зависит от isLearned
- Кнопка "Сброс" с классом "reset-button"

**Подсказки:**
- Условный текст: `{isLearned ? '✓ Изучено' : 'Отметить как изученное'}`
- Условный класс: `` `learned-button ${isLearned ? 'learned' : ''}` ``

**Проверьте себя:**
- Почему onToggleLearned и onReset - это props?
- Может ли компонент сам изменить isLearned?

### Задача 6.2: Создайте CardControls.css

Перенесите стили:
- `.card-controls`
- `.learned-button`
- `.learned-button.learned`
- `.learned-button:hover`
- `.reset-button`
- `.reset-button:hover`

### Задача 6.3: Используйте CardControls в App

```javascript
<CardControls
  isLearned={learnedCards.includes(currentCard.id)}
  onToggleLearned={handleToggleLearned}
  onReset={handleReset}
/>
```

## Шаг 7: Финальная структура App.jsx

### Задача 7.1: Очистите App.jsx

Теперь ваш App должен содержать:

**Импорты:**
- useState, useEffect
- Все компоненты

**Состояния:**
- cards
- currentIndex
- learnedCards

**Функции:**
- handleNext, handlePrevious
- handleToggleLearned
- handleReset
- get* функции для localStorage

**JSX:**
```javascript
<div className="App">
  <h1>Memo Cards</h1>
  <p>Учись эффективно!</p>

  <Statistics ... />
  <ProgressBar ... />
  <FlashCard ... />
  <Navigation ... />
  <CardControls ... />
</div>
```

**Проверьте себя:**
- Сколько строк теперь в App.jsx?
- Легче ли читать код?
- Можно ли переиспользовать компоненты?

## Проверьте результат

**Ожидаемое поведение:**
- ✅ Приложение работает как раньше
- ✅ Код разбит на логические части
- ✅ Каждый компонент в своем файле
- ✅ App.jsx стал короче и читабельнее
- ✅ Легко найти нужный компонент

**Если что-то не работает:**
- Проверьте импорты компонентов
- Убедитесь, что все props переданы правильно
- Проверьте, что CSS файлы импортированы
- Используйте React DevTools для просмотра props

## Важные концепции

### 1. Props (свойства)

Props - это объект с данными, которые родитель передает ребенку.

```javascript
// Родитель передает:
<Child name="React" version={18} />

// Ребенок получает:
function Child({ name, version }) {
  return <div>{name} {version}</div>
}
```

**Правила:**
- Props read-only (только чтение)
- Нельзя изменять props внутри компонента
- Для обратной связи используйте callback props

### 2. Callback props

Способ передать функцию из родителя в ребенка:

```javascript
// Родитель:
const handleClick = () => { console.log('Clicked!') }
<Child onClick={handleClick} />

// Ребенок:
function Child({ onClick }) {
  return <button onClick={onClick}>Click me</button>
}
```

### 3. Деструктуризация props

```javascript
// ❌ Плохо:
function Component(props) {
  return <div>{props.name} {props.age}</div>
}

// ✅ Хорошо:
function Component({ name, age }) {
  return <div>{name} {age}</div>
}
```

### 4. Default props

```javascript
function Component({ name = 'Unknown', age = 0 }) {
  return <div>{name} {age}</div>
}

// Использование:
<Component name="React" />  // age будет 0
```

### 5. PropTypes (опционально)

Для проверки типов props:

```javascript
import PropTypes from 'prop-types'

Component.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number,
  onClick: PropTypes.func
}
```

### 6. Children prop

Специальный prop для вложенного контента:

```javascript
function Card({ children }) {
  return <div className="card">{children}</div>
}

// Использование:
<Card>
  <h1>Title</h1>
  <p>Content</p>
</Card>
```

## Паттерны и best practices

### 1. Именование компонентов
- PascalCase для компонентов: `FlashCard`, `ProgressBar`
- camelCase для функций: `handleClick`, `toggleLearned`
- Понятные имена: `isLearned` лучше чем `flag`

### 2. Размер компонента
- Идеал: 50-200 строк
- Если больше 300 - пора разбивать
- Один компонент = одна задача

### 3. Порядок в компоненте
```javascript
// 1. Импорты
import { useState } from 'react'
import './Component.css'

// 2. Функция компонента
function Component({ prop1, prop2 }) {
  // 3. Хуки (useState, useEffect)
  const [state, setState] = useState(0)

  // 4. Обработчики
  const handleClick = () => { }

  // 5. Вычисляемые значения
  const total = state * 2

  // 6. useEffect'ы
  useEffect(() => { }, [])

  // 7. JSX
  return <div>{total}</div>
}

// 8. Export
export default Component
```

### 4. Когда создавать новый компонент?

Создавайте компонент, если:
- ✅ Код повторяется в разных местах
- ✅ Логический блок с четкой ответственностью
- ✅ Компонент стал слишком большим (300+ строк)
- ✅ Хотите независимо тестировать часть кода

НЕ создавайте компонент, если:
- ❌ Код используется только один раз и не будет переиспользоваться
- ❌ Компонент будет из 2-3 строк JSX
- ❌ Слишком много props (больше 7-8)

## Задания для самостоятельной работы

### Задание 1: Компонент Button ⭐⭐
Создайте переиспользуемый компонент Button:
- Props: children, onClick, disabled, variant ('primary', 'secondary', 'danger')
- Разные стили для каждого variant
- Используйте для всех кнопок в приложении

### Задание 2: Компонент DeckSelector ⭐⭐⭐
Создайте компонент для выбора колоды:
- Props: decks (массив колод), currentDeck, onSelectDeck
- Dropdown или список кнопок
- Добавьте в App несколько колод (React, JavaScript, CSS)

### Задание 3: Компонент SearchBar ⭐⭐⭐
Добавьте поиск карточек:
- Input для ввода поискового запроса
- Фильтрация карточек по вопросу/ответу
- Показ результатов "Найдено X карточек"

### Задание 4: Компонент CardList ⭐⭐⭐⭐
Создайте список всех карточек:
- Показывает все карточки разом
- Клик по карточке переводит к ней в главном view
- Индикатор изученных карточек

### Задание 5: Режим редактирования ⭐⭐⭐⭐
Вынесите режим редактирования в отдельный компонент:
- EditMode с формой добавления/редактирования
- Переключение между режимом обучения и редактирования
- Перенесите Modal и CardForm из Урока 7

### Задание 6: Кастомный хук useLocalStorage ⭐⭐⭐⭐⭐
Создайте переиспользуемый хук:
```javascript
function useLocalStorage(key, defaultValue) {
  // Возвращает [value, setValue]
  // Автоматически сохраняет в localStorage
}

// Использование:
const [cards, setCards] = useLocalStorage('cards', defaultCards)
```

## Частые ошибки

### ❌ Ошибка 1: Мутация props
```javascript
// НЕПРАВИЛЬНО:
function Component({ user }) {
  user.name = 'New Name' // Нельзя!
  return <div>{user.name}</div>
}

// ПРАВИЛЬНО:
function Component({ user, onUpdateUser }) {
  const handleClick = () => {
    onUpdateUser({ ...user, name: 'New Name' })
  }
  return <button onClick={handleClick}>Update</button>
}
```

### ❌ Ошибка 2: Забыли импортировать компонент
```javascript
// НЕПРАВИЛЬНО - ошибка:
<FlashCard card={card} />

// ПРАВИЛЬНО:
import FlashCard from './components/FlashCard'
<FlashCard card={card} />
```

### ❌ Ошибка 3: Передали функцию с вызовом
```javascript
// НЕПРАВИЛЬНО - функция выполнится сразу:
<Button onClick={handleClick()} />

// ПРАВИЛЬНО:
<Button onClick={handleClick} />

// ПРАВИЛЬНО - если нужны аргументы:
<Button onClick={() => handleClick(id)} />
```

### ❌ Ошибка 4: Слишком много props
```javascript
// НЕПРАВИЛЬНО - 10+ props:
<Component
  prop1={val1}
  prop2={val2}
  prop3={val3}
  // ... еще 7 props
/>

// ПРАВИЛЬНО - объединить в объект:
<Component user={userObject} settings={settingsObject} />
```

## Отладка компонентов

### React DevTools:
1. Установите расширение React DevTools
2. Откройте вкладку Components
3. Выберите компонент
4. Видите:
   - Все props
   - Состояние
   - Hooks
   - Родителя и детей

### Проверка props:
```javascript
function Component(props) {
  console.log('Props:', props)
  return <div>...</div>
}
```

## Что нового мы узнали?

- ✅ Принципы компонентной архитектуры
- ✅ Smart vs Dumb компоненты
- ✅ Передача данных через props
- ✅ Callback props для обратной связи
- ✅ Деструктуризация props
- ✅ Организация структуры проекта
- ✅ Переиспользуемые компоненты
- ✅ Single Responsibility Principle

## Что дальше?

В следующем уроке мы уже изучили CRUD операции (Урок 7). Далее идет Урок 8, где мы создадим режим обучения с алгоритмом интервального повторения!

---

**Предыдущий урок:** [Урок 5: Сохранение в localStorage](./lesson-05.md)
**Следующий урок:** [Урок 7: CRUD операции](./lesson-07.md)
