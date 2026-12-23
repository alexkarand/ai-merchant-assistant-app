# 01. Access and Permissions

Spec: 3.1, 3.3, 3.10, 4.3, 4.3.1, 7.0, 7.2.1, 7.2.2, 7.2.6, 8.2, 8.8, 19.3, D2, D80, D108.

**Preconditions**: settings baseline; accounts of 00 §0.2.

## Menu, page and session

| ID | Case | Steps / input | Expected | P | Auto |
|---|---|---|---|---|---|
| ACC-001 | Menu entry and page | Sign in as `{ADMIN_FULL}`. Open *Content › AI Merchant Assistant*. | Menu item labelled *AI Merchant Assistant* under *Content*. Page title *AI Merchant Assistant*. The chat page loads in the Admin with the empty-log text (UI-001), the History sidebar and the selected model's name in the message box. | 1 | PW |
| ACC-002 | Menu hidden without the menu resource | Sign in as `{ADMIN_NO_MENU}`. Look under *Content*. | No *AI Merchant Assistant* menu item (`aclProtected`). | 1 | PW |
| ACC-003 | Server-side role check on `models` | As `{ADMIN_NO_MENU}`, call `GET models` with that admin's token (API). | HTTP 200 (D109), body `{"type":"error","text":"You do not have permission to use the AI Merchant Assistant. Ask an administrator to grant it to your role."}`. | 1 | API |
| ACC-004 | Server-side role check on `chat` | As `{ADMIN_NO_MENU}`, `POST chat {"message":"hi"}`. | HTTP 200 with the same text. No job is created. | 1 | API |
| ACC-005 | Role revoked while the page is open | As `{ADMIN_FULL}` open the page. In another session remove the app's menu resource from the role. Send "Show the latest product". | Red error: *You do not have permission to use the AI Merchant Assistant. Ask an administrator to grant it to your role.* (check runs on every request). Restore the role afterwards. | 2 | M |
| ACC-006 | Page outside the Admin | Open the extension page URL directly in a new browser tab (no Admin, no IMS context). | Red alert: *Open this page from the Commerce Admin to use the AI Merchant Assistant.* | 2 | PW |
| ACC-007 | Missing / invalid token | Call `POST chat` without `Authorization`, then with `Bearer invalid`. | HTTP 401 from the gateway (no chat body required). | 2 | API |
| ACC-008 | Expired session token | Call `POST chat` with an expired admin token (or one whose payload `type` ≠ `access_token`). | HTTP 401 `{"type":"error","text":"Your Admin session has expired. Please reload the page."}`. | 3 | API |
| ACC-009 | Gateway 401 shown on the page | Let the Admin session expire (or block the IMS token refresh), then send a message. | The page shows *Your Admin session has expired. Please reload the page.* | 3 | M |
| ACC-010 | App not associated | On a workspace whose app is not associated with an instance (or after removing the association), open the page / call `models`. | HTTP 503 *The AI Merchant Assistant is not connected to a Commerce instance yet. Install it in Apps > App Management.* | 3 | M |
| ACC-011 | `chat-status` and `download` skip the role check | As `{ADMIN_FULL}` send a message, take the `job_id`; remove the menu resource from the role; poll `chat-status?job_id=…`. | The finished result is still returned (identity check only). Restore the role. | 3 | API |
| ACC-012 | Commands need the role too | As `{ADMIN_NO_MENU}`, `POST chat {"message":"/help"}` and `{"message":"/config debug on"}`. | HTTP 200 with the permission text; the setting is unchanged. | 1 | API |

## The app's permissions (D108)

