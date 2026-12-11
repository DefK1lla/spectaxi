# Согласованность заказа, кандидата, назначения и платежа (MVP)

Источник переходов статусов — `ORDER_STATE_MACHINE.md`. Здесь — **что должно быть правдой одновременно** в связанных таблицах, и что делать, если разъехалось.

Связанные места: `DOMAIN_MODEL_AND_ERD.md` (сущности и constraints), `API_CONTRACT_MVP.md` §8 (деньги), `SEARCH_ALGORITHM.md` §6 (окна занятости / скрытие в поиске — не статусы таблиц, но влияет, кого можно запросить).

## 1) Коротко

| Таблица | Роль |
|---|---|
| `orders` | главный статус сценария |
| `order_candidates` | история запросов исполнителям; не больше одного `notified` |
| `order_assignments` | кто закреплён после «подтвердить условия»; **не удаляем** — помечаем снятие |
| `payment_deals` | безопасная сделка на версию условий `(order_id, details_version)` |
| `payment_attempts` | попытки оплаты клиента; не больше одной активной `creating`\|`pending`\|`succeeded` на сделку/заказ |
| `payout_attempts` | попытки выплаты исполнителю; не больше одной `creating`\|`pending`\|`succeeded` на сделку |
| `refund_attempts` | попытки возврата клиенту; не больше одной `creating`\|`pending`\|`succeeded` на попытку оплаты |

Назначение появляется при «подтвердить условия» (уже на `awaiting_payment` / сразу на `scheduled` или `in_progress` при прямом расчёте).

## 2) Таблица «как должно быть»

«Активное назначение» = строка `order_assignments` с `released_at IS NULL`.
«Живая оплата» = `payment_attempts` в `creating`/`pending`/`succeeded` или `payment_deals` с деньгами (`funds_secured`/`payout_eligible`/`dispute_frozen`/`payout_pending`/`payout_failed`).

| Статус заказа | Кандидат | Активное назначение | Сделка и деньги (`secure_deal`) |
|---|---|---|---|
| `draft` | нет | нет | нет |
| `published` | 0 или 1 × `notified`; остальные — закрытые статусы | **нет** (если было — `released_at`) | нет живой; прежние в `superseded` / `refunded` / `closed`; возможна `abandoned`-попытка на дожитии |
| `in_negotiation` | ровно один `accepted` (текущий) | нет (ещё до confirm-terms) | нет активной для текущей `details_version`; прежние в `superseded` / `refunded` |
| `awaiting_payment` | тот же `accepted` | **да** | `payment_deals` в `open` (или ещё не создана до нажатия «Оплатить»); 0 или 1 `creating`/`pending` попытка + история `canceled` |
| `scheduled` | тот же `accepted` (история) | **да** | `payment_deals` в `funds_secured` (до начала работ); при `direct_payment` строк нет |
| `in_progress` | тот же `accepted` (история) | **да** | `payment_deals` в `funds_secured`; при `direct_payment` строк нет |
| `completed` | история | **да** (для истории) | `payout_eligible` (в 48ч окне спора) → `payout_pending` → `paid_out` → `closed` (или `payout_failed` при отказе банка); при `direct_payment` строк нет |
| `disputed` | история; ровно один `disputes` со `status=open` | **да**, если уже было назначение; иначе нет | `dispute_frozen` (если до выплаты), либо `paid_out`/`closed` (если постфактум без возврата), либо `reconciliation_required`/`expired_refunded_by_provider` |
| `cancelled` | история | **да**, если успели подтвердить условия (`released_at`); **нет**, если раньше | нет живой `open`; если была оплата — `refund_pending` → `refunded` → `closed`; если `pending` не завершён — `abandoned` |

`direct_payment`: колонка денег всегда «нет строк»; логически `not_required`.

## 3) Правила назначения

1. Создать активное назначение — только при успешном «подтвердить условия».
2. Возврат заказа в `published` (неоплата, отклонение партнёра, таймаут условий и т.п.) — **не удалять** строку: поставить `released_at`, причина в `release_reason` / аудите.
3. Новое «подтвердить условия» после нового матча — **новая** строка назначения; старые остаются с `released_at`.
4. На `scheduled` / `in_progress` / `completed` / `disputed` активное назначение не снимаем при нормальном ходе (кроме отмены на `scheduled` — п. 5).
5. Отмена планового на `scheduled`: заказ `cancelled`, назначение **оставляем** для истории; помечаем `released_at`.

