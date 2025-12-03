# Урок 6: Компонентная архитектура

## Цель урока

Научиться разбивать большой компонент на маленькие переиспользуемые части и правильно передавать данные через props.

## Проблема текущего решения

Наш `App.jsx` становится большим и сложным. Весь код в одном файле - это плохая практика. Давайте разделим приложение на отдельные компоненты!

## Принципы компонентной архитектуры

1. **Один компонент - одна ответственность**
2. **Переиспользуемость** - компонент можно использовать в разных местах
3. **Изоляция** - компонент не зависит от внешнего кода
4. **Props вниз, события вверх** - данные передаются через props, изменения через callback

## Структура компонентов

Создадим следующие компоненты:
- `WaterStats` - статистика (объем, проценты, прогресс-бар)
- `AddWaterButtons` - кнопки добавления воды
- `WaterEntry` - одна запись в истории
- `WaterHistory` - список всех записей

## Шаг 1: Создаем папку для компонентов

### Задача 1.1: Создайте структуру

В папке `src` создайте папку `components`:

```
src/
├── components/
│   ├── WaterStats.jsx
│   ├── AddWaterButtons.jsx
│   ├── WaterEntry.jsx
│   └── WaterHistory.jsx
├── App.jsx
└── ...
```

## Шаг 2: Компонент WaterStats

### Задача 2.1: Создайте файл WaterStats.jsx

В `src/components/WaterStats.jsx`:

1. Создайте функцию-компонент `WaterStats`
2. Компонент принимает props: `totalWater`, `dailyGoal`, `percentageComplete`
3. Верните JSX с блоком `water-counter` (скопируйте из App.jsx)
4. Экспортируйте компонент: `export default WaterStats`

**Структура:**
```javascript
function WaterStats({ totalWater, dailyGoal, percentageComplete }) {
  return (
    <div className="water-counter">
      {/* весь код статистики */}
    </div>
  )
}

export default WaterStats
```

### Задача 2.2: Используйте компонент в App

В `App.jsx`:

1. Импортируйте: `import WaterStats from './components/WaterStats'`
2. Замените блок `water-counter` на:
   ```javascript
   <WaterStats
     totalWater={totalWater}
     dailyGoal={dailyGoal}
     percentageComplete={percentageComplete}
   />
   ```

## Шаг 3: Компонент AddWaterButtons

### Задача 3.1: Создайте файл AddWaterButtons.jsx

В `src/components/AddWaterButtons.jsx`:

1. Компонент принимает props: `onAddWater`, `onReset`
2. Верните JSX с `button-group` (скопируйте из App.jsx)
3. В onClick кнопок используйте `onAddWater` вместо `handleAddWater`

**Почему onAddWater?**
Это соглашение: prop-функции начинаются с `on...` (onAddWater, onClick, onChange)

### Задача 3.2: Используйте компонент в App

В `App.jsx`:

1. Импортируйте компонент
2. Замените `button-group` на:
   ```javascript
   <AddWaterButtons
     onAddWater={handleAddWater}
     onReset={handleReset}
   />
   ```

## Шаг 4: Компонент WaterEntry

### Задача 4.1: Создайте файл WaterEntry.jsx

В `src/components/WaterEntry.jsx`:

1. Компонент принимает props: `entry`, `onDelete`
2. `entry` содержит: `id`, `amount`, `time`
3. Верните JSX одной записи (скопируйте `entry-item` из App.jsx)
4. В onClick кнопки удаления: `onClick={() => onDelete(entry.id)}`

### Задача 4.2: Добавьте propTypes (опционально)

Это хорошая практика - описывать типы props:

```javascript
// В начале файла:
import PropTypes from 'prop-types'

// После компонента:
WaterEntry.propTypes = {
  entry: PropTypes.shape({
    id: PropTypes.number.isRequired,
    amount: PropTypes.number.isRequired,
    time: PropTypes.string.isRequired
  }).isRequired,
  onDelete: PropTypes.func.isRequired
}
```

## Шаг 5: Компонент WaterHistory

### Задача 5.1: Создайте файл WaterHistory.jsx

В `src/components/WaterHistory.jsx`:

1. Импортируйте `WaterEntry`
2. Компонент принимает props: `entries`, `onDeleteEntry`
3. Если `entries` пустой, покажите "Нет записей"
4. Иначе используйте `map()` для рендера `WaterEntry`:
   ```javascript
   {entries.map((entry) => (
     <WaterEntry
       key={entry.id}
       entry={entry}
       onDelete={onDeleteEntry}
     />
   ))}
   ```

### Задача 5.2: Используйте компонент в App

В `App.jsx`:

