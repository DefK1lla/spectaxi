# Конечный автомат заказа и платежа (MVP)

## 1) Цель

Переходы статусов по `USER_SCENARIOS.md`. Согласованность заказа с кандидатом, назначением и платежом — `ORDER_CONSISTENCY.md`.

## 2) Состояния заказа

- `draft` — сохранён, запрос не отправлен, в поиске исполнителей не участвует.
- `published` — идёт поиск исполнителя: кандидата ещё нет, ждут первое «принять» или клиент выбирает следующего. Сюда же заказ **возвращается**, если матч сорвался **до** фиксации сделки (`scheduled` / `in_progress`).
- `in_negotiation` — запрос принят, контакты открыты. Заказчик правит детали, исполнитель жмёт «подтвердить условия» (срок **1 сутки**). Статуса `assigned` нет: сумму считает система.
- `awaiting_payment` — условия подтверждены, режим `secure_deal`, холд ещё не успешен. При `direct_payment` этого статуса нет.
- `scheduled` — **только плановый**: условия подтверждены (и при сделке — оплата прошла), ждём `planned_start_at`. Работа ещё не началась. У срочного этого статуса нет.
- `in_progress` — работа идёт фактически. Срочный — сразу после условий/оплаты. Плановый — автоматически с наступлением `planned_start_at` (из `scheduled`). Выход: обе стороны подтвердили исполнение или спор (отмена кнопкой на этом статусе нельзя).
- `completed` — обе подтвердили исполнение (или автоподтверждение молчащего). Отмены нет. Спор и отзывы доступны.
- `disputed` — есть хотя бы один спор со статусом `open` (на заказ может быть история из нескольких закрытых споров). Пользователи не отменяют. Закрывает админ.
- `cancelled` — полная отмена клиентом до работы, отказ от черновика, отмена планового на `scheduled`, системная отмена (исполнитель не найден), отмена админом, либо исход спора.

## 3) Возврат на поиск (пока сделка не зафиксирована)

Пока заказ не в `scheduled` и не в `in_progress`, срыв матча **не хоронит** заказ: тот же `orders`, статус `published`, клиент ищет другого. Полную отмену делает только клиент (или система / админ).

Возврат на поиск:

- отказ исполнителя на запросе;
- таймаут 5 минут (не ответил = отказ);
- автоотказ: исполнитель принял другой **срочный** заказ (раздел 6.1);
- клиент снял запрос (`withdrawn`);
- отклонение партнёра любой стороной на `in_negotiation` или `awaiting_payment`;
- исполнитель не подтвердил условия за 1 сутки;
- клиент не оплатил безопасную сделку за 1 сутки.

После `scheduled` или `in_progress` заказ в `published` не возвращается.

## 4) Допустимые переходы

- `draft -> published` — «опубликовать»: заказ в поиске **без кандидата**; запрос конкретной машине — отдельным действием
- `draft -> cancelled` — отказ от черновика
- `published -> in_negotiation` — «принять запрос» до 5 минут
- `published -> cancelled` — отмена клиентом без причины; **системная отмена** «исполнитель не найден» (раздел 4.2); отмена админом. Ожидающий кандидат, если есть, закрывается как `withdrawn`, исполнителю уведомление
- `in_negotiation -> in_negotiation` — заказчик сохранил правку (`details_version++`, сумма по правилам снимка ставки — `PRODUCT_FOUNDATION.md` «Цена заказа», сброс подтверждения, дедлайн подтверждения условий заново +1 сутки)
- `in_negotiation -> published` — отклонение партнёра (любая сторона), таймаут подтверждения условий
- `in_negotiation -> cancelled` — отмена **клиентом** с причиной; отмена админом
- `in_negotiation -> awaiting_payment` — «подтвердить условия», `secure_deal`
- `in_negotiation -> in_progress` — «подтвердить условия», `direct_payment`, **срочный**
- `in_negotiation -> scheduled` — «подтвердить условия», `direct_payment`, **плановый**
- `awaiting_payment -> in_negotiation` — заказчик изменил детали: пометить `pending`-попытку `abandoned` (или вернуть уже поступившие средства `funds_secured`), перевести прежнюю сделку в `superseded`, `details_version++`, исполнителю снова подтверждать
- `awaiting_payment -> published` — отклонение партнёра (любая сторона; `pending`-попытку → `abandoned`, при `funds_secured` — возврат); таймаут 1 сутки без оплаты (`pending` → `abandoned`, штраф клиенту `−3` только если попыток не было или явный отказ, без штрафа при банковской/технической ошибке)
- `awaiting_payment -> in_progress` — оплата подтверждена (`funds_secured`), **срочный**
- `awaiting_payment -> scheduled` — оплата подтверждена (`funds_secured`), **плановый**
- `awaiting_payment -> cancelled` — отмена **клиентом** с причиной (`pending` → `abandoned`, при `funds_secured` — возврат); отмена админом
- `awaiting_payment -> disputed` — **только** аварийная эскалация при неразрешимом расхождении БД и провайдера (`reconciliation_required`)
- `scheduled -> in_progress` — наступил `planned_start_at` (джоба, без кнопки)
- `scheduled -> cancelled` — отмена **любой стороной** с причиной до начала; отмена админом; при `secure_deal` запускается полный возврат (`refund_pending` → `refunded`)
- `in_progress -> completed` — оба подтвердили исполнение (или автоподтверждение через 1 сутки после первого); для `secure_deal` фиксируются `completed_at`, `dispute_window_ends_at = completed_at + 48h`, `payout_eligible_at = dispute_window_ends_at` (деньги остаются на балансе сделки до окончания окна спора)
- `in_progress -> disputed` — спор (в т.ч. если исполнитель не вышел — решает клиент)
- `in_progress -> cancelled` — только отмена админом (пользователи — через спор)
- `completed -> disputed` — спор или апелляция
- `cancelled -> disputed` — только апелляция
- `disputed -> completed` | `cancelled` | `in_progress` | `scheduled` — только админка

