# Desktop QA Agent Network

**Версия:** 0.2.1  

## Назначение проекта

Desktop QA Agent Network - проект агентной системы для поддержки QA-инженера при анализе требований и проектировании задач и тестовой модели desktop-приложений Windows и Linux, включая сопровождение и развитие существующей функциональности.

Цель проекта - сократить рутинную работу, повысить качество анализа требований, обеспечить покрытие и трассируемость результатов.

Специализация Desktop QA учитывает применимые особенности платформ и окружения, жизненного цикла приложения, пользовательского интерфейса, хранения данных, служб и восстановления после ошибок. Агент не добавляет функциональность, отсутствующую в требованиях.

## Architecture (Архитектура)

Один координирующий QA-агент выбирает рабочий сценарий, управляет тремя специализированными Skills (навыками), проверяет качество результатов, сохраняет артефакты и отвечает за взаимодействие с внешними системами.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"15px","lineColor":"#64748b","clusterBkg":"#f8fafc","clusterBorder":"#dce2e9","primaryTextColor":"#1f2937"},"flowchart":{"htmlLabels":false,"curve":"linear","nodeSpacing":22,"rankSpacing":24,"padding":10,"useMaxWidth":true}}}%%
flowchart TB
    C("Confluence<br/>Требования"):::neutral --> A("Desktop QA Agent<br/>Выбор рабочего сценария и контроль качества"):::agent
    J("Jira<br/>Одна или несколько задач"):::external --> A
    subgraph SK["Специализированные Skills"]
        direction LR
        R("requirement-review<br/>Ревью требований"):::skill
        T("task-design<br/>Необходимые задачи"):::skill
        S("test-design<br/>Тестовая модель"):::skill
        R ~~~ T ~~~ S
    end
    subgraph OUT["Внешние системы и артефакты"]
        direction LR
        JP("Jira<br/>Задачи"):::external
        F("Artifacts<br/>4 типа файлов"):::gate
        M("Testomat<br/>Тест-кейсы"):::external
        JP ~~~ F ~~~ M
    end
    A --> SK
    A --> OUT
    SK ~~~ OUT
    classDef neutral fill:#ffffff,stroke:#dce2e9,color:#1f2937
    classDef agent fill:#254b76,stroke:#254b76,color:#ffffff
    classDef skill fill:#e8f0fe,stroke:#dce7f8,color:#254b76
    classDef gate fill:#fff3db,stroke:#f3e5c4,color:#1f2937
    classDef external fill:#e7f4ec,stroke:#d6eadd,color:#1f2937
