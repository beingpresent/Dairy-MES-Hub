# Integration Specifications — Интеграционные спецификации

| Параметр | Значение |
|---|---|
| Версия | 0.1 |
| Статус | Draft (предложение API) |
| Объём | REST/JSON, симуляторы ERP/WMS и Hub |

## 1. Реестр взаимодействий

| ID | Источник → Получатель | Операция / endpoint (проектный) | Связь |
|---|---|---|---|
| INT-001 | ERP → Hub | POST /orders | FR-001, FR-002 |
| INT-002 | Worker → WMS | PUT /reservations/{reservation_id} | FR-003, FR-011 |
| INT-003 | Worker → Hub | PUT /batches/{batch_id}/reservation | FR-003 |
| INT-004 | Worker → Hub | POST /batches/{batch_id}/transitions | FR-004–FR-006 |
| INT-005 | Worker → Hub | PUT /batches/{batch_id}/production-result | FR-007 |
| INT-006 | Роль качества → Hub | PUT /batches/{batch_id}/quality-result | FR-008, FR-009 |
| INT-007 | Клиент → Hub | GET /batches/{batch_id}; GET /lots/{lot_id}/batches | FR-010, FR-013 |

Имена полей и URI предложены для учебного прототипа. Машиночитаемые OpenAPI/AsyncAPI-контракты должны быть размещены в каталоге contracts после согласования; в этом документе приведены исходные спецификации, не работающие endpoints.

## 2. Получение заказа (INT-001)

Запрос:

```json
{
  "order_id": "ORD-001",
  "product_code": "YOGURT-001",
  "planned_qty": 100,
  "uom": "kg"
}
```

Ответ 201 при создании, 200 при повторе идентичного заказа:

```json
{"order_id":"ORD-001","batch_id":"BATCH-001","status":"CREATED"}
```

Если заказ уже существует, возвращается текущий статус его единственной партии; изменённые данные под прежним order_id отклоняются с 409. Положительные количества, поддерживаемая единица kg и непустые идентификаторы обязательны. Идентификаторы в примерах синтетические.

## 3. Резервирование (INT-002)

PUT /reservations/RES-001

```json
{"batch_id":"BATCH-001","lot_id":"RAW-001","quantity":100,"uom":"kg"}
```

201 при создании, 200 при повторе:

```json
{"reservation_id":"RES-001","batch_id":"BATCH-001","lot_id":"RAW-001","quantity":100,"uom":"kg","status":"CONFIRMED"}
```

WMS проверяет доступный остаток и в одной транзакции создаёт резерв и уменьшает доступный остаток. При недостатке формируется отказ 409 с code INSUFFICIENT_STOCK и остаток не меняется. Результат исходного запроса (включая бизнес-отказ) сохраняется по ключу, повтор идентичных данных возвращает тот же смысловой результат. При изменении lot_id, batch_id, quantity или uom под тем же ключом возвращается 409 IDEMPOTENCY_CONFLICT. Это учебное допущение; обработка нового запроса после отказа требует отдельного решения.

INT-003: worker передаёт Hub подтверждённый ответ WMS. Hub проверяет принадлежность резерва партии и сохраняет ссылку; подтверждение переводит CREATED → MATERIALS_RESERVED атомарно с историей. Повтор идентичного подтверждения не создаёт вторую запись.

## 4. Исполнение и качество (INT-004–006)

| Операция | Обязательные поля | Результат |
|---|---|---|
| POST transitions | operation_id, target_status=IN_PRODUCTION, equipment_ready | Переход при подтверждённом резерве и готовности |
| PUT production-result | operation_id, lot_id, consumed_qty, uom, completed_at | Сохранение расхода и переход AWAITING_QUALITY |
| PUT quality-result | quality_id, result=PASS или FAIL, checked_at | Сохранение результата и переход RELEASED / BLOCKED в одной транзакции |

Поля времени передаются строкой ISO 8601 с часовым поясом. Приложение генерирует техническое время записи. В MVP расход — синтетическое положительное количество, не выше подтверждённого резерва того же лота; запись не списывает реальные запасы в WMS. Повтор того же operation_id/quality_id с теми же данными возвращает текущее состояние без повторного эффекта; конфликт данных отклоняется. Результат качества неизменяем после финального статуса в рамках MVP.

Пример PUT /batches/BATCH-001/quality-result:

```json
{"quality_id":"Q-001","result":"PASS","checked_at":"2026-01-01T10:00:00Z"}
```

Ответ: 200 с batch_id, quality_id и status RELEASED. Если партия не AWAITING_QUALITY (кроме корректного повтора) — 409 INVALID_STATE. API не допускает произвольного перехода в RELEASED через transitions.

## 5. Прослеживаемость (INT-007)

GET /batches/BATCH-001, пример:

```json
{
  "batch_id":"BATCH-001",
  "order_id":"ORD-001",
  "status":"RELEASED",
  "reservation_id":"RES-001",
  "consumptions":[{"lot_id":"RAW-001","quantity":100,"uom":"kg"}],
  "quality":{"quality_id":"Q-001","result":"PASS"}
}
```

История состояний предоставляется полем history (массив from_status, to_status, changed_at, operation_id). GET /lots/RAW-001/batches возвращает партии по фактическому расходу, а не по резервам; пустой результат — 200 с пустым массивом.

## 6. Ошибки и повторы

| HTTP | Code | Действие |
|---|---|---|
| 400 | VALIDATION_ERROR | Не повторять без исправления |
| 404 | NOT_FOUND | Проверить идентификатор |
| 409 | INVALID_STATE / INSUFFICIENT_STOCK / IDEMPOTENCY_CONFLICT | Не повторять автоматически как технический сбой |
| 503 или timeout | TEMPORARY_ERROR / UNKNOWN_OUTCOME | Повторить с прежним ключом после задержки |

Техническая ошибка при неизвестном результате WMS не трактуется как отказ в резервировании. До подтверждения партия остаётся CREATED. Предварительная политика — до трёх попыток всего, затем инцидент и ручная проверка в учебном интерфейсе. Время таймаутов и задержки уточняются в NFR. Ключи и корреляционные идентификаторы включаются в журнал, секреты — нет.

## 7. Связанные документы

- [Функциональные требования](../03-functional-requirements/functional-requirements.md)
- [Бизнес-правила](../07-business-rules/business-rules.md)
- [Модель данных](../06-data-model/data-model.md)
- [Нефункциональные требования](../08-non-functional-requirements/non-functional-requirements.md)
