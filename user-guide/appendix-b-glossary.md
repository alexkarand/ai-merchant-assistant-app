# Appendix B. Glossary

The words this guide uses, in alphabetical order, with the section that explains them.

| Term | Meaning | See |
|---|---|---|
| **Abandoned cart** | A customer's active cart that has not changed for a number of hours | [8.5](08-what-you-can-ask.md#85-customers-and-b2b) |
| **AI model** | The language model that reads your message and decides which tools to use. One model answers for every admin; an administrator chooses it with `/config model` | [7.1](07-models-settings-and-costs.md#71-ai-providers-and-models) |
| **AI provider** | The company that runs the AI model and bills it, for example Anthropic or OpenAI. A provider is used when its API key is set in App Management | [7.1](07-models-settings-and-costs.md#71-ai-providers-and-models), [12.3](12-administration.md#123-app-management-configuration) |
| **App Management** | The Commerce Admin page (**Apps › App Management**) where the app is installed and where its API keys are entered | [12.3](12-administration.md#123-app-management-configuration) |
| **B2B** | Commerce's business-to-business features: companies and shared catalogs. Requests about them work only where B2B is enabled | [8.5](08-what-you-can-ask.md#85-customers-and-b2b) |
| **Backorder** | An order for a quantity the source does not have yet, allowed by the product's stock settings | [8.4](08-what-you-can-ask.md#84-inventory) |
| **Cancel** | The button on a confirmation card that discards the change. Nothing in the store changes | [4.2](04-making-changes.md#42-confirm-or-cancel) |
| **Command** | A word starting with `/`, such as `/help` or `/new`, that the app answers itself, without the AI. Commands cost nothing | [6](06-commands.md) |
| **Confirm** | The button on a confirmation card that makes the change in the store | [4.2](04-making-changes.md#42-confirm-or-cancel) |
| **Confirmation card** | What a request for a change shows first: a summary, each field's old and new value, **Confirm** and **Cancel**, and a countdown | [4.1](04-making-changes.md#41-the-confirmation-card) |
| **Conversation** | Your messages and the assistant's replies that it remembers, so you can follow up. It ends after 30 minutes without a message, after 20 messages, or with `/new` (default values) | [5](05-conversations-and-history.md) |
| **Countdown** | The clock on a confirmation card: the time left to confirm (5 minutes by default) | [4.3](04-making-changes.md#43-time-limit-and-other-rules) |
| **Coupon** | A code a customer enters at checkout to get a promotion. A promotion can have one code or many generated ones | [8.8](08-what-you-can-ask.md#88-marketing) |
| **CSV file** | A list you download and open in a spreadsheet. Ask "as CSV" for long lists; the link works for 10 minutes by default | [3.2](03-asking-questions.md#32-downloading-a-csv-file) |
| **Customer group** | A Commerce group of customers, such as General or Wholesale, used by prices, promotions and taxes | [8.5](08-what-you-can-ask.md#85-customers-and-b2b) |
| **Deadstock** | Products that are in stock but have not sold for a period | [8.4](08-what-you-can-ask.md#84-inventory) |
| **Debug panel** | When the `debug` setting is on, a panel under each reply that shows the AI calls, the tools used and their time and tokens | [7.5](07-models-settings-and-costs.md#75-the-debug-panel) |
| **Effort** | How much the AI model thinks before it answers: low, medium (default) or high. An administrator sets it with `/config effort` | [7.1](07-models-settings-and-costs.md#71-ai-providers-and-models) |
| **History** | The sidebar on the right of the chat page: one note per request in this conversation, newest first | [5.3](05-conversations-and-history.md#53-the-history-sidebar) |
| **Masking** | Email addresses and phone numbers in your message are replaced by placeholders before the message goes to the AI provider | [9.1](09-privacy-and-data.md#91-what-is-sent-to-the-ai-provider) |
| **Notify threshold** | The quantity at or below which Commerce treats a product's stock as low | [8.4](08-what-you-can-ask.md#84-inventory) |
| **Partial result** | A report that reached the limit of orders it may read (`report.max_orders`); its figures cover only part of the period | [10.2](10-limitations.md#102-approximate-and-bounded-figures) |
| **Permission** | What an Admin role allows in the app: *Read data* (questions), *Make changes* (every request and **Confirm**) and *Settings and models* (`/config`, `/models`, `/providers`) | [12.4](12-administration.md#124-who-may-use-the-assistant) |
| **Promotion** | A cart price rule: a discount on the cart, with or without a coupon | [8.8](08-what-you-can-ask.md#88-marketing) |
| **Read** | A request that only looks at data. It runs at once and shows the result | [8](08-what-you-can-ask.md) |
| **Salable quantity** | The quantity that can still be sold: the stock minus what open orders have reserved | [8.4](08-what-you-can-ask.md#84-inventory) |
| **Setting** | A value that controls the app for every admin, such as a time limit or the model, shown and changed with `/config` | [7.2](07-models-settings-and-costs.md#72-settings) |
| **Shared catalog** | A B2B catalog of categories and products that given companies can see | [8.5](08-what-you-can-ask.md#85-customers-and-b2b) |
| **SKU** | The product's unique code in Commerce. The surest way to name a product | [3.5](03-asking-questions.md#35-tips-for-good-requests) |
| **Source** | A place where stock is kept, such as a warehouse. A product has a quantity per source | [8.4](08-what-you-can-ask.md#84-inventory) |
| **Spend line** | The line under the message box with the cost and tokens of this chat | [7.3](07-models-settings-and-costs.md#73-what-a-message-costs) |
| **Store view** | A language or presentation of a website. Descriptions and category texts can be changed for all store views or one | [8.2](08-what-you-can-ask.md#82-catalog) |
| **Technical account** | The account the app uses to call Commerce. Its Admin role decides what the tools can reach | [12.6](12-administration.md#126-the-technical-accounts-role) |
| **Token** | The unit in which AI providers measure and bill text, a few characters each | [7.3](07-models-settings-and-costs.md#73-what-a-message-costs) |
| **Tool** | One of the app's functions that reads or changes Commerce data. The AI model chooses the tools; their names appear in the Debug panel | [8.9](08-what-you-can-ask.md#89-tool-names-in-the-debug-panel) |
| **Write** | A request that changes the store. It shows a confirmation card first | [4](04-making-changes.md) |
| **you only** | A result that is shown to you and never sent to the AI, such as customer and order data | [9.1](09-privacy-and-data.md#91-what-is-sent-to-the-ai-provider) |
