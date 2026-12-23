# 8. What you can ask

Start with the task you want to get done. [Section 8.1](#81-common-tasks-step-by-step) walks through common jobs step by step; the
sections after it list every task by area, each with requests you can type as they are. Replace
the SKUs, names, emails and order numbers with ones from your store. Follow-ups work too: after an
answer, "and last month?", "only the enabled ones" or "as CSV" refer to it ([section 5.1](05-conversations-and-history.md#51-the-assistant-remembers-your-chat)).

Legend: **Read** runs at once and shows the result. **Write** shows a confirmation card first
([section 4.1](04-making-changes.md#41-the-confirmation-card)). Results marked **you only** are shown to you only and never sent to the AI ([section 9.1](09-privacy-and-data.md#91-what-is-sent-to-the-ai-provider)).

## 8.1 Common tasks, step by step

**Weekly stock check**

1. "List products whose stock is at or below 5"
2. "Products that sold more than 50 units in 30 days and have fewer than 20 left": the fast
   movers to reorder first.
3. "Products marked out of stock but with quantity above 0": status problems to fix.
4. "Add 50 units of ABC-123 at the source Warehouse East", then **Confirm**.

**Prepare a sale**

1. "Create a category Sale under Women", then **Confirm**.
2. "Add ABC-123 and ABC-124 to the category Sale", then **Confirm**.
3. "Set the special price of ABC-123 to 79", then **Confirm**; repeat for each product.
4. "Create a cart price rule 10% off the category Sale until 31 August", then **Confirm**.

**Clean up the catalog**

1. "Find products without images" · "Products missing alt text" · "Products without a category".
2. "Show details for SKU ABC-123" for one of them.
3. "Write an SEO-friendly description for ABC-123", check the card, then **Confirm**.
4. "Disable all products with no stock", then **Confirm**, if they should not be shown.

**Get an order out**

1. "Orders paid but not shipped in the last 7 days"
2. "Show order 000000148"
3. "Invoice order 000000148", then **Confirm**.
4. "Ship order 000000148 with tracking 1Z9999999999999999", then **Confirm**.
5. "Add the comment 'Shipped from the main warehouse' to order 000000148", then **Confirm**.

**Win back customers**

1. "Customers with 3+ orders who haven't bought in 90 days"
2. "Create a customer group Win-back", then **Confirm**.
3. "Move john@example.com to the group Win-back", then **Confirm**, for each customer.
4. "Create a cart price rule 15% off for the customer group Win-back with auto-generated coupon
   codes", then **Confirm**.
5. "Generate 50 single-use coupon codes for that promotion", then **Confirm**; the codes come as a
   CSV file.

**See how a promotion did**

1. "Active promotions"
2. "How many times was WELCOME10 used this month and what discount was given?"
3. "Total discount given through promotions compared to net sales for the last 30 days"
4. "Extend Summer Sale to 31 August", then **Confirm**, or "Disable the promotion Flash Sale 15%".

## 8.2 Catalog

| I want to… | Kind | For example |
|---|---|---|
| See the newest products: the 1–20 most recently created, optionally since a date | Read | "Show the 5 most recently added products" |
| Find products by words in the name or SKU, any attribute (colour, price range, status, …) or a category with its sub-categories; sorted, with extra columns (also the quantity of all sources together and the stock status), up to 1000 rows | Read | "Find products where color is Red and size is M" · "All products with a price between $50 and $100" · "Products in the category Shoes with their stock" · "Products in the category Shoes as CSV" |
| See everything about one product: type, status, visibility, prices, weight, URL key, meta data, descriptions, images, categories, websites, stock, dates | Read | "Show details for SKU ABC-123" |
| Find catalog problems: missing descriptions, meta data, images or alt text; no category; zero weight; configurable products without children; disabled or out-of-stock products in active categories; in one category or all | Read | "Products missing alt text" · "Find products without images" · "List configurable products that have no child variants" |
| Check margins: price, selling price, cost, margin and margin % per product, for a category with its subcategories | Read · you only | "Show margins for products in the category Clearance, lowest margin first", "Margins of SKU-1, SKU-2 and SKU-3" |
| Rewrite a product's long description, for all store views or one | Write | "Update the description of ABC-123 to …" · "Write an SEO-friendly description for ABC-123" |
| Change a product: price, special price, name, status, visibility, weight, meta fields, URL key, colour, size, … | Write | "Set the price of ABC-123 to 99" · "Set the special price of ABC-123 to 79" |
| Add a **simple** product with SKU, name and price, and optionally categories, websites, descriptions, SEO fields and quantity | Write | "Create a product 'Canvas Tote' with SKU TOTE-01, price 25, in category Bags, quantity 10" |
| Enable or disable many products at once (up to `limit.bulk_status`): a list of SKUs, every product with words in the name or SKU, and/or every product whose total stock matches a condition | Write | "Disable SKUs ABC-123 and ABC-124" · "Disable all products with no stock" · "Disable the products with Lamp in the name" |

SKU, product type, attribute set, stock and categories cannot be changed with a product change;
the assistant points to the right request instead.

## 8.3 Categories

| I want to… | Kind | For example |
|---|---|---|
| See the category tree or find categories: name contains, children of a parent, level, enabled, in menu, empty, recently created or changed; with product counts | Read | "Show me the category tree" · "Find categories that contain no products" · "Top-level categories visible in the menu" |
| See everything about one category: path, flags, URL key, display mode, meta data, description, product count, sub-categories | Read | "Show the description of the category Shoes" |
| Change a category: name, description (HTML allowed), meta title / description / keywords, URL key, enabled, in menu; for all store views or one | Write | "Write an SEO-friendly description and meta title for the category Outdoor Gear" |
| Add a category under a parent | Write | "Create a new category Sale under Women" |
| Move a category with its sub-categories, optionally after a given sibling | Write | "Move the category Running Shoes under Footwear" |
| Move or copy products between categories, all or given SKUs (up to `limit.move_products`); without a source category the products are simply added | Write | "Move all products from category A to category B" · "Add ABC-123 and ABC-124 to the category Sale" |

## 8.4 Inventory

| I want to… | Kind | For example |
|---|---|---|
| Find low stock: source items at or below a threshold (default `report.low_stock`), lowest first, up to 50 rows | Read | "List products whose stock is at or below 5" |
| Check the stock of up to 20 SKUs: quantity and status per source, salable quantity per stock, backorders, notify threshold | Read | "Current stock for ABC-123" |
| Find stock by status, quantity, source or SKU pattern; optionally added up per SKU | Read | "Products that are out of stock" · "Products with more than 100 units, highest first" |
| See totals per source, stock or website, or where given SKUs are stocked | Read | "Inventory by source" · "Inventory by website" |
| Find stock problems: status that does not match the quantity, at or below the notify threshold, stock but nothing salable, open backorders (threshold and salable checks look at quantities up to 50 unless you give another limit) | Read | "Products with inventory discrepancies" · "Products marked out of stock but with quantity above 0" |
| Set or adjust the quantity of one SKU at one source | Write | "Update the inventory for ABC-123 to 100" · "Add 20 units of ABC-123 at the source Warehouse East" |
| Compare sales with stock: unsold, fast movers with low stock, days of stock left, deadstock | Read · you only | "Products not sold in 30 days that are in stock" · "Products that sold more than 50 units in 30 days and have fewer than 20 left" |
| See what is returned and why: most-returned products or totals per return reason (needs Returns / RMA) | Read · you only | "Top 10 most returned products due to defective item" |

The assistant changes stock **once**; it cannot keep a rule running ("always disable below 5"). For
a one-off: "Disable the products with less than 5 units" (it finds them, then prepares one card).

## 8.5 Customers and B2B

| I want to… | Kind | For example |
|---|---|---|
| Find customers by email, name, registration date, …; newest first, up to 100 rows; not by address | Read · you only | "Customers with the last name Smith" · "The 10 most recently registered customers" |
| Count registrations in a period, by day, week, month, website or group | Read · you only | "How many customers registered in the last 30 days, by week?" |
| Find customers by what they ordered: never ordered, ordered in a period, first order in a period, no purchase in a period, top lifetime spend, at least N orders, at risk, bought given SKUs | Read · you only | "Customers with 3+ orders who haven't bought in 90 days" · "Top 20 customers by lifetime spend" · "Customers who bought ABC-123" |
| Find abandoned carts: not updated for N hours, optionally above a value, guests included on request | Read · you only | "Abandoned carts over $150" |
| See the customer groups with their tax class and number of customers | Read | "List the customer groups with the number of customers" |
| Add a customer group | Write | "Create a customer group VIP Wholesale" |
| Change a customer, found by email: group, name, email, date of birth, gender, tax/VAT number | Write | "Move john@example.com to the group Wholesale" |
| Change or add an address: the default shipping or billing address, both, a given one, or a new one (which can become the default shipping or billing address) | Write | "Update the shipping address of john@example.com: 1 Main St, Culver City, California 90230" |
| Add a company with its admin (needs B2B) | Write | "Create the company Acme Corp with admin jane@example.com" |
| Set up a shared catalog with categories, products and companies (needs B2B) | Write | "Create a shared catalog Partners with the category Tools for Acme Corp" |

A customer who belongs to a company keeps the company's group; changing their group is refused.

## 8.6 Orders

| I want to… | Kind | For example |
|---|---|---|
| Find orders by status, customer email, SKUs, shipped, partly shipped or not, paid or not, older than N hours, period, website or minimum total | Read · you only | "The last 10 orders" · "Orders paid but not shipped in the last 7 days" · "Pending payment orders older than 48 hours" |
| See one order: status, customer, addresses, shipping, payment, totals, invoices, shipments with tracking, credit memos, comments, items; or just one of these; or the raw JSON | Read · you only | "Show order 000000148" · "Show the comments of order 000000148" |
| Cancel an order, with an optional comment | Write | "Cancel order 000000148, comment: customer request" |
| Ship everything left or given items, with tracking numbers (the carrier is detected from the number), from a source, with or without the customer email | Write | "Ship order 000000148 with tracking 1Z9999999999999999" |
| Invoice everything left or given items; online payments are captured unless you say not to | Write | "Invoice order 000000148" |
| Add an order comment, optionally emailed and visible to the customer | Write | "Add the comment 'Called the customer' to order 000000148" |

Canceling is refused for orders that are canceled, closed, complete, on hold, in payment review, or
fully invoiced or shipped; the card suggests a credit memo instead. When only a part is invoiced, the open items are canceled and the
order becomes Processing or Complete; the card shows which. A comment on an invoice or shipment is also in the customer's e-mail, unless you say not to
e-mail the customer. Refunds and credit memos are not
available in the chat.

## 8.7 Reports

Ask for sales figures in your own words (Read · you only). One request can combine:

- **Figures:** orders, units, revenue, discounts, refunds, net and average order value.
- **Period:** any period ([section 3.5](03-asking-questions.md#35-tips-for-good-requests)).
- **Grouping:** up to three of day, week, month, year, website, store, country, customer group,
  payment method, status, coupon code, category (at a chosen level) and product.
- **Comparison:** with the previous period or the same period last year; "only the ones that
  decreased" or "by at least 20 %". With a grouping by day, week, month or year the totals are
  compared and the rows show the trend of this period. A grouping that would give a single row
  (by year for this year, by month for this month) is left out, and you get the comparison.
- **Filters:** website, country, customer group, category, SKUs, coupon, status.

| I want to… | For example |
|---|---|
| Know this period's totals | "Give me total sales for this month" · "and last month?" |
| See what sells best | "Top-selling products this month" |
| Compare with last year | "Compare sales this month with the same month last year" |
| Follow the trend | "Orders and revenue by month this year" |
| Break sales down and take them to a spreadsheet | "Sales by country for the last 30 days as CSV" |
| Find what is slowing down | "Products whose sales decreased compared with last month" |
| Understand how customers pay | "Average order value for the last 30 days by payment method" |
| See what promotions cost | "Total discount given through promotions compared to net sales for the last 30 days" |

![A sales report as text](images/reply-text-report.png)

*Figure 8.1: A sales report*

Report figures are computed from the orders ([section 10.2](10-limitations.md#102-approximate-and-bounded-figures) explains what is counted and when a result
is partial).

## 8.8 Marketing

| I want to… | Kind | For example |
|---|---|---|
| Find promotions: active (the default), running today, with or without coupon, minimum discount %, website, name | Read | "Active promotions" · "Promotions with more than 10% discount" · "Promotions with coupon codes" |
| See how coupons are used: per code, times used, limit, orders, discount given, revenue, last use | Read · you only | "How many times was WELCOME10 used this month and what discount was given?" · "Most used coupons last month" |
| Add a promotion: percent, fixed per item, fixed per cart, buy X get Y; scope, minimum subtotal, free shipping, dates, websites, groups, coupon | Write | "Create a cart price rule Buy 2 Get 1 Free on the category Accessories" |
| Change a promotion: on or off, name, amount, dates, usage limits, websites, groups, priority | Write | "Disable the promotion Flash Sale 15%" · "Extend Summer Sale to 31 August" |
| Add one coupon code, given or random, to a promotion | Write | "Create the coupon SUMMER2026 for the promotion 20% Off Storewide" |
| Generate up to `limit.coupons` unique codes for a promotion, as CSV or table | Write | "Generate 50 single-use coupon codes for promotion 884" |

When a coupon request changes how a promotion uses coupons, or Commerce will delete the
promotion's main coupon code, the card shows it as a ⚠ line before you confirm.

## 8.9 Tool names in the Debug panel

The Debug panel ([section 7.5](07-models-settings-and-costs.md#75-the-debug-panel)) names the tool that answered. This is the task each one does.

| Tool | Task | Section |
|---|---|---|
| `get_last_added_product` | See the newest products | [8.2](#82-catalog) |
| `search_products` | Find products | [8.2](#82-catalog) |
| `get_product_details` | See everything about one product | [8.2](#82-catalog) |
| `audit_catalog` | Find catalog problems | [8.2](#82-catalog) |
| `get_product_margins` | Check margins | [8.2](#82-catalog) |
| `update_product_description` | Rewrite a product's description | [8.2](#82-catalog) |
| `update_product_attributes` | Change a product | [8.2](#82-catalog) |
| `create_product` | Add a simple product | [8.2](#82-catalog) |
| `bulk_update_product_status` | Enable or disable many products | [8.2](#82-catalog) |
| `search_categories` | See the category tree or find categories | [8.3](#83-categories) |
| `get_category_details` | See everything about one category | [8.3](#83-categories) |
| `update_category` | Change a category | [8.3](#83-categories) |
| `create_category` | Add a category | [8.3](#83-categories) |
| `move_category` | Move a category | [8.3](#83-categories) |
| `move_products_between_categories` | Move or copy products between categories | [8.3](#83-categories) |
| `get_low_stock_products` | Find low stock | [8.4](#84-inventory) |
| `get_product_stock` | Check the stock of SKUs | [8.4](#84-inventory) |
| `search_inventory` | Find stock | [8.4](#84-inventory) |
| `get_inventory_by_location` | See totals per source, stock or website | [8.4](#84-inventory) |
| `check_inventory_health` | Find stock problems | [8.4](#84-inventory) |
| `update_stock_quantity` | Set or adjust a quantity | [8.4](#84-inventory) |
| `get_product_sales_analysis` | Compare sales with stock | [8.4](#84-inventory) |
| `get_return_reasons_report` | See what is returned and why | [8.4](#84-inventory) |
| `search_customers` | Find customers | [8.5](#85-customers-and-b2b) |
| `get_customer_registration_stats` | Count registrations | [8.5](#85-customers-and-b2b) |
| `get_customer_segments` | Find customers by what they ordered | [8.5](#85-customers-and-b2b) |
| `get_abandoned_carts` | Find abandoned carts | [8.5](#85-customers-and-b2b) |
| `get_customer_groups` | See the customer groups | [8.5](#85-customers-and-b2b) |
| `create_customer_group` | Add a customer group | [8.5](#85-customers-and-b2b) |
| `update_customer` | Change a customer | [8.5](#85-customers-and-b2b) |
| `update_customer_address` | Change or add an address | [8.5](#85-customers-and-b2b) |
| `create_company` | Add a company | [8.5](#85-customers-and-b2b) |
| `create_shared_catalog` | Set up a shared catalog | [8.5](#85-customers-and-b2b) |
| `search_orders` | Find orders | [8.6](#86-orders) |
| `get_order_details` | See one order | [8.6](#86-orders) |
| `cancel_order` | Cancel an order | [8.6](#86-orders) |
| `create_shipment` | Ship an order | [8.6](#86-orders) |
| `create_invoice` | Invoice an order | [8.6](#86-orders) |
| `add_order_comment` | Add an order comment | [8.6](#86-orders) |
| `get_sales_report` | Sales figures | [8.7](#87-reports) |
| `search_promotions` | Find promotions | [8.8](#88-marketing) |
| `get_coupon_usage` | See how coupons are used | [8.8](#88-marketing) |
| `create_promotion` | Add a promotion | [8.8](#88-marketing) |
| `update_promotion` | Change a promotion | [8.8](#88-marketing) |
| `create_coupon` | Add a coupon code | [8.8](#88-marketing) |
| `generate_coupons` | Generate coupon codes | [8.8](#88-marketing) |
