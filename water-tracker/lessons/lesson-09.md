# Урок 9: Стилизация и адаптивный дизайн

## Цель урока

Научиться создавать красивый адаптивный интерфейс, который хорошо выглядит на всех устройствах.

## Что будем делать?

- Улучшим внешний вид всех компонентов
- Добавим адаптивность для мобильных устройств
- Добавим анимации и переходы
- Создадим единую цветовую схему

## Шаг 1: Создаем цветовую схему

### Задача 1.1: Создайте CSS переменные

В `src/index.css` добавьте CSS-переменные в `:root`:

```css
:root {
  /* Основные цвета */
  --primary-color: #2196F3;
  --primary-dark: #1976D2;
  --primary-light: #BBDEFB;

  /* Дополнительные цвета */
  --success-color: #4CAF50;
  --danger-color: #f44336;
  --warning-color: #FF9800;

  /* Нейтральные цвета */
  --text-primary: #333;
  --text-secondary: #666;
  --text-muted: #999;
  --background: #f5f5f5;
  --surface: #ffffff;

  /* Тени */
  --shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 4px 8px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 8px 16px rgba(0, 0, 0, 0.15);

  /* Скругления */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;

  /* Отступы */
  --spacing-xs: 0.5rem;
  --spacing-sm: 1rem;
  --spacing-md: 1.5rem;
  --spacing-lg: 2rem;
}
```

### Задача 1.2: Замените все цвета на переменные

Пройдитесь по всем CSS файлам и замените жестко заданные цвета:

```css
/* ❌ Было: */
background-color: #2196F3;

/* ✅ Стало: */
background-color: var(--primary-color);
```

## Шаг 2: Добавляем анимации

### Задача 2.1: Создайте файл animations.css

В `src/animations.css` добавьте keyframes:

```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideIn {
  from {
    transform: translateX(-20px);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}
```

### Задача 2.2: Импортируйте animations.css

В `App.jsx` добавьте импорт:

```javascript
import './animations.css'
```

### Задача 2.3: Применение анимаций к компонентам

Добавьте классы с анимациями:

1. **Для `.water-counter`:**
   ```css
   animation: fadeIn 0.5s ease-out;
   ```

2. **Для `.entry-item`:**
   ```css
   animation: slideIn 0.3s ease-out;
   animation-fill-mode: both;
   ```

3. **Для кнопки при hover:**
   ```css
   .add-button:hover {
     animation: pulse 0.5s ease-in-out;
   }
   ```

## Шаг 3: Адаптивный дизайн

### Задача 3.1: Добавьте media queries

В `App.css` добавьте адаптивность:

1. **Для планшетов (max-width: 768px):**
   ```css
   @media (max-width: 768px) {
     .App {
       padding: var(--spacing-sm);
     }

     .charts-grid {
       grid-template-columns: 1fr;
     }

     .button-group {
       flex-direction: column;
     }

     .add-button {
       width: 100%;
     }
   }
   ```

2. **Для мобильных (max-width: 480px):**
   ```css
   @media (max-width: 480px) {
     h1 {
       font-size: 2rem;
     }

     .count {
       font-size: 2.5rem;
     }

     .chart-container {
       height: 250px;
     }
   }
   ```

### Задача 3.2: Адаптивная навигация по датам

В `DateNavigator` сделайте кнопки меньше на мобильных:

```css
@media (max-width: 480px) {
  .date-navigator button {
    padding: 0.5rem;
    font-size: 0.9rem;
  }

  .date-navigator .date-text {
    font-size: 1rem;
  }
}
```

## Шаг 4: Улучшаем кнопки

### Задача 4.1: Создайте универсальный компонент Button

В `src/components/Button.jsx`:

1. Props: `children`, `onClick`, `variant`, `size`, `disabled`
2. Варианты: 'primary', 'success', 'danger', 'outline'
3. Размеры: 'small', 'medium', 'large'

**Пример:**
```javascript
function Button({
  children,
  onClick,
  variant = 'primary',
  size = 'medium',
  disabled = false
}) {
  return (
    <button
      className={`button button--${variant} button--${size}`}
      onClick={onClick}
      disabled={disabled}
    >
      {children}
    </button>
  )
}
```

### Задача 4.2: Стили для Button

Создайте `Button.module.css`:

1. Базовые стили для `.button`
2. Модификаторы для вариантов: `.button--primary`, `.button--success`, и т.д.
3. Модификаторы для размеров: `.button--small`, `.button--medium`, `.button--large`

**Пример:**
```css
.button {
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
}

.button--primary {
  background-color: var(--primary-color);
  color: white;
}

.button--primary:hover {
  background-color: var(--primary-dark);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}
```

## Шаг 5: Добавляем индикаторы загрузки

