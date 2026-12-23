# 1. Introduction

## 1.1 What the AI Merchant Assistant is

The AI Merchant Assistant adds a **chat page to the Adobe Commerce Admin** (Adobe Commerce as a
Cloud Service). Instead of clicking through several grids and reports, you type what you need in
plain language, for example:

- "Top 10 selling products this month"
- "Show me customers who placed 3+ orders but haven't bought anything in 90 days"
- "Products missing alt text"
- "Create a shipment for order 100000123 with tracking 1Z9999999999999999"
- "Disable the promotion Flash Sale 15%"

The assistant picks the right one of its **46 built-in tools**, runs it against your store's data
and shows the answer in the chat: as text, a table, a JSON block or a CSV file to download. It
remembers the conversation for a while, so follow-ups such as "and last month?" or "add a comment
to it" work.

![The chat page with a question, a table answer and the History sidebar](images/chat-page-overview.png)

*Figure 1.1: The chat page*

## 1.2 Who it is for

Back-office users who normally need several Admin pages to answer a question or make a routine
change:

| Role | Typical use |
|---|---|
| Merchandisers, catalog managers | Find products, audit catalog quality, fix descriptions and prices, organise categories |
| Operations, warehouse | Low stock, stock per source, inventory health, slow and fast movers, stock updates |
| Customer service | Look up customers and orders, update addresses, ship, invoice, cancel, add order comments |
| Marketing | Promotions and coupons, coupon usage, customer segments, abandoned carts |
| Managers | Sales reports by any period and grouping, period comparisons |

Who may open the page, and whether they may only read or also make changes, is set per Admin role
([section 12.4](12-administration.md#124-who-may-use-the-assistant)).

## 1.3 What it covers

| Area | Read and report | Change (always with your confirmation) |
|---|---|---|
| Catalog | latest products, product search, product sheet, catalog quality audit, margins | description, any attribute, new simple product, enable or disable many products |
| Categories | list or tree with filters, category details | update, create, move a category, move or copy products between categories |
| Inventory | low stock, stock per source, inventory search, totals per location, health checks, sales against stock, returns report | set or adjust the quantity at a source |
| Customers and B2B | customer search, registration statistics, behaviour segments, abandoned carts, customer groups | new customer group, customer data, addresses, new company, new shared catalog |
| Orders | order search, full order details | cancel, ship with tracking, invoice, add a comment |
| Reports | sales for any period, up to three groupings, comparison with an earlier period | — |
| Marketing | promotion search, coupon usage | new or changed promotion, one coupon, a batch of coupons |

[Chapter 8](08-what-you-can-ask.md) lists every tool with example requests. Companies and shared catalogs appear only on
stores with Adobe Commerce B2B; the returns report only on stores with Returns (RMA).

## 1.4 How it works

1. You type a message and press **Send** (or Enter).
2. Email addresses and phone numbers in your message are **masked** before anything leaves the app.
3. The **AI model decides which tool to use** and with which parameters, for example "sales report,
   this month, grouped by product". It does not answer from its own knowledge, and it cannot run
   anything except the app's tools. It may also ask you a short question first.
4. **The app runs the tool itself**, through the Commerce REST API, with the app's own credential.
   The AI never talks to your store.
5. **The answer goes to you.** Customer, order, financial and report data is shown to you only and
   never sent to the AI. For catalog, category, inventory, customer-group and promotion lookups a
   short summary goes back to the AI, so it can take a second step ("find the product, then show its
   stock").
6. **Changes always need your click.** A request that would change data first shows a
   **confirmation card** with every field's *old value → new value*. Nothing is written until you
   click **Confirm**.

```mermaid
sequenceDiagram
    actor Admin
    participant Page as Chat page
    participant App as AI Merchant Assistant
    participant AI as AI model
    participant Store as Commerce store

    Admin->>Page: "Top 10 selling products this month"
    Page->>App: message (emails and phones masked)
    App->>AI: message + the list of tools
    AI-->>App: use get_sales_report (this month, by product)
    App->>Store: read the orders (REST API)
    Store-->>App: orders
    App-->>Page: table of the top products
    Note over App,AI: Sales data is never sent to the AI
    Page-->>Admin: the answer
```

*Figure 1.2: How a question is answered*

The work runs in the background: the page sends your message, shows *Working…* with a seconds
counter, and asks for the answer every second until it is ready. Most answers take a few seconds;
a large report can take a minute or more.

## 1.5 How it keeps your store safe

- **Only its own tools.** The AI chooses among the app's tools; it cannot call arbitrary APIs or
  run queries.
- **Nothing changes without you.** Every change is a preview first and needs an explicit **Confirm**
  by the same admin, within a few minutes (5 by default).
- **Sensitive data stays away from the AI.** Customer, order, financial and report results are shown
  to you only, in every turn of the conversation.
- **Roles decide what you may do.** An Admin role can allow reading, making changes and managing
  the settings separately ([section 12.4](12-administration.md#124-who-may-use-the-assistant)).
- **Limits on cost and scope.** The number of AI steps per message, bulk changes, report scans,
  conversation length and messages per admin are capped. The caps are settings ([section 7.2](07-models-settings-and-costs.md#72-settings)).
