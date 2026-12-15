# Artifact Contracts

**Version:** 1.0

## 1. Общие правила

Артефакты сохраняются в `artifacts/<run_id>/`.

| Артефакт | Producer | Consumer | Gate |
|---|---|---|---|
| requirements_review.json | requirement-review | Orchestrator, task-design, test-design | QG-01 |
| task_design.json | task-design | Orchestrator | QG-02 |
| test_design.json | test-design | Orchestrator | QG-03 |
| state.json | Orchestrator | Orchestrator | - |
| summary.md | Orchestrator | User | QG-04 |

Общие поля бизнес-артефактов:

```json
{
  "schema_version": "1.0",
  "run_id": "",
  "artifact_type": "",
  "artifact_version": 1,
  "workflow": "",
  "producer": "",
  "quality_gate": {"id": "", "status": "NOT RUN"},
  "data": {}
}
```

- ID уникальны в пределах типа сущности и запуска.
- Пустые массивы - `[]`, неизвестные допустимые значения - `null`.
- Элемент `source_refs` содержит `source_id` и исходный `requirement_id`. Если исходного ID нет, указывай `null`. Локальный ID в `source_refs` не подставляй.
- В `coverage` поле `requirement_id` содержит локальный ID требования.
- При изменении артефакта увеличивается его версия; зависимые результаты проверяются на актуальность.
- Проверяй структуру, типы, ссылки и полноту данных.
- Общие правила системы определяются [AGENTS.md](../AGENTS.md). Управление Workflow, Quality Gates, HITL и обработкой ошибок определяется [ORCHESTRATOR.md](../ORCHESTRATOR.md).
- В WF-02 task_design.json не создаётся.

## 2. requirements_review.json

```json
{
  "scope": {},
  "sources": [
    {"id": "", "type": "", "external_id": "", "url": null, "version": null, "availability": ""}
  ],
  "requirements": [
    {
      "id": "",
      "source_refs": [],
      "text": "",
      "business_rules": [],
      "acceptance_criteria": [],
      "constraints": [],
      "numeric_constraints": [],
      "dependencies": [],
      "status": "",
      "status_reason": "",
      "duplicate_of": null
    }
  ],
  "problems": [],
  "risks": [],
  "recommendations": [],
  "clarifications": [
    {"id": "CLR-001", "requirement_ids": ["REQ-004"], "question": "Какова нижняя граница?", "answer": "1 минута включительно.", "source": "Ответ пользователя в сообщении от 2026-12-12 12:00 MSK"}
  ],
  "open_questions": [],
  "admission": {
    "proposed_ready_ids": [],
    "proposed_blocked_requirements": [{"requirement_id": "", "reason": ""}],
    "admitted_ids": [],
    "blocked_requirements": [{"requirement_id": "", "reason": ""}]
  }
}
```

Статусы требований: READY, BLOCKED, DUPLICATE.

Сохраняй критерии приёмки, числовые ограничения, единицы измерения и граничные значения. Проблемы, риски и вопросы связывай с требованиями.

В clarifications сохраняй историю подтверждённых уточнений, включая вопрос, ответ, локальные ID затронутых требований и ссылку на сообщение пользователя либо другие сведения для его идентификации. В open_questions оставляй только нерешённые вопросы. При учёте уточнения сохраняй исходный текст требований, их ID, source_refs и версию страницы Confluence.

Окончательный допуск определяет Orchestrator.

## 3. task_design.json

```json
{
  "input_artifact": {"file": "requirements_review.json", "artifact_version": 1},
  "scope": {},
  "tasks": [
    {
      "id": "",
      "summary": "",
      "description": "",
      "requirement_ids": [],
      "source_refs": [],
      "acceptance_criteria": [],
      "dependencies": [],
      "constraints": [],
      "jira_issue_key": null
    }
  ],
  "reused_tasks": [],
  "coverage": [{"requirement_id": "", "task_ids": [], "reused_jira_issue_keys": []}],
  "duplicate_check": {},
  "uncovered_requirements": [],
  "open_questions": [],
  "limitations": []
}
```

Используй только допущенные требования. Сохраняй трассируемость, покрытие и результаты проверки дубликатов.

## 4. test_design.json

```json
{
  "input_artifact": {"file": "requirements_review.json", "artifact_version": 1},
  "scope": {},
  "test_suites": [],
  "test_cases": [
    {
      "id": "",
      "title": "",
      "requirement_ids": [],
      "source_refs": [],
      "type": "",
      "techniques": [],
      "technique_rationale": "",
      "preconditions": [],
      "test_data": [],
      "steps": [
        {"number": 1, "action": "", "expected_result": ""}
      ],
      "environment": [],
      "postconditions": [],
      "risk_refs": [],
      "testomat_case_id": null
    }
  ],
  "reused_test_cases": [],
  "coverage": [{"requirement_id": "", "test_case_ids": [], "reused_testomat_case_ids": []}],
  "duplicate_check": {},
  "uncovered_requirements": [],
  "exclusions": [],
  "regression_scope": {},
  "open_questions": [],
  "limitations": []
}
```

Типы проверок: positive, negative, boundary.

Test Suites содержат ссылки на тест-кейсы без копирования. Исключения требований и отдельных видов проверок обосновываются отдельно.

Test Design не зависит от Task Design.

Для Task Design и Test Design фиксируй внутреннюю и внешнюю проверку дубликатов: CHECKED, NOT CHECKED, UNAVAILABLE. Переиспользуемые записи содержат подтверждённые внешние ID, связи с требованиями и обоснование.

## 5. state.json

```json
{
  "schema_version": "1.0",
  "run_id": "",
  "state_version": 1,
  "workflow": "",
  "mode": "DESIGN_ONLY",
  "run_status": "RUNNING",
  "overall_status": null,
  "sources": [],
  "stages": {},
  "quality_gates": {
    "QG-01": "NOT RUN",
    "QG-02": "NOT RUN",
    "QG-03": "NOT RUN",
    "QG-04": "NOT RUN"
  },
  "artifacts": {},
  "consistency_check": {},
  "publication": {"jira": {}, "testomat": {}},
  "blockers": [],
  "errors": []
}
```

State хранит:

- Статусы и результаты этапов, счётчики Self-Refine и Retry.
- Актуальные версии артефактов.
- Согласование публикации: проект, версия, ID записей.
- Операции CREATE / REUSE, их результаты и подтверждённые внешние ID.
- Ошибки, блокировки и причины.

Статусы QG и результатов: PASS, FAIL, BLOCKED, NOT RUN.

State обновляет только Orchestrator. Намерение выполнить Write-операцию сохраняется до вызова инструмента. Неизвестный результат требует сверки перед повтором.

## 6. summary.md

Итоговый отчёт содержит:

- Run ID, Workflow, режим, источники и область анализа.
- Результаты этапов и Quality Gates.
- Допущенные и заблокированные требования.
- Задачи, тест-кейсы, Test Suites и покрытие.
- Результаты сверки и публикации.
- Ошибки, риски, ограничения и открытые вопросы.
- Ссылки на созданные артефакты.
- Итоговый статус и дальнейшие действия.

Покрытие рассчитывается по уникальным допущенным применимым требованиям. При нулевом знаменателе - N/A.

QG-04 оценивает качество отчёта независимо от результата Workflow. Перед завершением проверь сохранение и согласованность State и Summary.
