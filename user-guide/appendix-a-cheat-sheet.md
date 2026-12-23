# Appendix A. Cheat sheet

<!-- pdf: one-page -->

**Open:** Commerce Admin › **Content › AI Merchant Assistant**. **Send:** Enter. **New line:**
Shift + Enter. Ask in plain words; the assistant works on your store's live data.

| You ask for | What happens |
|---|---|
| Information (**Read**) | The answer comes at once: text, a table, JSON or a CSV download |
| A change (**Write**) | A card shows *old value → new value*. Nothing changes until you click **Confirm**; **Cancel** discards it ([section 4.2](04-making-changes.md#42-confirm-or-cancel)) |
| Results marked **you only** | Shown to you, never sent to the AI ([section 9.1](09-privacy-and-data.md#91-what-is-sent-to-the-ai-provider)) |

| Command | Does | Command | Does |
|---|---|---|---|
| `/help` | Lists the commands; `/help config` explains one | `/new` | Starts a new conversation and clears the page |
| `/usage` | Your spend and the messages you have left | `/models` | The AI models and their prices ¹ |
| `/config` | Shows or changes the settings, e.g. `/config effort high` ¹ | `/providers` | The AI providers the app can use ¹ |

¹ Needs the *Settings and models* permission ([section 6.1](06-commands.md#61-overview)).

| Time and limits | Default |
|---|---|
| Confirm a change within | 5 minutes |
| Download a CSV within | 10 minutes |
| The assistant remembers the chat for | 30 minutes without a message, or 20 messages |
| You can send | 20 messages a minute, 300 a day |

An administrator can change these with `/config` ([section 7.2](07-models-settings-and-costs.md#72-settings)).

**Good requests** ([section 3.5](03-asking-questions.md#35-tips-for-good-requests))

- Name things as the Admin does: SKU, order number, category, promotion, email.
- Say the period and the order: "last 30 days", "from 2026-07-01 to 2026-09-30", "top 20",
  "highest first".
- Several changes in one message give one card each. Long lists: add "as CSV".
- Follow up instead of repeating ("and last month?"); for a new topic type `/new` (long chats cost
  more).

**Try** ([chapter 8](08-what-you-can-ask.md))

| Area | Request |
|---|---|
| Catalog | "Find products without images" |
| Inventory | "List products whose stock is at or below 5" |
| Orders | "Orders paid but not shipped in the last 7 days" |
| Customers | "Customers with 3+ orders who haven't bought in 90 days" |
| Reports | "Top-selling products this month compared with last month" |
| Marketing | "How many times was WELCOME10 used this month?" |
| A change | "Set the price of ABC-123 to 99", then **Confirm** |

**Something wrong?** Look the message up in [section 11.1](11-troubleshooting.md#111-messages-and-what-to-do).
