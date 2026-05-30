# Ресурсы по Code Review Best Practices

Собрано 2026-05-30. Все ссылки проверены через web search.

---

## 📚 Книги

### Специализированные по Code Review

1. **Looks Good to Me: Constructive Code Reviews** — Adrienne Braganza Tacke (Manning, 2025)
   - Самая современная книга по code review как командной практике
   - Темы: роли, командные соглашения, автоматизация, AI в review, pair/mob programming
   - Шаблоны, чеклисты, emergency playbooks
   - 🔗 https://www.manning.com/books/looks-good-to-me

2. **Implementing Effective Code Reviews** — Giuliana Carullo (Apress, 2020)
   - Построение и поддержка процессов code review
   - Фокус на process design, а не только на коде
   - 🔗 https://www.amazon.com/Implementing-Effective-Code-Reviews-Maintain/dp/1484261615

3. **Code Review Book** — Dr. Michaela Greiler (forthcoming)
   - От ведущего исследователя code review (ex-Microsoft)
   - Code review для collaboration, mentoring и code quality
   - 🔗 https://www.michaelagreiler.com/code-review-book/

### Смежные (software engineering, культура, когнитивистика)

4. **Software Engineering at Google** — Titus Winters, Tom Manshreck, Hyrum Wright
   - Детальный разбор code review, testing, code health и культуры в Google
   - Оригинальные гайдлайны: https://google.github.io/eng-practices/review/

5. **A Philosophy of Software Design** — John Ousterhout
   - Снижение cognitive load, дизайн для читаемости
   - Ключевая идея: «complexity is what makes code hard to review»

6. **The Programmer's Brain** — Felienne Hermans
   - Когнитивная наука для программистов
   - Как мозг читает код → как писать review-friendly код

7. **Accelerate** — Nicole Forsgren, Jez Humble, Gene Kim
   - Эмпирические данные: быстрые review → высокая производительность команд

8. **Team Topologies** — Matthew Skelton, Manuel Pais
   - Структуры команд и interaction modes → как организовать review-потоки

---

## 🔬 Академические исследования

1. **Modern Code Review: A Case Study at Google** (ICSE 2018)
   - 4 цели review: Education, Maintaining Norms, Gatekeeping, Accident Prevention
   - Лёгкий процесс: один reviewer, маленькие CLs, быстрые итерации
   - 🔗 https://research.google/pubs/modern-code-review-a-case-study-at-google/

2. **AI-Assisted Assessment of Coding Practices in Modern Code Review** (arXiv, 2024)
   - AI для оценки практик кодирования в процессе review
   - 🔗 https://arxiv.org/html/2405.13565v1

3. **AI-Assisted Assessment of Coding Practices in Industrial Code Review** (Google Research)
   - Применение AI в индустриальном code review
   - 🔗 https://research.google/pubs/ai-assisted-assessment-of-coding-practices-in-industrial-code-review/

4. **Code Review Effectiveness & Productivity** (arXiv, 2024)
   - Text embeddings + review-process features для предсказания review-активности
   - Hot-spot file reordering: +23% review comments
   - Время отклика: медиана 15-64 часа
   - 🔗 https://arxiv.org/html/2404.10703v2

5. **The Psychology of Software Teams** — Dr. Cat Hicks (CRC Press, forthcoming)
   - Исследования code review anxiety, AI Skill Threat
   - Экспериментально подтверждённые интервенции
   - 🔗 https://redmonk.com/blog/2025/03/03/psychology-technical-innovation-and-why-we-need-science-with-dr-cat-hicks/

---

## 📋 Industry Guides & Best Practices

### Google Engineering Practices (официальные)

6. **Google Code Review Guidelines**
   - Стандарт: «CL должен улучшать общее code health системы»
   - Нет «идеального» кода, только «лучше»
   - 🔗 https://google.github.io/eng-practices/review/reviewer/standard.html
   - 🔗 https://google.github.io/eng-practices/review/

7. **BSSw Summary: Google Guidance on Code Review**
   - Максимум 1 бизнес-день на ответ
   - Маленькие CLs, design review перед line-by-line
   - «Clean up later» — путь к деградации кодовой базы
   - 🔗 https://bssw.io/items/google-guidance-on-code-review

### SmartBear

8. **11 Best Practices for Peer Code Review** (whitepaper + study)
   - Cisco study: <200-400 LOC за раз, <300-500 LOC/час
   - Сессии ≤60-90 минут
   - Checklists, annotations, metrics, blame-free культура
   - 🔗 https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/