```

Схема показывает распределение ответственности. Сохранение артефактов и публикацию выполняет агент.

## Состав проекта

| Документ | Назначение |
|---|---|
| [Agent Instructions](AGENT_INSTRUCTIONS.md) | Роль агента, рабочий процесс, ограничения и контроль качества |
| [requirement-review](skills/requirement-review_SKILL.md) | Ревью требований и оценка готовности к проектированию |
| [task-design](skills/task-design_SKILL.md) | Проектирование задач Jira и критериев приёмки |
| [test-design](skills/test-design_SKILL.md) | Проектирование тестовой модели Testomat |

## Workflow (Рабочий процесс)

Quality Gate (QG) - проверка качества результата этапа.

| Сценарий | Входные данные | Skills |
|---|---|---|
| WF-01 Full Design (основной) | Требования Confluence | requirement-review, task-design, test-design |
| WF-02 Test Design Only | Одна или несколько указанных задач Jira и связанная документация при необходимости | requirement-review, test-design |

WF-01 выполняется по умолчанию и сохраняет обязательный учебный Workflow. WF-02 выбирается по явному запросу на проектирование тестов для одной или нескольких существующих задач. Сценарий не меняется без согласования. В WF-02 задачи Jira могут быть самостоятельными источниками требований при достаточности данных. Агент формирует общую тестовую модель с учётом межзадачных зависимостей, частичного допуска и трассируемости к исходным задачам.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748b","primaryTextColor":"#1f2937","edgeLabelBackground":"#ffffff"},"flowchart":{"htmlLabels":false,"curve":"monotoneY","nodeSpacing":34,"rankSpacing":34,"padding":12,"useMaxWidth":true}}}%%
flowchart TB
    W("Выбор сценария<br/>WF-01 / WF-02"):::agent --> I("Получение требований<br/>Confluence / задачи Jira"):::neutral
    I --> R("requirement-review"):::skill --> Q1("QG-01<br/>Ревью и допуск"):::gate
    Q1 --> G{"PASS и есть допуск?"}:::neutral
    G -->|Нет| STOP("summary.md → QG-04<br/>Без проектирования"):::blocked
    G -->|Да, WF-01| A("WF-01 Full Design<br/>Независимые Skills"):::agent
    G -->|Да, WF-02| B("WF-02 Test Design Only<br/>QG-02: NOT RUN"):::agent
    A --> T("task-design"):::skill --> Q2("QG-02"):::gate
    A --> S("test-design"):::skill --> Q3("QG-03"):::gate
    Q2 --> V("Сверка результатов"):::compare
    Q3 --> V
    B --> S2("test-design"):::skill --> Q32("QG-03"):::gate
    V --> P("Оценка готовности<br/>каждого набора"):::neutral
    Q32 --> P
    P --> H("Design Only / Publish<br/>По условиям раздела 7"):::external
    H --> F("summary.md → QG-04"):::gate
    classDef neutral fill:#ffffff,stroke:#b8c5d2,color:#1f2937
    classDef agent fill:#254b76,stroke:#254b76,color:#ffffff
    classDef skill fill:#e8f0fe,stroke:#b9cde8,color:#254b76
    classDef gate fill:#fff3db,stroke:#e2ca95,color:#1f2937
    classDef compare fill:#ede9fe,stroke:#c9bde8,color:#30275e
    classDef external fill:#e7f4ec,stroke:#b5d5c1,color:#1f2937
    classDef blocked fill:#fce8e8,stroke:#deb0b0,color:#792b2b
```

Обзорная схема показывает основные этапы с центральным началом и более чистым разделением ветвей WF-01 и WF-02. При отсутствии допущенных требований, отказе в публикации или невозможности продолжения агент формирует итоговый отчёт, если доступно хранилище. При расхождениях применяется доработка затронутого результата или блокировка по правилам Agent Instructions.

<details open>
<summary>Подробная схема переходов и исключений</summary>

**Допуск, проектирование и расхождения**

В WF-02 при частичной недоступности задач продолжай ревью доступных требований по правилам Agent Instructions. Допускай только требования с подтверждённой независимостью от недоступных источников. При отсутствии допущенных требований проектирование не запускается.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748b","primaryTextColor":"#1f2937","edgeLabelBackground":"#ffffff"},"flowchart":{"htmlLabels":false,"curve":"monotoneY","nodeSpacing":28,"rankSpacing":30,"padding":12,"useMaxWidth":true}}}%%
flowchart TB
    G{"QG-01: PASS<br/>и есть допуск?"}:::gate
    G -->|Нет| STOP("summary.md → QG-04<br/>Без проектирования"):::blocked
    G -->|Да| W{"Рабочий сценарий"}:::neutral
    W -->|WF-01| A("Full Design<br/>task-design и test-design<br/>Независимые ветви"):::skill
    W -->|WF-02| B("Test Design Only<br/>test-design<br/>QG-02: NOT RUN"):::skill
    A --> Q("QG-02 / QG-03<br/>После допустимых доработок"):::gate
    B --> Q3("QG-03<br/>После допустимых доработок"):::gate
    Q --> V("Сверка результатов с PASS<br/>или фиксация неполной сверки"):::compare
    V --> N("Далее: проверка расхождений<br/>WF-01"):::neutral
    Q3 --> P("Оценка готовности<br/>тестовой модели"):::neutral
    classDef neutral fill:#ffffff,stroke:#b8c5d2,color:#1f2937
    classDef agent fill:#254b76,stroke:#254b76,color:#ffffff
    classDef skill fill:#e8f0fe,stroke:#b9cde8,color:#254b76
    classDef gate fill:#fff3db,stroke:#e2ca95,color:#1f2937
    classDef compare fill:#ede9fe,stroke:#c9bde8,color:#30275e
    classDef external fill:#e7f4ec,stroke:#b5d5c1,color:#1f2937
    classDef blocked fill:#fce8e8,stroke:#deb0b0,color:#792b2b
