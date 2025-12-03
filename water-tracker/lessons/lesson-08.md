# Урок 8: Визуализация данных с Chart.js

## Цель урока

Научиться интегрировать сторонние библиотеки и создавать интерактивные графики для визуализации статистики.

## Что будем делать?

Добавим графики, которые покажут:
- Прогресс выполнения цели за последние 7 дней (столбчатая диаграмма)
- Распределение объема по времени суток (круговая диаграмма)

## Шаг 1: Установка библиотеки

### Задача 1.1: Установите Chart.js и react-chartjs-2

Откройте терминал и выполните:

```bash
npm install chart.js react-chartjs-2
```

**Что мы установили:**
- `chart.js` - библиотека для создания графиков
- `react-chartjs-2` - React-обертка для Chart.js

## Шаг 2: Создаем компонент WeeklyChart

### Задача 2.1: Регистрация компонентов Chart.js

Создайте `src/components/WeeklyChart.jsx`:

1. Импортируйте необходимые компоненты:
```javascript
import { Bar } from 'react-chartjs-2'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  Title,
  Tooltip,
  Legend
} from 'chart.js'
```

2. Зарегистрируйте компоненты:
```javascript
ChartJS.register(
  CategoryScale,
  LinearScale,
  BarElement,
  Title,
  Tooltip,
  Legend
)
```

**Важно:** Регистрация нужна для уменьшения размера bundle.

### Задача 2.2: Подготовьте данные для графика

Функция должна принимать `waterEntries` и `dailyGoal`.

Создайте функцию для получения последних 7 дней:

1. Получите массив последних 7 дат (включая сегодня)
2. Для каждой даты вычислите общий объем воды
3. Отформатируйте даты для отображения (день недели)

**Пример структуры:**
```javascript
const getLast7Days = () => {
  const days = []
  for (let i = 6; i >= 0; i--) {
    const date = new Date()
    date.setDate(date.getDate() - i)
    days.push(date.toISOString().split('T')[0])
  }
  return days
}
```

### Задача 2.3: Создайте объект данных для Chart.js

Формат данных Chart.js:

```javascript
const data = {
  labels: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'],
  datasets: [
    {
      label: 'Выпито воды (мл)',
      data: [1500, 2000, 1800, 2200, 1900, 2100, 1700],
      backgroundColor: 'rgba(33, 150, 243, 0.6)',
      borderColor: 'rgba(33, 150, 243, 1)',
      borderWidth: 2
    },
    {
      label: 'Цель (мл)',
      data: [2000, 2000, 2000, 2000, 2000, 2000, 2000],
      borderColor: 'rgba(244, 67, 54, 1)',
      borderWidth: 2,
      type: 'line',
      borderDash: [5, 5]
    }
  ]
}
```

### Задача 2.4: Настройте опции графика

```javascript
const options = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      position: 'top'
    },
    title: {
      display: true,
      text: 'Прогресс за неделю'
    }
  },
  scales: {
    y: {
      beginAtZero: true,
      title: {
        display: true,
        text: 'Объем (мл)'
      }
    }
  }
}
```

### Задача 2.5: Отрендерите график

Верните JSX:

```javascript
return (
  <div className="chart-container">
    <Bar data={data} options={options} />
  </div>
)
```

## Шаг 3: Создаем компонент TimeDistributionChart

### Задача 3.1: Создайте файл TimeDistributionChart.jsx

Импортируйте `Pie` вместо `Bar` и нужные компоненты:

```javascript
import { Pie } from 'react-chartjs-2'
import {
  Chart as ChartJS,
  ArcElement,
  Tooltip,
  Legend
} from 'chart.js'

ChartJS.register(ArcElement, Tooltip, Legend)
```

### Задача 3.2: Распределите записи по времени суток

Создайте функцию, которая группирует записи:

1. Утро (6:00 - 12:00)
2. День (12:00 - 18:00)
3. Вечер (18:00 - 00:00)
4. Ночь (00:00 - 6:00)

**Подсказка:** Используйте `entry.time` и `parseInt()` для получения часа.

### Задача 3.3: Создайте данные для круговой диаграммы

```javascript
const data = {
  labels: ['Утро', 'День', 'Вечер', 'Ночь'],
  datasets: [
    {
      label: 'Объем воды (мл)',
      data: [morningTotal, afternoonTotal, eveningTotal, nightTotal],
      backgroundColor: [
        'rgba(255, 206, 86, 0.6)',
        'rgba(54, 162, 235, 0.6)',
        'rgba(153, 102, 255, 0.6)',
        'rgba(75, 192, 192, 0.6)'
      ],
      borderColor: [
        'rgba(255, 206, 86, 1)',
        'rgba(54, 162, 235, 1)',
        'rgba(153, 102, 255, 1)',
        'rgba(75, 192, 192, 1)'
      ],
      borderWidth: 2
    }
  ]
}
```

## Шаг 4: Добавляем графики в App

### Задача 4.1: Создайте секцию Charts

В `App.jsx`, после WaterHistory, добавьте:

