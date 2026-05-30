# C#/.NET Code Review Guide — Полный синтез

> **Старший принцип (Google):** «Reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system being worked on, even if the CL isn't perfect.»
>
> **Принцип Ousterhout:** «Твоя задача на ревью — не найти баги, а не дать complexity просочиться в кодовую базу через тысячу мелких решений.»
>
> **Принцип SmartBear:** «Code reviews in reasonable quantity, at a slower pace for a limited amount of time results in the most effective code review.»
>
> **Принцип Greiler:** «Эффективное ревью = малые changeset + автоматизация рутины + чёткое описание + 1-2 ревьюера + уважительная культура.»

---

## Источники

| № | Источник | Ключевой вклад |
|---|----------|---------------|
| 1 | **Google Engineering Practices** | Главный стандарт: approve, когда CL улучшает code health, даже если не идеален. Роли, скорость, conflict resolution. |
| 2 | **SmartBear — 11 Practices** | Количественные метрики: ≤400 LOC/review, ≤500 LOC/hr, ≤60 min/session. Ego Effect. Чек-листы. |
| 3 | **Michaela Greiler** | Две роли — две ответственности. Stacked PRs. Heads-up. Борьба с bias. Культура > инструменты. |
| 4 | **Looks Good to Me (Tacke)** | Triple-R паттерн (Request-Rationale-Result). Team Working Agreement. AI как ассистент, не замена. |
| 5 | **Giuliana Carullo** | Divide-and-conquer по измерениям (структура→данные→дизайн→безопасность). Чеклист-драйвен подход. |
| 6 | **John Ousterhout** | 14 Red Flags. Deep vs Shallow модули. Strategic vs Tactical программирование. Zero tolerance к complexity. |
| 7 | **Software Engineering at Google** | Медианный CL = 24 строки. Readability certification. Tricorder. Critique. 3.2 ч/нед на ревью. Медиана ответа <1 ч. |

---

## Pre-Review автоматизация для .NET

> **Принцип (Tacke, глава 5):** «Если можно автоматизировать — автоматизируй. Если можно сделать до ревью — делай до.»
>
> **Принцип (Google):** Tricorder на каждый snapshot. Автоправки в один клик.
>
> **Принцип (Greiler, #6):** Автоматизация напрямую решает проблему «code reviews taking too long».

### .csproj: минимально необходимые настройки

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    
    <!-- Анализаторы: All = макс. строгость -->
    <AnalysisMode>All</AnalysisMode>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    
    <!-- Документация для публичных API -->
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>

  <!-- Roslyn анализаторы -->
  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="9.0.*" />
    <PackageReference Include="Microsoft.VisualStudio.Threading.Analyzers" Version="17.*" />
    <PackageReference Include="Roslynator.Analyzers" Version="4.*" />
    <PackageReference Include="StyleCop.Analyzers" Version="1.*" />
    <PackageReference Include="SonarAnalyzer.CSharp" Version="9.*" />
    <PackageReference Include="Meziantou.Analyzer" Version="2.*" />
    <PackageReference Include="AsyncFixer" Version="1.*" />
  </ItemGroup>

</Project>
```

### .editorconfig — единый стиль для команды

```ini
[*.cs]

# Nullable Reference Types
dotnet_diagnostic.CA1062.severity = error   # Проверять аргументы на null
dotnet_diagnostic.CA1508.severity = warning  # Мёртвый код

# Async
dotnet_diagnostic.VSTHRD100.severity = error  # async void — ошибка
dotnet_diagnostic.VSTHRD002.severity = error  # .Result/.Wait() — ошибка
dotnet_diagnostic.AsyncFixer01.severity = error # fire-and-forget

# Naming
dotnet_naming_rule.async_methods.symbols = async_methods
dotnet_naming_rule.async_methods.style = suffix_async
dotnet_naming_rule.async_methods.severity = error

# Style
csharp_style_var_when_type_is_apparent = true:suggestion
csharp_style_prefer_switch_expression = true:suggestion
csharp_style_expression_bodied_methods = when_on_single_line:suggestion
csharp_prefer_simple_using_statement = true:suggestion
csharp_style_namespace_declarations = file_scoped:suggestion
```

### CI Pipeline: что должно запускаться до человеческого ревью

```yaml
# GitHub Actions / Azure DevOps
pre-review:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    
    - name: .NET Format Check
      run: dotnet format --verify-no-changes
    
    - name: Roslyn Analyzers
      run: dotnet build -warnaserror
    
    - name: Unit Tests with Coverage
      run: dotnet test --collect:"XPlat Code Coverage"
    
    - name: Security Audit
      run: |
        dotnet list package --vulnerable
        dotnet list package --deprecated
    
    - name: Code Duplication
      run: dotnet jscpd src/
```

> **Принцип (Tacke, глава 8):** CI должен быть зелёным до того, как человек начинает ревью. Ревьюер не должен тратить время на «добавь точку с запятой» или «поправь отступ».

---

## Чеклист ревьюера: C#/.NET

### Архитектура и DI

> **Ousterhout Red Flag #1 (Shallow Module), #2 (Information Leakage), #4 (Overexposure)**
>
> **Google: «Design — самый важный аспект. Взаимодействие частей кода в CL — логично ли оно?»**

#### 1.1 Зависимости инжектятся, а не создаются через `new`

```csharp
// ❌ АНТИПАТТЕРН: Service Locator + new
public class OrderService
{
    private readonly EmailSender _emailSender;
    
    public OrderService()
    {
        _emailSender = new EmailSender(
            new SmtpClient("smtp.company.com")); // hidden dependency
    }
}

// ❌ АНТИПАТТЕРН: Service Locator
public class OrderService
{
    public void Process(IServiceProvider sp)
    {
        var emailer = sp.GetRequiredService<IEmailSender>(); // runtime error
        emailer.Send(...);
    }
}

// ✅ ПАТТЕРН: Constructor Injection
public class OrderService
{
    private readonly IEmailSender _emailSender;
    
    public OrderService(IEmailSender emailSender)
    {
        _emailSender = emailSender ?? throw new ArgumentNullException(nameof(emailSender));
    }
    
    public async Task ProcessAsync(Order order) // ...
}
```

#### 1.2 Lifetime осознан: Scoped / Transient / Singleton

```csharp
// ❌ Singleton зависит от Scoped сервиса — runtime ошибка
builder.Services.AddSingleton<ICacheService, CacheService>();
builder.Services.AddScoped<IDbContext, AppDbContext>();
// Singleton cache не может инжектить Scoped DbContext — исключение во время выполнения

// ✅ КЭПТУРИТСЯ СТАТИЧЕСКИ (.NET 8+)
// Use ValidateOnBuild чтобы ловить это при старте приложения
builder.Services.AddSingleton<ICacheService, CacheService>();
builder.Services.AddScoped<IDbContext, AppDbContext>();
builder.Services.BuildServiceProvider(new ServiceProviderOptions
{
    ValidateScopes = true,
    ValidateOnBuild = true
});
```

#### 1.3 Класс следует Single Responsibility

```csharp
// ❌ God Service: валидация, бизнес-логика, уведомления, логирование — всё в одном
public class OrderProcessor
{
    public async Task ProcessAsync(OrderDto dto)
    {
        // Validation
        if (string.IsNullOrEmpty(dto.Email)) throw new ValidationException("...");
        // Business logic
        var order = new Order { Email = dto.Email, Total = dto.Items.Sum(i => i.Price) };
        // Persistence
        await _dbContext.Orders.AddAsync(order);
        // Notification
        await _emailSender.SendAsync(dto.Email, "Order confirmed");
        // Audit log
        await _auditLog.LogAsync($"Order {order.Id} created");
    }
}

// ✅ SRP: отдельные ответственности
public class OrderProcessor
{
    private readonly IOrderValidator _validator;
    private readonly IOrderCreator _creator;
    private readonly IOrderNotifier _notifier;
    
    public async Task<Result<Order>> ProcessAsync(OrderDto dto)
    {
        var validation = _validator.Validate(dto);
        if (!validation.IsValid) return Result.Fail(validation.Errors);
        
        var order = await _creator.CreateAsync(dto);
        await _notifier.NotifyAsync(order);
        return Result.Ok(order);
    }
}
```

#### 1.4 Нет «новых» статических классов-сервисов

```csharp
// ❌ Статический сервис = невозможно тестировать, скрытая зависимость
public static class PaymentHelper
{
    public static bool Charge(string card, decimal amount) { /* ... */ }
}
public class OrderService
{
    public void Process() { PaymentHelper.Charge(card, amount); } // невозможно замокать
}

// ✅ Интерфейс + DI
public interface IPaymentService
{
    Task<PaymentResult> ChargeAsync(string cardToken, decimal amount, CancellationToken ct);
}
```

#### 1.5 Публичные поля vs свойства

```csharp
// ❌ Публичные поля — нарушение инкапсуляции
public class Order
{
    public string Status;          // любой может изменить без валидации
    public List<OrderItem> Items;  // наружу торчит внутренняя коллекция
}

// ✅ Инкапсуляция
public class Order
{
    public string Status { get; private set; }
    public IReadOnlyList<OrderItem> Items { get; }
    
    public void MarkShipped()
    {
        if (Status != "Paid") throw new InvalidOperationException("Order must be paid first");
        Status = "Shipped";
    }
}
```

#### 1.6 Ousterhout-проверка: Deep vs Shallow

```csharp
// ❌ SHALLOW модуль: много методов-однострочников, интерфейс сложнее реализации
public interface IOrderRepository
{
    Order GetById(int id);
    List<Order> GetAll();
    void Add(Order order);
    void Update(Order order);
    void Delete(int id);
    Order GetWithItems(int id);
    List<Order> GetByStatus(string status);
    int CountByStatus(string status);
    bool Exists(int id);
    // 9 методов — большинство однострочники на Entity Framework
}

// ✅ DEEPER: меньше методов, больше семантики
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(int id, CancellationToken ct);
    Task<IReadOnlyList<Order>> GetByStatusAsync(string status, CancellationToken ct);
    Task AddAsync(Order order, CancellationToken ct);
    Task SaveChangesAsync(CancellationToken ct);
    // 4 метода, которые реально скрывают complexity работы с DbContext и EF
}
```

---

### Управление памятью и ресурсами

> **Ousterhout Red Flag #4 (Overexposure), принцип Define Errors Out of Existence**

#### 2.1 `IDisposable` / `IAsyncDisposable` реализован правильно

```csharp
// ❌ Нет Dispose — утечка ресурсов
public class FileProcessor
{
    private readonly FileStream _stream = File.Open("data.bin", FileMode.Open);
    // GC не соберёт FileStream вовремя → файл заблокирован
}

