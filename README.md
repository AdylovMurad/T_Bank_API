# Блокировки платежей (API + БД)

## Описание
Решение для управления блокировками платежей юридических лиц в продукте T-Банк.

## Бизнес-требования
- ✅ Блокировка платежей конкретного клиента
- ✅ Разблокировка платежей клиента  
- ✅ Проверка статуса блокировки клиента
- ✅ Разделение типов блокировок (мошенничество vs. некорректные реквизиты)

## Архитектура решения

### Компоненты системы
- **REST API Service** - управление блокировками
- **База данных** - хранение истории блокировок
- **Сервис платежей** - потребитель API (проверяет блокировки перед проведением платежа)

## API Specification

### OpenAPI 3.0.1

```yaml
openapi: 3.0.1
info:
  title: T-Bank Payment Block Service API
  description: API для управления блокировками платежей клиентов (юридических лиц).
  version: 1.0.0

servers:
  - url: https://api.tbank.ru/payment-block/v1
    description: Production server

paths:
  /blocks:
    post:
      tags:
        - Block Management
      summary: Заблокировать платежи клиента
      description: Создает новую запись о блокировке для указанного клиента.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateBlockRequest'
      responses:
        '201':
          description: Блокировка успешно создана
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BlockResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '409':
          description: Конфликт. Активная блокировка для этого клиента уже существует.

  /blocks/{clientId}:
    get:
      tags:
        - Block Status
      summary: Проверить статус блокировки клиента
      description: Возвращает активную блокировку для указанного клиента, если она существует.
      parameters:
        - name: clientId
          in: path
          required: true
          description: Уникальный идентификатор клиента (юридического лица)
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Ответ со статусом блокировки
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BlockResponse'
        '404':
          description: Активная блокировка для данного клиента не найдена.

    delete:
      tags:
        - Block Management
      summary: Разблокировать платежи клиента
      description: Деактивирует активную блокировку клиента.
      parameters:
        - name: clientId
          in: path
          required: true
          description: Уникальный идентификатор клиента (юридического лица)
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Блокировка успешно снята
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BlockResponse'
        '404':
          description: Активная блокировка для данного клиента не найдена.

components:
  schemas:
    CreateBlockRequest:
      type: object
      required:
        - client_id
        - reason_type
        - comment
      properties:
        client_id:
          type: string
          format: uuid
          description: ID клиента, которого нужно заблокировать.
        reason_type:
          type: string
          enum: [fraud, incorrect_details]
          description: |
            fraud - подозрение на мошенничество.
            incorrect_details - неверные реквизиты.
        comment:
          type: string
          description: Комментарий от сотрудника, почему была установлена блокировка.
        created_by:
          type: string
          description: Идентификатор сотрудника или системы, создавшей блокировку.

    BlockResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
          description: Уникальный идентификатор записи о блокировке.
        client_id:
          $ref: '#/components/schemas/CreateBlockRequest/properties/client_id'
        reason_type:
          $ref: '#/components/schemas/CreateBlockRequest/properties/reason_type'
        comment:
          $ref: '#/components/schemas/CreateBlockRequest/properties/comment'
        created_by:
          $ref: '#/components/schemas/CreateBlockRequest/properties/created_by'
        is_active:
          type: boolean
          description: Флаг, указывающий, активна ли блокировка в данный момент.
        created_at:
          type: string
          format: date-time
          description: Дата и время создания блокировки.
        updated_at:
          type: string
          format: date-time
          description: Дата и время последнего обновления записи.

  responses:
    BadRequest:
      description: Неверный запрос. Проверьте тело запроса и параметры.
```

## Модель базы данных

### Таблица: `payment_blocks`

| Поле | Тип данных | Ограничения | Описание |
|------|------------|-------------|-----------|
| `id` | `UUID` | `PRIMARY KEY`, `DEFAULT gen_random_uuid()` | Уникальный идентификатор записи |
| `client_id` | `UUID` | `NOT NULL` | ID клиента (внешний ключ) |
| `reason_type` | `VARCHAR(20)` | `NOT NULL`, `CHECK (reason_type IN ('FRAUD', 'INCORRECT_DETAILS'))` | Тип блокировки |
| `comment` | `TEXT` |  | Комментарий сотрудника |
| `created_by` | `VARCHAR(100)` | `NOT NULL` | Кто создал блокировку |
| `is_active` | `BOOLEAN` | `NOT NULL`, `DEFAULT TRUE` | **Флаг активности** |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` | Дата создания |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Дата обновления |

### SQL DDL

```sql
CREATE TABLE payment_blocks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_id UUID NOT NULL,
    reason_type VARCHAR(20) NOT NULL CHECK (reason_type IN ('FRAUD', 'INCORRECT_DETAILS')),
    comment TEXT,
    created_by VARCHAR(100) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Индексы для оптимизации
CREATE INDEX idx_payment_blocks_client_id_active ON payment_blocks(client_id, is_active);
CREATE INDEX idx_payment_blocks_created_at ON payment_blocks(created_at);
```
