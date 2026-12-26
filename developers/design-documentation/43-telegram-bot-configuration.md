# 43 - Telegram Bot

## Components

| Component | Responsibility |
|---|---|
| `blueprints/telegram.py` | Session-authenticated React UI APIs for config, lifecycle, users, analytics, explicit sends. Blueprint `telegram_bp`, `url_prefix="/telegram"` |
| `restx_api/telegram_bot.py` | API-key REST management and direct notification resources |
| `services/telegram_bot_service.py` | Bot initialization, polling, commands, lifecycle |
| `services/telegram_alert_service.py` | Synchronous HTTP delivery, async executor, record of failed messages (not sent again), formatting |
| `database/telegram_db.py` | Encrypted config, linked users, preferences, notifications/stats. Models `TelegramUser` (`telegram_users`), `BotConfig` (`bot_config`), `CommandLog` (`command_logs`), `NotificationQueue` (`notification_queue`), `UserPreference` (`user_preferences`) |
| `subscribers/telegram_subscriber.py` | EventBus-to-alert mapping |

The React pages live under `frontend/src/pages/telegram/` and use `frontend/src/api/telegram.ts`.

## Lifecycle

The bot configuration persists an encrypted token, polling/webhook settings, and `is_active`. Start initializes the bot and starts polling when configured. Stop updates the persisted active state and stops the service.

`is_active` is the source of truth for automatic-alert gating. Order-event alerts and Flow Telegram nodes skip delivery when the bot is stopped. Explicit UI test, send and broadcast actions intentionally bypass this gate because a person starts them. `/api/v1/telegram/notify` follows the gate: while the bot is stopped it answers HTTP 409 and sends nothing.

## EventBus Alerts

Successful order-related topics are mapped through `telegram_subscriber.py` to `send_order_alert()`. Failure events and analyzer errors are deliberately not sent to chat. Batch operations produce one summary event, avoiding one notification per child order.

Alerts resolve the local username from the API key, verify that a Telegram user is linked and notifications are enabled, then enqueue delivery on the shared five-worker alert executor.

## Explicit Delivery

`send_alert_sync()` calls Telegram's HTTP API through `httpx`. It supports Markdown formatting fallback to plain text and queues failed/timeout deliveries in the notification store. The REST notify endpoint can use fire-and-forget or wait for one immediate delivery attempt.

## RESTX Surface And Limitations

The `/api/v1/telegram` namespace registers config GET/POST, start, stop, webhook, users, broadcast, notify, stats, and preferences GET/POST.

Current limitations must remain explicit:

- The REST webhook validates `X-Telegram-Bot-Api-Secret-Token` and acknowledges valid updates, but its command dispatch call is not implemented.
- The REST broadcast handler validates input/config but currently returns zero successful and zero failed deliveries.
- These limitations do not apply to the session-authenticated blueprint broadcast path, which iterates linked users and attempts delivery.

## Webhook Security

The expected secret comes from `TELEGRAM_WEBHOOK_SECRET`; if absent, `get_webhook_secret()` derives a fallback from the stored bot token as the first 32 characters of its SHA-256 digest. Missing and incorrect headers return 401 and 403. Payloads must be objects containing `update_id`, otherwise the handler returns 400. When neither the environment variable nor a bot token is configured, no secret can be resolved and the handler currently skips header verification instead of rejecting the request.

## Rate Limits

REST Telegram calls normally use `TELEGRAM_RATE_LIMIT` (default `"30 per minute"`, read in `restx_api/telegram_bot.py`). REST broadcast uses a hard-coded `"5 per minute"`.

On the session-authenticated blueprint, `TELEGRAM_MESSAGE_RATE_LIMIT` (default `"10 per minute"`, read in `blueprints/telegram.py`) is applied to `/telegram/send-message` only. The other blueprint routes carry no `@limiter.limit` decorator.

Neither `TELEGRAM_RATE_LIMIT` nor `TELEGRAM_MESSAGE_RATE_LIMIT` nor `TELEGRAM_WEBHOOK_SECRET` appears in `.sample.env`; each falls back to the default written in code.

A message that Telegram does not accept is recorded in `notification_queue`. Nothing reads that table to send it again.

## Commands And Charts

Bot commands query normalized order/account data, control supported automation actions, and can render charts using Plotly/Kaleido. Chart rendering requires the Chromium/Kaleido runtime verified by Docker CI. The exact command registry belongs to `telegram_bot_service.py`, not a copied static list in this architecture page.

## Key Files

| File | Purpose |
|---|---|
| `blueprints/telegram.py` | Authenticated web management |
| `restx_api/telegram_bot.py` | External REST resources |
| `services/telegram_bot_service.py` | Command and bot lifecycle |
| `services/telegram_alert_service.py` | Delivery and gating |
| `database/telegram_db.py` | Persistent state |
| `frontend/src/pages/telegram/TelegramConfig.tsx` | React configuration page |
