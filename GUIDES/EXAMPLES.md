# 📚 EXAMPLES - Примеры использования

## Быстрые примеры

### Установка и запуск

```bash
# Клонирование проекта
git clone https://github.com/e68277611-oss/dwea.git
cd dwea

# Установка зависимостей
npm install

# Запуск в режиме разработки
npm run dev

# Приложение доступно на http://localhost:3000
```

## Примеры API запросов

### 1. Аутентификация

#### Регистрация пользователя

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!",
    "name": "John Doe"
  }'
```

Ответ:

```json
{
  "id": "user_123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2026-05-21T10:00:00Z"
}
```

#### Вход в систему

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!"
  }'
```

Ответ:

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

### 2. Работа с пользователями

#### Получение профиля текущего пользователя

```bash
curl -X GET http://localhost:3000/api/users/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### Список пользователей

```bash
curl -X GET "http://localhost:3000/api/users?page=1&limit=10&search=john" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### Получение конкретного пользователя

```bash
curl -X GET http://localhost:3000/api/users/user_123 \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### Обновление профиля

```bash
curl -X PUT http://localhost:3000/api/users/user_123 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com"
  }'
```

## Примеры кода на JavaScript/TypeScript

### Пример 1: Создание API клиента

```typescript
// client.ts
import axios, { AxiosInstance } from 'axios';

class APIClient {
  private client: AxiosInstance;
  private token: string | null = null;

  constructor(baseURL: string) {
    this.client = axios.create({
      baseURL,
      headers: {
        'Content-Type': 'application/json'
      }
    });

    // Автоматически добавляем token в headers
    this.client.interceptors.request.use((config) => {
      if (this.token) {
        config.headers.Authorization = `Bearer ${this.token}`;
      }
      return config;
    });
  }

  async register(email: string, password: string, name: string) {
    const response = await this.client.post('/auth/register', {
      email,
      password,
      name
    });
    return response.data;
  }

  async login(email: string, password: string) {
    const response = await this.client.post('/auth/login', {
      email,
      password
    });
    this.token = response.data.token;
    return response.data;
  }

  async getUsers(page = 1, limit = 20) {
    const response = await this.client.get('/users', {
      params: { page, limit }
    });
    return response.data;
  }

  async getUser(id: string) {
    const response = await this.client.get(`/users/${id}`);
    return response.data;
  }

  async updateUser(id: string, data: any) {
    const response = await this.client.put(`/users/${id}`, data);
    return response.data;
  }
}

export default APIClient;
```

### Пример 2: Использование API клиента

```typescript
// main.ts
import APIClient from './client';

async function main() {
  const api = new APIClient('http://localhost:3000/api');

  try {
    // Регистрация
    console.log('Registering user...');
    const user = await api.register(
      'john@example.com',
      'SecurePass123!',
      'John Doe'
    );
    console.log('Registered:', user);

    // Вход
    console.log('\nLogging in...');
    const auth = await api.login(
      'john@example.com',
      'SecurePass123!'
    );
    console.log('Logged in, token:', auth.token.substring(0, 10) + '...');

    // Получение списка пользователей
    console.log('\nGetting users...');
    const users = await api.getUsers();
    console.log('Users:', users.data);

    // Получение конкретного пользователя
    console.log('\nGetting user profile...');
    const profile = await api.getUser(user.id);
    console.log('Profile:', profile);

    // Обновление профиля
    console.log('\nUpdating profile...');
    const updated = await api.updateUser(user.id, {
      name: 'John Smith'
    });
    console.log('Updated:', updated);
  } catch (error) {
    console.error('Error:', error);
  }
}

main();
```

### Пример 3: React компонент для входа

```typescript
// LoginComponent.tsx
import React, { useState } from 'react';
import APIClient from './client';

const api = new APIClient('http://localhost:3000/api');

interface LoginFormData {
  email: string;
  password: string;
}

