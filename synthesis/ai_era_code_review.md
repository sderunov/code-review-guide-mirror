# Code Review в эпоху AI — Синтез

> Документ синтезирует ключевые идеи из 8 источников (2024–2026): Addy Osmani, Edward Z. Yang, BrightSec, GitClear, Questera, API4AI/Medium, LogRocket, LinearB.

---

## Источники

| # | Источник | Тип | Ключевой вклад |
|---|----------|-----|---------------|
| 1 | **Addy Osmani** (Substack, 2026) — «Code Review in the Age of AI» | Статья | PR Contract, High-Speed Intern, Risk-based review, статистика ошибок AI |
| 2 | **Edward Z. Yang** (блог, 12/2025) — «Code Review as Human Alignment» | Блог-пост | Human-to-human alignment, системные инварианты, obvious correctness |
| 3 | **BrightSec** (2025) — «5 Best Practices for Reviewing AI-Generated Code» | Security-статья | Ментальная модель недоверия, поведенческие уязвимости, 25 проверочных вопросов |
| 4 | **GitClear** (2024, 2025) — «Coding on Copilot» | Эмпирическое исследование | Данные 211M строк: churn ↑2×, копипаст > рефакторинг, duplicate blocks ↑8× |
| 5 | **Questera** (11/2025) — «12 Best Practices to Use AI in Coding» | Статья | Multi-model review, structured prompting, adversarial testing |
| 6 | **API4AI / Medium** (12/2024) — «AI-Powered Code Reviews: 2025 Trends» | Обзор | CI/CD-интеграция, real-time feedback, multi-language |
| 7 | **LogRocket** (2025) — «Top 5 AI Code Review Tools» | Тестирование | Сравнение Qodo, Traycer, CodeRabbit, Sourcery, CodeAnt AI |
| 8 | **LinearB** (2025) — «AI Code Review Buyer's Guide» | Бенчмарк | 8 критериев выбора, head-to-head бенчмарк, enterprise rollout |

---

## Как AI меняет code review: ключевые shifts

### 1. От стиля к намерению (Style → Intent)

**Было:** ревьюер проверяет синтаксис, форматирование, naming conventions — механические аспекты кода.

**Стало:** ревьюер оценивает, соответствует ли код *намерению* и *системным инвариантам*. LLM может сгенерировать синтаксически идеальный код, который полностью ломает архитектуру.

**Что делать:**
- Спрашивать не «правильно ли написано?», а «зачем это здесь?» и «какие допущения сделаны?»
- Требовать от автора объяснить намерение изменения (раздел What/Why в PR Contract)
- При ревью искать mismatch между intent и реализацией — BrightSec называет это «review behavior, not syntax»

### 2. От проверки к alignment (Verification → Alignment)

**Было:** ревьюер ищет баги как основную функцию.

**Стало:** ревьюер выравнивает (aligns) понимание автора с общим видением системы. Edward Yang формулирует это как переход «from bug filtering → human alignment». Механические баги должны быть отфильтрованы автором ещё до ревью. Если они попали на ревью — это провал автора.

**Что делать:**
- Не комментировать механические проблемы как самоцель. Указывать на непонимание инварианта
- Если ревьюер видит избыточную защиту (лишние `try/catch`, проверки типов) — объяснять инвариант, а не требовать удаления конкретной строки
- Инвестировать в документирование инвариантов: чем они яснее, тем меньше human-to-human alignment нужно

### 3. От объёма к рискам (Volume → Risk)

**Было:** каждый PR ревьюится примерно одинаково, независимо от содержимого.

**Стало:** объём AI-кода растёт взрывными темпами (PR стали на ~18% больше, 41% нового кода — AI-generated). Рецензенты физически не могут читать всё с одинаковой глубиной. Risk-based triage обязателен.

