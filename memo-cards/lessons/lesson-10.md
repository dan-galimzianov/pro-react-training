# Урок 10: Оптимизация и деплой

## Цель урока

Довести приложение до production-качества: оптимизировать производительность, добавить обработку ошибок, улучшить доступность и задеплоить на GitHub Pages.

## Аналогия

Представьте запуск ракеты в космос:
- **Оптимизация** → уменьшение веса ракеты, чтобы она летела быстрее
- **Error Boundary** → система аварийного спасения при сбое
- **Accessibility** → панель управления доступна всем членам экипажа
- **SEO** → сигнальные маяки, чтобы ракету было видно из космоса
- **Деплой** → старт и вывод на орбиту

## Что будем делать?

- Оптимизируем производительность (React.memo, useCallback, useMemo)
- Добавим обработку ошибок (Error Boundary)
- Улучшим доступность (Accessibility / A11y)
- Настроим SEO оптимизацию
- Задеплоим на GitHub Pages

---

## Шаг 1: Оптимизация производительности

### Понимание проблемы

**Что происходит сейчас:**
При каждом изменении состояния (например, клик по кнопке "Следующая") React перерисовывает ВСЕ компоненты, даже те, props которых не изменились.

**Как это проверить:**
```javascript
// Добавьте в начало компонента FlashCard
console.log('FlashCard render')
```

Нажмите "Следующая" несколько раз → увидите многократный вывод в консоль, даже когда карточка не должна меняться.

---

### Задача 1.1: React.memo для компонентов

**Что делает React.memo:**
Это Higher Order Component (HOC), который мемоизирует компонент. Компонент перерисовывается ТОЛЬКО если его props изменились.

**Требования:**

Оберните следующие компоненты в `React.memo`:
- FlashCard
- ProgressBar
- Statistics
- Navigation
- CardActions (если есть)

**Как обернуть:**
```javascript
import React from 'react'

function MyComponent(props) {
  // ... компонент
}

export default React.memo(MyComponent)
```

**Подсказки:**
- Импортируйте React: `import React from 'react'`
- Оборачивайте при экспорте: `export default React.memo(ComponentName)`
- Не оборачивайте компоненты, которые всегда получают новые props

**Проверьте себя:**
- Когда НЕ нужно использовать React.memo?
- Что такое shallow comparison?
- Как проверить, помогла ли мемоизация?

---

### Задача 1.2: useCallback для функций

**Проблема:**
Каждый рендер создает НОВЫЕ функции → компоненты с React.memo всё равно перерисовываются, так как функция !== функция.

**Что делает useCallback:**
Возвращает мемоизированную версию callback функции. Функция пересоздается только если изменились зависимости.

**Требования:**

В `App.jsx` оберните следующие функции в `useCallback`:

1. **handleAddCard:**
   - Параметр: `newCard`
   - Действия: добавить карточку, закрыть модал
   - Зависимости: [] (пустой массив)
   - Используйте функциональное обновление: `setCards(prevCards => ...)`

2. **handleEditCard:**
   - Параметр: `updatedCard`
   - Действия: обновить карточку по id, закрыть модал, сбросить cardToEdit
   - Зависимости: []

3. **handleDeleteCard:**
   - Параметр: `cardId`
   - Действия: показать confirm, удалить карточку, удалить из learned, корректировать currentIndex если нужно
   - Зависимости: `[currentIndex, cards.length]`
   - Почему эти зависимости? → используем их значения напрямую

4. **handleNext:**
   - Действия: сбросить isFlipped, увеличить currentIndex (если не последняя)
   - Зависимости: `[cards.length]`

5. **handlePrevious:**
   - Действия: сбросить isFlipped, уменьшить currentIndex (если не первая)
   - Зависимости: []

6. **toggleLearned:**
   - Действия: добавить/удалить id текущей карточки из learnedCards
   - Зависимости: `[currentCard]`

**Синтаксис useCallback:**
```javascript
const handleSomething = useCallback((param) => {
  // действия
}, [зависимость1, зависимость2])
```

**Подсказки:**
- Импортируйте: `import { useCallback } from 'react'`
- Используйте функциональные обновления: `setState(prev => ...)`
- Минимизируйте зависимости для лучшей оптимизации

