# Урок 9: Адаптивный дизайн и темная тема

## Цель урока

Создать современный адаптивный дизайн, который отлично выглядит на всех устройствах (от смартфонов до больших экранов) и поддерживает темную тему.

## Аналогия

Представьте хамелеона:
- **Адаптивность** → хамелеон меняет размер и форму под окружение (узкий экран = вертикальная компоновка)
- **Темная тема** → хамелеон меняет цвет под условия освещения (темное окружение = темные цвета)
- **CSS переменные** → ДНК хамелеона, которое определяет все его характеристики
- **Media queries** → датчики, которые распознают окружение

## Что будем делать?

- Создадим систему CSS переменных для управления цветами и размерами
- Реализуем адаптивную верстку для разных размеров экранов
- Добавим темную тему с сохранением в localStorage
- Оптимизируем интерфейс для touch-устройств
- Добавим плавные анимации

---

## Шаг 1: Система CSS переменных

### Задача 1.1: Создайте систему цветов и размеров

**Требования к файлу `index.css`:**

1. **Сброс стилей:**
   - Для всех элементов (`*`): обнулите margin, padding, установите `box-sizing: border-box`

2. **CSS переменные в `:root`:**

   **Цвета (светлая тема):**
   - `--primary`: #6366F1 (основной цвет)
   - `--primary-dark`: #4F46E5 (темнее основного)
   - `--secondary`: #10B981 (зеленый для успеха)
   - `--danger`: #EF4444 (красный для ошибок)
   - `--warning`: #F59E0B (желтый для предупреждений)
   - `--background`: #F8FAFC (фон страницы)
   - `--surface`: #FFFFFF (фон карточек)
   - `--text-primary`: #1E293B (основной текст)
   - `--text-secondary`: #64748B (второстепенный текст)
   - `--border`: #E2E8F0 (цвет границ)

   **Размеры:**
   - `--border-radius`: 12px
   - `--spacing-xs`: 0.5rem
   - `--spacing-sm`: 1rem
   - `--spacing-md`: 1.5rem
   - `--spacing-lg`: 2rem
   - `--spacing-xl`: 3rem

   **Тени:**
   - `--shadow-sm`: 0 1px 2px rgba(0, 0, 0, 0.05)
   - `--shadow-md`: 0 4px 6px rgba(0, 0, 0, 0.1)
   - `--shadow-lg`: 0 10px 15px rgba(0, 0, 0, 0.1)

   **Transitions:**
   - `--transition-fast`: 0.15s ease
   - `--transition-base`: 0.3s ease
   - `--transition-slow`: 0.5s ease

3. **Темная тема `[data-theme="dark"]`:**

   Переопределите цвета для темной темы:
   - `--background`: #0F172A (темно-синий фон)
   - `--surface`: #1E293B (темная карточка)
   - `--text-primary`: #F1F5F9 (светлый текст)
   - `--text-secondary`: #94A3B8 (серый текст)
   - `--border`: #334155 (темная граница)

4. **Стили body:**
   - Шрифт: системный стэк (Apple system fonts)
   - Фон: `var(--background)`
   - Цвет текста: `var(--text-primary)`
   - Плавный переход: `transition: background var(--transition-base), color var(--transition-base)`

**Подсказки:**
- CSS переменные задаются так: `--название: значение;`
- Используются так: `background: var(--background);`
- Атрибут `[data-theme="dark"]` применяется к `<html>` или `<body>` элементу
- Системный стэк шрифтов:
  ```css
  -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu'
  ```

**Проверьте себя:**
- Почему мы используем CSS переменные вместо жестких значений цветов?
- Зачем нужен атрибут `data-theme` вместо отдельного класса?
- Почему в темной теме мы переопределяем только 5 цветов, а не все 10?

---

## Шаг 2: Адаптивный App.css

### Задача 2.1: Создайте адаптивные стили для App

**Требования:**

