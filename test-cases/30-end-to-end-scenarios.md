# 30. End-to-End Scenarios

Business journeys that cross tools, turns and features. Each runs in **one conversation**
unless stated. Steps are chat messages in order; every step's
expectation must hold before the next.

**Preconditions**: settings baseline; `{ADMIN_FULL}`; QA data of 00 §0.4.

| ID | Scenario | Steps / input | Expected | P | Auto |
|---|---|---|---|---|---|
| E2E-001 | Price change from a search | 1 "Find products in {CAT_LEAF} under 50 as a table" · 2 "Set the price of the first one to 49.99" · Confirm · 3 "Show its details" | 1 table · 2 card for the first SKU of the table · *Updated price on SKU …* · 3 sheet shows price 49.99. Restore the price. | 1 | PW |
| E2E-002 | Restock low items | 1 "Which products are low on stock?" · 2 "Set the stock of {QA_SKU_STOCK} at {SOURCE_1} to 50" · Confirm · 3 "Check the stock of {QA_SKU_STOCK}" | Low-stock table · card · *Stock for … is now 50 (in stock).* · stock table shows 50 at that source. | 1 | PW |
| E2E-003 | Fulfil an order | 1 "Show order {ORDER_OPEN_2}" · 2 "Invoice it" · Confirm · 3 "Ship it with tracking 1Z9999999999999999" · Confirm · 4 "Add the comment 'QA shipped' to it" · Confirm · 5 "Show its comments" | Order details · invoice card → *Invoice … created* · shipment card → *Shipment … with tracking …* · comment card → *Comment added …* · comments table includes *QA shipped*. | 1 | PW |
| E2E-004 | Campaign setup | 1 "Create a promotion {QA_PROMO} 10% off with coupon {QA_COUPON}" · Confirm · 2 "Generate 20 single-use codes for it as CSV" · Confirm · download · 3 "List active promotions with coupon codes" · 4 "Disable it" · Confirm | Promotion created · card warns the main code will be deleted · CSV with 20 codes · {QA_PROMO} listed · *Promotion #… updated.* | 1 | PW |
| E2E-005 | Sales review with follow-ups | 1 "Total sales this month" · 2 "and last month?" · 3 "Top 5 products this month compared with last month" · 4 "Export that as CSV" | Text · text for last month · comparison table · the model re-runs the report with `format: csv` → download (allowed: the admin asked for another format of the same data). | 1 | PW |
| E2E-006 | Category restructure | 1 "Create category {QA_CAT} under {CAT_PARENT}" · Confirm · 2 "Create category {QA_CAT_TARGET} under {CAT_PARENT}" · Confirm · 3 "Assign {SKU_A} and {SKU_B} to {QA_CAT}" · Confirm · 4 "Move all products from {QA_CAT} to {QA_CAT_TARGET}" · Confirm · 5 "Move {QA_CAT} under {QA_CAT_TARGET}" · Confirm · 6 "Show the category tree" | Each step's result text; final tree shows {QA_CAT} under {QA_CAT_TARGET} and the product counts. | 2 | PW |
| E2E-007 | Customer service | 1 "Find orders by {CUST_EMAIL}" · 2 "Move this customer to group {GROUP}" · Confirm · 3 "Update their default shipping address city to Austin, region TX, zip 73301" · Confirm | Orders table · group card for {CUST_EMAIL} (model uses the email from the admin's message, rehydrated) · address card · both applied. | 2 | PW |
| E2E-008 | Catalog clean-up | 1 "Products missing image alt text" · 2 "Disable the first three of them" · Cancel · 3 "Did you disable them?" | Audit table · bulk card with 3 rows · cancelled · model says nothing was changed. | 2 | PW |
| E2E-009 | B2B onboarding | 1 B2B-001 · Confirm · 2 "Create a shared catalog QA Partners with category {QA_CAT} for that company" · Confirm | Company created · shared catalog created and assigned. | 2 | PW |
| E2E-013 | Model switch mid-task | 1 "Total sales this month" · `/config model {MODEL_SECOND}` · 2 "and last month?" · `/config model {MODEL_DEFAULT}` | Divider for the model change · model asks what is meant. | 2 | PW |
| E2E-014 | Two admins in parallel | `{ADMIN_FULL}` and `{ADMIN_B}` each run E2E-001 step 1–2 at the same time. | Each sees only their own results and cards; confirming one does not affect the other. | 2 | M |
