# Урок 10: Финальные улучшения и best practices

## Цель урока

Довести приложение до продакшн-качества: оптимизация, обработка ошибок, accessibility, и deployment.

## Что будем делать?

- Оптимизация производительности
- Обработка ошибок
- Доступность (accessibility)
- Настройка цели воды
- Подготовка к деплою

## Шаг 1: Оптимизация производительности

### Задача 1.1: Используйте React.memo для компонентов

Оберните компоненты, которые рендерятся часто, в `React.memo`:

```javascript
import React from 'react'

function WaterEntry({ entry, onDelete }) {
  // ...
}

export default React.memo(WaterEntry)
```

**Когда использовать:**
- Компоненты в списках (WaterEntry)
- Компоненты с тяжелыми вычислениями
- Компоненты, которые редко меняются

### Задача 1.2: Используйте useCallback для функций

В `App.jsx` оберните обработчики в `useCallback`:

```javascript
import { useState, useEffect, useCallback } from 'react'

const handleAddWater = useCallback((amount) => {
  // код функции
}, [waterEntries, currentDate])

const handleDeleteEntry = useCallback((id) => {
  // код функции
}, [waterEntries, currentDate])
```

**Почему это важно:**
- Предотвращает пересоздание функций при каждом рендере
- Уменьшает ненужные ре-рендеры дочерних компонентов

### Задача 1.3: Используйте useMemo для вычислений

Для тяжелых вычислений используйте `useMemo`:

```javascript
import { useMemo } from 'react'

const totalWater = useMemo(() => {
  return todayEntries.reduce((sum, entry) => sum + entry.amount, 0)
}, [todayEntries])

const percentageComplete = useMemo(() => {
  return Math.min((totalWater / dailyGoal) * 100, 100)
}, [totalWater, dailyGoal])
```

## Шаг 2: Обработка ошибок

### Задача 2.1: Создайте Error Boundary

В `src/components/ErrorBoundary.jsx`:

```javascript
import React from 'react'

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props)
    this.state = { hasError: false, error: null }
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error }
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo)
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h2>Что-то пошло не так</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => window.location.reload()}>
            Перезагрузить страницу
          </button>
        </div>
      )
    }

    return this.props.children
  }
}

export default ErrorBoundary
```

### Задача 2.2: Оберните App в ErrorBoundary

В `main.jsx`:

```javascript
<React.StrictMode>
  <ErrorBoundary>
    <App />
  </ErrorBoundary>
</React.StrictMode>
```

### Задача 2.3: Добавьте try-catch для localStorage

Создайте безопасные обертки:

```javascript
const safeLocalStorage = {
  getItem: (key) => {
    try {
      return localStorage.getItem(key)
    } catch (error) {
      console.error('LocalStorage get error:', error)
      return null
    }
  },
  setItem: (key, value) => {
    try {
      localStorage.setItem(key, value)
    } catch (error) {
      console.error('LocalStorage set error:', error)
    }
  }
}
```

## Шаг 3: Accessibility (A11y)

### Задача 3.1: Добавьте ARIA атрибуты

1. **Для кнопок:**
   ```javascript
   <button
     aria-label="Добавить 250 мл воды"
     onClick={() => handleAddWater(250)}
   >
     + 250 мл
   </button>
   ```

2. **Для прогресс-бара:**
   ```javascript
   <div
     role="progressbar"
     aria-valuenow={percentageComplete}
     aria-valuemin={0}
     aria-valuemax={100}
     aria-label="Прогресс выполнения дневной цели"
   >
     {/* содержимое */}
   </div>
   ```

3. **Для списка записей:**
   ```javascript
   <ul role="list" aria-label="История выпитой воды">
     {entries.map(entry => (
       <li key={entry.id}>{/* ... */}</li>
     ))}
   </ul>
   ```

### Задача 3.2: Улучшите навигацию с клавиатуры

1. Проверьте, что все интерактивные элементы доступны через Tab
2. Добавьте focus-visible стили:
   ```css
   button:focus-visible {
     outline: 2px solid var(--primary-color);
     outline-offset: 2px;
   }
   ```

