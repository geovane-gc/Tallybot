# Tally

A personal finance agent on Telegram, built on [Hermes Agent](https://github.com/NousResearch/hermes-agent): send
"uber 27" and it categorizes the expense, stores it in SQLite and sends back reports, budget alerts and monthly closings.

## About

Tally is a Telegram bot for tracking money in plain Brazilian Portuguese. It was built for two people (the author and
his partner) sharing one bot, **each with their own ledger**: accounts, categories, budgets and transactions are kept
apart, and nothing is summed or compared across the two.

It runs as a Hermes Agent container. The LLM only decides *what* to record; every sum, date and percentage is computed by
a dependency-free TypeScript CLI (`skills/finance/scripts/fin.ts`) on top of `node:sqlite`. The default model is a free
OpenRouter model.

```
you  ─────────►  Telegram  ─────────►  Hermes (container)
                                           │
                                           ├─ allowlist ...... who may talk to the bot
                                           ├─ SOUL.md ........ persona and the fast path
                                           ├─ finance skill .. full reference
                                           ├─ fin.ts ......... finance logic + identity
                                           └─ SQLite ......... the data, on your disk
```

A conversation (the bot speaks Portuguese):

```
you:   mercado 234,56
Tally: ✅ R$ 234,56 · Mercado · hoje · Nubank (#87)

you:   89,90 no ifood ontem
Tally: ✅ R$ 89,90 · Delivery · ontem · Nubank (#88)
       🟡 Alimentação: R$ 324,46 de R$ 400,00 este mês.

you:   notebook 3600 em 12x no nubank
Tally: ✅ Notebook R$ 3.600,00 em 12x de R$ 300,00 · Nubank (#89)
```

Unprompted, it also sends a daily summary at 21:00, a weekly closing on Sunday, a monthly closing with a spreadsheet on
the 1st, and an alert when a budget gets tight — each in the private chat of whoever owns the numbers.

## Status

**Complete** for the scope it sets out to cover: a text-based, two-person finance bot. Every behavior described above
is implemented in the CLI and covered by tests — 433 tests in `tests/`, all passing locally with Node 26 when run
outside a Hermes session (see [Testing](#testing)). Audio and receipt-photo input were left out on purpose and are
documented as optional extensions. Last commit: 2026-08-04.

Implemented ✅
- Expenses, income and transfers from free text; instalments, tags, edit and delete (`fin.ts add/edit/rm/ls/search`)
- Accounts: checking, credit cards (limit, closing and due day), cash, savings, investment, vouchers (`fin.ts account`)
- 17 categories and ~70 subcategories in Portuguese, pre-seeded (`fin.ts category`)
- Budgets per category or a monthly cap, with alerts before going over (`fin.ts budget`, `alerts`)
- Recurring expenses posted automatically (`fin.ts recurring`)
- Savings goals with the required monthly contribution (`fin.ts goal`)
- Reports by day, week, month, year or any range, with comparison (`fin.ts summary/report`)
- Real credit-card statement cycles (`fin.ts bill`, `scripts/bill.ts`)
- OFX and Nubank CSV statement import with de-duplication (`fin.ts import`, `scripts/statement-import.ts`)
- Charts (`fin.ts chart`, `scripts/chart.ts`) and end-of-month forecast (`fin.ts forecast`, `scripts/forecast.ts`)
- Export to Excel-friendly CSV, JSON and Markdown (`fin.ts export`)
- Two people, two ledgers: Telegram allowlist, one-time hashed invites, per-person revoke (`make invite/revoke`)
- Scheduled reports per person via Hermes cron (`hermes/cron-jobs.sh`)

Not included 🚧 (documented in [docs/roadmap.md](docs/roadmap.md))
- Voice input: supported by Hermes, but `stt.enabled` is `false` in `hermes/config.yaml`
- Receipt photos: needs a vision-capable model; the default model has none
- Shared expenses / splitting between the two people: deliberately not implemented yet

### How far the two-ledger separation goes

The separation is a **correctness guarantee, not a security boundary**. `TELEGRAM_ALLOWED_USERS` is the only real
boundary: it keeps third parties out. The access code and invites register *who* is who; they do not protect one person
from the other, because the agent has a shell and the identity is an environment variable of a process it spawns. Two
people who trust each other are the intended use. If you need "the other person can't see it even if they try", run
one container, one volume and one bot token per person ([docs/deploy.md](docs/deploy.md)).

## Tech stack

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) in Docker (Telegram gateway, skills, cron)
- TypeScript with zero dependencies, run directly by Node (`node:sqlite`, `node:util`; no build step)
- SQLite; money stored as integer cents
- Model: `nvidia/nemotron-3-ultra-550b-a55b:free` via OpenRouter (change `model.default` in `hermes/config.yaml`)

## Getting started

Prerequisites: Docker, `make`, and:

1. A **bot token** — send `/newbot` to [@BotFather](https://t.me/BotFather).
2. The **Telegram IDs** of both people — each sends `/start` to [@userinfobot](https://t.me/userinfobot).
3. An **OpenRouter key** — [openrouter.ai/keys](https://openrouter.ai/keys).

```bash
cp .env.example .env
$EDITOR .env          # fill in the values below
make up               # validates, prepares the database and starts the container
```

| Variable | Purpose |
|---|---|
| `OPENROUTER_API_KEY` | OpenRouter key |
| `TELEGRAM_BOT_TOKEN` | Token from @BotFather |
| `TELEGRAM_ALLOWED_USERS` | Comma-separated Telegram IDs allowed to talk to the bot |
| `TELEGRAM_HOME_CHANNEL` | Fallback chat for Hermes notifications without a target |
| `TALLY_ACCESS_CODE` | Optional shared access code (per-person invites are preferred) |
| `HERMES_UID` / `HERMES_GID` | Leave blank; `make up` fills them in |
| `HERMES_DASHBOARD` / `DASHBOARD_PORT` | Optional Hermes web dashboard (off by default) |

Then create one invite per person — the code is printed **once**:

```bash
make invite LABEL="Geovane"
make invite LABEL="Partner" HOURS=24
```

Both people message the bot and type their code. Once both are in, remove `TALLY_ACCESS_CODE` from `.env` (if set) and
run `make restart`. Then schedule the reports (one set of jobs per registered person; re-run when someone new joins):

```bash
make cron-install
```

The step-by-step guide is in [docs/setup.md](docs/setup.md) (Portuguese).

### Commands

```bash
make up / down / restart / logs   # container lifecycle
make chat                         # talk to the bot from the terminal
make doctor                       # diagnostics: keys, model, gateway
make backup                       # consistent database backup
make users                        # registered people and their Telegram IDs
make invites                      # invite state (never the codes)
make revoke-invite ID=3           # kill an unused invite
make revoke TG_USER=<id>          # cut off one person (deletes no data)
make logout-all                   # everyone must type a code again (deletes no data)
make balance TG_USER=<id>         # query the database without using the model
make report  TG_USER=<id>
```

### Testing

```bash
make test        # or: npm test  (node --test tests/*.test.ts), needs Node >= 24
```

The tests need no credentials. If you run them from inside a Hermes session, unset `HERMES_SESSION_USER_ID` first:
`fin.ts` reads the caller's identity from it and will refuse the test fixtures' users.

### Cost

The model is free per token, but OpenRouter limits accounts without credit to ~50 requests/day, and each message uses 2
to 4. A one-time US$ 10 credit raises the limit to ~1000/day and is not consumed by `:free` models.

## Project structure

```
├── docker-compose.yml      Container, volumes, resource limits
├── hermes/
│   ├── config.yaml         Model, toolsets, guardrails
│   ├── SOUL.md             Persona and the fast path for logging expenses
│   └── cron-jobs.sh        Scheduled reports
├── skills/finance/
│   ├── SKILL.md            Full reference the agent loads
│   ├── scripts/            fin.ts (CLI), db.ts (schema, migrations, parsing), bill, chart, forecast, import
│   └── references/         Categories, PT-BR parsing, reports, schema
├── scripts/                bootstrap and backup
├── tests/                  node:test suites and statement fixtures
└── docs/                   setup, usage, architecture, deploy, roadmap (Portuguese)
```

## Language

Code, schema and the skill files are in English. Everything the bot shows the user (messages, category names, reports)
is in Portuguese, as are `docs/`. Currency is BRL; the parser understands `1.234,56`, `1,2k` and `30 reais`.

## License

[MIT](LICENSE). If you reuse the project, `hermes/SOUL.md` has the owners' names written in by hand; replace them.