| ID | Case | Steps / input | Expected | P | Auto |
|---|---|---|---|---|---|
| ACC-033 | Tool runs with the S2S credential, not the admin's role | Give `{ADMIN_READ}`'s Commerce role no *Sales › Orders* ACL. Send "Show the last 5 orders". | Orders table is shown (tools run with the technical account). Restore. | 3 | M |
| ACC-034 | The app's permissions in User Roles | Open *System › Permissions › User Roles › {role} › Role Resources* and find *Apps permissions › AI Merchant Assistant*. | Two nodes: *Menu › AI Merchant Assistant* and *Permissions* with *Make changes*, *Read data*, *Settings and models* (Commerce sorts them by label). | 1 | PW |
| ACC-035 | *Read data* alone: lookups, no changes | As `{ADMIN_READ}` send "Show the latest product", then "Set the price of {SKU_A} to 1". | Product shown. Then no confirmation card: the reply says the Admin role does not allow changes and names the *Make changes* permission (AI-judged); the price is unchanged. | 1 | PW |
| ACC-036 | *Make changes* includes the read tools | As `{ADMIN_WRITE}` send "Show the latest product", then "Set the price of {SKU_A} to 1", **Cancel**. | Product shown; then a confirmation card; *Cancelled - no changes were made.* | 1 | PW |
| ACC-037 | Neither *Read data* nor *Make changes* | As `{ADMIN_PAGE_ONLY}` open the page and send "Show the latest product". Then `/help`, `/usage`, `/new`. | The page and its model line load. Red *Your Admin role does not allow using the assistant's tools. Ask an administrator to grant Read data or Make changes to your role in System > Permissions > User Roles (Role Resources: Apps permissions > AI Merchant Assistant > Permissions).*, and the spend line does not change (no job, no model call). The three commands answer normally. | 1 | PW |
| ACC-038 | Confirm refused without *Make changes* | As `{ADMIN_FULL}` send "Set the price of {SKU_A} to 1". Before confirming, remove *Make changes* from the role, then click **Confirm**. Grant it again and click **Confirm** while the countdown runs. | First: red *Your Admin role does not allow making changes, so this change was not applied. Ask an administrator to grant Make changes to your role in System > Permissions > User Roles (Role Resources: Apps permissions > AI Merchant Assistant > Permissions).*; the price is unchanged and the card's buttons are active again. Second: the change is applied. Restore the price. | 2 | M |
| ACC-039 | Cancel without *Make changes* | As in ACC-038, but click **Cancel** after removing *Make changes*. | *Cancelled - no changes were made.* Restore the role. | 3 | M |
| ACC-040 | Settings commands need *Settings and models* | As `{ADMIN_READ}`: `/config`, `/config debug on`, `/settings`, `/models`, `/models refresh`, `/providers`, `/help`. | Each of the first six: red error, e.g. *Your Admin role does not allow /config. Ask an administrator to grant Settings and models to your role in System > Permissions > User Roles (Role Resources: Apps permissions > AI Merchant Assistant > Permissions).* (`/settings` names `/config`; the others name `/models` and `/providers`). `debug` is unchanged and no model list is reloaded. `/help` still lists every command. | 1 | PW |
| ACC-041 | *Settings and models* alone | As `{ADMIN_SETTINGS}`: `/models`, `/providers`, `/config`; then send "Show the latest product". | The three commands answer normally. The message gets the ACC-037 error. | 2 | PW |
| ACC-042 | The app's permissions without the page | As `{ADMIN_NO_MENU}` (all three permissions, no menu resource), `POST chat {"message":"hi"}` and `GET models` (API). | HTTP 200 with the no-permission text (ACC-003): the check asks for the menu entry's resource, not the app's node. | 1 | API |
| ACC-043 | A role change starts a new conversation | As `{ADMIN_FULL}` send "Show the latest product". Remove *Make changes* (keep *Read data*), then send "What is its price?". Restore the role. | The second reply's `conversation_id` (network panel) differs from the first: the tool set changed (8.8). | 3 | M |
| ACC-044 | The page shows the no-permission text | As `{ADMIN_FULL}` open the page. In another session remove the app's menu resource from the role. Send "hi" in the open page. Restore the role. | Red *You do not have permission to use the AI Merchant Assistant. Ask an administrator to grant it to your role.*, not *Something went wrong contacting the assistant.* (the CDN would replace a 403, D109). | 1 | PW |