Нельзя:

- спор из `draft` / `published` / `in_negotiation` / `awaiting_payment` / `scheduled`;
- полная отмена исполнителем на `in_negotiation` / `awaiting_payment` (у него только «отклонить партнёра»);
- отмена кнопкой из `in_progress`, `completed`, `disputed`;
- вернуть заказ в `published` из `scheduled` / `in_progress` и дальше — **кроме** админского пути: блокировка исполнителя или отзыв его лицензии (`SERVICE_RULES.md`: заказы до старта `scheduled` / `awaiting_payment` → `published` + возврат средств; заказы уже в `in_progress` → принудительно `disputed` для разбора фактического выполнения);
- «подтвердить условия» с устаревшим `details_version` (`409 STALE_ORDER_DETAILS`).

Не меняют статус заказа (остаётся `published`):

- отказ или таймаут 5 минут на первом запросе → кандидат закрыт; исполнителю **−3** за таймаут;
- автоотказ (исполнитель принял другой срочный заказ) → кандидат закрыт, штрафа нет;
- клиент снял запрос до ответа → `withdrawn`;
- клиент правит фильтр заказа, пока нет ожидающего кандидата.

`409 INVALID_STATE_TRANSITION`
`409 ORDER_NO_LONGER_RELEVANT`
`409 CANCEL_NOT_ALLOWED`
`409 DISPUTE_NOT_ALLOWED`
`409 APPEAL_LIMIT_REACHED` / `409 APPEAL_NOT_ALLOWED`
`409 PAYOUT_METHOD_REQUIRED` / `409 PLANNED_WINDOW_EXCEEDS_DEAL_TTL` / `409 SECURE_DEAL_AMOUNT_LIMIT_EXCEEDED`

### 4.1) Плановый заказ: `scheduled` и старт работ

После «подтвердить условия» / оплаты плановый заказ идёт в **`scheduled`**, не в `in_progress`:

- `direct_payment` → сразу `scheduled`;
- `secure_deal` → `awaiting_payment` → после подтверждения оплаты провайдером (`funds_secured`) → `scheduled`.

Пока статус `scheduled` (до `planned_start_at`), обе стороны могут **отменить заказ с причиной** (стадия `planned_before_start`, `CANCELLATION_REASONS.md`) → `cancelled`, при сделке оформляется полный возврат (`refund_pending` → `refunded`). Отменил исполнитель — клиенту уведомление с «искать снова?».

В момент `planned_start_at` джоба переводит `scheduled` → `in_progress` **без кнопки**. Спор на `scheduled` нельзя. Если исполнитель не вышел на объект после старта — клиент сам решает (в т.ч. открыть спор из `in_progress`).

У срочного статуса `scheduled` нет: после условий/оплаты сразу `in_progress`, окна отмены до «начала» нет.