// ❌ Dispose без подавления финализатора
public class FileProcessor : IDisposable
{
    private FileStream _stream;
    public void Dispose() { _stream?.Dispose(); }
    // Если Dispose() не вызван, ресурс утекает
}

// ✅ Канонический паттерн Dispose
public sealed class FileProcessor : IDisposable
{
    private FileStream? _stream;
    
    public FileProcessor(string path)
    {
        _stream = File.Open(path, FileMode.Open);
    }
    
    public void Dispose()
    {
        _stream?.Dispose();
        _stream = null;
    }
}

// ✅ using / await using
await using var processor = new FileProcessor("data.bin");
await processor.ProcessAsync();

// ✅ IAsyncDisposable для асинхронных ресурсов
public sealed class DatabaseSession : IAsyncDisposable
{
    private DbConnection? _connection;
    
    public async ValueTask DisposeAsync()
    {
        if (_connection is not null)
        {
            await _connection.DisposeAsync();
            _connection = null;
        }
        GC.SuppressFinalize(this);
    }
}
```

#### 2.2 `HttpClient` не создаётся через `new`

```csharp
// ❌ КЛАССИЧЕСКАЯ ОШИБКА: новый HttpClient на каждый запрос
public class WeatherService
{
    public async Task<string> GetWeatherAsync(string city)
    {
        using var client = new HttpClient(); // Socket exhaustion! Не масштабируется
        var response = await client.GetStringAsync($"https://api.weather.com/{city}");
        return response;
    }
}

// ❌ ТОЖЕ ПЛОХО: статический HttpClient не обновляет DNS
private static readonly HttpClient _client = new HttpClient();
// После DNS-изменений соединения не обновятся

// ✅ IHttpClientFactory + именованные/типизированные клиенты
builder.Services.AddHttpClient<IWeatherService, WeatherService>(client =>
{
    client.BaseAddress = new Uri("https://api.weather.com");
    client.DefaultRequestHeaders.Add("Accept", "application/json");
    client.Timeout = TimeSpan.FromSeconds(5);
})
.ConfigurePrimaryHttpMessageHandler(() => new SocketsHttpHandler
{
    PooledConnectionLifetime = TimeSpan.FromMinutes(5), // DNS refresh
});

// ✅ Типизированный HttpClient
public class WeatherService
{
    private readonly HttpClient _http;
    public WeatherService(HttpClient http) => _http = http;
    
    public async Task<string> GetWeatherAsync(string city, CancellationToken ct)
    {
        return await _http.GetStringAsync($"/{city}", ct);
    }
}
```

#### 2.3 `DbContext`: Lifetime и владение

```csharp
// ❌ DbContext живёт дольше scope
public class BackgroundWorker : BackgroundService
{
    private readonly AppDbContext _dbContext; // Inject Scoped в Singleton!
    
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        // DbContext is disposed when scope ends → ObjectDisposedException
        await _dbContext.Orders.CountAsync(ct);
    }
}

// ✅ IServiceScopeFactory для BackgroundService
public class BackgroundWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        var count = await db.Orders.CountAsync(ct);
    }
}

// ✅ DbContextFactory (.NET 6+) — ещё проще
public class BackgroundWorker : BackgroundService
{
    private readonly IDbContextFactory<AppDbContext> _factory;
    
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await using var db = await _factory.CreateDbContextAsync(ct);
        var count = await db.Orders.CountAsync(ct);
    }
}
```

#### 2.4 Утечки подписок на события

```csharp
// ❌ Подписка на событие без отписки → утечка памяти
public class LiveDataService
{
    public void Start()
    {
        _dataSource.DataChanged += OnDataChanged; // А если Start вызывается повторно?
    }
    // Нет Stop() / Dispose() → объект никогда не соберётся, если dataSource долгоживущий
}

// ✅ Явная отписка
public sealed class LiveDataService : IDisposable
{
    private readonly IDataSource _dataSource;
    
    public void Start() => _dataSource.DataChanged += OnDataChanged;
    public void Stop() => _dataSource.DataChanged -= OnDataChanged;
    
    public void Dispose() => Stop();
    
    private void OnDataChanged(object? sender, EventArgs e) { /* ... */ }
}
```

#### 2.5 `Span<T>` и `Memory<T>`: работа без аллокаций

```csharp
// ❌ Ненужные аллокации при обработке строк
public string ExtractDomain(string email)
{
    var parts = email.Split('@');          // string[] allocation
    return parts.Length > 1 ? parts[1].ToLower() : string.Empty; // +2 allocations
}

// ✅ Span<T> — ноль аллокаций на горячем пути
public ReadOnlySpan<char> ExtractDomain(ReadOnlySpan<char> email)
{
    var atIndex = email.IndexOf('@');
    return atIndex >= 0 ? email[(atIndex + 1)..] : ReadOnlySpan<char>.Empty;
}

// ❌ Множественные ToArray() в LINQ
var result = items.Where(x => x.Active).ToArray().Select(x => x.Name).ToArray();

// ✅ Один проход
var result = items.Where(x => x.Active).Select(x => x.Name).ToList();
```

---

### Async/await

> **Google (Навигация по CL):** «Для параллельного программирования — reviewer должен внимательно продумать проблемы, которые трудно обнаружить простым запуском.»

#### 3.1 `async void` — только event handlers

```csharp
// ❌ НИКОГДА (кроме event handlers)
public async void ProcessOrderAsync(int orderId) // async void!
{
    await _dbContext.Orders.FindAsync(orderId);
    // Исключение убьёт процесс → невозможно перехватить
}

// ✅ async Task
public async Task ProcessOrderAsync(int orderId, CancellationToken ct)
{
    var order = await _dbContext.Orders.FindAsync([orderId], ct);
    // Исключение пробросится в caller
}

// ✅ Единственное исключение: event handler
button.Click += async (sender, args) => {
    await SaveAsync(); // async void здесь допустим
};
```

#### 3.2 Никаких `.Result`, `.Wait()`, `.GetAwaiter().GetResult()`

```csharp
// ❌ Deadlock на SynchronizationContext (ASP.NET Classic, WPF, WinForms)
public Order GetOrder(int id)
{
    return _orderService.GetOrderAsync(id).Result; // DEADLOCK!
}

