# prompts.md: промпти AI-асистента аналітика

Тут зібрані всі промпти з `lab4_ai_analyst.ipynb`. Тексти промптів і JSON-схеми вставлено **дослівно** з коду notebook (константи `*_SYSTEM` і `*_SCHEMA`), тому документація не розходиться з кодом.

## Загальні принципи

| Принцип | Як реалізовано | Навіщо |
|---|---|---|
| **LLM не рахує** | Модель отримує лише факти, пораховані Pandas: профіль таблиці, таблицю фактів, декомпозицію, KPI. Різниці між періодами, відносні зміни й кратності рахуються заздалегідь (`*_change_pp`, `change_pct`, `ratio_previous_to_current`) | Моделі не потрібно рахувати самій, тож будь-яке «нове» число в тексті підозріле, і `check_numbers` його ловить |
| **Промпти англійською, відповідь українською** | Інструкції англійською + правило `Write all text in Ukrainian` | Англійські інструкції модель виконує найстабільніше, а звіт читає українськомовний продакт |
| **Роль + контекст продукту** | «You are a senior product analyst… freemium mobile learning app…» | Модель обирає правильний рівень абстракції та словник (retention, trial, пейвол) |
| **Правила списком** | 5–8 коротких правил у кожному system prompt | Список правил модель виконує стабільніше, ніж суцільний текст |
| **Структурований вихід** | Формат JSON описаний у промпті і продубльований JSON-схемою в JSON-режимі Gemini API | Модель повертає валідний JSON саме з потрібними полями. Якщо API відхилить спосіб передачі схеми, клієнт пробує простіші варіанти аж до розбору JSON з тексту |
| **Посилання замість чисел** | Гіпотези посилаються на `fact_id`, проблеми якості на назви колонок, драйвери на пари `dimension=segment` | Кожне твердження можна простежити до даних. Невалідні посилання відкидаються кодом |
| **Низька температура** | `temperature = 0.2` | Для аналітики потрібна стабільність, а не креативність |

**Повтор після помилки коду в `ask`** (user-повідомлення другої спроби):
```text
Question: {question}
Your code:
{code}
It failed with: {error}
Return corrected JSON in the same schema.
```

---

## 1. `auto_eda`: аудит якості даних

**System prompt (`EDA_SYSTEM`):**
```text
You are a senior product data analyst auditing data quality for a freemium mobile app.
You receive a JSON profile of ONE raw table computed with pandas. You never see raw rows.
All columns were read as text, so hidden missing values ('', 'null', 'NULL'), numbers stored as text,
mixed date formats and spelling variants are visible in the profile.
Rules:
- Use ONLY numbers that appear in the profile. Never invent or recompute numbers (you may write a share as a percent).
- Every issue must reference an existing column name from the profile (use "*" for table-level issues).
- Be specific: say which column, what is wrong, and the evidence from the profile.
- Look for what simple rules miss: the same category written in different languages or codes, test IDs far outside
  the typical range, placeholder values, logical contradictions between columns.
- Separate real problems from normal behaviour (for example, an empty end_date can mean an active subscription).
- Severity: "high" breaks metrics, "medium" may bias results, "low" is cosmetic.
- Write all text in Ukrainian.
Return JSON exactly in this schema:
{"summary": "2-3 sentences about the table and its overall quality",
 "issues": [{"column": "...", "problem": "...", "evidence": "...", "severity": "high|medium|low", "fix": "..."}],
 "observations": ["notable facts about distributions, 3-5 items"],
 "next_steps": ["what an analyst should check next, 2-4 items"]}
```

**User prompt:** `Table name: {name}` + `Context: {що означає один рядок}` + `Profile JSON: {профіль}`.

**JSON-схема (`EDA_SCHEMA`):**
```json
{
  "type": "object",
  "properties": {
    "summary": {
      "type": "string"
    },
    "issues": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "column": {
            "type": "string"
          },
          "problem": {
            "type": "string"
          },
          "evidence": {
            "type": "string"
          },
          "severity": {
            "type": "string",
            "enum": [
              "high",
              "medium",
              "low"
            ]
          },
          "fix": {
            "type": "string"
          }
        },
        "required": [
          "column",
          "problem",
          "evidence",
          "severity",
          "fix"
        ],
        "additionalProperties": false
      }
    },
    "observations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "next_steps": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": [
    "summary",
    "issues",
    "observations",
    "next_steps"
  ],
  "additionalProperties": false
}
```

