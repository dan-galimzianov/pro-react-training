# Урок 5: Сохранение в localStorage

## Цель урока

Научиться сохранять данные приложения в браузере, чтобы они не исчезали после перезагрузки страницы. Понять работу с localStorage API, JSON сериализацией и инициализацией состояния из сохраненных данных.

## Что такое localStorage?

**localStorage** - это встроенное API браузера для хранения данных в виде пар ключ-значение. Данные сохраняются даже после закрытия браузера.

**Аналогия:** localStorage - это как блокнот браузера. Вы можете записать туда данные (строки), и они останутся там даже после того, как вы закроете книгу (браузер).

### Основные методы:

```javascript
// Сохранить
localStorage.setItem('ключ', 'значение')

// Получить
const value = localStorage.getItem('ключ')

// Удалить
localStorage.removeItem('ключ')

// Очистить всё
localStorage.clear()
```

**Важное ограничение:** localStorage хранит **только строки**! Для объектов нужно использовать JSON.

## Что будем сохранять?

1. **Текущий индекс карточки** - чтобы вернуться туда, где остановились
2. **Массив карточек** - чтобы сохранить добавленные/отредактированные карточки
3. **Изученные карточки** - чтобы помнить прогресс

## Шаг 1: Сохранение текущего индекса

### Задача 1.1: Сохранение индекса при изменении

Создайте useEffect, который будет сохранять currentIndex в localStorage каждый раз при его изменении.

**Требования:**
- Ключ в localStorage: `'currentCardIndex'`
- Значение: currentIndex преобразованный в строку
- Зависимость useEffect: `[currentIndex]`

**Подсказки:**
- Используйте `localStorage.setItem(ключ, значение)`
- Для преобразования числа в строку: `.toString()` или `String(число)`
- useEffect выполнится после каждого изменения currentIndex

**Проверьте себя:**
- Зачем преобразовывать число в строку?
- Когда выполнится этот useEffect?
- Откройте DevTools → Application → Local Storage - видите ключ?

### Задача 1.2: Создайте функцию загрузки индекса

Создайте функцию `getInitialIndex` **вне компонента** (перед function App).

**Требования:**

Функция должна:
1. Получить значение из localStorage по ключу `'currentCardIndex'`
2. Если значение существует (`!== null`):
   - Преобразовать его в число с помощью `parseInt(строка, 10)`
   - Проверить валидность: индекс >= 0 И индекс < cards.length
   - Если валиден - вернуть индекс
3. Если значения нет или оно невалидно - вернуть 0

**Подсказки:**
- `localStorage.getItem('ключ')` возвращает строку или null
- `parseInt(строка, 10)` - второй аргумент (10) указывает систему счисления
- Проверка: `if (saved !== null) { ... }`
- Валидация: `if (index >= 0 && index < cards.length)`

**Проверьте себя:**
- Почему функция должна быть вне компонента?
- Что случится, если сохраненный индекс = 10, а карточек всего 5?
- Зачем нужна база 10 в parseInt?

### Задача 1.3: Используйте функцию для инициализации

Замените useState для currentIndex:

**Было:**
```javascript
const [currentIndex, setCurrentIndex] = useState(0)
```

**Требование:**
Передайте функцию `getInitialIndex` (без скобок!) как начальное значение.

**Подсказка:**
```javascript
const [currentIndex, setCurrentIndex] = useState(getInitialIndex)
```

**Важно:** Передаем **функцию**, а не результат вызова. React вызовет её один раз при первом рендере.

**Проверьте себя:**
- Почему `getInitialIndex` без скобок, а не `getInitialIndex()`?
- Сколько раз React вызовет эту функцию?
- Что произойдет, если написать `useState(getInitialIndex())`?

## Шаг 2: Сохранение массива карточек

### Задача 2.1: Превратите cards в состояние

Сейчас `cards` - это константа. Нам нужно сделать её состоянием, чтобы сохранять изменения.

**Требования:**

1. Переименуйте текущий массив cards в `defaultCards`
2. Создайте функцию `getInitialCards` (вне компонента)
3. Создайте состояние `cards` с начальным значением из `getInitialCards`

**Проверьте себя:**
- Зачем нужен defaultCards?
- Когда используется defaultCards?

### Задача 2.2: Создайте функцию загрузки карточек

Создайте функцию `getInitialCards` **вне компонента**.

**Требования:**

Функция должна:
1. Получить сохраненные карточки из localStorage по ключу `'memoCards'`
2. Если данные есть:
   - Обернуть парсинг в `try-catch` блок
   - Попытаться распарсить JSON: `JSON.parse(saved)`
   - Если успешно - вернуть распарсенные данные
   - Если ошибка - вывести в консоль и вернуть defaultCards
3. Если данных нет - вернуть defaultCards