// ❌ Агрегирует исключения в AggregateException
public void Save()
{
    _orderService.SaveAsync(order).Wait();
    // Если упало — получишь AggregateException, а не конкретный тип
}

// ✅ await до самого верха (async all the way)
public async Task<Order> GetOrderAsync(int id, CancellationToken ct)
{
    return await _orderService.GetOrderAsync(id, ct);
}

// ✅ Если ОЧЕНЬ нужно синхронно: используй GetAwaiter().GetResult() с осторожностью
// только если ТОЧНО нет SynchronizationContext и ты понимаешь последствия
```

#### 3.3 `ConfigureAwait(false)` — в библиотечном коде

```csharp
// ✅ В библиотеке / общем коде
public async Task<string> ReadFileAsync(string path, CancellationToken ct)
{
    await using var stream = File.OpenRead(path);
    using var reader = new StreamReader(stream);
    var content = await reader.ReadToEndAsync(ct).ConfigureAwait(false);
    return ProcessContent(content); // этот код может выполняться на любом потоке
}

// ✅ В ASP.NET Core синхронизационный контекст отсутствует —
// ConfigureAwait(false) не обязателен, но НЕ ВРЕДИТ
```

#### 3.4 CancellationToken проброшен до I/O

```csharp
// ❌ CancellationToken не принимается или игнорируется
public async Task<List<Order>> GetOrdersAsync(OrderFilter filter)
{
    return await _dbContext.Orders
        .Where(o => o.Status == filter.Status)
        .ToListAsync(); // нет CancellationToken — запрос не прервётся!
}

// ✅ CancellationToken проброшен до самого низа
public async Task<List<Order>> GetOrdersAsync(
    OrderFilter filter, CancellationToken ct = default)
{
    return await _dbContext.Orders
        .Where(o => o.Status == filter.Status)
        .ToListAsync(ct); // EF Core прервёт SQL-запрос по CancellationToken
}

// ❌ Игнорирование CancellationToken в цикле
public async Task ProcessAllAsync(CancellationToken ct)
{
    foreach (var order in orders)
    {
        await ProcessAsync(order); // ct не передан — цикл не прерывается!
    }
}

// ✅ Раз в N итераций проверять
public async Task ProcessAllAsync(CancellationToken ct)
{
    int i = 0;
    foreach (var order in orders)
    {
        ct.ThrowIfCancellationRequested(); // выбрасывает OperationCanceledException
        await ProcessAsync(order, ct);
        i++;
    }
}

// ✅ Если много I/O — передавать ct в каждую операцию
public async Task ProcessAllAsync(CancellationToken ct)
{
    await Parallel.ForEachAsync(orders, ct, async (order, innerCt) =>
    {
        await ProcessAsync(order, innerCt);
    });
}
```

#### 3.5 `Task.Run()` не внутри ASP.NET

```csharp
// ❌ Бессмысленное перекладывание на другой поток
public async Task<int> CalculateAsync()
{
    return await Task.Run(() => ComputeSync()); 
    // В ASP.NET это просто переклание работы с одного thread-pool потока на другой.
    // Никакой выгоды, только overhead и голодание thread pool.
}

// ✅ Вычислительная работа — честно, без трюков
public int Calculate() // синхронно — честно занимает поток
{
    return ComputeSync();
}

// ✅ Если нужно распараллелить CPU-bound — Parallel.For / PLINQ
public IReadOnlyList<Result> ComputeAll(List<Input> inputs)
{
    return inputs.AsParallel()
        .WithDegreeOfParallelism(Environment.ProcessorCount)
        .Select(ComputeSync)
        .ToList();
}

// ✅ Task.Run уместен в desktop-приложениях, чтобы не блокировать UI-поток
// ✅ Task.Run уместен для оффлоада CPU-работы из ASP.NET, но только если
// ты явно управляешь количеством потоков и понимаешь последствия
```

#### 3.6 `ValueTask` vs `Task` — осознанный выбор

```csharp
// ✅ ValueTask когда результат часто синхронный
public ValueTask<User?> GetCachedUserAsync(int id, CancellationToken ct)
{
    if (_cache.TryGetValue(id, out var user))
        return ValueTask.FromResult(user);       // синхронно — без аллокаций
    
    return new ValueTask<User?>(FetchAndCacheAsync(id, ct));
}

// ❌ Не кешируй ValueTask, не вызывай .Result, не дожидайся дважды
var vt = GetCachedUserAsync(1);
var u1 = await vt;
var u2 = await vt; // ❌ ValueTask нельзя ждать дважды
```

---

### LINQ и коллекции

#### 4.1 Множественная итерация `IEnumerable<T>`

```csharp
// ❌ Двойное вычисление
public decimal CalculateDiscount(IEnumerable<Order> orders)
{
    var total = orders.Sum(o => o.Amount);  // 1-я итерация (возможно, SQL-запрос!)
    var count = orders.Count();              // 2-я итерация (ещё один SQL-запрос!)
    return total / count;
}

// ✅ Материализовать один раз
public decimal CalculateDiscount(IEnumerable<Order> orders)
{
    var list = orders.ToList();
    var total = list.Sum(o => o.Amount);
    var count = list.Count;
    return count > 0 ? total / count : 0;
}

// ✅ Ещё лучше: IReadOnlyCollection<T> в сигнатуре сразу
public decimal CalculateDiscount(IReadOnlyCollection<Order> orders)
{
    var total = orders.Sum(o => o.Amount);
    return orders.Count > 0 ? total / orders.Count : 0;
}
```

#### 4.2 `IQueryable<T>` вне контекста БД

```csharp
// ❌ IQueryable возвращается из метода — запрос выполнится вне scope
public IQueryable<Order> GetPendingOrders()
{
    return _dbContext.Orders.Where(o => o.Status == "Pending");
    // После Dispose DbContext — ObjectDisposedException при итерации!
}

// ✅ Материализовать внутри метода
public async Task<List<Order>> GetPendingOrdersAsync(CancellationToken ct)
{
    return await _dbContext.Orders
        .Where(o => o.Status == "Pending")
        .ToListAsync(ct);
}
```

#### 4.3 Правильный выбор LINQ-метода

```csharp
// ❌ .Count() на коллекции, которая уже в памяти
var items = GetItems();
if (items.Count() > 0) { /* ... */ }  // LINQ Count() — дороже, чем .Count

// ✅ .Count / .Length / .Any()
if (items.Count > 0) { /* ... */ }      // IList<T>.Count — O(1)
if (items.Any()) { /* ... */ }          // Останавливается на первом элементе

// ❌ .Where().First() — двойной проход
var first = items.Where(i => i.Active).First();

// ✅ .First() с предикатом
var first = items.First(i => i.Active); // один проход

// ❌ .ToList() без необходимости — лишняя аллокация
var active = items.Where(i => i.Active).ToList();
foreach (var item in active) { Process(item); }

// ✅ Итерировать напрямую
foreach (var item in items.Where(i => i.Active)) { Process(item); }
```

#### 4.4 Иммутабельные типы для возвращаемых коллекций

```csharp
// ❌ Возвращает мутабельную коллекцию — caller может испортить внутреннее состояние
public class OrderService
{
    private readonly List<Order> _orders = new();
    public List<Order> GetOrders() => _orders; 
    // Caller сделает .Clear() и всё сломается
}

// ✅ IReadOnlyList<T> / IReadOnlyCollection<T>
public class OrderService
{
    private readonly List<Order> _orders = new();
    public IReadOnlyList<Order> GetOrders() => _orders.AsReadOnly();
    // Или ImmutableArray<T> / FrozenSet<T> (.NET 8+)
}
```

#### 4.5 Производительность: структурные типы коллекций

```csharp
// ❌ List<T> когда размер известен
var results = new List<int>();
for (int i = 0; i < 1000000; i++)
    results.Add(Compute(i));
// Множественные ресайзы внутреннего массива

// ✅ Указать capacity
var results = new List<int>(capacity: 1000000);
for (int i = 0; i < 1000000; i++)
    results.Add(Compute(i));

// ✅ Или LINQ
var results = Enumerable.Range(0, 1000000).Select(Compute).ToList();

// ✅ .NET 8 Frozen collections для read-only данных
public static readonly FrozenDictionary<string, Config> Configs = 
    new Dictionary<string, Config> { ["key"] = new() }.ToFrozenDictionary();
