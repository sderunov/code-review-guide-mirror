# GitClear — AI's Impact on Code Quality

## Источник

- **URL:** https://www.gitclear.com/coding_on_copilot_data_shows_ais_downward_pressure_on_code_quality
- **PDF (полный текст):** https://gwern.net/doc/ai/nn/transformer/gpt/codex/2024-harding.pdf
- **Тип:** Empirical Research (industry study)
- **Авторы:** William (Bill) Harding, Matthew Kloster (GitClear / Alloy.dev)
- **Дата публикации:** Январь 2024 (оригинальный отчёт); Февраль 2025 (обновлённый отчёт с данными 2024)
- **Название:** "Coding on Copilot: 2023 Data Suggests Downward Pressure on Code Quality" (incl. 2024 projections)

### Сопутствующие публикации GitClear

- **2025 Research:** https://www.gitclear.com/ai_assistant_code_quality_2025_research — "AI Copilot Code Quality: 2025 Data Suggests 4x Growth in Code Clones"

---

## Методология

### Размер выборки

| Параметр | Отчёт 2024 (2020–2023) | Отчёт 2025 (2020–2024) |
|----------|------------------------|------------------------|
| Изменённых строк кода | **153 млн** | **211 млн** |
| Репозиториев | ~3 400 | не уточнено (Google, Microsoft, Meta, enterprise C-Corps) |
| Период | Январь 2020 – Декабрь 2023 | Январь 2020 – Декабрь 2024 |
| Горизонт данных | 4 года | 5 лет |

Оба исследования заявляют, что это **крупнейшая известная база структурированных данных об изменениях кода**, использованная для оценки качества кода.

### Метрики

GitClear классифицирует каждое изменение в коде на **7 операций (Diff Delta)**:

1. **Added** — полностью новые строки (коррелирует с созданием новых фич)
2. **Deleted** — удалённые строки (коррелирует с очисткой кодовой базы)
3. **Updated** — изменённые существующие строки
4. **Moved** — существующие строки, перенесённые в другие файлы/функции (коррелирует с рефакторингом и DRY)
5. **Copy/pasted** — строки, дублированные внутри одного коммита
6. **Find/replaced** — строковые замены
7. **Churn** — строки, откаченные или существенно изменённые в течение **2 недель** после авторства

Дополнительные метрики:
- **Duplicated blocks** — блоки ≥5 строк, уже существующие где-то в репозитории (межфайловое дублирование)
- **Code provenance (code age)** — время между написанием строки и её последующим изменением/удалением

---

## Ключевые находки (с цифрами)

### 1. Code Churn (код, откатываемый/переписываемый в течение 2 недель)

| Год | Churn (отчёт 2024) | Churn (отчёт 2025) | New-code churn (2025 report) |
|-----|---------------------|---------------------|------------------------------|
| 2020 | 4.0% | 3.1% | 5.5% |
| 2021 | ~3–4% (pre-AI baseline) | — | — |
| 2022 | ~3–4% | — | — |
| 2023 | **5.5%** (+39.2% YoY) | — | — |
| 2024 | **7.1% (projection)** | **5.7%** overall | **7.9%** of newly added lines |

> **Churn должен был удвоиться к 2024 относительно pre-AI baseline 2021 года.**
> В реальности: рост с 3.1% (2020) до 5.7%/7.9% (2024) — почти удвоение/утроение.

### 2. Code Operations Distribution (отчёт 2024, данные 2023)

| Операция | Доля в 2023 | Изменение 2022→2023 |
|----------|-------------|---------------------|
| Added | **42.3%** | +3.1 pp |
| Updated | 21.1% | — |
| Moved (refactoring) | **5.5%** | **−17.3%** (relative) |
| Copy/pasted | **16.9%** | **+11.3 pp** |
| Find/replaced | 10.5% | — |
| Churn | 5.5% | +39.2% (relative) |

### 3. Copy/Paste vs Moved (отчёт 2025, данные 2020–2024)

| Год | Added | Copy/pasted | Moved (refactored) |
|-----|-------|-------------|-------------------|
| 2020 | 39% | 8.3% | **24.1%** |
| 2021 | — | — | **~25%** |
| 2024 | **46%** | **12.3%** (+48% rel) | **9.5%** (−61% от 2020) |

> **2024 — первый год в истории, когда copy/pasted строки превысили moved строки.**
> Доля moved строк: 25% (2021) → <10% (2024), падение на 44% YoY.

### 4. Duplicated Code Blocks (≥5 строк, межфайловое)