### 4.2) Исполнитель не найден

Заказ в `published` без ожидающего кандидата автоматически отменяется системой:

- срочный — через **24 часа без активности клиента** по этому заказу: `search_activity_at` обновляется при входе в `published`, при каждой отправке запроса исполнителю и при правке заказа; отказ исполнителя таймер не сбрасывает, следующий запрос клиента — сбрасывает;
- плановый — при наступлении `planned_start_at`; если в этот момент есть кандидат `notified`, ждём его исход (≤ 5 минут), затем отменяем, если заказ всё ещё `published`.

`cancelled_by_role = system`, причины нет, штрафа нет, клиенту уведомление с «искать снова?».

## 5) Финансовые автоматы (`secure_deal`)

В `direct_payment` финансовых записей нет (логически `not_required`). Для `secure_deal` вместо одного общего статуса используются четыре раздельные сущности, соответствующие объектам API ЮKassa ([Deals](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/deals), [Payments](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/payments), [Refunds](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/refunds), [Payouts](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/payouts)):

1. **Сделка (`payment_deals.status`):**
   - `creating` → `open` (сделка создана у провайдера; `fee_moment = deal_closed`);
   - `funds_secured` (оплата подтверждена провайдером, деньги на балансе сделки);
   - `payout_eligible` (заказ `completed`, запущен 48-часовой таймер окна спора до `payout_eligible_at`);
   - `dispute_frozen` (открыт спор — выплата заблокирована до решения админа);
   - `payout_pending` → `paid_out` → `closed` (получено `deal.closed`);
   - `payout_failed` (выплата отклонена провайдером — требуется обновление карты / повтор);
   - `refund_pending` → `refunded` → `closed` (полный возврат клиенту);
   - `refund_failed` (возврат отклонён, напр. нехватка баланса обеспечения — алерт и ретрай админом);
   - `superseded` (заказ ушёл на другую `details_version` или в поиск/отмену до успешной оплаты);
   - `create_failed`, `expired` (истекла без оплаты), `expired_refunded_by_provider` (180 дней с оплатой), `reconciliation_required`.
2. **Попытка оплаты (`payment_attempts.status`):** `creating` → `pending` → `succeeded` | `canceled` | `create_failed` | `abandoned`.
3. **Попытка выплаты (`payout_attempts.status`):** `creating` → `pending` → `succeeded` | `canceled` | `create_failed`.
4. **Попытка возврата (`refund_attempts.status`):** `creating` → `pending` → `succeeded` | `canceled` | `create_failed`.

Механизм — «Безопасная сделка» через `PaymentProvider` валюты заказа (`order_pricing.currency` → `currencies.secure_deal_provider_code`). В MVP это ЮKassa / `RUB`: используется **`fee_moment = deal_closed`**, при создании платежа обязательно передаётся `deal.id` и `deal.settlements` (`type: "payout"`, сумма `seller_payout_amount_minor = computed_amount_minor`). Вознаграждение платформы (`platform_fee_amount_minor`) перечисляется площадке при закрытии сделки; при возврате до выплаты возвращается вся `amount_to_pay_minor`, а невозмещаемая эквайринговая комиссия провайдера (с НДС) покрывается с баланса обеспечения платформы ([документация ЮKassa по возвратам](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/refunds)).

Способы оплаты в Safe Deal ограничены правилами ЮKassa: карты, SberPay, ЮMoney — **СБП для приёма оплаты в Safe Deal недоступна** ([ограничения Safe Deal](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/payments)). Максимальная сумма платежа/выплаты — **150 000 ₽** (`15 000 000` копеек).

Режим расчёта клиент выбирает явно (две карточки) на экране отправки запроса. `secure_deal` при выключенном `secure_deal_enabled` → `409 SECURE_DEAL_DISABLED`; при отсутствии активного метода выплат у исполнителя → `409 PAYOUT_METHOD_REQUIRED`; при превышении 150 000 ₽ → `409 SECURE_DEAL_AMOUNT_LIMIT_EXCEEDED`; при выходе за TTL сделки → `409 PLANNED_WINDOW_EXCEEDS_DEAL_TTL`.

Платёж создаётся **после** «подтвердить условия», на `awaiting_payment`, когда клиент нажал «Оплатить». Сумма всегда `order_pricing.amount_to_pay_minor` (`computed_amount_minor + platform_fee_amount_minor`), клиент сумму не передаёт. Исполнителю выплачивается `seller_payout_amount_minor` (`computed_amount_minor`). Пока клиент не оплатил, у провайдера нет денег и **нечего возвращать**.

