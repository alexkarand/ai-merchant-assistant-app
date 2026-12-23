# AI Merchant Assistant: marketplace listing

Every statement comes from `docs/specification/`. Items in `[brackets]` need a team decision before publishing.

## 1. Name and short copy

**Name:** AI Merchant Assistant

**Tagline:** Ask your store anything. Change it safely.

**Short description (142 characters):** Chat with your Commerce Admin. Get reports, fix catalog data, ship orders and launch promotions in plain language. Every change needs your OK.

**One-line pitch:** The back-office teammate that answers in seconds, keeps customer data away from the AI, and never changes anything without your click.

## 2. Description

### Stop clicking through grids. Start asking.

Which products have no image? What did we sell this month versus last year? Which customers ordered three times and went quiet? Normally each answer costs four admin pages, three filters and a spreadsheet.

**AI Merchant Assistant adds a chat page to your Adobe Commerce Admin.** Type what you need in plain language. The assistant picks the right tool, reads your store and answers with a table, text or CSV. When you ask for a change, it shows old value next to new value and waits for your Confirm.

> "Top 10 selling products this month, compared with last month."
> "Customers with 3+ orders who haven't bought in 90 days."
> "Create a shipment for order 100000123 with tracking 1Z9999999999999999."
> "Disable the promotion Flash Sale 15%."

It remembers the conversation, so follow-ups work: "and last month?", "add a comment to it".

## 3. Killer features

1. **Customer data never meets the AI.** Customer, order, finance, report, margin and coupon results go straight to your screen and are never sent to the AI, in any turn. Emails and phone numbers you type are replaced by placeholders such as `{{EMAIL_1}}` before anything leaves the app.
2. **Nothing changes until you click Confirm.** All 22 write tools show a confirmation card first (*price: 119.00 → 99.00*). Cancel, or a five-minute timeout, discards it. The AI can prepare a change but cannot execute one.
3. **One conversation, the whole back office.** 46 tools, up to six chained steps per message ("find the red jacket in size M, then show its details"), 30 minutes of memory, a History sidebar and CSV export.
4. **Your AI, your contract, your cost view.** Choose Anthropic Claude or OpenAI with your own API key. A spend line shows what the chat has cost, and per-admin rate limits prevent runaway bills.
5. **Native to Commerce.** An Adobe App Builder app installed from Apps > App Management. No servers, database or storefront code, and no URLs or credentials to copy.

## 4. What it can do: 46 tools

24 read tools answer questions; 22 write tools prepare a change you confirm. B2B and Returns tools appear only on stores that have those features.

| Area | Ask and report | Change (with confirmation) |
|---|---|---|
| Catalog | Search by any attribute or category; full product sheet; catalog audit with ten quality checks (missing images, alt text, meta data, categories, weight); margins | Update price and any attribute; create a simple product; bulk enable or disable |
| Categories | List or tree; empty, hidden or recently changed categories; details | Create, move or edit (including AI-written SEO copy); move or copy products |
| Inventory | Low stock, stock per warehouse, health checks, never-sold products, fast movers running low, days of stock left, deadstock, returns report | Set or adjust stock at a source |
| Customers and B2B | Search, registration stats, segments (never ordered, lapsed, top value, 3+ orders then quiet), abandoned carts, groups | Create groups; update customers and addresses; create a company and a shared catalog (B2B) |
| Orders | Search by status, email, SKU, paid or shipped; full order view with tracking and credit memos | Cancel, ship (carrier detected from tracking number), invoice, comment |
| Reporting | One flexible sales report: any period, up to three groupings, comparison with previous period or last year | none |
| Marketing | Find promotions; coupon usage with discount and revenue per code | Create or edit promotions; create a coupon; generate up to 5,000 codes as CSV |

**Admin experience.** A React Spectrum chat page under *Content > AI Merchant Assistant*, a model line and spend line, slash commands that cost nothing (`/help`, `/new`, `/models`, `/config`, `/usage`), and an optional Debug panel showing exactly what was sent to the AI. When a request cannot be met, such as conversion rate per category (Commerce does not store it), the assistant says so and suggests the closest alternative.

## 5. Security and customer data

**What reaches the AI**

| Data | Sent to the AI? |
|---|---|
| Customer, order, finance, report, margin, returns and coupon-usage results | Never |
| Confirmation cards | Never |
| Emails and phone numbers you type | Masked; restored inside the app |
| Catalog, category, inventory and promotion lookups | Short summary (SKUs, names, counts) |
| Other text you type (names, addresses, SKUs, order numbers) | Yes, as typed |
| Logs | Tool names, counts, timings only |

**Access control**
- A dedicated Admin menu resource plus three permissions per role: **Read data**, **Make changes**, **Settings and models**. A role without Make changes is never offered write tools. Checked on the server on every request.
- The Commerce role of the app's technical account is the hard ceiling of what any tool can do.
- Per-admin rate limits, a six-step ceiling per message, and caps on bulk writes, scans and coupon batches. Settings changes are logged with the user id.

