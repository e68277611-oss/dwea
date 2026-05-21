# 🔧 SETUP - Инструкция по установке и запуску

## Требования

### Минимальные требования

- **Node.js**: v16 или выше
- **npm**: v8 или выше (или yarn, pnpm)
- **Git**: для клонирования репозитория
- **RAM**: 2GB минимально для разработки
- **Дисковое пространство**: 1GB для зависимостей и проекта

### Рекомендуемые требования

- **Node.js**: v18 LTS или выше
- **npm**: v9 или выше
- **RAM**: 4GB+ для комфортной разработки
- **IDE**: VS Code, WebStorm или другой редактор с TypeScript поддержкой

## Шаг 1: Клонирование репозитория

```bash
# Клонирование через HTTPS
git clone https://github.com/e68277611-oss/dwea.git

# Или через SSH (если настроены ключи)
git clone git@github.com:e68277611-oss/dwea.git

# Переход в директорию проекта
cd dwea
```

## Шаг 2: Проверка версии Node.js

```bash
# Проверка Node.js
node --version
# Должна быть v16.0.0 или выше

# Проверка npm
npm --version
# Должна быть v8.0.0 или выше
```

Если версии не подходят, установите [Node.js](https://nodejs.org/) с необходимой версией.

## Шаг 3: Установка зависимостей

```bash
# Установка npm зависимостей
npm install

# Или если используете yarn
yarn install

# Или если используете pnpm
pnpm install
```

Этот процесс может занять несколько минут. После завершения вы должны увидеть сообщение об успехе.

## Шаг 4: Конфигурация окружения

```bash
# Копирование примера переменных окружения
cp config/.env.example .env
```

Отредактируйте файл `.env` и установите необходимые значения:

```env
# config/.env
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dwea_db
DB_USER=dwea_user
DB_PASSWORD=your_password

# API Keys (если необходимо)
API_KEY=your_api_key_here
JWT_SECRET=your_jwt_secret_here
```

## Шаг 5: Запуск приложения

### Режим разработки

```bash
# Запуск с hot-reload
npm run dev

# Приложение будет доступно на http://localhost:3000
```

### Production режим

```bash
# Build проекта
npm run build

# Запуск скомпилированного кода
npm start
```

## Шаг 6: Проверка установки

```bash
# Запуск тестов
npm test

# Или в watch режиме
npm run test:watch
```

Если все тесты прошли успешно, установка завершена!

## 🐳 Установка с Docker

Если вы предпочитаете использовать Docker:

### Требования
- Docker 20.0+
- Docker Compose 1.29+

### Инструкция

```bash
# Запуск контейнеров
docker-compose up -d

# Проверка статуса
docker-compose ps

# Просмотр логов
docker-compose logs -f app
```

Приложение будет доступно на `http://localhost:3000`

## 🔌 Подключение к БД (если необходимо)

### PostgreSQL

```bash
# Установка PostgreSQL (если не установлен)
# macOS
brew install postgresql

# Ubuntu
sudo apt-get install postgresql

# Запуск сервиса
# macOS
brew services start postgresql

# Ubuntu
sudo service postgresql start
```

### Миграции БД

```bash
# Запуск миграций
npm run migrate

# Откат миграций
npm run migrate:revert
```

## 📝 Дополнительные команды

```bash
# Запуск линтера
npm run lint

# Автофиксинг lint ошибок
npm run lint:fix

# Форматирование кода
npm run format

# Проверка типов TypeScript
npm run type-check

# Генерация документации
npm run docs

# Сборка для production
npm run build

# Запуск production версии
npm start
```

## 🐛 Решение проблем

### Проблема: "Port 3000 already in use"

```bash
# Найти процесс на порту 3000
lsof -i :3000

# Убить процесс
kill -9 <PID>

# Или использовать другой порт
PORT=3001 npm run dev
```

### Проблема: "npm ERR! code EACCES"

Попробуйте исправить права доступа npm:

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```

### Проблема: "Module not found"

Переменустановите зависимости:

```bash
rm -rf node_modules package-lock.json
npm install
```

### Проблема: "Connection refused" при подключении к БД

Проверьте:
1. Запущена ли БД (`docker-compose ps`)
2. Правильные ли учетные данные в `.env`
3. Правильные ли хост и порт

```bash
# Проверить подключение PostgreSQL
psql -h localhost -U dwea_user -d dwea_db
```

## 📚 Следующие шаги

После успешной установки:

1. Прочитайте [README.md](./README.md) для ознакомления с проектом
2. Изучите [ARCHITECTURE.md](./ARCHITECTURE.md) для понимания структуры
3. Смотрите [EXAMPLES.md](./EXAMPLES.md) для примеров использования
4. Начните с [TO_DO.md](../TO_DO.md) для первых задач

## 💬 Поддержка

Если у вас возникли проблемы при установке:

1. Проверьте эту инструкцию еще раз
2. Поищите решение в [GitHub Issues](https://github.com/e68277611-oss/dwea/issues)
3. Создайте новый issue с подробным описанием проблемы

---

**Версия**: 1.0.0  
**Последнее обновление**: 2026-05-21