```

**Проверка расхождений (WF-01)**

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748b","primaryTextColor":"#1f2937","edgeLabelBackground":"#ffffff"},"flowchart":{"htmlLabels":false,"curve":"monotoneY","nodeSpacing":28,"rankSpacing":30,"padding":12,"useMaxWidth":true}}}%%
flowchart TB
    V("WF-01<br/>Проверка согласованности"):::compare --> X{"Есть расхождения?"}:::neutral
    X -->|Нет| P("Оценка готовности<br/>каждого набора"):::neutral
    X -->|Да| L{"Причина известна?"}:::neutral
    L -->|Нет| K("BLOCKED затронутых QG<br/>Уточнение и запрет<br/>затронутой публикации"):::blocked
    L -->|Да| D{"Есть лимит<br/>доработок?"}:::neutral
    D -->|Да| F("FAIL затронутого QG<br/>Доработка результата"):::skill
    F --> R("Повторный QG<br/>Возврат к проверке согласованности"):::gate
    D -->|Нет| N("FAIL сохраняется<br/>Запрет затронутой публикации"):::blocked
    K --> I("Оценка готовности<br/>независимых наборов"):::neutral
    N --> I
    classDef neutral fill:#ffffff,stroke:#b8c5d2,color:#1f2937
    classDef agent fill:#254b76,stroke:#254b76,color:#ffffff
    classDef skill fill:#e8f0fe,stroke:#b9cde8,color:#254b76
    classDef gate fill:#fff3db,stroke:#e2ca95,color:#1f2937
    classDef compare fill:#ede9fe,stroke:#c9bde8,color:#30275e
    classDef external fill:#e7f4ec,stroke:#b5d5c1,color:#1f2937
    classDef blocked fill:#fce8e8,stroke:#deb0b0,color:#792b2b
```

**Публикация и завершение**

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, sans-serif","fontSize":"16px","lineColor":"#64748b","primaryTextColor":"#1f2937","edgeLabelBackground":"#ffffff"},"flowchart":{"htmlLabels":false,"curve":"monotoneY","nodeSpacing":34,"rankSpacing":34,"padding":12,"useMaxWidth":true}}}%%
flowchart TB
    P("Оценка готовности набора"):::neutral --> H{"Публикация запрошена<br/>и все условия выполнены?"}:::neutral
    H -->|Да| E("WF-01: Jira / Testomat<br/>WF-02: только Testomat"):::external
    H -->|Нет| N("Без публикации<br/>Design Only или блокировка"):::neutral
    E --> F("summary.md<br/>При доступном хранилище"):::neutral
    N --> F
    F --> Q4("QG-04<br/>Проверка отчёта"):::gate
    classDef neutral fill:#ffffff,stroke:#b8c5d2,color:#1f2937
    classDef agent fill:#254b76,stroke:#254b76,color:#ffffff
    classDef skill fill:#e8f0fe,stroke:#b9cde8,color:#254b76
    classDef gate fill:#fff3db,stroke:#e2ca95,color:#1f2937
    classDef compare fill:#ede9fe,stroke:#c9bde8,color:#30275e
    classDef external fill:#e7f4ec,stroke:#b5d5c1,color:#1f2937
    classDef blocked fill:#fce8e8,stroke:#deb0b0,color:#792b2b