1. Контейнер с классом `charts-section`
2. Заголовок "Статистика"
3. Два графика в отдельных контейнерах

```javascript
<div className="charts-section">
  <h2>Статистика</h2>
  <div className="charts-grid">
    <WeeklyChart waterEntries={waterEntries} dailyGoal={dailyGoal} />
    <TimeDistributionChart entries={todayEntries} />
  </div>
</div>
```

## Шаг 5: Стилизация графиков

### Задача 5.1: Стили для секции графиков

В `App.css` добавьте:

1. **Для `.charts-section`:**
   - Margin: 2rem 0

2. **Для `.charts-grid`:**
   - Display: grid
   - Grid-template-columns: repeat(auto-fit, minmax(400px, 1fr))
   - Gap: 2rem
   - Margin-top: 1rem

3. **Для `.chart-container`:**
   - Фон: white
   - Padding: 1.5rem
   - Скругление: 12px
   - Тень: 0 2px 8px rgba(0, 0, 0, 0.1)
   - Height: 300px (для фиксированной высоты)

## Шаг 6: Добавляем условный рендеринг

### Задача 6.1: Показывайте графики только при наличии данных

В App.jsx:

1. Проверьте, есть ли записи хотя бы за один день
2. Если нет - не показывайте секцию с графиками

```javascript
{Object.keys(waterEntries).length > 0 && (
  <div className="charts-section">
    {/* графики */}
  </div>
)}
```

### Задача 6.2: Добавьте сообщение для пустого состояния

Если данных нет, покажите:

```javascript
<div className="empty-charts">
  <p>Начните добавлять записи, чтобы увидеть статистику</p>
</div>
```

## Проверьте результат

Приложение должно:
- Показывать столбчатый график за последние 7 дней
- Показывать линию цели на графике
- Показывать круговую диаграмму распределения по времени суток
- Графики должны быть адаптивными
- При отсутствии данных графики скрыты

## Важные концепции

### 1. Регистрация компонентов Chart.js

Chart.js v3+ требует явной регистрации компонентов для уменьшения размера:

```javascript
ChartJS.register(CategoryScale, LinearScale, BarElement, Title, Tooltip, Legend)
```

### 2. Структура данных Chart.js

```javascript
{
  labels: ['Метка 1', 'Метка 2'],
  datasets: [{
    label: 'Название набора данных',
    data: [значение1, значение2],
    backgroundColor: 'цвет',
    borderColor: 'цвет границы'
  }]
}
```

### 3. Типы графиков

- **Bar** - столбчатая диаграмма
- **Line** - линейный график
- **Pie** - круговая диаграмма
- **Doughnut** - кольцевая диаграмма
- **Radar** - радарная диаграмма

### 4. Responsive графики

```javascript
options={{
  responsive: true, // Подстраивается под контейнер
  maintainAspectRatio: false // Не сохраняет соотношение сторон
}}
```

## Задание для самостоятельной работы

1. **Добавьте линейный график тренда:**
   - График за последние 30 дней
   - Линия тренда (среднее скользящее за 7 дней)
   - Используйте `Line` компонент

2. **Добавьте интерактивность:**
   - При клике на столбец графика - переход к этому дню
   - Используйте опцию `onClick` в options

3. **Добавьте кнопку экспорта графика:**
   - Используйте `chartRef.current.toBase64Image()`
   - Скачайте как PNG
   - Кнопка "Скачать график"

4. **Добавьте сравнение с предыдущей неделей:**
   - Два набора данных на одном графике
   - Разные цвета для текущей и предыдущей недели

## Частые ошибки

### Ошибка 1: Забыли зарегистрировать компоненты

```javascript
// ❌ Ошибка: "category is not a registered scale"
<Bar data={data} />

// ✅ Правильно:
ChartJS.register(CategoryScale, LinearScale, BarElement, ...)
<Bar data={data} />
```

### Ошибка 2: Неправильная структура данных

```javascript
// ❌ Неправильно:
const data = [1, 2, 3]

// ✅ Правильно:
const data = {
  labels: ['A', 'B', 'C'],
  datasets: [{ data: [1, 2, 3], ... }]
}
```

### Ошибка 3: Проблемы с высотой графика

```javascript
// Если график не отображается, установите явную высоту:
.chart-container {
  height: 300px;
}

// И в options:
options={{
  maintainAspectRatio: false
}}
```

## Что нового мы узнали?

- Установка и использование npm-пакетов
- Интеграция сторонних библиотек в React
- Создание различных типов графиков с Chart.js
- Подготовка и форматирование данных для визуализации
- Настройка внешнего вида и поведения графиков
- Адаптивные графики
- Условный рендеринг компонентов

## Что дальше?

В следующем уроке мы улучшим визуальное оформление приложения и добавим адаптивный дизайн!

---

**Предыдущий урок:** [Урок 7: История за несколько дней](./lesson-07.md)
**Следующий урок:** [Урок 9: Стилизация и адаптивный дизайн](./lesson-09.md)