**Что делать:**
- Классифицировать каждый PR: low / medium / high
- Low-risk (документация, форматирование): AI review + быстрый human glance
- High-risk (auth, payments, secrets): human threat model review + security tool pass + 2 approval
- Enforce small PRs: цель <225-300 LOC (LinearB elite benchmark)

### 4. От «выглядит разумно» к «докажи что работает» (Looks Good → Prove It)

**Было:** approval на основе читаемости и perceived correctness.

**Стало:** AI генерирует код, который выглядит уверенно и чисто, но содержит ошибки. 45% AI-кода содержит уязвимости безопасности. Чистый код ≠ правильный код.

**Что делать:**
- Требовать **доказательства**, а не обещания: тесты, скриншоты, логи, шаги воспроизведения
- «Never commit code you can't explain» — Addy Osmani
- «If you haven't seen the code do the right thing yourself, it doesn't work»
- BrightSec: AI генерирует код с уверенностью, но без доказательств. Чистые комментарии — не evidence

### 5. От gatekeeping к стратегическому контролю качества

**Было:** ревьюер — gatekeeper, проверяющий каждую строку.

**Стало:** ревьюер — редактор/архитектор. AI review tools делают first-pass (ловят 70–80% low-hanging fruit), человек фокусируется на архитектуре, безопасности, roadmap alignment и institutional context.

**Что делать:**
- Настроить AI review bot как first-pass filter (CodeRabbit, Qodo, Copilot review)
- Человек смотрит только на: security holes, дублирование, maintainability, архитектурные решения
- AI review output — advisory (как spellcheck, не как editor)

### 6. Bottleneck переместился с написания на доказательство

**Было:** узкое место — написание кода.

**Стало:** узкое место — верификация. AI пишет код за секунды, проверка занимает минуты/часы. «If your pull request doesn't contain evidence that it works, you're not shipping faster — you're just moving work downstream.»

**Что делать:**
- До разгона скорости AI-генерации построить систему верификации: тесты, CI, авто-проверки
- PR Contract как forcing function — доказательства до ревью, а не после
- Coverage gate >70% как обязательное условие merge

---

## AI = High-Speed Intern: модель и следствия

### Концепция

Модель **«AI как высокоскоростной стажёр»** (Addy Osmani) — центральная метафора для AI-эры code review. Применима ко всем LLM-инструментам генерации и ревью кода.

**Что стажёр делает хорошо:**
- Drafting features (60–70% базовой логики)
- Написание boilerplate, CRUD-endpoints, error-handling scaffolds
- Генерация тестов — включая edge-case тесты, о которых разработчик мог не подумать
- Рефакторинг: упрощение методов, улучшение naming, удаление дубликатов
- Документация: API references, Getting Started guides, onboarding docs

**Где стажёр проваливается:**
- Логика: AI делает ошибки на **75% чаще** человека
- Безопасность: **~45% AI-кода содержит уязвимости**
- Краевые случаи: модель оптимизирует под happy path
- Понимание системных инвариантов: LLM открывает инварианты каждый раз заново (нет памяти между запусками)
- Glue code: соединение API, auth, БД — AI «сшивает» элегантно, но не понимает security implications

### Следствия

| Следствие | Что значит | Действие |
|-----------|-----------|----------|
| **Volume problem** | AI генерирует код быстрее, чем люди могут его review | Разбивать на маленькие stackable PR <300 LOC |
| **Security imperative** | Auth/payments/secrets/untrusted input → обязательный human threat model review | Security tool pass (Snyk) перед merge. Два approval |
| **Knowledge transfer problem** | Разработчик не понимает AI-код → on-call не отдебажит в 2 ночи | Никакого кода без owner. Автор должен уметь объяснить каждую строку |
| **Accountability gap** | «Компьютер нельзя призвать к ответу» — человек | Явный human owner на каждый AI-фрагмент |
| **Incrementalism** | Giant AI PRs не review-ятся → отклоняются (кейс OCaml: 13K строк) | Digestible commits, даже если AI может сделать всё за раз |
| **Churn risk** | AI-код переписывается в течение 2 недель с вероятностью в 2× выше | Требовать тесты до approve. Особое внимание коду «работает, но непонятно как» |

