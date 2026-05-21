# 🤝 CONTRIBUTING - Правила контрибьютинга

Спасибо за интерес к проекту DWEA! Это руководство поможет вам правильно контрибьютить в проект.

## Кодекс поведения

Мы обязуемся предоставлять дружелюбную, безопасную и приветствующую среду для всех. При взаимодействии с проектом:

- Будьте уважительны к другим разработчикам
- Принимайте конструктивную критику
- Сосредоточьтесь на том, что лучше для сообщества
- Проявляйте эмпатию к другим членам сообщества

## Как начать

### 1. Fork репозитория

```bash
# Перейдите на https://github.com/e68277611-oss/dwea
# Нажмите кнопку "Fork" в правом верхнем углу
```

### 2. Клонируйте ваш fork

```bash
git clone https://github.com/YOUR_USERNAME/dwea.git
cd dwea
```

### 3. Добавьте upstream репозиторий

```bash
git remote add upstream https://github.com/e68277611-oss/dwea.git
```

### 4. Создайте feature branch

```bash
git checkout -b feature/your-feature-name
```

## Типы контрибьюций

### Сообщение об ошибке (Bug Report)

Если вы нашли ошибку:

1. **Проверьте** что проблема не была ранее сообщена
2. **Создайте issue** с подробным описанием
3. **Включите**:
   - Версию Node.js и npm
   - Операционную систему
   - Полный stack trace (если применимо)
   - Минимальный пример кода для воспроизведения

**Шаблон issue**:

```markdown
## Описание ошибки
Четкое и краткое описание проблемы.

## Шаги для воспроизведения
1. Сделайте это
2. Потом это
3. Увидите ошибку

## Ожидаемое поведение
Что должно было произойти

## Фактическое поведение
Что произошло на самом деле

## Окружение
- Node.js: v16.x
- npm: v8.x
- ОС: macOS/Windows/Linux
```

### Запрос функции (Feature Request)

1. **Используйте** понятный заголовок
2. **Опишите** функцию детально
3. **Обоснуйте** зачем эта функция нужна
4. **Приведите** примеры использования

```markdown
## Описание функции
Описание желаемой функции.

## Мотивация
Почему эта функция полезна?

## Примеры
Как она должна использоваться?
```

### Code Contribution

## Процесс разработки

### 1. Синхронизация с upstream

```bash
git fetch upstream
git rebase upstream/main
```

### 2. Разработка

- Используйте содержательные имена переменных
- Добавьте комментарии для сложного кода
- Следуйте стилю кода проекта
- Пишите юнит-тесты для новой функциональности

### 3. Тестирование

```bash
# Запуск всех тестов
npm test

# Запуск тестов в watch режиме
npm run test:watch

# Проверка покрытия
npm run test:coverage
```

### 4. Линтинг и форматирование

```bash
# Проверка кода
npm run lint

# Автофиксинг
npm run lint:fix

# Форматирование
npm run format
```

### 5. Commits

Используйте содержательные сообщения комитов:

```bash
# Хорошо
git commit -m "feat: add user authentication module"
git commit -m "fix: resolve race condition in database queries"
git commit -m "docs: update API documentation"

# Плохо
git commit -m "update"
git commit -m "fix stuff"
git commit -m "changes"
```

### Формат сообщения комита

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat` - Новая функция
- `fix` - Исправление ошибки
- `docs` - Изменения документации
- `style` - Форматирование (не влияет на функциональность)
- `refactor` - Переписание кода
- `perf` - Улучшение производительности
- `test` - Добавление тестов
- `chore` - Конфигурация, обновления зависимостей

**Пример**:

```
feat(users): add email verification

Add email verification step during user registration.
Users receive an email with verification link.

Closes #123
```

## Pull Request (PR) Процесс

### 1. Создание PR

```bash
git push origin feature/your-feature-name
```

Затем откройте PR на GitHub.

### 2. Описание PR

Попытайтесь выполнить PR шаблон:

```markdown
## Описание
Описание изменений.

## Тип изменения
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Breaking change

## Как тестировать
1. Шаг 1
2. Шаг 2
3. Ожидаемый результат

## Checklist
- [ ] Код следует стилю проекта
- [ ] Добавлены tests
- [ ] Документация обновлена
- [ ] Нет новых warnings
- [ ] PR имеет описание