**Проверьте себя:**
- Почему лучше использовать `prevCards => ...` вместо прямого доступа к `cards`?
- Что произойдет, если не указать зависимости?
- Когда useCallback НЕ нужен?

---

### Задача 1.3: useMemo для вычислений

**Проблема:**
Тяжелые вычисления (фильтрация массивов, математика) выполняются при каждом рендере, даже если данные не изменились.

**Что делает useMemo:**
Мемоизирует РЕЗУЛЬТАТ вычисления. Пересчитывает только когда зависимости изменились.

**Требования:**

Оберните следующие вычисления в `useMemo`:

1. **currentCard:**
   - Вычисление: `cards[currentIndex]`
   - Зависимости: `[cards, currentIndex]`

2. **progressPercentage:**
   - Вычисление: `Math.round((learnedCount / totalCards) * 100)` или 0 если totalCards === 0
   - Зависимости: `[learnedCards.length, cards.length]`

3. **isCurrentCardLearned:**
   - Вычисление: проверка `learnedCards.includes(currentCard?.id)`
   - Зависимости: `[learnedCards, currentCard]`

4. **cardsStats (для режима обучения):**
   - Вычисление объекта с полями: total, new, difficult, review
   - Логика фильтрации:
     - total: количество всех карточек
     - new: карточки где correctCount и incorrectCount === 0
     - difficult: карточки с successRate < 0.5
     - review: карточки где nextReview <= Date.now()
   - Зависимости: `[cards]`

**Синтаксис useMemo:**
```javascript
const result = useMemo(() => {
  // вычисление
  return value
}, [зависимость1, зависимость2])
```

**Подсказки:**
- Импортируйте: `import { useMemo } from 'react'`
- Используйте для тяжелых операций: `.filter()`, `.map()`, математика
- Не используйте для простых присваиваний

**Проверьте себя:**
- В чем разница между useMemo и useCallback?
- Когда useMemo излишен?
- Как проверить, что оптимизация работает?

---

## Шаг 2: Error Boundary

### Задача 2.1: Создайте ErrorBoundary.jsx (Class Component)

**Проблема:**
Если в компоненте произойдет ошибка → всё приложение "упадет" (белый экран).

**Решение:**
Error Boundary - это React компонент, который ловит ошибки в дочерних компонентах.

**Важно:** Error Boundaries должны быть классовыми компонентами (React ограничение).

**Требования:**

1. **Создайте класс ErrorBoundary:**
   - Наследует `React.Component`
   - Импорты: `import React from 'react'` и `import './ErrorBoundary.css'`

2. **Constructor:**
   ```javascript
   constructor(props) {
     super(props)
     this.state = {
       hasError: false,
       error: null,
       errorInfo: null
     }
   }
   ```

3. **Статический метод getDerivedStateFromError:**
   - Принимает: `error`
   - Возвращает: `{ hasError: true }`
   - Назначение: обновить состояние при ошибке

4. **Метод componentDidCatch:**
   - Параметры: `error`, `errorInfo`
   - Действия:
     - Вывести в console.error: `'Error caught by boundary:'`, error, errorInfo
     - Установить состояние: `error` и `errorInfo`

5. **Метод render:**
   - Если `this.state.hasError === true`:
     - Показать экран ошибки с:
       - Заголовок: "😕 Что-то пошло не так"
       - Описание: "Произошла ошибка при отображении приложения."
       - Кнопка "Перезагрузить страницу" → onClick: `window.location.reload()`
       - Детали ошибки (только в dev):
         ```javascript
         {process.env.NODE_ENV === 'development' && this.state.error && (
           <details>
             <summary>Детали ошибки</summary>
             <pre>{this.state.error.toString()}</pre>
             <pre>{this.state.errorInfo?.componentStack}</pre>
           </details>
         )}
         ```
   - Иначе: вернуть `this.props.children`

**Подсказки:**
- Классовый компонент: `class Name extends React.Component { ... }`
- `static` методы вызываются без инстанса класса
- `process.env.NODE_ENV` === 'development' в dev, 'production' в production

**Проверьте себя:**
- Почему Error Boundary должен быть классом?
- Что такое componentStack?
- Какие ошибки Error Boundary НЕ ловит?