### Ключевое правило

> «A computer can never be held accountable. That's your job as the human in the loop.»

Человеческая подпись (sign-off) не уходит — она эволюционирует. Ответственность не в том, чтобы писать код, а в том, чтобы отвечать за то, что AI delivered.

---

## PR Contract для AI-эры

### Зачем нужен

PR Contract (Addy Osmani) — минимальный набор доказательств, который автор **обязан** предоставить перед запросом ревью. Это не бюрократия, а:
- Уважение к времени ревьюера
- Forcing function для accountability автора
- Фильтр: если автор не может заполнить — он сам не понимает своё изменение

### Структура (4 компонента)

```markdown
## What/Why
[1-2 предложения: что сделано и зачем]

## Proof it Works
[Доказательства работоспособности:]
- Пройденные тесты (link to CI)
- Manual verification: скриншоты, логи, результаты
- Steps to reproduce для edge cases

## Risk + AI Role
- Risk: [low / medium / high] — почему
- AI-generated: [none / partial / mostly] — какие части
- Если high risk → указать: касается ли auth, payments, secrets, untrusted input

## Review Focus
[1-2 области, на которые ревьюеру стоит обратить внимание:]
- Например: архитектура модуля X, безопасность эндпоинта Y, подход к кэшированию
```

### Правила применения

1. **Обязателен для каждого PR.** Без заполненного PR Contract — даже не начинать ревью.
2. **Proof over vibes.** «Working code» — baseline. Никаких «должно работать».
3. **No PR without tests or working demo.** Coverage >70% как gate.
4. **Никакого кода, который автор не может объяснить.** «Never commit code you can't explain.»

---

## Risk-based Review в эпоху AI

### Уровни и требования

| Уровень | Примеры | AI-ревью | Человеческое ревью | Auto-approve |
|---------|---------|----------|-------------------|--------------|
| **Low** | Документация, форматирование, config changes, Dependabot minor bumps | Обязательно (AI bot pass) | Быстрый просмотр | ✅ Можно после AI LGTM |
| **Medium** | Новая бизнес-логика, рефакторинг, API-изменения, small changes <225 LOC | Обязательно | 1 approval от code expert | ❌ Требуется human |
| **High** | Auth, payments, secrets, untrusted input, критические системы, PII, инфраструктура, PR >300 LOC | Обязательно | 2 approval + SME + security tool pass (Snyk) | ❌ Требуется human |

### Что даёт Risk-based подход

- Устраняет «one-size-fits-all» bottleneck: low-risk изменения проходят быстрее
- Фокусирует человеческое внимание на действительно опасных изменениях
- AI делает first-pass по всему — человек смотрит только то, что AI пропускает
- Линейный рост пропускной способности: больше PR при том же количестве ревьюеров

### Ключевой принцип

> AI triages the easy stuff; humans tackle the hard stuff.

AI review tools отлавливают 70–80% «low-hanging fruit» (null pointer exceptions, missing test coverage, anti-patterns, naming). Человек фокусируется на: security holes, дублировании, maintainability, roadmap alignment, institutional context.

---

## Правила ревью AI-кода (checklist-ready)

### A. Ментальная модель и недоверие

- [ ] **Какие допущения делает этот код и безопасны ли они?** (Не «выглядит ли разумно?»)
- [ ] **Почему выбран именно этот подход?** Есть ли более безопасная альтернатива?
- [ ] **Проверены ли defaults, fallbacks и error handling?**
- [ ] **Есть ли «удобные» паттерны, которые могут быть опасны?**
- [ ] **Glue code (API, auth, БД, внешние сервисы): проверены ли security implications?**

### B. Поведение и нелинейные сценарии (мысленное исполнение как атакующий)