9. **SmartBear Code Review Guide**
   - Полный гайд по процессу review
   - 🔗 https://smartbear.com/learn/code-review/guide-to-code-review-process/

### Michaela Greiler

10. **Code Review Best Practices** — Dr. Michaela Greiler
    - Исследовательский блог с практическими рекомендациями
    - 🔗 https://www.michaelagreiler.com/code-review-best-practices/

---

## 🤖 AI & Code Review (2024-2025)

### Статьи и гайды

11. **Code Review in the Age of AI** — Addyo (Substack)
    - PR Contract: What/Why, Proof, Risk+AI Role, Review Focus
    - «AI = high-speed intern» — предлагает, но человек отвечает
    - 🔗 https://addyo.substack.com/p/code-review-in-the-age-of-ai

12. **Code Review as Human Alignment in the Era of LLMs** — Edward Z. Yang
    - Human review как alignment, а не linting
    - Фокус на intent, architecture, security, alignment
    - 🔗 https://blog.ezyang.com/2025/12/code-review-as-human-alignment-in-the-era-of-llms/

13. **5 Best Practices for Reviewing AI-Generated Code** — BrightSec
    - Treat AI output as untrusted
    - Slow down on AI-written sections
    - Конкретные вопросы для проверки AI-кода
    - 🔗 https://brightsec.com/blog/5-best-practices-for-reviewing-and-approving-ai-generated-code/

14. **AI Code Review Automation Guide 2025** — Digital Applied
    - Обзор автоматизации code review с AI
    - 🔗 https://www.digitalapplied.com/blog/ai-code-review-automation-guide-2025

15. **10 Best Practices for Code Review to Ship Faster in 2025** — JustBeepIt
    - Small PRs, fast turnaround, clear criteria, automation
    - 🔗 https://www.justbeepit.com/post/10-best-practices-for-code-review-to-ship-faster-in-2025

16. **12 Best Practices to Use AI in Coding in 2025** — Questera
    - Multi-model review, structured AI review questions
    - 🔗 https://www.questera.ai/blogs/12-best-practices-to-use-ai-in-coding-in-2025

### Исследования AI + Code Quality

17. **Coding on Copilot: 2023 Data Suggests Downward Pressure on Code Quality** — GitClear
    - 153M строк, 3400+ репозиториев (2020-2023)
    - Churn вырос с ~3-4% до 5.5%, projection → 7%+
    - Больше copy/paste, меньше refactoring
    - Корреляция Copilot adoption ↔ churn: r ≈ 0.98
    - 🔗 https://www.gitclear.com/coding_on_copilot_data_shows_ais_downward_pressure_on_code_quality

18. **AI Copilot Code Quality 2025** — GitClear (follow-up)
    - 211M строк (2020-2024): Google, Microsoft, Meta
    - 8× рост duplicate code blocks (5+ lines)
    - Refactoring: 25% → <10% changed lines
    - Copy/paste: 8.3% → 12.3%
    - 🔗 https://www.gitclear.com/ai_assistant_code_quality_2025_research

19. **Why AI Will Never Replace Human Code Review** — Reddit r/programming
    - Обсуждение границ AI в code review
    - 🔗 https://www.reddit.com/r/programming/comments/1je6zti/why_ai_will_never_replace_human_code_review/

20. **AI-Powered Code Reviews 2025: Key LLM Trends** — Medium/API4AI
    - Тренды LLM в code review
    - 🔗 https://medium.com/@API4AI/ai-powered-code-reviews-2025-key-llm-trends-shaping-software-development-eac78e51ee59

### Сравнение AI-инструментов для Code Review

