# HubD Student Management System

Система управления студентами с веб-интерфейсом для отслеживания задач и запросов.

## Структура проекта

- `hubd/` - Backend API на ASP.NET Core 8.0
- `hubfront/hubd-frontend/` - Frontend на React 18

## Исправленные проблемы

### Backend (hubd):
✅ Исправлена кодировка комментариев в Program.cs  
✅ Добавлен недостающий using System в StudentsController.cs  
✅ Исправлены настройки портов для совместимости с frontend  
✅ Настроен CORS для работы с frontend  
✅ Добавлена система аутентификации с JWT  
✅ Реализована система ролей (Admin/User)  
✅ Настроена авторизация для доступа к задачам  

### Frontend (hubfront):
✅ Обновлены версии React с 19.1.1 на 18.2.0 для совместимости  
✅ Исправлен URL API с HTTPS на HTTP для локальной разработки  
✅ Добавлена улучшенная обработка CORS ошибок  
✅ Настроен порт 5000 для backend  
✅ Добавлена система аутентификации с JWT  
✅ Созданы формы входа и регистрации  
✅ Реализована авторизация по ролям  
✅ Обновлен UI для работы с аутентификацией  

## Требования

- .NET 8.0 SDK
- Node.js 16+ и npm
- PostgreSQL 12+

## Установка и запуск

### Backend (hubd)

1. Перейдите в папку backend:
```bash
cd hubd/hubd
```

2. Восстановите зависимости:
```bash
dotnet restore
```

3. Настройте строку подключения к базе данных в `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=hubd_db;Username=your_username;Password=your_password;"
  }
}
```

4. Примените миграции:
```bash
dotnet ef database update
```

5. Запустите приложение:
```bash
dotnet run
```

API будет доступен по адресу: http://localhost:5000

### Frontend (hubfront)

1. Перейдите в папку frontend:
```bash
cd hubfront/hubd-frontend
```

2. Установите зависимости:
```bash
npm install
```

3. Запустите приложение:
```bash
npm start
```

Frontend будет доступен по адресу: http://localhost:3000

## API Endpoints

### Аутентификация (без авторизации):
- `POST /api/auth/register` - Регистрация нового пользователя
- `POST /api/auth/login` - Вход в систему
- `GET /api/auth/me` - Получить информацию о текущем пользователе

### Управление задачами (требует авторизации):
- `GET /api/students` - Получить задачи (только свои для User, все для Admin)
- `GET /api/students/completed` - Получить выполненные задачи
- `GET /api/students/pending` - Получить задачи в работе
- `GET /api/students/{id}` - Получить задачу по ID
- `POST /api/students` - Создать новую задачу (привязывается к текущему пользователю)
- `PUT /api/students/{id}` - Обновить задачу (только свою для User)
- `PUT /api/students/{id}/complete` - Отметить задачу как выполненную (только Admin)
- `PUT /api/students/{id}/reset` - Вернуть задачу в работу (только Admin)
- `DELETE /api/students/{id}` - Удалить задачу (только свою для User)

## Функциональность

### Для обычных пользователей (User):
- ✅ Регистрация и вход в систему
- ✅ Создание своих задач
- ✅ Просмотр только своих задач
- ✅ Редактирование своих задач
- ✅ Удаление своих задач

### Для администраторов (Admin):
- ✅ Все функции обычных пользователей
- ✅ Просмотр всех задач в системе
- ✅ Отметка задач как выполненных
- ✅ Сброс статуса задач
- ✅ Управление всеми задачами

### Общие функции:
- ✅ Поиск по имени, фамилии, отчеству
- ✅ Фильтрация по группе и статусу
- ✅ Примечания к выполнению задач
- ✅ Адаптивный дизайн
- ✅ JWT аутентификация

## Технологии

### Backend:
- ASP.NET Core 8.0
- Entity Framework Core
- PostgreSQL
- JWT Authentication
- Swagger/OpenAPI

### Frontend:
- React 18.2.0
- Axios для HTTP запросов
- CSS для стилизации

## Учетные данные по умолчанию

После запуска приложения создается администратор:
- **Логин:** admin
- **Пароль:** admin123
- **Email:** admin@hubd.com

Обычные пользователи могут регистрироваться через API `/api/auth/register`.
