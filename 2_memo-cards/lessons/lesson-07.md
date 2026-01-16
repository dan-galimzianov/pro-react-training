# Урок 07: CRUD операции с карточками

## Цель урока

Научиться создавать, редактировать и удалять карточки через формы и модальные окна.

---

## Теория

### Что такое CRUD?

| Операция | Описание | Метод массива |
|----------|----------|---------------|
| **C**reate | Создание | `[...arr, item]` |
| **R**ead | Чтение | `arr[index]` |
| **U**pdate | Обновление | `arr.map()` |
| **D**elete | Удаление | `arr.filter()` |

### Контролируемые компоненты

В React форма синхронизируется с состоянием:

```jsx
const [value, setValue] = useState('')

<input
  value={value}
  onChange={(e) => setValue(e.target.value)}
/>
```

### Модальные окна

```jsx
// Overlay закрывает по клику
<div onClick={onClose}>
  {/* Content останавливает всплытие */}
  <div onClick={(e) => e.stopPropagation()}>
    {children}
  </div>
</div>
```

---

## Пошаговый план реализации

### Шаг 1: Компонент Modal

**Что нужно сделать:**
1. Создай `components/Modal.jsx`
2. Реализуй overlay с блокировкой скролла

**Пример:**
```jsx
import { useEffect } from 'react'
import './Modal.css'

function Modal({ isOpen, onClose, children }) {
  useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = 'hidden'
    }
    return () => {
      document.body.style.overflow = 'unset'
    }
  }, [isOpen])

  if (!isOpen) return null

  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={(e) => e.stopPropagation()}>
        <button className="modal-close" onClick={onClose}>×</button>
        {children}
      </div>
    </div>
  )
}

export default Modal
```

---

### Шаг 2: Стили Modal.css

**Что нужно сделать:**
1. Создай `components/Modal.css`
2. Добавь overlay на весь экран и анимации

**CSS:**
```css
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  animation: fadeIn 0.2s;
}

.modal-content {
  position: relative;
  background: white;
  border-radius: 16px;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
  animation: slideUp 0.3s;
}

.modal-close {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 32px;
  height: 32px;
  background: #E2E8F0;
  border: none;
  border-radius: 50%;
  font-size: 1.5rem;
  cursor: pointer;
  transition: all 0.3s;
}

.modal-close:hover {
  background: #CBD5E1;
  transform: rotate(90deg);
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
```

---

### Шаг 3: Компонент CardForm

**Что нужно сделать:**
1. Создай `components/CardForm.jsx`
2. Реализуй контролируемую форму

**Пример:**
```jsx
import { useState, useEffect } from 'react'
import './CardForm.css'

function CardForm({ card, onSave, onCancel }) {
  const [question, setQuestion] = useState('')
  const [answer, setAnswer] = useState('')

  useEffect(() => {
    if (card) {
      setQuestion(card.question)
      setAnswer(card.answer)
    }
  }, [card])

  const handleSubmit = (e) => {
    e.preventDefault()
    if (!question.trim() || !answer.trim()) return

    onSave({
      id: card?.id || Date.now(),
      question: question.trim(),
      answer: answer.trim()
    })

    setQuestion('')
    setAnswer('')
  }

  return (
    <form className="card-form" onSubmit={handleSubmit}>
      <h2>{card ? 'Редактировать карточку' : 'Новая карточка'}</h2>

      <div className="form-group">
        <label>Вопрос:</label>
        <textarea
          value={question}
          onChange={(e) => setQuestion(e.target.value)}
          rows={3}
          required
        />
      </div>

      <div className="form-group">
        <label>Ответ:</label>
        <textarea
          value={answer}
          onChange={(e) => setAnswer(e.target.value)}
          rows={3}
          required
        />
      </div>

      <div className="form-actions">
        <button type="button" className="btn-secondary" onClick={onCancel}>
          Отмена
        </button>
        <button type="submit" className="btn-primary">
          {card ? 'Сохранить' : 'Создать'}
        </button>
      </div>
    </form>
  )
}

export default CardForm
```

---

### Шаг 4: Стили CardForm.css

**Что нужно сделать:**
1. Создай `components/CardForm.css`

**CSS:**
```css
.card-form {
  padding: 2rem;
}

.card-form h2 {
  margin-bottom: 1.5rem;
  color: #1E293B;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #475569;
  font-weight: 500;
}

.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #E2E8F0;
  border-radius: 8px;
  font-family: inherit;
  font-size: 1rem;
  resize: vertical;
  transition: border-color 0.3s;
}

.form-group textarea:focus {
  outline: none;
  border-color: #6366F1;
}

.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.btn-primary, .btn-secondary {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary {
  background: #6366F1;
  color: white;
}

.btn-primary:hover {
  background: #4F46E5;
  transform: translateY(-2px);
}

.btn-secondary {
  background: #E2E8F0;
  color: #475569;
}

.btn-secondary:hover {
  background: #CBD5E1;
}
```

---

### Шаг 5: Компонент CardActions

**Что нужно сделать:**
1. Создай `components/CardActions.jsx`
2. Добавь кнопки редактирования и удаления

