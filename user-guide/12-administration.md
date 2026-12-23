# 12. Administration

This chapter is for the administrators who install the app and decide who may use it.

## 12.1 Prerequisites

| You need | For |
|---|---|
| **Adobe Commerce as a Cloud Service** (PaaS and Magento Open Source are not supported) | everything |
| An Adobe Developer Console project with an App Builder workspace, the **Adobe Commerce as a Cloud Service** API and an **OAuth Server-to-Server** credential | the app's access to the store |
| An Admin role for the credential's technical account ([12.6](#126-the-technical-accounts-role)) | what the tools may read and change |
| An API key of at least one AI provider: **[Anthropic](https://platform.claude.com/docs/en/api/overview)** or **[OpenAI](https://developers.openai.com/api/docs/quickstart)** | every chat message |
| Optional: **Adobe Commerce B2B** | companies and shared catalogs |
| Optional: **Returns (RMA)** | the returns report |

Whether the store has B2B and Returns is detected automatically; the matching requests simply are
not offered on stores without them.

## 12.2 Installation

1. In the Developer Console workspace, add the **Adobe Commerce as a Cloud Service** API with an
   **OAuth Server-to-Server** credential (keep the I/O Management API); see
   [Server-to-server authentication](https://developer.adobe.com/commerce/webapi/rest/authentication/server-to-server/).
2. In Commerce, give the credential's technical account an Admin role with the resources in [12.6](#126-the-technical-accounts-role).
3. Deploy the app to the workspace (`aio app deploy`; see the project's README and the
   [App Builder deployment guide](https://developer.adobe.com/app-builder/docs/guides/app_builder_guides/deployment/deployment/)).
4. In **Apps › App Management**, install the app and
   [associate it](https://experienceleague.adobe.com/en/docs/commerce/app-management/manage-app/manage-app#associate-an-app) with the Commerce instance.
5. Open the app's **[Configuration](https://experienceleague.adobe.com/en/docs/commerce/app-management/manage-app/manage-app#configure-settings)**, enter the API key of each AI provider you want to use and set
   **Enable** to Yes ([12.3](#123-app-management-configuration)).
6. Give the app's page and permissions to the Admin roles that should use it ([12.4](#124-who-may-use-the-assistant)).
7. Open **Content › AI Merchant Assistant** and choose the model: `/models refresh`, `/models`,
   `/config model <id>`. Review the other settings with `/config` ([section 7.2](07-models-settings-and-costs.md#72-settings)).

No Commerce URL or password is entered anywhere: the store comes from the App Management
association, the credential from the workspace.

```mermaid
flowchart TB
    subgraph DC["Adobe Developer Console"]
        S1["1 · Commerce API + OAuth Server-to-Server credential"]
    end
    subgraph ADM["Commerce Admin"]
        S2["2 · Admin role for the technical account"]
        S4["4 · App Management: install and associate"]
        S5["5 · Configuration: API keys, Enable"]
        S6["6 · User Roles: page and permissions"]
    end
    subgraph CLI["Command line"]
        S3["3 · Deploy the app: aio app deploy"]
    end
    subgraph CHAT["Chat page"]
        S7["7 · /models refresh, /config model"]
    end
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

*Figure 12.1: The installation steps*

## 12.3 App Management configuration

*Apps › App Management › AI Merchant Assistant › Configuration* holds only what is set once:

![The app's configuration in App Management](images/app-management-config.png)

*Figure 12.2: The app's configuration in App Management*

| Field | Default | Notes |
|---|---|---|
| **General – Enable AI Merchant Assistant** | No | Off: messages and commands answer *"The AI Merchant Assistant is disabled. An administrator can enable it in the app's settings in Apps > App Management."* |
| **AI – Anthropic API Key** | empty | Stored encrypted. Anthropic's models are offered when it is set |
| **AI – OpenAI API Key** | empty | Stored encrypted. OpenAI's models are offered when it is set |

With no API key at all, the page shows *"AI Merchant Assistant: no AI provider API key is
configured. Please enter one in Apps > App Management."* After adding or changing a key, run
`/models refresh` in the chat; `/providers` warns when the saved list was made with another key.

The fields are on the **Global** scope. Change them and click **Save**; they apply to the next
request, without a redeploy.

Every other setting, the model included, is changed in the chat with `/config` ([section 7.2](07-models-settings-and-costs.md#72-settings)).

## 12.4 Who may use the assistant

Access is set in **System › Permissions › [User Roles](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles)**, on a role's **Role Resources**, under
**Apps permissions › AI Merchant Assistant**:

![The app's resources in the role tree](images/role-resources.png)

*Figure 12.3: The app's resources in the role tree*

| Resource | Allows |
|---|---|
| **Menu › AI Merchant Assistant** (the page) | The menu entry and the chat page, `/help`, `/usage` and `/new`. Needed for everything below |
| **Permissions › Read data** | Messages, with the read tools only |
| **Permissions › Make changes** | Messages with every tool (reads included) and **Confirm** of a change |
| **Permissions › Settings and models** | `/config`, `/models`, `/models refresh`, `/providers` |

Typical roles:

| Role | Page | Read data | Make changes | Settings and models |
|---|---|---|---|---|
| Analyst, viewer | ✓ | ✓ | | |
| Merchandiser, customer service | ✓ | | ✓ | |
| Administrator of the app | ✓ | | ✓ | ✓ |
| Budget owner (models and limits only) | ✓ | | | ✓ |

- Granting **Permissions** grants all three. The *Administrators* role (all resources) has them all.
- A role with the page but neither *Read data* nor *Make changes* can open the page and use `/help`,
  `/usage` and `/new`; a message gets *"Your Admin role does not allow using the assistant's tools.
  Ask an administrator to grant Read data or Make changes to your role in System > Permissions >
  User Roles (Role Resources: Apps permissions > AI Merchant Assistant > Permissions)."*
- Without the page resource, the menu entry is hidden and the page answers *"You do not have
  permission to use the AI Merchant Assistant. Ask an administrator to grant it to your role."*
- A role change applies from the next request. An open conversation started with other permissions
  starts over.
- Permissions cover reading and changing as a whole, not single areas or tools, and not single
  settings.

## 12.5 Two levels of permission

```mermaid
flowchart TB
    U[Admin user] -->|Admin role: page + Read data / Make changes / Settings and models| P[Chat page]
    P --> APP[AI Merchant Assistant]
    APP -->|technical account's role| S[Commerce REST API]
```

*Figure 12.4: The two levels of permission*

- **The admin's role** decides who can open the page and what they may do there ([12.4](#124-who-may-use-the-assistant)).
- **The technical account's role** ([12.6](#126-the-technical-accounts-role)) decides what the tools can reach in Commerce at all. Every
  tool runs with this account, not with the admin's own Commerce permissions. An admin whose own role
  has no access to orders can still read orders through the assistant if their role grants *Read
  data*. Grant the app's permissions with that in mind.

## 12.6 The technical account's role

The OAuth Server-to-Server credential's technical account needs an Admin role in Commerce with these
resources, which the tools use through the Commerce REST API. A missing one shows in the chat as *"Commerce API error (403 …)"*.

| Area | Resources | Used by |
|---|---|---|
| Catalog | Products (including update attributes), Categories, Product attributes, Attribute sets | catalog and category requests; names in reports |
| Inventory | Sources, Stocks, Stock-source links, Source items, Salable quantity, Low-quantity notifications; legacy stock items | inventory requests, sales analysis, shipment source |
| Customers | All customers (read, update, create), Customer groups, Tax classes | customer requests, company admins |
| Carts | Manage carts | abandoned carts |
| Sales | Orders (view, cancel, comment), Order items, Invoices (create), Shipments (create), Credit memos (read) | order requests, all sales reports |
| Marketing | Cart price rules, coupons | promotion and coupon requests |
| Returns | Returns (RMA) | returns report |
| B2B | Companies, Shared catalogs | companies, shared catalogs |
| Stores | All stores (websites, store views, configuration), Directory (countries, regions) | names, addresses, store timezone |

To let a group of admins only read, grant their role *Read data* and not *Make changes* ([12.4](#124-who-may-use-the-assistant)); the
technical account keeps its full role for the others.

## 12.7 Uninstalling

Uninstall the app in *Apps › App Management* by
[unassociating it](https://experienceleague.adobe.com/en/docs/commerce/app-management/manage-app/manage-app#unassociate-an-app). The saved settings and model lists stay in the
workspace's App Builder storage until the workspace is deleted; temporary data (conversations,
confirmations, CSV files) expires by itself.
