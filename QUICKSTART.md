# ПланФакт API — QUICKSTART для AI-агента

Этот файл — короткий technical index. Канонические правила поведения, budgets, router и кэш находятся в `README.md`. Базовая бизнес-логика (методы, даты, отчёты, факт/план) и бизнес-семантика — в `USE_CASES.md`. Доменные technical details вынесены в `OPERATIONS.md`, `REPORTS.md`, `BUDGETS.md`, `DEALS.md`, `LOOKUPS.md`, `DOCUMENTS.md`.
Для точных query/body-параметров и возможностей server-side фильтрации приоритет у официального `apidoc.planfact.io`; этот файл фиксирует только общие технические правила и маршрутизацию по файлам.

Важно: правила оформления локальных HTML-отчетов и страниц, включая палитру `app.planfact.io` и русскоязычную выдачу по умолчанию, зафиксированы в `README.md` как часть слоя `delivery`.

## 1. Подключение

- Base URL: `https://api.planfact.io`
- Auth: заголовок `X-ApiKey`
- Обязательные заголовки: `Accept: application/json`, `Content-Type: application/json`
- Источник ключа по умолчанию: `.env` в рабочей папке, переменная `PLANFACT_API_KEY`

Если `.env` отсутствует или значение пустое, агент должен остановиться и попросить пользователя настроить `.env` по образцу `.env.example`. Не просить вставлять ключ в чат.

Минимальный пример:

```bash
curl -s -G "https://api.planfact.io/api/v1/businessmetrics/accountbalance" \
  --data-urlencode "filter.currentDate=2026-03-30" \
  -H "X-ApiKey: <KEY>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json"
```

## 2. Формат ответа и ошибки

Все endpoint'ы возвращают общую обёртку:

```json
{
  "data": { "...": "..." },
  "isSuccess": true,
  "errorMessage": null,
  "errorCode": null,
  "errorCodeTitle": null,
  "errors": null
}
```

Для списков `data` обычно содержит:

```json
{
  "items": [],
  "total": 0,
  "deletedItems": [],
  "totalDeleted": 0
}
```

Правила:

- всегда сначала проверяй `isSuccess`;
- если `isSuccess == false`, читай `errorMessage` и `errors`;
- не повторяй запрос вслепую только потому, что ответ неожиданной формы.

Типовые причины ошибок:

- невалидный или просроченный API key;
- неверный формат даты;
- несуществующий ID;
- превышение лимитов.

## 3. HTTP 429 и write-запросы

В один момент может выполняться только один write-запрос (`POST`, `PUT`, `DELETE`) в бизнесе. Параллельные write могут вернуть HTTP `429`.

- write-запросы выполнять строго последовательно;
- при `429` подождать `2–5` секунд и повторить;
- не повторять больше `3` раз;
- если `429` сохраняется, сообщить пользователю.

На `GET` это ограничение не распространяется.

## 4. Общие технические правила

Для lookup, server-side фильтров и domain-specific caveats открывай соответствующий файл:

- `LOOKUPS.md` — справочники и `filter-first lookup`
- `OPERATIONS.md` — `/operations`, `/operations/list`, `operationDate`, `calculationDate`, `operationParts`
- `REPORTS.md` — `BusinessMetrics` и `BizInfos`
- `DEALS.md` — сделки
- `DOCUMENTS.md` — `invoice-documents`
- `BUDGETS.md` — бюджеты

### Пагинация

Обычные списковые endpoint'ы поддерживают:

| Параметр | По умолчанию | Макс  |
| -------- | ------------ | ----- |
| `offset` | 0            | —     |
| `limit`  | 10000        | 10000 |

Правила:

- если `total > offset + limit`, догружай страницы через `offset`;
- если `total > 20 000`, не загружай всё молча — сначала предупреди пользователя;
- исключение: не рассчитывай на `offset` и `limit` как на способ уменьшить ответ `/operations` на `api.planfact.io`.

### `value` vs `valueInUserCurrency`

- `value` — сумма в валюте счёта или части операции;
- `valueInUserCurrency` — сумма в валюте пользователя.

Для любых агрегаций, сводок и сравнений по нескольким валютам использовать `valueInUserCurrency`. `value` использовать только для показа суммы в исходной валюте.

### Boolean flags

Для boolean-полей `false` — это значимое значение, а не «пусто».

- для `isCalculationCommitted`, `isCommitted`, `closed` и похожих флагов не подставлять fallback через `// true`;
- в `jq` выражение вида `.isCalculationCommitted // true` опасно: если поле равно `false`, результатом станет `true`;
- для accrual-фильтрации использовать явные проверки: `.isCalculationCommitted != false`, `.isCalculationCommitted == true`, `.isCalculationCommitted == false`.

### Формат дат

**Правило для рабочего стенда: все даты в параметрах запросов передавать в формате `YYYY-MM-DD`.**

Это касается всех фильтров без исключения:
`operationDateStart`, `operationDateEnd`, `calculationPeriodDateStart`, `calculationPeriodDateEnd`, `filter.currentDate`, `periodStartDate`, `periodEndDate` и любых других date-параметров.

Примеры:

