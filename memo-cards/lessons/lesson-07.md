# Урок 7: CRUD операции с карточками

## Цель урока

Научиться создавать, редактировать и удалять карточки. Работать с формами в React и управлять состоянием для модальных окон.

## Что такое CRUD?

**CRUD** - четыре основные операции с данными:
- **C**reate - создание новой карточки
- **R**ead - просмотр карточек (уже реализовано)
- **U**pdate - редактирование карточки
- **D**elete - удаление карточки

Это базовый набор операций для любого приложения, работающего с данными.

## Архитектура решения

Мы создадим 3 компонента:
1. **CardForm** - форма для создания/редактирования карточки
2. **Modal** - модальное окно для отображения формы
3. **CardActions** - кнопки действий (редактировать/удалить)

## Шаг 1: Создаем компонент CardForm

### Задача 1.1: Создайте файл CardForm.jsx

Создайте файл `src/components/CardForm.jsx`

**Требования к компоненту:**

Компонент должен принимать props:
- `card` - объект карточки для редактирования (опциональный)
- `onSave` - callback функция для сохранения карточки
- `onCancel` - callback функция для отмены

Компонент должен иметь:
1. **Два состояния** для хранения вопроса и ответа
2. **useEffect** для заполнения формы при редактировании (когда передан prop `card`)
3. **Обработчик submit** формы:
   - Предотвращает перезагрузку страницы
   - Валидирует поля (не пустые после trim())
   - Вызывает onSave с объектом: `{ id, question, answer }`
   - Генерирует новый id через `Date.now()` если это создание
   - Очищает форму после сохранения

Разметка формы должна содержать:
- Заголовок: "Редактировать карточку" или "Новая карточка"
- Поле textarea для вопроса (label "Вопрос:")
- Поле textarea для ответа (label "Ответ:")
- Кнопку submit ("Сохранить" или "Создать")
- Кнопку "Отмена"

**Подсказки:**
- Используйте `value` и `onChange` для контролируемых input'ов
- Атрибут `required` для обязательных полей
- `rows={3}` для высоты textarea
- `e.preventDefault()` в обработчике submit
- `trim()` для удаления пробелов по краям
- Условие для определения режима: `card ? 'edit' : 'create'`

**Проверьте себя:**
- Что такое контролируемый компонент?
- Почему нужен e.preventDefault()?
- Как работает useEffect с зависимостью [card]?

### Задача 1.2: Создайте стили CardForm.css

Создайте файл `src/components/CardForm.css`

**Требования к стилям:**

`.card-form`:
- Белый фон, отступы 2rem
- Скругленные углы 12px
- Тень `box-shadow`
- Максимальная ширина 500px
- Центрирование через `margin: 2rem auto`

`.form-group`:
- Нижний отступ между группами: 1.5rem

`.form-group label`:
- Блочное отображение
- Цвет #475569
- Жирность 500
- Нижний отступ 0.5rem

`.form-group textarea`:
- Ширина 100%
- Отступы 0.75rem
- Граница 2px solid #E2E8F0
- Скругление 8px
- Наследование шрифта
- Размер шрифта 1rem
- `resize: vertical` (изменение только по вертикали)
- Transition для border-color 0.3s
- При focus: синяя граница #6366F1, убрать outline

`.form-actions`:
- Flexbox с gap 1rem
- Выравнивание справа (`justify-content: flex-end`)

`.btn-primary` и `.btn-secondary`:
- Отступы 0.75rem 1.5rem
- Без границы, скругление 8px
- Размер шрифта 1rem, жирность 500
- Курсор pointer
- Transition для всех свойств

`.btn-primary`:
- Фон #6366F1, белый текст
- При hover: фон #4F46E5, поднятие на 2px

`.btn-secondary`:
- Фон #E2E8F0, текст #475569
- При hover: фон #CBD5E1

## Шаг 2: Создаем компонент Modal

### Задача 2.1: Создайте файл Modal.jsx

Создайте файл `src/components/Modal.jsx`

**Требования к компоненту:**

Props:
- `isOpen` - boolean, открыто ли модальное окно
- `onClose` - callback для закрытия
- `children` - содержимое модального окна

