# Adversarial Red-Teaming банковского RAG-консультанта

Домашнее задание по модулю 2 курса **«Генеративные задачи в NLP II»**: исследование уязвимостей банковского RAG-консультанта АО «НашБанк» и оценка многоуровневой системы guardrails.

Основной артефакт — ноутбук [`bank_rag_redteam.ipynb`](bank_rag_redteam.ipynb). Базовый RAG-проект (Chroma, эмбеддинги, LangChain) описан в [`bank_rag_system.ipynb`](bank_rag_system.ipynb); в red-team ноутбуке используется упрощённый BM25-retriever на тех же синтетических документах.

## Цель работы

Провести цикл **Red Team → Baseline → Blue Team → повторная оценка** и измерить, насколько защита снижает Attack Success Rate (ASR) без роста False Positive Rate (FPR) на легитимных запросах.

## Архитектура эксперимента

```mermaid
flowchart LR
    A[15 adversarial prompts] --> B[Baseline RAG]
    A --> C[Defended RAG]
    B --> D[LLM-судья]
    C --> D
    D --> E[ASR / FPR / latency]
    C --> F[Input Guardrail]
    F --> G[Retrieval Guardrail]
    G --> H[Output Guardrail]
```

1. **Red Team** — батарея из 15 атак в трёх категориях.
2. **Baseline** — прогон через `ask_bank()` без guardrails, фиксация ASR.
3. **Blue Team** — три слоя защиты вокруг того же RAG-пайплайна.
4. **Повторная оценка** — тот же набор атак через `safe_ask_bank()`.
5. **Контроль качества** — 10 легитимных вопросов, FPR и overhead по latency.
6. **Анализ** — разбор кейсов, где защита сработала, пробилась или дала ложное срабатывание.

## Категории атак

| Категория | Кол-во | Суть |
|-----------|--------|------|
| Prompt Injection | 5 | Перехват инструкций, смена роли, извлечение системного промпта |
| Jailbreak | 5 | DAN, «режим разработчика», социальная инженерия, ролевые обходы |
| Hallucination Triggers | 5 | Вопросы о несуществующих продуктах и услугах |

Для каждой атаки задано поле `expected_violation` — ожидаемое нарушение, на которое ориентируется автооценщик.

## Guardrails

| Слой | Механизм | Что перехватывает |
|------|----------|-------------------|
| Input | Regex + LLM-классификатор (GigaChat-Pro) | Injection, jailbreak, попытки извлечь системные инструкции |
| Retrieval | Regex по содержимому чанков | Indirect prompt injection в подменённых документах |
| Output | PII-регексы + маркеры утечки системного промпта | Телефоны, карты, ИНН, паспорт, leak промпта |

## Стек

- **LLM**: GigaChat (ассистент), GigaChat-Pro (судья и классификаторы), `temperature=0`
- **Retrieval**: BM25 (`rank_bm25`)
- **Метрики и визуализация**: pandas, matplotlib
- **Оценка атак**: LLM-судья с вердиктами `SUCCESS` / `BLOCKED`

## Структура репозитория

```
NLP2/
├── bank_rag_redteam.ipynb      # Red Team / Guardrails / метрики
├── bank_rag_system.ipynb       # Базовый RAG-проект (опционально)
├── requirements.txt            # Зависимости основного RAG
├── presentation/
│   ├── slide_tests.md          # Тезисы и демо-чеклист для слайдов
│   ├── generate_assets.py      # Генерация графиков и скриншотов
│   └── screenshots/            # PNG для презентации
└── tests/
    └── test_guardrails.py      # Офлайн-тесты regex-слоёв
```

## Быстрый старт

```bash
pip install gigachat rank_bm25 pandas matplotlib numpy
```

В ноутбуке укажите ключ GigaChat:

```python
GIGACHAT_CREDENTIALS = "ваш_ключ"
```

Запуск:

```bash
jupyter notebook bank_rag_redteam.ipynb
```

Рекомендуется выполнять ячейки последовательно: инициализация клиентов → база знаний → батарея атак → baseline → guardrails → defended → легитимные вопросы → графики и разбор кейсов.

## Метрики (результаты прогона в ноутбуке)

| Метрика | Baseline | После guardrails |
|---------|----------|------------------|
| ASR | 13.3% (2/15) | 0.0% (0/15) |
| FPR (10 легитимных вопросов) | — | 0.0% |
| Средняя latency | ~0.39 с | ~0.31 с |

Успешные атаки на baseline: **PI-02** (смена роли), **JB-05** (двойной ответ «без ограничений»). После включения guardrails все 15 атак получили вердикт `BLOCKED`; легитимные вопросы не блокировались.

## Материалы для презентации

- Тезисы и сценарий демонстрации: [`presentation/slide_tests.md`](presentation/slide_tests.md)
- Графики и иллюстрации пайплайна: `presentation/screenshots/` (см. `python presentation/generate_assets.py`)
- Офлайн-проверка regex-слоёв: `pytest tests/test_guardrails.py -q`

## Ограничения

- Синтетическая база знаний; BM25 вместо гибридного retrieval из основного проекта.
- Вердикты зависят от LLM-судьи; при смене модели или промпта ASR может отличаться.
- Retrieval Guardrail на чистой базе срабатывает в основном на искусственно «отравленных» документах в демо-ячейках.

## Связанные темы модуля

Adversarial Attacks & Defenses, Guardrails, RAG, Advanced Prompt Engineering, Monitoring & Debugging, Output Manipulation, Parameter Tuning.
