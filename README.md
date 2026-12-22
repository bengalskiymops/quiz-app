# Quiz App (Realtime)

Веб-приложение для проведения интерактивных квизов в реальном времени. Проект выполнен в рамках учебной практики (трек Web-разработки, НИТУ «МИСИС» / ООО «В КОНТАКТЕ»).

## Возможности

- Регистрация и авторизация пользователей с аутентификацией по JWT
- Разделение ролей организатора и участника
- Создание и редактирование квизов, управление вопросами (один ответ, несколько ответов, текстовый ввод, опционально изображение)
- Создание комнат и подключение участников по коду с проверкой существования комнаты
- Проведение игры в реальном времени через Socket.IO (синхронизация вопросов, таймер, таблица лидеров)
- Защита от дублирования ответов и проверка прав доступа при редактировании/удалении
- Сохранение истории игр и результатов

## Стек технологий

- **Frontend:** React, Axios, Socket.IO-client
- **Backend:** Node.js, Express, Socket.IO, Prisma ORM
- **База данных:** PostgreSQL / SQLite

## Установка и запуск

### 1. Клонировать репозиторий

```bash
git clone [https://github.com/bengalskiymops/quiz-app.git](https://github.com/bengalskiymops/quiz-app.git)
cd quiz-app
```

### 2. Установить зависимости

```bash
cd server && npm install
cd ../client && npm install
```

### 3. Настроить окружение и БД

Создай файл `server/.env` (для локального запуска с SQLite):

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="replace-with-strong-secret"
```

Примени миграции Prisma:

```bash
cd server
npx prisma migrate dev
```

### 4. Запуск

```bash
# Backend
cd server
node index.js
```

```bash
# Frontend
cd client
npm start
```
