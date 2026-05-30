# Code Review in the Age of AI — Addyo

## Источник
- URL: https://addyo.substack.com/p/code-review-in-the-age-of-ai
- Тип: Статья (Substack)
- Автор: Addy Osmani (Addyo)

---

## Ключевые идеи

1. **AI не убил code review — он сделал burden of proof явным.** Теперь недостаточно просто написать код; автор обязан предоставить доказательства, что код работает: тесты, скриншоты, логи, ручная верификация.

2. **Бутылочное горлышко переместилось с написания кода на доказательство его работоспособности.** AI пишет код быстро, но верификация остаётся узким местом. «If your pull request doesn't contain evidence that it works, you're not shipping faster — you're just moving work downstream.»

3. **Два контекста — два подхода:**
   - **Соло-разработчики:** «vibe at inference speed» — доверяют AI, полагаются на тесты как backstop, быстро итерируют.
   - **Команды:** требуют человеческих глаз для контекста, compliance и разделяемого понимания системы.

4. **Тревожная статистика:**
   - 30%+ senior-разработчиков (на начало 2026) поставляют в основном AI-сгенерированный код.
   - AI делает ошибки в логике на 75% чаще, чем человек.
   - PR стали на ~18% больше по объёму.
   - Инцидентов на PR стало на ~24% больше, change failure rate вырос на ~30%.
   - ~45% AI-кода содержит уязвимости безопасности.
   - Логические ошибки — 1.75× чаще, XSS — 2.74× чаще, чем в человеческом коде.

5. **Главный принцип:** «If you haven't seen the code do the right thing yourself, it doesn't work.» AI усиливает это правило, а не отменяет его.

6. **Code review эволюционирует из построчного gatekeeping в стратегический контроль качества.** Рецензент становится редактором/архитектором: фокусируется на важном, доверяет автоматизации рутинные проверки.

---

## PR Contract

**PR Contract** — это минимальный набор доказательств, который автор обязан предоставить перед запросом ревью. Это не бюрократия, а уважение к времени ревьюера и forcing function для accountability автора.

### Структура PR Contract (4 компонента):

| Компонент | Содержание |
|-----------|-----------|
| **What/Why** | Намерение изменения в 1–2 предложениях. Что сделано и зачем. |
| **Proof it Works** | Доказательства работоспособности: пройденные тесты, manual verification steps (скриншоты, логи, результаты). |
| **Risk + AI Role** | Уровень риска изменения + пометка, какие части были AI-сгенерированы (например, high = касается payments). |
| **Review Focus** | 1–2 области, на которые ревьюеру стоит обратить особое внимание (архитектура, безопасность, подход). |

### Ключевое правило:
> «If you can't fill this out, you don't understand your own change well enough to ask someone else to approve it.»

### Дополнительные принципы:
- **Insist on proof, not promises.** «Working code» — baseline. Требовать от AI-агентов execute code или run unit tests после генерации.
- **No PR goes up without either new tests or a demo of the change working.**
- **Никакого кода, который автор не может объяснить.** «Never commit code you can't explain.»

---

## AI как High-Speed Intern

### Концепция:
AI-агент рассматривается как **высокоскоростной стажёр (high-speed intern)**:
- Может генерировать огромные объёмы кода очень быстро.
- Хорош в drafting features, написании boilerplate, генерации edge-case тестов.
- **Но проваливается на логике, безопасности и краевых случаях.**
- Нуждается в постоянном надзоре и верификации.

### Следствия:

1. **Volume problem:** AI увеличивает объём кода быстрее, чем растёт способность людей его review. Это создаёт review bottleneck.

2. **Security rule (жёсткое правило):**
   > Если код касается auth, payments, secrets или untrusted input — treat AI as a high-speed intern и требовать:
   > - Human threat model review
   > - Security tool pass (Snyk, статический/динамический анализ)
   > **Перед merge.**

3. **Knowledge transfer problem:** Если разработчик сабмитит AI-код, который он сам не до конца понимает, ломается механизм передачи знаний. On-call engineer не сможет отдебажить этот код в 2 часа ночи.

