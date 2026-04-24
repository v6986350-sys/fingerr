# FingerBank Pro - Онлайн версия

## Запуск

### 1. Установка зависимостей
```bash
cd backend
npm install
```

### 2. Запуск сервера
```bash
cd backend
npm start
```

Сервер запустится на **http://localhost:3000**

### 3. Открытие приложения
Откройте в браузере: **http://localhost:3000**

## Функции

✅ **Авторизация/Регистрация** - вход по 6-значному коду и паролю  
✅ **Баланс и карты** - создание карт, просмотр баланса  
✅ **Переводы** - перевод между пользователями по коду  
✅ **Стена** - посты, лайки, комментарии  
✅ **Чаты** - личные сообщения и глобальный чат  
✅ **Казино** - слоты и мини-игры  
✅ **Админ-панель** - для Vortex и Roomybass  

## Структура

```
.
├── fingerbank-pro-full.html  # Фронтенд
├── backend/
│   ├── server.js             # Сервер API
│   ├── package.json          # Зависимости
│   └── db.sqlite             # База данных (создаётся автоматически)
```

## API Endpoints

### Auth
- `POST /api/auth/register` - Регистрация
- `POST /api/auth/login` - Вход

### Users
- `GET /api/users` - Все пользователи
- `GET /api/users?search=X` - Поиск
- `GET /api/users/:id` - Пользователь по ID

### Cards & Money
- `GET /api/cards/:userId` - Карты пользователя
- `POST /api/cards` - Создать карту
- `POST /api/transfer` - Перевод
- `GET /api/transactions/:userId` - История операций

### Posts
- `GET /api/posts` - Все посты
- `POST /api/posts` - Создать пост
- `POST /api/posts/:id/like` - Лайк
- `GET /api/posts/:id/comments` - Комментарии
- `POST /api/comments` - Добавить комментарий

### Chat
- `GET /api/chat/:id1/:id2` - Сообщения чата
- `POST /api/chat` - Отправить сообщение
- `GET /api/global-chat` - Глобальный чат
- `POST /api/global-chat` - Отправить в глобальный чат

### Admin
- `POST /api/admin/bonus` - Выдать бонус
- `POST /api/admin/set-badge` - Выдать значок

### Casino
- `POST /api/casino/bet` - Сделать ставку

## Деплой на хостинг

### VPS / любой Node.js хостинг:
1. Загрузите файлы на сервер
2. `cd backend && npm install`
3. `npm start` или используйте PM2: `pm2 start server.js`

### Static hosting (Netlify, Vercel):
Требуется настройка serverless функций для API.

## Примечания

- База данных хранится в `backend/db.sqlite`
- Все данные сохраняются между перезапусками
- Для продакшена рекомендуется добавить HTTPS и аутентификацию