1. **Базовые стили `.App`:**
   - Максимальная ширина: 1000px
   - Центрирование: `margin: 0 auto`
   - Padding: `var(--spacing-lg)`
   - Выравнивание текста: center

2. **Заголовок `.App h1`:**
   - Цвет: `var(--primary)`
   - Размер шрифта: 2.5rem
   - Отступ снизу: `var(--spacing-sm)`

3. **Описание `.App > p`:**
   - Цвет: `var(--text-secondary)`
   - Размер шрифта: 1.1rem
   - Отступ снизу: `var(--spacing-lg)`

4. **Media query для планшетов `@media (max-width: 768px)`:**
   - `.App`: padding = `var(--spacing-md)`
   - `.App h1`: размер шрифта = 2rem
   - `.App > p`: размер шрифта = 1rem

5. **Media query для мобильных `@media (max-width: 480px)`:**
   - `.App`: padding = `var(--spacing-sm)`
   - `.App h1`: размер шрифта = 1.75rem
   - `.App > p`: размер шрифта = 0.95rem

**Подсказки:**
- Media queries пишутся после основных стилей
- Используйте `max-width` для desktop-first подхода
- Селектор `.App > p` выбирает только прямые потомки

**Проверьте себя:**
- Что такое desktop-first подход и чем он отличается от mobile-first?
- Почему мы выбрали именно 768px и 480px как точки перелома (breakpoints)?

---

### Задача 2.2: Добавьте кнопку переключения темы

**Требования к стилям `.theme-toggle`:**

1. **Позиционирование:**
   - Фиксированная позиция: `position: fixed`
   - Сверху: `var(--spacing-md)`
   - Справа: `var(--spacing-md)`
   - Z-index: 100

2. **Размеры и форма:**
   - Ширина и высота: 50px
   - Скругление: 50% (круглая кнопка)

3. **Визуальные стили:**
   - Фон: `var(--surface)`
   - Граница: 2px solid var(--border)
   - Тень: `var(--shadow-md)`
   - Размер шрифта (иконки): 1.5rem

4. **Центрирование иконки:**
   - Flexbox: `display: flex`
   - Выравнивание: center по обеим осям

5. **Hover эффект:**
   - Увеличение: `scale(1.1)`
   - Поворот: `rotate(15deg)`
   - Тень: `var(--shadow-lg)`
   - Плавный переход: `var(--transition-base)`

6. **Media query для планшетов `@media (max-width: 768px)`:**
   - Размеры: 40px × 40px
   - Размер шрифта: 1.2rem
   - Отступы: `var(--spacing-sm)`

**Подсказки:**
- Для совмещения трансформаций: `transform: scale(1.1) rotate(15deg)`
- Flexbox для центрирования: `align-items: center; justify-content: center`

**Проверьте себя:**
- Зачем нужен z-index: 100?
- Почему мы используем fixed position вместо absolute?

---

## Шаг 3: Адаптивные карточки

### Задача 3.1: Обновите FlashCard.css для разных экранов

**Требования:**

1. **Базовые стили `.card` уже есть, но добавьте адаптивность:**

2. **Media query для планшетов `@media (max-width: 768px)`:**
   - `.card`: высота = 300px

3. **Media query для мобильных `@media (max-width: 480px)`:**
   - `.card`: высота = 250px
   - `.card-face`: padding = 1.5rem
   - `.card-face h3`: размер шрифта = 1.2rem
   - `.card-face p`: размер шрифта = 1rem

4. **Подсказка о переворачивании `.card-hint`:**
   - Отступ сверху: `var(--spacing-md)`
   - Цвет: `var(--text-secondary)`
   - Размер шрифта: 0.9rem
   - Выравнивание: center
   - Стиль: italic

5. **Для мобильных (480px):**
   - `.card-hint`: размер шрифта = 0.8rem

**Подсказки:**
- Для override стилей дочерних элементов: `.card-face h3 { ... }`
- Используйте `!important` только если стили не применяются (из-за специфичности)