```

#### 4.6 GroupBy и ToDictionary корректно

```csharp
// ❌ ToDictionary упадёт при дубликатах ключей
var ordersById = orders.ToDictionary(o => o.Id);
// System.ArgumentException: An item with the same key has already been added.

// ✅ Выбрать политику явно
var latestById = orders
    .GroupBy(o => o.Id)
    .ToDictionary(g => g.Key, g => g.OrderByDescending(o => o.Version).First());

// ✅ Или ToLookup
var ordersById = orders.ToLookup(o => o.Status); // ILookup<string, Order>
```

---

### Обработка ошибок

> **Ousterhout: «Define Errors Out of Existence» — спроектировать API так, чтобы исключительные ситуации не возникали.**
>
> **Carullo, глава 8:** Security и reliability — валидация, обработка ошибок, fault tolerance.

#### 5.1 Не глотать исключения

```csharp
// ❌ Пустой catch
try { await ProcessOrderAsync(order); }
catch { } // Где-то упало, никто не узнает

// ❌ catch (Exception) без логирования
try { await ProcessOrderAsync(order); }
catch (Exception) { return Result.Fail("Something went wrong"); } // Что именно?!

// ✅ Логировать и пробрасывать или возвращать детальный Result
try
{
    await ProcessOrderAsync(order, ct);
}
catch (OperationCanceledException) when (ct.IsCancellationRequested)
{
    // Отмена — не ошибка, просто выходим
    return Result.Cancelled();
}
catch (OrderNotFoundException ex)
{
    _logger.LogWarning(ex, "Order {OrderId} not found", order.Id);
    return Result.NotFound($"Order {order.Id} not found");
}
catch (Exception ex) when (ex is not OutOfMemoryException)
{
    _logger.LogError(ex, "Failed to process order {OrderId}", order.Id);
    return Result.Fail("Internal error processing order");
}
```

#### 5.2 Кастомные исключения — с умом

```csharp
// ❌ Пустое исключение без данных
public class OrderException : Exception { }

// ❌ Наследуется от ApplicationException (устаревшая рекомендация)
public class OrderException : ApplicationException { }

// ✅ Информативное исключение с сериализацией
public class OrderDomainException : Exception
{
    public int OrderId { get; }
    public string ErrorCode { get; }

    public OrderDomainException(int orderId, string errorCode, string message)
        : base(message)
    {
        OrderId = orderId;
        ErrorCode = errorCode;
    }

    public OrderDomainException(int orderId, string errorCode, string message, Exception inner)
        : base(message, inner)
    {
        OrderId = orderId;
        ErrorCode = errorCode;
    }
}
```

#### 5.3 Guard-клаузы и `ThrowIfNull` (.NET 6+)

```csharp
// ❌ Отсутствие валидации аргументов
public async Task ProcessAsync(Order order, CancellationToken ct)
{
    var total = order.Items.Sum(i => i.Price); // NullReferenceException если order = null
    await SaveAsync(order); // где-то потом упадёт
}

// ✅ Guard-клаузы в начале метода
public async Task ProcessAsync(Order order, CancellationToken ct)
{
    ArgumentNullException.ThrowIfNull(order);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(order.Id);
    
    if (order.Items is not { Count: > 0 })
        throw new ArgumentException("Order must have at least one item", nameof(order));
    
    // Теперь бизнес-логика
    var total = order.Items.Sum(i => i.Price);
}

// ✅ Свой extension для доменных проверок
public static class Guard
{
    public static T ThrowIfNull<T>(this T? value, [CallerArgumentExpression("value")] string name = "")
        where T : class => value ?? throw new ArgumentNullException(name);
    
    public static string ThrowIfNullOrWhiteSpace(
        this string? value, [CallerArgumentExpression("value")] string name = "")
        => !string.IsNullOrWhiteSpace(value) ? value : throw new ArgumentException("Required", name);
}
```

#### 5.4 Result-паттерн вместо исключений для бизнес-логики

```csharp
// ❌ Исключения для управления потоком
public async Task<Order> CreateOrderAsync(CreateOrderDto dto)
{
    if (await _orderRepo.ExistsAsync(dto.Number))
        throw new OrderAlreadyExistsException(dto.Number);
    // Исключение как flow-control — дорого и неочевидно
    
    var order = new Order(dto.Number);
    await _orderRepo.AddAsync(order);
    return order;
}

// ✅ Result-паттерн (особенно с FluentResults или OneOf)
public async Task<Result<Order>> CreateOrderAsync(CreateOrderDto dto, CancellationToken ct)
{
    if (await _orderRepo.ExistsAsync(dto.Number, ct))
        return Result.Fail(new AlreadyExistsError(nameof(Order), dto.Number));
    
    var order = new Order(dto.Number);
    await _orderRepo.AddAsync(order, ct);
    return Result.Ok(order);
}
```

#### 5.5 Глобальный Exception Handler в ASP.NET

```csharp
// ❌ try-catch в каждом контроллере
[HttpPost]
public async Task<IActionResult> Create(CreateOrderRequest request)
{
    try
    {
        var result = await _orderService.CreateAsync(request);
        return Ok(result.Value);
    }
    catch (ValidationException ex) { return BadRequest(ex.Errors); }
    catch (NotFoundException ex) { return NotFound(ex.Message); }
    catch (Exception ex) { return StatusCode(500); }
}

// ✅ Middleware или ExceptionFilter
public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;
    
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception exception, CancellationToken ct)
    {
        var (statusCode, detail) = exception switch
        {
            ValidationException ex => (400, ex.Errors),
            NotFoundException ex => (404, ex.Message),
            DomainException ex => (422, ex.Message),
            _ => (500, "Internal server error")
        };
        
        _logger.LogError(exception, "Unhandled exception");
        
        context.Response.StatusCode = statusCode;
        await context.Response.WriteAsJsonAsync(
            new ProblemDetails { Status = statusCode, Detail = detail }, ct);
        
        return true;
    }
}

// Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
```

---

### Nullable Reference Types (NRT)

#### 6.1 NRT включены в проекте

```xml
<!-- ✅ Всегда -->
<Nullable>enable</Nullable>
```

```csharp
// ❌ NRT выключены — скрытые NullReferenceException
#nullable disable
public class OrderService
{
    public Order GetOrder(int id) { /* ... */ } // Может вернуть null — не видно
}

// ✅ NRT включены — компилятор предупреждает
#nullable enable
public class OrderService
{
    public Order? GetOrder(int id) { /* ... */ } // Явно: может вернуть null
    // Caller обязан проверить:
    // var order = GetOrder(1);
    // if (order is null) return NotFound();
    // order.Process(); // OK — flow analysis знает, что не null
}
```

#### 6.2 Null-forgiving operator `!` — каждая точка боли

```csharp
// ❌ `!` как привычка = скрытые NRE
public async Task<Order> CreateAsync(CreateOrderDto dto)
{
    var user = await _userRepo.FindAsync(dto.UserId)!; // А если null? NRE!
    var product = await _productRepo.FindAsync(dto.ProductId!)!; // И тут!
    return new Order(user!, product!); // Каскадное затыкание
}

// ✅ Явная проверка с осмысленной ошибкой
public async Task<Order> CreateAsync(CreateOrderDto dto, CancellationToken ct)
{
    var user = await _userRepo.FindAsync(dto.UserId, ct);
    if (user is null) throw new NotFoundException($"User {dto.UserId} not found");
    
    var product = await _productRepo.FindAsync(dto.ProductId, ct);
    if (product is null) throw new NotFoundException($"Product {dto.ProductId} not found");
    
    return new Order(user, product);
}
```

#### 6.3 Аннотации `[NotNull]`, `[MaybeNull]` для публичных API

```csharp
// ✅ Помогает компилятору и caller'ам
public static class Guard
{
    public static void ThrowIfNull([NotNull] object? value, string name)
    {
        if (value is null) throw new ArgumentNullException(name);
        // После вызова значение гарантированно не null
    }
}

// ✅ Метод TryGet с правильными аннотациями
public bool TryGetValue(int id, [MaybeNullWhen(false)] out Order order)
{
    order = _orders.Find(o => o.Id == id);
    return order is not null;
}
// Caller:
// if (repo.TryGetValue(1, out var order))
//     order.Process(); // OK — компилятор знает, что не null
```

#### 6.4 Параметры C# конструктора и Required (.NET 7+)

```csharp
// ✅ Required members (.NET 7+) — инициализация гарантирована компилятором
public class Order
{
    public required string Number { get; init; }
    public required Money Amount { get; init; }
    public string? Note { get; init; } // Опционально
}

