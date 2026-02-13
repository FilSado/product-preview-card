# Frontend Mentor - Product preview card component solution

Это решение челленджа [Product preview card component на Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor помогает улучшить навыки программирования через создание реалистичных проектов.

## Содержание

- [Frontend Mentor - Product preview card component solution](#frontend-mentor---product-preview-card-component-solution)
  - [Содержание](#содержание)
  - [Обзор](#обзор)
    - [Задание](#задание)
    - [Скриншот](#скриншот)
    - [Ссылки](#ссылки)
  - [Процесс работы](#процесс-работы)
    - [Технологии](#технологии)
    - [Что я изучила](#что-я-изучила)

## Обзор

### Задание

Пользователи должны уметь:

- Видеть оптимальную раскладку в зависимости от размера экрана устройства
- Видеть состояния hover и focus для интерактивных элементов

### Скриншот

![Скриншот решения](./screenshot.png)

### Ссылки

- Live Site: [https://FilSado.github.io/product-preview-card/](https://filsado.github.io/product-preview-card/)
- GitHub репозиторий: [https://github.com/FilSado/product-preview-card](https://github.com/FilSado/product-preview-card)

## Процесс работы

### Технологии

- Семантический HTML5
- CSS кастомные свойства (переменные)
- CSS Grid для двухколоночной раскладки
- Flexbox для выравнивания элементов
- БЭМ методология для именования классов
- Mobile-first подход
- Google Fonts (Montserrat, Fraunces)
- Адаптивные изображения с `<picture>`

### Что я изучила

Во время работы над этим проектом я освоила важные концепции адаптивной верстки:

**1. CSS Grid для двухколоночной карточки:**
```css
.product-card {
  display: grid;
  grid-template-columns: 1fr; /* Мобильный */
}

@media (min-width: 768px) {
  .product-card {
    grid-template-columns: 1fr 1fr; /* Десктоп */
  }
}
```

Автор
Frontend Mentor - @FilSado
GitHub - @FilSado