### 5.1) Связь Deal с Order и попытки оплаты

Принимается модель **1 `payment_deals` на 1 зафиксированную версию условий `(order_id, details_version)`** и `1..N` последовательных `payment_attempts` внутри неё. Основание: в ЮKassa к одной сделке может быть привязан только один платёж в статусе `pending`, `waiting_for_capture` или `succeeded`; после `canceled` можно привязать новую попытку к той же сделке ([документация ЮKassa](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/payments)). При изменении условий (`details_version++`) старая сделка переводится в `superseded` (в ЮKassa нет API ручного закрытия пустой сделки — она доживает TTL без денег, а возможный поздний `succeeded` от `abandoned`-попытки автоматически возвращается).

Инварианты:
- на один `deal_id` и на один `order_id` одновременно не больше **одной** `payment_attempts` в `creating` | `pending` | `succeeded` (кроме `abandoned`, которая ждёт финализации у провайдера);
- закрытие WebView / формы оплаты или возврат по deep link **не меняет статус на `failed`/`canceled`**: попытка остаётся `pending`, клиент видит экран ожидания и кнопку «Продолжить оплату» по прежнему `confirmation_url`;
- повтор `create-payment` с тем же `Idempotency-Key` или при живом `pending` возвращает тот же `payment_attempt_id` и `confirmation_url` без создания второго платежа;
- новая попытка создаётся **только** после подтверждённого статуса `canceled` или `create_failed` предыдущей попытки;
- отказ банка / провайдера (`canceled`) **не** меняет статус заказа: заказ остаётся `awaiting_payment` до дедлайна оплаты или иного действия.

### 5.2) Дедлайн, отмены, TTL 180 дней и правки на `awaiting_payment`

Истечение **наших** суток без оплаты → заказ **`published`** (поиск исполнителя). Если в этот момент была `pending`-попытка — она помечается `abandoned` (контролируется reconcile), а старая сделка `superseded`. Штраф клиенту `−3` (`payment_timeout`) начисляется **только если попыток оплаты не было или клиент явно отказался**; если клиент пытался платить и получил отказ банка / сбой провайдера — штраф **`0`**.

Правка деталей, отмена заказа или отклонение партнёра на `awaiting_payment`: если попытка ещё `pending` — помечается `abandoned` (с быстрой сверкой в reconcile); если оплата уже подтверждена (`funds_secured`) — запускается полный возврат (`refund_attempts`, `refund_pending` → `refunded`).

Срок жизни сделки у провайдера — **180 дней** ([документация ЮKassa](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/deals)). Для планового заказа при создании/правке/подтверждении проверяется условие: `planned_end_at + dispute_window (48h) + payout_buffer (7d) < now + deal_ttl (180d - 3d)`. При невыполнении `secure_deal` недоступен. Дополнительно отслеживается `provider_expires_at` (алерты за 14 и 7 суток); если сделка с деньгами закрыта ЮKassa по истечении 180 дней (`expired_refunded_by_provider`) → заказ `disputed`, алерт админу.

### 5.3) Создание платежа, восстановление после сбоя и reconcile

Порядок *intent-first*:
1. В одной транзакции (`SELECT ... FOR UPDATE` на `orders`) найти или создать `payment_deals` (`creating`) и `payment_attempts` (`creating`) с `idempotency_key` **до** вызова провайдера.
2. Вызвать провайдера (`POST /v3/deals` при необходимости → `POST /v3/payments` с `deal.id` и `deal.settlements`).
3. Записать `provider_deal_id` / `provider_payment_id` / `confirmation_url` и перевести в `open` / `pending`.

Если процесс упал между шагами 1 и 3: crash-reconcile опрашивает провайдера по `metadata` / `Idempotence-Key`, дозаписывает IDs либо переводит в `create_failed`. Webhook (IP allowlist + дедупликация по `dedup_key = "{provider}:{event}:{object_id}"` + обязательный `GET` объекта у провайдера) и reconcile используют **единый** сервис `PaymentStateApplier`.

