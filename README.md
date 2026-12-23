# AI Merchant Assistant

An AI chat assistant for the **Adobe Commerce as a Cloud Service** (ACCS) Admin, built as an App
Builder **Commerce app** (App Management). Admins ask in plain language to search, report on and
update catalog, inventory, customers, B2B, orders and promotions. Every change is shown as a
preview first and is only made after the admin confirms it.

Examples of what an admin can type:

- "Show the 5 most recently added products"
- "Total sales this year compared with the same period last year"
- "Set the price of SKU ABC-123 to 99" (shows a preview to confirm)

## Where to start

| You want to | Read |
|---|---|
| Use, install or administer the app | [User guide](docs/user-guide/README.md) |
| Work on the code | [Developer guide](docs/developer-guide/README.md) |
| Know exactly how the app behaves, and why | [Specification](docs/specification/README.md), the source of truth for every change, and its [decision log](docs/specification/decisions.md) |
| Test the app | [Test cases](docs/test-cases/README.md) and [sample prompts](docs/test-prompts.md) |
| Solve a problem | [Getting started, 2.7](docs/developer-guide/02-getting-started.md#27-when-something-does-not-work) and [Deployment and troubleshooting](docs/developer-guide/14-deploy-and-troubleshooting.md) |

## How it works

- **Admin page**: a menu entry under *Content › AI Merchant Assistant* (`commerce/backend-ui/2`),
  protected by its own ACL resource, plus three app permissions in the role tree: *Read data*,
  *Make changes* and *Settings and models* (spec 4.3.1). The page has the chat log, the message box
  with the selected model, and a History sidebar.
- **Runtime actions** (package `ai-assistant`):

  | Action | Kind | Purpose |
  |---|---|---|
  | `chat` | web | Checks the admin's role, the settings and the rate limit. Answers commands (`/help`, `/config`, …) and Cancel at once; starts a job for a message or a Confirm. |
  | `chat-status` | web | The page polls it until the job's answer is stored. |
  | `chat-worker` | non-web | Runs the conversation loop with the AI model and the tools. |
  | `models` | web | The selected model and its price, for the line under the message field. |
  | `download` | web | Serves a CSV export to the admin who created it. |

- **Tools**: 46 tools (24 read, 22 write) run inside `chat-worker` and call the store's REST API
  with the app's server-to-server credential. Write tools only prepare a preview; the change runs
  when the admin confirms it.
- **Privacy**: sensitive results (customer, order and report data) are shown to the admin and are
  never sent to the AI model. Emails and phone numbers in messages are redacted before they are
  sent.
- **Storage**: App Builder State holds jobs, pending confirmations, conversations, cached store
  data and counters, all with a lifetime. App Builder Files holds the settings, the saved model
  lists and prices, which stay, and CSV exports, which expire.
- **AI providers**: one self-contained folder per provider in `lib/llm/providers/` behind a
  provider-neutral layer (Anthropic Claude and OpenAI). A provider is used when its API key is set.
  `/models refresh` loads the model lists from the providers' Models APIs, so no model ids are
  hard-coded.

Code layout: `src/commerce-backend-ui-2/actions/` (actions and `lib/`), `.../web-src/` (the
page), `app.commerce.config.ts` (app metadata, menu, permissions and API key fields), `test/`
(Jest), `scripts/` (developer tools).

## Requirements

- An ACCS instance (with B2B and Returns, if those tools are wanted; without them the tools are
  hidden).
- An Adobe Developer Console project with an App Builder workspace.
- An API key of at least one AI provider: Anthropic or OpenAI.
- Node.js 26 (see `.nvmrc`) and the Adobe I/O CLI (`aio`) with the App Builder plugins.

## Setup

### 1. Developer Console

In the workspace you deploy to:

- Add the **Adobe Commerce as a Cloud Service** API with an **OAuth Server-to-Server**
  credential. The actions get this credential through the `include-ims-credentials` annotation;
  no Commerce URL or credentials are set at deploy time.
- Keep the **I/O Management API** that App Builder projects use.

### 2. ACCS

Give the server-to-server credential's technical account an Admin role with access to the catalog,
inventory, customers, carts, sales, marketing, returns, B2B and stores. Spec
[4.4](docs/specification/04-configuration-and-access.md#44-server-to-server-credential-permissions)
lists every resource the role needs. This role is the limit of what the tools can do.

### 3. Build and deploy

```sh
npm ci
aio login
aio app use            # choose the org, project and workspace; writes .env and .aio
aio where              # check the workspace before you deploy
aio app deploy
```

**Keep the encryption key.** `AIO_COMMERCE_CONFIG_ENCRYPTION_KEY` in `.env` encrypts the API keys
saved in App Management. The build creates one when it is missing. Everyone who deploys to the same
workspace must use the same key; with another one the app cannot read the saved API keys. If the
workspace is already in use, get the key from the team before your first deploy. `aio app use` can
replace `.env`: keep a copy of the key, or use `aio app use --merge`. Never commit `.env` or `.aio`.

[`.env.example`](.env.example) lists the values you add to `.env` by hand; `aio app use` and the
build write all the others.

After the first deploy, install the app in *Apps › App Management* and associate it with the
Commerce instance. Admin users need a role that includes the app's menu resource, and the app's
permissions they should have: *Read data* (lookups), *Make changes* (every tool and Confirm) and
*Settings and models* (`/config`, `/models`, `/providers`).

### 4. Settings

1. In *Apps › App Management*, open the app's configuration, enter the API key of at least one AI
   provider (Anthropic, OpenAI) and turn on **Enable**. These are the only settings there.
2. Open *Content › AI Merchant Assistant* and type `/models refresh`, `/models`, then
   `/config model <id>` to select the model of every chat.
3. `/config` lists every other setting (conversation memory, how long previews and downloads are
   valid, safety limits, report limits, timezone, debug) with its default and allowed values.

There is no read-only mode: every change needs the admin's Confirm (D48). More detail is in
[chapter 4](docs/specification/04-configuration-and-access.md) and
[10.1](docs/specification/10-shared-services.md#101-settings) of the specification.

### 5. Updating the app

Run `aio app deploy` again. Settings, API keys and model lists are kept. That is enough for a change
of the actions or the page.

A change of the menu, the permissions or the fields in App Management (`app.commerce.config.ts` and
what it includes) reaches Commerce only with an upgrade: raise `metadata.version` in
`app.commerce.config.ts`, deploy, then upgrade the app in *Apps › App Management*. See
[14.2](docs/developer-guide/14-deploy-and-troubleshooting.md#142-when-commerce-must-be-told) of the
developer guide.

## Development

```sh
npm test            # Jest
npm run lint        # ESLint, Prettier and the provider check
npm run typecheck   # actions, page and tests
npm run spec:check  # the documents: generated parts, links, references
```

The [developer guide](docs/developer-guide/README.md) explains the code, with recipes for common
changes. All four checks must pass before a commit; CI runs the same four.

To add an AI provider, run `npm run provider:new -- <id> "<Display Name>" "<API name>"` and follow
[20.8](docs/specification/20-development-and-operations.md#208-adding-an-ai-provider) of the
specification; `npm run provider:check` lists what is still missing.

### Scripts against a deployed workspace

They read `.env` (written by `aio app use`), which must also contain `__OW_REGION` with the
namespace's region (for example `emea`). Jobs they start belong to the test user `chat-cli@local`.

**Billed** scripts call an AI model and cost money: use the cheapest model.

| Command | What it does |
|---|---|
| `npm run chat:cli -- [--model ID] "message"` | Sends one message to the deployed worker and prints the answer; `--conversation <id>` continues a conversation; `CHAT_CLI_ROUNDS=1` prints one line per model call. **Billed.** |
| `npm run measure -- --yes` | Runs the measurement scenarios and reports tools and tokens per turn. **Billed.** |
| `npm run check-models -- --yes --only id,id` | Two-turn check of each given model. **Billed.** |
| `npm run probe:accs [-- --writes]` | Checks which REST endpoints the ACCS instance answers. By default it only reads; `--writes` also tries the write endpoints, with empty or non-existing data, so nothing in the store changes. |

## Building the guides as PDF

The user guide and the developer guide are Markdown files in `docs/`. To build a PDF of each, you
need Node.js 26 and Google Chrome; no `.env` file is needed.

```sh
npm ci                          # once, if the packages are not installed yet
npm run guide:pdf               # the user guide
npm run guide:pdf -- developer  # the developer guide
```

| Guide | Written to |
|---|---|
| User guide | `docs/user-guide/ai-merchant-assistant-user-guide-v<n>.pdf` |
| Developer guide | `docs/developer-guide/ai-merchant-assistant-developer-guide-v<n>.pdf` |

- **Version.** `<n>` goes up with every commit that changes the guide or what it describes. Commit
  first: a PDF built with uncommitted changes gets `-modified` in its name.
- **Another file:** `npm run guide:pdf -- --out other.pdf`, or
  `npm run guide:pdf -- developer --out other.pdf`.
- **Another browser:** set `CHROME_PATH=/path/to/chrome` to use another Chrome or Chromium.
- **Code reference.** Appendix A of the developer guide is generated from the code. After changing
  an export or its doc comment, run `npm run guide:reference` before building the PDF.

The PDFs are not kept in git. How to edit the guides is described in their READMEs
([user guide](docs/user-guide/README.md), [developer guide](docs/developer-guide/README.md)).

## Testing

- [docs/test-cases](docs/test-cases/README.md): test cases for a deployed app, with a short smoke
  list to run after a deploy.
- [docs/test-prompts.md](docs/test-prompts.md): sample prompts per area, the tool each should use,
  and the requests the REST API cannot answer.
- [docs/accs-compatibility.md](docs/accs-compatibility.md): REST endpoint probe results on ACCS.
