# 🏗️ ARCHITECTURE - Архитектура проекта DWEA

## Обзор архитектуры

Проект DWEA построен на модульной архитектуре с использованием паттернов Design Patterns. Это позволяет легко расширять функционал и поддерживать чистоту кода.

## Общая структура

```
┌─────────────────────────────────────┐
│         API Layer (REST/GraphQL)    │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Middleware & Validators        │
│   (Auth, Error, Validation)         │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│         Service Layer               │
│   (Business Logic, Modules)         │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Repository Layer               │
│    (Database Access, ORM)           │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│         Data Layer                  │
│   (Database, Cache, External APIs)  │
└─────────────────────────────────────┘
```

## Слои архитектуры

### 1. API Layer

**Локация**: `src/routes/` или контроллеры в `src/modules/*/controller.ts`

**Ответственность**:
- Обработка HTTP запросов
- Валидация входных данных
- Форматирование ответов
- Обработка ошибок на уровне API

**Пример**:
```typescript
// src/modules/users/controller.ts
export class UsersController {
  async getUser(req: Request, res: Response) {
    const userId = req.params.id;
    const user = await this.userService.findById(userId);
    res.json(user);
  }
}
```

### 2. Middleware & Validators

**Локация**: `src/middleware/`

**Ответственность**:
- Аутентификация (Auth middleware)
- Глобальная обработка ошибок
- Логирование
- CORS, Rate Limiting
- Валидация данных

**Пример**:
```typescript
// src/middleware/auth.ts
export const authMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'Unauthorized' });
  
  try {
    const decoded = verifyToken(token);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(403).json({ error: 'Invalid token' });
  }
};
```

### 3. Service Layer

**Локация**: `src/modules/*/service.ts`

**Ответственность**:
- Бизнес-логика
- Координация между модулями
- Преобразование данных
- Бизнес-правила

**Пример**:
```typescript
// src/modules/users/service.ts
export class UsersService {
  constructor(private userRepository: UserRepository) {}
  
  async createUser(userData: CreateUserDTO): Promise<User> {
    // Проверка существования пользователя
    const exists = await this.userRepository.findByEmail(userData.email);
    if (exists) throw new Error('User already exists');
    
    // Хэширование пароля
    const hashedPassword = await hashPassword(userData.password);
    
    // Сохранение
    return this.userRepository.create({
      ...userData,
      password: hashedPassword
    });
  }
}
```

### 4. Repository Layer

**Локация**: `src/modules/*/repository.ts`

**Ответственность**:
- Абстракция доступа к данным
- CRUD операции
- Запросы к БД
- Кэширование

**Пример**:
```typescript
// src/modules/users/repository.ts
export class UserRepository {
  constructor(private db: Database) {}
  
  async findById(id: string): Promise<User | null> {
    return this.db.query('SELECT * FROM users WHERE id = $1', [id]);
  }
  
  async create(user: CreateUserDTO): Promise<User> {
    return this.db.query(
      'INSERT INTO users (email, password) VALUES ($1, $2) RETURNING *',
      [user.email, user.password]
    );
  }
}
```

### 5. Data Layer

**Локация**: `src/core/database.ts`, интеграции

**Ответственность**:
- Подключение к БД
- Кэш (Redis)
- Внешние API
- Очереди сообщений

## Модули (Features)

### Структура модуля

Каждый модуль включает:

```
src/modules/moduleName/
├── controller.ts       # Обработчики запросов
├── service.ts          # Бизнес-логика
├── repository.ts       # Доступ к данным
├── dto.ts              # Data Transfer Objects
├── entity.ts           # Сущность (для TypeORM, Prisma)
├── routes.ts           # Маршруты модуля
├── types.ts            # TypeScript типы
└── __tests__/          # Тесты
    ├── service.test.ts
    ├── controller.test.ts
    └── integration.test.ts
```

### Пример модуля: Users

```typescript
// src/modules/users/index.ts
export { UsersController } from './controller';
export { UsersService } from './service';
export { UserRepository } from './repository';
export { usersRoutes } from './routes';
export * from './types';
```

## Design Patterns

### 1. Dependency Injection

```typescript
// Инъекция зависимостей через конструктор
class UsersService {
  constructor(
    private userRepository: UserRepository,
    private emailService: EmailService
  ) {}
}

// Или с использованием IoC контейнера
const userService = container.get<UsersService>(UsersService);
```

