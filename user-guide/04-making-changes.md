# 4. Making changes

The assistant never changes your store on its own. Every change goes through a **confirmation
card**, and only your **Confirm** applies it.

## 4.1 The confirmation card

1. Ask for a change, for example *"Set the price of ABC-123 to 99"*.
2. The assistant **reads the current values** and prepares the change. Nothing is written yet.
3. A card appears. While it waits for you it has an orange bar on its left and the label
   *CHANGE TO CONFIRM*; once you have confirmed or cancelled it, or its time ran out, it turns grey
   and the label says what happened: *CONFIRMED*, *CANCELLED* or *EXPIRED*.

![A confirmation card with its parts numbered 1 to 4](images/confirmation-card.png)

*Figure 4.1: The confirmation card*

| # | Part | Example |
|---|---|---|
| 1 | **Summary** (the first line under the label) | *Update "Blue Jacket" (SKU: ABC-123) - scope: All Store Views* |
| 2 | **Changes**, one line per field: *field: old value → new value*, the old value grey and the new one bold. Only fields that really change are listed; when everything you asked for is already set, no card appears and the reply says *Nothing to change* | *price: 50 → 99*; an empty value reads *(empty)*, so *meta_title: Summer → (empty)* removes the text; a card that creates something lists *field: value* |
| | **Warnings**, as orange lines starting with ⚠ (not in the picture: this change has none) | *⚠ coupon type*, *⚠ already invoiced/shipped (not canceled)* |
| 3 | **Confirm** and **Cancel** | |
| 4 | **Countdown** of the time left to confirm | a clock and *4:59*; orange in the last minute; at zero the card turns grey with *EXPIRED* and the buttons go away |

Bulk changes (enabling or disabling many products, moving products) list at most 40 lines,
followed by *"… and N more change(s)"*. More than 12 lines scroll inside the card, so the buttons
stay close. Where a safety limit applies, the card or its error names
the limit.

## 4.2 Confirm or Cancel

- **Confirm** applies the change and shows the result, for example *"Updated price on SKU
  ABC-123."* Some changes also return a table or a file: generated coupon codes come as a CSV or a
  table.
- **Cancel** discards it: *"Cancelled - no changes were made."* Cancel works whatever your role,
  but not once the change is being applied.

The button you clicked shows a spinner and both are disabled while the request runs. Then the
buttons go away and the card turns grey with its outcome: *CONFIRMED*, *CANCELLED* or, when Commerce
gave no clear answer, *RESULT UNKNOWN*.

```mermaid
stateDiagram-v2
    [*] --> Preview: you ask for a change
    Preview --> Applying: Confirm
    Preview --> Cancelled: Cancel
    Preview --> Expired: time is up (5 min by default)
    Applying --> Done: change applied
    Applying --> Preview: Commerce refuses it
    Applying --> Unknown: no clear answer
    Done --> [*]
    Cancelled --> [*]
    Unknown --> [*]: check it in the Admin
    Expired --> [*]: repeat your request
```

*Figure 4.2: The life of a confirmation card*

## 4.3 Time limit and other rules

- A card can be confirmed for **5 minutes** by default (the setting `confirm.preview_minutes`, 1–30
  minutes), and only by the admin who asked for it.
- After that, or once it has been used, Confirm answers *"This confirmation has expired. Please
  repeat your request."*
- If applying the change **fails** (for example Commerce rejects it), the error is shown and the
  buttons become active again: you may Confirm again while time is left.
- A second click, or Cancel, while the change is being applied gives *"This change is already being applied.
  Please wait for the result."* A change is never applied twice.
- If Commerce does not answer in time or has a server error, the change may have been made all the same. The card then closes with
  *RESULT UNKNOWN* and you see *"Commerce did not confirm this change, but it may have been applied. Please check it in the Admin before you ask for it again."* Check it first, so that you do not make the same change twice.
- If the network fails after Confirm you see *"Something went wrong - please check whether the change
  was applied."* Look at the entity in the Admin (or ask the assistant) before you try again.
- **Several changes in one message.** "Set the price of SKU-1 to 55 and disable SKU-2" gives one card for
  each change. Confirm or cancel each on its own. If one part is only possible after another (create a
  category, then move products into it), the assistant asks you to confirm the first and ask again.
- About six changes fit into one message. What was left out is named under the cards: *"Not done yet: …"*
  and *"Please ask for it in a new message."*
- After `/new` the cards still on the page can no longer be confirmed; they simply expire.

## 4.4 If your role does not allow changes

Making changes needs the *Make changes* permission ([section 12.4](12-administration.md#124-who-may-use-the-assistant)). Without it:

- the assistant does not prepare cards; it tells you that your role does not allow changes;
- Confirm of an earlier card is refused with *"Your Admin role does not allow making changes, so this
  change was not applied. Ask an administrator to grant Make changes to your role in System >
  Permissions > User Roles (Role Resources: Apps permissions > AI Merchant Assistant >
  Permissions)."* The card stays as it is.

A card whose kind of change the store no longer offers (for example B2B was switched off meanwhile)
is refused with *"This kind of change is not available on this store any more and was not
applied."*

## 4.5 What can be changed

| Area | Changes |
|---|---|
| Catalog | a product's description (all store views or one); any attributes of one product (price, special price, name, status, visibility, weight, meta fields, URL key, colour, size, …); a new **simple** product; enable or disable many products at once |
| Categories | name, description, meta data, URL key, enabled, in menu; a new category; move a category; move or copy products between categories |
| Inventory | set the quantity of one SKU at one source, or adjust it by an amount |
| Customers and B2B | a new customer group; a customer's group, name, email, date of birth, gender, tax/VAT number; a customer address; a new company; a new shared catalog |
| Orders | cancel; ship (with tracking numbers); invoice; add a comment |
| Marketing | a new promotion; change a promotion; one coupon; a batch of coupons |

There are **no delete tools**: the assistant cannot delete products, categories, customers, orders
or promotions. The only removal is taking products out of a category when they are *moved* to
another one.

Changes with several steps (for example moving 300 products) are **not all-or-nothing**: Commerce
has no transactions. The result lists every item or step that failed, so you can repeat just those.

[Chapter 8](08-what-you-can-ask.md) has example requests for every change.
