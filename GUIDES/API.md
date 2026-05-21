# 🔌 API - Документация REST API

## Обзор API

REST API проекта DWEA предоставляет полный набор endpoints для управления приложением.

**Base URL**: `https://api.example.com/api` или локально `http://localhost:3000/api`

**API Version**: v1

## Аутентификация

### JWT Token

Л большинство endpoints требуют аутентификацию через JWT токен.

**Передача токена**:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

### Получение токена

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response** (200 OK):

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 86400
}
```

## Endpoints

### Authentication

#### POST /auth/register

Регистрация нового пользователя.

**Request**:

```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "name": "John Doe"
}
```

**Response** (201 Created):

```json
{
  "id": "user_123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2026-05-21T10:00:00Z"
}
```

#### POST /auth/login

Вход в систему.

**Request**:

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response** (200 OK):

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 86400,
  "user": {
    "id": "user_123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

#### POST /auth/logout

Выход из системы.

**Headers**: `Authorization: Bearer TOKEN`

**Response** (200 OK):

```json
{
  "message": "Successfully logged out"
}
```

#### POST /auth/refresh

Обновление токена.

**Headers**: `Authorization: Bearer TOKEN`

**Response** (200 OK):

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 86400
}
```

### Users

#### GET /users

Получение списка пользователей.

**Headers**: `Authorization: Bearer TOKEN`

**Query Parameters**:
- `page` (number) - Номер страницы (по умолчанию 1)
- `limit` (number) - Количество записей (по умолчанию 20)
- `search` (string) - Поиск по имени или email

**Response** (200 OK):

```json
{
  "data": [
    {
      "id": "user_123",
      "email": "user@example.com",
      "name": "John Doe",
      "createdAt": "2026-05-21T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

#### GET /users/:id

Получение данных конкретного пользователя.

**Headers**: `Authorization: Bearer TOKEN`

**Response** (200 OK):

```json
{
  "id": "user_123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2026-05-21T10:00:00Z",
  "updatedAt": "2026-05-21T15:30:00Z"
}
```

#### PUT /users/:id

Обновление данных пользователя.

**Headers**: `Authorization: Bearer TOKEN`

**Request**:

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

**Response** (200 OK):

```json
{
  "id": "user_123",
  "email": "jane@example.com",
  "name": "Jane Doe",
  "updatedAt": "2026-05-21T16:00:00Z"
}
```

#### DELETE /users/:id

Удаление пользователя.

**Headers**: `Authorization: Bearer TOKEN`

**Response** (204 No Content)

### Data

#### GET /data

Получение списка данных.

**Headers**: `Authorization: Bearer TOKEN`

**Query Parameters**:
- `page` (number)
- `limit` (number)
- `filter` (string) - Дополнительные фильтры

**Response** (200 OK):

```json
{
  "data": [
    {
      "id": "data_123",
      "title": "Sample Data",
      "description": "Description here",
      "createdAt": "2026-05-21T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 50,
    "pages": 3
  }
}
```

#### POST /data

Создание новых данных.

**Headers**: `Authorization: Bearer TOKEN`

**Request**:

```json
{
  "title": "New Data",
  "description": "Description",
  "content": "Content here"
}
```

**Response** (201 Created):

```json
{
  "id": "data_123",
  "title": "New Data",
  "description": "Description",
  "content": "Content here",
  "createdAt": "2026-05-21T10:00:00Z"
}
```

#### GET /data/:id

Получение конкретных данных.

**Headers**: `Authorization: Bearer TOKEN`

**Response** (200 OK):

```json
{
  "id": "data_123",
  "title": "New Data",
  "description": "Description",
  "content": "Content here",
  "createdAt": "2026-05-21T10:00:00Z",
  "updatedAt": "2026-05-21T15:30:00Z"
}
```

#### PUT /data/:id

Обновление данных.

**Headers**: `Authorization: Bearer TOKEN`

**Request**:

```json
{
  "title": "Updated Title",
  "description": "Updated Description"
}
```

**Response** (200 OK):

```json
{
  "id": "data_123",
  "title": "Updated Title",
  "description": "Updated Description",
  "updatedAt": "2026-05-21T16:00:00Z"
}
```

#### DELETE /data/:id

Удаление данных.

**Headers**: `Authorization: Bearer TOKEN`

**Response** (204 No Content)

## Коды ошибок

### 400 Bad Request

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Invalid request body",
    "details": {
      "email": "Email is required"
    }
  }
}
```

### 401 Unauthorized

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required"
  }
}
```

### 403 Forbidden

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You don't have permission to access this resource"
  }
}
```

### 404 Not Found

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Resource not found"
  }
}
```

### 500 Internal Server Error

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "An unexpected error occurred"
  }
}
```

## Rate Limiting

API имеет rate limiting для защиты от abuse:

- **Limit**: 1000 requests в час
- **Headers**:
  - `X-RateLimit-Limit`: 1000
  - `X-RateLimit-Remaining`: количество оставшихся запросов
  - `X-RateLimit-Reset`: время сброса в Unix timestamp

## Примеры запросов

### cURL

```bash
# Регистрация
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "name": "John Doe"
  }'

# Вход
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'

# Получение пользователей с токеном
curl -X GET http://localhost:3000/api/users \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### JavaScript/Fetch

```javascript
// Регистрация
const response = await fetch('http://localhost:3000/api/auth/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'password123',
    name: 'John Doe'
  })
});

const data = await response.json();
console.log(data);
```

### Axios

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:3000/api'
});

// Получение пользователей
const response = await api.get('/users', {
  headers: {
    Authorization: `Bearer ${token}`
  }
});

console.log(response.data);
```

## Постоянные ссылки

- [Список задач](../TO_DO.md)
- [Архитектура](./ARCHITECTURE.md)
- [Примеры](./EXAMPLES.md)
- [Главное меню документации](./README.md)
