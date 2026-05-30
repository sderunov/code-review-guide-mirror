# Метрики Code Review и Continuous Improvement — Синтез

> **Дата синтеза:** 2026-05-30
> **Назначение:** Полный практический гайд по метрикам code review и циклу улучшений. Включает реальные цифры из исследований, конкретные команды для измерения, шаблоны dashboard и ретроспективы.

---

## Источники

| # | Источник | Тип | Что дал для метрик |
|---|----------|-----|--------------------|
| 1 | **Google Engineering Practices** | Industry Guide | Стандарт ревью, принцип «улучшает, а не идеально», LGTM with Comments, метки Nit/Optional/FYI |
| 2 | **Google ICSE 2018** | Academic Research (9M CLs) | TTM <4ч, медиана 24 строки, 1 ревьюер, 80% ≤1 итерации, 4 цели ревью, breakdowns |
| 3 | **SmartBear / Cisco Study** | Industry Research | 200-400 LOC за раз, ≤500 LOC/час, ≤60 мин сессия, чек-листы, аннотации, Ego Effect |
| 4 | **Michaela Greiler** | Research Blog + Workshop | 3 главные проблемы ревью, stacked PRs, give-one-take-one, bias awareness, чек-листы |
| 5 | **GitClear 2024-2025** | Empirical Research (211M LOC) | Churn 3.1%→5.7%, duplicate blocks 8×, moved/added ratio обвал, AI-качество кода |
| 6 | **Software Engineering at Google (O'Reilly)** | Book Chapter | Critique, Tricorder, GwsQ, Readability, OWNERS, метрики процесса, presubmits |
| 7 | **LinearB 2025 AI Buyer's Guide** | Benchmark Report | S/N ratio, 16 типов багов, statefulness, auto-withdraw, risk-based tiers, elite benchmark |
| 8 | **Pragmatic Engineer / Nicole Forsgren** | Interview + ACM Queue | DevEx Framework, психологическая безопасность, friction, constellation метрик, опросы |

---

## Зачем измерять (и чем это опасно)

### Аргументы за

> *«What gets measured gets improved.» — SmartBear*

| Аргумент | Источник |
|----------|----------|
| **Доказательство улучшений.** Без baseline нельзя сказать, стало ли лучше. | SmartBear #5 |
| **Выявление bottleneck-ов.** Метрики показывают, *где* процесс буксует — не *кто* виноват. | Forsgren, DevEx Framework |
| **Объективность.** Данные важнее мнений: «Technical facts and data overrule opinions.» | Google Eng Practices |
| **Раннее обнаружение проблем.** Рост churn или duplicate blocks — сигнал до того, как tech debt станет критическим. | GitClear |
| **Приоритизация инвестиций.** Метрики показывают, куда направить автоматизацию и AI-инструменты. | LinearB, Greiler |
| **Культура continuous improvement.** Регулярный взгляд на метрики на ретро создаёт привычку улучшать процесс. | All sources |

### Ловушки (что НЕ измерять, как не навредить)

> *«Measuring any single 'output' can be misused: and when devs know it is being measured, they will optimize for it.» — Nicole Forsgren*

**Кардинальные правила:**

| ❌ НЕ ДЕЛАТЬ | ✅ ДЕЛАТЬ ВМЕСТО |
|--------------|-------------------|
| **Измерять людей.** TTM разработчика ≠ продуктивность. Defect density ≠ качество разработчика. | Измерять **процесс**, а не людей. Никаких персональных KPI на основе ревью-метрик. |
| **Использовать метрики в performance review.** Разработчики начнут играть с системой (дробить PR искусственно, избегать сложного кода). | Результаты ревью никогда не должны влиять на компенсацию, повышение, увольнение. |
| **Гнаться за одной метрикой.** Например: «маленькие PR любой ценой» → искусственное дробление. | Использовать **constellation метрик** — смотреть на набор, а не на одну. |
| **Наказывать за найденные баги.** Дефект на ревью — успех процесса, не провал автора. | Поощрять культуру: «каждый баг на ревью — баг, не попавший к пользователю.» |
| **Оптимизировать скорость в ущерб качеству.** Быстрое ревью без вдумчивости — самообман. | Помнить: SmartBear: ≤500 LOC/час; Google: не прерывать flow ради ревью. |
| **Игнорировать perceptual data.** Системные метрики не скажут, *качественный* ли фидбек. | Добавлять опросы разработчиков. Расхождение телеметрия↔опрос — самый ценный сигнал. |

---

## Ключевые метрики

### 1. Time-to-Merge (TTM) — главная метрика

**Определение:** Время от открытия PR до merge (или до закрытия без merge).

**Почему главная:** Агрегирует всё — скорость ревью, размер PR, количество циклов, коммуникацию. Если TTM растёт — где-то в цепочке проблема.

#### Целевые значения

| Уровень | TTM | Источник |
|---------|-----|----------|
| 🟢 **Отлично (Google-level)** | **<4 часа** | Google ICSE 2018: медиана <4ч, 70% за 24ч |
| 🟡 **Хорошо** | **4–24 часа** | Большинство команд вне FAANG; Greiler: «within one business day» |
| 🟠 **Приемлемо** | **24–48 часов** | Для распределённых команд с разными часовыми поясами |
| 🔴 **Проблема** | **>48 часов** | Требует немедленного анализа bottleneck |

**Контекстные факторы:**
- TTM 4 часа при медианном PR 24 строки (Google) ≠ TTM 4 часа при медианном PR 500 строк
- Всегда смотреть на TTM **вместе с PR Size** — это контекстный множитель

#### Как измерять

```bash
# GitHub CLI: медианное TTM за последние 30 дней
gh pr list --state merged --search "merged:>$(date -d '30 days ago' +%Y-%m-%d)" \
  --limit 1000 --json createdAt,mergedAt \
  --jq '[.[] | (.mergedAt | fromdateiso8601) - (.createdAt | fromdateiso8601)] | sort | .[length/2 | floor]/3600'

# GitHub CLI: среднее TTM
gh pr list --state merged --search "merged:>$(date -d '30 days ago' +%Y-%m-%d)" \
  --limit 1000 --json createdAt,mergedAt \
  --jq '[.[] | (.mergedAt | fromdateiso8601) - (.createdAt | fromdateiso8601)] | add/length/3600'

# Azure DevOps CLI: TTM за последние 30 дней
az repos pr list --status completed --top 500 \
  --query "[?closedDate > '$(date -d '30 days ago' -I)'] | \
  [].{created:creationDate, merged:closedDate}" \
  -o tsv | awk '{...}'
```

```python
# Python-скрипт для GitHub API — медианный TTM с перцентилями
import requests, statistics, os
from datetime import datetime, timedelta

TOKEN = os.environ["GITHUB_TOKEN"]
REPO = "owner/repo"
headers = {"Authorization": f"token {TOKEN}", "Accept": "application/vnd.github+json"}
cutoff = (datetime.utcnow() - timedelta(days=30)).isoformat() + "Z"

prs = []
page = 1
while True:
    resp = requests.get(
        f"https://api.github.com/repos/{REPO}/pulls",
        params={"state": "closed", "sort": "updated", "direction": "desc",
                "per_page": 100, "page": page},
        headers=headers
    )
    batch = resp.json()
    if not batch: break
    for pr in batch:
        if pr["merged_at"]:
            ttm = (datetime.fromisoformat(pr["merged_at"].replace("Z","+00:00"))
                   - datetime.fromisoformat(pr["created_at"].replace("Z","+00:00"))).total_seconds() / 3600
            prs.append(ttm)
    page += 1

prs.sort()
print(f"Count: {len(prs)}")
print(f"P50 (median): {statistics.median(prs):.1f}h")
print(f"P75: {prs[int(len(prs)*0.75)]:.1f}h")
print(f"P90: {prs[int(len(prs)*0.90)]:.1f}h")
print(f"Mean: {sum(prs)/len(prs):.1f}h")
```

---

### 2. PR Size

**Определение:** Количество изменённых строк (lines changed: additions + deletions) в PR.

**Почему критично:** Самый сильный предиктор скорости и качества ревью. Все исследования сходятся: качество фидбека обратно пропорционально размеру changeset.

#### Целевые значения

| Размер | Действие | Источник |
|--------|----------|----------|
| 🟢 **<100 строк** | ✅ Идеально. Google-медиана: **24 строки.** | Google ICSE 2018 |
| 🟢 **100–200 строк** | ✅ Хорошо. «100 lines is usually a reasonable size.» | Google Eng Practices |
| 🟡 **200–400 строк** | ⚠️ Приемлемо, но верхняя граница. SmartBear: 70-90% defect yield. | SmartBear, Greiler |
| 🟠 **400–600 строк** | ⚠️ Следить. SmartBear: резкое падение эффективности после 400. | SmartBear |
| 🔴 **>600 строк** | ❌ Требуется разбиение. «1000 lines is usually too large.» | Google Eng Practices |

**Важно:** Размер измеряется не только в LOC, но и в количестве файлов:
- 200 строк в 1 файле — легче ревьюить, чем 200 строк в 20 файлах
- >90% Google-изменений затрагивают <10 файлов
- >35% Google-изменений — только 1 файл

#### Как измерять

```bash
# GitHub CLI: медианный размер PR за 30 дней
gh pr list --state merged --search "merged:>$(date -d '30 days ago' +%Y-%m-%d)" \
  --limit 500 --json number --jq '.[].number' | while read num; do
  gh pr view "$num" --json additions,deletions --jq '[.additions, .deletions] | add'
done | sort -n | awk '{all[NR]=$1} END{print "Median:", all[int(NR/2)], "lines"}'

# Через GitHub API (точнее): additions + deletions для каждого PR
gh api "repos/OWNER/REPO/pulls?state=closed&sort=updated&per_page=100" \
  --jq '.[] | select(.merged_at != null) | .additions + .deletions' | sort -n | \
  awk '{a[NR]=$1} END{print "P50:", a[int(NR/2)], "P75:", a[int(NR*0.75)], "P90:", a[int(NR*0.90)]}'
```

```python
# Python: распределение PR по размерам
import requests, os
from collections import Counter

TOKEN = os.environ["GITHUB_TOKEN"]
REPO = "owner/repo"
headers = {"Authorization": f"token {TOKEN}"}

sizes = []
for page in range(1, 6):
    resp = requests.get(
        f"https://api.github.com/repos/{REPO}/pulls",
        params={"state": "closed", "per_page": 100, "page": page},
        headers=headers
    )
    for pr in resp.json():
        if pr.get("merged_at"):
            sizes.append(pr["additions"] + pr["deletions"])

buckets = Counter()
for s in sizes:
    if s <= 100: buckets["≤100"] += 1
    elif s <= 200: buckets["101-200"] += 1
    elif s <= 400: buckets["201-400"] += 1
    elif s <= 600: buckets["401-600"] += 1
    else: buckets[">600"] += 1

for bucket in ["≤100","101-200","201-400","401-600",">600"]:
    pct = buckets[bucket] / len(sizes) * 100 if sizes else 0
    bar = "█" * int(pct / 2)
    print(f"{bucket:>10}: {buckets[bucket]:4d} ({pct:5.1f}%) {bar}")
```

---

### 3. Review Cycles (Rounds / Iterations)

**Определение:** Количество раундов правок автора до получения approval и merge.

**Почему важно:** Отражает качество кода «с первого раза» и качество коммуникации.

#### Целевые значения

| Циклы | Значение | Источник |
|-------|----------|----------|
| 🟢 **0–1** | ✅ Автор сразу сдал хороший код. Google: >80% CL требуют ≤1 итерации. | Google ICSE 2018 |
| 🟡 **2** | ⚠️ Нормально для сложных изменений с обсуждением архитектуры. | Greiler |
| 🔴 **3+** | ❌ Проблема в коммуникации, непонимании требований или качестве кода. | All sources |

**Контекст:**
- 0 циклов — не всегда идеал. Иногда 2 цикла с содержательным обсуждением лучше, чем LGTM без ревью.
- Растущее число циклов на больших PR — ожидаемо. Ещё одна причина делать PR маленькими.

#### Как измерять

```bash
# GitHub: приблизительная оценка через timeline events
gh api "repos/OWNER/REPO/pulls/123" \
  --jq '[.comments + .review_comments] | length'

# Для точного подсчёта нужен анализ review events (approved, changes_requested, commented)
gh api "repos/OWNER/REPO/pulls/123/reviews" \
  --jq '[.[] | select(.state == "CHANGES_REQUESTED")] | length'
```

---

### 4. First Response Time

**Определение:** Время от открытия PR до первого человеческого комментария/ревью.

**Почему важно:** Психологический якорь. Google: «It is the response time that we are concerned with, as opposed to how long it takes a CL to get through the whole review.» Быстрые ответы снимают фрустрацию разработчиков, даже если весь процесс занимает время.

#### Целевые значения

| Уровень | First Response | Источник |
|---------|---------------|----------|
| 🟢 **Отлично** | **<1 час** (рабочее время). Google-медиана для маленьких CL. | Google ICSE 2018 |
| 🟡 **Хорошо** | **<4 часа** (рабочее время). | Google Eng Practices |
| 🟠 **Приемлемо** | **В течение 1 рабочего дня.** «One business day — максимальное время.» | Google Eng Practices |
| 🔴 **Проблема** | **>24 часов.** | Greiler: долгое ожидание — проблема №1 для авторов |

**Важно:** First response ≠ full review. Ответ «посмотрю завтра утром» уже считается — он снимает неопределённость.

#### Как измерять

```bash
# GitHub: время до первого review
gh api "repos/OWNER/REPO/pulls/123/reviews" \
  --jq '[.[] | .submitted_at] | sort | .[0]'

# Сравнить с created_at PR:
gh pr view 123 --json createdAt --jq '.createdAt'
```

---

### 5. Defect Escape Rate

**Определение:** % багов, обнаруженных **после** merge (в staging/production), от общего числа найденных багов.

```
Defect Escape Rate = Баги после merge / (Баги на ревью + Баги после merge)
```

**Почему важно:** Показывает эффективность code review как gate. Если баги уходят в production — ревью не выполняет свою функцию предотвращения ошибок.

#### Целевые значения

| Уровень | Escape Rate | Трактовка |
|---------|-------------|-----------|
| 🟢 | **<10%** | Ревью отлично ловит баги |
| 🟡 | **10–20%** | Приемлемо, но есть куда улучшать |
| 🔴 | **>20%** | Ревью-процесс не справляется |

**Оговорка:** Не все баги можно найти на ревью — некоторые проявляются только под production-нагрузкой. Метрика должна использоваться как тренд, а не как абсолют.

---

### 6. PR Abandonment Rate

**Определение:** Доля PR, закрытых без merge, от всех закрытых PR.

**Целевое значение:** **<5%.** Высокий процент означает, что разработчики сдаются после негативного опыта ревью — серьёзный культурный red flag.

```bash
# GitHub: abandonment rate за 30 дней
gh pr list --state closed --search "closed:>$(date -d '30 days ago' +%Y-%m-%d)" \
  --limit 500 --json number,mergedAt --jq \
  '[.[] | select(.mergedAt == null)] | length as $abandoned | 
   [.[] | length] as $total | 
   {abandoned: $abandoned, total: $total, rate: ($abandoned / $total * 100)}'
```

---

## Целевые значения (здоровые ranges)

### Сводная таблица с источниками

| Метрика | 🟢 Отлично | 🟡 Хорошо/Приемлемо | 🔴 Проблема | Источник |
|---------|-----------|-------------------|-------------|----------|
| **TTM (медиана)** | <4 ч | 4–24 ч | >48 ч | Google ICSE 2018 |
| **PR Size (медиана, LOC)** | <100 | 100–400 | >600 (требует разбиения) | Google EP, SmartBear, Greiler |
| **Review Cycles** | 0–1 | 2 | 3+ | Google ICSE 2018 |
| **First Response** | <1 ч | <4 ч / 1 рабочий день | >24 ч | Google EP, Google ICSE |
| **Defect Escape Rate** | <10% | 10–20% | >20% | Industry standard |
| **Abandonment Rate** | <2% | 2–5% | >5% | Industry standard |
| **PRs/разработчик/неделя** | 3–5 | 2–3 | <1 (блокировка) | Google ICSE, LinearB |
| **Ревью/разработчик/неделя** | 4–6 | 2–4 | <1 (bottleneck) | Google ICSE |
| **Часов на ревью/неделя** | 2–3 ч | 3–5 ч | >6 ч (перегрузка) | Google ICSE |
| **Ревьюеров на PR** | 1 | 2 | >4 (bystander effect) | Google ICSE, Greiler |
| **Скорость инспекции (LOC/ч)** | ≤300 | 300–500 | >500 (падение качества) | SmartBear |
| **Длительность сессии** | ≤30 мин | 30–60 мин | >60 мин подряд | SmartBear |

---

## Как измерять (инструменты)

### GitHub CLI + GitHub API

**Плюсы:** Бесплатно, встроено, скриптуемо.
**Минусы:** Требует написания скриптов, нет исторических дашбордов.

```bash
# Быстрый снимок метрик для репозитория
#!/bin/bash
# save as: metrics-snapshot.sh
REPO="owner/repo"
DAYS=30
SINCE=$(date -d "$DAYS days ago" +%Y-%m-%d)

echo "=== Code Review Metrics: $REPO (last $DAYS days) ==="

# TTM
echo -n "TTM (median hours): "
gh pr list --repo "$REPO" --state merged \
  --search "merged:>$SINCE" --limit 500 \
  --json createdAt,mergedAt \
  --jq '[.[] | (.mergedAt | fromdateiso8601) - (.createdAt | fromdateiso8601)] | sort | .[length/2 | floor]/3600 | floor'

# PR Count
echo -n "PRs merged: "
gh pr list --repo "$REPO" --state merged --search "merged:>$SINCE" --limit 1000 --json number --jq 'length'

# PR Size (median)
echo -n "PR Size median (lines): "
gh pr list --repo "$REPO" --state merged --search "merged:>$SINCE" --limit 500 \
  --json number --jq '.[].number' | while read n; do
  gh pr view "$n" --repo "$REPO" --json additions,deletions --jq '.additions + .deletions'
done | sort -n | awk '{a[NR]=$1} END{print a[int(NR/2)]}'

# Abandoned
echo -n "Abandonment rate: "
gh pr list --repo "$REPO" --state closed --search "closed:>$SINCE" --limit 500 \
  --json mergedAt --jq '[.[] | select(.mergedAt == null)] | length as $a | [.[]] | length as $t | ($a / $t * 100 * 100 | round / 100)'
echo "%"
```

### Azure DevOps CLI

```bash
# Установка: az extension add --name azure-devops
az devops configure --defaults organization=https://dev.azure.com/ORG project=PROJECT

# TTM (приблизительно — по completed PR)
az repos pr list --status completed --top 200 \
  --query "[?closedDate > '$(date -d '30 days ago' -I)'] | \
  length(@)" -o tsv

# Размер PR (нужен отдельный запрос на каждый PR)
for pr_id in $(az repos pr list --status completed --top 50 --query "[].pullRequestId" -o tsv); do
  # Суммарные изменения недоступны напрямую — нужен API diff
  echo "PR $pr_id"
done
```

### Сторонние инструменты

| Инструмент | Тип | Сильные стороны | Цена |
|-----------|-----|-----------------|------|
| **LinearB** | Платформа | Лучший S/N, statefulness, auto-withdraw, gitStream оркестрация | Enterprise (bundled) |
| **Swarmia** | Платформа | DORA + ревью-метрики, working agreements, автоматические Slack-напоминания | Enterprise |
| **Code Climate Velocity** | Платформа | PRサイズ, TTM, циклы, тренды; интеграция с GitHub/GitLab | От $20/seat |
| **Haystack (usehaystack.io)** | Платформа | DORA + ревью-метрики, team health, cycle time breakdown | От $15/seat |
| **Allstacks** | Платформа | Value stream intelligence, predictive alerts | Enterprise |
| **GitHub Insights** | Встроенное | Бесплатно для GitHub Enterprise, базовые тренды | Бесплатно (Enterprise) |
| **GitClear** | Специализированное | Diff Delta-метрики (churn, moved, copy/pasted), AI quality tracking | Enterprise |

### Простой dashboard на скриптах (бесплатно)

```bash
#!/bin/bash
# metrics-weekly.sh — запускать еженедельно, складывать в metrics-history/
# Генерирует Markdown-отчёт

REPO="owner/repo"
WEEK=$(date +%Y-W%V)
OUTDIR="metrics-history/$WEEK"
mkdir -p "$OUTDIR"

echo "# Code Review Metrics — Week $WEEK" > "$OUTDIR/report.md"
echo "" >> "$OUTDIR/report.md"
echo "**Repo:** $REPO" >> "$OUTDIR/report.md"
echo "**Generated:** $(date -I)" >> "$OUTDIR/report.md"
echo "" >> "$OUTDIR/report.md"

# TTM
TTM=$(gh pr list --repo "$REPO" --state merged --search "merged:>=$(date -d '7 days ago' -I)" \
  --limit 200 --json createdAt,mergedAt \
  --jq '[.[] | (.mergedAt | fromdateiso8601) - (.createdAt | fromdateiso8601)] | sort | .[length/2 | floor]/3600 | floor')
echo "| TTM (median) | ${TTM}h |" >> "$OUTDIR/report.md"

# ... добавить остальные метрики ...

echo "" >> "$OUTDIR/report.md"
echo "## Trend" >> "$OUTDIR/report.md"
# Сравнить с предыдущей неделей
```

---

## AI-специфичные метрики

По мере роста использования AI-ассистентов (63% разработчиков в 2024, Stack Overflow), нужны отдельные метрики для AI-кода. Исследование GitClear показывает значительное ухудшение качества при росте AI adoption.

### Churn Rate для AI-кода

**Определение:** % строк, откаченных или существенно изменённых в течение **2 недель** после написания, отдельно для AI-ассистированного и human-written кода.

**Почему важно:**
- GitClear: churn вырос с 3.1% (2020, pre-AI) до 5.7% (2024), для нового кода — 7.9%
- Почти идеальная корреляция с распространением Copilot: Pearson r ≈ 0.98
- Код, переписанный через 2 недели — waste: время на написание, время на ревью, время на переписывание

**Целевое значение:**
| Код | 🟢 | 🟡 | 🔴 |
|-----|----|----|-----|
| Human-written | <3% | 3–5% | >5% |
| AI-assisted | <5% | 5–7% | >7% |

**Как измерять:**

```bash
# Git log-based: найти строки, изменённые в течение 14 дней после первого появления
# Требует git blame с датами; проще через специализированные инструменты

# Быстрый скрипт: churn за последние 90 дней
git log --since="90 days ago" --format="%H" | while read hash; do
  git diff-tree --no-commit-id --numstat "$hash" | awk '{print $1+$2}'
done | awk '{s+=$1} END{print "Total churned lines:", s}'
```

**Инструменты для churn analysis:**
- **GitClear** — специализируется именно на этом, Diff Delta-классификация
- **CodeScene** — behavioural code analysis, hotspots, churn prediction
- **SonarQube** — technical debt ratio (коррелирует с churn)

### AI Code Ratio

**Определение:** Доля PR, помеченных как содержащих AI-generated код.

```
AI Code Ratio = PRs с label "ai-assisted" / Все PRs × 100
```

**Целевое значение:** Нет «хорошего» или «плохого». Это **индикатор для мониторинга**. Растущий тренд (>40%) — сигнал к пересмотру AI-policy и усилению ревью.

**Как внедрить:**
1. Ввести label `ai-assisted` / `ai-generated` в GitHub/GitLab
2. Разработчики **сами** помечают PR (доверие, не контроль)
3. Отслеживать тренд помесячно

```bash
# GitHub: доля PR с label "ai-assisted"
TOTAL=$(gh pr list --state merged --search "merged:>30days" --limit 500 --json number --jq 'length')
AI=$(gh pr list --state merged --label "ai-assisted" --search "merged:>30days" --limit 500 --json number --jq 'length')
echo "AI Code Ratio: $(echo "scale=1; $AI / $TOTAL * 100" | bc)%"
```

### Duplicate Code Tracking

**Определение:** Частота появления дублированных блоков кода (≥5 идентичных строк) в новых PR.

**Почему важно:**
- GitClear: дублированные блоки выросли в **8 раз** (0.5%→6.66% коммитов) с 2020 по 2024
- 57.1% co-changed cloned code связано с багами
- DRY — фундаментальный принцип, систематически нарушаемый AI-кодом

**Целевое значение:**
| Доля PR с дубликатами | Статус |
|----------------------|--------|
| <2% | 🟢 Здорово |
| 2–5% | 🟡 Мониторить |
| >5% | 🔴 Технический долг накапливается |

**Инструменты:**
- **jscpd** (JS Copy/Paste Detector): `npx jscpd src/ --min-lines 5 --reporters json`
- **SonarQube** — duplicated lines / duplicated blocks / duplicated lines density
- **GitClear** — межфайловое duplicate detection
- Встроить в CI: `jscpd` как шаг, блокировать PR с новыми дубликатами >N строк

```bash
# jscpd в CI (GitHub Actions)
npx jscpd src/ \
  --min-lines 5 \
  --min-tokens 50 \
  --threshold 0 \
  --reporters console \
  --exit-code 1  # фейлит при обнаружении дубликатов
```

### Refactoring Ratio (Moved/Added Ratio)

**Определение:** Отношение перемещённых/рефакторенных строк к добавленным.

```
Refactoring Ratio = Moved lines / Added lines
```

**Почему важно:**
- GitClear: moved lines упали с 24% (2020) до <10% (2024) — обвал на 61%
- 2024 — первый год, когда copy/pasted превысил moved
- Здоровый код = баланс добавления и рефакторинга. AI смещает баланс к добавлению.

**Целевое значение:**
| Refactoring Ratio | Статус |
|-------------------|--------|
| >0.20 (20%) | 🟢 Здоровый рефакторинг |
| 0.10–0.20 | 🟡 Погранично (pre-AI baseline ~24%) |
| <0.10 | 🔴 Технический долг копится |

**Как измерять:**
GitClear или CodeScene дают эту метрику из коробки. Ручной способ — анализ `git diff --diff-filter=M` vs `--diff-filter=A`, но он менее точен:

```bash
# Приблизительная оценка: moved vs added за период
MOVED=$(git log --since="30 days ago" --diff-filter=M --numstat --format="" | awk '{s+=$1+$2} END{print s}')
ADDED=$(git log --since="30 days ago" --diff-filter=A --numstat --format="" | awk '{s+=$1+$2} END{print s}')
echo "Refactoring Ratio: $(echo "scale=3; $MOVED / $ADDED" | bc)"
```

---

## Health Dashboard (шаблон)

### Недельный Dashboard (для командной ретроспективы)

```markdown
# Code Review Health Dashboard — Week 22, 2026

## Основные метрики

| Метрика | Текущее | Target | Тренд | Статус |
|---------|---------|--------|-------|--------|
| TTM (медиана) | 6.2h | <4h | ↓ с 18h | 🟡 |
| PR Size (медиана) | 180 строк | <200 | → | 🟢 |
| Review Cycles (медиана) | 1.2 | ≤1 | → | 🟢 |
| First Response (медиана) | 2.1h | <1h | ↓ с 5h | 🟡 |
| Abandonment Rate | 2% | <5% | → | 🟢 |
| Defect Escape Rate | 12% | <10% | ↓ с 18% | 🟡 |

## AI-Specific

| Метрика | Текущее | Target | Тренд | Статус |
|---------|---------|--------|-------|--------|
| AI Code Ratio | 35% | Мониторинг | ↑ с 25% | ⚠️ |
| AI Churn Rate | 6.8% | <5% | ↑ с 4.2% | 🔴 |
| Refactoring Ratio | 0.12 (12%) | >0.15 | ↓ с 0.18 | 🟡 |
| Duplicate Block Frequency | 3.2% of PRs | <2% | ↑ с 1.5% | 🟡 |

## Размер PR: распределение

```
≤100:   ████████████ 24%
101-200:██████████████████ 36%
201-400:██████████ 20%
401-600:████ 8%
>600:    ██████ 12%  ← цель: сократить до <5%
```

## TTM: распределение по дням

```
<1h:   ██████████ 20%
1-4h:  ██████████████████ 36%
4-24h: ████████████████████████ 40%
>48h:  ██ 4%
```

## Bottlenecks (на основе опроса)

| Проблема | % разработчиков | Действие |
|----------|-----------------|----------|
| «Жду ревью >4 часов» | 40% | Добавить утренний/вечерний слот ревью |
| «PR слишком большие для ревью» | 25% | Воркшоп по разбиению PR |
| «AI-код требует много переписывания» | 30% | Усилить AI-policy, добавить mandatory тесты |

## DevEx опрос (NPS / satisfaction)

- **Satisfaction с ревью-процессом:** 3.8/5 (↑ с 2.9)
- **«Блокирует ли ревью вашу работу?»** Да: 35% (↓ с 60%)
- **«Полезен ли фидбек?»** Да: 72% (↑ с 55%)

## Фокус на следующую неделю

1. Сократить TTM до <4h: внедрить fixed review slots (10:00 и 16:00)
2. Снизить AI churn: mandatory тесты для AI-assisted PR
3. Разбить PR >600 строк: на этой неделе — 3 PR
```

### Ежемесячный тренд (LATEX/CSV-friendly)

```csv
Month,TTM_median_h,PR_Size_median,Review_Cycles,First_Response_h,Abandonment_pct,AI_Ratio_pct,AI_Churn_pct,Refactor_Ratio
2026-01,18.5,320,2.1,8.2,6.2,15,4.2,0.22
2026-02,14.2,280,1.8,5.5,4.8,20,4.8,0.19
2026-03,10.1,240,1.5,3.8,3.5,25,5.5,0.16
2026-04,8.4,210,1.3,3.1,2.8,30,6.1,0.14
2026-05,6.2,180,1.2,2.1,2.0,35,6.8,0.12
```

---

## Continuous Improvement цикл

### Фаза 1: Baseline (Неделя 1–2)

**Цель:** Зафиксировать текущее состояние **без изменений.** Не пытаться улучшать — только измерять.

**Действия:**

1. **Включить сбор метрик** (см. инструменты выше):
   - TTM, PR Size, Review Cycles, First Response Time, Abandonment Rate
   - Для AI-метрик: начать с AI Code Ratio (label-based)

2. **Провести DevEx-опрос** (шаблон ниже):
   - Удовлетворённость ревью-процессом
   - Основные боли и блокеры
   - Качество фидбека

3. **Задокументировать baseline** в dashboard.

**Вывод фазы:** «До» — точка отсчёта для сравнения.

### Фаза 2: Внедрение (Неделя 3–5)

**Цель:** Применить минимально необходимые практики, дающие максимальный эффект.

**Приоритизация по impact/effort:**

| Практика | Impact | Effort | Приоритет |
|----------|--------|--------|-----------|
| PR template (описание + контекст) | 🔴 Высокий | 🟢 Низкий | **1** |
| Автоматические линтеры/форматтеры в CI | 🔴 Высокий | 🟢 Низкий | **2** |
| Чек-лист ревьюера (командный) | 🔴 Высокий | 🟢 Низкий | **3** |
| Fixed review slots (утро/вечер) | 🔴 Высокий | 🟡 Средний | **4** |
| Policy: макс 400 LOC на PR | 🔴 Высокий | 🟡 Средний | **5** |
| AI label для PR с AI-кодом | 🟡 Средний | 🟢 Низкий | **6** |
| Heads-up перед отправкой PR | 🟡 Средний | 🟢 Низкий | **7** |
| Give-one-take-one (командная норма) | 🟡 Средний | 🟡 Средний | **8** |
| Static analysis (Tricorder-style) | 🟡 Средний | 🟡 Средний | **9** |
| Duplicate detection в CI (jscpd) | 🔴 Высокий | 🟡 Средний | **10** |

**Что не внедрять в первую очередь:**
- Сложные инструменты (LinearB, Swarmia) — до тех пор, пока не отработаны практики
- Auto-approve AI review — пока не накоплена статистика и доверие
- Risk-based tiers — пока нет данных для калибровки

### Фаза 3: Анализ (Неделя 6–10)

**Цель:** Смотреть на тренды, задавать вопросы «почему», корректировать.

**Каждые 2 недели:**
- Сравнить текущие метрики с baseline
- Идентифицировать улучшившиеся и не улучшившиеся метрики
- Задать 5 why для метрик, которые не двигаются:

```
TTM не сократился → Почему?
PR всё ещё большие → Почему? Нет навыка разбиения?
PR висят без ответа → Почему? Нет выделенного времени на ревью?
```

**Расхождение телеметрия ↔ опрос — самый ценный сигнал:**
- TTM = 4 часа, но опрос говорит «ревью блокирует» → возможно, дело в качестве фидбека, а не скорости
- PR Size = 100 строк, но разработчики жалуются → возможно, много мелких PR создают noise
- По словам Forsgren: «In cases where there are discrepancies, survey data is correct more often than not.»

**Что делать при расхождении:**
1. Провести фокус-интервью с 2–3 разработчиками
2. Пересмотреть определение метрики (может, измеряется не то)
3. Скорректировать сбор данных

### Фаза 4: Continuous Improvement (Месяц 3+)

**Регулярный цикл:**

```
┌──────────────────────────────────────────────────────┐
│  КАЖДУЮ НЕДЕЛЮ: Dashboard update                      │
│  КАЖДЫЕ 2 НЕДЕЛИ: Sprint-ретро с метриками            │
│  КАЖДЫЙ МЕСЯЦ: DevEx-опрос + тренд-анализ             │
│  КАЖДЫЙ КВАРТАЛ: Пересмотр целей и AI-policy          │
└──────────────────────────────────────────────────────┘
```

**Что делать на каждом уровне:**

**Неделя:**
- Обновить dashboard
- Если TTM >24h — триггер: разобрать bottleneck
- Если PR >600 строк в очереди — предложить разбить

**2 недели (Sprint Retro):**
- Показать тренды за 2 недели
- Выбрать 1 метрику для фокуса на следующие 2 недели
- Не пытаться улучшить всё сразу — constraint-based подход Forsgren

**Месяц:**
- DevEx мини-опрос (5 вопросов, см. шаблон ниже)
- Сравнить AI vs non-AI метрики
- Обновить AI-policy если AI Code Ratio растёт

**Квартал:**
- Полный пересмотр целей
- Оценка ROI внедрённых практик
- Решение о масштабировании AI-инструментов ревью

---

## Ретроспектива ревью (шаблон)

### Ежемесячная ретроспектива Code Review (60 минут)

```
⏱ Agenda:
  5 мин  — Открытие: цель, safety check
  10 мин — Данные: что показывают метрики
  20 мин — Обсуждение: что работает / что нет
  15 мин — Решения: конкретные действия
  10 мин — Закрытие: commitments, appreciation
```

### Часть 1: Safety Check (5 мин)

**Фасилитатор говорит:**

> «Это безопасное пространство. Мы обсуждаем **процесс**, а не людей. Никакие данные из этого обсуждения не используются для оценки индивидуальной производительности. Наша цель — сделать ревью полезнее и быстрее для всех.»

**Опрос (анонимно, поднять руки или стикеры в Miro):**
- Насколько безопасно вы чувствуете себя, давая честный фидбек на ревью? (1–5)
- Чувствуете ли вы, что ваш фидбек ценят? (1–5)

### Часть 2: Данные (10 мин)

**Показать dashboard** с трендом за последние 4 недели.

**Фокус-вопросы:**
1. Что удивило в метриках?
2. Какая метрика вызывает наибольшее беспокойство?
3. Где мы видим improvement?

### Часть 3: Обсуждение (20 мин)

**Раунд 1 — Что работает (10 мин):**

```
1. Какая практика ревью принесла вам наибольшую пользу в этом месяце?
2. Какой фидбек на ревью был самым полезным для вас?
3. Что в процессе ревью стало быстрее/легче?
```

**Раунд 2 — Что болит (10 мин):**

```
1. Что в процессе ревью вас фрустрирует?
2. Где вы теряете больше всего времени при ревью?
3. Какой фидбек на ревью был бесполезным или демотивирующим?
4. Для AI-assisted PR: какие проблемы повторяются?
```

### Часть 4: Решения (15 мин)

**Выбрать 1–2 действия на следующий месяц. Критерии:**
- Конкретное, измеримое, с owner-ом и дедлайном
- Адресующее главную боль из обсуждения

**Шаблон action item:**

```
Action: [Что]
Owner:  [Кто]
Due:    [Когда]
Success: [Как узнаем, что сработало]

Пример:
Action:  Внедрить фиксированные слоты ревью (10:00-10:30 и 16:00-16:30)
Owner:   @alice (facilitator)
Due:     Понедельник следующей недели
Success: First Response Time снизится с 5ч до <2ч через 2 недели
```

### Часть 5: Закрытие (10 мин)

**Appreciation round:**
- Каждый называет одного коллегу и благодарит за конкретный полезный фидбек на ревью

**Commitment check:**
- Каждый подтверждает согласие с выбранными действиями
- Если кто-то против — обсуждается альтернатива

**Фасилитатор закрывает:**
> «Спасибо за честный разговор. Через 2 недели проверим прогресс по выбранным действиям. Метрики обновляются каждую неделю — следите за dashboard.»

---

## DevEx мини-опрос (шаблон)

Проводить **ежемесячно**. 5 вопросов, 2 минуты на заполнение. Анонимно.

```markdown
# Code Review Pulse Check — May 2026

1. Насколько вы удовлетворены процессом code review в нашей команде?
   [1] [2] [3] [4] [5]  (1 = совсем не удовлетворён, 5 = полностью)

2. Блокирует ли ожидание code review вашу работу?
   [ ] Да, регулярно (несколько раз в неделю)
   [ ] Иногда (1-2 раза в неделю)
   [ ] Редко (раз в месяц)
   [ ] Никогда

3. Насколько полезный фидбек вы получаете на ревью?
   [1] [2] [3] [4] [5]  (1 = бесполезный, 5 = очень полезный)

4. Что в процессе ревью нужно улучшить В ПЕРВУЮ ОЧЕРЕДЬ?
   [ ] Скорость ответа ревьюеров
   [ ] Качество фидбека (более содержательный)
   [ ] Размер PR (слишком большие)
   [ ] Культура общения (тон комментариев)
   [ ] Автоматизация (больше проверок до ревью)
   [ ] Другое: _______________

5. Одна вещь, которую я бы изменил(а) в процессе ревью:
   _______________________________________________
```

### Анализ результатов опроса

**Красные флаги:**
- Satisfaction <3/5 → немедленная ретроспектива
- «Блокирует регулярно» >30% → анализ bottleneck (TTM, First Response)
- «Полезность фидбека» <3/5 → тренинг по написанию комментариев
- «Культура общения» как приоритет → воркшоп по psychological safety

---

## AI-policy шаблон

Для команд, активно использующих AI-инструменты:

```markdown
# AI Code Review Policy — v1.0

## 1. Обязательная маркировка
- Каждый PR, содержащий AI-generated код должен иметь label `ai-assisted`
- Разработчик сам определяет: код написан AI полностью, частично или без AI

## 2. Повышенные требования к AI-коду
- AI-assisted PR должны включать тесты (unit/integration) до запроса ревью
- Ревью AI-кода включает проверку на:
  - [ ] Дублирование (есть ли такой же код в другом месте?)
  - [ ] DRY-нарушения (можно ли reuse вместо copy/paste?)
  - [ ] Неиспользуемые импорты и dead code
  - [ ] Избыточная сложность (AI склонен к over-engineering)

## 3. Gate checks для AI-кода
- PR с label `ai-assisted` **не может** быть auto-approved (всегда human review)
- AI-assisted PR в critical paths (auth, payments, security, PII) требует **2 approvals**

## 4. Мониторинг
- Ежемесячно: сравнение AI churn vs human churn
- Если AI churn >7% → триггер: review AI-policy, тренинг команды
- Если AI Code Ratio >50% → триггер: пересмотр баланса скорости и качества

## 5. Ответственность
- Разработчик, использующий AI, несёт ответственность за качество кода
- AI — accelerator, не замена инженерного мышления
- «AI предложил» — не оправдание для багов или нарушений DRY
```

---

## Итоговая формула

```
Измеряемый процесс = Constellation метрик (TTM + Size + Cycles + Response)
                    + DevEx опросы (perceptual data)
                    + AI-специфичные метрики (churn, duplicates, refactoring ratio)
                    + Регулярная ретроспектива (данные → обсуждение → действия)
                    + Constraint-based улучшения (фокус на главном bottleneck)
                    − Оценка людей по метрикам
                    − Оптимизация одной метрики в ущерб другим
```

**Ключевая мысль из синтеза всех источников:**

> Метрики code review — это диагностический инструмент для **системы**, а не измеритель **людей**. Хороший процесс даёт: маленькие PR, быстрые ответы, мало циклов, низкий churn, высокую удовлетворённость. Плохой процесс делает обратное. Измеряйте, обсуждайте, улучшайте — но никогда не наказывайте. Как сказано в Google: «The primary purpose of code review is to make sure that the overall code health is improving over time.» Метрики — лишь способ понять, происходит ли это на самом деле.

---

*Синтезировано из 8 источников: Google Eng Practices, Google ICSE 2018, SmartBear/Cisco, Michaela Greiler, GitClear, Software Engineering at Google (O'Reilly), LinearB 2025, Pragmatic Engineer/Nicole Forsgren. Плюс базовый гайд 07-metrics.md как отправная точка.*