- [ ] **Что произойдёт, если шаги workflow пропущены?**
- [ ] **Что произойдёт, если запросы переиграны (replayed)?**
- [ ] **Что произойдёт, если входные данные придут в неправильном порядке?**
- [ ] **Есть ли permission checks только на одном code path?**
- [ ] **Доверяет ли код client-provided state (должен быть server-derived)?**
- [ ] **Retry-механизмы: повторяют ли чувствительные действия без revalidation?**

### C. Auth, Authorization и State (повышенный scrutiny)

- [ ] **Что мешает вызвать функцию напрямую (в обход UI)?**
- [ ] **Что обеспечивает enforcement правила, если UI обойдён?**
- [ ] **Authorization checks: привязаны к UI или к server-логике?**
- [ ] **Предполагает ли код фиксированный набор ролей?**
- [ ] **Доверяет ли client-supplied идентификаторам или флагам?**
- [ ] **Переиспользуется ли session state между несвязанными действиями?**
- [ ] **Остались ли «временные» bypass-ы?**

### D. Доказательства и владение

- [ ] **Есть ли тесты, демонстрирующие enforcement границ безопасности?**
- [ ] **Есть ли шаги воспроизведения для edge cases?**
- [ ] **Подтверждено ли поведение динамической валидацией при misuse?**
- [ ] **Кто human owner этого кода? Кто может объяснить и исправить?**
- [ ] **Кто accountable за безопасность этой логики?**

### E. Предотвращение дублирования (на основе данных GitClear)

- [ ] **Дублирует ли код существующую функциональность?** (Поиск блоков ≥5 строк)
- [ ] **Можно ли reuse вместо clone?**
- [ ] **Почему не вынесено в общую функцию/компонент?**
- [ ] **Требует ли новый код рефакторинга существующего?**

### F. «Очевидная корректность» (Yang)

- [ ] **Понятен ли дифф без глубокого погружения?**
- [ ] **Если непонятен — потребовать от автора другой подход (перегенерировать)**
- [ ] **Соответствует ли код системным инвариантам?**
- [ ] **Если автор не понимает инвариант — объяснить (real human work)**

### G. Multi-step review workflow

1. **High-level:** архитектура, module boundaries, design patterns
2. **Line-by-line:** correctness, edge cases, error handling
3. **Performance:** bottlenecks, allocations, N+1 queries
4. **Security:** vulnerabilities, injection risks, data exposure
5. **Consensus:** сравнить выводы нескольких AI-моделей, отметить совпадения

---

## Данные: как AI влияет на качество (GitClear + другие)

### Сводная таблица (ключевые цифры)

| Метрика | Pre-AI baseline (2020–21) | AI Era (2023–24) | Изменение |
|---------|--------------------------|-------------------|-----------|
| **Churn** (откат <2 недель) | 3.1–4.0% | 5.7–7.9% | **~2× рост** |
| **Added code** (доля новых строк) | 39% | 46% | +7 pp |
| **Copy/pasted code** | 8.3% | 12.3–16.9% | **+48%–+100%** |
| **Moved code (рефакторинг)** | 24–25% | <10% | **−61%** |
| **Duplicate blocks** (≥5 строк) | 0.5% коммитов | 6.66% коммитов | **8× рост** |
| **Legacy code revisions** (>1 месяц) | 30% | 20% | −33% |
| **Delivery stability** (DORA, Google) | baseline | −7.2% на +25% AI adoption | ↓ снижение |

### Другие тревожные данные

| Метрика | Значение | Источник |
|---------|----------|----------|
| **Логические ошибки AI vs человек** | 1.75× чаще | Addy Osmani |
| **XSS-уязвимости AI vs человек** | 2.74× чаще | Addy Osmani |
| **AI-код с уязвимостями безопасности** | ~45% | Addy Osmani |
| **Churn ↔ Copilot adoption корреляция** | Pearson r ≈ 0.98 | GitClear |
| **AI PR ждут ревью дольше обычных** | 5.25× дольше | LinearB (2026) |
| **Merge rate AI vs обычные PR** | 32.7% vs 84.5% | LinearB (2026) |
| **Багов в AI-коде vs human** | 1.7× больше | LinearB |