**Проверьте себя:**
- Почему мы уменьшаем высоту карточки на маленьких экранах?
- Зачем нужен класс `.card-hint`?

---

## Шаг 4: Компонент переключения темы

### Задача 4.1: Создайте ThemeToggle.jsx

**Требования:**

1. **Состояние компонента:**
   - `isDark` (boolean) - текущая тема, начальное значение: `false`

2. **useEffect для инициализации темы (выполняется один раз):**

   При монтировании компонента:

   a) Попытаться получить сохраненную тему из localStorage (ключ: `'theme'`)

   b) Если сохраненная тема есть:
      - Установить `isDark` в `true` если тема === 'dark'
      - Установить атрибут на document.documentElement: `data-theme` = сохраненная тема

   c) Если сохраненной темы нет:
      - Проверить системные настройки:
        ```javascript
        window.matchMedia('(prefers-color-scheme: dark)').matches
        ```
      - Установить `isDark` по результату проверки
      - Установить атрибут `data-theme` = 'dark' или 'light'

3. **Функция toggleTheme:**
   - Вычислить новую тему: если `isDark === true`, то 'light', иначе 'dark'
   - Переключить `isDark` на противоположное значение
   - Установить атрибут `data-theme` на `document.documentElement`
   - Сохранить новую тему в localStorage с ключом `'theme'`

4. **JSX:**
   - Кнопка с классом `theme-toggle`
   - onClick: вызывает `toggleTheme`
   - aria-label: "Toggle theme" (для доступности)
   - Содержимое: эмодзи `{isDark ? '☀️' : '🌙'}`
     - Темная тема → показать солнце (переключится на светлую)
     - Светлая тема → показать луну (переключится на темную)

**Подсказки:**
- `document.documentElement` это `<html>` элемент
- Установка атрибута: `element.setAttribute('data-theme', 'dark')`
- `localStorage.setItem('theme', 'dark')`
- `localStorage.getItem('theme')` возвращает строку или null
- `window.matchMedia()` возвращает объект с полем `.matches` (boolean)

**Проверьте себя:**
- Почему мы проверяем системные настройки только если нет сохраненной темы?
- Зачем нужен `aria-label` на кнопке?
- Что произойдет, если пользователь откроет сайт в новом браузере?

---

### Задача 4.2: Обновите существующие компоненты

**Проблема:** Все компоненты используют жесткие цвета (например, `background: white`, `color: #1E293B`)

**Требования:**

Во всех CSS файлах компонентов замените жесткие цвета на CSS переменные:

| Было | Стало |
|------|-------|
| `background: white` | `background: var(--surface)` |
| `background: #F8FAFC` | `background: var(--background)` |
| `color: #1E293B` | `color: var(--text-primary)` |
| `color: #64748B` | `color: var(--text-secondary)` |
| `border: 1px solid #E2E8F0` | `border: 1px solid var(--border)` |

**Файлы для обновления:**
- FlashCard.css
- Statistics.css
- Navigation.css
- ProgressBar.css
- Modal.css
- CardForm.css
- StudyCard.css
- StudyModeSelector.css

**Подсказки:**
- Используйте поиск по файлам: найдите все вхождения `#` (hex цвета)
- Не заменяйте rgba() для теней - они уже работают с любой темой
- Не заменяйте специальные цвета кнопок (зеленый, красный) если они несут смысл

**Проверьте себя:**
- Почему нужно обновить все компоненты, а не только App?
- Какие цвета можно НЕ заменять на переменные?

---

## Шаг 5: Адаптивная навигация

### Задача 5.1: Обновите Navigation.css

**Требования:**

1. **Контейнер `.navigation-buttons`:**
   - Flexbox: `display: flex`
   - Выравнивание: по центру
   - Промежуток: `var(--spacing-sm)`
   - Отступ сверху: `var(--spacing-md)`
   - Перенос строк: `flex-wrap: wrap`