**Операционный reconcile (~10 минут, `pg-boss`):**
- `creating` старше 2 мин (`deals` / `attempts` / `refunds` / `payouts`) → восстановление/фиксация `create_failed`;
- `abandoned` старше 2 мин → контроль исхода: `canceled` либо автовозврат при `succeeded`;
- `pending` оплаты старше 10 мин → `GET /v3/payments/{id}`;
- `pending` возврата/выплаты старше 5 мин → `GET /v3/refunds/{id}` / `GET /v3/payouts/{id}`;
- `payout_eligible`, где `payout_eligible_at <= now` и нет `open` спора → страхующий запуск выплаты;
- `funds_secured` / `dispute_frozen` старше 24 ч без движения или `provider_expires_at - now < 14 дн` → `GET /v3/deals/{id}`.

**Ежедневная финансовая сверка (daily job, раз в сутки):** запрашивает у ЮKassa транзакции/выплаты/возвраты за `T-1`, сверяет с БД суммы в копейках и статусы, сохраняет отчёт в `reconciliation_reports` и шлёт критический алерт при расхождении.

### 5.4) Поздний `payment.succeeded`

Если провайдер подтвердил успешную оплату (`payment.succeeded`), а заказ или сделка уже ушли из ожидания:
1. Заказ `awaiting_payment` и сделка `open` — нормальный путь: попытка → `succeeded`, сделка → `funds_secured`, заказ → `in_progress` (срочный) или `scheduled` (плановый).
2. Заказ `cancelled`, `published` или сделка `superseded` (клиент сменил условия) — **автовозврат** клиенту (создаётся `refund_attempt` с `reason_code = late_payment`), заказ **не** поднимается.
3. Любой другой статус заказа (`scheduled` / `in_progress` / `completed` / `disputed` для другой оплаты) — деньги автоматически не двигать; сделка → `reconciliation_required`, заказ → `disputed` (если ещё не там), критический алерт админу.

### 5.5) Отложенная выплата, 48ч окно спора и закрытие спора

1. Обе стороны подтвердили исполнение (или автоприёмка через 24ч) → заказ **`completed`**, фиксируются `completed_at` и `payout_eligible_at = completed_at + 48h`, сделка → `payout_eligible`. Выплата сразу **не запускается**.
2. В течение **48 часов** деньги лежат на балансе сделки. Клиент (или исполнитель) может открыть спор (`POST /orders/{id}/disputes`). При открытии спора сделка атомарно переходит в `dispute_frozen`, выплата блокируется.
3. Если за 48 часов спор не открыт — фоновая задача создаёт `payout_attempt` (`POST /v3/payouts` на активный `payout_token` исполнителя) → `payout_pending` → по `payout.succeeded` сделка переходит в `paid_out` → `closed`.
4. При отклонении выплаты (`payout.canceled`) сделка переходит в `payout_failed` (при ошибке карты `executor_payout_methods` → `invalidated`), исполнитель уведомляется, обновляет карту и инициирует повторную выплату с новым `Idempotency-Key`.
5. После `paid_out` платформа **больше не двигает деньги** через провайдера (возврат невозможен ни через провайдера, ни «из кармана» платформы; компенсации отложены — `PRODUCT_FOUNDATION.md` §17). В UI после выплаты запрещено обещать возврат.
6. После истечения 48ч окна на `completed` открыть новый спор с возвратом денег нельзя (`409 DISPUTE_WINDOW_EXPIRED`). Спор с `in_progress` окном по суткам не режется.

`direct_payment`: платформа денег не держала и не возвращает. Спор и санкции — только по доказательствам в треде.

Chargeback банка клиента после `paid_out`: внешний инцидент → алерт мониторингу и админу, ручной разбор.

Закрытие спора админом:
- сделка в `dispute_frozen` (`funds_secured` до выплаты) — админ может **целиком** выплатить исполнителю (`payout_attempt`) или **целиком** вернуть клиенту (`refund_attempt`); либо вернуть заказ в `in_progress`/`scheduled` (разморозка сделки обратно в `funds_secured`);
- сделка уже `paid_out` — денег не трогать, только статус и санкции при доказанной вине;
- платежа не было (`direct_payment` или не оплачен) — денег нет; исход — статус + санкции.

**Отложено** (`PRODUCT_FOUNDATION.md` §17): частичный возврат, частичная выплата, пересчёт неполного объёма — до спроса после запуска полного money-path.

## 6) Кандидаты, версии, повтор

На один заказ не более одного кандидата `notified`. Статуса `viewed` нет: открытие из уведомления ничего не меняет. Принял — принял, отказал — отказал, не ответил за 5 минут — это отказ.

