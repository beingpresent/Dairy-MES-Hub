# Project Documentation

Аналитическая документация проекта Dairy MES Hub. Документы содержат предварительные решения учебного проекта. Они не подтверждают промышленное внедрение или наличие реализованного прототипа.

## Содержание

| Раздел | Документы |
|---|---|
| 01-discovery | [Glossary](01-discovery/glossary.md), [Stakeholder Register](01-discovery/stakeholder-register.md), [Stakeholder Questions](01-discovery/stakeholder-questions.md) |
| 02-business-requirements | [Vision and Scope](02-business-requirements/vision-and-scope.md), [Business Requirements](02-business-requirements/business-requirements.md), [Business Process Catalog](02-business-requirements/business-process-catalog.md), [TO-BE](02-business-requirements/to-be.md), [MVP Scope](02-business-requirements/mvp-scope.md) |
| 03-functional-requirements | [Functional Requirements](03-functional-requirements/functional-requirements.md) |
| 04-architecture | [Architecture](04-architecture/architecture.md) |
| 05-integrations | [Integration Specifications](05-integrations/integration-specifications.md) |
| 06-data-model | [Data Model](06-data-model/data-model.md) |
| 07-business-rules | [Business Rules](07-business-rules/business-rules.md) |
| 08-non-functional-requirements | [Non-functional Requirements](08-non-functional-requirements/non-functional-requirements.md) |
| 09-testing | [Test Scenarios](09-testing/test-scenarios.md) |

## Рекомендуемый порядок чтения

Vision and Scope → Business Requirements → MVP Scope → Business Process Catalog и TO-BE → Functional Requirements → Architecture, Integration Specifications, Data Model, Business Rules → Non-functional Requirements и Testing.

Разделы 03–09 детализируют первый учебный сценарий из MVP Scope, а не все 70 бизнес-требований. Приоритеты и статусы исходного BRD не изменены. Диаграммы Mermaid являются эскизами в Markdown. Исполняемые BPMN-модели, машиночитаемые контракты, физическая схема БД, код симуляторов, workers и инфраструктура относятся к следующим этапам.

## Связанные каталоги

- [Diagrams](../diagrams/README.md)
- [Contracts](../contracts/README.md)
- [Database](../database/README.md)
- [Services](../services/README.md)
- [Workers](../workers/README.md)
- [Infrastructure](../infrastructure/README.md)