| Год | Коммитов с дубликатами |
|-----|------------------------|
| 2022 | **~0.5%** |
| 2024 | **~6.66%** |

> **Восьмикратный рост (8×)** частоты появления дублированных блоков кода в 2024.

### 5. Code Age / Provenance (возраст изменяемого кода)

| Метрика | 2020 | 2024 |
|---------|------|------|
| Код старше 1 месяца среди изменённого | **30%** | **20%** (−33%) |
| Код, изменённый <2 недель после написания | baseline | **+10% jump** |

> Разработчики тратят меньше времени на рефакторинг legacy-кода и больше — на исправление недавнего "mistake code".

### 6. AI Adoption Rates (контекст)

| Год | Copilot prevalence |
|-----|-------------------|
| 2021 | 0% |
| 2022 | 5–10% |
| 2023 | ~30% |
| 2024 | 63% (Stack Overflow survey) + 14% планируют |

---

## Тренды (2020 → 2024)

### Негативные тренды (все статистически значимы)

| Тренд | Направление | Масштаб |
|-------|------------|---------|
| **Churn rate** | ↑ рост | 3.1% → 5.7%/7.9% (1.8×–2.6×) |
| **Added code** | ↑ рост | 39% → 46% (+7 pp) |
| **Copy/pasted code** | ↑ рост | 8.3% → 12.3% (+48%) |
| **Duplicated blocks** | ↑↑ взрывной рост | 0.5% → 6.66% (8×) |
| **Refactoring (moved)** | ↓↓ обвал | 24% → 9.5% (−61%) |
| **Legacy code revisions** | ↓ спад | 30% → 20% (−33%) |
| **Short-term fixes** | ↑ рост | +10% jump |

### Структурный сдвиг

- Код 2023–2024 напоминает работу **«itinerant contributor»** (временного контрактора), незнакомого с кодовой базой
- Принцип DRY систематически нарушается
- Копипаст впервые в истории превысил рефакторинг
- Код пишется быстрее (GitHub: +55%), но требует больше переделок

---

## Корреляции

### 1. Copilot Adoption ↔ Code Churn

- **Pearson r ≈ 0.98** между распространённостью Copilot и ростом churn
- Copilot prevalence: 0% (2021) → 5–10% (2022) → ~30% (2023)
- Churn: 3–4% (2021) → 5.5% (2023) → 7.1% projected (2024)

> Почти идеальная линейная корреляция. Однако это корреляция, не обязательно причинность.

### 2. AI Adoption ↔ Delivery Stability (Google DORA 2024)

- **−7.2% delivery stability** на каждые **+25% AI adoption**
- Рост defect rate при увеличении использования AI
- Контринтуитивный результат: AI воспринимается как ускоритель, но снижает стабильность

### 3. Cloned Code ↔ Defects

- Исследование 2023 года: **57.1% co-changed cloned code** был связан с багами
- Cloned code linked to **15–50% more defects** (исторические исследования)

### 4. Механизм (гипотеза GitClear)

1. AI-ассистенты **предвзяты к добавлению нового кода**, а не к рефакторингу
2. Модели оптимизируют **вероятность принятия** (acceptance rate), а не здоровье кодовой базы
3. Разработчики тратят **10× больше времени на чтение**, чем на написание кода, но AI ускоряет только написание
4. AI предлагает **«one-keystroke temptation»** — скопировать существующий код вместо его реиспользования

---

## Ограничения исследования

### Методологические

1. **Корреляция ≠ причинность.** Рост churn и дублирования совпал по времени с распространением Copilot, но также с:
   - Массовыми tech layoffs (2022–2024) — меньше senior-разработчиков, больше давления на оставшихся
   - Удалённой работой и async-коммуникацией
   - Ускорением release-циклов
   - Общим снижением практик code review в некоторых организациях

2. **Состав выборки.** Репозитории не раскрыты полностью. Известно участие Google, Microsoft, Meta, enterprise C-Corps, но нет полного списка. Возможна selection bias.

3. **Нет прямого тегирования AI-generated code.** GitClear не знает, какие строки написаны AI, а какие — человеком. Методология опирается на **корреляцию во времени**: 2021 = pre-AI baseline, 2022 = early adoption, 2023 = mainstream, 2024 = majority.

4. **Copy/paste измеряется только внутри одного коммита.** Реальный объём дублирования может быть значительно выше (GitClear признаёт это ограничение).

5. **Метрики GitClear-специфичны.** Diff Delta — proprietary-классификация операций над кодом. Другие инструменты (например, CodeScene, SonarQube) могут давать иные результаты.

### Интерпретационные

