# Kropp Fitness — Лендинг фитнес-клуба

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

Одностраничный промо-сайт фитнес-клуба Kropp, сверстанный по [макету из Figma](https://www.figma.com/design/jqJHEqm3iXxeYf5c3rMf5X/10--Free-Web-UI-designs--Community---Copy-?t=gaN7UajhFP7XCdaB-0).
Страница находится в разработке: готова адаптивная вёрстка всех ключевых секций, продолжается работа над интерактивными элементами.

---

🔗 **[Посмотреть демо на GitHub Pages](https://kutepow-petr.github.io/kropp-fitness-club-ad/)**

---

![demo.jpg](./assets/demo.jpg)

---

## ✨ Что уже реализовано

* **Семантическая разметка (HTML5).** Использованы `<header>`, `<main>`, `<section>`, `<nav>`, `<time datetime="...">` для дат, скрытые `h1`/`h2` для иерархии заголовков, aria-дружелюбные кнопки с `title` и визуально скрытым текстом.
* **Адаптивная вёрстка.** Четыре контрольные точки, перестройка сеток и типографики.
* **Кастомные компоненты и эффекты:** кастомные заголовки, кнопки и баннеры. Реализованы через псевдоэлементы `::before` и `::after`.
* **Сложные сетки и позиционирование:** через `flexbox` и `grid`.
* **Флюидная типографика.** Заголовки и текст масштабируются через `clamp()` и `min()`/`max()`, что снимает необходимость в ручных переопределениях шрифта на каждом брейкпоинте.

---

## 🚧 В процессе разработки

Проект осознанно выложен в промежуточном состоянии — чтобы показать ход работы, а не только финальный результат. Основные секции готовы, далее - 2 последних секции, слайдер, видео и footer.

---

## 📁 Структура

```text
├── fonts/               # Локальные шрифты (Heebo, Yantramanav) в woff2
├── icons/               # SVG-иконки и логотип
├── images/              # Изображения секций (motivation, join-us и др.)
├── index.html           # Разметка страницы
├── styles.css           # Нормализация, токены, блоки, адаптив
└── README.md            # Документация проекта
```

---

## 🚀 Локальный запуск
Проект не требует сборщиков или установки зависимостей:

1. Клонируйте репозиторий:
```bash
git clone https://github.com/Kutepow-Petr/ono-tebe-nado-ad.git
```

2. Откройте файл index.html в любом современном браузере (или запустите через расширение Live Server в VS Code / встроенный сервер в WebStorm).