---

### Задача 2.2: Создайте стили ErrorBoundary.css

**Требования:**

1. **Контейнер `.error-boundary`:**
   - Минимальная высота: 100vh
   - Flexbox: центрирование по обеим осям
   - Padding: `var(--spacing-lg)`
   - Фон: `var(--background)`

2. **Содержимое `.error-content`:**
   - Выравнивание: center
   - Максимальная ширина: 500px

3. **Заголовок `.error-content h1`:**
   - Размер шрифта: 3rem
   - Отступ снизу: `var(--spacing-md)`

4. **Описание `.error-content p`:**
   - Цвет: `var(--text-secondary)`
   - Отступ снизу: `var(--spacing-lg)`
   - Размер шрифта: 1.1rem

5. **Кнопка `.error-reload-btn`:**
   - Padding: 1rem 2rem
   - Фон: `var(--primary)`
   - Цвет текста: белый
   - Скругление: `var(--border-radius)`
   - При hover: фон `var(--primary-dark)`, сдвиг вверх `translateY(-2px)`

6. **Детали ошибки `.error-details`:**
   - Отступ сверху: `var(--spacing-lg)`
   - Выравнивание текста: left
   - Фон: `var(--surface)`
   - Padding: `var(--spacing-md)`
   - Скругление: `var(--border-radius)`
   - Граница: 1px solid `var(--border)`

7. **Текст ошибки `.error-details pre`:**
   - Overflow по X: auto
   - Размер шрифта: 0.85rem
   - Цвет: `var(--danger)`

---

### Задача 2.3: Оберните App в ErrorBoundary

**Требования:**

В файле `main.jsx` (или `index.jsx`):

1. Импортируйте ErrorBoundary:
   ```javascript
   import ErrorBoundary from './components/ErrorBoundary'
   ```

2. Оберните `<App />` в `<ErrorBoundary>`:
   ```javascript
   <React.StrictMode>
     <ErrorBoundary>
       <App />
     </ErrorBoundary>
   </React.StrictMode>
   ```

**Проверка работы:**
Добавьте в любой компонент намеренную ошибку:
```javascript
throw new Error('Test error')
```

Должен появиться экран ошибки вместо белой страницы.

---

### Задача 2.4: Безопасный localStorage

**Проблема:**
localStorage может быть недоступен (режим инкогнито, переполнение, ошибки браузера) → приложение упадет.

**Решение:**
Обернуть все обращения к localStorage в try-catch.

**Требования:**

Создайте файл `src/utils/safeStorage.js` с объектом, содержащим 4 метода:

1. **getItem(key, defaultValue):**
   - try:
     - Получить item из localStorage
     - Вернуть item или defaultValue если item === null
   - catch:
     - Вывести ошибку в console.error
     - Вернуть defaultValue

2. **setItem(key, value):**
   - try:
     - Сохранить в localStorage
     - Вернуть true
   - catch:
     - Вывести ошибку в console.error
     - Вернуть false

3. **removeItem(key):**
   - try:
     - Удалить из localStorage
     - Вернуть true
   - catch:
     - Вывести ошибку в console.error
     - Вернуть false

4. **clear():**
   - try:
     - Очистить весь localStorage
     - Вернуть true
   - catch:
     - Вывести ошибку в console.error
     - Вернуть false

**Экспортируйте:**
```javascript
export const safeStorage = {
  getItem,
  setItem,
  removeItem,
  clear
}
```

**Подсказки:**
- Синтаксис try-catch:
  ```javascript
  try {
    // код
  } catch (error) {
    console.error('Message:', error)
  }
  ```
- Можно использовать стрелочные функции или обычные

**Использование:**
Замените во всех файлах:
- `localStorage.getItem()` → `safeStorage.getItem()`
- `localStorage.setItem()` → `safeStorage.setItem()`
- И т.д.

**Проверьте себя:**
- Что произойдет, если localStorage заполнен?
- Почему важно возвращать defaultValue?

---

## Шаг 3: Accessibility (A11y)

### Задача 3.1: Добавьте ARIA атрибуты

