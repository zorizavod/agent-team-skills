---
name: telegram-bot-qa
description: Execute functional, state-machine, and regression QA for Telegram bots. Use when testing bot commands, inline keyboards, callback queries, webhook/polling reliability, rate limits, idempotency, or verifying a Telegram bot before release.
license: MIT
metadata:
  author: zorizavod
  version: "1.0.0"
---

# Telegram Bot QA

Systematically verify Telegram Bot API behavior, conversational state machines (FSM), and failure modes before release or after a bug fix.

## 1. Core Functional Matrix

Verify every entry point and user state:
- **Commands & deep links:** `/start`, `/start <payload>`, `/help`, `/cancel`, unknown `/commands`, and menu button commands registered via `setMyCommands`.
- **Input types:** Plain text, UTF-8 / Cyrillic / emoji, very long messages (>4096 chars — must split or truncate safely), photos/documents/voice/stickers sent when text is expected, forwarded messages, edited messages.
- **Inline keyboards & `callback_data`:**
  - Every button press calls `answerCallbackQuery` promptly (prevents endless loading spinner in Telegram clients).
  - `callback_data` stays within Telegram's **64-byte UTF-8 limit**.
  - Clicking an old/stale button from an earlier message handles expired state gracefully without crashing or corrupting current state.
  - Rapid double-click on a stateful button (e.g., "Pay", "Confirm", "Submit") is idempotent and does not trigger duplicate side effects.

## 2. State Machine (FSM) & Concurrency Checks

- **Mid-flow interruption:** Trigger `/cancel` or `/start` halfway through a multi-step form and confirm state resets cleanly.
- **Cross-chat isolation:** Verify state is keyed by `(chat_id, user_id)` (not just `user_id` or `chat_id` alone) when the bot operates in both private chats and group chats.
- **Restart persistence:** Restart the bot process mid-conversation; confirm persisted FSM state survives (or degrades cleanly with a clear recovery prompt if intentionally ephemeral).

## 3. Delivery, Webhook & Bot API Limits

- **Webhook vs. Polling hygiene:**
  - Webhook endpoint validates `X-Telegram-Bot-Api-Secret-Token` and returns HTTP `200` fast (offload slow LLM/API work to background tasks so Telegram does not retry and duplicate updates).
  - Duplicate `update_id` delivery is deduplicated/ignored safely.
- **Formatting & Escaping:**
  - Verify `MarkdownV2` or `HTML` escaping on dynamic user data (`_`, `*`, `[`, `]`, `(`, `)`, `<`, `>`, `&`) so Telegram does not reject the message with `400 Bad Request: can't parse entities`.
- **Rate limits & Blocked users:**
  - Handle `429 Too Many Requests` (`retry_after`) without crashing broadcast/notification loops.
  - Handle `403 Forbidden: bot was blocked by the user` by marking the user unreachable instead of infinite retries.
- **Secrets hygiene:** Confirm bot tokens never appear in logs, error tracebacks, or public URLs.

## 4. QA Report Format

```markdown
## Telegram Bot QA Report

- **Target:** `<bot handle / environment / commit SHA>`
- **Verdict:** PASS | FAIL

### Scenario Results
| Area | Scenario | Status | Notes / Evidence |
| --- | --- | --- | --- |
| Commands | `/start`, `/cancel`, deep link | PASS/FAIL | ... |
| Callbacks | Double-click & stale buttons | PASS/FAIL | ... |
| FSM | Mid-flow reset & restart | PASS/FAIL | ... |
| Limits | >4096 chars, MarkdownV2 escaping, 403/429 | PASS/FAIL | ... |

### Blocking Defects
- **[P0/P1]** <Repro steps, expected vs. actual behavior, update/handler location>
```

## Further Reading

Build multi-agent QA and development pipelines using [Otdano Agent Team Templates](https://otdano.ru/templates?utm_source=github&utm_medium=skills_sh) and [Otdano CLI](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh).