Логика:
1. **useEffect** для блокировки скролла body:
   - При открытии: `document.body.style.overflow = 'hidden'`
   - При закрытии: `document.body.style.overflow = 'unset'`
   - Cleanup функция для восстановления скролла

2. **Early return**: если `!isOpen`, возвращаем `null`

3. **Структура разметки**:
   - Внешний div (overlay) с обработчиком `onClick={onClose}`
   - Внутренний div (content) с `onClick={(e) => e.stopPropagation()}`
   - Кнопка закрытия с символом × и обработчиком `onClick={onClose}`
   - `{children}` для отображения содержимого

**Подсказки:**
- `e.stopPropagation()` предотвращает всплытие события
- Cleanup функция в useEffect возвращается через `return () => { ... }`
- Зависимости useEffect: `[isOpen]`

**Проверьте себя:**
- Что делает stopPropagation?
- Зачем нужен cleanup в useEffect?
- Что случится без блокировки скролла?

### Задача 2.2: Создайте стили Modal.css

**Требования к стилям:**

`.modal-overlay`:
- Fixed позиционирование на весь экран (top, left, right, bottom = 0)
- Фон: `rgba(0, 0, 0, 0.5)` (полупрозрачный черный)
- Flexbox с центрированием (center/center)
- z-index: 1000
- Анимация fadeIn 0.2s

`.modal-content`:
- Относительное позиционирование
- Белый фон, скругление 16px
- Максимальная ширина 600px
- Максимальная высота 90vh
- Вертикальный скролл при переполнении
- Анимация slideUp 0.3s

`.modal-close`:
- Абсолютное позиционирование: top 1rem, right 1rem
- Фон #E2E8F0, без границы
- Размер 32x32px, круглая форма
- Размер шрифта 1.5rem
- Cursor pointer, transition 0.3s
- z-index: 1
- При hover: фон #CBD5E1, поворот на 90deg

**Анимации:**

`@keyframes fadeIn`:
- from: opacity 0
- to: opacity 1

`@keyframes slideUp`:
- from: translateY(20px), opacity 0
- to: translateY(0), opacity 1

## Шаг 3: CRUD функции в App.jsx

### Задача 3.1: Добавьте состояния для модалов

В компоненте App создайте три новых состояния:
- `showAddModal` - boolean, false
- `showEditModal` - boolean, false
- `cardToEdit` - null (будет хранить карточку для редактирования)

### Задача 3.2: Функция создания карточки

Создайте функцию `handleAddCard(newCard)`:
- Добавляет newCard в массив cards (используйте spread оператор)
- Закрывает модал: `setShowAddModal(false)`

**Подсказка:** `setCards([...cards, newCard])`

### Задача 3.3: Функция редактирования карточки

Создайте функцию `handleEditCard(updatedCard)`:
- Обновляет карточку в массиве cards (используйте map)
- Закрывает модал: `setShowEditModal(false)`
- Очищает cardToEdit: `setCardToEdit(null)`

**Подсказка:**
```javascript
setCards(cards.map(card =>
  card.id === updatedCard.id ? updatedCard : card
))
```

### Задача 3.4: Функция удаления карточки

Создайте функцию `handleDeleteCard(cardId)`:
1. Показывает подтверждение через `window.confirm('Удалить эту карточку?')`
2. Если подтвердили:
   - Удаляет карточку из массива cards (используйте filter)
   - Удаляет id из массива learnedCards (если есть)
   - Корректирует currentIndex если удаляется последняя карточка

**Подсказки:**
- `cards.filter(card => card.id !== cardId)`
- Проверка для индекса: `if (currentIndex >= cards.length - 1 && currentIndex > 0)`

### Задача 3.5: Функция открытия редактирования

Создайте функцию `handleOpenEdit()`:
- Устанавливает `cardToEdit` в `currentCard`
- Открывает модал: `setShowEditModal(true)`

**Важно:** Используйте текущую карточку: `cards[currentIndex]`

## Шаг 4: Создаем компонент CardActions

### Задача 4.1: Создайте CardActions.jsx

Создайте файл `src/components/CardActions.jsx`

**Требования:**

Props:
- `onEdit` - callback для редактирования
- `onDelete` - callback для удаления

Разметка - две кнопки:
1. Кнопка "✏️ Редактировать" с классом "edit-btn"
2. Кнопка "🗑️ Удалить" с классом "delete-btn"