4. **Кейс OCaml maintainers:** Отклонили PR на 13,000 строк AI-кода. Код не был necessarily bad, но ни у кого не было bandwidth на ревью такого объёма. Review AI-кода «more taxing», чем человеческого кода.

5. **Incrementalism:** Разбивать вывод AI-агента на digestible commits. Маленькие, stackable PR.

6. **Accountability:** «A computer can never be held accountable. That's your job as the human in the loop.» — человеческая подпись (sign-off) не уходит, но эволюционирует.

---

## Risk-based Review

### Уровни риска и соответствующие требования:

| Уровень риска | Примеры | Требования к review |
|--------------|---------|-------------------|
| **Low** | UI-изменения, документация, форматирование | Быстрый просмотр, авто-тесты, AI review bot pass |
| **Medium** | Новая бизнес-логика, рефакторинг, API-изменения | Human review обязателен, фокус на архитектуру и подход |
| **High** | Auth, payments, secrets, untrusted input, критические системы | Human threat model review + security tool pass (Snyk etc.) + два человеческих approval |

### Принципы risk-based подхода:
- AI review tools (CodeRabbit, GitHub Copilot review, Graphite Diamond) используются для **first-pass**: отлавливают 70–80% «low-hanging fruit» (null pointer exceptions, missing test coverage, anti-patterns).
- **Человек фокусируется на том, что AI пропускает:** security holes, дублирование существующего кода, maintainability подхода, roadmap alignment, institutional context.
- **AI triages the easy stuff; humans tackle the hard stuff.**
- AI review output — advisory (как spellcheck, не как editor). Это диалог: один AI пишет, другой AI ревьюит, человек оркестрирует исправления.

### Важные нюансы:
- AI review tools требуют thoughtful configuration: настройка sensitivity levels, отключение unhelpful comment types, чёткие opt-in/opt-out политики.
- Без настройки AI review comments воспринимаются как «text noise» — generic observations без ценности.
- Правильно настроенные AI reviewers ловят 70-80% low-hanging fruit, освобождая людей для архитектуры и бизнес-логики.

---

## Testing Standards

### Для AI-сгенерированного кода:

1. **Coverage gate: >70%** как минимальный барьер. AI может и должен использоваться для генерации тестов, повышающих покрытие.

2. **AI-generated tests:** AI surprisingly good at designing sophisticated end-to-end tests. Генерирует edge-case тесты, о которых разработчик мог не подумать.

3. **Language-independent, data-driven tests:** Для соло-разработчиков это game-changer. Comprehensive data-driven tests позволяют AI-агенту build (or fix) implementations на любом языке, верифицируя на ходу.

4. **Workflow для соло:**
   ```
   spec.md (AI drafts → human approves) → write → test → fix (loop)
   ```
   AI идёт по циклу, пока тесты не пройдут.

5. **Automated testing loops:** Использовать AI для генерации и запуска тестов, enforcing coverage как gate перед merge.

6. **Multi-model reviews:** Прогонять код через разные LLM (например, Claude для генерации, security-focused модель для аудита), чтобы ловить biases и пропущенные уязвимости.

7. **Инструменты верификации (полный стек):**
   - Ad-hoc LLM checks: вставить диффы в Claude/Gemini/GPT для быстрых bug/style scans.
   - IDE интеграции: Cursor, Claude Code, Gemini CLI.
   - PR bots: GitHub Copilot review, кастомные агенты + Snyk для безопасности.
   - Automated testing loops: AI генерирует и запускает тесты.

8. **Manual testing не исчезает:** даже соло-разработчики должны запускать приложение, кликать через UI, использовать фичу сами. При high stakes — читать больше кода, добавлять extra checks.

9. **«Fix ugly code when you see it»** — не давать messy коду накапливаться, даже при высокой скорости.

---

## Практические рекомендации

