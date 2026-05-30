# 05 — C#/.NET Code Review Checklist

Специфичные для стека вещи, которые нужно проверять на ревью.

## Обязательная автоматизация (не человек)

Эти проверки должны работать в CI. Если они не работают — внедри их ДО того как менять процесс ревью.

```xml
<!-- .csproj: включи все анализаторы -->
<PropertyGroup>
  <AnalysisMode>Recommended</AnalysisMode>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

## Что проверяет человек

### 1. Архитектура и DI

- [ ] Зависимости инжектятся, а не создаются через `new`
- [ ] Новый сервис зарегистрирован в DI (Scoped/Transient/Singleton — осознанно?)
- [ ] Нет service locator anti-pattern (`IServiceProvider.GetService<T>()` в конструкторе)
- [ ] Класс следует Single Responsibility (не «сервис, который делает всё»)

### 2. Работа с памятью и ресурсами

- [ ] `IDisposable` реализован правильно — есть `Dispose()` или `using` / `await using`
- [ ] `IAsyncDisposable` для асинхронных ресурсов
- [ ] Нет утечек подписок (`event` / `IObservable<T>` без отписки)
- [ ] `HttpClient` не создаётся через `new` (используй `IHttpClientFactory`)
- [ ] `DbContext` не кешируется дольше времени жизни scope

### 3. Async/await

- [ ] Нет `async void` (кроме event handlers)
- [ ] Нет `.Result` / `.Wait()` — используй `await`
- [ ] `ConfigureAwait(false)` в библиотечном коде
- [ ] Нет `Task.Run()` внутри ASP.NET (перекладывание на другой поток)
- [ ] CancellationToken проброшен до I/O операций

### 4. LINQ и коллекции

- [ ] Нет множественной итерации `IEnumerable<T>` (материализуй в список)
- [ ] `IQueryable<T>` не выполняется после выхода из контекста БД
- [ ] `.Count()` → `.Count` / `.Length` / `.Any()` где уместно
- [ ] Нет `ToList()` без необходимости
- [ ] `IReadOnlyCollection<T>` / `IReadOnlyList<T>` для неизменяемых возвратов

### 5. Обработка ошибок

- [ ] Нет `catch (Exception)` без rethrow или логирования
- [ ] Нет пустых catch-блоков
- [ ] Кастомные исключения наследуют `Exception`, а не `ApplicationException`
- [ ] `ArgumentException` / `ArgumentNullException` с `nameof()` + `.ThrowIfNull()` (.NET 6+)
- [ ] Глобальный exception handler в ASP.NET (middleware/filter)

### 6. Nullable Reference Types (NRT)

- [ ] NRT включены в проекте (`<Nullable>enable</Nullable>`)
- [ ] Нет лишних `!` (null-forgiving operator) — каждый `!` это потенциальный NRE
- [ ] Публичные API корректно аннотированы `[NotNull]`, `[MaybeNull]`

### 7. Безопасность

- [ ] Connection strings / secrets — не в коде (user secrets, Key Vault, env vars)
- [ ] Валидация входных данных (нет слепого доверия к DTO)
- [ ] SQL injection: только параметризованные запросы (EF Core / Dapper)
- [ ] `[ValidateAntiForgeryToken]` для POST-форм (если не API)
- [ ] Нет CORS `AllowAnyOrigin` + `AllowCredentials` вместе

### 8. Логирование и observability

- [ ] `ILogger<T>` вместо `Console.WriteLine`
- [ ] Structured logging: `_logger.LogInformation("User {UserId} logged in", userId)`
- [ ] Нет sensitive данных в логах (пароли, токены, PII)
- [ ] Правильный `LogLevel` (Trace/Debug — не в прод)

### 9. Тесты

- [ ] Тесты на новую функциональность
- [ ] Тесты на edge cases (null, empty, boundary values)
- [ ] Не тестируется реализация (рефакторинг не должен ломать тесты)
- [ ] Нет зависимостей от внешних сервисов (моки/стабы)
- [ ] FluentAssertions для читаемых ассертов (опционально)

### 10. NuGet и зависимости

- [ ] Новая зависимость обоснована? (не тянем пакет ради одного метода)
- [ ] Версия не содержит известных уязвимостей (`dotnet list package --vulnerable`)
- [ ] Лицензия совместима с проектом
- [ ] Нет транзитивных зависимостей с конфликтами версий

## Быстрый C# Scan (30 секунд)

Перед глубоким ревью — пробегись глазами:

1. `new HttpClient()` → ❌ (нужен `IHttpClientFactory`)
2. `.Result` или `.Wait()` → ❌ (нужен `await`)
3. `catch {}` (пустой) → ❌
4. `async void` → ❌ (кроме event handlers)
5. Connection string в коде → ❌

Эти 5 паттернов покрывают ~30% серьёзных проблем в .NET PR'ах.

→ Следующий шаг: [06-team-agreement.md](./06-team-agreement.md)
