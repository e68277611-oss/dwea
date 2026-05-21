# PROJECT_MAP - Карта структуры проекта DWEA

## 📁 Структура директорий

```
dwea/
├── src/                          # Исходный код приложения
│   ├── core/                     # Ядро приложения
│   │   ├── index.ts              # Точка входа
│   │   └── config.ts             # Конфигурация
│   ├── modules/                  # Модули функционала
│   │   ├── auth/                 # Аутентификация
│   │   ├── users/                # Управление пользователями
│   │   └── data/                 # Работа с данными
│   ├── utils/                    # Утилиты и вспомогательные функции
│   │   ├── helpers.ts
│   │   ├── validators.ts
│   │   └── constants.ts
│   ├── types/                    # TypeScript типы и интерфейсы
│   │   └── index.ts
│   └── middleware/               # Middleware
│       ├── auth.ts
│       └── error-handler.ts
│
├── tests/                        # Тесты
│   ├── unit/                     # Юнит-тесты
│   ├── integration/              # Интеграционные тесты
│   └── e2e/                      # End-to-End тесты
│
├── GUIDES/                       # Документация и гайды
│   ├── README.md                 # Основная документация
│   ├── SETUP.md                  # Инструкция установки
│   ├── API.md                    # API документация
│   ├── ARCHITECTURE.md           # Архитектура проекта
│   ├── CONTRIBUTING.md           # Правила контрибьютинга
│   └── EXAMPLES.md               # Примеры использования
│
├── examples/                     # Примеры кода
│   ├── basic/
│   └── advanced/
│
├── config/                       # Конфигурационные файлы
│   ├── .env.example              # Пример переменных окружения
│   ├── jest.config.js            # Конфиг тестов
│   └── tsconfig.json             # Конфиг TypeScript
│
├── .github/                      # GitHub специфичные файлы
│   ├── workflows/                # GitHub Actions
│   │   ├── ci.yml
│   │   ├── tests.yml
│   │   └── release.yml
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
│
├── docker/                       # Docker конфигурация
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── TO_DO.md                      # Список задач
├── IDEA.md                       # Концепция проекта
├── PROJECT_MAP.md                # Этот файл (карта проекта)
├── README.md                     # Основной README
├── CHANGELOG.md                  # История изменений
├── LICENSE                       # Лицензия
├── .gitignore                    # Git ignore
├── package.json                  # Зависимости (для Node.js)
└── package-lock.json             # Lock файл
```

## 🔄 Взаимосвязь компонентов

```
┌─────────────────────────────────────────────────────┐
│                    API Layer                         │
│            (REST/GraphQL endpoints)                  │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│               Middleware Layer                       │
│      (Auth, Error Handling, Validation)              │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│              Modules/Services                        │
│   (Auth, Users, Data Management, Business Logic)     │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│              Data Layer                              │
│         (Database, Cache, External APIs)             │
└──────────────────────────────────────────────────────┘
```

## 🔌 Основные модули

### Core Module
- **Назначение**: Инициализация и конфигурация приложения
- **Файлы**: `index.ts`, `config.ts`
- **Зависимости**: ningéne (базовые)

### Auth Module
- **Назначение**: Аутентификация и авторизация
- **Файлы**: `modules/auth/`
- **Возможности**: Login, Registration, Token Management

### Users Module
- **Назначение**: Управление пользователями
- **Файлы**: `modules/users/`
- **Возможности**: CRUD операции, Профиль, Настройки

### Data Module
- **Назначение**: Работа с данными
- **Файлы**: `modules/data/`
- **Возможности**: Получение, сохранение, обновление данных

## 📊 Зависимости между файлами

```
src/
├── index.ts (Entry point)
│   └── requires → config.ts
│   └── requires → modules/
│
├── types/
│   └── shared types for all modules
│
├── utils/
│   └── used by: modules, middleware
│
├── middleware/
│   └── used by: API layer
│
└── modules/
    ├── auth/ 
    │   └── uses → utils, types
    ├── users/
    │   └── uses → auth, utils, types
    └── data/
        └── uses → utils, types
```

## 🚀 Технологический стек

| Область | Технология | Версия |
|---------|-----------|--------|
| Runtime | Node.js | [TBD] |
| Language | TypeScript | [TBD] |
| Framework | Express/Fastify | [TBD] |
| Database | PostgreSQL/MongoDB | [TBD] |
| Testing | Jest | [TBD] |
| Linting | ESLint | [TBD] |
| Formatting | Prettier | [TBD] |

## 📖 Документация по файлам

### GUIDES/
- **README.md** - Основная информация о проекте
- **SETUP.md** - Как установить и запустить
- **API.md** - Документация API
- **ARCHITECTURE.md** - Описание архитектуры
- **CONTRIBUTING.md** - Как контрибьютить
- **EXAMPLES.md** - Примеры использования

## 🔄 Workflow разработки

1. Создайте feature branch: `git checkout -b feature/feature-name`
2. Реализуйте функцию в соответствующем модуле
3. Добавьте тесты в `tests/`
4. Обновите документацию в `GUIDES/`
5. Создайте Pull Request
6. После merge обновите `CHANGELOG.md`

## 🔗 Быстрые ссылки

- [Список задач](./TO_DO.md)
- [Идеи проекта](./IDEA.md)
- [Гайды](./GUIDES/)
- [API](./GUIDES/API.md)
- [Архитектура](./GUIDES/ARCHITECTURE.md)