## Связанные Issues
Closes #123
```

### 3. Ревью

- **Будьте конструктивны** - давайте полезный feedback
- **Отвечайте на комментарии** - объясняйте ваши выборы
- **Исправляйте рекомендуемое** - или обоснуйте почему нет
- **Спасибо за время** - ревьюеры делают это добровольно

### 4. Слияние

После одобрения PR будет слит в main ветку. После этого:

1. Удалите feature branch
2. Синхронизируйте локальный репозиторий
3. Обновите документацию если необходимо

```bash
git checkout main
git pull upstream main
git branch -d feature/your-feature-name
```

## Стиль кода

### TypeScript

- ��спользуйте строгую типизацию (`strict: true` в tsconfig.json)
- Избегайте `any` типов
- Используйте interfaces для контрактов
- Придерживайтесь PascalCase для классов и interfaces
- Придерживайтесь camelCase для переменных и функций

```typescript
// Хорошо
interface User {
  id: string;
  email: string;
  name: string;
}

class UserService {
  getUserById(userId: string): Promise<User> {
    // implementation
  }
}

// Плохо
interface user {
  id: any;
  email: any;
}

function getUserById(id) {
  // implementation
}
```

### Функции

- Функции должны быть небольшими и иметь одну ответственность
- Максимум 20-30 строк на функцию
- Используйте описательные имена
- Добавляйте JSDoc комментарии

```typescript
/**
 * Получает пользователя по ID
 * @param userId - ID пользователя
 * @returns Объект пользователя или null
 */
async function getUserById(userId: string): Promise<User | null> {
  return database.query('SELECT * FROM users WHERE id = $1', [userId]);
}
```

### Комментарии

- Пишите комментарии для сложной логики
- Объясняйте "почему", а не "что"
- Не пишите очевидные комментарии

```typescript
// Хорошо: объясняет "почему"
// Мы кэшируем результат на 5 минут для снижения нагрузки на БД
const cached = cache.get(key) || await fetchFromDB();

// Плохо: очевидный комментарий
const x = 1; // присвоим x значение 1
```

## Тестирование

### Что тестировать

1. **Функциональность** - работает ли функция как ожидается?
2. **Edge cases** - как ведет себя с экстремальными значениями?
3. **Ошибки** - правильно ли обрабатываются ошибки?
4. **Интеграция** - правильно ли модули работают вместе?

### Пример теста

```typescript
describe('UserService', () => {
  let service: UserService;
  let repository: UserRepository;
  
  beforeEach(() => {
    repository = new MockUserRepository();
    service = new UserService(repository);
  });
  
  describe('createUser', () => {
    it('should create a user successfully', async () => {
      const userData = {
        email: 'test@example.com',
        password: 'password123',
        name: 'Test User'
      };
      
      const user = await service.createUser(userData);
      
      expect(user.id).toBeDefined();
      expect(user.email).toBe(userData.email);
    });
    
    it('should throw error if user already exists', async () => {
      // Test duplicate user
      await expect(service.createUser(userData)).rejects.toThrow();
    });
  });
});
```

## Документирование

### README

- Оставьте README обновленным
- Добавьте примеры для новых функций
- Обновите table of contents если нужно

### API документирование

- Используйте JSDoc для функций
- Документируйте параметры и возвращаемые значения
- Приведите примеры использования

```typescript
/**
 * Получает список пользователей с пагинацией
 * @param page - Номер страницы (по умолчанию 1)
 * @param limit - Количество элементов (по умолчанию 20)
 * @returns Объект с массивом пользователей и информацией о пагинации
 * @example
 * const { data, pagination } = await getUsers(1, 20);
 */
function getUsers(page: number = 1, limit: number = 20): Promise<...>
```

## Вопросы?

Если у вас возникли вопросы:

1. Проверьте [FAQ](./README.md#faq)
2. Поищите существующие issues
3. Создайте новый issue с пометкой "question"
4. Обратитесь к maintainers

## Спасибо!

Спасибо за вашу заинтересованность в проекте DWEA! Ваш вклад помогает сделать проект лучше. ❤️

---

**Версия**: 1.0.0  
**Последнее обновление**: 2026-05-21