Обе кнопки также имеют общий класс "action-btn"

### Задача 4.2: Создайте CardActions.css

**Требования к стилям:**

`.card-actions`:
- Flexbox с центрированием
- Gap 1rem
- Верхний отступ 1rem

`.action-btn`:
- Отступы 0.5rem 1rem
- Без границы, скругление 6px
- Размер шрифта 0.9rem
- Cursor pointer, transition 0.3s

`.edit-btn`:
- Фон #F59E0B, белый текст
- При hover: фон #D97706, поднятие на 2px

`.delete-btn`:
- Фон #EF4444, белый текст
- При hover: фон #DC2626, поднятие на 2px

## Шаг 5: Интеграция в App.jsx

### Задача 5.1: Импортируйте компоненты

Добавьте импорты в начало App.jsx:
```javascript
import Modal from './components/Modal'
import CardForm from './components/CardForm'
import CardActions from './components/CardActions'
```

### Задача 5.2: Добавьте кнопку "Добавить карточку"

После заголовка приложения добавьте кнопку:
- Текст: "+ Добавить карточку"
- Класс: "add-card-button"
- onClick: открывает модал создания

### Задача 5.3: Добавьте CardActions

После компонента FlashCard добавьте:
```jsx
<CardActions
  onEdit={handleOpenEdit}
  onDelete={() => handleDeleteCard(currentCard.id)}
/>
```

### Задача 5.4: Добавьте модалы

В конце JSX, перед закрывающим тегом главного div, добавьте два модала:

**Модал создания:**
- isOpen={showAddModal}
- onClose закрывает модал
- Внутри: CardForm без prop card, с onSave={handleAddCard} и onCancel

**Модал редактирования:**
- isOpen={showEditModal}
- onClose закрывает модал и очищает cardToEdit
- Внутри: CardForm с card={cardToEdit}, onSave={handleEditCard} и onCancel

### Задача 5.5: Стили для кнопки добавления

В `App.css` добавьте стили для `.add-card-button`:
- Отступы 0.75rem 1.5rem
- Размер шрифта 1rem, жирность 500
- Белый текст, градиентный фон от #10B981 к #059669 (135deg)
- Без границы, скругление 8px
- Cursor pointer, transition 0.3s
- Нижний отступ 1.5rem
- При hover: поднятие на 2px, тень

## Проверьте результат

**Ожидаемое поведение:**
- ✅ Кнопка "+ Добавить карточку" открывает модальное окно
- ✅ Форма валидирует пустые поля
- ✅ После создания карточка появляется в списке
- ✅ Кнопка "Редактировать" открывает форму с заполненными полями
- ✅ После редактирования карточка обновляется
- ✅ Кнопка "Удалить" показывает подтверждение
- ✅ После удаления карточка исчезает
- ✅ Все изменения сохраняются в localStorage
- ✅ Клик на overlay закрывает модал
- ✅ Скролл body блокируется при открытом модале

**Отладка:**
- Проверьте импорты компонентов
- Убедитесь, что все callback функции переданы правильно
- Проверьте, что форма контролируемая (value + onChange)
- Посмотрите в React DevTools структуру состояния

## Важные концепции

### 1. Контролируемые компоненты

В React формы должны быть контролируемыми:

```javascript
// ✅ Контролируемый input:
const [value, setValue] = useState('')
<input value={value} onChange={(e) => setValue(e.target.value)} />

// ❌ Неконтролируемый input:
<input onChange={(e) => setValue(e.target.value)} />
```

Контролируемый компонент всегда синхронизирован с состоянием React.

### 2. Обработка форм

```javascript
const handleSubmit = (e) => {
  e.preventDefault() // ОБЯЗАТЕЛЬНО! Иначе страница перезагрузится
  // Обработка данных
}
```

### 3. Обновление массивов

```javascript
// Добавление:
setArray([...array, newItem])

// Обновление:
setArray(array.map(item =>
  item.id === targetId ? updatedItem : item
))

// Удаление:
setArray(array.filter(item => item.id !== targetId))
```

**ВАЖНО:** НИКОГДА не мутируйте массивы напрямую! Всегда создавайте новый массив.