**Пример:**
```jsx
import './CardActions.css'

function CardActions({ onEdit, onDelete }) {
  return (
    <div className="card-actions">
      <button className="action-btn edit-btn" onClick={onEdit}>
        ✏️ Редактировать
      </button>
      <button className="action-btn delete-btn" onClick={onDelete}>
        🗑️ Удалить
      </button>
    </div>
  )
}

export default CardActions
```

**CSS (CardActions.css):**
```css
.card-actions {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
}

.action-btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s;
}

.edit-btn {
  background: #F59E0B;
  color: white;
}

.edit-btn:hover {
  background: #D97706;
  transform: translateY(-2px);
}

.delete-btn {
  background: #EF4444;
  color: white;
}

.delete-btn:hover {
  background: #DC2626;
  transform: translateY(-2px);
}
```

---

### Шаг 6: CRUD функции в App.jsx

**Что нужно сделать:**
1. Добавь состояния для модалов
2. Создай функции для CRUD операций

**Пример:**
```jsx
// Состояния
const [showAddModal, setShowAddModal] = useState(false)
const [showEditModal, setShowEditModal] = useState(false)
const [cardToEdit, setCardToEdit] = useState(null)

// Создание
const handleAddCard = (newCard) => {
  setCards([...cards, newCard])
  setShowAddModal(false)
}

// Редактирование
const handleEditCard = (updatedCard) => {
  setCards(cards.map(card =>
    card.id === updatedCard.id ? updatedCard : card
  ))
  setShowEditModal(false)
  setCardToEdit(null)
}

// Удаление
const handleDeleteCard = (cardId) => {
  if (window.confirm('Удалить эту карточку?')) {
    setCards(cards.filter(card => card.id !== cardId))
    setLearnedCards(learnedCards.filter(id => id !== cardId))
    if (currentIndex >= cards.length - 1 && currentIndex > 0) {
      setCurrentIndex(currentIndex - 1)
    }
  }
}

// Открытие редактирования
const handleOpenEdit = () => {
  setCardToEdit(currentCard)
  setShowEditModal(true)
}
```

---

### Шаг 7: Интеграция в JSX

**Что нужно сделать:**
1. Импортируй компоненты
2. Добавь кнопку и модалы

**Пример:**
```jsx
import Modal from './components/Modal'
import CardForm from './components/CardForm'
import CardActions from './components/CardActions'

// В JSX после заголовка:
<button
  className="add-card-button"
  onClick={() => setShowAddModal(true)}
>
  + Добавить карточку
</button>

// После FlashCard:
<CardActions
  onEdit={handleOpenEdit}
  onDelete={() => handleDeleteCard(currentCard.id)}
/>

// В конце, перед закрывающим div:
<Modal isOpen={showAddModal} onClose={() => setShowAddModal(false)}>
  <CardForm
    onSave={handleAddCard}
    onCancel={() => setShowAddModal(false)}
  />
</Modal>

<Modal isOpen={showEditModal} onClose={() => {
  setShowEditModal(false)
  setCardToEdit(null)
}}>
  <CardForm
    card={cardToEdit}
    onSave={handleEditCard}
    onCancel={() => {
      setShowEditModal(false)
      setCardToEdit(null)
    }}
  />
</Modal>
```

---

### Шаг 8: Стили кнопки добавления

**Что нужно сделать:**
1. Добавь стили в App.css

**CSS:**
```css
.add-card-button {
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 500;
  color: white;
  background: linear-gradient(135deg, #10B981 0%, #059669 100%);
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  margin-bottom: 1.5rem;
}

.add-card-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.4);
}
```

---

## Проверь себя

- [ ] Кнопка "+ Добавить карточку" открывает модал
- [ ] Форма валидирует пустые поля
- [ ] Новая карточка появляется в списке
- [ ] Кнопка "Редактировать" открывает форму с данными
- [ ] После редактирования карточка обновляется
- [ ] Кнопка "Удалить" показывает подтверждение
- [ ] Клик на overlay закрывает модал
- [ ] Данные сохраняются в localStorage

---

## Частые ошибки

### Забыли preventDefault
```jsx
// Неправильно — страница перезагрузится
const handleSubmit = (e) => {
  onSave(data)
}

// Правильно
const handleSubmit = (e) => {
  e.preventDefault()
  onSave(data)
}
```

### Мутация массива
```jsx
// Неправильно — React не увидит изменение
cards.push(newCard)
setCards(cards)

// Правильно — создаём новый массив
setCards([...cards, newCard])
```

### Неконтролируемый input
```jsx
// Неправильно — нет синхронизации
<input onChange={(e) => setValue(e.target.value)} />

// Правильно — есть value
<input
  value={value}
  onChange={(e) => setValue(e.target.value)}
/>
```

### Забыли cleanup для скролла
```jsx
// Неправильно — скролл останется заблокированным
useEffect(() => {
  if (isOpen) document.body.style.overflow = 'hidden'
}, [isOpen])

// Правильно — cleanup восстановит скролл
useEffect(() => {
  if (isOpen) document.body.style.overflow = 'hidden'
  return () => { document.body.style.overflow = 'unset' }
}, [isOpen])
```

---

## Что дальше

В **Уроке 08** мы создадим режим обучения с алгоритмом интервального повторения — карточки будут показываться в оптимальное время для запоминания.