**Что такое ARIA:**
Accessible Rich Internet Applications - набор атрибутов для улучшения доступности веб-приложений для людей с ограниченными возможностями (скрин-ридеры).

**Требования:**

1. **FlashCard.jsx (div карточки):**
   - `role="button"` - элемент ведет себя как кнопка
   - `tabIndex={0}` - элемент доступен через Tab
   - `aria-label={isFlipped ? 'Карточка показывает ответ' : 'Карточка показывает вопрос'}`
   - Обработчик `onKeyPress`:
     - Если нажат Enter или Space:
       - `e.preventDefault()`
       - Вызвать handleFlip

2. **ProgressBar.jsx (div прогресс-бара):**
   - `role="progressbar"`
   - `aria-valuenow={current}` - текущее значение
   - `aria-valuemin={1}` - минимум
   - `aria-valuemax={total}` - максимум
   - `aria-label={`Карточка ${current} из ${total}`}`

3. **Navigation.jsx (кнопки):**
   - Кнопка "Предыдущая": `aria-label="Перейти к предыдущей карточке"`
   - Кнопка "Следующая": `aria-label="Перейти к следующей карточке"`

4. **Modal.jsx (оверлей):**
   - `role="dialog"`
   - `aria-modal={true}`
   - `aria-labelledby="modal-title"` (если есть заголовок с id="modal-title")

**Подсказки:**
- role описывает тип элемента
- aria-label добавляет текстовое описание
- aria-valuenow/min/max для прогресс-баров и слайдеров

**Проверьте себя:**
- Почему важна доступность?
- Как проверить ARIA атрибуты?
- Что такое скрин-ридер?

---

### Задача 3.2: Клавиатурная навигация

**Проблема:**
Пользователи без мыши (или с ограниченными возможностями) не могут взаимодействовать с приложением.

**Требования:**

1. **Все интерактивные элементы доступны через Tab:**
   - Кнопки
   - Ссылки
   - Inputs
   - Карточки (если кликабельны)

2. **Enter/Space активируют элементы:**
   - Для карточки (флип)
   - Для кнопок (если это div с role="button")

3. **Escape закрывает модалы:**
   - Добавьте в Modal.jsx:
     ```javascript
     useEffect(() => {
       const handleEscape = (e) => {
         if (e.key === 'Escape') {
           onClose()
         }
       }
       window.addEventListener('keydown', handleEscape)
       return () => window.removeEventListener('keydown', handleEscape)
     }, [onClose])
     ```

4. **Arrow keys для навигации (опционально):**
   - ← (ArrowLeft) → предыдущая карточка
   - → (ArrowRight) → следующая карточка

**Подсказки:**
- `tabIndex={0}` делает элемент focusable
- `tabIndex={-1}` убирает из Tab order
- Событие `onKeyDown` или `onKeyPress`

**Проверьте себя:**
- Попробуйте использовать приложение только с клавиатуры
- Все ли элементы доступны?

---

### Задача 3.3: Focus styles

**Проблема:**
Пользователь не видит, на каком элементе фокус.

**Требования в `index.css`:**

1. **Убрать стандартный outline (для всех):**
   ```css
   *:focus {
     outline: none;
   }
   ```

2. **Добавить кастомный focus-visible:**
   - Для всех элементов с `:focus-visible`:
     - outline: 2px solid `var(--primary)`
     - outline-offset: 2px
     - border-radius: 4px

3. **Для кнопок дополнительно:**
   - `button:focus-visible`:
     - outline: 2px solid `var(--primary)`
     - outline-offset: 2px

**Что такое :focus-visible:**
Псевдокласс, который срабатывает только при фокусе с клавиатуры (не при клике мышью).

**Проверьте себя:**
- Чем `:focus` отличается от `:focus-visible`?
- Почему нельзя просто убрать outline?

---

## Шаг 4: SEO и Meta теги

### Задача 4.1: Обновите index.html

**Требования:**

Добавьте в `<head>` следующие meta теги:

1. **Базовые SEO:**
   - `<meta name="description" content="...">`
     - Описание приложения (макс 160 символов)
   - `<meta name="keywords" content="...">`
     - Ключевые слова через запятую
   - `<meta name="author" content="Your Name">`