// Инициализация:
// var order = new Order { Number = "ORD-001", Amount = 100m }; // ✅
// var order = new Order { Amount = 100m }; // ❌ CS9035: Number не задан
```

---

### Безопасность

> **Carullo, глава 8:** Встроенные проверки безопасности в ревью-процесс экономят время на отдельных security audits.

#### 7.1 Секреты не в коде и не в конфигах в репозитории

```csharp
// ❌ Строки подключения в коде
var connString = "Server=prod;User Id=admin;Password=SuperSecret123!";
var db = new SqlConnection(connString);

// ❌ Даже в appsettings.json в репозитории
// "ConnectionStrings": { "Default": "Server=prod;Password=real-password" }

// ✅ User Secrets (dev) + Key Vault / Env Vars (prod)
// Program.cs
builder.Configuration.AddUserSecrets<Program>(); // Только в Development
builder.Configuration.AddAzureKeyVault(keyVaultUri, credential); // В Production

// ✅ Или переменные окружения
var connString = builder.Configuration.GetConnectionString("Default");
// Никогда не хранится в репозитории
```

#### 7.2 SQL Injection: только параметризованные запросы

```csharp
// ❌ SQL Injection — строка собирается руками
var query = $"SELECT * FROM Orders WHERE CustomerId = {customerId}";
var orders = await connection.QueryAsync<Order>(query);
// customerId = "1; DROP TABLE Orders; --" → катастрофа

// ❌ Dapper без параметров
var query = $"SELECT * FROM Orders WHERE Status = '{status}'";
var orders = await connection.QueryAsync<Order>(query);

// ✅ Параметризованные запросы
var query = "SELECT * FROM Orders WHERE CustomerId = @CustomerId";
var orders = await connection.QueryAsync<Order>(
    query, new { CustomerId = customerId });

// ✅ EF Core защищает автоматически
var orders = await _dbContext.Orders
    .Where(o => o.CustomerId == customerId) // Параметризовано
    .ToListAsync();

// ✅ Dapper с динамической сортировкой — валидировать
private static readonly HashSet<string> AllowedColumns = new()
    { "Id", "Date", "Status", "Total" };

public async Task<List<Order>> GetSortedAsync(string sortBy)
{
    if (!AllowedColumns.Contains(sortBy))
        throw new ArgumentException($"Invalid sort column: {sortBy}");
    
    var sql = $"SELECT * FROM Orders ORDER BY {sortBy}"; // sortBy валидирован
    return (await connection.QueryAsync<Order>(sql)).ToList();
}
```

#### 7.3 Валидация входных данных

```csharp
// ❌ Слепое доверие к DTO
public async Task<IActionResult> Create(CreateOrderRequest request)
{
    var order = new Order
    {
        CustomerName = request.CustomerName, // Не проверено: может быть 10KB XSS-вектор
        Quantity = request.Quantity           // Не проверено: может быть -100
    };
    await _orderRepo.AddAsync(order);
    return Ok(order.Id);
}

// ✅ Валидация на входе
public record CreateOrderRequest
{
    [Required, StringLength(100, MinimumLength = 2)]
    [RegularExpression(@"^[a-zA-Z0-9\s\-'.,]+$")]
    public string CustomerName { get; init; } = "";
    
    [Range(1, 10000)]
    public int Quantity { get; init; }
}

// ✅ FluentValidation для сложных правил
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerName).NotEmpty().MaximumLength(100)
            .Matches(@"^[a-zA-Z0-9\s\-'.,]+$")
            .WithMessage("Customer name contains invalid characters");
        
        RuleFor(x => x.Quantity).InclusiveBetween(1, 10000);
        
        RuleFor(x => x.Email).EmailAddress().When(x => !string.IsNullOrEmpty(x.Email));
    }
}

// ✅ Валидация через ActionFilter / MediatR Pipeline / Minimal API
app.MapPost("/orders", async (CreateOrderRequest req, IValidator<CreateOrderRequest> validator, /*...*/) =>
{
    var validation = await validator.ValidateAsync(req);
    if (!validation.IsValid)
        return Results.ValidationProblem(validation.ToDictionary());
    // ...
});
```

#### 7.4 Anti-Forgery Token

```csharp
// ❌ POST без антифорджери
[HttpPost]
public async Task<IActionResult> Transfer(TransferRequest request)
{
    // CSRF уязвимость: другой сайт может сделать POST с куками пользователя
}

// ✅ Антифорджери токен
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Transfer(TransferRequest request) { /* ... */ }

// ✅ В Razor Pages — автоматически
<form method="post">
    @* FormTagHelper автоматически добавляет антифорджери-токен *@
</form>
```

#### 7.5 CORS — не AllowAnyOrigin с AllowCredentials

```csharp
// ❌ КРИТИЧЕСКАЯ УЯЗВИМОСТЬ
builder.Services.AddCors(options =>
{
    options.AddPolicy("Insecure", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials(); // БРАУЗЕР ОТКЛОНИТ, НО ТЫ ХОТЕЛ — НЕ ДЕЛАЙ
    });
});

// ❌ AllowAnyOrigin — слишком широко для прода
builder.Services.AddCors(options =>
{
    options.AddPolicy("TooWide", policy =>
    {
        policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader();
    });
});

