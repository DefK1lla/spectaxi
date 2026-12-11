# Доменная модель и ERD (MVP)

## 1) Цель

Минимальная модель MVP: без обязательной безопасной сделки, без внутреннего кошелька, без жёсткого календаря занятости (только окна заказа + мягкое предупреждение). Выровнена с `USER_SCENARIOS.md`.

## 2) Сущности

### `users`

- `id`, `phone` (unique, логин), `full_name`;
- `current_mode` (`client` | `executor`) — единственное поле роли; задаётся при регистрации, меняется переключением;
- `contact_phone` (nullable);
- `telegram_url`, `whatsapp_url`, `max_url` (nullable);
- `messengers_json` (доп. пары `{ name, url }`);
- `rating_as_client`, `rating_as_executor` (внутренние, в UI нет);
- `blocked_at`, `blocked_reason` (nullable, бан админом);
- `created_at`, `updated_at`.

Нет `default_mode`, `is_client_enabled`, `is_executor_enabled`.

Для создания и принятия заказа: непустой `full_name` и хотя бы один канал из `contact_phone` / `telegram_url` / `whatsapp_url` / `max_url` / непустого `messengers_json`.

### `executor_profiles`

- `user_id` unique, `avatar_url`, `about`;
- `accepts_urgent_orders` (bool) — чекбокс «принимаю срочные заказы» на экране профиля; меняет только сам исполнитель;
- `subscription_status` (`none`, `active`, `paused`, `expired`);
- `subscription_expires_at` (nullable);
- `created_at`, `updated_at`.

Способы получения выплат вынесены в отдельную таблицу `executor_payout_methods` (1:N). Без активного метода выплат в `executor_payout_methods` нельзя оформить или подтвердить заказ с `secure_deal`. Удалить активный метод нельзя, пока есть незавершённые финансовые сделки (`open` на `awaiting_payment`, `funds_secured`, `payout_eligible`, `dispute_frozen`, `payout_pending`). Заменить карту на новую можно (старый метод помечается `deleted`/`replaced`, новый становится `active`).

Создаётся при регистрации в режиме исполнителя или при первом переключении на исполнителя.

`accepts_urgent_orders = false` скрывает исполнителя только из выдачи по срочным заказам; по плановым он виден. Система этот флаг не переключает.

Пока `executor_subscription_enabled = false`, статус подписки не ограничивает поиск.

### `license_types`

Справочник типов лицензии. Ведёт админ в админке.

- `id`;
- `code` unique — системное обозначение (например `B`, `C`, `CE`);
- `name_ru` — текст для интерфейса;
- `is_active`;
- `created_at`, `updated_at`.

### `machinery_categories`

Строка таблицы **и есть** конфиг типа транспорта. Отдельного JSON `license_config` нет. Создаёт и правит админ; сида стартовых типов нет.

- `id`;
- `code` unique — внутреннее системное обозначение типа транспорта;
- `name_ru` — текст для интерфейса;
- `license_type_id` — обязательная ссылка на `license_types`; без типа лицензии категорию не сохранить;
- `is_active`;
- `created_at`, `updated_at`.

Селект при создании машины — активные строки этой таблицы.

Смена `license_type_id` у категории: все лицензии исполнителей по этой категории (`approved` / `pending` / `rejected`) требуют новой подачи; машины категории выпадают из поиска, пока исполнитель не подаст документы заново и админ не одобрит.

### `pricing_types`

- `code` PK (`hour`, `shift`, `day`, `month`, `trip`, `km`);
- `name_ru`.

### `category_pricing_types`

- `category_id`, `pricing_type_code` — PK;
  какие тарифы разрешены типу. Источник истины для UI и API, не хардкод клиента.

### `machinery_units`

- `id`, `executor_profile_id`, `category_id`;
- `address_text`, `location_lat`, `location_lng`;
- `deleted_at` (nullable, мягкое удаление);
- `created_at`, `updated_at`.

Лимита единиц нет. Флага занятости на единице нет.

### `machinery_photos`

- `id`, `machinery_unit_id`, `url`, `sort_order`;
- `created_at`.

Файлы загружает исполнитель, в API с клиента URL не принимаются. У активной единицы минимум одно фото; последнее удалить нельзя. Аватар исполнителя — тоже файлом. Запись в объектное хранилище — через порт `ObjectStorage` (не прямой S3 SDK); детали — `TECH_STACK.md` § «Файлы», `BACKEND_STRUCTURE.md`.

### `executor_payout_methods`