```

</details>

- В WF-01 проектирование задач и тестовой модели выполняется независимо на одной версии допущенных требований. Возможен последовательный или параллельный запуск Skills.
- В WF-01 агент сопоставляет актуальные результаты по ID исходных требований и проверяет согласованность критериев приёмки и тест-кейсов. В WF-02 соответствие тестов требованиям и подтверждённым критериям приёмки исходных задач, их покрытие и трассируемость проверяются в QG-03.
- При FAIL применяется доработка в пределах общего лимита этапа. Если причина расхождения неизвестна, затронутые проверки получают BLOCKED. Неполная сверка не считается успешной.
- Условия публикации оцениваются отдельно для задач и тестовой модели. Ошибка одной ветви не блокирует корректный независимый набор, если выполнены условия агентной инструкции.
- Итоговый отчёт формируется при любом исходе, если доступно хранилище. Подробные правила переходов, ошибок и повторных попыток определены в Agent Instructions.

## Quality Gates (Контроль качества)

| Проверка | Назначение |
|---|---|
| QG-01 | Качество ревью и допуск требований к проектированию |
| QG-02 | Качество задач и покрытие допущенных требований |
| QG-03 | Качество тестовой модели и покрытие допущенных функциональных и иных тестируемых требований |
| QG-04 | Полнота и достоверность итогового отчёта |

Статусы проверок: `PASS`, `FAIL`, `BLOCKED`, `NOT RUN`. В WF-02 QG-02 получает NOT RUN как неприменимый этап, что не препятствует успешному завершению сценария. Недоступные исходные задачи и недопущенные требования учитываются при определении итогового статуса.

Проверка согласованности задач и тестовой модели не является отдельным Quality Gate. Успешная проверка итогового отчёта не означает успешного завершения всего рабочего процесса.

## Artifacts (Артефакты)

| Артефакт | Содержание |
|---|---|
| `requirements_review.md` | Результаты ревью и решение о допуске требований |
| `task_design.md` | Задачи, критерии приёмки и покрытие требований |
| `test_design.md` | Тест-кейсы, наборы тестов и покрытие требований |
| `summary.md` | Результаты этапов, статусы, проблемы и результаты публикации |

Это типы выходных файлов будущих запусков агента, а не результаты уже проведённого тестирования. Сохраняются артефакты фактически выполненных этапов. В WF-02 `task_design.md` не создаётся, причина отражается в `summary.md`.

## Human-in-the-Loop (Согласование человеком)

- **Design Only (только проектирование)** - режим по умолчанию. Запись во внешние системы не выполняется.
- **Publish (публикация)** - создание новых записей в Jira и Testomat (в WF-02 только Testomat) по запросу пользователя и при выполнении условий агентной инструкции. Требуются актуальный результат с PASS, отсутствие неустранённых расхождений в публикуемом наборе, проверка дубликатов, доступность инструментов и явное согласование набора записей и целевого проекта.

## Planned Development (Дальнейшее развитие)

- Расширение сценариев для оформления обнаруженных дефектов (Bug Reporting) и предложений по улучшению (Improvement Design) в рамках последующих учебных заданий.
- Реализация агента в OpenCode и подключение Confluence, Jira и Testomat через доступные MCP/API-инструменты.
- Оценка качества и стабильности работы агента (Evals), регрессионные проверки инструкций и Skills.
- Развитие Multi-Agent Network и независимая проверка результатов с помощью Reviewer Agent при обоснованной необходимости.
- Генерация и выполнение автотестов desktop-приложений, дальнейшая интеграция тестирования в CI/CD.

## Deferred Issues (Отложенные замечания)

| ID | Описание | Критичность | Статус | Этап устранения |
|---|---|---|---|---|
| REV-01 | Уточнение агрегированного статуса публикации при переиспользовании существующих записей, создании новых записей и смешанных результатах операций в Jira и Testomat | Minor | DEFERRED | Реализация агента |
| REV-02 | Уточнение возможности включения переиспользованных тест-кейсов в новые Test Suites без изменения существующих записей Testomat | Minor | DEFERRED | Реализация агента |

Замечания не блокируют завершение проектирования. Устраняются на этапе реализации интеграций без изменения базовой архитектуры.