3. Добавьте keyboard shortcuts (опционально):
   ```javascript
   useEffect(() => {
     const handleKeyPress = (e) => {
       if (e.ctrlKey && e.key === 'a') {
         e.preventDefault()
         handleAddWater(250)
       }
     }
     window.addEventListener('keydown', handleKeyPress)
     return () => window.removeEventListener('keydown', handleKeyPress)
   }, [handleAddWater])
   ```

### Задача 3.3: Добавьте alt текст для изображений

Если используете иконки или изображения, обязательно добавьте alt:

```javascript
<img src="water-icon.svg" alt="Иконка воды" />
```

## Шаг 4: Настройка цели

### Задача 4.1: Сделайте dailyGoal изменяемым

1. Преобразуйте `dailyGoal` из константы в состояние
2. Сохраняйте в localStorage
3. Загружайте при инициализации

### Задача 4.2: Создайте компонент Settings

В `src/components/Settings.jsx`:

1. Modal или sidebar с настройками
2. Input для изменения дневной цели
3. Выбор единиц измерения (мл / л)
4. Кнопки "Сохранить" / "Отменить"

**Пример:**
```javascript
function Settings({ dailyGoal, onSave, onClose }) {
  const [goal, setGoal] = useState(dailyGoal)

  const handleSave = () => {
    onSave(parseInt(goal))
    onClose()
  }

  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={(e) => e.stopPropagation()}>
        <h3>Настройки</h3>
        <label>
          Дневная цель (мл):
          <input
            type="number"
            value={goal}
            onChange={(e) => setGoal(e.target.value)}
            step={100}
            min={500}
            max={5000}
          />
        </label>
        <div className="modal-actions">
          <button onClick={handleSave}>Сохранить</button>
          <button onClick={onClose}>Отменить</button>
        </div>
      </div>
    </div>
  )
}
```

### Задача 4.3: Добавьте кнопку настроек

В Header или рядом с заголовком:

```javascript
<button
  aria-label="Открыть настройки"
  onClick={() => setShowSettings(true)}
>
  ⚙️ Настройки
</button>
```

## Шаг 5: Финальные штрихи

### Задача 5.1: Добавьте meta теги

В `index.html`:

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Трекер потребления воды - отслеживайте сколько воды вы выпили" />
  <meta name="theme-color" content="#2196F3" />
  <title>Water Tracker - Трекер воды</title>

  <!-- Favicon -->
  <link rel="icon" type="image/svg+xml" href="/water-icon.svg" />