Способы получения выплат исполнителем (карта физлица / самозанятого по [правилам ЮKassa Safe Deal](https://yookassa.ru/developers/solutions-for-platforms/safe-deal/integration/payouts); бизнес-карты не допускаются).

- `id`, `executor_profile_id` (FK), `provider_code` (`yookassa`);
- `method_type` (`bank_card` | `yoo_money` | `sbp` — в MVP `bank_card`);
- `payout_token` (синоним карты от ЮKassa, не PAN);
- `display_mask` (`•••• 1234`);
- `status` (`active` | `invalidated` | `deleted`);
- `invalidation_reason` (nullable, например `payout_canceled_by_bank`);
- `created_at`, `updated_at`.

Partial unique: `(executor_profile_id, provider_code) WHERE status = 'active'`.

### `currencies`

Справочник валют для тарифов, заказов и `secure_deal`. Провайдер оплаты/выплат выбирается по валюте.

- `code` PK — ISO 4217 (`RUB`, …);
- `minor_units` — число знаков после запятой (для `RUB` = 2);
- `is_active`;
- `secure_deal_provider_code` (nullable) — код адаптера `PaymentProvider` для безопасной сделки (`yookassa` для `RUB`); `null` = `secure_deal` в этой валюте недоступен;
- `created_at`, `updated_at`.

В MVP сидируется одна строка: `RUB` → `yookassa`. Новая страна/валюта = новая строка + адаптер провайдера, который умеет карты этой зоны.

### `machinery_pricing_rules`

- `id`, `machinery_unit_id`, `pricing_type`, `base_rate` (> 0), `currency` → `currencies.code`;
- `is_active`;
- unique активных `(machinery_unit_id, pricing_type)`.

`currency` должна быть `is_active`. В MVP UI и API принимают только `RUB`. Тариф принадлежит единице.

В поиске единица участвует только если: не удалена, подписка ок (если флаг), есть нужный тариф, лицензия категории `approved`, и для срочного поиска — `accepts_urgent_orders`.

### `executor_licenses`

Одна лицензия на пару исполнитель + категория (не на каждую машину). Лицензия нужна для каждого типа транспорта. Верифицирует **админ** (`SERVICE_RULES.md`).

- `id`;
- `executor_profile_id`;
- `category_id`;
- `license_type_id` (копия с категории на момент подачи; при смене типа лицензии у категории лицензия перестаёт считаться действительной);
- `status` (`pending`, `approved`, `rejected`);
- `reject_comment` (nullable);
- `reviewed_by_admin` (nullable);
- `created_at`, `updated_at`.

Срока действия / `expires_at` **нет**.

Уникально `(executor_profile_id, category_id)`. Документы — `executor_license_files`:

- `license_id`, `url`, `created_at`;
- `doc_kind`: `driver_license` (права) | `equipment_usage_right` (право пользования техникой — любой подходящий документ).

Для подачи на проверку нужны файлы обоих видов. Машину без `approved` сохранить можно, в поиске нет. Отзыв `approved` / блокировка пользователя — незавершённые заказы исполнителя → `published` + возврат холда (`SERVICE_RULES.md`).

### `orders`

- `status`: `draft`, `published`, `in_negotiation`, `awaiting_payment`, `scheduled`, `in_progress`, `completed`, `disputed`, `cancelled`;
- `client_user_id`, `category_id`, `settlement_mode` (`direct_payment` | `secure_deal`);
- `search_mode` (`urgent` | `planned`);
- `planned_start_at` (timestamptz, nullable; обязательно при `planned`, пусто при `urgent`) — начало окна работ; системно: автоотмена «исполнитель не найден» на `published`, перевод `scheduled` → `in_progress`, граница окна отмены на `scheduled`;
- `planned_end_at` (timestamptz, nullable) — **до какого момента** заказ должен быть завершён (задаёт заказчик). Обязателен при `planned` и строго позже `planned_start_at`. При `urgent` — опционально («нужно к …»). Окна занятости / предупреждения / фильтр поиска — `SEARCH_ALGORITHM.md` §6;
- `search_activity_at` (nullable) — последняя активность в поиске: вход в `published`, отправка запроса исполнителю, правка заказа клиентом. Точка отсчёта 24 часов бездействия для автоотмены срочного;
- `details_version` (int, default 1);
- `address_text`, `location_lat`, `location_lng`, `description` (nullable);
- `terms_confirm_deadline_at` (nullable; вход в `in_negotiation` + 1 сутки, сброс при правке деталей);
- `payment_deadline_at` (nullable; «подтвердить условия» + 1 сутки при `secure_deal`);
- `execution_confirmed_by_client_at`, `execution_confirmed_by_executor_at`;
- `execution_confirm_deadline_at` (nullable) — внутренний таймер автоприёмки: время первого из двух подтверждений «работа выполнена» + 1 сутки;
- `completed_at` (nullable) — момент перехода в `completed`;
- `dispute_window_ends_at` (nullable) — `completed_at + 48 hours` (окно спора после завершения);
- `payout_eligible_at` (nullable) — момент разблокировки выплаты (`= dispute_window_ends_at` для `secure_deal`);
- `payment_timeout_fault_exempt` (bool, default false) — не штрафовать клиента при банковском/техническом сбое оплаты;
- `cancel_*`, `cancelled_by_user_id`, `cancelled_by_role` (`client` | `executor` | `system` | `admin`);
- `repeated_from_order_id`;
- `created_at`, `updated_at`.

Нет статуса `assigned`. Окно работ — `planned_start_at` / `planned_end_at` (см. выше); жёсткого запрета пересечений нет.

### `fee_configs`

Версионируемые тарифы сервисного сбора платформы (вместо жёстко зашитого процента в коде/env).

- `id`, `currency` → `currencies.code`, `settlement_mode` (`secure_deal`), `version` (int);
- `platform_fee_bps` (int — базисные пункты, напр. `600` = 6.00%);
- `min_fee_minor` (bigint, `>= 0`);
- `max_secure_deal_amount_minor` (bigint — лимит одной сделки у провайдера; для ЮKassa `15000000` = 150 000 ₽);
- `provider_expected_acquiring_bps` (int — ориентир эквайринга провайдера с НДС для контроля маржи);
- `effective_from`, `effective_to` (nullable), `is_active`, `created_at`.

### `order_pricing`

Один к заказу. Сумму считает сервер **строго в целых минорных единицах (`BIGINT`, копейки)** без float/`number`.

- `pricing_type`, `quantity` (> 0), `unit_rate_minor` (bigint), `computed_amount_minor` (`unit_rate_minor × quantity`), `currency` → `currencies.code`;
- `fee_config_id` (FK на `fee_configs`, nullable для `direct_payment`);
- `platform_fee_amount_minor` (bigint — сервисный сбор / вознаграждение платформы, `0` при `direct_payment`; округление вверх до копейки);
- `seller_payout_amount_minor` (bigint — сумма выплаты исполнителю `= computed_amount_minor`);
- `amount_to_pay_minor` (bigint `= computed_amount_minor + platform_fee_amount_minor` — итог клиента);
- `priced_at` — момент фиксации.

`secure_deal` допустим, только если у `currency` задан `secure_deal_provider_code`.

`unit_rate` копируется с машины при **отправке запроса** (снимок). Правка `quantity` пересчитывает только `computed_amount` от этого снимка. Смена `pricing_type` — новый снимок ставки с машины для нового типа. Смена ставок исполнителем на машине уже созданный `order_pricing` не меняет. См. `PRODUCT_FOUNDATION.md` «Цена заказа».

### `order_candidates`

- `id`, `order_id`, `executor_user_id`, `machinery_unit_id`;
- `candidate_status`: `notified`, `accepted`, `declined`, `auto_declined`, `expired`, `withdrawn`, `negotiation_rejected`, `terms_expired`;
- `notified_at`, `response_deadline_at` (`notified_at` + 5 минут);
- `accepted_at` (nullable);
- `reject_reason_code`, `reject_reason_text` (nullable);
- `created_at`, `updated_at`.

Статуса `viewed` нет. `auto_declined` — система закрыла запрос, потому что исполнитель принял другой срочный заказ; для клиента это отказ, штрафа исполнителю нет.

**Одна строка на пару** `(order_id, executor_user_id)` (unique в БД). Повторный запрос после `withdrawn` — **UPDATE** той же строки снова в `notified` (новые `notified_at` / дедлайн), не INSERT. После `declined` / `auto_declined` / `expired` / `negotiation_rejected` / `terms_expired` повтор запрещён — код не переводит строку обратно в `notified`.

На заказ не более одного `notified` (partial unique). Один исполнитель может одновременно быть `notified` по нескольким заказам. Assignment при «подтвердить условия»; при возврате на поиск **не удаляется** — помечается снятым. Согласованность статусов — `ORDER_CONSISTENCY.md`.

### `order_assignments`

История закреплений исполнителя за заказом (0..N строк).

- `id`, `order_id`, `executor_user_id`, `machinery_unit_id`;
- `released_at` (nullable) — `null` = активное назначение;
- `release_reason` (nullable) — кратко: `unpaid_timeout` | `partner_rejected` | `terms_expired` | `client_edit` | `planned_cancel` | `consistency_repair` | …;
- `created_at`.

Появляется при «подтвердить условия». Возврат в `published` / отмена до работы после назначения → `released_at`, строка остаётся. Новое подтверждение условий после нового матча — **новая** строка. На заказ не больше одного активного (`released_at IS NULL`).

### `order_status_events`

- `id`, `order_id`, `from_status`, `to_status`, `event_type`, `actor_user_id` (nullable), `payload_json`, `created_at`.

### `contact_exchange_events`

- `id`, `order_id`, `created_at` — фиксация, что контакты открыты (первое «принять»).

### `disputes`

На заказ — **0..N** споров (история претензий не затирается). Одновременно не больше **одного** `open`.

- `id`, `order_id` (FK, не unique);
- `opened_by_user_id` (nullable, если открыл провайдер);
- `reason_code`, `reason_text`;
- `status` (`open`, `closed`);
- `appeal_used` (bool);
- `closed_to_status`, `closed_by_admin`;
- `created_at`, `updated_at`.

Апелляция: **та же** строка снова `open`, `appeal_used = true`, сообщения продолжаются; не больше одной апелляции **на этот** спор. Новая независимая претензия после закрытия — **новая** строка `disputes` (если ещё можно открыть спор по правилам заказа). Обращения в поддержку не по заказу (баг приложения и т.п.) в MVP **не** моделируем.

### `dispute_messages` / `dispute_message_photos`

Сообщения спора (`author_kind`: client | executor | admin) и фото к сообщению.

### `reviews`

После `completed`, по одному отзыву каждой стороны.

- `order_id`, `from_user_id`, `to_user_id`, `author_role` (`client` | `executor`);
- `stars` (1–5), `body` (nullable);
- unique `(order_id, from_user_id)`.

Отзывы об исполнителе видны в поиске и профиле. Отзывы о клиенте — исполнителю в карточке входящего запроса как средняя оценка и число отзывов (без текста и контактов).

### `notifications`

- `id`, `user_id`, `type`, `payload_json`, `read_at` (nullable), `created_at`.

Прочтение не меняет статус кандидата.

### `rating_events`

Правила — `RATING_PLAN.md`.

- `id`, `user_id`, `role` (`client` | `executor`), `event_type`, `delta`, `order_id` (nullable);
- `status` (`applied` | `pending_admin`), `resolved_by_admin`, `resolved_at` (nullable) — для причины `other`;
- `created_at`.

### Финансовые таблицы (`secure_deal`): `payment_deals` / `payment_attempts` / `payout_attempts` / `refund_attempts` / `payment_webhook_events` / `payment_audit_logs` / `receipt_records` / `reconciliation_reports`

Вместо одной таблицы `payment_records` жизненный цикл денег разделён по сущностям API ЮKassa (`Deal`, `Payment`, `Payout`, `Refund`, `Receipt`) — см. `ORDER_STATE_MACHINE.md` §5.

- `payment_deals` (1 строка на зафиксированную пару `(order_id, details_version)`):
  - `id`, `order_id` (FK), `assignment_id` (FK `order_assignments`), `details_version` (int);
  - `currency`, `provider_code`, `provider_deal_id` (nullable), `fee_moment` (`deal_closed`);
  - `amount_to_pay_minor` (bigint), `seller_payout_amount_minor` (bigint), `platform_fee_amount_minor` (bigint);
  - `status`: `creating` | `open` | `funds_secured` | `payout_eligible` | `dispute_frozen` | `payout_pending` | `paid_out` | `refund_pending` | `refunded` | `closed` | `superseded` | `create_failed` | `payout_failed` | `refund_failed` | `expired` | `expired_refunded_by_provider` | `reconciliation_required`;
  - `idempotency_key` (unique), `provider_expires_at` (nullable), `funds_secured_at` (nullable), `payout_eligible_at` (nullable), `closed_at` (nullable), `created_at`, `updated_at`.
- `payment_attempts` (0..N попыток оплаты клиента в рамках `payment_deals`):
  - `id`, `deal_id` (FK), `order_id` (FK), `currency`, `provider_code`, `provider_payment_id` (nullable), `confirmation_url` (nullable), `payment_method_type` (nullable);
  - `amount_minor` (bigint), `status`: `creating` | `pending` | `succeeded` | `canceled` | `create_failed` | `abandoned`;
  - `cancellation_party` (nullable), `cancellation_reason` (nullable), `idempotency_key` (unique), `client_return_url`, `expires_at` (nullable), `succeeded_at` (nullable), `created_at`, `updated_at`.
- `payout_attempts` (0..N попыток выплаты исполнителю):
  - `id`, `deal_id` (FK), `order_id` (FK), `executor_user_id` (FK), `payout_method_id` (FK `executor_payout_methods`);
  - `currency`, `provider_code`, `provider_payout_id` (nullable), `amount_minor` (bigint);
  - `status`: `creating` | `pending` | `succeeded` | `canceled` | `create_failed`;
  - `failure_party` (nullable), `failure_reason` (nullable), `idempotency_key` (unique), `triggered_by` (`auto_job` | `admin` | `executor_retry`), `triggered_by_admin_id` (nullable), `succeeded_at` (nullable), `created_at`, `updated_at`.
- `refund_attempts` (0..N попыток возврата клиенту):
  - `id`, `deal_id` (FK), `payment_attempt_id` (FK), `order_id` (FK), `currency`, `provider_code`, `provider_refund_id` (nullable), `amount_minor` (bigint);
  - `status`: `creating` | `pending` | `succeeded` | `canceled` | `create_failed`;
  - `reason_code`, `failure_party` (nullable), `failure_reason` (nullable), `idempotency_key` (unique), `triggered_by` (`system` | `client` | `executor` | `admin`), `triggered_by_user_id` (nullable), `succeeded_at` (nullable), `created_at`, `updated_at`.
- `payment_webhook_events`:
  - `id`, `provider_code`, `event_type`, `provider_object_id`, `dedup_key` (unique: `{provider_code}:{event_type}:{provider_object_id}`), `deal_id` (nullable), `raw_payload_json`, `source_ip`, `processing_status` (`received` | `verified` | `applied` | `ignored` | `failed`), `error_message` (nullable), `received_at`, `processed_at` (nullable).
- `payment_audit_logs`:
  - `id`, `order_id` (FK), `deal_id` (nullable), `entity_type`, `entity_id`, `action`, `actor_type`, `actor_id` (nullable), `old_status` (nullable), `new_status` (nullable), `metadata_json`, `created_at`.
- `receipt_records` (чеки 54-ФЗ на вознаграждение платформы через стороннюю кассу):
  - `id`, `deal_id` (FK), `payment_attempt_id` (nullable), `refund_attempt_id` (nullable), `receipt_type` (`payment` | `refund`), `amount_minor` (bigint), `provider_receipt_id` (nullable), `status` (`pending` | `succeeded` | `canceled`), `idempotency_key` (unique), `created_at`, `updated_at`.
- `reconciliation_reports`:
  - `id`, `provider_code`, `report_date`, `status` (`ok` | `mismatch`), `checked_count`, `mismatches_json`, `created_at`.

### `idempotency_keys`

Хранение клиентских `Idempotency-Key` для money-мутаций, кроме ключей `create-payment` (на `payment_attempts`), `payout_attempts` и `refund_attempts`: cancel / reject на `awaiting_payment`, confirm-execution, payout retry, admin dispute close / refund retry / cancel (`API_CONTRACT_MVP.md` §8.0).

- `id`, `user_id` или `admin_user_id` (кто вызвал), `key` , `route` (стабильный путь операции), `request_hash` (хэш тела);
- `response_code`, `response_body` (для replay);
- `created_at`, `expires_at`.

Unique `(actor_type, actor_id, route, key)`.

### `admin_users`

Админы — отдельные учётные записи, не пользователи приложения.

- `id`, `email` unique, `password_hash`;
- `totp_secret` — второй фактор (приложение-аутентификатор);
- `is_active`, `last_login_at` (nullable);
- `created_at`, `updated_at`.

`reviewed_by_admin`, `closed_by_admin`, `resolved_by_admin` и автор `admin` в `dispute_messages` ссылаются на `admin_users.id`.

### `auth_codes`

Коды входа по телефону.

- `id`, `phone`, `code_hash`, `channel` (`telegram` | `sms`);
- `attempts` (неверные вводы), `expires_at`, `used_at` (nullable);
- `created_at`.

Лимиты частоты запросов кода считаются по этой таблице (на номер) и по IP.

Перед `request-code` (и уже при вводе номера) API отвечает, **есть ли OTP-провайдер под этот номер** — по конфигу адаптеров (Telegram Gateway / SMS и их правила покрытия), не по IP и не по хардкоду «списка стран» в приложении. Нет провайдера → регистрация/вход с этим номером недоступны.

### `refresh_tokens`

- `id`, `user_id`, `token_hash` unique, `expires_at`, `revoked_at` (nullable);
- `created_at`.

При блокировке пользователя все его refresh-токены отзываются.

### `push_devices`

- `id`, `user_id`, `expo_push_token` unique, `platform` (`ios` | `android`);
- `last_seen_at`, `created_at`.

Один пользователь — несколько устройств. Токен, который Expo вернул как недействительный, удаляется.

### `subscription_payments` (когда флаг подписки включён)

Платёж активации исполнителя, не холд заказа. Webhook → `subscription_status = active`.

## 3) ERD

```mermaid
erDiagram
    users ||--o| executor_profiles : has
    executor_profiles ||--o{ machinery_units : owns
    executor_profiles ||--o{ executor_licenses : licenses
    license_types ||--o{ machinery_categories : required_by
    license_types ||--o{ executor_licenses : copied_on_submit
    machinery_categories ||--o{ machinery_units : categorizes
    machinery_categories ||--o{ executor_licenses : requires
    machinery_categories ||--o{ category_pricing_types : allows
    pricing_types ||--o{ category_pricing_types : allowed_in
    pricing_types ||--o{ machinery_pricing_rules : used_by
    executor_profiles ||--o{ executor_payout_methods : payout_methods
    currencies ||--o{ machinery_pricing_rules : priced_in
    currencies ||--o{ fee_configs : fee_rules
    currencies ||--o{ order_pricing : order_in
    currencies ||--o{ payment_deals : paid_in
    fee_configs ||--o{ order_pricing : calculates
    machinery_units ||--o{ machinery_photos : has
    machinery_units ||--o{ machinery_pricing_rules : priced_by
    executor_licenses ||--o{ executor_license_files : docs

    users ||--o{ orders : creates
    machinery_categories ||--o{ orders : requested_category
    orders ||--|| order_pricing : has
    orders ||--o{ order_candidates : request_one_at_a_time
    orders ||--o{ order_assignments : assignment_history
    orders ||--o{ order_status_events : tracks
    orders ||--o{ contact_exchange_events : contact_shared
    orders ||--o{ disputes : dispute_history
    disputes ||--o{ dispute_messages : has
    dispute_messages ||--o{ dispute_message_photos : photos
    orders ||--o{ reviews : public_stars
    orders ||--o{ payment_deals : deals
    order_assignments ||--o| payment_deals : backed_by
    payment_deals ||--o{ payment_attempts : payment_tries
    payment_deals ||--o{ payout_attempts : payout_tries
    payment_deals ||--o{ refund_attempts : refund_tries
    payment_attempts ||--o{ refund_attempts : refunds
    executor_payout_methods ||--o{ payout_attempts : receives
    payment_deals ||--o{ receipt_records : fiscalizes
    orders ||--o{ payment_audit_logs : audits
    users ||--o{ notifications : inbox
    users ||--o{ rating_events : score_changes
    users ||--o{ reviews : writes
    payment_deals ||--o{ payment_webhook_events : updated_by
    users ||--o{ refresh_tokens : sessions
    users ||--o{ push_devices : devices
    users ||--o{ idempotency_keys : client_money_replay
    admin_users ||--o{ idempotency_keys : admin_money_replay
    admin_users ||--o{ executor_licenses : reviews
    admin_users ||--o{ disputes : closes
```

## 4) Инварианты

- Один аккаунт — клиент и исполнитель; UI от `current_mode`.
- Неограниченный парк; тарифы на единице; набор тарифов задаёт тип транспорта.
- Контакты скрыты до первого accept; минимум имя + один канал.
- У типа транспорта обязателен тип лицензии из справочника админа. Лицензия одна на категорию; без `approved` машины категории не в поиске. Смена типа лицензии у категории сбрасывает действительность лицензий и убирает машины из поиска.
- Свою технику заказать нельзя. Заблокированный не ищет и не принимает.
- Цена заказа = ставка × количество, не ручной ввод.
- Жёсткого календаря нет: занятость — мягко по окнам заказа (`SEARCH_ALGORITHM.md` §6). У `planned` обязательны начало и конец; у `urgent` конец опционален. Окно влияет на выдачу (скрытие занятых) и предупреждение при accept/confirm-terms; запрета принять нет.
- Срочный поиск показывает только `accepts_urgent_orders = true`; флаг меняет только исполнитель.
- На один заказ один ожидающий кандидат; одна строка кандидата на пару заказ×исполнитель; у одного исполнителя может быть несколько ожидающих запросов. Принял срочный — остальные срочные `auto_declined` (на уровне исполнителя, не машины).
- Пока заказ не в `scheduled` / `in_progress`, срыв матча возвращает заказ в поиск. После фиксации сделки поиск на этом заказе нельзя.
- Полную отмену до фиксации сделки делает только клиент; исполнитель до этого только отклоняет партнёра. Плановый на `scheduled` могут отменить обе стороны. На `in_progress` пользователи только через спор.
- `published` без кандидата протухает: срочный — 24 ч без активности клиента, плановый — дата начала.
- Не ответил за 5 минут = отказ (скрыт, повторно нельзя).
- Открытый спор отменяет таймер автоприёмки.
- Споров на заказ 0..N; одновременно не больше одного `open`. Спор — с `in_progress` / `completed` (не с `scheduled`).
- Деньги: источник истины — провайдер, выбранный по `currency`. Нет платежа — нет возврата провайдером. После `paid_out` админ деньги не двигает. Вход по телефону — только если есть OTP-провайдер под номер (`phone-support`).
- `secure_deal`: 1 `payment_deals` на версию условий `(order_id, details_version)`; на сделку 0..N `payment_attempts`, но не более одной активной попытки (`creating` | `pending` | `succeeded`) на сделку и на заказ; не более одной активной выплаты (`creating` | `pending` | `succeeded`) на сделку; не более одного активного возврата (`creating` | `pending` | `succeeded`) на попытку оплаты. Все намерения пишутся в БД с `idempotency_key` до вызова провайдера.
- Назначения: 0..N `order_assignments`, не больше одного с `released_at IS NULL`. Полная матрица со статусом заказа / кандидатом / оплатой — `ORDER_CONSISTENCY.md`.

## 5) Жёсткие ограничения БД

Источник переходов — `ORDER_STATE_MACHINE.md`. Матрица «заказ ↔ кандидат ↔ назначение ↔ платёж» — `ORDER_CONSISTENCY.md`. Здесь — что **обязано** жить в PostgreSQL (unique / partial unique / CHECK / FK), чтобы гонка или баг не записали ерунду. Остальное — код + sweeper.

Prisma/миграции должны отразить этот список один в один.

### 5.1) Unique и partial unique (обязательно)

| Ограничение                                                                                          | Зачем                                                  |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `users.phone` unique                                                                                 | логин                                                  |
| `currencies.code` PK; сид MVP: `RUB` → `yookassa`                                                    | валюта / провайдер                                     |
| `executor_profiles.user_id` unique                                                                   | один профиль исполнителя                               |
| `license_types.code` unique                                                                          | справочник                                             |
| `machinery_categories.code` unique                                                                   | справочник                                             |
| `category_pricing_types(category_id, pricing_type_code)` PK                                          | тарифы категории                                       |
| `machinery_pricing_rules`: partial unique `(machinery_unit_id, pricing_type) WHERE is_active`        | одна активная ставка типа                              |
| `executor_licenses(executor_profile_id, category_id)` unique                                         | одна лицензия на категорию                             |
| `order_pricing.order_id` unique                                                                      | ровно одна цена на заказ                               |
| `order_candidates(order_id, executor_user_id)` unique                                                | одна строка на пару; повтор после `withdrawn` = UPDATE |
| `order_candidates`: partial unique `order_id WHERE candidate_status = 'notified'`                    | один ожидающий запрос на заказ                         |
| `order_assignments`: partial unique `order_id WHERE released_at IS NULL`                             | одно активное назначение                               |
| `disputes`: partial unique `order_id WHERE status = 'open'`                                          | один открытый спор                                     |
| `reviews(order_id, from_user_id)` unique                                                             | один отзыв от стороны                                  |
| `executor_payout_methods`: partial unique `(executor_profile_id, provider_code) WHERE status = 'active'` | один активный способ выплат |
| `payment_deals(order_id, details_version)` unique | одна сделка на версию условий |
| `payment_deals(provider_code, provider_deal_id)` unique WHERE `provider_deal_id IS NOT NULL` | id сделки у провайдера |
| `payment_deals.idempotency_key` unique | идемпотентность создания сделки |
| `payment_attempts.idempotency_key` unique | replay `create-payment` |
| `payment_attempts`: partial unique `(deal_id) WHERE status IN ('creating', 'pending', 'succeeded')` | лимит ЮKassa: 1 активный платёж на сделку |
| `payment_attempts`: partial unique `(order_id) WHERE status IN ('creating', 'pending', 'succeeded')` | 1 живая оплата на заказ |
| `payment_attempts(provider_code, provider_payment_id)` unique WHERE `provider_payment_id IS NOT NULL` | id платежа у провайдера |
| `payout_attempts`: partial unique `(deal_id) WHERE status IN ('creating', 'pending', 'succeeded')` | защита от двойной выплаты |
| `payout_attempts.idempotency_key` unique | идемпотентность выплаты |
| `payout_attempts(provider_code, provider_payout_id)` unique WHERE `provider_payout_id IS NOT NULL` | id выплаты у провайдера |
| `refund_attempts`: partial unique `(payment_attempt_id) WHERE status IN ('creating', 'pending', 'succeeded')` | защита от двойного возврата |
| `refund_attempts.idempotency_key` unique | идемпотентность возврата |
| `refund_attempts(provider_code, provider_refund_id)` unique WHERE `provider_refund_id IS NOT NULL` | id возврата у провайдера |
| `payment_webhook_events.dedup_key` unique (`{provider_code}:{event_type}:{provider_object_id}`) | составная идемпотентность webhook |
| `idempotency_keys(actor_type, actor_id, route, key)` unique                                          | money-replay кроме create-payment                      |
| `admin_users.email` unique                                                                           | вход админа                                            |
| `refresh_tokens.token_hash` unique                                                                   | сессии                                                 |
| `push_devices.expo_push_token` unique                                                                | устройство                                             |

Повторный запрос исполнителю после блокирующих статусов (`declined` / `auto_declined` / `expired` / `negotiation_rejected` / `terms_expired`) — **не** отдельный DB exclude: unique пары + код не делает UPDATE обратно в `notified`.

### 5.2) CHECK (обязательно, где дёшево)

- `orders`: `(search_mode = 'urgent' AND planned_start_at IS NULL) OR (search_mode = 'planned' AND planned_start_at IS NOT NULL AND planned_end_at IS NOT NULL AND planned_end_at > planned_start_at)`;
- `orders`: при `urgent` если `planned_end_at` задан — он в будущем на момент создания/публикации (проверка в коде; при правке — снова валидно);
- `orders.settlement_mode` ∈ (`direct_payment`, `secure_deal`); `orders.search_mode` ∈ (`urgent`, `planned`); `orders.status` ∈ известному enum FSM;
- `order_pricing.quantity > 0`; `unit_rate_minor > 0`; `computed_amount_minor >= 0`; `platform_fee_amount_minor >= 0`; `seller_payout_amount_minor = computed_amount_minor`; `amount_to_pay_minor = computed_amount_minor + platform_fee_amount_minor`;
- `machinery_pricing_rules.base_rate > 0`;
- `reviews.stars` BETWEEN 1 AND 5;
- `executor_license_files.doc_kind` ∈ (`driver_license`, `equipment_usage_right`);
- `payment_deals.status`, `payment_attempts.status`, `payout_attempts.status`, `refund_attempts.status` ∈ соответствующих enum FSM;
- `order_candidates.candidate_status` ∈ полном enum выше;
- `disputes.status` ∈ (`open`, `closed`).

`machinery_categories.license_type_id` — NOT NULL.

### 5.3) FK (обязательно)

Все перечисленные в ERD связи — обычные FK. Удаление пользователя / заказа в MVP **не** каскадим слепо: заказы и платежи сохраняем; soft-block пользователя. Фото/файлы лицензий — ON DELETE CASCADE с родительской лицензией ок. `order_pricing` — CASCADE с `orders` или запрет удаления заказа (предпочтительнее не удалять заказы).

### 5.4) Только в коде + sweeper (не CHECK на весь FSM)

Матрица статусов из `ORDER_CONSISTENCY.md` (например «на `in_progress` должно быть активное назначение») в БД **не** кодируем одним CHECK — слишком хрупко и мешает легитимным промежуточным TX. Держим: транзакции `FOR UPDATE` на `orders`, инварианты в сервисе, периодический sweeper/reconcile + алерты.

То же: «не заказать свою технику», «без `approved` не в поиске», окна спора 2 суток, автоотказ срочных — код/джобы.

### 5.5) Рекомендуемые индексы

- `orders(status)`, `orders(client_user_id, status)`, `orders(search_mode, status)`;
- `machinery_units(executor_profile_id)`, `machinery_units(location_lat, location_lng)`; на проде — PostGIS geography/GIST по точке машины (`TECH_STACK.md`);
- `executor_profiles(accepts_urgent_orders, subscription_status)`;
- `order_candidates(executor_user_id, candidate_status)` — автоотказ срочных;
- `order_candidates(response_deadline_at)`, `orders(terms_confirm_deadline_at)`, `orders(payment_deadline_at)`, `orders(execution_confirm_deadline_at)`;
- `orders(status, search_activity_at)`, `orders(status, planned_start_at)` — «не найден» и `scheduled`→`in_progress`;
- `rating_events(status)` — очередь `pending_admin`;
- `orders(cancel_reason_code)`, `orders(cancelled_by_role)`, `orders(repeated_from_order_id)`;
- `notifications(user_id, created_at)`;
- `reviews(to_user_id)`;
- `executor_licenses(status)` — очередь админки;
- `auth_codes(phone, created_at)`;
- `refresh_tokens(user_id)`, `push_devices(user_id)`;
- `payment_deals(order_id, created_at)`, `payment_deals(status, payout_eligible_at)`, `payment_deals(status, provider_expires_at)`;
- `payment_attempts(deal_id, created_at)`, `payment_attempts(status, updated_at)`;
- `payout_attempts(deal_id, created_at)`, `payout_attempts(status, updated_at)`;
- `refund_attempts(deal_id, created_at)`, `refund_attempts(status, updated_at)`;
- `payment_audit_logs(order_id, created_at)`, `payment_audit_logs(deal_id, created_at)`;
- `order_assignments(order_id, created_at)`;
- `idempotency_keys(expires_at)`.

## 6) Отложить

Источник сроков/триггеров по деньгам и календарю — `PRODUCT_FOUNDATION.md` §17.

- **Жёсткий календарь** (запрет пересечений, буферы) — до боли на проде от мягких окон или явного решения ужесточить; сейчас только окна + warning (`SEARCH_ALGORITHM.md` §6).
- **Компенсация / взыскание после `paid_out`** — до юр. модели.
- **Частичный возврат / частичная выплата** — до спроса после стабильного полного money-path.
- Показ внутреннего рейтинга в UI — до отдельного продуктового решения (после запуска отзывов 1–5).
- `Company*` — до подтверждённой B2B-потребности.