**Built in at code level**
- **Fixed toolbox.** The AI can only choose among the 46 tools: no free-form queries or arbitrary API calls.
- **Sensitive by default.** A read tool's results stay away from the AI unless the tool is explicitly cleared as catalog-type content.
- **Writes cannot run from the AI.** A write tool only builds a preview; execution happens only from a stored payload, on a confirmation by the same admin within its lifetime, once, with no automatic retry of Commerce writes.
- **Secrets protected.** AI keys are stored encrypted and never sent to the browser. The Commerce token lives only in memory. TLS is verified and redirects are refused.
- **Per-user isolation.** Jobs, confirmations, conversations and exports are bound to the Adobe user id.
- **Safe output.** The page renders everything as text, never HTML. CSV cells that look like formulas are neutralised. Errors show no internal details.
- **Short-lived data.** Conversations are forgotten after 30 minutes or at once with `/new`; previews expire after 5 minutes; CSV files after 10.
- **Small attack surface.** No database, no storefront code, no event subscriptions, no scheduled jobs.

**Straight talk.** Masking covers emails and phone numbers only; other text you type goes to your chosen AI provider under its terms. Permissions cover reading versus changing as a whole, not single tools, and there is no second-approver workflow.

## 6. Technical details

| | |
|---|---|
| **Compatibility** | **Adobe Commerce as a Cloud Service (SaaS)** with Multi-Source Inventory. PaaS and Magento Open Source: `[not supported in this release; decide whether to say "planned"]` |
| **App type** | Adobe App Builder Commerce app on Adobe I/O Runtime (serverless), outside your Commerce instance |
| **Extension points** | `commerce/backend-ui/2`, `commerce/configuration/1`, `commerce/extensibility/1` |
| **Store access** | Commerce REST API only, via an OAuth Server-to-Server credential. Verified on a live ACCS tenant: 73 routes probed, all reads work, all write routes reachable; the one missing legacy route is replaced by an inventory search |
| **AI providers** | **Anthropic Claude** (Messages API) and **OpenAI** (Responses API), official SDKs, 90 s timeout, automatic retries. Prompt caching and effort control (low, medium, high) |
| **Models** | Loaded from each provider's own Models API, so no model IDs are hard-coded. One model for the whole app, set with `/config model`. Live price estimates drive the cost display |
| **Outbound connections** | `api.anthropic.com`, `api.openai.com`, and one fixed public price-list URL on `raw.githubusercontent.com` (display only) |
| **Architecture** | Five Runtime actions: `chat`, `chat-worker`, `chat-status`, `models`, `download`. State in App Builder State and Files with lifetimes, nothing in your Commerce database |
| **Limits (adjustable)** | 4,000-character messages; 20 requests per minute and 300 per day per admin; reports scan 5,000 orders and flag partial results; bulk status 100, product moves 300 |
| **Quality** | Full specification with 162 recorded design decisions; over 1,000 automated tests; user and administration guides; test-case suite |

## 7. Get started

**You need:** an ACCS instance; an Anthropic or OpenAI API key; an Adobe Developer Console workspace with the Commerce API and an OAuth Server-to-Server credential, whose technical account has an Admin role in Commerce.

1. Install the app in *Apps > App Management* and associate it with your Commerce instance.
2. Paste your AI provider key and switch **Enable** on. No URL or credential to copy.
3. Grant the menu resource and the permissions each role needs in *System > Permissions > User Roles*.
4. Open *Content > AI Merchant Assistant*, type `/models refresh`, `/models`, then `/config model <id>`.
5. Ask your first question.

## 8. Who it is for

- **Merchandisers:** audit the catalog, fix prices and descriptions, write category SEO copy.
- **Operations:** low stock, stock per warehouse, fast movers, deadstock, stock corrections.
- **Customer service:** find an order, update an address, ship, invoice, cancel, comment.
- **Marketing:** launch promotions, generate coupons, check performance, build segments.
- **Managers:** sales for any period, compared with last month or last year.

## 9. FAQ

**Does the AI see my customers' data?** No customer, order or financial result is sent to it. The optional Debug panel lets you verify this.

**Can it change something without me?** No. Every change needs your Confirm, within five minutes, from the same admin.

**Can it delete anything?** There are no delete tools. The only removal is taking a product out of a category when you move it.

**Which models can I use?** Any current Claude or OpenAI model that supports tool calls and reasoning. Start with an inexpensive one and move up if multi-step requests are misunderstood.

**What does it cost?** `[App price or free: to be set.]` AI usage is billed by your provider; the app shows an estimate per chat. Commands and confirmations cost nothing.

**What can't it do?** No automatic "when X then Y" rules, no refunds or credit memos, no configurable or bundle product creation, and no analytics Commerce does not store.

**Support?** `[Contact, documentation link and response times: to be set.]`

## 10. Screenshots and keywords

**Screenshots** (in `docs/user-guide/images/`): `chat-page-overview.png`, `confirmation-card.png`, `reply-table.png`, `privacy-debug.png`, `command-usage.png`, `role-resources.png`, `app-management-config.png`.

**Categories:** Productivity, Admin tools, Operations, AI.

**Keywords:** AI assistant, Adobe Commerce, ACCS, App Builder, Claude, Anthropic, OpenAI, catalog, inventory, orders, reporting, promotions, B2B, natural language.