На заказ не больше **одного** активного назначения (partial unique: `order_id WHERE released_at IS NULL`).

## 4) Живая оплата vs статус заказа

Живая `creating`/`pending` попытка оплаты допустима **только** пока заказ в `awaiting_payment` и сделка `open`. Если заказ ушёл из `awaiting_payment`, незавершённая `pending` попытка переводится в `abandoned`, а сделка — в `superseded` для отслеживания в reconcile.

Если подтверждена оплата (`payment.succeeded`), а заказ уже `cancelled` или `published`, или сделка `superseded`:

1. применить `ORDER_STATE_MACHINE.md` §5.4 (автовозврат через `refund_attempts`);
2. не допускать поднятие отменённого/перезапущенного заказа в `in_progress`/`scheduled`;
3. алерт в мониторинг, если возврат ушёл в `refund_failed`.

## 5) Если данные разъехались

Фоновая проверка (sweeper / периодическая джоба + 10-минутный reconcile + ежедневная финансовая сверка) + алерты.

### Простые случаи — автопочинка

| Нарушение | Починка |
|---|---|
| Заказ `published` / `draft`, есть активное назначение | Поставить `released_at`, аудит `consistency_release_assignment` |
| Блокировка исполнителя / отзыв лицензии (до старта: `awaiting_payment` / `scheduled`) | → `published` + `released_at` + возврат `funds_secured` (или `abandoned` для `pending`); см. `SERVICE_RULES.md` |
| Блокировка исполнителя / отзыв лицензии (в работе: `in_progress`) | Принудительный перевод в `disputed` + `dispute_frozen` для разбора админом (`SERVICE_RULES.md`, ст. 782 ГК РФ, п. 2.3 ст. 12 ЗоЗПП) |
| Заказ `published` / `cancelled`, есть `funds_secured` или `succeeded` на `abandoned`-попытке | §5.4: автовозврат (`refund_attempts`), заказ не поднимать |
| Заказ не `published`, висит `notified` | Закрыть кандидата как `withdrawn` (если отмена клиента) или `expired` (если просрочен дедлайн); иначе алерт |
| `payout_eligible`, где `payout_eligible_at <= now` и нет `open` спора | Запуск выплаты (`payout_attempts`) |

### Сложные случаи — только алерт (+ ручной разбор)

- Заказ `scheduled` / `in_progress` / `completed` / `disputed`, а **активного** назначения нет.
- Заказ `awaiting_payment`, а активного назначения нет.
- Заказ `scheduled`, а `planned_start_at` уже прошёл и джоба не перевела в `in_progress`.
- Заказ `in_negotiation`, нет кандидата `accepted`.
- `payout_failed` (отклонение выплаты банком) или `refund_failed` (ошибка возврата, в т.ч. нехватка баланса обеспечения).
- Статус у провайдера и в БД расходятся после reconcile (`reconciliation_required`) или сработало автозакрытие 180 дней (`expired_refunded_by_provider`).
- Любая автопочинка, которая не смогла безопасно завершиться.

Админ в MVP правит через существующие сценарии (отмена, спор, возврат холда), не через «произвольный SQL в UI».

## 6) Транзакции (минимум)

В одной TX с `SELECT … FOR UPDATE` на `orders` (и `payment_deals` при финансовых операциях):

- смена статуса заказа;
- смена статуса кандидата / создание;
- создание или `released_at` назначения;
- создание намерения (`creating`) сделки / попытки оплаты / выплаты / возврата с записью `idempotency_key` или пометка `abandoned` / `superseded`.

Вызовы ЮKassa — строго после записи намерения в БД (как в §5.3 FSM); результат — webhook / crash-reconcile / **регулярный** reconcile (~10 мин, единый `PaymentStateApplier`) + ежедневная сверка реестров.

## 7) Проверка готовности

- [ ] По каждому статусу из §2 есть интеграционный сценарий «после операции инварианты держатся».
- [ ] Sweeper закрывает простые случаи из §5 и шлёт алерт на сложные.
- [ ] Регулярный payment reconcile догоняет статусы по §5.3 FSM или алертит mismatch.
- [ ] Partial unique: один `notified`; одно активное назначение; одна активная сделка на версию; один активный платёж на сделку/заказ; одна активная выплата на сделку; один активный возврат на платёж; unique `(order_id, executor_user_id)` на кандидатах.
- [ ] Обязательные constraints из `DOMAIN_MODEL_AND_ERD.md` §5 — в миграциях.