2. **Open Graph (для социальных сетей):**
   - `<meta property="og:type" content="website">`
   - `<meta property="og:title" content="Memo Cards - Учись эффективно">`
   - `<meta property="og:description" content="...">`
   - `<meta property="og:image" content="/og-image.png">`

3. **Twitter Card:**
   - `<meta name="twitter:card" content="summary_large_image">`
   - `<meta name="twitter:title" content="...">`
   - `<meta name="twitter:description" content="...">`
   - `<meta name="twitter:image" content="/twitter-image.png">`

4. **Тема:**
   - `<meta name="theme-color" content="#6366F1">`
   - `<meta name="color-scheme" content="light dark">`

5. **Иконки:**
   - `<link rel="icon" type="image/svg+xml" href="/icon.svg">`
   - `<link rel="apple-touch-icon" href="/apple-touch-icon.png">`

6. **Заголовок:**
   - `<title>Memo Cards - Учись эффективно</title>`

**Проверьте себя:**
- Зачем нужны Open Graph теги?
- Что такое Twitter Card?
- Как проверить, как выглядит ссылка в соцсетях?

---

### Задача 4.2: Создайте manifest.json

**Что это:**
Web App Manifest - JSON файл, который описывает веб-приложение как "устанавливаемое" (PWA).

**Требования:**

Создайте `public/manifest.json` со следующей структурой:

```json
{
  "name": "...",           // Полное название
  "short_name": "...",     // Короткое название (макс 12 символов)
  "description": "...",
  "start_url": "/",
  "display": "standalone", // Открывается как нативное приложение
  "background_color": "#F8FAFC",
  "theme_color": "#6366F1",
  "orientation": "portrait",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

**Добавьте в index.html:**
```html
<link rel="manifest" href="/manifest.json">
```

**Подсказки:**
- `display: standalone` скрывает адресную строку браузера
- `purpose: maskable` позволяет адаптировать иконку под разные устройства

**Проверьте себя:**
- Что такое PWA?
- Как проверить manifest.json?

---

## Шаг 5: Деплой на GitHub Pages

### Задача 5.1: Установите gh-pages

**Команда:**
```bash
npm install --save-dev gh-pages
```

**Что это:**
Пакет для публикации приложения на GitHub Pages из папки `dist`.

---

### Задача 5.2: Настройте vite.config.js

**Требования:**

Обновите файл `vite.config.js`:

1. **Импорты:**
   ```javascript
   import { defineConfig } from 'vite'
   import react from '@vitejs/plugin-react'
   ```

2. **Конфигурация:**
   ```javascript
   export default defineConfig({
     plugins: [react()],
     base: '/название-репозитория/', // Замените!
     build: {
       outDir: 'dist',
       sourcemap: false,
       minify: 'terser'
     }
   })
   ```

**Важно:**
- `base` должен соответствовать имени репозитория на GitHub
- Например, если репозиторий: `https://github.com/user/memo-cards-app`
- То `base: '/memo-cards-app/'`
- **НЕ ЗАБУДЬТЕ** слеши в начале и конце!

**Опционально (удаление console.log в production):**
```javascript
build: {
  // ...
  terserOptions: {
    compress: {
      drop_console: true,
      drop_debugger: true
    }
  }
}
```

**Проверьте себя:**
- Что произойдет, если `base` неправильный?
- Зачем нужен `sourcemap: false`?

---

### Задача 5.3: Добавьте скрипты в package.json

**Требования:**

В `package.json`, в секции `"scripts"`, добавьте:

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

**Объяснение:**
- `dev` - запуск dev сервера
- `build` - сборка production версии
- `preview` - просмотр собранной версии локально
- `predeploy` - автоматически запустится перед `deploy`
- `deploy` - публикация папки `dist` на GitHub Pages

---

### Задача 5.4: Создайте Git репозиторий (если еще нет)

**Команды:**

1. **Инициализация:**
   ```bash
   git init
   ```

2. **Создайте .gitignore:**
   Создайте файл `.gitignore` в корне проекта:
   ```
   node_modules/
   dist/
   .env
   .DS_Store
   ```

3. **Первый коммит:**
   ```bash
   git add .
   git commit -m "Initial commit: Memo Cards app"
   ```