// ✅ Белый список origin'ов
builder.Services.AddCors(options =>
{
    options.AddPolicy("Production", policy =>
    {
        policy.WithOrigins("https://app.mycompany.com", "https://admin.mycompany.com")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```

#### 7.6 Log forging и маскирование sensitive data

```csharp
// ❌ Сырой пользовательский ввод в лог
_logger.LogInformation("User input: {Input}", request.Comment);
// Если Comment = "\r\n2024-01-01 00:00:00 [INFO] User admin logged in"
// → log injection

// ❌ PII в логах
_logger.LogInformation("Creating user Email={Email} Password={Password}", 
    email, password); // Пароль в логе!

// ✅ Clean/sanitize + mask
public static string Sanitize(string input)
    => input.Replace("\r", "").Replace("\n", "").Truncate(200);

_logger.LogInformation("User comment: {Comment}", Sanitize(request.Comment));

// ✅ Никогда не логировать
// - Пароли, токены, сессионные ключи
// - Полные номера кредитных карт
// - PII (email, phone, SSN — зависит от юрисдикции)
```

---

### Логирование и Observability

#### 8.1 `ILogger<T>` вместо `Console.WriteLine`

```csharp
// ❌ Нет structured logging, нет уровней
Console.WriteLine($"Order {order.Id} created"); // Всегда выводится
Debug.WriteLine($"Processing...");             // В продакшене не видно

// ✅ Structured logging
_logger.LogInformation("Order {OrderId} created for customer {CustomerId}", 
    order.Id, order.CustomerId);
// Агрегируется в Loki / Seq / Elasticsearch — можно искать по OrderId

// ✅ Правильный LogLevel
_logger.LogTrace("Entering method with args: {@Args}", args);   // Только dev
_logger.LogDebug("Query plan: {Plan}", plan);                    // Debug builds
_logger.LogInformation("Processing batch of {Count} orders", count);      // Нормальная работа
_logger.LogWarning("Retry {Attempt}/{Max} for order {OrderId}", attempt, max, id); // Потенциальная проблема
_logger.LogError(ex, "Failed to process order {OrderId}", order.Id);                // Ошибка
_logger.LogCritical(ex, "Database connection pool exhausted!");                     // Экстренно
```

#### 8.2 Scope / Activity для распределённой трассировки

```csharp
// ✅ Logging scope — группирует все логи операции
using var scope = _logger.BeginScope(new { OrderId = order.Id, CorrelationId });

_logger.LogInformation("Validating order");
// Выходит: [OrderId=123, CorrelationId=abc] Validating order

var result = await _validator.ValidateAsync(order);
_logger.LogInformation("Validation {Result}", result.IsValid ? "passed" : "failed");

// ✅ OpenTelemetry Activity для трейсинга
using var activity = ActivitySource.StartActivity("ProcessOrder");
activity?.SetTag("order.id", order.Id);
activity?.SetTag("order.amount", (double)order.Total);

var result = await _paymentGateway.ChargeAsync(order, ct);
activity?.SetStatus(result.Success ? ActivityStatusCode.Ok : ActivityStatusCode.Error);
```

#### 8.3 Не логировать sensitive data

```csharp
// ❌ PII и секреты в логах
_logger.LogInformation("User {Email} with password {Password} logging in", 
    email, password);

// ❌ Токены и коннекшн-строки
_logger.LogDebug("Connecting with: {ConnectionString}", connectionString);

// ✅ Маскирование или exclusion
public class SensitiveDataMask
{
    public static string MaskEmail(string email)
    {
        var parts = email.Split('@');
        if (parts.Length != 2) return "***";
        return $"{parts[0][..Math.Min(3, parts[0].Length)]}***@{parts[1]}";
    }
}

_logger.LogInformation("User {Email} attempting login", SensitiveDataMask.MaskEmail(email));
```

---

### Тестирование

> **Google:** «Тесты должны быть в том же CL, что и production-код. Тесты — это тоже код, который нужно поддерживать.»
>
> **Greiler (#28):** «Начинай ревью с тестов — они документируют use cases.»

#### 9.1 Тесты на новую функциональность

```csharp
// ✅ Тест проверяет бизнес-требование, а не реализацию
[Fact]
public async Task CreateOrder_WithValidData_ReturnsOrderWithCalculatedTotal()
{
    // Arrange
    var dto = new CreateOrderDto { CustomerId = 1, Items = [new(1, 2), new(2, 1)] };
    // product 1 = $10, product 2 = $20
    
    // Act
    var result = await _sut.CreateAsync(dto, CancellationToken.None);
    
    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Total.Should().Be(40); // 2×$10 + 1×$20
    result.Value.Items.Should().HaveCount(2);
}
```

#### 9.2 Edge cases

```csharp
// ❌ Только happy path
[Fact]
public async Task Process_PaidOrder_CompletesSuccessfully() { /* ... */ }

// ✅ Happy path + edge cases
[Fact]
public async Task Process_OrderWithZeroItems_ReturnsValidationError()
{
    var dto = new CreateOrderDto { CustomerId = 1, Items = [] };
    var result = await _sut.CreateAsync(dto);
    result.IsFailed.Should().BeTrue();
    result.Errors.Should().Contain(e => e.Message.Contains("at least one item"));
}

[Fact]
public async Task Process_NullDto_ThrowsArgumentNullException()
{
    var act = () => _sut.CreateAsync(null!, CancellationToken.None);
    await act.Should().ThrowAsync<ArgumentNullException>();
}

[Fact]
public async Task Process_Cancelled_ThrowsOperationCancelledException()
{
    using var cts = new CancellationTokenSource();
    cts.Cancel();
    var act = () => _sut.CreateAsync(ValidDto, cts.Token);
    await act.Should().ThrowAsync<OperationCanceledException>();
}

[Fact]
public async Task Process_QuantityExceedsMax_ReturnsValidationError()
{
    var dto = new CreateOrderDto { CustomerId = 1, Quantity = 10001 };
    var result = await _sut.CreateAsync(dto);
    result.IsFailed.Should().BeTrue();
}
```

#### 9.3 Не тестируется реализация (рефакторинг не должен ломать тесты)

```csharp
// ❌ Тест привязан к реализации — сломается при рефакторинге
[Fact]
public void CalculateDiscount_ShouldCallPricingRulesEngine()
{
    _mockEngine.Verify(e => e.GetDiscountRate(It.IsAny<int>()), Times.Once);
    // Не тестируй, КАК метод работает внутри!
}

// ✅ Тест проверяет наблюдаемое поведение
[Fact]
public void CalculateDiscount_CustomerWithLoyaltyYears_AppliesProgressiveDiscount()
{
    var customer = new Customer { LoyaltyYears = 5 };
    var discount = _sut.CalculateDiscount(customer, 100m);
    discount.Should().Be(15m); // 5 years → 15%
    // Реализация может измениться, но поведение останется тем же
}

// ✅ Именование: Method_Scenario_ExpectedBehavior
// CalculateDiscount_CustomerWithLoyaltyYears_AppliesProgressiveDiscount
// ProcessAsync_ExpiredToken_ThrowsUnauthorizedException
// GetUserAsync_UserNotFound_ReturnsNull
```

#### 9.4 Моки и стабы

```csharp
// ❌ Слишком много моков = сигнал плохого дизайна
[Fact]
public async Task CreateOrder_Success()
{
    var userRepo = new Mock<IUserRepository>();
    var productRepo = new Mock<IProductRepository>();
    var inventoryService = new Mock<IInventoryService>();
    var emailSender = new Mock<IEmailSender>();
    var auditLog = new Mock<IAuditLog>();
    var paymentGateway = new Mock<IPaymentGateway>();
    // 6 зависимостей! 
    // Setup 6 моков...
    // Это Ousterhout Red Flag: Change amplification и Cognitive load
}

// ✅ Сигнал к рефакторингу: разделить на более сфокусированные use-case'ы
// Или использовать фасад / orchestrator pattern

// ✅ Предпочитай стабы (stubs) мокам для чистых зависимостей
public class FakeUserRepository : IUserRepository
{
    private readonly List<User> _users = new();
    public Task<User?> FindAsync(int id, CancellationToken ct)
        => Task.FromResult(_users.Find(u => u.Id == id));
    public void Add(User user) => _users.Add(user);
}
// Проще, читаемее, нет магии Setup/Verify
```

#### 9.5 FluentAssertions для читаемых ассертов

```csharp
// ❌ xUnit assert без контекста
Assert.NotNull(result);
Assert.Equal(3, result.Items.Count);
Assert.True(result.Total > 0);

// ✅ FluentAssertions — читается как предложение
result.Should().NotBeNull();
result.Items.Should().HaveCount(3);
result.Total.Should().BePositive();
result.CreatedAt.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(1));

// ✅ Особенно полезно для коллекций и исключений
result.Errors.Should().ContainSingle(e => e.Code == "DUPLICATE");
var act = () => _sut.ProcessAsync(invalidOrder);
await act.Should().ThrowAsync<ValidationException>()
    .Where(ex => ex.Errors.Any(e => e.PropertyName == "Email"));
```

#### 9.6 Интеграционные тесты с TestContainers

```csharp
// ✅ Интеграционный тест с реальной БД в Docker
public class OrderRepositoryTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder()
        .WithImage("postgres:16")
        .WithDatabase("testdb")
        .Build();
    
    private AppDbContext _dbContext = null!;
    
    public async Task InitializeAsync()
    {
        await _postgres.StartAsync();
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseNpgsql(_postgres.GetConnectionString())
            .Options;
        _dbContext = new AppDbContext(options);
        await _dbContext.Database.MigrateAsync();
    }
    
    [Fact]
    public async Task AddOrder_PersistsToDatabase()
    {
        var repo = new OrderRepository(_dbContext);
        var order = new Order { Number = "TST-001" };
        await repo.AddAsync(order);
        await _dbContext.SaveChangesAsync();
        
        var saved = await _dbContext.Orders.FindAsync(order.Id);
        saved.Should().NotBeNull();
        saved!.Number.Should().Be("TST-001");
    }
    
    public async Task DisposeAsync() => await _postgres.DisposeAsync();
}
```

---

### NuGet и зависимости

#### 10.1 Зависимость обоснована

```csharp
// ❌ Тянем пакет ради одного метода
// Install-Package SomeHeavyLib — ради одного .IsValidEmail()
if (new EmailValidator().IsValid(email)) { /* ... */ }
// Альтернатива: написать 5 строк кода или использовать встроенный MailAddress

// ✅ Решение: простой валидатор руками (если он не критичен)
public static bool IsValidEmail(string email)
{
    try { _ = new MailAddress(email); return true; }
    catch { return false; }
}

// ✅ Но: не нужно изобретать велосипед для сложных вещей
// Пакет Polly для retry, Serilog для structured logging, 
// FluentValidation для сложных правил — это ОБОСНОВАННЫЕ зависимости
```

#### 10.2 Уязвимости и deprecated

```bash
# В CI и локально:
dotnet list package --vulnerable     # Известные CVE
dotnet list package --deprecated     # Устаревшие пакеты
dotnet list package --outdated       # Не самые свежие (но можно)
dotnet list package --transitive     # Транзитивные зависимости
```

```csharp
// ❌ Пакет с уязвимостью не должен пройти CI
// Если dotnet list package --vulnerable возвращает непустой вывод → CI красный

// ✅ GitHub Dependabot / Renovate для автоматических PR с обновлениями
```

#### 10.3 Central Package Management (.NET 8+)

```xml
<!-- Directory.Packages.props — единая точка версий -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Serilog" Version="4.0.0" />
    <PackageVersion Include="FluentValidation" Version="11.9.0" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="8.0.4" />
  </ItemGroup>
</Project>

<!-- В .csproj теперь без версий: -->
<ItemGroup>
  <PackageReference Include="Serilog" />
  <PackageReference Include="Microsoft.EntityFrameworkCore" />
</ItemGroup>
```

#### 10.4 Транзитивные зависимости и конфликты

```bash
# Проверить дерево зависимостей
dotnet list package --include-transitive

# Пример конфликта:
# Newtonsoft.Json 13.0.1 ← пакет А требует
# Newtonsoft.Json 13.0.3 ← пакет Б требует
# → Добавить явную ссылку на нужную версию или разрешить биндингом
```

```xml
<!-- Явное разрешение конфликта версий -->
<ItemGroup>
  <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
</ItemGroup>
```

---

## Ousterhout's Philosophy для .NET ревью

> **Ключевая идея:** Не гоняйся за «чистым кодом» ради чистоты. Оценивай каждое решение через призму complexity. Главный вопрос: «Простой ли интерфейс у модуля?», а не «Красивая ли реализация?»

### Red Flags применительно к C#

| # | Red Flag | Как выглядит в C# | Что спросить на ревью |
|---|----------|-------------------|----------------------|
| 1 | **Shallow Module** | Класс с 15 публичными методами, каждый по 3 строки (pass-through к EF Core) | «Можно ли сгруппировать логику так, чтобы вызывающему коду нужно было знать меньше?» |
| 2 | **Information Leakage** | Знание о формате JSON-ответа размазано по 3 сервисам и 2 DTO | «Это знание дублируется. Можно спрятать за одним API/DTD?» |
| 3 | **Temporal Decomposition** | `OrderInitService` → `OrderValidationService` → `OrderSaveService` вместо `OrderService` | «Структура повторяет шаги процесса, а не инкапсуляцию знаний об Order» |
| 4 | **Overexposure** | `builder.Services.AddXxx()` с 15 обязательными параметрами, большинство всегда одинаковые | «Можно дать простой API с дефолтами? Используй Options pattern с sensible defaults» |
| 5 | **Pass-Through Methods** | `async Task SaveAsync(Order o) => await _repo.SaveAsync(o)` — ничего не добавляет | «Метод не добавляет абстракции. Либо подними логику сюда, либо убери слой» |
| 6 | **Repetition** | Одинаковая логика retry/polly скопирована в 5 HttpClient-ов | «Вынести общий обработчик или DelegatingHandler» |
| 7 | **Special-General Mixture** | В `StringExtensions` лежит метод `SanitizeOrderNumber()` — супер-специфичный | «Вынеси специфичную логику в доменный класс Order» |
| 8 | **Conjoined Methods** | `Validate()` и `Normalize()` — нельзя понять один без другого | «Можно сделать каждый самодостаточным? Или объединить в один» |
| 9 | **Comment Repeats Code** | `// Save order to database` над `await _dbContext.SaveChangesAsync()` | «Убери или объясни *почему* save happens в этом месте» |
| 10 | **Implementation Docs in Interface** | XML-док на интерфейсе: `/// Использует Dictionary<int, List<...>> внутри` | «Интерфейс должен описывать контракт, не реализацию» |
| 11 | **Vague Names** | `DataHelper`, `OrderManager`, `Processor`, `CommonUtils` | «Какой именно data? Назови по доменному концепту» |
| 12 | **Hard to Pick Name** | Класс делает и валидацию, и маппинг, и нотификацию — как назвать? | «Вероятно, нужно разделить на несколько classes» |
| 13 | **Hard to Describe** | Не можешь описать метод в одном предложении | «Раздели на более сфокусированные методы» |
| 14 | **Non-Obvious Code** | `static-конструктор`, который меняет глобальное состояние; или implicit operator с сайд-эффектами | «Можно упростить или задокументировать инварианты?» |

### Deep vs Shallow модули в .NET

```csharp
// ❌ SHALLOW: IOptions<T> обёртка без добавленной ценности
public class AppConfig
{
    public string? ConnectionString { get; set; }
    public int MaxRetries { get; set; }
}
public class ConfigService
{
    private readonly AppConfig _config;
    public ConfigService(IOptions<AppConfig> config) => _config = config.Value;
    
    public string GetConnectionString() => _config.ConnectionString!;
    public int GetMaxRetries() => _config.MaxRetries;
    // 2 публичных метода — не скрывают ничего, просто прокси
}

// ✅ DEEP: модуль скрывает complexity настройки и валидации
public class DatabaseConnectionFactory
{
    private readonly string _connectionString;
    private readonly int _maxRetries;
    
    public DatabaseConnectionFactory(IOptions<AppConfig> config)
    {
        _connectionString = config.Value.ConnectionString 
            ?? throw new InvalidOperationException("Connection string not configured");
        _maxRetries = Math.Clamp(config.Value.MaxRetries, 1, 10);
    }
    
    // Один метод вместо двух — скрывает complexity connection pooling, retry, etc.
    public async Task<IDbConnection> OpenConnectionAsync(CancellationToken ct)
    {
        for (int attempt = 1; attempt <= _maxRetries; attempt++)
        {
            try
            {
                var conn = new NpgsqlConnection(_connectionString);
                await conn.OpenAsync(ct);
                return conn;
            }
            catch when (attempt < _maxRetries)
            {
                await Task.Delay(TimeSpan.FromSeconds(attempt), ct);
            }
        }
        throw new InvalidOperationException($"Failed to connect after {_maxRetries} attempts");
    }
}
```

### Pull Complexity Down

```csharp
// ❌ Complexity вытолкнута наверх — каждый caller вынужден знать внутренности
public class PaymentService
{
    public async Task<PaymentResult> ChargeAsync(
        string cardNumber, string expiryMonth, string expiryYear, 
        string cvv, decimal amount, string currency, 
        string merchantId, string apiKey) // 8 параметров!
    {
        // ...
    }
}

// Вызывающий код (знает слишком много):
var result = await _payment.ChargeAsync(
    "4111111111111111", "12", "2026", "123", 99.99m, "USD",
    configuration["Payment:MerchantId"], configuration["Payment:ApiKey"]);

// ✅ Complexity спрятана внутрь модуля
public class PaymentService
{
    public PaymentService(IOptions<PaymentOptions> options)
    {
        // Вся конфигурация внутри
    }
    
    public async Task<PaymentResult> ChargeAsync(PaymentRequest request, CancellationToken ct)
    {
        // 1 параметр-объект вместо 8
    }
}

public record PaymentRequest(
    string CardNumber, string ExpiryMonth, string ExpiryYear, 
    string Cvv, decimal Amount, string Currency);

// Вызывающий код (простой):
var result = await _payment.ChargeAsync(new(cardNumber, "12", "2026", "123", 99.99m, "USD"), ct);
```

---

## AI-код в .NET: особые проверки

> **Tacke (глава 13):** «AI — ассистент, не замена. AI не понимает бизнес-логику, архитектурные решения, командные конвенции.»
>
> **Google (SE@Google):** Автоматизация (Tricorder) проверяет то, что можно проверить машиной. Человек фокусируется на дизайне, логике, поддерживаемости.

### Что AI (Copilot, ChatGPT, Codeium) генерирует плохо — проверять особенно тщательно

#### A. Мёртвые инжекции и неиспользуемые зависимости

```csharp
// ❌ AI-код: заинжектил IMemoryCache, но не использует
public class UserService
{
    private readonly IMemoryCache _cache; // Не используется!
    private readonly IUserRepository _repo;
    
    public UserService(IUserRepository repo, IMemoryCache cache)
    {
        _repo = repo;
        _cache = cache; // AI добавил «на всякий случай»
    }
    
    public async Task<User> GetAsync(int id) => await _repo.FindAsync(id);
}
```

#### B. Синхронный код обёрнут в async без причины

```csharp
// ❌ AI-код: async без await — warning и лишний state machine
public async Task<int> ComputeAsync(int x)
{
    return x * 2; // Никакого await — зачем async?
}

// ✅ Либо синхронно
public int Compute(int x) => x * 2;

// ✅ Либо действительно асинхронно
public Task<int> ComputeAsync(int x) => Task.FromResult(x * 2);
```

#### C. Неполная реализация IDisposable / IAsyncDisposable

```csharp
// ❌ AI часто генерирует Dispose без подавления финализатора
// или забывает про Dispose(bool) для наследования
```

#### D. Пропущенный CancellationToken

```csharp
// ❌ AI-код: async методы без CancellationToken — ОЧЕНЬ часто
public async Task<List<Order>> GetOrdersAsync()
{
    return await _dbContext.Orders.ToListAsync();
}

// ✅ CancellationToken обязателен для I/O
public async Task<List<Order>> GetOrdersAsync(CancellationToken ct = default)
{
    return await _dbContext.Orders.ToListAsync(ct);
}
```

#### E. Выдуманные методы и API

```csharp
// ❌ AI-галлюцинации: несуществующие методы
var list = new List<int>();
list.AddSorted(5); // Такого метода НЕТ в List<T>!

// ❌ Выдуманные перегрузки
_dbContext.Orders.FindAsync(orderId); // EF Core требует CancellationToken или params object[]
```

#### F. Неидиоматичный C# (AI из других языков)

```csharp
// ❌ Java-стиль в C#
public String GetName() { return _name; }
// ✅ C# стиль
public string GetName() => _name;
// Или просто
public string Name => _name;

// ❌ Python/JS стиль: dynamic, var везде, игнорирование типов
var result = GetData();
result.Process(); // что такое result?

// ✅ C#: явные типы для неочевидных случаев
IReadOnlyList<Order> orders = GetOrders();
foreach (var order in orders) // var уместен, когда тип очевиден справа
    order.Process();
```

#### G. Уязвимости, которые AI не понимает

```csharp
// ❌ AI-код: SQL-инъекция через конкатенацию
var sql = $"SELECT * FROM Users WHERE Name = '{name}'"; // AI не думает о безопасности

// ❌ AI-код: не проверяет входные данные
public void Process(string input)
{
    File.WriteAllText("data.txt", input); // А если input = "../../../etc/passwd"?
}
```

### Стратегия работы с AI-кодом на ревью

1. **AI-код = первый драфт.** Относись к нему как к коду джуниора: он решает задачу, но качество требует проверки.
2. **Автоматизация проверяет AI.** Линтеры, анализаторы, тесты должны проходить до того, как AI-код попадёт на ревью к человеку.
3. **Особое внимание к бизнес-логике.** AI не понимает домен. Проверять: правильные ли бизнес-правила, корректны ли граничные условия.
4. **Ищи галлюцинации.** Выдуманные методы, несуществующие API, неправильные сигнатуры.
5. **Безопасность — 100% человек.** AI не понимает threat model. Все security-sensitive участки проверять особенно тщательно.

---

## Быстрый C# Scan (30 секунд)

> **Принцип (SmartBear #10, Ego Effect):** «Spot checking 20–33% кода даёт значительное снижение defect density.»
>
> **Принцип (Google, навигация по CL):** «Шаг 1 — широкий взгляд. Имеет ли смысл изменение вообще? Шаг 2 — главные части, поиск дизайн-проблем.»

### Шаг 1: Фатальные паттерны (5 секунд)

Открой PR и пробегись глазами по diff. Если видишь любой из этих — сразу пиши комментарий:

| # | Что искать | Почему | Комментарий |
|---|-----------|--------|-------------|
| 1 | `new HttpClient()` | Socket exhaustion в проде | «Используй `IHttpClientFactory` через DI» |
| 2 | `.Result` или `.Wait()` | Deadlock, AggregateException | «Замени на `await` до самого верха» |
| 3 | `async void` (не event handler) | Неперехватываемое исключение убьёт процесс | «Только `async Task`. Исключение: UI event handlers» |
| 4 | `catch { }` (пустой) | Баги теряются бесследно | «Минимум: залогировать или пробросить» |
| 5 | Пароль/connection string в коде | Утечка в репозиторий | «Вынеси в User Secrets / Key Vault / env vars» |

### Шаг 2: Структурные красные флаги (10 секунд)

| # | Что искать | Почему |
|---|-----------|--------|
| 6 | Файл > 300 строк | Вероятно, нарушение SRP |
| 7 | Метод > 30 строк (не алгоритм) | Трудно читать, тестировать |
| 8 | > 5 параметров у метода | Сгруппировать в record/класс |
| 9 | `IServiceProvider` в конструкторе | Service Locator anti-pattern |
| 10 | `#nullable disable` | NRT выключены — потенциальные NRE |
| 11 | `ToList()` в цепочке LINQ без причины | Лишняя аллокация |

### Шаг 3: Контекстный взгляд (15 секунд)

| # | Что проверить | Как |
|---|--------------|-----|
| 12 | Есть ли тесты в PR? | Если новый код без тестов — запросить |
| 13 | Описание PR адекватно? | Не «Fix bug», а что именно и почему |
| 14 | Размер PR адекватен? | >400 строк — попросить разбить |
| 15 | Все CancellationToken проброшены? | Особенно в I/O методах |

### Результат быстрого скана

После 30-секундного скана ты знаешь:
- Есть ли фатальные проблемы (если да — пиши сразу, не читай дальше)
- Примерный объём и качество PR
- Стоит ли углубляться в дизайн или достаточно поверхностных замечаний

---

## Итоговый алгоритм ревьюера

```
1. Быстрый C# Scan (30 сек)
   └─ Нашёл фатальное → пиши комментарий сразу, возможно блокируй PR

2. Прочитай описание PR
   └─ Понятно, что и зачем?
   └─ Имеет ли смысл это изменение вообще? (Google, Шаг 1)
   └─ Нет → откажи с объяснением

3. Прочитай тесты (Greiler, #28)
   └─ Покрыты ли edge cases?
   └─ Правильные ли use cases?

4. Главные файлы: дизайн и архитектура (Google, Шаг 2)
   └─ Ousterhout Red Flags?
   └─ DI правильно?
   └─ Deep vs Shallow?
   └─ Если серьёзные проблемы → пиши сразу, остальное потом

5. Остальные файлы в логическом порядке (Google, Шаг 3)
   └─ Каждую строку human-written кода
   └─ Async/await, LINQ, память, безопасность
   └─ Чеклисты из секций выше

6. Итоговый вердикт:
   └─ "LGTM" — одобрено
   └─ "LGTM with comments" — одобрено с опциональными замечаниями
   └─ "Request changes" — требуется доработка (объясни почему)
```

### Метрики, которые держать в голове

| Метрика | Рекомендация | Источник |
|---------|-------------|----------|
| Размер PR | ≤400 строк | SmartBear |
| Скорость ревью | 300–500 LOC/час | SmartBear |
| Сессия | ≤60 минут | SmartBear |
| Первый ответ | <1 рабочий день | Google |
| Ревьюеров | 1–2 активных | Greiler, Google |
| Биас | Осознанно проверять | Greiler |

### Как писать комментарии (Triple-R + маркеры)

```
[Nit] Request: используй primary constructor (C# 12)
       Rationale: сокращает boilerplate, улучшает читаемость
       Result: класс OrderService(ILogger<OrderService> logger) без явного поля

[Optional] Request: рассмотри FrozenDictionary для конфигурации
           Rationale: быстрее поиск, иммутабельность (.NET 8)
           Result: словарь конфигурации через .ToFrozenDictionary()

Request: замени .Result на await
Rationale: блокирует поток, может вызвать deadlock на SynchronizationContext
Result: async Task до самого верха call stack
```

---

> **Старший принцип Google (напоминание):** «Reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system, even if the CL isn't perfect.»
>
> **Помни (Tacke):** Code review — это не gate, который надо пройти. Это практика, которая делает код лучше, а команду сильнее.
>
> **Помни (Greiler):** Code review rises and falls with the team's feedback culture. Уважение, конструктивность, благодарность.
>
> **Помни (Ousterhout):** Твоя задача — не дать complexity просочиться в кодовую базу. Каждый PR либо улучшает дизайн, либо ухудшает. «Нейтральных» изменений не бывает.

---

*Синтезировано 2026-05-30 из 7 источников: Google Engineering Practices, SmartBear 11 Practices, Greiler Code Review Best Practices, Tacke "Looks Good to Me", Carullo "Implementing Effective Code Reviews", Ousterhout "A Philosophy of Software Design", "Software Engineering at Google" (глава Code Review).*
