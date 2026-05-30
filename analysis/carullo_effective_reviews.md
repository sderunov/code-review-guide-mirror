# Implementing Effective Code Reviews — Giuliana Carullo

## Источник

- **Книга:** *Implementing Effective Code Reviews: How to Build and Maintain Clean Code*
- **Автор:** Giuliana Carullo (Dublin, Ireland) — Research Engineering Manager в Tenable, 15+ лет опыта в networking, security, cloud, IoT; экс-Intel, экс-Ericsson; автор 15 research papers
- **Издатель:** Apress (Springer), 2020
- **ISBN:** 978-1-4842-6161-3 (softcover), 978-1-4842-6162-0 (eBook)
- **Объём:** XVII + 196 стр., 11 глав, 47 иллюстраций
- **Страницы:** [Amazon](https://www.amazon.com/Implementing-Effective-Code-Reviews-Maintain/dp/1484261615), [Springer](https://link.springer.com/book/10.1007/978-1-4842-6162-0), [O'Reilly](https://www.oreilly.com/library/view/implementing-effective-code/9781484261620/)
- **Уровень:** Intermediate to advanced
- **Рейтинг:** ~3.5★ (смешанные отзывы; Amazon US — 2★ от критического ревьюера)

## О книге

Книга позиционируется как практическое руководство по внедрению code review в команде и использованию ревью для построения и поддержания чистого, качественного кода. Carullo предлагает «разделяй-и-властвуй» (divide-and-conquer) подход: разбить процесс ревью на отдельные измерения (структура, данные, дизайн, безопасность, etc.) и проверять каждое по чеклистам.

Аудитория:
- Программисты, желающие выйти на следующий уровень
- Junior-разработчики, укрепляющие навыки
- Опытные инженеры, которым нужен quick reference по ревью

Структурная особенность: **каждая глава заканчивается чеклистом** (checklist of takeaways), который можно непосредственно использовать в ревью-сессиях.

## Структура книги (11 глав, 3 части)

### Front Matter
- Acknowledgments, Introduction

### Part I — Fundamentals of Code Reviews
1. **Introduction to Code Reviews / The Art of Programming**
   - Что такое code review, почему важно, распространённые заблуждения
   - Роль ревью в SDLC, роли и ответственности
2. **The Code Review Process**
   - Цели, ожидания, типы ревью (формальное, неформальное, парное)
   - Workflow, стадии, метрики и KPI
   - Инструменты и автоматизация
3. **Human Factors in Code Reviews**
   - Коммуникация и обратная связь
   - Психологические аспекты, командная динамика
   - Разрешение конфликтов, ownership, построение позитивной культуры

### Part II — What to Look For in a Code Review
4. **Design and Architecture**
   - SOLID, separation of concerns, modularity, coupling
   - API/interface design, reuse, extensibility
5. **Code Quality and Clean Code**
   - Читаемость, нейминг, code smells, рефакторинг
   - Дублирование, мёртвый код, стандарты кодирования
6. **Testing and Testability**
   - Роль тестов в ревью; unit, integration, system
   - Coverage, edge cases, качество дизайна тестов
7. **Performance and Scalability**
   - Выявление performance hotspots, complexity
   - Память, ресурсы, масштабирование, нагрузка
8. **Security and Reliability**
   - Распространённые уязвимости, validation, error handling
   - Логирование, мониторинг, fault tolerance

### Part III — Adopting and Evolving Code Reviews
9. **Introducing Code Reviews into an Existing Team**
   - Оценка текущих практик, phased adoption
   - Тренинг, онбординг, преодоление сопротивления
10. **Scaling and Improving the Review Practice**
    - Continuous improvement, интеграция с CI/CD
    - Метрики влияния со временем, организационные гайдлайны
11. **Code Reviews — Metrics, Roles**
    - Метрики, роли (developer, reviewer, manager)
    - Как подходить к ревью в разных ролях

### Back Matter
- Appendix: Consolidated Code Review Checklists
- Bibliography, Index

## Ключевые темы

### 1. Чеклист-драйвен подход (Checklist-Driven Review)
Центральная методология книги: каждое измерение кода проверяется по структурированному чеклисту. Главы заканчиваются готовыми списками для использования на ревью. Консолидированный appendix собирает все чеклисты вместе.

### 2. Divide-and-Conquer по измерениям качества
Вместо попытки охватить всё за один проход, Carullo предлагает последовательные «проходы» по измерениям:
- Структура кода → Data structures → Design smells → Architecture → Comments → Security
- Каждый проход сфокусирован на одном аспекте

### 3. Три типа ревью
- **Informal (неформальное):** ad-hoc проверки, быстрая обратная связь
- **Walkthrough (обход):** автор «проводит» ревьюера через код, запрашивая feedback
- **Inspection (инспекция):** формальное, структурированное, с чеклистами и метриками, выполняется НЕ автором — представлено как наиболее дисциплинированная и эффективная форма

### 4. Инкрементальные улучшения
«Healthy code requires incremental improvements» — ревью должно систематически поддерживать постепенное улучшение кодовой базы, а не быть разовым мероприятием.

### 5. Роли и организационные аспекты
Чёткое разграничение: developer (готовит код, self-review, тесты), reviewer (чеклисты, дефекты, предложения), manager/modderator (процесс, метрики, поддержка культуры).

### 6. Метрики эффективности ревью
- Количество и категории дефектов
- Время ревью vs найденные дефекты
- Тренды во времени
- Для inspection-ревью — формальный сбор метрик обязателен

### 7. Security embedded into review
Глава 10 специально посвящена встраиванию проверок безопасности в процесс ревью: input validation, authentication, secrets management, логирование.

### 8. Human Factors
Глава 3 выделена под психологические и социальные аспекты: как давать feedback, разрешать конфликты, строить позитивную культуру ревью.

## Process Design подход

Carullo предлагает следующий процессный дизайн:

### Фаза 1: Определение scope и типа ревью
- PR-level peer review (небольшое изменение) → informal/walkthrough
- Scheduled inspection (систематическое) → checklist-driven, формальное

### Фаза 2: Назначение ролей
- **Author:** готовит код, контекст, self-check, тесты
- **Reviewer(s):** проходит по чеклистам, находит дефекты, предлагает улучшения
- **Moderator/Manager:** следит за процессом, собирает метрики

### Фаза 3: Подготовка материалов
- Requirements/user story (для проверки «From Scratch»)
- Design diagrams/architecture notes
- Результаты тестов, performance data

### Фаза 4: Выполнение ревью (divide-and-conquer)
- Несколько проходов по коду, каждый — по одному измерению:
  - Структура → Данные → Дизайн → Архитектура → Комментарии → Безопасность
- Использование chapter-end checklists как prompts

### Фаза 5: Логирование находок и метрик
- Для inspection reviews: формальный лог дефектов
- Сбор метрик: количество/тип проблем, время ревью, тренды

### Фаза 6: Follow-up
- Автор исправляет issues
- Опциональное re-review для критических элементов
- Метрики используются для итеративного улучшения чеклистов и процесса

### Интеграция с CI/CD (глава 10)
- Встраивание автоматических проверок (линтеры, анализаторы) в pipeline
- Ручное ревью фокусируется на том, что автоматика не может проверить
- Измерение влияния ревью со временем

## Отличия от других книг

### vs. "Best Kept Secrets of Peer Code Review" (Cohen/SmartBear)
| Аспект | Carullo | Cohen |
|--------|---------|-------|
| Фокус | **Что** проверять в коде | **Как** организовать процесс |
| Уровень | Микро/средний: классы, методы, архитектура | Процессный/командный: размер, время, throughput |
| Подход | Инженерные практики, чистота кода | Эмпирические данные, кейс-стади (Cisco) |
| Метрики | Дефекты по категориям | LOC/час, дефекты/kLOC, время сессии |
| Сильные стороны | Чеклисты, связь ревью с clean code | 200 LOC/review, 400 LOC/hr, 60 min/session |

Cohen — лучше для **процесса**, Carullo — лучше для **содержания ревью**. Они комплементарны.

### vs. "What to Look for in a Code Review" (Trisha Gee / JetBrains)
- Gee фокусируется на практических паттернах в Java-экосистеме, с конкретными примерами
- Carullo более абстрактна, language-agnostic, покрывает шире, но менее глубока

### vs. "Software Engineering at Google" (раздел Code Review)
- Google-подход: акцент на читаемость (readability), культуру, тулинг
- Carullo: акцент на структурированные чеклисты по измерениям
- Google — более зрелый процессный опыт, Carullo — более методический и учебный

### Уникальные черты Carullo
1. **Чеклист-драйвен методология** как каркас всей книги
2. **Трёхчастная структура** (Fundamentals → What to Look For → Adopting) с явным организационным блоком
3. **Security как отдельная глава** внутри ревью-процесса (редкость для книг по code review)
4. **Акцент на divide-and-conquer** как стратегию борьбы с когнитивной перегрузкой ревьюера

## Критика и ограничения

### 1. Технические неточности
Критический Amazon-обзор (2★) указывает на ошибки:
- Путаница с «premature optimization»: в книге якобы есть пункт «Are premature optimizations in place?» — что противоречит общепринятому пониманию, что premature optimization вредна
- Некоторые главы (concurrency, data structures) выдают недостаточное понимание темы автором
- «Highly opinionated and sometimes incorrect or misleading recommendations»

### 2. Излишняя жёсткость (rigidity)
- Чеклист-подход может поощрять dogmatic reviews, противоречащие гибкой природе эффективного ревью
- Здоровое ревью требует «it depends» и trade-off анализа, а не бинарных «хорошо/плохо»

### 3. Filler-главы
- Главы по concurrency, parallelism, data structures слабо привязаны к практике ревью
- Выглядят как generic CS-материал, а не специализированное руководство по ревью

### 4. Неглубокое покрытие
- 196 страниц на 11 глав = ~18 стр./глава, что вынуждает к surface-level treatment
- Каждая глава скорее обзор, чем глубокое погружение

## Выводы для ускорения ревью

### Что стоит применить

1. **Чеклист-драйвен подход (с осторожностью)**
   - Создать краткие чеклисты по измерениям (5–10 пунктов)
   - Использовать как prompts, а не как жёсткие правила
   - Адаптировать под конкретный домен, стек и риск-профиль

2. **Divide-and-Conquer как стратегия борьбы с когнитивной перегрузкой**
   - Один проход — один фокус (структура, потом безопасность, потом тесты)
   - Снижает решение «с чего начать» для ревьюера
   - Ускоряет ревью за счёт уменьшения переключений контекста

3. **Трёхчастная таксономия ревью**
   - Informal для мелких изменений (<50 строк)
   - Walkthrough для средних, требующих обсуждения
   - Inspection для критических/архитектурных изменений
   - **Важно:** использовать правильный тип ревью для правильного размера изменения = экономия времени

4. **Ролевая ясность**
   - Author делает self-review и готовит контекст → сокращает циклы обратной связи
   - Reviewer фокусируется на содержательных проблемах, а не на форматировании
   - Manager защищает время на ревью и отслеживает метрики

5. **Security by default в ревью**
   - Встроенные проверки безопасности в ревью-процесс экономят время на отдельных security audits
   - Глава 10 даёт каркас для security checks

### Что не стоит применять бездумно

1. **Не относиться к чеклистам как к догме** — они отправная точка, не замена judgement
2. **Не использовать filler-главы (concurrency, data structures) как reliable reference** — лучше привлечь специализированные источники
3. **Не поощрять over-rigid reviewing style** — «it depends» должно быть допустимым ответом

### Рекомендуемая комбинация с другими источниками
- **Process:** Cohen «Best Kept Secrets of Peer Code Review» (200 LOC/review, 400 LOC/hr, 60 min sessions)
- **Content depth:** Trisha Gee / JetBrains guide, Google Engineering Practices
- **Metrics:** SmartBear/SEMAT данные по defect density
- **Culture:** Google «Software Engineering at Google» глава о code review

### Итоговая оценка для задачи ускорения ревью
Книга Carullo полезна как **структурный каркас** для построения системы ревью «с нуля» в команде без устоявшихся практик. Для зрелых команд, уже делающих ревью, основные инсайты — это divide-and-conquer стратегия, трёхчастная таксономия типов ревью и security-embeded checks. Однако книгу стоит комбинировать с более авторитетными источниками по отдельным темам (concurrency, data structures) и с процессно-ориентированными работами (Cohen), чтобы компенсировать её ограничения по глубине и точности.