</head>
```

### Задача 5.2: Добавьте manifest.json для PWA

Создайте `public/manifest.json`:

```json
{
  "name": "Water Tracker",
  "short_name": "Water",
  "description": "Отслеживайте потребление воды",
  "start_url": "/",
  "display": "standalone",
  "theme_color": "#2196F3",
  "background_color": "#ffffff",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

Подключите в `index.html`:

```html
<link rel="manifest" href="/manifest.json" />
```

### Задача 5.3: Добавьте Service Worker (опционально)

Для offline-поддержки создайте `public/sw.js`:

```javascript
const CACHE_NAME = 'water-tracker-v1'
const urlsToCache = ['/', '/index.html', '/src/main.jsx']

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(urlsToCache))
  )
})

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      return response || fetch(event.request)
    })
  )
})
```

## Шаг 6: Подготовка к деплою на GitHub Pages

### Задача 6.1: Настройте Vite для GitHub Pages

В `vite.config.js` добавьте base URL:

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/water-tracker-app/' // Замените на имя вашего репозитория
})
```

**Важно:** Укажите имя своего GitHub репозитория вместо `water-tracker-app`.

### Задача 6.2: Установите gh-pages

В терминале выполните:

```bash
npm install --save-dev gh-pages
```

### Задача 6.3: Добавьте скрипты деплоя

В `package.json` добавьте в секцию `scripts`:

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

**Что делают скрипты:**
- `predeploy` - автоматически выполнится перед deploy (создаст build)
- `deploy` - загрузит содержимое папки `dist` в ветку `gh-pages`

### Задача 6.4: Инициализируйте Git репозиторий

Если еще не инициализирован:

```bash
git init
git add .
git commit -m "Initial commit: Water Tracker app"
```

### Задача 6.5: Создайте репозиторий на GitHub

1. Перейдите на https://github.com
2. Нажмите "New repository"
3. Назовите репозиторий: `water-tracker-app` (или любое другое имя)
4. НЕ добавляйте README, .gitignore или лицензию (у вас уже есть код)
5. Нажмите "Create repository"

### Задача 6.6: Подключите удаленный репозиторий

Скопируйте команды из GitHub (они будут показаны после создания репозитория):

```bash
git remote add origin https://github.com/ваш-username/water-tracker-app.git
git branch -M main
git push -u origin main
```

**Замените:**
- `ваш-username` на ваш GitHub username
- `water-tracker-app` на имя вашего репозитория

### Задача 6.7: Задеплойте приложение

Запустите команду:

```bash
npm run deploy
```

Эта команда:
1. Создаст production build (`npm run build`)
2. Загрузит содержимое `dist/` в ветку `gh-pages`
3. Запушит изменения на GitHub

### Задача 6.8: Включите GitHub Pages

1. Перейдите в настройки репозитория (Settings)
2. В левом меню выберите "Pages"
3. В разделе "Source" выберите ветку `gh-pages`
4. Папка должна быть `/ (root)`
5. Нажмите "Save"

### Задача 6.9: Проверьте деплой

Через несколько минут ваше приложение будет доступно по адресу:

```
https://ваш-username.github.io/water-tracker-app/
```

**Проверьте:**
- Приложение открывается без ошибок
- Все стили загружаются
- Графики отображаются
- localStorage работает
- Адаптивная версия работает на мобильных

### Задача 6.10: Автоматизируйте деплой (опционально)

Создайте `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Build
      run: npm run build

    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
```

Теперь при каждом push в main приложение будет автоматически деплоиться!

## Проверочный чек-лист

Убедитесь что:

**Функциональность:**
- [ ] Приложение работает без ошибок
- [ ] Данные сохраняются в localStorage
- [ ] Графики отображаются корректно
- [ ] Можно настроить дневную цель
- [ ] История работает для разных дней

**Качество кода:**
- [ ] Все компоненты оптимизированы (memo, useCallback, useMemo)
- [ ] Есть обработка ошибок (Error Boundary, try-catch)
- [ ] Нет warning'ов в консоли
- [ ] Код разделен на компоненты логично

**Accessibility:**
- [ ] ARIA атрибуты добавлены
- [ ] Keyboard navigation работает
- [ ] Контраст цветов достаточный

**Дизайн:**
- [ ] Адаптивный дизайн на всех устройствах
- [ ] Анимации плавные
- [ ] Единая цветовая схема

**Деплой:**
- [ ] vite.config.js настроен с правильным base
- [ ] gh-pages установлен
- [ ] Git репозиторий создан и запушен
- [ ] npm run deploy выполнен успешно
- [ ] GitHub Pages включен в настройках
- [ ] Приложение доступно по URL
- [ ] Все ассеты загружаются на GitHub Pages

## Важные концепции

### 1. React.memo

```javascript
// Компонент перерендерится только если props изменились
export default React.memo(Component)
```

### 2. useCallback

```javascript
// Функция пересоздается только если зависимости изменились
const memoizedFn = useCallback(() => {
  doSomething(a, b)
}, [a, b])
```

### 3. useMemo

```javascript
// Значение пересчитывается только если зависимости изменились
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b])
```

### 4. Error Boundary

Компонент-класс, который ловит ошибки в дочерних компонентах.

### 5. Accessibility (A11y)

- Используйте семантические HTML теги
- Добавляйте ARIA атрибуты
- Обеспечьте keyboard navigation
- Контраст цветов минимум 4.5:1

## Задание для самостоятельной работы

1. **Добавьте unit тесты:**
   - Установите Vitest: `npm i -D vitest @testing-library/react`
   - Напишите тесты для вспомогательных функций
   - Напишите тесты для компонентов

2. **Добавьте E2E тесты:**
   - Установите Playwright: `npm i -D @playwright/test`
   - Напишите тесты для основных сценариев

3. **Настройте CI/CD:**
   - GitHub Actions для автотестов
   - Автодеплой на GitHub Pages при push (используйте задачу 6.10)

4. **Добавьте аналитику:**
   - Google Analytics
   - Отслеживайте какие кнопки используются чаще

## Частые проблемы с GitHub Pages

### Проблема 1: Пустая страница после деплоя

**Причина:** Неправильный `base` в `vite.config.js`

**Решение:**
```javascript
// ✅ Правильно - имя репозитория с слэшами:
base: '/water-tracker-app/'