### Ключевые структурные тренды

1. **DRY систематически нарушается.** Копипаст впервые в истории превысил рефакторинг. 2024 — первый год, когда copy/pasted строк > moved строк.

2. **Код напоминает работу временного контрактора**, незнакомого с кодовой базой — нарушает инварианты, дублирует вместо reuse.

3. **Разработчики меньше рефакторят legacy** и больше исправляют недавний «mistake code». Это накапливает technical debt.

4. **Код пишется быстрее (GitHub: +55%), но требует больше переделок.** AI ускоряет только написание (10% времени разработчика), а чтение (90% времени) остаётся узким местом.

### Гипотеза GitClear о причинно-следственной связи

1. AI-ассистенты **предвзяты к добавлению нового кода**, а не к рефакторингу
2. Модели оптимизируют **вероятность принятия** (acceptance rate), а не здоровье кодовой базы
3. AI предлагает **«one-keystroke temptation»** — скопировать существующий код вместо его реиспользования

---

## AI-инструменты для code review (сравнение и рекомендации)

### Сравнительная матрица (LogRocket + LinearB + рынок)

| Инструмент | Тип | Сильные стороны | Слабые стороны | Best For |
|------------|-----|----------------|----------------|----------|
| **Qodo** (ex-Codium) | IDE + PR-based | 🥇 Лидер: скорость, глубина, prompt-based гибкость, structured severity | Цена для enterprise | Enterprise, security-focused команды |
| **Traycer** | IDE + PR-based | 🥈 Intent-анализ, категоризация bug/security/performance/clarity | Медленнее Qodo, платный после триала | Стартапы, малые команды |
| **CodeRabbit** | PR-based | Больше всех багов (raw recall), PR summaries, auto-fix, мультиплатформенность | Высокий шум, нет prompt-based гибкости, повторяющиеся комментарии | Быстрый first-pass, baseline-сканирование |
| **GitHub Copilot Review** | IDE + PR | Нулевая настройка, GitHub-native | Поверхностные/shallow ревью | GitHub-экосистема, минимальный setup |
| **Cursor Bugbot** | PR-based | 42% bug detection, sub-15% FP, глубокий bug hunting | Привязан к Cursor IDE | Команды на Cursor |
| **Claude Code** | Terminal + GitHub | Архитектурные ревью, 200K контекст | Variable quality, API cost | Глубокий анализ архитектуры |
| **Snyk DeepCode** | Security-focused | 25M dataflows analysis, 11 языков | Только security, не general-purpose | Security-critical проекты |
| **Greptile** | Context-aware | 85% detection, sub-3% FP, полный codebase-контекст | Новый игрок | Проекты, где важен full-codebase context |
| **LinearB** | PR-based + платформа | Лучший signal-to-noise, statefulness (auto-withdraw), auto-approve | Привязан к платформе LinearB | Команды на LinearB, enterprise governance |
| **Graphite Diamond** | PR-based | Входит в бенчмарки | Мало независимых обзоров | Команды на Graphite |

### Критерии выбора (фреймворк LinearB, 8 критериев)

| Критерий | Что оценивает | Вес |
|----------|--------------|-----|
| **Signal-to-Noise** | Доля валидных находок к шуму | 🔥 Критический |
| **Competency** | Способность находить баги (16 типов) | 🔥 Критический |
| **Clarity** | Качество объяснений, actionable fixes, rationale | 🔥 Критический |
| **Statefulness** | Отзыв устаревших комментариев при изменении кода | Высокий |
| **DevEx** | Насколько естественно встраивается в PR-воркфлоу | Высокий |
| **Configurability** | Гибкость настройки, YAML-based контроль | Средний |
| **Time-to-Useful-Signal** | Время до первого actionable комментария | Средний |
| **Orchestration** | Auto-approve, routing, governance | Средний |