- `operationDateStart=2019-10-01`
- `filter.currentDate=2026-03-30`
- `filter.periodStartDate=2020-08-01`
- `filter.periodEndDate=2020-08-31`

⚠️ **Важно:** apidoc может показывать тип `date-time` и формат `YYYY-MM-DDTHH:MM:SS` для некоторых полей. На рабочем стенде это не работает — сервер возвращает ошибку `The field ... is invalid`. Всегда использовать `YYYY-MM-DD`. Формат `date-time` встречается только в **ответах** API, не в параметрах запросов.

Исключение, подтверждённое для budget write на `2026-04-14`: у `POST /api/v1/budgets` и `PUT /api/v1/budgets/{budgetId}` верхнеуровневые `startDate` / `endDate` действительно передаются как `date-time`, но одного swagger-типа недостаточно. Для этих полей нужно ориентироваться на live-template или уже успешный write-пример из этого аккаунта; в частности, `endDate` может валидироваться как **первый день последнего месяца бюджета**, хотя в `GET` тот же бюджет потом возвращается с последним днём месяца. Детали и preflight-правила → `BUDGETS.md`.

### Параллельные read-запросы

Независимые read-запросы (отчёты, остатки, справочники) выполнять **параллельно**, а не последовательно. Например, для дашборда `accountbalance` + `cashflow` + `opu` — три запроса одновременно, а не друг за другом.

### `POST` с JSON body через shell

Для `curl`-запросов с JSON body не полагайся на длинный inline `--data '{...}'`, если команда собирается в shell-строку агентом.

- по умолчанию предпочитай payload-файл и `--data-binary @payload.json`;
- это снижает риск сломанного JSON из-за quoting / escaping в shell;
- если API возвращает ошибку вида `Unexpected character encountered while parsing value...`, сначала подозревай не endpoint, а невалидный JSON-body;
- после такой ошибки не меняй маршрут запроса, пока не перепроверен сам body.

### Нормализация пользовательских периодов

Перед запросом всегда переводи естественный язык в точные границы периода.

Примеры:

- `за 2019 год` -> `2019-01-01` ... `2019-12-31`
- `с 2019 по 2021 год` -> `2019-01-01` ... `2021-12-31`
- `за март 2020` -> `2020-03-01` ... `2020-03-31`

Если строишь помесячный график, загрузи диапазон один раз и построй месячные buckets локально.

## 5. Навигация

Открывай доменный файл по основной сущности запроса:

| Файл                      | Когда открывать                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `USE_CASES.md`            | базовая модель: методы, даты, отчёты, факт/план, задолженность, суммы; бизнес-семантика                                  |
| `OPERATIONS.md`           | типы операций (справочник), список операций, text search, accrual по `operationParts`, create / update / delete операций |
| `REPORTS.md`              | `BusinessMetrics` и `BizInfos` (v1): остатки, cash-history, простой ДДС, Платёжный календарь                             |
| `REPORTS_V2.md`           | ОПУ и ДДС v2, выручка / прибыль / расходы за период или по проектам, profit-метрики                                      |
| `BUDGETS.md`              | бюджеты, `БДДС`, `БДР`                                                                                                   |
| `DEALS.md`                | сделки, bind / unbind операций, прибыль и рентабельность сделки                                                          |
| `LOOKUPS.md`              | справочники, `filter-first lookup`, архивация / удаление / объединение сущностей справочников                            |
| `OPERATION_CATEGORIES.md` | иерархия учётных статей, тип статьи (денежная/неденежная), семантика выручки и P&L                                       |
| `BALANCE.md`              | баланс / финансовое положение на дату, `POST /api/v1/accounting/balance/table`                                           |
| `DOCUMENTS.md`            | `invoice-documents` и document endpoints                                                                                 |

Быстрый выбор data source:

- что такое тип операции, его нюансы / список операций / accrual-реконструкция -> `OPERATIONS.md`
- **ОПУ (P&L) или ДДС с детализацией**, выручка / прибыль / расходы за период, по проектам -> `REPORTS_V2.md`
- detail-trends (sparkline/попап тренда) -> `REPORTS_V2.md`; **не добавлять к обычному дашборду или отчёту**
- остатки, cash-history, простой cashflow, структура доходов/расходов, Платёжный календарь -> `REPORTS.md`
- budget entity, БДДС, БДР -> `BUDGETS.md`
- сделка, прибыль / рентабельность сделки -> `DEALS.md`
- `ID` из справочника, архивация / удаление / объединение справочника -> `LOOKUPS.md`
- дебиторка / кредиторка / долг -> `USE_CASES.md` + `OPERATIONS.md`
- классификация статьи, scope выручки или P&L -> `OPERATION_CATEGORIES.md`
- баланс / финансовое положение на дату -> `BALANCE.md`
- счет на оплату или PDF -> `DOCUMENTS.md`

Contract-first:

- exact query/body-параметры сначала проверяй в official `apidoc.planfact.io`;
- локальные доменные файлы нужны для policy, routing, known caveats и business-safe defaults;
- если runtime-ответ API расходится с contract, честно называй расхождение и не додумывай молча.