// ❌ Неправильно:
base: 'water-tracker-app'
base: '/water-tracker-app'
```

### Проблема 2: Стили не загружаются

**Причина:** Неправильные пути к ассетам

**Решение:** Убедитесь что `base` установлен правильно в `vite.config.js`

### Проблема 3: 404 ошибка при обновлении страницы

**Причина:** GitHub Pages не поддерживает client-side routing

**Решение:** Для SPA используйте Hash Router или добавьте `404.html`:
```html
<!-- public/404.html -->
<!DOCTYPE html>
<html>
  <head>
    <script>
      sessionStorage.redirect = location.href;
    </script>
    <meta http-equiv="refresh" content="0;URL='/water-tracker-app/'">
  </head>
</html>
```

### Проблема 4: Изменения не отображаются

**Решение:**
1. Очистите кэш браузера (Ctrl+Shift+R)
2. Проверьте что деплой завершился (Actions в GitHub)
3. Подождите 1-2 минуты для распространения изменений

## Частые ошибки в коде

### Ошибка 1: Чрезмерная оптимизация

```javascript
// ❌ Не нужно мемоизировать всё подряд:
const a = useMemo(() => 1 + 1, [])

// ✅ Мемоизируйте только тяжелые вычисления:
const result = useMemo(() => heavyComputation(data), [data])
```

### Ошибка 2: Неправильные зависимости

```javascript
// ❌ Забыли добавить зависимость:
useCallback(() => {
  doSomething(value)
}, []) // value должен быть в зависимостях!

// ✅ Все используемые значения в зависимостях:
useCallback(() => {
  doSomething(value)
}, [value])
```

## Что нового мы узнали?

- Оптимизация React приложений (memo, useCallback, useMemo)
- Обработка ошибок с Error Boundary
- Accessibility best practices
- Подготовка к production
- PWA и Service Workers
- Деплой на Vercel/Netlify

## Поздравляем!

Вы создали полноценное React-приложение с:
- Управлением состоянием
- Сохранением данных
- Компонентной архитектурой
- Графиками и визуализацией
- Адаптивным дизайном
- Production-ready кодом
- Деплоем на GitHub Pages

## Дальнейшие шаги

Продолжайте развивать проект:
- Добавьте авторизацию (Firebase Auth)
- Синхронизацию через backend (Firebase/Supabase)
- Уведомления (Push notifications)
- Интеграцию с фитнес-трекерами
- Социальные функции (делиться прогрессом)
- Кастомный домен для GitHub Pages

Удачи в разработке! 🚀

## Шпаргалка по командам деплоя

```bash
# Первый деплой
npm install --save-dev gh-pages          # Установка gh-pages
git init                                  # Инициализация git
git add .                                 # Добавить все файлы
git commit -m "Initial commit"            # Создать коммит
git remote add origin <URL>               # Подключить репозиторий
git push -u origin main                   # Запушить в main
npm run deploy                            # Задеплоить на GitHub Pages

# Обновление после изменений
git add .                                 # Добавить изменения
git commit -m "Update: описание"          # Создать коммит
git push                                  # Запушить изменения
npm run deploy                            # Обновить GitHub Pages

# Проверка статуса
git status                                # Посмотреть изменения
git log --oneline                         # История коммитов
npm run build                             # Проверить сборку локально
npm run preview                           # Предпросмотр production версии
```

**URL вашего приложения:**
```
https://<username>.github.io/<repository-name>/
```

---

**Предыдущий урок:** [Урок 9: Стилизация и адаптивный дизайн](./lesson-09.md)