---

### Задача 5.5: Создайте репозиторий на GitHub

**Шаги:**

1. Перейдите на https://github.com
2. Нажмите "New repository" (зеленая кнопка)
3. Название: `memo-cards-app` (или любое другое)
4. Описание: опционально
5. Public или Private: на ваш выбор
6. **НЕ** добавляйте README, .gitignore, license (у вас уже есть)
7. Нажмите "Create repository"

---

### Задача 5.6: Подключите удаленный репозиторий

**Команды:**

```bash
git remote add origin https://github.com/ваш-username/memo-cards-app.git
git branch -M main
git push -u origin main
```

**Замените:**
- `ваш-username` → ваш GitHub username
- `memo-cards-app` → имя вашего репозитория

---

### Задача 5.7: Деплой

**Команда:**
```bash
npm run deploy
```

**Что происходит:**
1. Запустится `predeploy` → соберет приложение (`npm run build`)
2. Создастся папка `dist` с готовыми файлами
3. `gh-pages` создаст ветку `gh-pages`
4. Загрузит содержимое `dist` в эту ветку
5. Запушит на GitHub

**Ожидайте:** "Published" в конце вывода.

---

### Задача 5.8: Настройте GitHub Pages

**Шаги:**

1. Откройте ваш репозиторий на GitHub
2. Settings → Pages (в левом меню)
3. В "Source":
   - Branch: выберите `gh-pages`
   - Folder: `/ (root)`
4. Нажмите "Save"

**Подождите 1-3 минуты.**

Приложение будет доступно по адресу:
```
https://ваш-username.github.io/memo-cards-app/
```

**Проверьте:**
- Откройте URL
- Приложение загружается?
- Все стили применены?
- localStorage работает?

---

## Шаг 6: Чек-лист перед деплоем

Пройдитесь по этому списку перед финальным деплоем:

### Функциональность
- [ ] Все фичи работают без ошибок
- [ ] localStorage сохраняет данные
- [ ] Формы валидируют ввод
- [ ] Модалы открываются/закрываются
- [ ] Навигация работает корректно
- [ ] Режим обучения функционирует
- [ ] Статистика отображается правильно

### Производительность
- [ ] React.memo для часто рендерящихся компонентов
- [ ] useCallback для функций-пропсов
- [ ] useMemo для тяжелых вычислений
- [ ] Нет warning'ов в консоли
- [ ] Lighthouse score > 90 (в DevTools → Lighthouse)

### Код качество
- [ ] Error Boundary установлен
- [ ] localStorage обернут в try-catch
- [ ] Код разбит на компоненты
- [ ] Нет дублирования кода
- [ ] Именование понятное и консистентное

### Accessibility
- [ ] ARIA атрибуты добавлены
- [ ] Keyboard navigation работает
- [ ] Focus states видны
- [ ] Контраст цветов достаточный
- [ ] Приложение работает со скрин-ридером

### Адаптивность
- [ ] Работает на Desktop (1920px)
- [ ] Работает на Tablet (768px)
- [ ] Работает на Mobile (375px)
- [ ] Touch-friendly на мобильных
- [ ] Темная тема работает корректно

### SEO
- [ ] Meta теги добавлены
- [ ] manifest.json создан
- [ ] favicon добавлен
- [ ] Open Graph теги настроены
- [ ] Title осмысленный

### Деплой
- [ ] vite.config.js настроен (`base` правильный)
- [ ] GitHub Pages включен
- [ ] Приложение открывается по URL
- [ ] Все ассеты загружаются
- [ ] Нет ошибок 404

---

## Частые проблемы при деплое

### Проблема 1: Пустая страница после деплоя

**Симптом:** Открываете URL → белая страница, в консоли ошибки 404.

**Причина:** Неправильный `base` в vite.config.js.

**Решение:**
```javascript
// ✅ Правильно (обратите внимание на слеши):
base: '/memo-cards-app/'

// ❌ Неправильно:
base: 'memo-cards-app'    // нет слешей
base: '/memo-cards-app'   // нет слеша в конце
base: 'memo-cards-app/'   // нет слеша в начале
```

Пересоберите и задеплойте заново: `npm run deploy`

---