**Подсказки:**
- `JSON.parse(строка)` преобразует JSON-строку в объект
- Try-catch для обработки ошибок парсинга
- `catch (error) { console.error('Сообщение', error) }`

**Проверьте себя:**
- Зачем нужен try-catch?
- Что может пойти не так при JSON.parse?
- Когда используется defaultCards?

**Пример структуры:**
```javascript
const getInitialCards = () => {
  const saved = localStorage.getItem('memoCards')
  if (saved) {
    try {
      // парсинг и возврат
    } catch (error) {
      // обработка ошибки
    }
  }
  return defaultCards
}
```

### Задача 2.3: Создайте состояние cards

Создайте состояние:
```javascript
const [cards, setCards] = useState(getInitialCards)
```

**Важно:** Если у вас уже есть код, который использует константу cards, ничего менять не нужно - теперь это состояние!

### Задача 2.4: Сохранение карточек при изменении

Создайте useEffect, который сохраняет cards в localStorage при каждом изменении.

**Требования:**
- Ключ: `'memoCards'`
- Значение: cards преобразованный в JSON-строку
- Зависимость: `[cards]`

**Подсказки:**
- `JSON.stringify(объект)` преобразует объект в JSON-строку
- localStorage.setItem принимает только строки

**Проверьте себя:**
- Зачем нужен JSON.stringify?
- Что хранится в localStorage: объект или строка?
- Когда выполнится этот useEffect?

## Шаг 3: Сохранение изученных карточек

### Задача 3.1: Превратите learnedCards в сохраняемое состояние

Если у вас уже есть состояние `learnedCards` из прошлого урока, нужно сделать его персистентным.

**Требования:**

1. Создайте функцию `getLearnedCards` (вне компонента)
2. Обновите useState для learnedCards

**Задача 3.2: Создайте функцию загрузки изученных карточек

Создайте функцию `getLearnedCards` **вне компонента**.

**Требования:**

Аналогично getInitialCards, но:
- Ключ: `'learnedCards'`
- Значение по умолчанию: пустой массив `[]`

**Подсказка:** Это почти копия getInitialCards, но с другим ключом и дефолтом

### Задача 3.3: Обновите useState для learnedCards

**Было:**
```javascript
const [learnedCards, setLearnedCards] = useState([])
```

**Требование:**
```javascript
const [learnedCards, setLearnedCards] = useState(getLearnedCards)
```

### Задача 3.4: Сохранение изученных карточек

Создайте useEffect для сохранения learnedCards.

**Требования:**
- Ключ: `'learnedCards'`
- Значение: learnedCards в JSON-строке
- Зависимость: `[learnedCards]`

**Проверьте себя:**
- Сколько useEffect'ов у вас теперь для сохранения?
- Все ли они имеют правильные зависимости?

## Шаг 4: Показываем статистику

### Задача 4.1: Вычислите статистику

Создайте вычисляемые значения (после всех состояний):

**Требования:**

```javascript
const totalCards = cards.length
const learnedCount = learnedCards.length
const progressPercentage = totalCards > 0
  ? Math.round((learnedCount / totalCards) * 100)
  : 0
```

**Проверьте себя:**
- Зачем проверка `totalCards > 0`?
- Что такое Math.round?
- Что будет, если разделить на 0?

### Задача 4.2: Создайте блок статистики

После заголовка приложения добавьте div с классом "statistics".

**Требования:**

Внутри должно быть три блока (каждый с классом "stat-item"):

1. **Всего карточек:**
   - Класс "stat-value": число totalCards
   - Класс "stat-label": текст "Всего карточек"

2. **Изучено:**
   - Класс "stat-value": число learnedCount
   - Класс "stat-label": текст "Изучено"

3. **Прогресс:**
   - Класс "stat-value": progressPercentage + "%"
   - Класс "stat-label": текст "Прогресс"

**Подсказка для структуры:**
```javascript
<div className="statistics">
  <div className="stat-item">
    <div className="stat-value">{totalCards}</div>
    <div className="stat-label">Всего карточек</div>
  </div>
  {/* еще 2 блока */}
</div>
```

### Задача 4.3: Стили для статистики

В `App.css` создайте стили:

**Для `.statistics`:**
- Flexbox с центрированием и обтеканием (wrap)
- Gap 2rem
- Максимальная ширина 500px
- Центрирование margin (2rem auto)
- Нижний отступ 2rem

**Для `.stat-item`:**
- Flexbox, направление column
- Выравнивание center
- Минимальная ширина 100px

**Для `.stat-value`:**
- Размер шрифта 2rem
- Жирность 700
- Цвет #6366F1
- Нижний отступ 0.25rem

**Для `.stat-label`:**
- Размер шрифта 0.9rem
- Цвет #64748B
- Выравнивание center

