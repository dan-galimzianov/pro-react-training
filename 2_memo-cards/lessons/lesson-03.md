# Урок 03: CSS 3D анимация переворота

## Цель урока

Создать реалистичную 3D анимацию переворота карточки с помощью CSS transforms.

---

## Теория

### Как работает 3D в CSS?

Для 3D эффекта нужны три ключевых свойства:

| Свойство | Назначение |
|----------|------------|
| `perspective` | Создаёт иллюзию глубины |
| `transform-style: preserve-3d` | Сохраняет 3D для дочерних элементов |
| `backface-visibility: hidden` | Скрывает обратную сторону элемента |

### Структура 3D карточки

```
card-container (perspective)
  └── card (вращается)
      ├── card-front (лицевая сторона)
      └── card-back (обратная сторона)
```

### Принцип работы

- Обе стороны позиционируются друг над другом (position: absolute)
- Задняя сторона изначально повёрнута на 180°
- При клике карточка поворачивается на 180°
- backface-visibility скрывает "изнанку" каждой стороны

---

## Пошаговый план реализации

### Шаг 1: Новая JSX структура

**Что нужно сделать:**
1. Измени структуру карточки в App.jsx
2. Добавь контейнер, карточку и две стороны

**Пример:**
```jsx
<div className="card-container">
  <div
    className={`card ${isFlipped ? 'flipped' : ''}`}
    onClick={handleFlip}
  >
    <div className="card-face card-front">
      <h3>Вопрос:</h3>
      <p>{card.question}</p>
    </div>
    <div className="card-face card-back">
      <h3>Ответ:</h3>
      <p>{card.answer}</p>
    </div>
  </div>
  <p className="card-hint">Нажми на карточку</p>
</div>
```

**Важно:** Класс `flipped` добавляется динамически через шаблонную строку.

---

### Шаг 2: Стили контейнера

**Что нужно сделать:**
1. Добавь perspective для 3D эффекта
2. Задай ширину контейнера

**CSS:**
```css
.card-container {
  perspective: 1000px;
  max-width: 500px;
  margin: 2rem auto;
}
```

**Про perspective:** чем меньше значение — тем сильнее 3D эффект.

---

### Шаг 3: Стили вращающейся карточки

**Что нужно сделать:**
1. Добавь preserve-3d для сохранения 3D
2. Настрой transition для плавной анимации

**CSS:**
```css
.card {
  position: relative;
  width: 100%;
  height: 300px;
  transform-style: preserve-3d;
  transition: transform 0.6s ease;
  cursor: pointer;
}

.card.flipped {
  transform: rotateY(180deg);
}
```

---

### Шаг 4: Общие стили сторон

**Что нужно сделать:**
1. Позиционируй стороны друг над другом
2. Скрой обратную сторону

**CSS:**
```css
.card-face {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

---

### Шаг 5: Стили передней стороны

**Что нужно сделать:**
1. Добавь градиентный фон
2. Настрой цвет текста

**CSS:**
```css
.card-front {
  background: linear-gradient(135deg, #667EEA 0%, #764BA2 100%);
  color: white;
}

.card-front h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  opacity: 0.9;
}

.card-front p {
  font-size: 1.2rem;
  line-height: 1.6;
  text-align: center;
}
```

---

### Шаг 6: Стили задней стороны

**Что нужно сделать:**
1. Поверни заднюю сторону на 180°
2. Добавь другой градиент

**CSS:**
```css
.card-back {
  background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
  color: white;
  transform: rotateY(180deg);
}

.card-back h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  opacity: 0.9;
}

.card-back p {
  font-size: 1.2rem;
  line-height: 1.6;
  text-align: center;
}
```

**Важно:** `transform: rotateY(180deg)` на задней стороне — обязательно!

---

### Шаг 7: Стили подсказки

**Что нужно сделать:**
1. Добавь стили для подсказки
2. Сделай пульсирующую анимацию

**CSS:**
```css
.card-hint {
  margin-top: 1.5rem;
  color: #94A3B8;
  font-size: 0.9rem;
  text-align: center;
  font-style: italic;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
```

---

### Шаг 8: Hover эффект

**Что нужно сделать:**
1. Добавь тень при наведении

**CSS:**
```css
.card:hover .card-face {
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}
```

---

## Проверь себя

- [ ] Карточка плавно переворачивается при клике
- [ ] Видна только одна сторона (вторая скрыта)
- [ ] Есть эффект 3D глубины при повороте
- [ ] Передняя и задняя стороны имеют разные цвета
- [ ] Подсказка пульсирует
- [ ] При наведении появляется тень

---

## Частые ошибки

### Нет 3D эффекта
Проверь, что на `.card-container` есть `perspective: 1000px`.

### Видны обе стороны одновременно
Добавь `backface-visibility: hidden` на `.card-face`.

### Задняя сторона показывается зеркально
Добавь `transform: rotateY(180deg)` на `.card-back`.

### Карточка не вращается
Проверь, что класс `flipped` добавляется при `isFlipped === true`.

---

## Что дальше

В **Уроке 04** мы добавим коллекцию карточек, навигацию кнопками и управление с клавиатуры.