2. **Кнопки `.nav-button`:**
   - Padding: 0.75rem 1.5rem
   - Размер шрифта: 1rem
   - Вес шрифта: 500
   - Цвет текста: белый
   - Фон: градиент от `var(--primary)` до `var(--primary-dark)` под углом 135deg
   - Скругление: `var(--border-radius)`
   - Тень: `var(--shadow-sm)`
   - Минимальная ширина: 140px
   - Плавный переход: `var(--transition-base)` для всех свойств

3. **Hover для кнопок (если не disabled):**
   - Сдвиг вверх: `translateY(-2px)`
   - Тень: `var(--shadow-md)`

4. **Active (нажатие):**
   - Сдвиг обратно: `translateY(0)`

5. **Disabled состояние:**
   - Opacity: 0.5
   - Курсор: not-allowed

6. **Media query для touch-устройств `@media (hover: none)`:**
   - Отключить hover эффект: `transform: none`
   - Для active: уменьшение `scale(0.95)`

7. **Media query для мобильных `@media (max-width: 480px)`:**
   - Размер шрифта: 0.9rem
   - Padding: 0.625rem 1.25rem
   - Минимальная ширина: 120px

**Подсказки:**
- Линейный градиент: `linear-gradient(135deg, color1 0%, color2 100%)`
- Hover только для не-disabled: `.nav-button:hover:not(:disabled) { ... }`
- `@media (hover: none)` определяет touch-устройства

**Проверьте себя:**
- Почему на touch-устройствах мы используем scale вместо translateY?
- Зачем нужен `:not(:disabled)` в hover селекторе?
- Что такое `flex-wrap: wrap` и почему это важно для мобильных?

---

## Шаг 6: Адаптивная статистика

### Задача 6.1: Обновите Statistics.css

**Требования:**

1. **Контейнер `.stats-container`:**
   - Максимальная ширина: 500px
   - Центрирование: `margin: 0 auto`
   - Отступ снизу: `var(--spacing-md)`
   - Flexbox: горизонтальное расположение
   - Промежуток: `var(--spacing-sm)`
   - Padding: `var(--spacing-md)`
   - Фон: `var(--surface)`
   - Скругление: `var(--border-radius)`
   - Тень: `var(--shadow-sm)`

2. **Элемент статистики `.stat-item`:**
   - Flexbox: вертикальное направление
   - Выравнивание: по центру
   - Промежуток: 0.25rem

3. **Надпись `.stat-label`:**
   - Цвет: `var(--text-secondary)`
   - Размер шрифта: 0.85rem

4. **Значение `.stat-value`:**
   - Цвет: `var(--text-primary)`
   - Размер шрифта: 1.5rem
   - Вес шрифта: 700

5. **Media query для планшетов `@media (max-width: 768px)`:**
   - `.stats-container`: padding = `var(--spacing-sm)`
   - `.stat-label`: размер = 0.75rem
   - `.stat-value`: размер = 1.3rem

6. **Media query для мобильных `@media (max-width: 480px)`:**
   - `.stats-container`: направление = column, промежуток = `var(--spacing-sm)`
   - `.stat-item`: направление = row, выравнивание = space-between, ширина = 100%
   - `.stat-label`: размер = 0.9rem
   - `.stat-value`: размер = 1.2rem

**Подсказки:**
- Вертикальный flex: `flex-direction: column`
- Горизонтальный flex: `flex-direction: row` (по умолчанию)
- Space between: `justify-content: space-between`

**Проверьте себя:**
- Почему на мобильных мы меняем направление с column на row?
- Зачем нужен `width: 100%` на `.stat-item` в мобильной версии?

---

## Шаг 7: Адаптивные модалы

### Задача 7.1: Обновите Modal.css

**Требования:**

1. **Оверлей `.modal-overlay`:**
   - Фиксированная позиция: покрывает весь экран (top, left, right, bottom = 0)
   - Фон: `rgba(0, 0, 0, 0.6)` (полупрозрачный)
   - Flexbox: центрирование модального окна
   - Z-index: 1000
   - Padding: `var(--spacing-md)`
   - Анимация появления: `fadeIn var(--transition-base)`