1. Импортируйте компонент
2. Замените `history-container` на:
   ```javascript
   <WaterHistory
     entries={waterEntries}
     onDeleteEntry={handleDeleteEntry}
   />
   ```

## Шаг 6: Чистим App.jsx

### Задача 6.1: Проверьте структуру

Теперь `App.jsx` должен быть коротким и читаемым:

1. Импорты (useState, useEffect, компоненты)
2. Состояния и вспомогательные функции
3. Обработчики событий
4. JSX с компонентами (без больших блоков HTML)

## Шаг 7: Создаем CSS-модули (опционально)

Если хотите изолировать стили каждого компонента:

### Задача 7.1: Переименуйте CSS файлы

Например, создайте `WaterStats.module.css`:

```css
.container {
  background-color: white;
  /* остальные стили */
}
```

### Задача 7.2: Импортируйте стили

В компоненте:

```javascript
import styles from './WaterStats.module.css'

// В JSX:
<div className={styles.container}>
```

**Преимущества:**
- Стили не конфликтуют между компонентами
- Автоматическое добавление уникальных имен классов
- Легче поддерживать

## Проверьте результат

Приложение должно работать так же, как раньше, но:
- Код разделен на логические части
- Каждый компонент в своем файле
- App.jsx стал намного короче
- Компоненты можно переиспользовать

## Важные концепции

### 1. Props - это данные сверху вниз

```javascript
// Родитель передает:
<Child name="John" age={25} />

// Ребенок получает:
function Child({ name, age }) {
  return <div>{name}, {age}</div>
}
```

### 2. Callback props - события снизу вверх

```javascript
// Родитель:
function Parent() {
  const handleClick = (value) => {
    console.log(value)
  }
  return <Child onClick={handleClick} />
}

// Ребенок:
function Child({ onClick }) {
  return <button onClick={() => onClick('hello')}>Click</button>
}
```

### 3. Деструктуризация props

```javascript
// ❌ Без деструктуризации:
function Component(props) {
  return <div>{props.name}</div>
}

// ✅ С деструктуризацией:
function Component({ name }) {
  return <div>{name}</div>
}
```

### 4. Композиция компонентов

Компоненты могут содержать другие компоненты:

```javascript
function App() {
  return (
    <div>
      <Header />
      <Main />
      <Footer />
    </div>
  )
}
```

## Задание для самостоятельной работы

1. **Создайте компонент Header:**
   - Заголовок "Water Tracker"
   - Описание приложения
   - Текущая дата

2. **Создайте компонент ProgressBar:**
   - Выделите прогресс-бар в отдельный компонент
   - Props: `percentage`, `color`
   - Используйте в WaterStats

3. **Создайте компонент Button:**
   - Универсальная кнопка
   - Props: `onClick`, `children`, `variant` ('primary', 'danger', 'success')
   - Используйте в AddWaterButtons

4. **Добавьте компонент EmptyState:**
   - Показывается когда нет записей
   - Props: `message`, `icon`
   - Используйте в WaterHistory

## Частые ошибки

### Ошибка 1: Забыли передать props

```javascript
// ❌ Забыли передать:
<WaterStats />

// ✅ Передали все нужные props:
<WaterStats totalWater={1000} dailyGoal={2000} percentageComplete={50} />
```

### Ошибка 2: Неправильное имя prop

```javascript
// ❌ В компоненте используется другое имя:
<Button handleClick={doSomething} />
function Button({ onClick }) { ... }

// ✅ Имена совпадают:
<Button onClick={doSomething} />
function Button({ onClick }) { ... }
```

### Ошибка 3: Изменение props внутри компонента

```javascript
// ❌ Props read-only:
function Component({ count }) {
  count = count + 1 // Ошибка!
}

// ✅ Используйте состояние:
function Component({ initialCount }) {
  const [count, setCount] = useState(initialCount)
  setCount(count + 1)
}
```

### Ошибка 4: Неправильный export/import

```javascript
// ❌ Неправильно:
export const Component = () => { ... }
import Component from './Component' // Не сработает!

// ✅ Default export/import:
export default Component
import Component from './Component'

// ✅ Named export/import:
export const Component = () => { ... }
import { Component } from './Component'
```

## Что нового мы узнали?

- Принципы компонентной архитектуры
- Разделение большого компонента на маленькие
- Передача данных через props
- Передача функций через callback props
- Композиция компонентов
- Организация файловой структуры
- PropTypes для валидации props (опционально)
- CSS Modules для изоляции стилей (опционально)

## Что дальше?

В следующем уроке мы добавим навигацию по датам и научимся хранить историю за несколько дней!

---

**Предыдущий урок:** [Урок 5: История записей](./lesson-05.md)
**Следующий урок:** [Урок 7: История за несколько дней](./lesson-07.md)