### 2. Factory Pattern

```typescript
// src/modules/users/factory.ts
export class UserFactory {
  static create(data: CreateUserDTO): User {
    return new User({
      ...data,
      createdAt: new Date(),
      id: generateId()
    });
  }
}
```

### 3. Strategy Pattern

```typescript
// Различные стратегии аутентификации
interface AuthStrategy {
  authenticate(credentials: Credentials): Promise<User>;
}

class JWTStrategy implements AuthStrategy {
  async authenticate(credentials: Credentials): Promise<User> {
    // Реализация JWT аутентификации
  }
}

class OAuthStrategy implements AuthStrategy {
  async authenticate(credentials: Credentials): Promise<User> {
    // Реализация OAuth аутентификации
  }
}
```

### 4. Observer Pattern

```typescript
// Система событий
class EventBus {
  private listeners: Map<string, Function[]> = new Map();
  
  on(event: string, listener: Function) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    this.listeners.get(event)!.push(listener);
  }
  
  emit(event: string, data: any) {
    const listeners = this.listeners.get(event) || [];
    listeners.forEach(listener => listener(data));
  }
}
```

## Типы данных (DTOs)

```typescript
// src/modules/users/dto.ts

export class CreateUserDTO {
  email: string;
  password: string;
  name: string;
  // Другие поля
}

export class UpdateUserDTO {
  email?: string;
  name?: string;
  // Поля опциональны для обновления
}

export class UserResponseDTO {
  id: string;
  email: string;
  name: string;
  createdAt: Date;
  // Не включаем пароль!
}
```

## Обработка ошибок

```typescript
// src/core/errors/AppError.ts
export class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public code: string
  ) {
    super(message);
  }
}

// src/core/errors/handlers.ts
export const errorHandler = (err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message
      }
    });
  }
  
  res.status(500).json({
    error: {
      code: 'INTERNAL_SERVER_ERROR',
      message: 'An unexpected error occurred'
    }
  });
};
```

## Конфигурация

```typescript
// src/core/config.ts
export const config = {
  app: {
    port: process.env.PORT || 3000,
    nodeEnv: process.env.NODE_ENV || 'development',
    apiPrefix: '/api'
  },
  database: {
    host: process.env.DB_HOST,
    port: parseInt(process.env.DB_PORT!),
    name: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD
  },
  auth: {
    jwtSecret: process.env.JWT_SECRET,
    jwtExpiry: process.env.JWT_EXPIRY || '24h'
  }
};
```

## Тестирование

### Unit Tests

```typescript
// src/modules/users/__tests__/service.test.ts
describe('UsersService', () => {
  let service: UsersService;
  let repository: MockUserRepository;
  
  beforeEach(() => {
    repository = new MockUserRepository();
    service = new UsersService(repository);
  });
  
  it('should create a user', async () => {
    const user = await service.createUser({
      email: 'test@example.com',
      password: 'password123',
      name: 'Test User'
    });
    
    expect(user).toBeDefined();
    expect(user.email).toBe('test@example.com');
  });
});
```

### Integration Tests

```typescript
// src/modules/users/__tests__/integration.test.ts
describe('Users API', () => {
  it('POST /api/users should create a user', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({
        email: 'test@example.com',
        password: 'password123',
        name: 'Test User'
      });
    
    expect(response.status).toBe(201);
    expect(response.body.id).toBeDefined();
  });
});
```

## Масштабирование

Проект спроектирован для легкого масштабирования:

1. **Микросервисы**: Каждый модуль может быть отделен в отдельный микросервис
2. **Кэширование**: Redis для кэширования часто используемых данных
3. **Очереди**: Bull/RabbitMQ для асинхронных операций
4. **API Gateway**: Kong/Express для балансировки нагрузки

## Безопасность

### Best Practices

1. **Валидация входных данных**
2. **SQL Injection защита** (используем параметризованные запросы)
3. **XSS защита**
4. **CSRF токены**
5. **Rate Limiting**
6. **HTTPS**
7. **Шифрование паролей** (bcrypt, argon2)
8. **JWT для аутентификации**

---

Для более подробной информации смотрите [README.md](./README.md) и [EXAMPLES.md](./EXAMPLES.md).