2. **Содержимое модала `.modal-content`:**
   - Относительная позиция
   - Фон: `var(--surface)`
   - Скругление: `var(--border-radius)`
   - Максимальная ширина: 600px
   - Ширина: 100%
   - Максимальная высота: 90vh
   - Вертикальный скролл: `overflow-y: auto`
   - Анимация появления: `slideUp var(--transition-base)`

3. **Media query для планшетов `@media (max-width: 768px)`:**
   - `.modal-overlay`: padding = `var(--spacing-sm)`
   - `.modal-content`:
     - Максимальная высота: 95vh
     - Скругление только сверху: `var(--border-radius) var(--border-radius) 0 0`
     - Margin-top: auto (прижать к низу)

4. **Media query для мобильных `@media (max-width: 480px)`:**
   - `.modal-overlay`:
     - Padding: 0
     - Выравнивание: flex-end (модал снизу)
   - `.modal-content`:
     - Скругление только сверху
     - Максимальная высота: 90vh

**Подсказки:**
- Для позиционирования на весь экран: `top: 0; left: 0; right: 0; bottom: 0;`
- `margin-top: auto` с flex прижимает элемент к низу
- `align-items: flex-end` выравнивает к концу оси

**Проверьте себя:**
- Почему на мобильных модал появляется снизу, а не по центру?
- Зачем нужен z-index: 1000 на оверлее?

---

## Шаг 8: Touch-friendly оптимизация

### Задача 8.1: Создайте файл touch.css

**Требования:**

1. **Media query для touch-устройств `@media (hover: none)`:**

   a) Увеличенные области клика:
      - Все `button` и элементы с классом `.clickable`:
        - Минимальная высота: 44px
        - Минимальная ширина: 44px

   b) Active состояние для кнопок:
      - При нажатии (`button:active`): opacity = 0.7

2. **Класс для отключения выделения `.no-select`:**
   - `-webkit-user-select: none`
   - `-moz-user-select: none`
   - `-ms-user-select: none`
   - `user-select: none`
   - `-webkit-tap-highlight-color: transparent`

3. **Плавный скролл:**
   - На `html`: `scroll-behavior: smooth`

4. **Скрытие скроллбаров на touch-устройствах:**
   - Внутри `@media (hover: none)`:
     - `::-webkit-scrollbar { display: none; }`
     - Для всех элементов:
       - `-ms-overflow-style: none`
       - `scrollbar-width: none`

**Подсказки:**
- 44px - рекомендация Apple для минимального размера тач-целей
- `user-select: none` запрещает выделение текста
- `-webkit-tap-highlight-color: transparent` убирает подсветку при тапе на iOS

**Проверьте себя:**
- Почему 44px, а не 40px или 48px?
- Зачем отключать скроллбары на touch-устройствах?
- Что такое tap-highlight и зачем его убирать?

---

## Шаг 9: Анимации

### Задача 9.1: Создайте файл animations.css

**Требования:**

Создайте следующие keyframes:

1. **@keyframes fadeIn:**
   - from: opacity = 0
   - to: opacity = 1

2. **@keyframes slideUp:**
   - from: `translateY(20px)` и opacity = 0
   - to: `translateY(0)` и opacity = 1

3. **@keyframes slideDown:**
   - from: `translateY(-20px)` и opacity = 0
   - to: `translateY(0)` и opacity = 1

4. **@keyframes scaleIn:**
   - from: `scale(0.9)` и opacity = 0
   - to: `scale(1)` и opacity = 1

5. **@keyframes pulse:**
   - 0% и 100%: opacity = 1
   - 50%: opacity = 0.5

6. **Утилитные классы:**
   - `.fade-in`: анимация fadeIn с длительностью `var(--transition-base)`
   - `.slide-up`: анимация slideUp с длительностью `var(--transition-base)`
   - `.scale-in`: анимация scaleIn с длительностью `var(--transition-base)`

