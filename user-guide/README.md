# AI Merchant Assistant — User Guide

This guide is for the people who use the AI Merchant Assistant in the Adobe Commerce Admin
(merchandisers, catalog managers, customer service, operations and marketing staff) and for the
administrators who install it and decide who may use it.

## Contents

### Part I: Using the assistant

For everyone who works with the assistant in the Admin.

| Chapter | What it covers |
|---|---|
| [1. Introduction](01-introduction.md) | What the assistant is, what it can do and how it keeps your store safe |
| [2. Getting started](02-getting-started.md) | Opening the chat page, a tour of the page, your first questions |
| [3. Asking questions](03-asking-questions.md) | How answers look (text, tables, JSON, CSV), follow-up steps, ambiguous names, tips for good requests |
| [4. Making changes](04-making-changes.md) | The confirmation card: preview, Confirm, Cancel, time limits |
| [5. Conversations and History](05-conversations-and-history.md) | What the assistant remembers, when it forgets, the History sidebar |
| [6. Commands](06-commands.md) | `/help`, `/models`, `/providers`, `/config`, `/usage`, `/new` |
| [7. Models, settings and costs](07-models-settings-and-costs.md) | Choosing the AI model, every setting, spend and message limits, the Debug panel |
| [8. What you can ask](08-what-you-can-ask.md) | Every area with example requests: catalog, categories, inventory, customers and B2B, orders, reports, promotions |
| [9. Privacy and data](09-privacy-and-data.md) | What is sent to the AI provider, what is kept and for how long |
| [10. Limitations](10-limitations.md) | What the assistant cannot do and where its figures are approximate |
| [11. Troubleshooting](11-troubleshooting.md) | Every message you may see, what it means and what to do; frequently asked questions |

### Part II: Setting it up

For the administrators who install the app and decide who may use it.

| Chapter | What it covers |
|---|---|
| [12. Administration](12-administration.md) | Prerequisites, installation, App Management settings, Admin roles and permissions, links to Adobe's documentation |

### Appendices

For quick reference.

| Appendix | What it covers |
|---|---|
| [A. Cheat sheet](appendix-a-cheat-sheet.md) | One page to keep at hand: Read and Write, commands, time limits, good requests, examples |
| [B. Glossary](appendix-b-glossary.md) | The words this guide uses, from abandoned cart to "you only" |

New users: read Part I, chapters [1](01-introduction.md)–[4](04-making-changes.md), then look up requests in [chapter 8](08-what-you-can-ask.md). Administrators setting the app up
for the first time: start with Part II, [chapter 12](12-administration.md). Keep the [cheat sheet](appendix-a-cheat-sheet.md) (Appendix A) at hand.

## About this guide

- **Source.** The guide describes the app as specified in the
  [specification](../specification/README.md), the source of truth for its behaviour. When the guide
  and the specification disagree, the specification is right and the guide must be fixed.
- **Kept up to date with the app.** Every change that alters what an admin sees or does (texts,
  replies, the page, commands, settings, permissions, installation) updates the affected chapters
  of this guide in the same commit as the code and the specification. Screenshots that no longer
  match the page are taken again. `npm run spec:check` fails while a text the guide quotes as the
  app's own words (*"…"*, the messages of chapter 11) is no longer in the specification or the
  code.
- **Screenshots** are in [images/](images/). They were taken on a Stage store with test data, with
  the cheapest AI model. Your store's data, model names and prices will differ. Where the text
  describes the parts of a picture, red numbered marks in the picture match the numbers in the
  text (a table's **#** column or **(1)**, **(2)** …). A retaken screenshot keeps its marks.
  Each picture and diagram has a caption under it, numbered by chapter (*Figure 4.1: The
  confirmation card*).
  Screenshots are taken at twice the screen's pixel density, so they stay sharp when enlarged or
  printed; the PDF shows them at half their pixel size.
- **History.** [HISTORY.md](HISTORY.md) lists the changes of this guide by version. Every commit that
  changes a chapter or a screenshot adds a line there. The new line's version is one more than the number
  in the name of a PDF built before the commit; it is not part of the PDF.
- **Diagrams** are written in [Mermaid](https://mermaid.js.org/). GitHub and most Markdown
  viewers draw them; the PDF (below) shows them as pictures.

## Making a PDF

From the root of the repository, with Node.js and Google Chrome installed:

```sh
npm install
npm run guide:pdf
```

This writes `docs/user-guide/ai-merchant-assistant-user-guide-v<n>.pdf` (A4): a title page, the contents,
then each part with its own title page and its chapters, each chapter on a new page, with the
screenshots, the diagrams drawn and page numbers. The parts, their chapters and their order come
from the contents above: a new chapter goes into the table of one part, or the PDF is not built.
Links between chapters work inside the PDF, and the chapters appear as bookmarks in the PDF
viewer. `npm run guide:pdf -- --out other.pdf` writes another file; `CHROME_PATH=/path/to/chrome`
uses another Chrome or Chromium. The PDF is not kept in git: build it again after the guide
changes. A chapter with the comment `<!-- pdf: one-page -->` (the cheat sheet) is set more
compactly so it fits one page; check that it still does after changing it.

**Version.** The PDF has its own version number `<n>`, independent of the app version: the number
of commits that changed the code, the specification, the test cases, this guide or the PDF script.
Every such change raises it, so a newer PDF always has a higher number. It is only in the file
name (`…-v152.pdf`), not on the title page or in the footer. A PDF built with uncommitted changes
to those files is marked `-modified` (`…-v152-modified.pdf`).
