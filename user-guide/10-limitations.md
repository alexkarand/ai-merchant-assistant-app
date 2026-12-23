# 10. Limitations

## 10.1 What the assistant cannot do

| Request | Why |
|---|---|
| Conversion rate per category; average order value by traffic source or channel | Commerce stores no traffic, session or channel data. Ask for sales by website, store, payment method or customer group instead |
| Stock changes over the last N days | There is no stock-movement history in the Commerce API |
| Standing rules ("disable below X, re-enable above Y") | The app cannot schedule anything. It can make the change once when you ask |
| Several changes in one confirmation | Each change has its own card, about six per message. Bulk changes exist only for enabling or disabling products, moving products between categories, generating coupons and creating a shared catalog |
| Deleting anything | There are no delete tools (moving products out of a category is the only removal) |
| Configurable, bundle, grouped, virtual or downloadable products | Only **simple** products can be created |
| Changing SKU, product type, attribute set, stock or categories with an attribute update | Refused, with a hint to the right request where one exists |
| Credit memos, refunds, order holds, reorders | Not available |
| A second approver for changes | The admin who asks also confirms |
| Settings per store view or per admin, a model per admin | Every setting is global |
| Permissions per tool or per setting | Roles allow reading, changing and settings as a whole |
| AI provider account balance or invoices | The providers' API keys cannot read them; `/usage` shows the app's own count |

When you ask for something it cannot do, the assistant says so and why **(1)**, and offers the
closest request it can answer **(2)**:

![The assistant explains it cannot compute conversion rates and offers sales by category instead](images/reply-cannot-answer.png)

*Figure 10.1: A request the assistant cannot answer*

## 10.2 Approximate and bounded figures

- **Reports are computed from the orders.** Commerce's report tables are not available through the
  API, so sales, lifetime-spend and coupon figures come from reading the orders, up to
  `report.max_orders` (5000 by default). A report that reaches the cap says *"⚠ Partial result"*.
- **Canceled orders are left out** of reports and segments, unless you ask for the status
  *canceled*.
- **Product and category revenue** is the row total minus the line discount, without tax and
  shipping; these reports call it *Item revenue*. A product in several categories counts for each. Groupings by order (website, country,
  …) use the order's grand total, which includes tax and shipping.
- **Several currencies** are added up in each website's base currency; the report notes when orders
  in more than one currency were included.
- **Deadstock "in stock for more than N days"** uses the product's creation date; Commerce keeps no
  "in stock since" date.
- **Inventory health checks** look at the 60 lowest-quantity items at most, unless you name SKUs.
- **Low stock** shows at most 50 items in the chat (1000 in a CSV) and also lists items with
  *Manage Stock = No*.
- **Catalog audit and inventory analysis** read at most `report.max_scan` (3000) products or stock
  records; a category audit covers only products assigned directly to the category.
- **Abandoned-cart value** is estimated as price × quantity, before discounts and tax.
- **Category product counts** count products assigned directly to the category.
- **Prices of AI models** are an estimate from a public price list ([section 7.3](07-models-settings-and-costs.md#73-what-a-message-costs)).
- **Several-step changes are not all-or-nothing.** The result lists what failed.
- **Message limits and spend** are counted without locking; two requests at exactly the same moment
  may both pass the last free slot or lose one count.

## 10.3 AI-specific behaviour

- The AI model chooses the tool and its parameters, so the same request can occasionally be
  understood differently. Check the intro line of the answer (it names what was searched or the
  period) and rephrase if needed.
- The short remark under a lookup's table is written by the AI; the table comes from the store.
- Results that were shown to you only are not known to the AI. Asking "what was the third order?"
  makes it run the search again.