**Подсказки:**
- Синтаксис keyframes:
  ```css
  @keyframes название {
    from { свойства }
    to { свойства }
  }
  ```
- Применение: `animation: название длительность`
- Можно совмещать transform и opacity

**Проверьте себя:**
- Чем отличается slideUp от slideDown?
- Когда использовать pulse анимацию?

---

## Шаг 10: Интеграция в приложение

### Задача 10.1: Подключите ThemeToggle в App.jsx

**Требования:**

1. Импортируйте компонент:
   ```javascript
   import ThemeToggle from './components/ThemeToggle'
   ```

2. Добавьте компонент в начало JSX (сразу после открывающего `<div className="App">`):
   ```javascript
   return (
     <div className="App">
       <ThemeToggle />
       {/* остальной контент */}
     </div>
   )
   ```

3. Импортируйте новые CSS файлы в App.jsx или index.js:
   ```javascript
   import './touch.css'
   import './animations.css'
   ```

**Проверьте себя:**
- Почему ThemeToggle должен быть в начале, а не в конце?
- Нужно ли передавать пропсы в ThemeToggle?

---

## Проверьте результат

### 1. Проверка адаптивности

**Desktop (ширина > 1024px):**
- ✅ Все элементы имеют достаточные отступы
- ✅ Карточки максимальной ширины 500px
- ✅ Hover эффекты работают на кнопках
- ✅ Статистика горизонтальная

**Tablet (768px - 1024px):**
- ✅ Меньшие отступы
- ✅ Адаптивный размер шрифта (меньше)
- ✅ Карточки высотой 300px

**Mobile (< 480px):**
- ✅ Минимальные отступы
- ✅ Карточки высотой 250px
- ✅ Статистика вертикальная (колонка)
- ✅ Модалы появляются снизу
- ✅ Кнопки минимум 44px высотой

### 2. Проверка темной темы

- ✅ Кнопка переключения темы в правом верхнем углу
- ✅ При клике тема меняется мгновенно
- ✅ Плавный переход цветов (0.3s)
- ✅ Все компоненты адаптируются под тему
- ✅ Тема сохраняется после перезагрузки
- ✅ Откройте DevTools → Application → Local Storage → видите ключ 'theme'

### 3. Проверка на мобильном устройстве (или DevTools)

1. Откройте Chrome DevTools (F12)
2. Нажмите Toggle Device Toolbar (Ctrl+Shift+M)
3. Выберите iPhone 12 Pro
4. Проверьте:
   - ✅ Кнопки удобно нажимать пальцем
   - ✅ Hover эффекты не срабатывают
   - ✅ При нажатии кнопка уменьшается (scale)
   - ✅ Карточка переворачивается по тапу
   - ✅ Модалы открываются снизу

### 4. Проверка системной темы

1. Измените системную тему (Windows: Settings → Personalization → Colors)
2. Очистите localStorage (DevTools → Application → Clear site data)
3. Обновите страницу
4. ✅ Приложение должно подхватить системную тему

---

## Важные концепции

### 1. CSS Custom Properties (CSS переменные)

**Что это:**
Переменные в CSS, которые можно переопределять и использовать повторно.

**Синтаксис:**
```css
:root {
  --primary: #6366F1;
  --spacing: 1rem;
}

.element {
  color: var(--primary);
  margin: var(--spacing);
}
```