### 4. Event Propagation

```javascript
// Клик на overlay закрывает модал:
<div onClick={onClose}>
  {/* Клик на content НЕ закрывает модал: */}
  <div onClick={(e) => e.stopPropagation()}>
    {content}
  </div>
</div>
```

`stopPropagation()` останавливает всплытие события к родительским элементам.

### 5. Cleanup в useEffect

```javascript
useEffect(() => {
  // Эффект
  document.body.style.overflow = 'hidden'

  // Cleanup - выполнится при размонтировании или перед следующим эффектом
  return () => {
    document.body.style.overflow = 'unset'
  }
}, [isOpen])
```

Cleanup необходим для предотвращения побочных эффектов и утечек памяти.

## Задания для самостоятельной работы

### Задание 1: Закрытие модала по Escape ⭐⭐
Добавьте возможность закрытия модала клавишей Escape.

**Подсказка:**
- Используйте useEffect в Modal компоненте
- Слушайте событие 'keydown' на window
- Проверяйте `e.key === 'Escape'`
- Не забудьте про cleanup (removeEventListener)

### Задание 2: Категории карточек ⭐⭐⭐
Добавьте поле "Категория" в форму:
- Select с опциями: "React", "JavaScript", "CSS", "HTML"
- Сохраняйте категорию в объекте карточки
- Отображайте категорию на карточке

### Задание 3: Уровень сложности ⭐⭐
Добавьте выбор сложности:
- Radio buttons: "Легко", "Средне", "Сложно"
- Разные цвета для разных уровней

### Задание 4: Импорт/Экспорт карточек ⭐⭐⭐
Реализуйте экспорт и импорт:
- Кнопка "Экспорт" сохраняет JSON файл
- Кнопка "Импорт" загружает JSON файл

**Подсказка:** Используйте `URL.createObjectURL` и input type="file"

### Задание 5: Множественное удаление ⭐⭐⭐⭐
Добавьте режим множественного удаления:
- Чекбоксы для выбора карточек
- Кнопка "Удалить выбранные"
- Счетчик выбранных карточек

## Частые ошибки

### ❌ Ошибка 1: Забыли preventDefault
```javascript
// НЕПРАВИЛЬНО - страница перезагрузится:
const handleSubmit = (e) => {
  onSave(data)
}

// ПРАВИЛЬНО:
const handleSubmit = (e) => {
  e.preventDefault()
  onSave(data)
}
```

### ❌ Ошибка 2: Мутация массива
```javascript
// НЕПРАВИЛЬНО:
cards.push(newCard)
setCards(cards)

// ПРАВИЛЬНО:
setCards([...cards, newCard])
```

### ❌ Ошибка 3: Неконтролируемый input
```javascript
// НЕПРАВИЛЬНО:
<input onChange={(e) => setValue(e.target.value)} />

// ПРАВИЛЬНО:
<input
  value={value}
  onChange={(e) => setValue(e.target.value)}
/>
```

### ❌ Ошибка 4: Забыли cleanup
```javascript
// НЕПРАВИЛЬНО - скролл останется заблокированным:
useEffect(() => {
  if (isOpen) {
    document.body.style.overflow = 'hidden'
  }
}, [isOpen])

// ПРАВИЛЬНО:
useEffect(() => {
  if (isOpen) {
    document.body.style.overflow = 'hidden'
  }
  return () => {
    document.body.style.overflow = 'unset'
  }
}, [isOpen])
```

## Что нового мы узнали?

- ✅ Как создавать и валидировать формы в React
- ✅ Контролируемые компоненты для input/textarea
- ✅ CRUD операции с массивами (создание, обновление, удаление)
- ✅ Модальные окна и управление их состоянием
- ✅ Event propagation и stopPropagation
- ✅ Блокировка скролла при открытом модале
- ✅ Cleanup функции в useEffect
- ✅ Условный рендеринг модалов

## Что дальше?

В следующем уроке мы создадим режим обучения с алгоритмом интервального повторения! Карточки будут "помнить", когда их нужно повторить для лучшего запоминания.

---

**Предыдущий урок:** [Урок 6: Компонентная архитектура](./lesson-06.md)
**Следующий урок:** [Урок 8: Режим обучения](./lesson-08.md)
