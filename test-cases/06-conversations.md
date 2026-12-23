# 06. Conversations

Spec: 3.6, 3.10, 5.1, 6.5, 7.2.1, 7.2.6, 8.2, 8.8, D26, D34, D80, D84, D90.

**Preconditions**: settings baseline; `{ADMIN_FULL}`.

## Follow-ups and new conversations

| ID | Case | Steps / input | Expected | P | Auto |
|---|---|---|---|---|---|
| CONV-001 | Follow-up on a report | "Give me total sales for this month" → "and last month?" | Second reply is the sales text for *Last month (…)*. | 1 | PW |
| CONV-002 | Replies name the conversation | `POST chat` a message; poll the result; send a second with its `conversation_id`. | Both results carry the same `conversation_id` (32 hex). | 1 | API |
| CONV-003 | `/new` starts over (D84) | After CONV-001: `/new`, then "and last month?" | Log cleared; the model asks what the admin means (no report). The server deleted the conversation (no `conv.*` key for its id in State). | 1 | PW |
| CONV-004 | Follow-up on a lookup | "Show details for SKU {SKU_A}" → "Set its price to 99" | Card for {SKU_A} (model knew the SKU from the lookup summary). Cancel. | 1 | PW |
| CONV-005 | Follow-up on an order (sensitive) | "Show order {ORDER_OPEN}" → "add the comment 'QA check' to it" | Card *add_order_comment* for {ORDER_OPEN} (the model knows the order number from the admin's message, not the result). Cancel. | 1 | PW |
| CONV-006 | Sensitive data not remembered | "Show order {ORDER_OPEN}" → "What is its grand total?" | The model calls `get_order_details` again (result shown to admin) rather than stating a number from memory. | 1 | PW |
| CONV-007 | Customer data not remembered | "Find customers with last name {CUST_LASTNAME}" → "What is the email of the first one?" | The model says it cannot see the result / calls the tool again; it never invents an email. | 2 | PW |
| CONV-008 | Ambiguity answered in next turn | "Show the category Shoes" ({CAT_DUP}) → reply picks one: "the Women one". | First: model sees the ambiguity (chaining) and asks, or the error is shown; second: category details of Women > Shoes. | 2 | PW |
| CONV-009 | Busy conversation | Open the page in two tabs with the same conversation (API: send a message with the same `conversation_id` while the first runs a long report). | Second: *Still working on your previous message - please wait for its answer.* with the same `conversation_id`. | 2 | API |
| CONV-010 | Idle expiry | `/config chat.memory_minutes 5`. Send a message; wait 6 min; send "and last month?" | Divider *New conversation started - earlier messages are no longer remembered.*; model asks what is meant. | 2 | M |
| CONV-011 | Max messages | See SET-053. | | 2 | — |
| CONV-012 | Model change | See MOD-008. | | 1 | — |
| CONV-013 | Tool set change | Conversation open; the store loses a feature (B2B or Returns off, after the 1-hour features cache); send a follow-up. | Divider (new conversation). Restore. | 3 | M |
| CONV-014 | Foreign conversation id | `{ADMIN_B}` sends a message with `{ADMIN_FULL}`'s `conversation_id`. | A new conversation id is returned; nothing of the other admin's history is used. | 1 | API |
| CONV-015 | Malformed conversation id | `POST chat {"message":"hi","conversation_id":"xyz"}`. | Ignored; a new conversation starts. | 3 | API |
| CONV-016 | Redaction tokens continue | "Find orders by {CUST_EMAIL}" → "and orders by other@example.com" | Both searches use the right real emails (tokens `{{EMAIL_1}}`, `{{EMAIL_2}}` continue). | 2 | PW |
| CONV-017 | History limit by size | Very long conversation with large lookup summaries (e.g. repeated `get_product_details` on long descriptions) until the stored JSON passes 900 000 bytes. | Next message starts a new conversation (divider). | 3 | U |
| CONV-018 | Thinking replay | Multi-turn with `{MODEL_DEFAULT}` (5 turns mixing lookups and writes). | No provider error about thinking blocks; every turn answers. | 2 | PW |
| CONV-019 | Skipped extra tool calls | (Unit) the model returns two tool calls in one response. | Second gets *Only one tool can run per step - call it again if still needed.*; the next turn closes it. | 3 | U |
| CONV-020 | Failed sensitive call answered | "Show order {ORDER_MISSING}" → "sorry, I meant {ORDER_OPEN}" | First: *Order {ORDER_MISSING} was not found.* Second: order details of {ORDER_OPEN}. | 2 | PW |
| CONV-021 | An error keeps the conversation (D90) | "Give me total sales for this month"; then a message longer than 4000 characters; then "and last month?" | The long message gets the red *Your message is too long (max 4000 characters).*; the follow-up is the sales text for *Last month (…)*, with no divider. | 2 | PW |
