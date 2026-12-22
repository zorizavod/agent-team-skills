# Agent Team Skills

[Стартовый комплект для проекта](starter-kit/) — правила для агентов и примеры задач на русском языке.

[Что проверить перед подключением компьютера](docs/security-checklist-local-cli.md)

Production-tested, open-source [Agent Skills](https://agentskills.io) for engineering, QA, release, incident response, and SEO/GEO workflows. Works out of the box with **Claude Code**, **OpenAI Codex**, **Gemini CLI**, **Cursor**, and any agent compatible with the `SKILL.md` specification.

Built and maintained by the [Otdano](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh) engineering team.

## Quick Install

Install the full pack via [`skills.sh`](https://skills.sh):

```bash
npx skills add zorizavod/agent-team-skills
```

List available skills before installing:

```bash
npx skills add zorizavod/agent-team-skills --list
```

Install a single skill for a specific CLI agent:

```bash
# Claude Code
npx skills add zorizavod/agent-team-skills -s code-review-gate -a claude-code

# OpenAI Codex
npx skills add zorizavod/agent-team-skills -s release-preflight -a codex

# Gemini CLI
npx skills add zorizavod/agent-team-skills -s prod-5xx-triage -a gemini-cli
```

## Included Skills

| Skill | Purpose | Typical Trigger |
| --- | --- | --- |
| [`code-review-gate`](skills/code-review-gate/SKILL.md) | Strict PR code review and acceptance gate with severity rubric (P0–P3), diff hygiene, security/migration checks, and verdict template. | Reviewing a PR, auditing a diff before merge, or enforcing release quality gates. |
| [`release-preflight`](skills/release-preflight/SKILL.md) | Pre-release verification checklist covering build/test reproducibility, DB migrations, rollback readiness, and structured changelog generation. | Cutting a release tag, merging a release branch, or drafting release notes. |
| [`prod-5xx-triage`](skills/prod-5xx-triage/SKILL.md) | Fast production 5xx incident triage: stabilize-first decision tree (rollback vs. mitigate), log/trace correlation, blast-radius scoping, and post-incident handoff. | Investigating HTTP 500/502/503/504 spikes or post-deploy regressions in production. |
| [`ru-seo-geo-audit`](skills/ru-seo-geo-audit/SKILL.md) | Technical SEO, Yandex/Google indexability, and GEO (`llms.txt`, structured data, AI-crawler access) audit for Russian-language websites. | Auditing landing pages, docs, or blogs for Yandex, Google, and LLM search visibility. |
| [`telegram-bot-qa`](skills/telegram-bot-qa/SKILL.md) | Functional and regression QA for Telegram bots: commands, callback queries, inline keyboards, webhook/polling reliability, rate limits, and idempotency. | Testing a Telegram bot before release or verifying a fix after a regression. |

## Repository Structure

Each skill follows the [Agent Skills (`agentskills.io`)](https://agentskills.io) standard with validated YAML frontmatter and focused operational checklists:

```text
skills/
├── code-review-gate/SKILL.md
├── release-preflight/SKILL.md
├── prod-5xx-triage/SKILL.md
├── ru-seo-geo-audit/SKILL.md
└── telegram-bot-qa/SKILL.md
```

## Related Tools & Resources

- [Otdano CLI Documentation](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh) — install Otdano and connect your computer to a team workspace.
- [AGENTS.md Generator](https://otdano.ru/tools/agents-md-generator?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_en_agents_md) — generate structured `AGENTS.md` and `SKILL.md` rules for your repository without sign-up.
- [AI Agents Cost Calculator](https://otdano.ru/tools/ai-agents-cost-calculator?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_en_cost_calc) — compare monthly spend across local CLI agents, cloud runs, and foreign subscriptions.
- [LLM & CLI Agents Matrix (RU)](https://otdano.ru/tools/llm-rf-matrix?utm_source=github&utm_medium=skills_sh) — up-to-date pricing and availability reference for LLM models and CLI agents in Russia.
- [Agent Team Templates](https://otdano.ru/templates?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_en_templates) — ready-to-use multi-agent presets and autopilots (example: [PR Code Review & QA](https://otdano.ru/templates/code-review-qa?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_en_code_review_qa)).

---

## Русская версия (RU)

**Agent Team Skills** — открытый MIT-набор из 5 прикладных навыков в стандарте [agentskills.io](https://agentskills.io) для командной разработки, релизов, разбора прод-инцидентов, SEO/GEO-аудита и QA Telegram-ботов. Совместим с **Claude Code**, **Codex** и **Gemini CLI**.

### Установка

```bash
# Установить весь набор через skills.sh
npx skills add zorizavod/agent-team-skills

# Посмотреть список навыков без установки
npx skills add zorizavod/agent-team-skills --list

# Установить выбранный навык в проект для конкретного агента
npx skills add zorizavod/agent-team-skills -s ru-seo-geo-audit -a claude-code
```

### Состав пакета

1. **`code-review-gate`** — строгое ревью и приемка PR: классификация дефектов (`P0`–`P3`), проверка миграций, безопасности, контрактов API и четкий вердикт (`APPROVE` / `REQUEST_CHANGES`).
2. **`release-preflight`** — предрелизный чек-лист: проверка сборки, тестов, обратимости миграций, переменных окружения, плана отката и генерация структурированного changelog.
3. **`prod-5xx-triage`** — быстрый разбор `5xx` на проде: приоритет стабилизации (откат перед расследованием), локализация точки отказа, оценка радиуса поражения и передача в постмортем.
4. **`ru-seo-geo-audit`** — аудит технического SEO (Яндекс + Google) и GEO (`llms.txt`, `robots.txt` для AI-краулеров, микроразметка, каноникалы, sitemap) для русскоязычных сайтов.
5. **`telegram-bot-qa`** — проверка сценариев и регрессий Telegram-ботов: команды, FSM-состояния, `callback_data`, webhook/polling, идемпотентность, таймауты и лимиты Bot API.

### Пробное ревью по `code-review-gate` без подключения репозитория

Чтобы проверить навык до установки в рабочий проект, прогоните короткий учебный diff с заранее известным вердиктом — свой репозиторий и доступ к чужим данным для этого не нужны.

1. Скопируйте готовый текст задачи с учебным изменением:

```text
Проведи ревью этого diff по правилам code-review-gate (классификация P0–P3 и вердикт APPROVE / REQUEST_CHANGES):

--- a/src/orders.ts
+++ b/src/orders.ts
@@ -1,5 +1,5 @@
 export async function getOrder(req, res, db) {
-  const order = await db.query('SELECT * FROM orders WHERE id = $1 AND user_id = $2', [req.params.id, req.user.id])
-  if (!order) return res.status(404).json({ error: 'Not found' })
-  return res.json(order)
+  const id = req.params.id
+  const rows = await db.query(`SELECT * FROM orders WHERE id = ${id}`)
+  return res.json(rows[0])
 }
```

2. [Открыть форму задачи с шаблоном ревью в Otdano](https://otdano.ru/login?template=code-review-qa&utm_source=github&utm_medium=skills_sh&utm_campaign=otda5348_review) — после входа сразу откроется новая задача с предзаполненным шаблоном `Команда code review + QA`. Вставьте скопированный пример в описание и запустите задачу.

<details>
<summary>Ожидаемый результат проверки (для сверки)</summary>

- **Вердикт:** `REQUEST_CHANGES` (есть незакрытые дефекты `P0` и `P1`).
- **`P0` (безопасность):** SQL-инъекция через подстановку `${id}` в строку запроса и потеря проверки владельца `user_id = $2` (IDOR — можно прочитать чужой заказ).
- **`P1` (граничный случай):** удалена проверка на пустой результат — при несуществующем заказе обработчик возвращает `200` с пустым телом вместо `404`.
- **Минимальный фикс:** вернуть параметризованный запрос `WHERE id = $1 AND user_id = $2` и ответ `404` при пустом результате.

</details>

### От разового разбора `prod-5xx-triage` к дежурной проверке

Навык [`prod-5xx-triage`](skills/prod-5xx-triage/SKILL.md) помогает быстро стабилизировать уже случившийся всплеск `5xx` вручную. Когда инцидент закрыт, ту же проверку `/health/live`, всплесков `5xx` и ресурсов сервера можно вынести в регулярное дежурство по готовому шаблону в Otdano.

1. Откройте шаблон [Сторож прода и 5xx (`prod-5xx-watcher`)](https://otdano.ru/templates/prod-5xx-watcher?utm_source=github&utm_medium=skill_5xx&utm_campaign=otda5348_res_5xx) — без регистрации видны роли (`DevOps` и `Разработчик`), пример карточки инцидента и полный `SKILL.md` проверки.
2. Нажмите «Забрать шаблон в Otdano» и войдите в рабочую область (можно подключить своих локальных агентов за `0 ₽` или использовать облако в РФ по СБП).
3. После входа шаблон сохраняется **на паузе** — мониторинг автоматически не включается. Укажите свой источник проверок (`/health`, логи или сервис), сверьте порог тревоги (по умолчанию `>= 3` ответа `5xx` на маршрут за 15 минут) и только после этого запустите первую задачу или включите расписание.

### Полезные инструменты от Otdano

- [Документация Otdano CLI](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh) — как установить Otdano и подключить компьютер к рабочей области команды.
- [Генератор AGENTS.md](https://otdano.ru/tools/agents-md-generator?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_ru_agents_md) — сборка правил репозитория `AGENTS.md` и `SKILL.md` без регистрации.
- [Калькулятор стоимости ИИ-агентов](https://otdano.ru/tools/ai-agents-cost-calculator?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_ru_cost_calc) — расчет месячного бюджета на локальных и облачных агентов.
- [Матрица LLM и CLI-агентов в РФ](https://otdano.ru/tools/llm-rf-matrix?utm_source=github&utm_medium=skills_sh) — сравнение доступности и цен моделей в рублях без VPN.
- [Каталог шаблонов команд ИИ-агентов](https://otdano.ru/templates?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_ru_templates) — готовые конфигурации ролей и автопилотов (пример: [ревью кода и QA](https://otdano.ru/templates/code-review-qa?utm_source=github&utm_medium=skills_sh&utm_campaign=tools5237&utm_content=readme_ru_code_review_qa)).

## License

MIT — see [LICENSE](LICENSE).