6. **"More code" не всегда плохо.** Рост добавленного кода может означать ускорение разработки новых фич, что бизнес может считать net-positive.

7. **2024-данные — один год.** Тренд на 1–2 года может быть шумом. Нужны данные за 2025+.

8. **Смешение с LLM-прогрессом.** Модели 2025 года (Claude 4, GPT-4.1, Gemini) значительно качественнее моделей 2023 (GPT-3.5, ранний Copilot). Тренд может измениться.

---

## Выводы для практики ревью

### Критические сигналы при code review AI-ассистированного кода

На основе находок GitClear, ревьюеру следует обращать особое внимание на:

1. **Дублирование (Copy/Paste Detection)**
   - Искать блоки кода ≥5 строк, уже присутствующие в репозитории
   - Проверять: можно ли reuse вместо clone?
   - Спрашивать: "Почему не вынесено в общую функцию/компонент?"

2. **Churn Risk (предсказание переделок)**
   - Код, добавленный "с колёс" без тестов, с высокой вероятностью будет переписан в течение 2 недель
   - Требовать тесты для AI-generated кода *до* approve
   - Особое внимание к коду, который "работает, но непонятно как"

3. **Refactoring Gate (Gate Check)**
   - При approval: проверить, не требует ли новый код рефакторинга существующего
   - Если AI добавил код, дублирующий существующую функциональность — блокировать до консолидации
   - Внедрить метрику moved/added ratio на уровне репозитория

4. **Code Age Awareness**
   - Если разработчик постоянно правит код, написанный <2 недель назад — это red flag
   - Тренд: меньше времени на legacy refactoring → больше technical debt

5. **DRY Enforcement**
   - AI-assisted code систематически нарушает DRY
   - На уровне команды: выделять явное время на рефакторинг и консолидацию дублированного кода
   - Внедрить линтеры/анализаторы на duplicate detection в CI

### Рекомендации для Tech Leads

- **Мерить не скорость написания, а maintainability.**
- **Мониторить churn rate, moved/added ratio, duplicate block frequency** ежемесячно/ежеквартально.
- **Выделять budget на дедупликацию и рефакторинг** — иначе AI-generated код накапливает tech debt.
- **Code review для AI-кода должно быть строже**, не мягче (вопреки интуиции "AI же написал").
- **Обучать команду:** AI — accelerator, но качество требует человеческого oversight.

---

## Ключевые цитаты

> "We find a significant uptick in churn code, and a concerning decrease in code reuse."

> "Code churn -- the percentage of lines that are reverted or updated less than two weeks after being authored -- is projected to double in 2024 compared to its 2021, pre-AI baseline."

> "Code generated during 2023 more resembles an itinerant contributor, prone to violate the DRY-ness of the repos visited."

> "2024 marked the first year… where the number of 'Copy/Pasted' lines exceeded the count of 'Moved' lines."

> "The proportion of code that was 'moved' (suggesting refactoring and reuse) fell below 10% in 2024, a 44% drop from the previous year."

> "The frequency of duplicated code blocks increased eightfold in 2024."

> "The Pearson correlation coefficient between Copilot adoption and churn increase is 0.98."

> "Google's DORA report: 7.2% decrease in delivery stability for every 25% increase in AI adoption."

> "Developers spend 10× more time reading code than writing it. AI accelerates only the writing."

> "AI assistants diligently accepted a far greater share of code-writing responsibility during 2024 than ever before. 63% of Professional Developers now use AI. The percentage of changed code lines associated with refactoring sunk from 25% (2021) to less than 10% (2024)."

---

## Сводная таблица: главные цифры

| Метрика | Pre-AI (2020–2021) | AI Era (2023–2024) | Изменение |
|---------|--------------------|--------------------|-----------|
| **Churn** (откат <2 нед) | 3.1–4.0% | 5.5–7.9% | **~2× рост** |
| **Added code** | 39% | 46% | +7 pp |
| **Copy/pasted** | 8.3% | 12.3–16.9% | **+48%–+100%** |
| **Moved (refactoring)** | 24–25% | <10% | **−61%** |
| **Duplicate blocks** (≥5 lines) | 0.5% of commits | 6.66% of commits | **8× рост** |
| **Legacy code revisions** (>1 mo) | 30% | 20% | −33% |
| **Delivery stability** (DORA) | baseline | −7.2% per +25% AI | ↓ |

---

*Составлено на основе оригинальных отчётов GitClear (2024, 2025), анализа Arc.dev, jonas.rs, Robb Bowley, и данных Google DORA 2024.*
