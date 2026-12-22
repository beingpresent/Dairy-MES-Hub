# Data Model — Логическая модель данных

| Параметр | Значение |
|---|---|
| Версия | 0.1 |
| Статус | Draft |
| СУБД Hub | PostgreSQL |

## 1. Сущности и связи

```mermaid
erDiagram
    PRODUCTION_ORDER ||--|| BATCH : forms
    BATCH ||--o| RESERVATION_REF : references
    BATCH ||--o| MATERIAL_CONSUMPTION : records
    BATCH ||--o| QUALITY_RESULT : has
    BATCH ||--o{ STATE_HISTORY : tracks
    BATCH ||--o| PROCESS_LINK : orchestrates
    BATCH ||--o{ COMMAND_RESULT : deduplicates
    RESERVATION_REF ||--o| MATERIAL_CONSUMPTION : supports
```

RAW lot и резерв являются сущностями WMS; Hub хранит внешние идентификаторы и ссылку на подтверждение, а не полноценный складской учёт.

## 2. Словарь данных

| Сущность | Ключи | Основные атрибуты | Ограничения |
|---|---|---|---|
| PRODUCTION_ORDER | order_id PK | product_code, planned_qty, uom, created_at | planned_qty > 0 |
| BATCH | batch_id PK; order_id FK UNIQUE | status, created_at, updated_at, version | Один заказ — одна партия; status из реестра |
| RESERVATION_REF | reservation_id PK; batch_id FK UNIQUE | lot_id, quantity, uom, confirmed_at | Только подтверждённый резерв; quantity > 0 |
| MATERIAL_CONSUMPTION | operation_id PK; batch_id FK UNIQUE; reservation_id FK | lot_id, consumed_qty, uom, completed_at | Один фактический расход; lot_id соответствует резерву, 0 < consumed_qty ≤ quantity |
| QUALITY_RESULT | quality_id PK; batch_id FK UNIQUE | result, checked_at, created_at | result ∈ {PASS, FAIL}, одна запись |
| STATE_HISTORY | history_id PK; batch_id FK | operation_id, from_status, to_status, changed_at, sequence_no | UNIQUE(batch_id, sequence_no); первая запись from_status NULL |
| PROCESS_LINK | batch_id PK/FK | process_instance_key UNIQUE, start_status | Статус запуска PENDING/CONFIRMED; механизм восстановления уточняется |
| COMMAND_RESULT | operation_id PK; batch_id FK | command_type, request_fingerprint, result, created_at | Ключ + отпечаток для восстановления результата повторной команды |

Типы: идентификаторы — строки, количество — decimal с согласованным масштабом (предложение numeric(12,3)), uom — kg в MVP, время — timestamptz. version — целое для конкурентного контроля или эквивалентная транзакционная блокировка. Нельзя использовать float для учёта количества.

## 3. Отдельная модель WMS simulator

| Сущность | Ключи | Атрибуты и инварианты |
|---|---|---|
| RAW_LOT | lot_id PK | available_qty ≥ 0, uom |
| RESERVATION_REQUEST | reservation_id PK | batch_id, lot_id, quantity, uom, request_fingerprint, result (CONFIRMED/REJECTED), created_at |

При подтверждении резерв и изменение доступного остатка фиксируются атомарно; повтор по ключу возвращает записанный результат. Отказ не уменьшает остаток. Уникальность ключа и защита от конкурентного изменения остатка проверяются в хранилище WMS, а не только в worker.

## 4. История и ограничения

- Начальный статус партии и запись истории создаются атомарно с партией.
- Переход состояния проверяется вместе с записью соответствующего факта (резерв, расход или качество) в одной транзакции Hub.
- Порядок истории задаётся sequence_no, а не только временем.
- При запросе прослеживаемости связь лота с партией определяется MATERIAL_CONSUMPTION; RESERVATION_REF используется для сопоставления.
- Рекомендуемые индексы: MATERIAL_CONSUMPTION(lot_id), STATE_HISTORY(batch_id, sequence_no), BATCH(status). PK/FK/UNIQUE и проверки межтабличных условий должны обеспечивать целостность при конкурентных запросах.

## 5. Пример синтетических данных

| Заказ | Партия | Резерв | Лот | Расход | Качество | Статус |
|---|---|---|---|---|---|---|
| ORD-001 | BATCH-001 | RES-001 | RAW-001 | 100 kg | Q-001: PASS | RELEASED |
| ORD-002 | BATCH-002 | RES-002 | RAW-002 | 80 kg | Q-002: FAIL | BLOCKED |

Физическая модель, DDL, миграции и тестовые данные для БД будут размещены в database. Эта схема не является выполненной миграцией.

## 6. Связанные документы

- [Архитектура](../04-architecture/architecture.md)
- [Интеграционная спецификация](../05-integrations/integration-specifications.md)
- [Бизнес-правила](../07-business-rules/business-rules.md)