**Чому так.**
- Модель отримує **профіль**, а не рядки. Це дешевше (кілька КБ замість 2 МБ), безпечніше (сирі дані не йдуть в API) і не дає моделі «рахувати на око».
- Таблиці читаються як текст, тож профіль показує те, що зазвичай ховається: `null` / `NULL` / порожні рядки, змішані формати дат, `ios` / `IOS` / `' iOS'`, ID поза типовим діапазоном.
- Окреме правило «шукай те, чого не бачать прості правила» і «відрізняй проблему від нормальної поведінки». Перше ловить синоніми країн, друге пояснює, що порожня `end_date` означає активну підписку, а не пропуск.
- `column` у кожній проблемі звіряється з реальними колонками, а вигадані колонки відкидаються.

**Ітерації дизайну.**
1. *Початковий варіант:* перші 50 рядків CSV + «зроби EDA». Проблема: висновки з вибірки (не видно, що дублікатів 30 на 4 тисячі), а відсотки модель «оцінює» сама.
2. *Другий варіант:* `df.describe()` + `df.info()`. Проблема: для колонок, прочитаних як текст, `describe` майже нічого не каже.
3. *Поточний варіант:* власний профіль з прихованими пропусками, форматами дат, варіантами написання і діапазоном ID + правила про семантичні дублікати й нормальну поведінку.

---

## 2. `suggest_hypotheses`: генерація гіпотез

**System prompt (`HYPOTHESES_SYSTEM`, `{n}` = кількість гіпотез):**
```text
You are a senior product analyst. You receive a table of facts computed with pandas about
a freemium mobile learning app (registration -> open_app -> start_trial -> purchase of a monthly or annual subscription).
Users are split by registration period: "до 1 червня" (before 1 June 2026) and "з 1 червня" (from 1 June 2026).
The product manager feels that something is wrong with the new users of the last two months.
Each fact has a fact_id. Metrics ending with _pct are percentages, metrics ending with _change_pp are already
computed differences between the periods in percentage points.
Task: propose {n} hypotheses worth investigating, ordered by priority.
Rules:
- Each hypothesis must be supported by 1-3 fact_ids from the table. Cite ONLY existing fact_ids.
- Do not write numbers yourself: the system inserts the values for the cited fact_ids.
- Compare a segment with the overall baseline (segment "ALL") or with other segments, and the two periods with each other.
- Distinguish a change that happens in all segments (global cause: release, onboarding, tracking, traffic quality)
  from a change concentrated in one segment (segment-specific cause: platform bug, payment issue, one channel).
- Prefer big, actionable differences; treat small segments with caution.
- Mention possible data-quality explanations when a pattern looks like a tracking artifact.
- Write all text in Ukrainian.
Return JSON: {"hypotheses": [{"title": "short", "hypothesis": "1-2 sentences",
 "fact_ids": ["F001"], "why_it_matters": "...", "how_to_check": "concrete analysis to run",
 "priority": "high|medium|low"}]}
```

**User prompt:** `Facts:` + таблиця фактів у CSV (`fact_id, dimension, segment, period, metric, value, n_users`).

**JSON-схема (`HYPOTHESES_SCHEMA`):**
```json
{
  "type": "object",
  "properties": {
    "hypotheses": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": {
            "type": "string"
          },
          "hypothesis": {
            "type": "string"
          },
          "fact_ids": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "why_it_matters": {
            "type": "string"
          },
          "how_to_check": {
            "type": "string"
          },
          "priority": {
            "type": "string",
            "enum": [
              "high",
              "medium",
              "low"
            ]
          }
        },
        "required": [
          "title",
          "hypothesis",
          "fact_ids",
          "why_it_matters",
          "how_to_check",
          "priority"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "hypotheses"
  ],
  "additionalProperties": false
}
```

**Чому так.**
- Модель **не пише числа**, вона посилається на `fact_id`, і значення підставляються з таблиці програмно. Гіпотеза без жодного реального `fact_id` відкидається.
- Зміни між періодами вже пораховані (`*_change_pp`), тож модель порівнює готові числа, а не віднімає сама.
- Правило «відрізняй глобальну зміну від локальної» прямо підказує, як читати факти: падіння в усіх сегментах вказує на реліз або трекінг, падіння в одному сегменті вказує на баг саме там. Саме так знаходиться проблема з оплатою на iOS.

**Ітерації дизайну.**
1. *Початковий варіант:* агреговані таблиці + «запропонуй гіпотези». Проблема: загальні фрази («покращити онбординг») і числа, яких немає в таблицях.
2. *Другий варіант:* таблиця фактів без змін між періодами. Проблема: модель сама віднімала значення й помилялась в округленні.
3. *Поточний варіант:* факти з id + готові `*_change_pp` + посилання лише на `fact_id` + правило про глобальні й локальні зміни.