## Шаг 5: Кнопка сброса данных

### Задача 5.1: Создайте функцию сброса

Создайте функцию `handleReset`:

**Требования:**

1. Показать подтверждение: `window.confirm('Сбросить все данные? Это действие нельзя отменить.')`
2. Если пользователь подтвердил:
   - Очистить localStorage: `localStorage.clear()`
   - Перезагрузить страницу: `window.location.reload()`

**Проверьте себя:**
- Зачем нужно подтверждение?
- Почему перезагрузка страницы?
- Что случится с состоянием при reload?

### Задача 5.2: Добавьте кнопку сброса

После блока статистики добавьте кнопку:

**Требования:**
- Класс: "reset-button"
- onClick: handleReset
- Текст: "🔄 Сбросить все данные"

### Задача 5.3: Стили для кнопки сброса

**Для `.reset-button`:**
- Отступы 0.5rem 1rem
- Размер шрифта 0.9rem
- Фон #EF4444 (красный), белый текст
- Без границы, скругление 6px
- Cursor pointer
- Transition 0.3s
- Максимальная ширина 500px
- Центрирование margin
- Нижний отступ 2rem

**Для `.reset-button:hover`:**
- Фон #DC2626 (темнее)
- Тень `box-shadow: 0 2px 4px rgba(239, 68, 68, 0.3)`

## Проверьте результат

**Ожидаемое поведение:**
- ✅ После перезагрузки страницы вы на той же карточке
- ✅ Изученные карточки остаются изученными
- ✅ Добавленные карточки не исчезают
- ✅ Статистика показывает правильные цифры
- ✅ Кнопка сброса очищает всё и перезагружает страницу
- ✅ В DevTools → Application → Local Storage видны 3 ключа

**Если что-то не работает:**
- Откройте DevTools → Console - есть ли ошибки?
- Проверьте Application → Local Storage - сохраняются ли данные?
- Убедитесь, что все useEffect имеют правильные зависимости
- Проверьте, что функции get* используют try-catch

## Важные концепции

### 1. localStorage API

```javascript
// Сохранение
localStorage.setItem('ключ', 'значение')

// Получение (возвращает строку или null)
const value = localStorage.getItem('ключ')

// Проверка существования
if (localStorage.getItem('ключ') !== null) { }

// Удаление одного ключа
localStorage.removeItem('ключ')

// Очистка всего
localStorage.clear()
```

### 2. JSON сериализация

```javascript
// Объект → Строка (для сохранения)
const obj = { name: 'React', version: 18 }
const str = JSON.stringify(obj)
// str = '{"name":"React","version":18}'

// Строка → Объект (для загрузки)
const parsed = JSON.parse(str)
// parsed = { name: 'React', version: 18 }
```

**Важно:** JSON.parse может выбросить ошибку! Всегда используйте try-catch.

### 3. Ленивая инициализация useState

```javascript
// ❌ ПЛОХО - функция выполнится при каждом рендере:
const [state, setState] = useState(expensiveFunction())

// ✅ ХОРОШО - функция выполнится один раз:
const [state, setState] = useState(expensiveFunction)

// ✅ ХОРОШО - стрелочная функция:
const [state, setState] = useState(() => expensiveFunction())
```

React вызовет функцию только при первом рендере!

### 4. useEffect для синхронизации

```javascript
// Сохранение в localStorage при изменении
useEffect(() => {
  localStorage.setItem('key', JSON.stringify(data))
}, [data]) // Выполнится при изменении data
```

**Паттерн:** useEffect следит за изменениями и синхронизирует с внешним хранилищем.

### 5. Обработка ошибок

```javascript
try {
  const data = JSON.parse(saved)
  return data
} catch (error) {
  console.error('Ошибка парсинга:', error)
  return defaultValue
}
```

**Зачем:**
- localStorage может содержать невалидный JSON
- Пользователь мог вручную изменить данные в DevTools
- Защита от падения приложения

### 6. Fallback значения

```javascript
const getValue = () => {
  const saved = localStorage.getItem('key')
  if (saved) {
    try {
      return JSON.parse(saved)
    } catch (error) {
      return DEFAULT_VALUE // Fallback
    }
  }
  return DEFAULT_VALUE // Fallback
}
```

Всегда имейте запасной план (fallback)!

## Задания для самостоятельной работы

### Задание 1: Дата последнего обновления ⭐
Сохраняйте timestamp последнего изменения:
- Создайте состояние `lastUpdated`
- Обновляйте при любом изменении карточек
- Показывайте "Обновлено X минут назад"

**Подсказка:** `Date.now()` возвращает timestamp

### Задание 2: Размер данных в localStorage ⭐⭐
Покажите, сколько места занимают данные:
- Посчитайте размер всех сохраненных данных
- Покажите в KB или MB
- Добавьте в статистику