Статусы кандидата: `notified`, `accepted`, `declined`, `auto_declined`, `expired`, `withdrawn`, `negotiation_rejected`, `terms_expired`.

Повтор тому же исполнителю на этот заказ:

- нельзя после `declined`, `auto_declined`, `expired`, `negotiation_rejected`, `terms_expired` (отказ, автоотказ, не ответил, не подтвердил — скрыт по заказу);
- можно после `withdrawn` (клиент сам снял).

Первый ответ: `response_deadline_at = notified_at + 5 минут`. Плановый заказ — тот же таймер.

Подтверждение условий: `terms_confirm_deadline_at = момент входа в in_negotiation + 1 сутки` (сбрасывается при правке деталей). После дедлайна ещё **30 секунд форы** на `confirm-terms` (раздел 7). Если и фора вышла — кандидат `terms_expired`, заказ `published`, исполнитель скрыт, исполнителю **−3**.

`details_version` начинается с 1 при переходе в `in_negotiation`. Правка заказчика: +1; `computed_amount` = сохранённый `unit_rate × quantity` (ставку с машины заново не берём, кроме смены `pricing_type` — тогда новый снимок ставки). Исполнителю уведомление. «Подтвердить условия» передаёт `details_version`; несовпадение — `409 STALE_ORDER_DETAILS`. Изменение ставок исполнителем на машине само по себе заказ не трогает. Подробнее — `PRODUCT_FOUNDATION.md` «Цена заказа».

`order_assignment` при «подтвердить условия» (активная строка). При возврате на поиск назначение **не удаляется** — ставится `released_at` (`ORDER_CONSISTENCY.md`).

`execution_confirmed_by_client_at` / `execution_confirmed_by_executor_at`: когда оба не null — `completed`. Если один подтвердил, второй молчит 1 сутки — автоподтверждение. `execution_confirm_deadline_at` = время **первого** из двух подтверждений + 1 сутки; это внутренний таймер для автоприёмки, пользователю не показывается и к отзывам не относится. Если до истечения таймера открыт спор — таймер отменяется, заказ `disputed`.

Repeat: с `cancelled`; с `completed` после фиксации исполнения. С `published` после срыва матча repeat не нужен — это тот же заказ.

### 6.1) Несколько запросов одному исполнителю

Жёсткого календаря нет (**отложено** — `PRODUCT_FOUNDATION.md` §17): окна работ задаёт заказчик (`planned_start_at` / `planned_end_at`), пересечение → предупреждение при accept/confirm-terms, не отказ (`SEARCH_ALGORITHM.md` §6). В выдаче занятые по окнам скрыты. Одному исполнителю всё ещё могут висеть несколько `notified` от разных клиентов, если окна не пересеклись с его занятостью. Флаг «принимаю срочные заказы» и автоотказ срочных — на уровне **исполнителя**, не машины.

Исполнитель принял **срочный** заказ:

- все его остальные ожидающие (`notified`) запросы по **срочным** заказам — по любой его машине — → `auto_declined`;
- клиентам этих заказов уведомление: исполнитель отказался;
- их заказы остаются `published`, поиск продолжается; этот исполнитель по ним скрыт;
- ожидающие запросы по **плановым** заказам не трогаем — висят до ответа исполнителя или до 5-минутного таймаута.

Исполнитель принял **плановый** заказ — остальные запросы (срочные и плановые) не трогаем.

Штрафа за `auto_declined` нет. Флаг «принимаю срочные заказы» при этом **не меняется**: снимает и ставит его только сам исполнитель.

## 7) Что если два действия сразу

Два пользователя (или пользователь и таймер/платёж) могут нажать почти одновременно. Сервер берёт заказ в блокировку (`SELECT … FOR UPDATE`, см. `TECH_STACK.md`) и применяет правила ниже. Проигравшей стороне — `409 ORDER_NO_LONGER_RELEVANT` или `409 INVALID_STATE_TRANSITION`.

