# 🎨 Instagram Carousel Builder — Горизонт ИИ

Конструктор продающих каруселей для Instagram с генерацией текстов на базе Google Gemini 2.5.

## 🚀 Быстрый старт

### Локально

```bash
# 1. Установка зависимостей
npm install

# 2. Создаем .env с API ключом
cp .env.local .env
# Отредактируйте .env и вставьте GEMINI_API_KEY

# 3. Запуск на localhost:3000
npm start
```

Откройте http://localhost:3000 в браузере.

---

## 📦 Деплой на Vercel (24/7)

### Шаг 1: Инициализировать Git репо

```bash
cd /Users/wasd/Desktop/Новая\ папка\ 4
git init
git add .
git commit -m "Initial commit: Instagram Carousel Builder"
```

### Шаг 2: Создать репозиторий на GitHub

1. Перейти на https://github.com/new
2. Создать репо (например: `instagram-carousel-builder`)
3. Скопировать команды для push:

```bash
git remote add origin https://github.com/YOUR_USERNAME/instagram-carousel-builder.git
git branch -M main
git push -u origin main
```

### Шаг 3: Задеплоить на Vercel

1. Перейти на https://vercel.com
2. Нажать **"New Project"**
3. Импортировать репо с GitHub
4. Vercel автоматически определит конфиг

**Важно:** На этапе **"Environment Variables"** добавить:
- **Name:** `GEMINI_API_KEY`
- **Value:** `ваш_api_key_от_google`

5. Нажать **Deploy** ✅

Готово! Сайт будет доступен по адресу типа:
```
https://instagram-carousel-builder.vercel.app
```

---

## 🔑 Где взять GEMINI_API_KEY?

1. Перейти https://console.cloud.google.com/
2. Создать новый проект
3. Включить **Generative Language API**
4. Создать API ключ (API key, не Service Account)
5. Скопировать ключ

---

## 📝 Функционал

✅ Создание каруселей 4:5 для Instagram
✅ ИИ-генерация структуры слайдов (8-10 слайдов)
✅ ИИ-улучшение текста слайдов
✅ Генерация полного поста под карусель
✅ 6 готовых тем оформления
✅ Кастомизация бренда (логотип, шрифты, цвета)
✅ Загрузка изображений
✅ Экспорт слайдов в PNG (4:5, 1080x1350)
✅ Автосохранение в браузере (localStorage)

---

## 🛠️ Структура проекта

```
├── server.js              # Node.js сервер (Express)
├── public/
│   └── index.html        # Фронтенд (полный UI)
├── .env                  # Переменные окружения (локально)
├── .env.local            # Шаблон локального .env
├── package.json          # Зависимости
├── vercel.json           # Конфиг для Vercel
└── README.md             # Эта инструкция
```

---

## 📞 Поддержка

- Если сайт не грузится → проверить в консоли браузера (F12)
- Если ИИ не работает → проверить GEMINI_API_KEY в Vercel settings
- Если потеряны данные → они сохраняются в localStorage браузера

---

**Автор:** Горизонт Центр Недвижимости  
**Сделано на:** Node.js + Express + Gemini 2.5 Flash
