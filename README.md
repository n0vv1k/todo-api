# Todo API Laravel

Простое REST API для управления списком задач (To-Do List), выполненное на Laravel в рамках тестового задания на позицию Junior PHP Developer.

## Функционал

Реализованы CRUD-операции для задач:

- создание задачи
- получение списка задач
- получение одной задачи по ID
- обновление задачи
- удаление задачи

Также добавлена валидация входных данных.

## Стек

- PHP
- Laravel
- SQLite
- REST API

## Структура задачи

У задачи есть следующие поля:

- `title` — название задачи
- `description` — описание задачи
- `status` — статус задачи

## Эндпоинты API

### Получить все задачи

```http
GET /api/tasks
```

### Получить одну задачу

```http
GET /api/tasks/{id}
```

### Создать задачу

```http
POST /api/tasks
Content-Type: application/json
```

Пример тела запроса:

```json
{
  "title": "Первая задача",
  "description": "Проверка create",
  "status": "pending"
}
```

### Обновить задачу

```http
PUT /api/tasks/{id}
Content-Type: application/json
```

Пример тела запроса:

```json
{
  "title": "Обновленная задача",
  "description": "Проверка update",
  "status": "completed"
}
```

### Удалить задачу

```http
DELETE /api/tasks/{id}
```

## Валидация

Для задачи настроена валидация:

- `title` — обязательное поле
- `description` — необязательное поле
- `status` — обязательное поле

## Установка и запуск проекта

### 1. Клонировать репозиторий

```bash
git clone https://github.com/USERNAME/todo-api.git
cd todo-api
```

### 2. Установить зависимости

```bash
composer install
```

### 3. Создать файл окружения

```bash
cp .env.example .env
```

Для Windows, если команда `cp` не сработает:

```bash
copy .env.example .env
```

### 4. Сгенерировать ключ приложения

```bash
php artisan key:generate
```

### 5. Настроить SQLite

Создать файл базы данных:

```bash
type nul > database\database.sqlite
```

Или просто создать файл `database.sqlite` вручную в папке `database`.

После этого в файле `.env` указать:

```env
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
```

### 6. Выполнить миграции

```bash
php artisan migrate
```

### 7. Запустить сервер

```bash
php artisan serve
```

После запуска API будет доступно по адресу:

```text
http://127.0.0.1:8000
```

## Примеры запросов через curl

### Получить список задач

```bash
curl http://127.0.0.1:8000/api/tasks
```

### Создать задачу

```bash
curl -X POST http://127.0.0.1:8000/api/tasks \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"Первая задача\",\"description\":\"Тест API\",\"status\":\"pending\"}"
```

### Получить задачу по ID

```bash
curl http://127.0.0.1:8000/api/tasks/1
```

### Обновить задачу

```bash
curl -X PUT http://127.0.0.1:8000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"Обновленная задача\",\"description\":\"Проверка update\",\"status\":\"completed\"}"
```

### Удалить задачу

```bash
curl -X DELETE http://127.0.0.1:8000/api/tasks/1
```

## Проверка валидации

Пример некорректного запроса:

```bash
curl -X POST http://127.0.0.1:8000/api/tasks \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"\",\"description\":\"Без заголовка\",\"status\":\"pending\"}"
```

Ожидаемый результат: ошибка валидации, так как `title` не должен быть пустым.

## Что выполнено по ТЗ

- создан Laravel-проект
- реализован REST API с CRUD-операциями
- добавлена валидация данных
- использована SQLite база данных
- проект готов к загрузке в GitHub