### Для соло-разработчиков:
1. **Сначала построй систему верификации, потом разгоняй скорость.** Без тестов perceived speed gains vanish.
2. **Спецификация перед кодом:** Начинай проекты с spec.md, который AI drafts, а ты approve.
3. **Цикл: write → test → fix.** Повторять, пока все тесты не пройдут.
4. **Data-driven tests** вместо language-specific — для максимальной гибкости.
5. **Ручная верификация конечного продукта:** запусти, покликай, проверь.
6. **Commit early and often:** маленькие самодостаточные изменения с понятными сообщениями.

### Для команд:
1. **Enforce incremental development:** Разбивай AI-вывод на digestible commits и stackable PR. Маленькие PR review-ятся быстрее и качественнее.
2. **PR Contract обязательно:** what/why, proof, risk+AI role, review focus.
3. **Human sign-off никуда не уходит.** Эволюционирует в фокус на том, что AI пропускает.
4. **AI как first-pass reviewer, не final arbiter.** AI review — advisory.
5. **Фокус human review:** security holes, дублирование кода, maintainability, roadmap alignment, institutional context.
6. **Security non-negotiable:** high-risk код → human threat model review + security tool pass.
7. **Настрой AI review tools:** тюнинг sensitivity, отключение шума, opt-in/opt-out.
8. **«Never commit code you can't explain.»** — автор должен понимать и уметь объяснить свой код.
9. **Accountability:** человек отвечает за то, что AI delivered.

### Универсальные правила:
1. **«Proof over vibes»** — доказательства работы, а не ощущения.
2. **AI-код = helpful draft** — относиться как к черновику, который нужно верифицировать.
3. **«Trust but verify»** — доверяй AI, но проверяй.
4. **Человек всегда ultimate responsible** за код, который попадает в production.

---

## Выводы для ускорения ревью

### Что конкретно применить:

1. **Внедрить PR Contract:**
   - Шаблон из 4 компонентов обязателен для каждого PR.
   - Автоматически отсекает непродуманные изменения.
   - Экономит время ревьюера: не надо догадываться о намерениях автора.

2. **Risk-based triage:**
   - Классифицировать каждый PR по уровню риска (low/medium/high).
   - Low-risk: быстрый просмотр + авто-тесты, может проходить быстрее.
   - High-risk: mandatory security review, два approval.
   - Это устраняет «one-size-fits-all» подход и ускоряет low-risk изменения.

3. **AI как first-pass filter:**
   - Настроить AI review bot (CodeRabbit, Copilot review, etc.) для автоматического first-pass.
   - AI ловит 70-80% мелочей, человек смотрит только на существенное.
   - Требует thoughtful configuration: отключить noisy checks, настроить sensitivity.

4. **Enforce small, stackable PRs:**
   - Даже если AI может сделать giant change за раз — разбивать на маленькие коммиты.
   - Маленькие PR → быстрее review → меньше bottleneck → быстрее merge.

5. **Testing gate:**
   - Coverage >70% как обязательное условие merge.
   - AI генерирует тесты, включая edge cases.
   - «No PR without tests or working demo» — жёсткое правило.

6. **Security pipeline:**
   - High-risk код автоматически прогоняется через Snyk/статический анализ.
   - Human threat model review для auth/payments/secrets/untrusted input.

7. **Accountability culture:**
   - Автор отвечает за понимание и объяснение кода.
   - Никакого «я не знаю, AI написал».
   - Код должен быть proven to work — скриншоты, логи, результаты.

### Главный сдвиг мышления:
> **Bottleneck moved from writing code to proving it works.**

Ускорение ревью — это не про то, как быстрее читать код. Это про то, как:
- Заставить автора предоставить доказательства до ревью (PR Contract).
- Делегировать рутину AI (first-pass review).
- Фокусировать человека только на высокорисковых и контекстных аспектах.
- Держать изменения маленькими и проверяемыми.

---

*Анализ подготовлен: 2026-05-30*
*На основе статьи Addy Osmani «Code Review in the Age of AI» (Substack, 2026)*