export const LoginComponent: React.FC = () => {
  const [formData, setFormData] = useState<LoginFormData>({
    email: '',
    password: ''
  });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);

    try {
      const response = await api.login(
        formData.email,
        formData.password
      );
      console.log('Login successful:', response.user);
      // Сохраните token в localStorage
      localStorage.setItem('token', response.token);
      // Перенаправьте на главную страницу
      window.location.href = '/';
    } catch (err: any) {
      setError(err.response?.data?.error?.message || 'Login failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <h2>Login</h2>
      {error && <p style={{ color: 'red' }}>{error}</p>}
      
      <input
        type="email"
        name="email"
        placeholder="Email"
        value={formData.email}
        onChange={handleChange}
        required
      />
      
      <input
        type="password"
        name="password"
        placeholder="Password"
        value={formData.password}
        onChange={handleChange}
        required
      />
      
      <button type="submit" disabled={loading}>
        {loading ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
};
```

### Пример 4: Vue компонент для регистрации

```vue
<!-- RegisterComponent.vue -->
<template>
  <form @submit.prevent="handleSubmit">
    <h2>Register</h2>
    
    <div v-if="error" class="error">{{ error }}</div>
    
    <input
      v-model="formData.name"
      type="text"
      placeholder="Full Name"
      required
    />
    
    <input
      v-model="formData.email"
      type="email"
      placeholder="Email"
      required
    />
    
    <input
      v-model="formData.password"
      type="password"
      placeholder="Password"
      required
    />
    
    <button type="submit" :disabled="loading">
      {{ loading ? 'Registering...' : 'Register' }}
    </button>
  </form>
</template>

<script>
import APIClient from './client';

const api = new APIClient('http://localhost:3000/api');

export default {
  name: 'RegisterComponent',
  data() {
    return {
      formData: {
        name: '',
        email: '',
        password: ''
      },
      loading: false,
      error: null
    };
  },
  methods: {
    async handleSubmit() {
      this.loading = true;
      this.error = null;

      try {
        const user = await api.register(
          this.formData.email,
          this.formData.password,
          this.formData.name
        );
        console.log('Registration successful:', user);
        this.$router.push('/login');
      } catch (err) {
        this.error = err.response?.data?.error?.message || 'Registration failed';
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style scoped>
.error {
  color: red;
  margin-bottom: 10px;
}
</style>
```

### Пример 5: Тестирование функции сервиса

```typescript
// user.service.test.ts
import { UserService } from './user.service';
import { UserRepository } from './user.repository';

describe('UserService', () => {
  let service: UserService;
  let mockRepository: jest.Mocked<UserRepository>;

  beforeEach(() => {
    mockRepository = {
      findByEmail: jest.fn(),
      create: jest.fn(),
      findById: jest.fn(),
      update: jest.fn(),
      delete: jest.fn()
    } as any;

    service = new UserService(mockRepository);
  });

  describe('createUser', () => {
    it('should create a new user successfully', async () => {
      const userData = {
        email: 'test@example.com',
        password: 'password123',
        name: 'Test User'
      };

      mockRepository.findByEmail.mockResolvedValue(null);
      mockRepository.create.mockResolvedValue({
        id: 'user_123',
        ...userData
      });

      const result = await service.createUser(userData);

      expect(result.id).toBe('user_123');
      expect(mockRepository.findByEmail).toHaveBeenCalledWith(userData.email);
      expect(mockRepository.create).toHaveBeenCalled();
    });

    it('should throw error if user already exists', async () => {
      const userData = {
        email: 'existing@example.com',
        password: 'password123',
        name: 'Test User'
      };

      mockRepository.findByEmail.mockResolvedValue({
        id: 'user_456',
        email: userData.email,
        name: 'Existing User'
      });

      await expect(service.createUser(userData)).rejects.toThrow('User already exists');
    });
  });
});
```

## Практические сценарии

### Сценарий 1: Работа с пользовательской сессией

```typescript
// sessionManager.ts
class SessionManager {
  private token: string | null = null;
  private user: any = null;

  setToken(token: string): void {
    this.token = token;
    localStorage.setItem('auth_token', token);
  }

  getToken(): string | null {
    return this.token || localStorage.getItem('auth_token');
  }

  setUser(user: any): void {
    this.user = user;
    localStorage.setItem('user', JSON.stringify(user));
  }

  getUser(): any {
    return this.user || JSON.parse(localStorage.getItem('user') || 'null');
  }

  clearSession(): void {
    this.token = null;
    this.user = null;
    localStorage.removeItem('auth_token');
    localStorage.removeItem('user');
  }

  isAuthenticated(): boolean {
    return !!this.getToken();
  }
}

export const sessionManager = new SessionManager();
```

### Сценарий 2: Обработка ошибок API

```typescript
// errorHandler.ts
export class APIError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    public details?: any
  ) {
    super(code);
  }
}

export function handleAPIError(error: any): APIError {
  if (error.response) {
    return new APIError(
      error.response.status,
      error.response.data?.error?.code || 'UNKNOWN_ERROR',
      error.response.data?.error?.details
    );
  }

  return new APIError(500, 'NETWORK_ERROR');
}

// Использование
try {
  await api.login(email, password);
} catch (error) {
  const apiError = handleAPIError(error);
  if (apiError.statusCode === 401) {
    console.log('Invalid credentials');
  } else if (apiError.statusCode === 404) {
    console.log('User not found');
  }
}
```

---

Для более полной информации смотрите:
- [Документация API](./API.md)
- [Архитектура](./ARCHITECTURE.md)
- [Гайд по установке](./SETUP.md)