**Подсказка:**
```javascript
const size = new Blob([JSON.stringify(cards)]).size
const sizeInKB = (size / 1024).toFixed(2)
```

### Задание 3: Экспорт в JSON файл ⭐⭐⭐
Добавьте кнопку "Экспорт данных":
- Создает JSON файл со всеми данными
- Предлагает скачать файл
- Используйте `URL.createObjectURL` и Blob

**Подсказка:**
```javascript
const dataStr = JSON.stringify(data, null, 2)
const blob = new Blob([dataStr], { type: 'application/json' })
const url = URL.createObjectURL(blob)
const link = document.createElement('a')
link.href = url
link.download = 'memo-cards-backup.json'
link.click()
```

### Задание 4: Импорт из JSON файла ⭐⭐⭐
Добавьте кнопку "Импорт данных":
- Input type="file"
- Читает JSON файл
- Валидирует структуру
- Восстанавливает данные

**Подсказка:** Используйте FileReader API

### Задание 5: Версионирование данных ⭐⭐⭐⭐
Добавьте версию схемы данных:
- При сохранении добавляйте поле version: 1
- При загрузке проверяйте версию
- Если версия старая - мигрируйте данные
- Пример: v1 → v2 (добавить поле createdAt ко всем карточкам)

### Задание 6: Автосохранение с debounce ⭐⭐⭐⭐
Оптимизируйте сохранение:
- Не сохраняйте при каждом изменении
- Используйте debounce (задержка 500ms)
- Показывайте индикатор "Сохранение..."

**Подсказка:**
```javascript
useEffect(() => {
  const timer = setTimeout(() => {
    localStorage.setItem('key', JSON.stringify(data))
  }, 500)
  return () => clearTimeout(timer)
}, [data])
```

### Задание 7: История изменений ⭐⭐⭐⭐⭐
Реализуйте undo/redo:
- Храните историю последних 10 состояний
- Кнопки "Отменить" и "Вернуть"
- Сохраняйте историю в localStorage

## Частые ошибки

### ❌ Ошибка 1: Сохранение объекта напрямую
```javascript
// НЕПРАВИЛЬНО - сохранится "[object Object]":
localStorage.setItem('cards', cards)

// ПРАВИЛЬНО:
localStorage.setItem('cards', JSON.stringify(cards))
```

### ❌ Ошибка 2: Парсинг без try-catch
```javascript
// НЕПРАВИЛЬНО - может упасть:
const data = JSON.parse(localStorage.getItem('cards'))

// ПРАВИЛЬНО:
try {
  const data = JSON.parse(localStorage.getItem('cards'))
} catch (error) {
  console.error(error)
  const data = defaultValue
}
```

### ❌ Ошибка 3: Вызов функции при инициализации
```javascript
// НЕПРАВИЛЬНО - функция выполнится при каждом рендере:
const [cards, setCards] = useState(getInitialCards())

// ПРАВИЛЬНО - функция выполнится один раз:
const [cards, setCards] = useState(getInitialCards)
```

### ❌ Ошибка 4: Забыли про null
```javascript
// НЕПРАВИЛЬНО - может быть ошибка:
const saved = localStorage.getItem('key')
const data = JSON.parse(saved) // saved может быть null!

// ПРАВИЛЬНО:
const saved = localStorage.getItem('key')
if (saved !== null) {
  const data = JSON.parse(saved)
}
```

## Отладка localStorage

### Chrome DevTools:
1. F12 → Application → Local Storage
2. Видите все ключи и значения
3. Можете редактировать вручную
4. Можете удалять ключи

### Полезные команды в консоли:
```javascript
// Посмотреть все ключи
Object.keys(localStorage)

// Посмотреть значение
localStorage.getItem('memoCards')

// Очистить
localStorage.clear()

// Размер данных
JSON.stringify(localStorage).length
```

## Что нового мы узнали?

- ✅ localStorage API для сохранения данных в браузере
- ✅ JSON.stringify для преобразования объектов в строки
- ✅ JSON.parse для обратного преобразования
- ✅ try-catch для обработки ошибок парсинга
- ✅ Ленивая инициализация useState с функцией
- ✅ Паттерн "загрузка при монтировании, сохранение при изменении"
- ✅ Fallback значения для надежности
- ✅ window.confirm для подтверждений
- ✅ window.location.reload для перезагрузки

## Что дальше?

В следующем уроке мы разобьем наше растущее приложение на отдельные компоненты! Вы научитесь создавать переиспользуемые компоненты, передавать данные через props и организовывать код.

---

**Предыдущий урок:** [Урок 4: Коллекция карточек](./lesson-04.md)
**Следующий урок:** [Урок 6: Компонентная архитектура](./lesson-06.md)
