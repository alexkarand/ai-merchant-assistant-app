# 3. Asking questions

## 3.1 How answers look

Every answer appears under your message. It takes one of these forms:

| Form | When | What you see |
|---|---|---|
| **Text** | The assistant answers in words or asks you a question; a tool returns text (for example ungrouped sales totals, the category tree) | Text with simple formatting: paragraphs, lists, bold, code and tables |
| **Table** | Most lists | An intro line (for example *"9 promotion(s) found."*) and a table |
| **Text list** | A list with only one column, for example coupon codes | The intro line and one line per value |
| **JSON** | You asked for JSON | The intro line and a JSON block |
| **CSV download** | You asked for CSV | The intro line and a **Download {file}.csv** button with a countdown |
| **Error** | Something is missing or went wrong | A red message ([section 11.1](11-troubleshooting.md#111-messages-and-what-to-do)) |

Tables have one row per result and no scrollbar of their own: the chat log scrolls. A table wider
than the page scrolls sideways. Numbers, amounts and percentages are right-aligned.

![A sales report as text](images/reply-text-report.png)

*Figure 3.1: A sales report*

### Choosing the format

Say which form you want:

- "… **as CSV**": a file to download, for long lists or for a spreadsheet;
- "… **as a table**": the default for lists;
- "… **as JSON**": the raw values, for example to copy into another system.

A table shows up to the number of rows the tool allows (for example 50 low-stock items, 100
customers); a CSV usually holds more (up to 1000 rows for product and inventory lists).

## 3.2 Downloading a CSV file

![A CSV answer with the download button (1) and its countdown (2)](images/reply-csv.png)

*Figure 3.2: A CSV download*

- **(1)** Click **Download {file}.csv**. The file is saved by your browser.
- **(2)** The link works for **10 minutes** (the setting `confirm.export_minutes`) and only for
  you. The countdown next to the button shows the time left: orange in the last minute, then red *Expired*,
  and the button is disabled. Until then you can download the file again.
- After it expires: *"This export has expired. Please repeat your request in the chat."*
- File names look like `product_search_20261128_101500.csv` (date and time in UTC). The first row
  holds the column codes. Numbers have no thousands separators (*930878.14*), so a spreadsheet can
  add them up; amounts with a currency code keep it. A value that a spreadsheet would run as a
  formula starts with `'`, so opening the file is safe.

## 3.3 Requests that take several steps

For lookups of products, categories, stock, customer groups and promotions the assistant can take
**up to 6 steps in one message**, for example:

> Find the jacket in red size M and show its details

The assistant first searches the products, then opens the one it found. You see the result of the
last lookup (each one, if you asked to see several things); under it the assistant often adds a sentence or two of remarks. The table itself always
comes from the store, and the remark never repeats it: lines that would only list the results
again are left out.

A request that needs more steps ends with *"This request needed too many steps - please try
narrowing it down."* Split it into smaller requests.

A chain always ends with a **report, customer or order result** (shown to you only) or with a
**confirmation card**.

## 3.4 When a name is ambiguous

The tools look up names themselves. When a name fits several things, you get a question back, for
example:

- *More than one category is called "Shoes": #12 Men > Shoes; #40 Women > Shoes. Please specify the
  ID or the full path.*
- *The email jane@acme.com is registered on several websites (base, wholesale). Please say which
  website.*
- *This store has several inventory sources (Main [main], East [east]). Please say which one.*

Answer in the next message ("the women's one", "#40", "wholesale"); the assistant remembers what you
asked.

## 3.5 Tips for good requests

- **Name things the way the Admin does**: SKUs, order numbers, category names or paths, promotion
  names, email addresses, website and source names. IDs work everywhere.
- **Give the period**: "today", "yesterday", "this week", "last month", "this quarter", "last
  year", "last 30 days", "all time", or dates ("from 2026-07-01 to 2026-09-30"; both days are
  included). "This …" periods end now. Reports use your store's timezone unless a different one is
  set ([section 7.4](07-models-settings-and-costs.md#74-report-timezone)). For comparisons say "compared with the previous period" or "with the same
  period last year". A complete month, quarter or year is compared with the whole one before it; one that is still running with
  the same number of days.
- **Give limits and order**: "top 20", "highest first", "newest first".
- **Ask for several things at once if you like**: "Show product ABC-123 and then its orders" shows both.
  Each change gets its own card
  ([section 4.3](04-making-changes.md#43-time-limit-and-other-rules)). One card for many items exists
  only where there is a tool for them (enable or disable many products, move products between
  categories, generate coupons).
- **Ask for CSV for long lists**, so the whole list ends up in a file.
- **Follow up** instead of repeating: "and last month?", "only website B", "as CSV".
- **Start a new chat with `/new`** when you change topic. Long chats cost more, because every
  message re-reads the conversation.
- If the assistant picks the wrong thing, **say it more precisely**, using the field or report name
  ("by payment method", "stock status out of stock").

## 3.6 Requests it cannot answer

The assistant says so plainly when the store has no data for a request, and suggests the closest
alternative. Examples:

| You ask | Why not | Ask instead |
|---|---|---|
| Conversion rate per category | Commerce stores no traffic or session data | Sales by category |
| Average order value by traffic source | The channel is not stored on orders | AOV by website, store, payment method or customer group |
| Stock changes over the last 7 days | There is no stock-movement history | Current stock, low stock, sales against stock |
| "Automatically disable products below 5 units" | The app cannot schedule rules | "Disable the products with less than 5 units" (once) |

[Chapter 10](10-limitations.md) lists all limitations.