21. **AI Code Review Tools 2025** — LogRocket
    - Qodo (#1), Traycer (#2), CodeRabbit, Copilot PRs
    - 🔗 https://blog.logrocket.com/ai-code-review-tools-2025/

22. **2025 AI Code Review Buyer's Guide** — LinearB
    - Сравнение Copilot, CodeRabbit и др.
    - 🔗 https://linearb.io/resources/2025-ai-code-review-buyers-guide

23. **State of AI Code Review Tools 2025** — DevTools Academy
    - Обзор рынка AI review-инструментов
    - 🔗 https://www.devtoolsacademy.com/blog/state-of-ai-code-review-tools-2025/

---

## 🎓 Курсы и воркшопы

24. **Dr. Michaela Greiler — Code Review Workshops**
    - Живые воркшопы для команд
    - Процессы, метрики, чеклисты, снижение bottleneck'ов
    - 🔗 https://www.michaelagreiler.com/workshops/

25. **JetBrains Academy / Hyperskill**
    - Project-based, feedback-driven курсы
    - 🔗 https://blog.jetbrains.com/education/2025/12/18/best-programming-courses-in-2025-new-and-favorite-picks-on-jetbrains-academy/

---

## 🎬 Конференционные доклады и видео

26. **Mastering the Code Review Process** — Pete Muldoon (CppCon 2025)
    - Процессный взгляд: размер изменений, что и когда ревьювить
    - 🔗 https://www.youtube.com/watch?v=6a3CNRMssQE

27. **Effective Code Reviews with Conventional Comments**
    - Фреймворк для actionable review-комментариев
    - 🔗 https://www.youtube.com/watch?v=7oIs4kNH65Y

28. **How to do code review like a pro**
    - Small PRs, review templates, приоритизация блокеров
    - 🔗 https://www.youtube.com/watch?v=JBrbE5l4ePA

29. **Code Review Best Practices**
    - Основы: цели, фокус ревьюера, автоматизация
    - 🔗 https://www.youtube.com/watch?v=a9_0UUUNt-Y

30. **Back to Basics: How To Improve C++ Code Reviews**
    - C++ специфика, но идеи универсальны
    - 🔗 https://www.youtube.com/watch?v=mMrIwY1n74g

31. **Code Reviews: A Constructive Approach** — Adrienne Braganza (CFE Dev)
    - Soft skills, коммуникация, командные соглашения
    - 🔗 https://www.youtube.com/watch?v=3NdTNJyuWbA

32. **The Art of Awesome Code Reviews** — Dr. Michaela Greiler (TechLead Journal)
    - Культурные и психологические аспекты
    - 🔗 https://techleadjournal.dev/episodes/189/

---

## 🧠 Психология и культура Code Review

33. **Code Reviews That Don't Kill Team Morale** — Refactix
    - Мораль, культура, конструктивная обратная связь
    - 🔗 https://refactix.com/development-practices-leadership/code-reviews-team-morale-constructive/

34. **Developer Productivity with Dr. Nicole Forsgren** — Pragmatic Engineer
    - DevEx, психологическая безопасность, friction в процессах
    - 🔗 https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole

35. **A Straightforward Guide to Improving Developer Experience** — Swarmia
    - Feedback loops, shared ownership, снижение когнитивной нагрузки
    - 🔗 https://www.swarmia.com/blog/developer-experience-what-why-how/

36. **Best Coding Bootcamps 2025** — Career Karma / Course Report / SwitchUp
    - Программы с акцентом на peer review, PR workflows
    - 🔗 https://careerkarma.com/rankings/best-coding-bootcamps/

---

## 🛠 AI Code Review Tools (упомянутые)

| Инструмент | Лучшее применение | Интеграция |
|---|---|---|
| **Qodo (Codium)** | Самый глубокий анализ, безопасность | VS Code, JetBrains, GitHub/GitLab |
| **Traycer** | Structured feedback, Cursor-friendly | VS Code, Cursor, Windsurf |
| **CodeRabbit** | «Поставил и забыл», авто-фиксы | GitHub/GitLab App |
| **GitHub Copilot PRs** | Нативная интеграция, базовый уровень | GitHub |
| **Cursor + Claude** | Интерактивный pre-PR review | Cursor IDE |
| **Sweep AI** | Генерация тестов, покрытие | GitHub |

---

## 📊 Ключевые метрики из исследований

| Метрика | Рекомендация | Источник |
|---|---|---|
| Размер review | <200-400 LOC за раз | SmartBear (Cisco study) |
| Скорость review | <300-500 LOC/час | SmartBear |
| Длительность сессии | ≤60-90 минут | SmartBear |
| Время ответа | ≤1 бизнес-день | Google |
| Покрытие тестами (AI-код) | ≥70% | Addyo/современная практика |
| Churn (AI-эра) | 5.5% (2023), projection 7%+ | GitClear |

---

## 🏷️ Теги для поиска

`code review` `AI code review` `LLM code review` `peer review` `pull request` `code quality` `developer experience` `DevEx` `psychological safety` `continuous improvement` `static analysis` `automated review`