### Задача 5.1: Создайте компонент Loader

В `src/components/Loader.jsx`:

1. Простой спиннер загрузки
2. Используйте CSS анимацию

**HTML:**
```javascript
function Loader() {
  return (
    <div className="loader">
      <div className="spinner"></div>
    </div>
  )
}
```

**CSS:**
```css
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.spinner {
  border: 4px solid var(--primary-light);
  border-top: 4px solid var(--primary-color);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
}
```

## Шаг 6: Улучшаем прогресс-бар

### Задача 6.1: Добавьте градиент и анимацию

В стилях прогресс-бара:

1. Градиентная заливка:
   ```css
   background: linear-gradient(
     90deg,
     var(--primary-color),
     var(--primary-light)
   );
   ```

2. Анимация при заполнении:
   ```css
   transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
   ```

3. Эффект "блеска":
   ```css
   .progress-fill::after {
     content: '';
     position: absolute;
     top: 0;
     left: 0;
     right: 0;
     bottom: 0;
     background: linear-gradient(
       90deg,
       transparent,
       rgba(255, 255, 255, 0.3),
       transparent
     );
     animation: shimmer 2s infinite;
   }

   @keyframes shimmer {
     0% { transform: translateX(-100%); }
     100% { transform: translateX(100%); }
   }
   ```

## Шаг 7: Добавляем тостовые уведомления

### Задача 7.1: Создайте компонент Toast

В `src/components/Toast.jsx`:

1. Компонент для показа уведомлений
2. Props: `message`, `type`, `onClose`
3. Автоматически закрывается через 3 секунды

**Пример:**
```javascript
function Toast({ message, type, onClose }) {
  useEffect(() => {
    const timer = setTimeout(onClose, 3000)
    return () => clearTimeout(timer)
  }, [onClose])

  return (
    <div className={`toast toast--${type}`}>
      {message}
      <button onClick={onClose}>×</button>
    </div>
  )
}
```

### Задача 7.2: Стилизуйте Toast

```css
.toast {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 1rem 1.5rem;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-lg);
  animation: slideIn 0.3s ease-out;
  z-index: 1000;
}

.toast--success {
  background-color: var(--success-color);
  color: white;
}

.toast--error {
  background-color: var(--danger-color);
  color: white;
}
```

## Проверьте результат

Приложение должно:
- Иметь единую цветовую схему
- Плавные анимации при появлении элементов
- Адаптивный дизайн на всех устройствах
- Красивые кнопки с эффектами наведения
- Анимированный прогресс-бар
- Тостовые уведомления

## Важные концепции

### 1. CSS переменные

```css
:root {
  --color: #2196F3;
}

.element {
  color: var(--color);
}
```

### 2. CSS анимации

```css
@keyframes name {
  from { ... }
  to { ... }
}

.element {
  animation: name 1s ease-in-out;
}
```

### 3. Media queries

```css
@media (max-width: 768px) {
  /* Стили для экранов до 768px */
}
```

### 4. Transition vs Animation

- **transition** - переход между состояниями (hover, focus)
- **animation** - самостоятельная анимация с keyframes

## Задание для самостоятельной работы

1. **Добавьте темную тему:**
   - Создайте второй набор CSS переменных
   - Кнопка переключения темы
   - Сохраняйте выбор в localStorage

2. **Добавьте skeleton screens:**
   - Показывайте пока данные загружаются
   - Анимация "пульсации"

3. **Улучшите анимации:**
   - Stagger анимация для списка записей
   - Используйте `animation-delay`

4. **Добавьте жесты для мобильных:**
   - Swipe для переключения дней
   - Используйте touch events

## Частые ошибки

### Ошибка 1: Забыли fallback для CSS переменных

```css
/* ❌ Если переменная не определена, свойство не применится:*/
color: var(--undefined-color);

/* ✅ С fallback:*/
color: var(--undefined-color, #333);
```

### Ошибка 2: Слишком много анимаций

```css
/* ❌ Перегруженный интерфейс:*/
* {
  animation: bounce 1s infinite;
}

/* ✅ Умеренное использование:*/
.new-item {
  animation: fadeIn 0.3s ease-out;
}
```

## Что нового мы узнали?

- CSS переменные для управления темой
- CSS анимации и keyframes
- Адаптивный дизайн с media queries
- Создание переиспользуемых компонентов UI
- Работа с transitions и animations
- Тостовые уведомления

## Что дальше?

Финальный урок! Соберем все вместе и добавим последние улучшения.

---

**Предыдущий урок:** [Урок 8: Графики с Chart.js](./lesson-08.md)
**Следующий урок:** [Урок 10: Финальные улучшения и best practices](./lesson-10.md)
