# 6. Commands

A message that starts with `/` is a **command**. The app answers it at once by itself:

- commands **never reach the AI model** and cost nothing;
- they do not count towards your message limits;
- they are not part of the conversation (the conversation stays open, except after `/new`);
- command names and setting keys are not case-sensitive; arguments are separated by spaces.

An unknown command gets *"Unknown command /{name}. Type /help for the list of commands."*

## 6.1 Overview

| Command | Other names | What it does | Permission needed |
|---|---|---|---|
| `/help` | `/?` | Show the list of commands, or how to use one command | — |
| `/models` | | List the AI models you can choose, with their prices | Settings and models |
| `/providers` | | Show which AI providers the app can use | Settings and models |
| `/config` | `/settings` | Show or change the settings: limits, conversation, reports, debug; see model prices | Settings and models |
| `/usage` | `/cost` | Show your spend and how many messages you can still send | — |
| `/new` | `/clear` | Clear the page and start a new conversation | — |

Commands without a permission work for everyone who can open the page. The others need the
*Settings and models* permission ([section 12.4](12-administration.md#124-who-may-use-the-assistant)). Without it they answer *"Your Admin role does not
allow /{command}. Ask an administrator to grant Settings and models to your role in System >
Permissions > User Roles (Role Resources: Apps permissions > AI Merchant Assistant >
Permissions)."* and nothing happens.

The links **/new · /help** above the message box run those two commands with one click. Type `/usage` to see your spend.

## 6.2 `/help`

| Type | To |
|---|---|
| `/help` | see every command |
| `/help <command>` | see how to use one command, e.g. `/help models` |

`/help` shows the table of commands with a *Permission* column. `/help <command>` shows what the
command is for, a *Type / To* table of every form, examples and its other names. For a command that
needs a permission, a small grey line with a lock icon comes first: *"Needs the **Settings and
models** permission"*. `/help config` also lists every setting key.

![The /help reply](images/command-help.png)

*Figure 6.1: The /help reply*

## 6.3 `/models`

| Type | To |
|---|---|
| `/models` | see the saved models of every provider, with their prices and efforts; the selected one is marked ✓ |
| `/models refresh` | load the latest price list and the models from the AI providers |

`/models` lists the models grouped by provider (*Anthropic*, *OpenAI*) with *ID*, *Name*,
*Price per 1M in / out* (for example *$0.10 / $0.50*: dollars per million input and output tokens) and
*Effort*, the efforts the model supports ([section 7.1](07-models-settings-and-costs.md#71-ai-providers-and-models)).

`/models refresh` asks each provider that has an API key which models the key can use, and keeps only
the models that can run the assistant and have a known price (no dated copies, no models the
provider is retiring, and no OpenAI healthcare models). The reply says per
provider how many models were saved and how many hidden, for example *"- OpenAI: 26 models saved
(68 hidden: no price, not a chat model with tools and reasoning, being retired, or a dated copy)."* A provider
that fails keeps its earlier list. If the price list cannot be downloaded nothing changes: *"The
price list could not be loaded ({reason}); the saved models and prices are kept."*

Opening the page never calls a provider: the list changes only with `/models refresh`. Run it when
a provider releases new models or changes prices. If the refresh drops the selected model, the reply
says so; select another one.

## 6.4 `/providers`

Shows the AI providers that have an API key: name, number of saved models, time of the last
refresh, and a *Note* when the saved list was made with another API key. Under the table it explains
**which models are saved**: the rules every provider follows, then one line per provider (for
example *"Anthropic: Active models with adaptive thinking and low, medium or high effort, …"*).

![The /providers reply](images/command-providers.png)

*Figure 6.2: The /providers reply*

API keys are entered by an administrator in App Management ([section 12.3](12-administration.md#123-app-management-configuration)), not here.

## 6.5 `/config`

| Type | To |
|---|---|
| `/config` | see every setting with its value, allowed values and what it does |
| `/config <setting>` | see one setting and what it does, e.g. `/config chat.memory_minutes` |
| `/config <setting> <value>` | change a setting |
| `/config <setting> default` | set one setting back to its default |
| `/config reset` | set every setting back to its default, except the model and debug |
| `/config effort <level>` | set how much the AI model thinks: low, medium or high, if the selected model supports it ([section 7.1](07-models-settings-and-costs.md#71-ai-providers-and-models)) |
| `/config model.price <id>` | see the price of a model, from the downloaded price list |

`/settings` works the same as `/config` in every form.

`/config` shows a table: *Setting*, *Value* (bold with *"(changed, default …)"* when it is not the
default), *Allowed values* and *What it does*. Settings apply to **every admin** from the next
message. [Section 7.2](07-models-settings-and-costs.md#72-settings) explains each setting.

Examples:

```text
/config model claude-haiku-5-5
/config limit.requests_per_day 500
limit.requests_per_day: 300 → 500

/config chat.max_messages 80
chat.max_messages must be a whole number from 5 to 50.

/config effort high
effort: medium → high

/config report.timezone America/Los_Angeles
/config debug on
/config reset
```

A wrong value is refused with the allowed values, and nothing is saved. An unknown key gets
*"Unknown setting "{key}". Type /config for the list of settings."* `/config reset` lists what it
changed (*key: old → default*), or says *"Nothing to reset - every setting has its default
value."*

`/config model.price <id>` shows a model's prices per million tokens (input, output, cache read,
cache write, 1-hour cache write) and its long-context prices, for example *"Above 100k input tokens:
input $0.50, output $2.50, …"*. Prices come from the price list and cannot be set by hand.

## 6.6 `/usage`

Shows two sections, read from what the app recorded (no provider is called):

- **Your spend**: what your own messages to the AI model cost at the provider's list price, *Today*
  and this month (for example *December 2026*), one row per model: *Messages*, *Tokens in*, *Tokens
  out*, *Cost*.
- **Your message limits**: *Sent*, *Allowed*, *Left* and when the count *Starts again*, for *This
  minute* and *Today* (days start at 00:00 UTC). A limit of 0 shows *no limit*.

Times are in UTC with your local time in brackets, for example *15:05 UTC (07:05 local)*.

![The /usage reply](images/command-usage.png)

*Figure 6.3: The /usage reply*

The figures are yours only; there is no total over all admins. The AI provider's invoice is the
authoritative cost.

## 6.7 `/new`

Starts a new chat: the page clears the log, the History and the spend line, and the assistant
forgets the conversation. Open confirmation cards can no longer be confirmed. Settings, the model
and your usage figures do not change. `/clear` is the same command. See [section 5.2](05-conversations-and-history.md#52-when-a-new-conversation-starts).
