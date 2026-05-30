# Developer Productivity & DevEx — Pragmatic Engineer / Nicole Forsgren

## Источник

- **Основная статья:** [Developer productivity with Dr. Nicole Forsgren (the creator of DORA)](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole) — выпуск подкаста/интервью Pragmatic Engineer, Gergely Orosz.
- **Сопутствующая статья:** [A new way to measure developer productivity – from the creators of DORA and SPACE](https://newsletter.pragmaticengineer.com/p/developer-productivity-a-new-framework) — интервью с авторами нового DevEx-фреймворка (Abi Noda, Nicole Forsgren, Margaret-Anne Storey, Michaela Greiler).
- **Научная статья (ACM Queue):** [DevEx: What Actually Drives Productivity](https://queue.acm.org/detail.cfm?id=3595878)
- **Дата:** май 2024 (выпуск подкаста), ноябрь 2023 (статья о фреймворке)
- **Ключевые фигуры:** Nicole Forsgren (Microsoft Research, создатель DORA и SPACE), Abi Noda (CEO DX, ex-GitHub/Pull Panda), Margaret-Anne Storey (University of Victoria, соавтор SPACE), Michaela Greiler (Head of Research, DX)

---

## DevEx Framework

### Что такое Developer Experience (DevEx)

> *«Developer experience is a developer's lived experience. This can be "good" — it can also be "bad!"»* — Nicole Forsgren

DevEx — это не просто метрики, а **проживаемый опыт разработчика**: насколько легко писать код, проходить ревью, деплоить, отлаживать, онбордиться. Хороший DevEx = минимум трения (friction), блокеров и путаницы.

### Три слоя измерения (по версии нового фреймворка)

Авторы (Noda, Forsgren, Storey, Greiler) предлагают трёхслойную модель:

1. **Perceptual data (восприятие разработчиков):** опросы, самооценка — *единственный* способ понять, чувствуют ли разработчики боль.
2. **System data (телеметрия систем):** время билда, время CI, время code review, частота отказов — объективные метрики инженерных систем.
3. **Activity data (активность):** количество PR, коммитов, деплоев — поверхностные метрики, которые *легче всего misuse*.

### Почему опросы — отправная точка

Nicole Forsgren настаивает: начинать измерение DevEx нужно с опросов (surveys), потому что:

- Опросы дают **быстрые и точные данные** (быстрее, чем инструментирование и валидация system data, которая занимает 1–3 года).
- Только разработчик может сказать, **болезненный ли процесс** или гладкий.
- System data может показать *длительность* code review, но **только опрос покажет, блокирует ли ревью реально работу** или даёт качественный фидбек.
- Опросы закрывают слепые зоны: телеметрия покажет таймлайн релиза, но только инженер скажет, был ли он «painless».

### DORA → SPACE → DevEx (эволюция фреймворков)

| Фреймворк | Фокус | Ограничения |
|-----------|-------|-------------|
| **DORA** (4 метрики) | Commit → Production: deployment frequency, lead time, change failure rate, time to restore | Только часть пайплайна; не охватывает планирование, кодинг, ревью, пост-релиз |
| **SPACE** (5 измерений) | Satisfaction, Performance, Activity, Communication, Efficiency — весь цикл разработки | Широкий, но неконкретный; требует усилий для применения |
| **DevEx Framework** | Восприятие разработчика + системные метрики + опросы | Новый, требует экспертизы в psychometrics |

Ключевая цитата Forsgren: *«DORA is an instance of SPACE»*. А DevEx-фреймворк — это практический инструмент для применения идей SPACE через опросы и триангуляцию данных.

---

## Психологическая безопасность и code review

### Как психологическая безопасность связана с продуктовностью

Из эпизода напрямую:

> *«High-performing teams exhibit psychological safety, curiosity, and openness to better ways of doing things.»*

Это не просто абстракция. Психологическая безопасность напрямую влияет на code review:

- **Без психологической безопасности** разработчики избегают давать честный фидбек, боятся критиковать код старших коллег, не экспериментируют.
- **С психологической безопасностью** ревью становится конструктивным: люди открыто указывают на проблемы, предлагают альтернативы, не боятся ошибаться в PR.
- Nicole Forsgren подчёркивает, что системные данные (время ревью) не скажут вам, **качественный ли фидбек получают разработчики** — только опросы и культура это показывают.

### Code Review как индикатор здоровья команды

Прямые цитаты из эпизода о PR:

- *«Measuring the number of PRs is controversial for a good reason. Measuring any single "output" can be misused: and when devs know it is being measured, they will optimize for it.»*
- *«Don't look at PRs as an individual performance metric. Instead, use it to understand how well systems across the team and company are working. For example, what systems are getting in the way of PRs taking long to merge?»*

**Практический вывод:** Code review — не KPI разработчика, а **диагностический инструмент для системы**. Если PR висят долго — проблема не в людях, а в процессах, уведомлениях, приоритетах, количестве ревьюеров.

### AI и code review

Forsgren прямо называет code review очевидной точкой приложения AI:

> *«PR reviews: an obvious place for AI to help.»*

Но предостерегает: AI-инструменты не меняют фундаментальных принципов DevEx. DORA и SPACE остаются релевантными. AI может ускорить итерации, но культура ревью и психологическая безопасность — по-прежнему человеческие факторы.

---

## Friction и bottlenecks

### Что такое friction в терминах Forsgren

> *«A good developer experience minimises friction, blockers, and confusion.»*
> *«Delays and cognitive load from inefficient processes negatively affect developer experience.»*

Friction — это **всё, что замедляет или усложняет** доставку ценности:

- Долгие билды
- Запутанный CI/CD
- Медленное code review
- Ручные compliance-процессы
- Плохая документация
- Сложный онбординг
- Кастомная инфраструктура (чем её больше — тем хуже DevEx)

### Источники friction (из эпизода и статьи)

| Источник | Пример | Как обнаружить |
|----------|--------|----------------|
| **Системные задержки** | Code review занимает 4+ часа | System metrics + опрос: «блокирует ли вас ожидание ревью?» |
| **Когнитивная нагрузка** | Слишком большие PR, нет контекста | Опрос: «понимаете ли вы, что ревьюите?» |
| **Бюрократия** | Ручные approval-цепочки, compliance | Опрос: «какие шаги процесса кажутся вам лишними?» |
| **Плохие тулы** | Медленная IDE, глючный CI | Телеметрия + NPS инструментов |
| **Плохой онбординг** | Неделя до первого коммита | System metrics (time-to-first-PR) + опрос |

### «Dummy Pull Request» — конкретный anti-friction приём

Forsgren рекомендует **«dummy pull request» в первый день онбординга**:

> *«A "dummy pull request" early during the onboarding phase (e.g. day 1!) can significantly increase productivity.»*

Идея: новый разработчик в первый же день делает тривиальный PR (исправить опечатку в README, добавить своё имя в contributors), проходит полный цикл (ветка → коммит → PR → ревью → мерж → деплой) и сразу видит всю цепочку. Это:

- Снижает friction незнания процессов
- Даёт быструю победу (quick win)
- Показывает bottlenecks в процессе на живом (пусть и тривиальном) примере
- Сокращает time-to-productivity

### Brook's Law и onboarding

Brook's Law: *«Adding manpower to a late software project makes it later.»*

Forsgren пересматривает этот закон через призму онбординга:

- Если онбординг **медленный** (недели до первого коммита) → добавление людей в горящий проект **вредит** (Brook's Law работает).
- Если онбординг **быстрый** (дни до продуктивности) → добавление людей может **помочь**, а не навредить.

Вывод: **скорость онбординга — критический индикатор здоровья инженерной системы и уровня friction в ней.**

### Security/Compliance без friction

Forsgren подчёркивает: безопасность и комплаенс *важны*, но **автоматизация может убрать ручной friction**:

> *«Security and compliance: these are important! A secure and compliant dev process does not need to be cumbersome.»*

Применительно к code review: автоматические линтеры, security-сканеры, проверка подписанных коммитов — должны быть автоматизированы и не требовать ручных шагов от разработчика.

---

## Выводы для ускорения code review

### 1. Не измеряйте индивидуальную скорость ревью

PR — это системный сигнал, а не персональный KPI. Измеряйте, **почему PR висят**, а не **кто медленно ревьюит**. Ищите системные блокеры: нехватка ревьюеров, отсутствие уведомлений, слишком большие диффы.

### 2. Добавьте perceptual data к системным метрикам

Время code review (system metric) ничего не говорит о качестве. Добавьте опрос:
- *«Чувствуете ли вы, что ревью блокирует вашу работу?»*
- *«Получаете ли вы полезный фидбек в ревью?»*
- *«Понимаете ли вы, *почему* вас попросили что-то изменить?»*

Расхождение между телеметрией и опросами — самый ценный сигнал. По словам Forsgren: *«In cases where there are discrepancies, survey data is correct more often than not.»*

### 3. Психологическая безопасность — фундамент качественного ревью

Без неё ревью становится либо агрессивным (страх критики), либо бесполезным (страх обидеть). Команды должны:
- Поощрять curiosity и openness («а почему ты выбрал этот подход?», а не «это неправильно»)
- Не наказывать за ошибки, найденные на ревью
- Рассматривать ревью как обучение, а не как экзамен

### 4. Используйте AI для рутинной части ревью

Forsgren прямо называет PR reviews «очевидным местом для AI». Автоматизируйте:
- Проверку стиля и форматирования
- Поиск очевидных багов и антипаттернов
- Проверку покрытия тестами
- Security-сканирование

Человек остаётся для: архитектурных решений, дизайна, контекстных judgement calls.

### 5. Dummy PR и быстрый onboarding снижают friction ревью

Если каждый новый разработчик в первый день делает PR:
- Он сразу понимает процесс ревью
- Команда видит, где процесс буксует
- Ревьюеры тренируются на тривиальных диффах
- Time-to-first-productive-PR сокращается

### 6. Constraint-based подход к ревью

Вместо попыток «улучшить всё» — найдите самое узкое место. Forsgren предлагает три способа:
- **Алгоритмически** (анализ данных)
- **Value stream mapping** (картирование потока)
- **«Спросить, на что люди больше всего ругаются»** — т.е. DevEx-опрос

Применительно к ревью: если разработчики ругаются на долгое ожидание — решайте именно это, а не оптимизируйте шаблон PR-описания.

### 7. Звёздочка метрик вместо одной метрики

> *«A constellation of metrics is better than a single metric for a holistic view.»*

Для code review это означает отслеживать **набор** метрик одновременно:
- Время от открытия PR до первого ревью
- Время от первого ревью до мержа
- Количество циклов ревью (revisions)
- Размер PR (строки изменений)
- Результаты опросов (удовлетворённость процессом, качество фидбека)
- Доля PR с AI-ассистенцией vs без

---

## Ключевые цитаты Forsgren (прямая речь)

> *«Measuring any single 'output' can be misused: and when devs know it is being measured, they will optimize for it.»*

> *«Don't look at PRs as an individual performance metric. Instead, use it to understand how well systems across the team and company are working.»*

> *«In order to improve the performance of your systems most effectively, you should take a constraints-based approach... asking what people are swearing at most often.»*

> *«You can't really improve software delivery or productivity if you fail to take a user-centric view of your system. In software engineering, your users are your developers.»*

> *«Google has an exceptional developer experience because they invest in it and don't tolerate friction.»*

> *«PR reviews: an obvious place for AI to help.»*

> *«High-performing teams exhibit psychological safety, curiosity, and openness to better ways of doing things.»*