**Преимущества:**
- Централизованное управление значениями
- Легко менять темы (переопределяете переменные)
- DRY принцип (Don't Repeat Yourself)
- Каскадность (можно переопределить для части дерева)

**Темы:**
```css
:root {
  --bg: white;
}

[data-theme="dark"] {
  --bg: black;
}

body {
  background: var(--bg); /* Автоматически меняется */
}
```

---

### 2. Media Queries и Breakpoints

**Что это:**
Условные правила CSS, которые применяются при определенных условиях (размер экрана, ориентация и т.д.)

**Стандартные breakpoints:**
- Mobile: < 480px
- Tablet: 481px - 768px
- Laptop: 769px - 1024px
- Desktop: > 1024px

**Desktop-first подход:**
```css
/* Базовые стили для больших экранов */
.element {
  width: 50%;
}

/* Переопределяем для маленьких */
@media (max-width: 768px) {
  .element {
    width: 100%;
  }
}
```

**Mobile-first подход:**
```css
/* Базовые стили для маленьких экранов */
.element {
  width: 100%;
}

/* Переопределяем для больших */
@media (min-width: 769px) {
  .element {
    width: 50%;
  }
}
```

**Какой выбрать:**
- Mobile-first: если основная аудитория на мобильных
- Desktop-first: если основная аудитория на десктопах
- Для нашего приложения подходит desktop-first

---

### 3. Touch-friendly дизайн

**Принципы:**

1. **Минимальный размер тач-целей: 44x44px**
   - Рекомендация Apple HIG
   - Средний палец взрослого ≈ 45px

2. **Отключить hover на touch-устройствах:**
   ```css
   @media (hover: none) {
     button:hover {
       /* Не применяется на touch */
     }
   }
   ```

3. **Использовать :active вместо :hover:**
   ```css
   @media (hover: none) {
     button:active {
       transform: scale(0.95);
       opacity: 0.7;
     }
   }
   ```

4. **Увеличенные отступы между элементами:**
   - Предотвращает случайные тапы

5. **Отключить выделение текста на UI элементах:**
   ```css
   button {
     user-select: none;
   }
   ```

---

### 4. Prefers-color-scheme

**Что это:**
Media query, которая определяет системные настройки темы пользователя.

**Использование:**
```javascript
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches

if (prefersDark) {
  document.documentElement.setAttribute('data-theme', 'dark')
}
```

**Зачем:**
- Уважение к выбору пользователя
- Автоматическая адаптация
- Лучший UX

**Проверка в CSS:**
```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg: black;
  }
}
```

---

### 5. CSS Animations vs Transitions

**Transitions:**
Плавное изменение между двумя состояниями:
```css
button {
  background: blue;
  transition: background 0.3s ease;
}

button:hover {
  background: red; /* Плавно меняется */
}
```

**Animations (keyframes):**
Сложная последовательность изменений:
```css
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}

.element {
  animation: bounce 1s infinite;
}
```

**Когда использовать:**
- Transitions: простые изменения (hover, focus)
- Animations: сложные, повторяющиеся, независимые от пользователя

---

## Частые ошибки

### Ошибка 1: Забыли обновить цвета в компонентах

```css
/* ❌ Неправильно */
.card {
  background: white; /* Не работает с темной темой */
}

/* ✅ Правильно */
.card {
  background: var(--surface);
}
```

---

### Ошибка 2: Hover на touch-устройствах

```css
/* ❌ Неправильно */
button:hover {
  transform: scale(1.1);
  /* "Залипает" на touch после тапа */
}

/* ✅ Правильно */
@media (hover: hover) {
  button:hover {
    transform: scale(1.1);
  }
}

@media (hover: none) {
  button:active {
    transform: scale(0.95);
  }
}
```

---

### Ошибка 3: Маленькие тач-цели

```css
/* ❌ Неправильно */
button {
  padding: 0.25rem 0.5rem; /* Слишком маленькая */
}

/* ✅ Правильно */
button {
  padding: 0.75rem 1.5rem;
  min-height: 44px;
  min-width: 44px;
}
```

---

### Ошибка 4: Не сохраняется тема

```javascript
// ❌ Неправильно
const toggleTheme = () => {
  setIsDark(!isDark)
  document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light')
  // Забыли сохранить в localStorage
}

// ✅ Правильно
const toggleTheme = () => {
  const newTheme = isDark ? 'light' : 'dark'
  setIsDark(!isDark)
  document.documentElement.setAttribute('data-theme', newTheme)
  localStorage.setItem('theme', newTheme)
}
```

---

### Ошибка 5: Неправильная специфичность media queries

```css
/* ❌ Неправильно */
@media (max-width: 768px) {
  .element { width: 100%; }
}

@media (max-width: 480px) {
  .element { width: 100%; } /* Дублирует предыдущее */
}

/* ✅ Правильно */
@media (max-width: 768px) {
  .element { width: 80%; }
}

@media (max-width: 480px) {
  .element { width: 100%; }
}
```

---

## Отладка (Debugging)

### 1. Тема не применяется

**Проблема:** После переключения темы цвета не меняются.

**Как проверить:**
1. Откройте DevTools → Elements
2. Найдите тег `<html>`
3. Проверьте атрибут `data-theme`

**Возможные причины:**
- Атрибут не устанавливается → проверьте `document.documentElement.setAttribute()`
- Переменные не переопределены в `[data-theme="dark"]`
- Компоненты используют жесткие цвета вместо переменных

---

### 2. Адаптивность не работает

**Проблема:** На мобильных стили не меняются.

**Как проверить:**
```html
<!-- Добавьте в index.html -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Возможные причины:**
- Отсутствует viewport meta tag
- Неправильный синтаксис media query
- Более специфичный селектор переопределяет стили

---

### 3. Анимации не работают

**Проблема:** Классы `.fade-in`, `.slide-up` не анимируют элементы.

**Решение:**
```javascript
// Добавьте класс после монтирования
useEffect(() => {
  setTimeout(() => {
    element.classList.add('fade-in')
  }, 10)
}, [])
```

---

## Задания для самостоятельной работы

### ⭐⭐ Задание 1: Добавьте больше цветовых тем

Создайте дополнительные темы:
- Ocean (синие оттенки)
- Forest (зеленые оттенки)
- Sunset (оранжево-розовые)

Добавьте селектор темы с 4 вариантами.

---

### ⭐⭐⭐ Задание 2: Swipe-жесты для карточек

Реализуйте свайп жесты для навигации:
- Свайп влево → следующая карточка
- Свайп вправо → предыдущая карточка

**Подсказки:**
- Используйте touch события: `touchstart`, `touchmove`, `touchend`
- Или библиотеку react-swipeable

---

### ⭐⭐⭐ Задание 3: Анимация переворота с 3D эффектом

Улучшите анимацию переворота карточки:
- Добавьте эффект отражения
- Карточка должна "выпрыгивать" при переворачивании

---

### ⭐⭐⭐⭐ Задание 4: Адаптивная сетка для больших экранов

Для экранов > 1200px:
- Покажите 2 карточки одновременно
- Добавьте сайдбар со списком всех карточек
- Возможность быстрого перехода по клику

---

### ⭐⭐⭐⭐⭐ Задание 5: Продвинутые анимации

Используйте Framer Motion или React Spring:
- Анимированные переходы между страницами
- Параллакс эффект на фоне
- Анимированная статистика (числа плавно увеличиваются)

**Подсказки:**
- `npm install framer-motion`
- Изучите документацию: https://www.framer.com/motion/

---

## Что нового мы узнали?

- ✅ CSS Custom Properties (переменные)
- ✅ Система тем с data-атрибутами
- ✅ Media queries и breakpoints
- ✅ Mobile-first vs Desktop-first подходы
- ✅ Touch-friendly дизайн (44px минимум)
- ✅ @media (hover: none) для touch-устройств
- ✅ Prefers-color-scheme для системной темы
- ✅ localStorage для сохранения настроек
- ✅ CSS Animations и keyframes
- ✅ Адаптивные модалы (снизу на мобильных)
- ✅ user-select и tap-highlight
- ✅ Градиенты и тени

---

## Что дальше?

В последнем уроке мы оптимизируем производительность приложения и задеплоим его на GitHub Pages!

---

**Предыдущий урок:** [Урок 8: Режим обучения](./lesson-08.md)
**Следующий урок:** [Урок 10: Оптимизация и деплой](./lesson-10.md)