| Ситуация                                                                                          | Кто побеждает                                        | Итог                                                                                                                                         |
| ------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Исполнитель «Принять» и клиент снимает запрос / отменяет заказ на `published`                     | **Клиент**                                           | Запрос `withdrawn` или заказ `cancelled`; принятие **не** засчитывается                                                                      |
| Исполнитель «Отказаться» и истекли 5 минут                                                        | **Таймер**                                           | Кандидат всегда `expired` (не `declined`); заказ снова в поиске. Причина отказа в этой гонке не сохраняется                                  |
| Исполнитель «Подтвердить условия» и клиент отменяет / отклоняет партнёра на `in_negotiation`      | **Клиент**                                           | Отмена или возврат в поиск; подтверждение условий **не** засчитывается                                                                       |
| «Подтвердить условия» ровно на границе суток                                                      | **Фора 30 секунд** после `terms_confirm_deadline_at` | Внутри форы подтверждение ещё принимается; после форы — `terms_expired`, как выше                                                            |
| Клиент отменяет / отклоняет на `awaiting_payment` и почти сразу приходит `payment.succeeded` | **Кто успел сменить статус заказа первым**           | Уже описано в §5.4: отмена первой → попытка `abandoned` + автовозврат денег (`refund_attempt`); оплата первой → `in_progress` / `scheduled`, дальше отмена по правилам нового статуса |
| Клиент открывает спор ровно на границе 48 часов и запускается джоба выплаты | **Блокировка `orders` + `payment_deals` (`SELECT … FOR UPDATE`)** | Первый зашедший побеждает: спор переводит сделку в `dispute_frozen` (выплата отменяется); если выплата уже `payout_pending`, спор возвращает `409 DISPUTE_WINDOW_EXPIRED` |

Общее:

- на этапе «ещё можно передумать без работы» приоритет у **клиента** (строки 1 и 3 таблицы);
- 5-минутный отказ по времени всегда пишется как `expired`, даже если исполнитель в ту же секунду жал «Отказаться»;
- деньги: не ломаем §5.4 ради «всегда отмена» или «всегда оплата».

## 8) Диаграмма

```mermaid
stateDiagram-v2
    [*] --> draft: save_draft
    [*] --> published: send_request

    draft --> published: publish
    draft --> cancelled: discard_draft

    published --> in_negotiation: accept_request
    published --> cancelled: client_cancel_or_not_found

    in_negotiation --> published: reject_partner
    in_negotiation --> published: terms_timeout
    in_negotiation --> cancelled: client_cancel
    in_negotiation --> awaiting_payment: confirm_terms_secure
    in_negotiation --> in_progress: confirm_terms_direct_urgent
    in_negotiation --> scheduled: confirm_terms_direct_planned

    awaiting_payment --> in_negotiation: client_edits_details
    awaiting_payment --> published: reject_partner_or_unpaid
    awaiting_payment --> in_progress: funds_secured_urgent
    awaiting_payment --> scheduled: funds_secured_planned
    awaiting_payment --> cancelled: client_cancel
    awaiting_payment --> disputed: reconciliation_anomaly

    scheduled --> in_progress: planned_start_at
    scheduled --> cancelled: cancel_before_start

    in_progress --> completed: both_confirm_execution
    in_progress --> disputed: open_dispute

    completed --> disputed: dispute_or_appeal
    cancelled --> disputed: appeal

    disputed --> completed: admin_close
    disputed --> cancelled: admin_close
    disputed --> in_progress: admin_close
    disputed --> scheduled: admin_close
```

Отмена админом возможна из любого статуса, кроме `completed` (на диаграмме не показана).

## 9) Аудит

`order_status_events`: черновик, публикация, запрос, снятие, принять/отказ/таймаут/автоотказ, правки деталей, подтвердить условия, оплата (`funds_secured`), возврат (`refunded`), таймаут неоплаты (возврат в поиск), переход `scheduled` → `in_progress` по `planned_start_at`, отмена «исполнитель не найден», подтверждения исполнения, запуск окна спора 48ч, выплата (`paid_out`), спор, апелляция, отмена (клиент / плановый на `scheduled` / админ).

Рейтинг — `RATING_PLAN.md`. Таймаут 5 минут и таймаут подтверждения условий: исполнителю **−3**. Неоплата без попыток/при явном отказе: клиенту **−3** (при банковском/техническом сбое **0**). Автоотказ, «исполнитель не найден», отмена админом: **0**.

## 10) Feature-флаги

- `secure_deal_enabled` — включён с первого релиза. Выключение — аварийное: только `direct_payment`, нет `awaiting_payment`, переключатель на экране запроса скрыт.
- `executor_subscription_enabled` — в MVP **выключен**; включение требует оплаты подписки для приёма заказов.
