# 9. Privacy and data

The assistant uses an AI model of an external provider (Anthropic or OpenAI). This chapter explains
what reaches the provider and what stays with the app.

## 9.1 What is sent to the AI provider

```mermaid
flowchart LR
    subgraph Sent["Sent to the AI provider"]
        M[Your message<br/>emails and phones masked]
        L[Summaries of catalog, category,<br/>inventory, customer group and<br/>promotion lookups]
        W[The details of a change you ask for<br/>e.g. a new address you typed]
    end
    subgraph Kept["Shown to you only"]
        C[Customer, order, report,<br/>margin and coupon usage results]
        P[Confirmation cards]
        E[Errors of customer, order<br/>and report requests]
    end
```

*Figure 9.1: What the AI provider gets and what stays with you*

| Data | Sent to the AI? |
|---|---|
| Your message | **Yes**, with email addresses and phone numbers replaced by placeholders such as `{{EMAIL_1}}` |
| Names, street addresses, company names and other text you type | **Yes**: only emails and phone numbers are masked |
| Order numbers, SKUs, dates, tracking numbers, prices you type | **Yes**, as typed, so the assistant can use them |
| Product, category, inventory, customer-group and promotion lookups | **A short summary** (SKUs, names, counts; up to 3000 characters of a product description, 2500 of a category description), so the assistant can take a next step |
| Customer, order, report, margin, sales-analysis, returns and coupon-usage results | **Never**, in no turn of the conversation. The AI only learns that a result was shown to you |
| Confirmation cards (old and new values) | **Never** |
| The result of a confirmed change | In a later message of the same conversation, with emails and phone numbers masked |

A phone number is masked when it has 7–15 digits and starts with `+` or contains a separator (space,
`-`, `.`, brackets). A number written as one run of digits without `+` (for example `0601234567`) is
not recognised as a phone number. Write phone numbers with `+` or separators.

Placeholders are swapped back to the real values inside the app before a tool runs, so the tools
work with the real email addresses.

With the Debug panel on ([section 7.5](07-models-settings-and-costs.md#75-the-debug-panel)) you can see this for each request:

![The Debug panel of an order search: the email masked for the AI, the result shown to the admin only](images/privacy-debug.png)

*Figure 9.2: The Debug panel of a search by email*

**(1)** Your message, with the real email address. **(2)** The order search is a *sensitive read*:
its result was **shown to the admin only** and the AI never received it. **(3)** The tool's input as
the AI wrote it: it only knew the placeholder `{{EMAIL_1}}`. **(4)** The same input as the app ran
it, with the real address put back.

## 9.2 What the app keeps, and for how long

| Data | Where | Kept |
|---|---|---|
| Your conversation (masked messages, the assistant's steps, lookup summaries, the placeholder map) | App Builder storage, bound to you | until 30 minutes without a message (`chat.memory_minutes`), or `/new` |
| A prepared change | App Builder storage, bound to you | until confirmed, cancelled or expired (5 minutes by default) |
| A CSV export | App Builder storage, bound to you | until it expires (10 minutes by default) |
| Your spend and message counts | App Builder storage | per day and month, for `/usage` and the limits |
| Settings, model lists and prices | App Builder storage | until changed |
| The page: chat log, History, Debug traces, spend line | your browser tab only | until you reload or type `/new` |

Other admins cannot see your conversation, your confirmation cards or your CSV files.

## 9.3 Logs

The app's logs hold names of tools, counts and timings only: no message text, no tool inputs or
results, and no customer data.

## 9.4 Good practice

- Do not type passwords, payment card numbers or other secrets into the chat.
- Use `/new` after working with personal data, so the conversation is deleted at once.
- Share CSV files only as your company's data-protection rules allow.
- Debug traces show tool inputs and the data the AI received; keep `debug` off unless you are
  checking an answer.
