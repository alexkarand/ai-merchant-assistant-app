# 11. Troubleshooting

## 11.1 Messages and what to do

Errors appear in the chat log as a red-framed message with a warning sign **(1)**. Find the message
in the tables below to see what it means and what to do.

![A red error message under a message that was too long](images/error-message.png)

*Figure 11.1: An error message*

### Access and setup

| Message | Meaning | What to do |
|---|---|---|
| *Open this page from the Commerce Admin to use the AI Merchant Assistant.* | The page was opened outside the Admin | Open *Content › AI Merchant Assistant* |
| *You do not have permission to use the AI Merchant Assistant. Ask an administrator to grant it to your role.* | Your role lacks the app's page | Ask an administrator ([section 12.4](12-administration.md#124-who-may-use-the-assistant)) |
| *Your Admin role does not allow using the assistant's tools. …* | Your role has the page but neither *Read data* nor *Make changes* | Ask for *Read data* or *Make changes* |
| *Your Admin role does not allow making changes, so this change was not applied. …* | Confirm without *Make changes* | Ask for *Make changes*; the card stays and can be confirmed afterwards while time is left |
| *Your Admin role does not allow /{command}. …* | `/config`, `/models` or `/providers` without *Settings and models* | Ask for *Settings and models* |
| *Your Admin session has expired. Please reload the page.* | Your Admin sign-in expired | Reload the page |
| *The AI Merchant Assistant is disabled. An administrator can enable it in the app's settings in Apps > App Management.* | *Enable* is off | An administrator sets it on ([12.3](12-administration.md#123-app-management-configuration)) |
| *AI Merchant Assistant: no AI provider API key is configured. Please enter one in Apps > App Management.* | No API key is set | An administrator enters one ([12.3](12-administration.md#123-app-management-configuration)) |
| *The AI Merchant Assistant is not connected to a Commerce instance yet. Install it in Apps > App Management.* | The app is not associated with the store | An administrator associates it ([12.2](12-administration.md#122-installation)) |

### Models

| Message | Meaning | What to do |
|---|---|---|
| *No AI model is selected. Type /models …* | Nobody has chosen a model yet | `/models refresh`, `/models`, `/config model <id>` |
| *The AI model "{id}" is not available any more. …* | The model was dropped by a refresh, or its provider's key was removed | `/models refresh`, then choose another model |
| *No models are saved yet. Type /models refresh to load them from the AI providers.* | No refresh has run yet | `/models refresh` |
| *{provider}: the model list did not arrive within 35 seconds. Please try again.* | The AI provider is slow; its earlier list is kept | `/models refresh` again later |
| *Unknown model "{id}". …* | The ID is not in the saved list | Copy the ID from `/models` |
| *"{id}" is listed by several providers. Use <provider>/<id>, …* | Two providers have the same ID | Write `/config model <provider>/<id>` |
| *The price list could not be loaded ({reason}); the saved models and prices are kept.* | The public price list could not be downloaded | Try again later; the current models keep working |
| *AI Merchant Assistant: {provider} API error - …* | The AI provider refused or failed (for example an invalid key, no credit, a timeout) | Read the detail. Check the key and the provider account; try again. *… does not accept this request … choose another model* means the model cannot do this work: choose another. When it adds *or another effort with /config effort*, another effort may work too |
| *The AI model declined this request. Rephrase it, or choose a more capable model (/models).* | The model refused to answer | Rephrase; or choose a larger model |

### Messages and answers

| Message | Meaning | What to do |
|---|---|---|
| *Please enter a message.* / *Your message is too long (max 4000 characters).* | Empty or too long | Shorten it; split long lists into a CSV request |
| *Too many requests - please wait a minute and try again.* | Per-minute limit reached | Wait; `/usage` shows when it starts again |
| *You have reached today's limit of {n} requests. Please try again tomorrow.* | Daily limit reached | Wait until 00:00 UTC, or ask an administrator to raise `limit.requests_per_day` |
| *Still working on your previous message - please wait for its answer.* | Another message of yours is still being answered (for example in a second tab) | Wait for the first answer |
| *This request needed too many steps - please try narrowing it down.* | More than 6 steps were needed | Split the request |
| *The AI model's answer was cut off before it was complete, so nothing was run. Please try again, or split the request into smaller ones.* | The AI model reached its length limit before it had finished its request | Try again; if it happens again, ask for less at once |
| *⚠ could not be loaded* in an order | Commerce did not give this part of the order; it may still exist | Ask for that part alone to see the reason |
| *The assistant did not finish in time. Please try again.* | The answer took longer than about 10 minutes | Narrow the request (shorter period, fewer groupings, one website) |
| *Not done yet: {tasks}* / *Please ask for it in a new message.* | Your message asked for more than fits into 6 steps, or an error stopped the rest | Decide on the cards, then ask for the named parts |
| *The answer could not be saved. Please try again; if it happens again, narrow your request.* | The answer was too large or could not be stored | Try again; then narrow the request or ask for a CSV |
| *This request has expired. Please send it again.* | The answer was no longer available when the page asked for it | Send the message again |
| *New conversation started - earlier messages are no longer remembered.* | The conversation ran out (time, length, model or permission change) | Repeat what the assistant needs to know |
| *⚠ Partial result* in a report | The report reached `report.max_orders` | Narrow the period, or raise `report.max_orders` |
| *⚠ Partial: {n} stock value(s) could not be loaded, so the result may be incomplete: …* | Commerce refused or failed some of the stock lookups | Ask again; with *403*, the technical account's role lacks a resource ([12.6](12-administration.md#126-the-technical-accounts-role)) |
| *⚠ Partial: only the first 50000 stock records were read, so stock quantities may be too low or missing.* | The store has more stock records than the analysis reads | Check the stock of the products that matter by SKU |
| *⚠ Partial: stopped after examining {n} orders (scan cap).* | The search reached `report.max_orders` before it had seen every order | Narrow the period, or raise `report.max_orders` |
| *⚠ Partial: only the first 5000 of the promotion's {n} coupon codes were checked.* | The promotion has very many coupon codes | Ask for the codes you need |
| *Not found: {SKUs}.* or *Not found with these filters: {SKUs}.* under a list of margins | No product has that SKU, or the category or other filter leaves it out | Check the SKU, or ask without the filter |
| *Commerce API error ({status} …): …* | Commerce could not be reached or refused access | 403: the technical account's role lacks a resource ([12.6](12-administration.md#126-the-technical-accounts-role)). 500: a problem in Commerce; try again later |
| A sentence from Commerce, e.g. *The product that was requested doesn't exist. Verify the product and try again.* | Commerce rejected the request: the item does not exist, or a value is wrong | Check the name or value and ask again |
| *B2B (companies and shared catalogs) is not enabled on this store, so this cannot be done.* | The store has no B2B | — |
| *Something went wrong. Please try again.* / *Something went wrong contacting the assistant.* | An unexpected error or a network problem | Try again; if it persists, tell the app's administrator the time it happened |

### Changes and downloads

A card that was not confirmed in time turns grey with the label *EXPIRED* **(1)**, and its buttons
go away. Nothing was changed; ask for the change again.

![An expired confirmation card](images/confirmation-expired.png)

*Figure 11.2: An expired confirmation card*

| Message | Meaning | What to do |
|---|---|---|
| *This confirmation has expired. Please repeat your request.* | The card's time ran out, it was already used, or it belongs to someone else | Ask for the change again |
| *This change is already being applied. Please wait for the result.* | A second click on Confirm, or Cancel while the change is being applied | Wait for the result |
| *Commerce did not confirm this change, but it may have been applied. Please check it in the Admin before you ask for it again.* | Commerce did not answer in time or had a server error; its own error follows | Check the entity in the Admin or ask the assistant. Ask for the change again only if it was not made |
| *The assistant did not finish in time. Please check whether the change was applied before you repeat it.* | The change took longer than about 10 minutes, or its result was lost | Check the entity in the Admin or ask the assistant before trying again |
| *The change was applied, but its result could not be saved. Do not repeat the change; check it in the Admin.* | The change was made; only its result text is missing | Check it in the Admin; do not ask for it again |
| *Something went wrong - please check whether the change was applied.* | The network or the app failed after Confirm; the card closes with *RESULT UNKNOWN* | Check the entity in the Admin or ask the assistant before trying again |
| *Your Admin session has expired. Please reload the page and check whether the change was applied.* | Your Admin sign-in expired while the change was being applied | Reload the page and check the entity in the Admin |
| *⚠ Stopped after 7 minutes: {n} product(s) were not changed. …* | A change of many products took too long; the products before that are changed | Ask for the same change again; it goes on with the rest |
| *This kind of change is not available on this store any more and was not applied.* | The store lost the feature (for example B2B) after the card was made | — |
| *The stock of {sku} at {code} changed from {old quantity} to {now} since the preview, so nothing was changed. Please ask for the change again.* | You asked to add or remove units, and the stock moved before you confirmed | Ask again; the new card starts from the current quantity |
| *This store has more than {scan} stock records, so the total stock of every product cannot be checked. Please give SKUs or words in the product name, or raise `report.max_scan` with /config.* | A change for all products by stock needs the stock of every product | Name the products, or ask an administrator to raise the setting |
| *"{value}" is not a valid {code}. Use a plain number with a dot for decimals and no thousands separators.* | A price or weight could not be read | Write it like 1299.50 |
| *The company was not created: {reason} The customer account {email} for its admin exists now and will be used when you try again.* | Commerce rejected the company, but its admin's customer account was already created | Correct the value and ask again |
| *⚠ The stock could not be set at source {code}: {reason}* | The product was created without its stock | Set the stock with a new request; do not create the product again |
| *⚠ Commerce did not apply: {fields}.* | The change was made, but Commerce kept another value for these fields | Check the entity in the Admin |
| *The product with SKU "{sku}" does not exist any more.* | The product was deleted after the card was shown | Check the SKU; nothing was changed for it |
| *Left out, not a product attribute: {codes}.* under a list of products | The list was asked with a column the store does not have | Ask with the exact attribute code |
| *This store has no product attribute with the code "{code}".* | The attribute does not exist, so nothing was prepared | Ask with the exact attribute code (**Stores → Attributes → Product** in the Admin) |
| *⚠ no stock records (left out)* on the card | With a stock condition, products without stock records are not changed; a configurable product can have none although its variants are in stock | Name them in a request without a stock condition |
| *No coupon code was confirmed by Commerce: {reason} The settings of promotion #{id} were put back.* | The code could not be created; the promotion works as before | Correct the value and ask again |
| *⚠ The settings of promotion #{id} could not be put back: it may now apply only with a coupon code. Please check it in the Admin.* | The code could not be created and the promotion was already switched to coupon codes | Set the promotion's coupon type in the Admin |
| *… and the promotion could not be set inactive: it is active without a code. Do not create it again; please check it in the Admin.* | The new promotion gives its discount to everyone | Switch it off or add a code in the Admin |
| *⚠ The CSV file could not be saved, so the codes are listed here.* | The coupon codes were generated; only the file is missing | Copy the codes from the reply |
| *No product was found with the SKU {skus}.* | None of the SKUs you named exists. A row *⚠ not found (left out)* on a card names those missing from a longer list | Check the SKUs |
| *This export has expired. Please repeat your request in the chat.* | The CSV link ran out | Ask again |

## 11.2 Frequently asked questions

**The assistant picked the wrong report or filter.**
Say it more precisely, using the words of the result you want ("grouped by payment method", "stock
status out of stock", "created in the last 7 days"). The Debug panel ([section 7.5](07-models-settings-and-costs.md#75-the-debug-panel)) shows which tool
and parameters were used.

**Can I undo a confirmed change?**
There is no undo. Ask for the opposite change (for example the old price, which the card showed),
and confirm it.

**Why does the assistant not know the order I just looked at?**
Order, customer and report results are never sent to the AI. It looks them up again when a follow-up
needs them; give the order number if it asks.

**Why did my colleague's message use a different model?**
The model is global. Someone with *Settings and models* changed it with `/config model`.

**Can two admins chat at the same time?**
Yes. Conversations, cards and downloads are per admin. Settings are shared.

**Where do I see what my messages cost?**
In the spend line under the message box, and in `/usage`.

**Does a reload lose anything?**
The page's log and History are cleared. Changes already confirmed are in the store. Open cards and
CSV downloads disappear from the page.

**The answer is cut off at 50 or 100 rows.**
Ask for the result "as CSV" to get the longer list in a file.
