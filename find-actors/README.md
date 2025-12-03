# 🎬 Find Actors - React Training Course

Комплексный курс для начинающих React разработчиков о создании приложения поиска актеров с изучением HTTP запросов, оптимизации и обработки ошибок.

## 📚 Содержание курса

### [Урок 1: Инициализация проекта и базовая форма поиска](./lessons/lesson-01.md)
- Создание проекта с Vite
- Настройка mock API с json-server
- Контролируемые компоненты
- Базовая форма поиска

### [Урок 2: Реализация HTTP запросов с fetch](./lessons/lesson-02.md)
- API fetch и async/await
- Преобразование ответов
- Отображение результатов
- Обработка пустых состояний

### [Урок 3: UX поведение при запросе (Loading States)](./lessons/lesson-03.md)
- Индикаторы загрузки
- Skeleton screens
- Состояния UI (idle, loading, success, error)
- Визуальная обратная связь

### [Урок 4: Обработка ошибок](./lessons/lesson-04.md)
- Типы ошибок (сетевые, HTTP, таймауты)
- Компоненты ErrorMessage и Toast
- Try/catch и finally
- Retry логика с экспоненциальной задержкой

### [Урок 5: Кастомный хук useActorSearch](./lessons/lesson-05.md)
- Создание собственных хуков
- Инкапсуляция логики
- Конфигурация хуков
- Кеширование результатов
- Сбор статистики

### [Урок 6: AbortController для отмены запросов](./lessons/lesson-06.md)
- API AbortController и AbortSignal
- Предотвращение race conditions
- Cleanup при размонтировании
- Множественные контроллеры
- Timeout с AbortController

### [Урок 7: Debounce оптимизация](./lessons/lesson-07.md)
- Концепция debounce
- Хуки useDebounce и useDebouncedCallback
- Leading, trailing, maxWait опции
- Визуальная обратная связь
- Измерение производительности

### [Урок 8: Throttle оптимизация и итоги](./lessons/lesson-08.md)
- Концепция throttle
- Разница между debounce и throttle
- useThrottle и useThrottledCallback
- Комбинация техник
- Итоговое приложение

## 🎯 Что вы изучите

### Технические навыки
- ✅ HTTP запросы с fetch
- ✅ Async/await и Promise
- ✅ React хуки (useState, useEffect, useRef, useCallback)
- ✅ Кастомные хуки
- ✅ AbortController
- ✅ Debounce и Throttle
- ✅ Кеширование данных

### UX паттерны
- ✅ Loading states
- ✅ Error handling
- ✅ Skeleton screens
- ✅ Toast notifications
- ✅ Progress indicators
- ✅ Оптимистичные обновления

### Архитектурные паттерны
- ✅ Компонентная архитектура
- ✅ Разделение ответственности
- ✅ Управление побочными эффектами
- ✅ Cleanup и управление ресурсами
- ✅ Переиспользование логики

## 🚀 Быстрый старт

### Предварительные требования
- Node.js >= 16
- npm или yarn
- Базовые знания JavaScript
- Понимание React основ (желательно)

### Установка

1. Создайте проект:
```bash
npm create vite@latest find-actors -- --template react
cd find-actors
npm install
```

2. Установите json-server для mock API:
```bash
npm install -D json-server
```

3. Добавьте скрипт в `package.json`:
```json
{
  "scripts": {
    "dev": "vite",
    "api": "json-server --watch api.json --port 3001 --delay 500",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

4. Запустите разработку:
```bash
# Терминал 1 - Vite dev server
npm run dev

# Терминал 2 - JSON Server API
npm run api
```

5. Откройте браузер: `http://localhost:5173`

## 📦 Структура проекта

```
find-actors/
├── api.json                  # Mock данные актеров
├── lessons/                  # Уроки курса
│   ├── lesson-01.md
│   ├── lesson-02.md
│   ├── ...
│   └── lesson-08.md
├── src/
│   ├── components/          # React компоненты
│   │   ├── ActorCard.jsx
│   │   ├── LoadingSpinner.jsx
│   │   ├── ErrorMessage.jsx
│   │   └── ...
│   ├── hooks/              # Кастомные хуки
│   │   ├── useActorSearch.js
│   │   ├── useDebounce.js
│   │   ├── useThrottle.js
│   │   └── ...
│   ├── App.jsx             # Главный компонент
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

## 🎓 Как использовать этот курс

### Для самостоятельного обучения
1. Начните с [Урока 1](./lessons/lesson-01.md)
2. Следуйте инструкциям пошагово
3. Выполняйте задания для самостоятельной работы
4. Экспериментируйте с кодом
5. Переходите к следующему уроку

### Для менторов
- Каждый урок рассчитан на 1-2 часа
- Включает теорию и практику
- Содержит задания и частые ошибки
- Можно проводить как воркшоп или вебинар

### Для преподавателей
- Структурированная программа
- Прогрессивное усложнение
- Готовые примеры кода
- Визуализации и схемы

## 📊 Прогресс обучения

- [ ] Урок 1: Базовая форма поиска
- [ ] Урок 2: HTTP запросы
- [ ] Урок 3: Loading states
- [ ] Урок 4: Обработка ошибок
- [ ] Урок 5: Кастомный хук
- [ ] Урок 6: AbortController
- [ ] Урок 7: Debounce
- [ ] Урок 8: Throttle и итоги

## 🔗 Полезные ресурсы

### Документация
- [React](https://react.dev) - официальная документация
- [MDN Web Docs](https://developer.mozilla.org) - веб-технологии
- [JSON Server](https://github.com/typicode/json-server) - mock REST API

### Статьи
- [Debounce and Throttle](https://css-tricks.com/debouncing-throttling-explained-examples/)
- [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [React Hooks](https://react.dev/reference/react)

### Инструменты
- [Vite](https://vitejs.dev) - сборщик
- [React DevTools](https://react.dev/learn/react-developer-tools) - отладка

## 🤝 Вклад в проект

Нашли ошибку или хотите улучшить материал?
1. Создайте Issue с описанием проблемы
2. Предложите Pull Request с исправлениями
3. Поделитесь своим опытом прохождения курса

## 📝 Лицензия

Этот образовательный материал создан для свободного использования в учебных целях.

## 💡 Советы по обучению

1. **Не торопитесь** - уделите время каждому уроку
2. **Практикуйтесь** - пишите код сами, не копируйте
3. **Экспериментируйте** - пробуйте разные варианты
4. **Задавайте вопросы** - используйте сообщество
5. **Создавайте проекты** - применяйте знания на практике

## 🎯 Следующие шаги

После завершения курса рекомендуется:
1. Добавить TypeScript
2. Написать тесты (Jest, React Testing Library)
3. Использовать React Query для управления данными
4. Добавить роутинг (React Router)
5. Создать production build и задеплоить

## 📧 Контакты

Вопросы и предложения:
- GitHub Issues
- Email: [ваш email]
- Telegram: [ваш telegram]

---

**Удачи в обучении! 🚀**