### Рекомендации по типам команд

| Тип команды | Основной инструмент | Дополнительный |
|------------|-------------------|----------------|
| **Enterprise (>50 devs)** | Qodo + Snyk DeepCode | LinearB (если на платформе) |
| **Стартап / малая команда** | Traycer (триал) → Qodo | CodeRabbit для baseline |
| **Security-critical** | Qodo (prompt: security) + Snyk DeepCode | Ручной threat model review |
| **GitHub-экосистема** | GitHub Copilot Review + CodeRabbit | Qodo для глубоких проверок |
| **Cursor IDE** | Cursor Bugbot | Claude Code для архитектуры |
| **Legacy-код / рефакторинг** | Qodo + Greptile | CodeRabbit auto-fix |

### Рекомендуемый multi-level стек

```text
Уровень 1 (IDE):     Cursor / Copilot → real-time suggestions
Уровень 2 (PR):      Qodo / CodeRabbit → first-pass review
Уровень 3 (Security): Snyk DeepCode → dedicated security scan
Уровень 4 (Human):   Архитектура, инварианты, бизнес-логика
```

### Чего избегать при выборе

- ❌ **Оценка только по цене.** Бесплатные/дешёвые инструменты часто дают высокий noise → дороже в эксплуатации (разработчики игнорируют)
- ❌ **3+ AI инструмента одновременно.** 59% разработчиков сообщают о diminishing returns (LinearB)
- ❌ **Инструменты без prompt-based гибкости.** Автоматические сканеры без возможности фокусировки дают плоский, неструктурированный вывод
- ❌ **Игнорирование signal-to-noise.** Инструмент с 100% detection и 80% шума хуже инструмента с 80% detection и 5% шума
- ❌ **Auto-accept AI review для AI-generated кода.** Требуется human scrutiny

---

## Что меняется для C#/.NET команд

### Специфические риски AI-кода в .NET

1. **`async void` и неправильная конкурентность.** AI часто генерирует `async void` вместо `async Task`, не понимает `ConfigureAwait(false)`, смешивает `Task.Run` с ASP.NET Core request context.

2. **Entity Framework / ORM N+1.** AI генерирует LINQ без `.Include()`, создаёт N+1 запросы, материализует IQueryable преждевременно. Поведенческая уязвимость, не синтаксическая.

3. **Dependency Injection misuse.** AI может зарегистрировать сервисы как singleton для scoped-зависимостей (captive dependency), или создать service locator anti-pattern.

4. **IDisposable не освобождается.** AI пропускает `using`/`Dispose`, особенно для `HttpClient`, `Stream`, `SqlConnection` — классические утечки.

5. **AppSettings/secrets в коде.** AI может зашить connection strings, API keys, секреты прямо в код — BrightSec: AI «уплощает» security boundaries.

6. **Middleware ordering.** AI генерирует middleware в неправильном порядке: например, `UseCors()` после `UseAuthorization()`.

7. **LINQ overhead.** AI создаёт множественные итерации по IEnumerable, `ToList()` без необходимости, boxing в generic-методах.

### Практические рекомендации для .NET review

- **Запускать Roslyn analyzers + .NET code analysis** в CI дополнительно к AI-проверкам
- **Добавить в PR Contract для .NET:** проверить DI-регистрации, middleware ordering, IDisposable usage
- **Использовать Snyk для .NET-специфичных security checks:** NuGet-зависимости, криптография, connection strings
- **Для ASP.NET Core:** проверять атрибуты `[Authorize]`, `[AllowAnonymous]`, model binding, antiforgery tokens — AI часто пропускает
- **Для Entity Framework:** проверять миграции, `.AsNoTracking()`, `.Include()` — AI склонен к N+1