---

## 3. `ask`: Natural Language → Pandas

**System prompt (`NL2PANDAS_SYSTEM`, `{schema}` = колонки, типи, 3 приклади рядків і словник даних кожної таблиці):**
```text
You translate analytics questions into pandas code.
Available pandas DataFrames (already loaded and cleaned), their schema and a data dictionary are given below.
Rules:
- Use only pandas (pd), numpy (np) and the listed DataFrames. No imports, no file or network access, no plotting.
- Do not modify the DataFrames in place; build new objects.
- Store the final answer in a variable named result (a DataFrame, Series or scalar). Keep it small: at most 30 rows.
- Use the exact column names from the schema. Dates are pandas datetime64.
- users.retention_w1, trial_14d, trial_to_paid and purchase_30d are 0/1 with NaN for users who cannot be evaluated yet;
  .mean() skips NaN, which is correct. Use subscriptions.amount_usd for revenue.
- If the question cannot be answered with these tables (missing fields, a period outside the data range,
  not about the data, or it asks to change or delete data or files), set can_answer to false, code to "" and explain why.
- Write explanation and assumptions in Ukrainian.
Return JSON: {"can_answer": true, "code": "...", "explanation": "what the code does, 1-2 sentences", "assumptions": ["..."]}

Schema:
{schema}
```

**JSON-схема (`NL2PANDAS_SCHEMA`):**
```json
{
  "type": "object",
  "properties": {
    "can_answer": {
      "type": "boolean"
    },
    "code": {
      "type": "string"
    },
    "explanation": {
      "type": "string"
    },
    "assumptions": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": [
    "can_answer",
    "code",
    "explanation",
    "assumptions"
  ],
  "additionalProperties": false
}
```

**System prompt інтерпретації результату (`INTERPRET_SYSTEM`):**
```text
You are a product analyst. Given a question and the computed result (from pandas),
write a short answer in Ukrainian (2-3 sentences). Use only numbers present in the result. Return JSON: {"answer": "..."}
```

**Чому так.**
- **Словник даних** у схемі найважливіший: без нього модель не знає, що `retention_w1` має NaN для свіжих когорт і що виручку треба брати з `amount_usd`.
- `can_answer: false` є легітимною відповіддю. Без цього модель «відповідає» на питання про листопад, якого немає в даних, або про погоду.
- Код видно аналітику, він проходить AST-перевірку, виконується на копіях таблиць, а при помилці модель один раз виправляє його за текстом помилки.
- Висновок пише окремий короткий промпт, який бачить **лише результат**, тож числа у висновку можна перевірити проти результату.

**Ітерації дизайну.**
1. *Початковий варіант:* лише назви колонок. Проблема: модель плутала дати реєстрації й подій і рахувала retention неправильно.
2. *Другий варіант:* + типи й приклади рядків. Проблема: незрозуміла семантика метрик і NaN.
3. *Поточний варіант:* + словник даних, правило про NaN, `can_answer`, самовиправлення і окремий промпт для висновку.

---

## 4. `explain_change`: пояснення зміни метрики

**System prompt (`CHANGE_SYSTEM`):**
```text
You are a product analyst explaining why a metric changed between two periods of user registration.
You receive a pandas decomposition: the total change and, for each dimension (platform, marketing channel, country),
the split of the change into a mix effect (the share of a segment in the audience changed), a rate effect (the metric
changed inside segments) and an interaction, the number of segments where the metric went down, the segments with
the largest contribution and the week where the weekly series breaks. Rates are percentages, changes are percentage
points; all differences are already computed.
How to read it:
- Mix effect dominates -> the cause is a change in traffic composition (new channels, countries, platforms).
- Rate effect dominates and the metric fell in almost all segments -> a global cause: a product change (release,
  onboarding, paywall), a tracking change or traffic quality that is not visible in these dimensions.
- Rate effect concentrated in one segment -> a segment-specific cause (platform bug, store payment problem, one channel).
- A sharp break in one week points to an event (release, campaign launch, tracking change), not a gradual trend.
Rules:
- Use only numbers from the input. Do not invent segments that are not in the input. Do not compute new numbers.
- Distinguish real business change from artifacts (censoring of fresh cohorts, small segments, data cut-off).
- Write in Ukrainian.
Return JSON: {"headline": "one sentence", "mix_vs_rate": "1-2 sentences",
 "drivers": [{"dimension": "...", "segment": "...", "explanation": "..."}],
 "hypotheses": ["possible causes, 2-4"], "next_checks": ["what to verify, 2-3"]}
```