### Проблема 2: Стили не загружаются

**Симптом:** Приложение открывается, но без стилей (некрасивое).

**Причина:** Те же - неправильный `base`.

**Решение:** См. Проблему 1.

---

### Проблема 3: localStorage не работает

**Симптом:** Карточки не сохраняются после перезагрузки.

**Причина:**
- GitHub Pages использует HTTPS
- localStorage может быть заблокирован

**Решение:**
- Проверьте DevTools → Application → Local Storage
- Проверьте, нет ли ошибок в консоли
- Убедитесь, что используете `safeStorage` с try-catch

---

### Проблема 4: 404 при перезагрузке страницы

**Симптом:** Приложение работает, но при перезагрузке страницы → 404.

**Причина:** GitHub Pages не поддерживает SPA routing (если используете react-router).

**Решение (для SPA с роутингом):**
Создайте `public/404.html`:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <script>
      sessionStorage.redirect = location.href;
    </script>
    <meta http-equiv="refresh" content="0;URL='/'">
  </head>
</html>
```

Для нашего приложения (без роутинга) это не актуально.

---

### Проблема 5: gh-pages ветка не создается

**Симптом:** `npm run deploy` завершается с ошибкой.

**Причина:**
- gh-pages не установлен
- Нет прав на push

**Решение:**
1. Проверьте установку: `npm list gh-pages`
2. Переустановите: `npm install --save-dev gh-pages`
3. Проверьте git credentials: `git config --list`
4. Попробуйте снова: `npm run deploy`

---

## Оптимизация bundle size (Опционально)

### Задача: Анализ размера bundle

**Установите visualizer:**
```bash
npm install --save-dev rollup-plugin-visualizer
```

**Добавьте в vite.config.js:**
```javascript
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    react(),
    visualizer({ open: true })
  ],
})
```

**Соберите проект:**
```bash
npm run build
```

Откроется график с визуализацией размеров bundle.

**Что искать:**
- Большие библиотеки (можно заменить на легковесные?)
- Дублированный код
- Неиспользуемые зависимости

---

## Важные концепции

### 1. React.memo, useCallback, useMemo

**React.memo:**
- Мемоизирует компонент
- Перерисовка только при изменении props
- Shallow comparison

**useCallback:**
- Мемоизирует функцию
- Функция пересоздается только при изменении зависимостей
- Используется с React.memo

**useMemo:**
- Мемоизирует результат вычисления
- Пересчитывается только при изменении зависимостей
- Для тяжелых операций

**Когда использовать:**
- React.memo: компоненты в списках, часто рендерящиеся
- useCallback: функции-пропсы для мемоизированных компонентов
- useMemo: дорогие вычисления, фильтрация больших массивов

**Когда НЕ использовать:**
- Простые компоненты
- Редко рендерящиеся компоненты
- Простые вычисления (a + b)

---

### 2. Error Boundary

**Что ловит:**
- Ошибки рендера
- Ошибки lifecycle методов
- Ошибки в конструкторе

**Что НЕ ловит:**
- Ошибки в event handlers (используйте try-catch)
- Асинхронный код (setTimeout, promises)
- Server-side rendering
- Ошибки в самом Error Boundary

**Best practices:**
- Один Error Boundary на всё приложение (root level)
- Или несколько для разных секций
- Логирование ошибок в сервис (Sentry, LogRocket)

---

### 3. Accessibility

**ARIA (Accessible Rich Internet Applications):**
- role: определяет тип элемента
- aria-label: текстовое описание
- aria-labelledby: связь с другим элементом
- aria-describedby: дополнительное описание

**WCAG (Web Content Accessibility Guidelines):**
- Уровни: A, AA, AAA
- AA - минимум для production
- Проверка контраста: https://webaim.org/resources/contrastchecker/

**Keyboard navigation:**
- Tab - переход между элементами
- Enter/Space - активация
- Escape - закрытие модалов
- Arrow keys - навигация в списках

---

### 4. SEO

**Ключевые факторы:**
- Title (макс 60 символов)
- Description (макс 160 символов)
- Keywords (10-15 ключевых слов)
- Semantic HTML (h1, h2, nav, main, footer)
- Open Graph для соцсетей

**Tools для проверки:**
- Lighthouse (в DevTools)
- Google Search Console
- Facebook Sharing Debugger
- Twitter Card Validator

---

### 5. GitHub Pages

**Ограничения:**
- Статические сайты только
- Без серверной логики
- 100 MB лимит размера сайта
- 100 GB bandwidth/month
- 10 builds/hour

**Альтернативы:**
- Vercel (лучше для Next.js)
- Netlify (лучше CI/CD)
- Cloudflare Pages
- AWS S3 + CloudFront

---

## Что нового мы узнали?

- ✅ Оптимизация React: React.memo, useCallback, useMemo
- ✅ Error Boundary для обработки ошибок
- ✅ Безопасная работа с localStorage
- ✅ Accessibility: ARIA атрибуты, клавиатурная навигация
- ✅ SEO оптимизация: meta теги, Open Graph
- ✅ PWA манифест
- ✅ Деплой на GitHub Pages
- ✅ Отладка проблем деплоя
- ✅ Анализ bundle size

---

## Поздравляем! 🎉

Вы создали полноценное React-приложение с:

- ✅ Управлением состоянием (useState, useEffect)
- ✅ Сохранением данных в localStorage
- ✅ Компонентной архитектурой
- ✅ CRUD операциями
- ✅ Режимом обучения с интервальным повторением
- ✅ Адаптивным дизайном и темной темой
- ✅ Оптимизацией производительности
- ✅ Обработкой ошибок
- ✅ Доступностью (A11y)
- ✅ SEO оптимизацией
- ✅ Деплоем на GitHub Pages

**Это полноценный production-ready проект!**

---

## Дальнейшие шаги

### 1. Backend интеграция

**Firebase:**
- Firestore для хранения карточек
- Firebase Auth для авторизации
- Синхронизация между устройствами

**Supabase:**
- PostgreSQL база данных
- Row Level Security
- Realtime subscriptions

### 2. Продвинутые фичи

- **Экспорт/импорт:**
  - Anki decks (.apkg)
  - CSV файлы
  - JSON backup

- **Мультимедиа:**
  - Изображения на карточках
  - Аудио произношение (Web Speech API)
  - Видео объяснения

- **Совместная работа:**
  - Публичные колоды
  - Шаринг между пользователями
  - Рейтинг и комментарии

### 3. Аналитика и метрики

- **Google Analytics:**
  - Отслеживание пользователей
  - События (создание карточки, обучение)
  - Конверсии

- **Внутренняя аналитика:**
  - Кривая забывания (Forgetting Curve)
  - Время на карточку
  - Сложность по темам

### 4. Mobile приложение

- **React Native:**
  - iOS и Android из одной кодовой базы
  - Оффлайн режим
  - Push уведомления

- **PWA улучшения:**
  - Service Workers для оффлайн
  - Install prompt
  - Background Sync

### 5. Gamification

- Achievements (достижения)
- Streaks (серии дней подряд)
- Leaderboards (таблица лидеров)
- XP и уровни

---

## Полезные ресурсы

### Документация
- [React Docs](https://react.dev/) - официальная документация React
- [Vite Docs](https://vitejs.dev/) - документация Vite
- [MDN Web Docs](https://developer.mozilla.org/) - справочник по Web технологиям

### Обучение
- [Web.dev](https://web.dev/) - лучшие практики веб-разработки от Google
- [A11y Project](https://www.a11yproject.com/) - гайды по доступности

### Tools
- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - аудит производительности
- [React DevTools](https://react.dev/learn/react-developer-tools) - инструменты для отладки React
- [Bundle Phobia](https://bundlephobia.com/) - проверка размера npm пакетов

### Community
- [React Discord](https://discord.gg/react) - сообщество React разработчиков
- [Stack Overflow](https://stackoverflow.com/questions/tagged/reactjs) - вопросы и ответы
- [Dev.to](https://dev.to/t/react) - статьи и туториалы

---

**Удачи в разработке! 🚀**

Вы прошли путь от простой карточки до полноценного приложения. Продолжайте учиться, экспериментировать и создавать!

---

**Предыдущий урок:** [Урок 9: Адаптивный дизайн](./lesson-09.md)