### Сдвиг навыков в .NET-командах

| Растёт в цене | Падает в цене |
|---------------|---------------|
| Понимание ASP.NET Core pipeline и middleware | Скорость написания CRUD-контроллеров |
| Знание EF Core internals (N+1, tracking) | Знание синтаксиса C# наизусть |
| Архитектурное мышление (Clean Architecture, DDD) | Написание boilerplate (DTO, mapping) |
| Безопасность: auth, data protection, cryptography | Настройка NuGet-пакетов |
| Code review: инварианты и anti-patterns | Построчная проверка синтаксиса |

---

## Анти-паттерны: что НЕ делать с AI на code review

### 1. ❌ Полное отключение human review

**Почему плохо:** AI не понимает бизнес-логику, доменные инварианты, долгосрочную архитектуру. 45% AI-кода содержит уязвимости. Complex business logic теряется.

**Что делать:** Human review обязателен для всего critical-кода. AI — first-pass, не final arbiter.

---

### 2. ❌ Ревьюить AI-код так же, как human-written

**Почему плохо:** Старые допущения о корреляции «чистый код = правильный код» не работают. AI генерирует синтаксически чистый код с глубокими багами. AI-уязвимости — поведенческие, не синтаксические.

**Что делать:** Изменить вопрос по умолчанию с «выглядит ли разумно?» на «какие допущения делает этот код и безопасны ли они?». Мысленно исполнять код как атакующий.

---

### 3. ❌ Принимать «выглядит безопасно» как sufficient evidence

**Почему плохо:** AI генерирует код с уверенностью, но без доказательств. Чистые комментарии, аккуратная структура — не evidence. Многие команды approval-ят на основе читаемости.

**Что делать:** Требовать тесты, reproduction steps, динамическую валидацию. BrightSec: «Approval based on readability is the problem.»

---

### 4. ❌ Код без явного владельца

**Почему плохо:** AI-код появляется в репозитории, работает, и никто не чувствует ответственности. Когда ломается — никто не знает, как чинить. Код без owner мгновенно становится technical debt.

**Что делать:** Каждый AI-фрагмент должен иметь явного human owner, который может объяснить: что код делает, почему существует, как исправить.

---

### 5. ❌ Giant PRs от AI (монолитные изменения)

**Почему плохо:** Даже если AI может сделать гигантское изменение за раз — его невозможно качественно review. Кейс OCaml: 13K строк AI-кода отклонены, потому что ни у кого нет bandwidth на ревью такого объёма.

**Что делать:** Разбивать вывод AI на digestible commits. Enforce incremental development: <225-300 LOC per PR.

---

### 6. ❌ Игнорирование дублирования («потом отрефакторим»)

**Почему плохо:** AI систематически нарушает DRY. Данные GitClear: duplicate blocks выросли в 8×. Копипаст впервые превысил рефакторинг. «Потом» не наступает — код накапливается.

**Что делать:** Встроить duplicate detection в CI. При ревью спрашивать: «Почему не вынесено в общую функцию?» Не принимать PR с копипастом без явного обоснования.

---

### 7. ❌ «Я не знаю, AI написал»

**Почему плохо:** Снимает accountability. On-call engineer не отдебажит этот код. Команда теряет понимание системы.

**Что делать:** «Never commit code you can't explain» — жёсткое правило. Автор должен потратить время на понимание, а не на механическое написание.

---

### 8. ❌ Ревью механических проблем вместо выравнивания

**Почему плохо:** Когда ревьюер комментирует избыточный `try/catch` или лишнюю проверку типов — он лечит симптом, а не причину. Автор исправит конкретную строку, но продолжит генерировать код с тем же непониманием инвариантов.

**Что делать (Yang):** Комментировать мышление автора, а не строку. Объяснить инвариант. Добиться, чтобы автор понял *почему* избыточная защита — плохо.

---

### 9. ❌ Auto-accept AI review для AI-generated критического кода

