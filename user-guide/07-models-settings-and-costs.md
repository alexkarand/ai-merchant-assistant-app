# 7. Models, settings and costs

Everything in this chapter is managed in the chat with commands and needs the *Settings and models*
permission, except `/usage`, which everyone can use. All settings are **global**: they apply to every
admin, from the next message on.

## 7.1 AI providers and models

The app can use the models of two AI providers: **Anthropic** (Claude) and **OpenAI**. A provider is
used when an administrator has entered its API key in App Management ([section 12.3](12-administration.md#123-app-management-configuration)). One model is
selected **for the whole app**; every admin's messages use it.

How to choose:

1. `/models refresh`: load the models and prices from every provider with an API key.
2. `/models`: compare them. The price is in US dollars per million input / output tokens; *Effort*
   lists the efforts the model supports (below).
3. `/config model <id>`: select one, for example `/config model claude-haiku-5-5`. When two
   providers list the same ID, write `<provider>/<id>`.

The reply names the old and the new model and *"{name} ({provider}) answers from the next
message."*; the model line on the page changes at once. An open conversation starts over with the
new model.

**Which model?** The assistant's work is choosing the right tool and its parameters, which smaller,
cheaper models do well for most requests. Start with an inexpensive model. Switch to a larger one
when requests with several steps or subtle wording are often misunderstood, or when the assistant
answers *"The AI model declined this request. Rephrase it, or choose a more capable model
(/models)."*

**Effort: how much the model thinks.** `/config effort <level>` sets it for every admin and every
model, and the model line on the page shows it at once (*Claude Haiku 5.5 · medium*). `/config effort` shows it and the levels the selected model supports, for example *"Allowed:
medium or high for GPT-5.5 Pro."*

| Level | Use it when |
|---|---|
| `low` | Requests are simple (one lookup, one change) and speed and cost matter most |
| `medium` (default) | You have no reason to change it |
| `high` | Requests with several steps or subtle wording are often misunderstood |

A higher effort can help with difficult requests, but replies take longer and cost more: the
model's thinking is billed as output tokens. The next message after a change starts a new
conversation, so change it between tasks. Try a higher effort before a larger model, or the other
way round, and compare the cost under the message box.

Not every model supports every level. A level the selected model does not support is refused, and
nothing is saved: *"effort must be medium or high for GPT-5.5 Pro."* When you select a model that does
not support the current effort, the effort moves to the nearest level it supports, and the reply
says so: *"effort: low → medium (GPT-5.5 Pro does not support low)"*. *"not confirmed"* means that the
app does not know which efforts the model supports: type `/models refresh` to check. If it still says so afterwards,
there is no information about this model: every level can be set, but the model may refuse it.

Only models that can run the assistant (tool calls and reasoning) and have a known price are offered.
Models the provider is retiring (with a shutdown date or a successor) and OpenAI's healthcare models
are left out.
OpenAI does not report a model's capabilities, so an OpenAI model that cannot do the work fails on its
first message with *"… the model "{id}" does not accept this request (…) - choose another model"*.
Choose another one. When the model refuses only the effort, the message ends with *"…, or
another effort with /config effort"*.

If the selected model disappears from the list after a refresh, or its provider's key is removed,
messages get *"The AI model "{id}" is not available any more. Type /models refresh, then /config
model <id> to choose another one."*

## 7.2 Settings

`/config` lists the settings; `/config <setting> <value>` changes one ([section 6.5](06-commands.md#65-config)).

| Setting | Allowed values | Default | What it does |
|---|---|---|---|
| `model` | a model ID from `/models` (or `<provider>/<id>`) | none | The AI model of every chat, for every admin. Not changed by `/config reset` |
| `effort` | `low`, `medium`, `high` | `medium` | How much the AI model thinks before it answers. A higher effort can help with difficult requests, but replies take longer and cost more. A change starts a new conversation with the next message. Only levels the selected model supports are accepted |
| `debug` | `on`, `off` | `off` | The Debug panel under each reply ([7.5](#75-the-debug-panel)). Every admin sees it for their own messages while it is on. Not changed by `/config reset` |
| `chat.memory_minutes` | 5–120 | 30 | A conversation is forgotten after this many minutes without a message |
| `chat.max_messages` | 5–50 | 20 | After this many messages a new conversation starts (each message re-reads the history, so long chats cost more) |
| `confirm.preview_minutes` | 1–30 | 5 | How long a prepared change can still be confirmed |
| `confirm.export_minutes` | 5–60 | 10 | How long a CSV download link works |
| `limit.bulk_status` | 1–1000 | 100 | One confirmed change may enable or disable at most this many products |
| `limit.move_products` | 1–5000 | 300 | One confirmed change may move at most this many products between categories |
| `limit.coupons` | 1–5000 | 5000 | One request may generate at most this many coupon codes |
| `limit.requests_per_minute` | whole number, 0 = no limit | 20 | Messages and confirmations one admin may send per minute |
| `limit.requests_per_day` | whole number, 0 = no limit | 300 | Messages and confirmations one admin may send per UTC day |
| `report.low_stock` | whole number ≥ 0 | 5 | Default threshold of the low stock report |
| `report.max_orders` | whole number ≥ 200 | 5000 | Orders scanned at most per report; a report that reaches it is marked as partial |
| `report.max_scan` | whole number ≥ 200 | 3000 | Products or stock records scanned at most per catalog audit or inventory analysis |
| `report.timezone` | an IANA timezone, e.g. `America/Los_Angeles`, or `default` | `default` | Timezone of report periods; `default` uses the timezone configured in Commerce |

Things to know:

- There is **no setting per admin** and no setting per store view. Anyone with *Settings and
  models* can change every setting, the safety limits included. Each change is logged.
- Two admins changing settings at the same moment may lose one of the changes; check with
  `/config`.
- **Raise `report.max_orders`** when reports show *"⚠ Partial result"* and you need complete
  figures; large scans take longer.
- **`limit.requests_per_minute` and `limit.requests_per_day`** protect against runaway cost. When
  reached, messages get *"Too many requests - please wait a minute and try again."* or *"You have
  reached today's limit of {n} requests. Please try again tomorrow."*

The two settings that are not in the chat, **Enable** and the **API keys**, are in App Management
([section 12.3](12-administration.md#123-app-management-configuration)).

## 7.3 What a message costs

Each message to the AI model is billed by the AI provider by **tokens**: the text the model reads
(*in*: your message, the conversation so far, the tool descriptions, lookup summaries) and the text it
writes (*out*, including its reasoning). Commands and confirmations call no model and cost nothing.

The **spend line** under the message box shows what this chat has cost so far:

> Spent in this chat: $0.2104 · 45,120 in · 1,210 out

- The amount is computed from the model's list price and shown in US dollars with 4 decimals.
- *–* means the model has no known price; only the tokens are counted. A total that misses a
  price for some messages reads *"≥ $…"*.
- The line adds up since the page was opened or `/new` was typed.

`/usage` shows your spend today and this month per model, and your message limits ([section 6.6](06-commands.md#66-usage)).

Prices come from a public, community-maintained price list that `/models refresh` downloads. They
are an estimate: contract discounts and special pricing tiers are not applied, and the list may lag
behind a price change. The provider's invoice is authoritative. Account balances and invoices of the
providers cannot be read by the app.

**Keeping costs down**

- Choose an inexpensive model.
- Set `/config effort low` when your requests are simple.
- Start a new chat with `/new` when the topic changes: every message re-reads the conversation.
- Keep `chat.max_messages` moderate.
- Ask precise questions; a vague request may take several model steps.

## 7.4 Report timezone

Report periods ("today", "last month") are computed in the timezone configured in Commerce. To use
another one, for example when the store's timezone differs from your team's: `/config
report.timezone America/Los_Angeles`. `/config report.timezone default` goes back to the Commerce timezone.
An unknown timezone is refused. Dates in tables and in your questions ("created on 2026-12-07") use the same timezone.

## 7.5 The Debug panel

For checking how an answer came about. With `/config debug on`, every assistant reply gets a
collapsed line under it, for example:

> Debug · claude-sonnet-5-5 · 2 rounds · 1 tool · 3 REST · 4.2 s (5.1 s on the page) · 12,340 in (10,100 cached) / 310 out

It names the model that answered, the model calls (*rounds*), the tools that ran, the Commerce REST
requests, the time the work took (and in brackets how long the page waited), and the tokens.

![The Debug panel opened under a reply, its parts numbered 1 to 4](images/debug-panel.png)

*Figure 7.1: The Debug panel*

**(1)** The collapsed line; click it to open the panel. Opened, the panel shows **(2)** each model
call (why it stopped, time, tokens), **(3)** each tool (its input as the model sent it, the result
the model got back, time, rows) and **(4)** each Commerce request (method, path, status, time,
size). Text in the panel can be selected and copied.

The setting is global: while it is on, every admin sees the panel under their own replies. The trace
stays with the reply until the page is reloaded or `/new` is typed; it is not saved anywhere else.
Turn it off again with `/config debug off`.