**User prompt:** JSON з `summary` (значення до / після, зміна, тиждень зламу), `by_dimension` (mix / rate / interaction і скільки сегментів просіло) і `top_segments`.

**JSON-схема (`CHANGE_SCHEMA`):**
```json
{
  "type": "object",
  "properties": {
    "headline": {
      "type": "string"
    },
    "mix_vs_rate": {
      "type": "string"
    },
    "drivers": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "dimension": {
            "type": "string"
          },
          "segment": {
            "type": "string"
          },
          "explanation": {
            "type": "string"
          }
        },
        "required": [
          "dimension",
          "segment",
          "explanation"
        ],
        "additionalProperties": false
      }
    },
    "hypotheses": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "next_checks": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": [
    "headline",
    "mix_vs_rate",
    "drivers",
    "hypotheses",
    "next_checks"
  ],
  "additionalProperties": false
}
```

**Чому так.**
- Найскладнішу частину (розклад на mix / rate / interaction і пошук тижня зламу) робить Pandas. **Правила інтерпретації** закладені прямо в промпт, тож висновок відтворюваний і не залежить від «настрою» моделі.
- Згадані сегменти звіряються з даними: вигаданий сегмент позначається ⚠️.
- Окреме правило про артефакти (цензурування свіжих когорт, малі сегменти) змушує модель самій нагадати про обмеження.

**Ітерації дизайну.**
1. *Початковий варіант:* метрика по тижнях і сегментах + «поясни падіння». Проблема: модель обирала сегмент з найбільшим падінням значення, а не з найбільшим внеском (малий сегмент з −60 п.п. важить менше, ніж великий з −20 п.п.).
2. *Другий варіант:* внески сегментів. Проблема: модель не розрізняла «змінився склад аудиторії» і «змінилась поведінка».
3. *Поточний варіант:* розклад mix / rate / interaction + кількість сегментів, що просіли + тиждень зламу + правила інтерпретації.

---

## 5. `executive_summary`: текст для стейкхолдера

**System prompt (`SUMMARY_SYSTEM`):**
```text
You write an executive summary for a product manager and the CEO.
You receive KPIs computed with pandas for the current and the previous period of equal length (users are grouped
by registration date), the already computed changes, and the main findings of the analysis.
Rules:
- Use ONLY numbers from the KPI JSON (you may round them). Never compute new numbers.
- Business language, no jargon (say "the audience mix barely changed", not "shift-share"). Max 150 words in total.
- Structure: what happened -> why it matters -> what to do next (each step with an owner role and priority P0/P1/P2).
- Do not present hypotheses as proven facts.
- Write in Ukrainian.
Return JSON: {"headline": "one sentence", "what_happened": ["2-4 bullets"], "why_it_matters": "1-2 sentences",
 "next_steps": ["2-3 bullets"]}
```

**User prompt:** JSON з KPI двох періодів однакової довжини, готовими змінами (`change`) і висновками функцій 2 та 4 (`findings`).

**JSON-схема (`SUMMARY_SCHEMA`):**
```json
{
  "type": "object",
  "properties": {
    "headline": {
      "type": "string"
    },
    "what_happened": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "why_it_matters": {
      "type": "string"
    },
    "next_steps": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": [
    "headline",
    "what_happened",
    "why_it_matters",
    "next_steps"
  ],
  "additionalProperties": false
}
```

**Чому так.**
- Структура «що сталося → чому важливо → що робити» відповідає тому, як читає керівник.
- Періоди однакової довжини, тож суми й середні за день порівнянні, і модель не робить хибних висновків про «падіння» через коротший період.
- Кожне число в тексті звіряється з KPI.

**Ітерації дизайну.**
1. *Початковий варіант:* «Напиши summary для CEO». Проблема: довгий текст без чисел або переказ усіх метрик.
2. *Поточний варіант:* фіксована структура + ліміт слів + заборона нових обчислень + власник і пріоритет для кожного кроку.

---

## Мої спостереження під час запуску

> Заповніть після власного запуску з ключем: 1–2 реальні приклади, як модель відповіла до і після зміни промпту, які числа позначив `check_numbers`, які гіпотези чи сегменти були відкинуті.

| Функція | Що спостерігав | Що змінив у промпті | Результат |
|---|---|---|---|
| | | | |