**Почему плохо:** Один AI пишет auth-логику, другой AI её «ревьюит». Ошибки одного AI не ловятся другим. 45% AI-кода содержит уязвимости — они коррелируют в моделях из-за общих паттернов обучения.

**Что делать:** Для critical-кода (auth, payments, secrets) — human review обязателен независимо от AI review pass.

---

### 10. ❌ Использовать AI review tools без настройки

**Почему плохо:** AI review comments без thoughtful configuration воспринимаются как «text noise» — generic observations без ценности. Разработчики игнорируют всё, включая важное.

**Что делать:** Настроить sensitivity levels, отключить unhelpful comment types, определить чёткие opt-in/opt-out политики. Тюнинг под конкретную команду и кодовую базу.

---

### 11. ❌ Оценивать AI-инструменты только по detection rate

**Почему плохо:** Инструмент со 100% detection и 80% шума → разработчики игнорируют всё → реальный detection = 0%. Signal-to-noise ratio важнее raw recall.

**Что делать:** Оценивать качество на комментарий, а не общее количество находок. Тестировать на реальном грязном коде, а не на синтетических бенчмарках.

---

### 12. ❌ Интегрировать security review постфактум

**Почему плохо:** AI меняет код быстрее, чем традиционные review-циклы. К моменту обнаружения security-проблемы код уже смержен, задеплоен, скопирован в другие места.

**Что делать:** Security checks должны запускаться автоматически на AI-изменениях. Pre-merge, не post-merge. High-risk паттерны → триггер дополнительного human review.

---

## Итоговый чек-лист: Code Review в AI-эру

### Для автора PR

- [ ] PR Contract заполнен (What/Why + Proof + Risk+AI Role + Review Focus)
- [ ] Я прочитал и понял каждую строку AI-сгенерированного кода
- [ ] Я могу объяснить, что делает код, почему и как исправить
- [ ] Тесты написаны и пройдены (coverage >70%)
- [ ] Дифф «очевидно корректен» — читается без глубокого погружения
- [ ] Механические проблемы отфильтрованы (избыточная защита, стиль, лишние проверки)
- [ ] PR разбит на digestible commits (<300 LOC)
- [ ] Нет дублирования с существующим кодом (проверено)
- [ ] Для high-risk кода: human threat model review запланирован
- [ ] Я готов выбросить и перегенерировать код, если ревьюер попросит

### Для ревьюера

- [ ] Я знаю уровень риска PR (low/medium/high) и соответствующую глубину ревью
- [ ] Для AI-кода: я проверяю допущения и поведение, а не только синтаксис
- [ ] Я мысленно «ломал» код как атакующий: skip steps, replay, out-of-order inputs
- [ ] Auth/payments/secrets: human threat model review проведён
- [ ] Я проверил на дублирование (≥5 строк, уже существующие в репозитории)
- [ ] Я комментирую мышление автора и инварианты, а не механические проблемы
- [ ] Есть явный human owner для каждого AI-фрагмента
- [ ] AI review tool прошёл и настроен (не default out-of-the-box)

### Для Tech Lead / Команды

- [ ] PR Contract — стандарт для всех PR
- [ ] Risk-based review tiers внедрены (low/medium/high с разными требованиями)
- [ ] AI review tool настроен как first-pass filter (сигнал > шум)
- [ ] Churn rate, moved/added ratio, duplicate block frequency мониторятся
- [ ] Выделено время на дедупликацию и рефакторинг
- [ ] Инварианты системы задокументированы (ускоряет alignment)
- [ ] Security checks интегрированы в CI (pre-merge, не post-merge)
- [ ] Культура «выбросить и перегенерировать» нормализована
- [ ] Критерии найма учитывают: умение читать код > скорость написания

---

*Синтез выполнен на основе анализа 8 источников, 2026-05-30.*
*Документы анализа в /tmp/code-review-guide/analysis/*
