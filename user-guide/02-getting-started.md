# 2. Getting started

## 2.1 Opening the chat page

In the Commerce Admin, open **Content › AI Merchant Assistant**.

If the entry is missing, your Admin role does not include the app's page; ask an administrator
([section 12.4](12-administration.md#124-who-may-use-the-assistant)). If the page says *"Open this page from the Commerce Admin to use the AI Merchant
Assistant."*, it was opened outside the Admin: open it from the menu.

## 2.2 A tour of the page

![The chat page with its parts numbered 1 to 7](images/chat-page-tour.png)

*Figure 2.1: The parts of the chat page*

The numbers match the red marks in the picture.

| # | Part | What it does |
|---|---|---|
| 1 | **Chat log** | Your messages (light-blue bubbles on the right) and the assistant's replies (on the page itself, without a bubble), in order. Only the log scrolls; the message box stays at the bottom. While it is empty it says *"Chat with the assistant."*, *"Ask about products, stock, customers, orders, reports or promotions."* and *"Every change is only made after you confirm it."* |
| 2 | **Command links** | **/new · /help** above the message box. A click runs the command as if you had typed it. Hover over one for a short explanation. |
| 3 | **Message field** | Type your request. **Enter** sends it, **Shift + Enter** starts a new line. The field grows with the text up to about eight lines. |
| 4 | **Model line** | Under the field, on the left: the name of the AI model that answers and its effort, for example *Claude Haiku 5.5 · medium* (hover for the provider and ID). It is read-only; both are changed with commands ([section 7.1](07-models-settings-and-costs.md#71-ai-providers-and-models)). *"No model - type /models"* means none is selected yet. |
| 5 | **Send** | Sends the message. Disabled while a request is running. |
| 6 | **Spend line** | Under the message box, after the first answer: what this chat has cost so far, and its tokens ([section 7.3](07-models-settings-and-costs.md#73-what-a-message-costs)). |
| 7 | **History** | The sidebar on the right: one note per request you sent to the AI, newest first. Click a note to scroll to it ([section 5.3](05-conversations-and-history.md#53-the-history-sidebar)). The **›** button collapses it. |

While a request runs, a spinner with *Working…* and the seconds since you sent it is shown, and
Send and the buttons of earlier replies are disabled.

Reloading the page clears the log and the History. The assistant's memory of the conversation on
the server simply runs out after a while ([section 5.2](05-conversations-and-history.md#52-when-a-new-conversation-starts)).

## 2.3 If no model is selected yet

When the app has just been installed, the empty log says:

> No AI model is selected. Type /models to see the available models and /config model <id> to
> choose one (/models refresh loads the list from the AI providers).

Someone with the *Settings and models* permission has to choose the model once, for everybody:

1. `/models refresh` loads the models and prices from the AI providers.
2. `/models` lists them with their prices.
3. `/config model <id>` selects one, for example `/config model claude-haiku-5-5`.

See [section 7.1](07-models-settings-and-costs.md#71-ai-providers-and-models) for how to choose. Until a model is selected only commands work.

## 2.4 Your first questions

Try a few read-only requests; they change nothing:

- "Show the 5 most recently added products"
- "Give me total sales for this month"
- "List products whose stock quantity is at or below 5"
- "Give me a list of active promotions"

![A table answer](images/reply-table.png)

*Figure 2.2: A table answer*

Then try a follow-up in the same chat, for example "and last month?" after the sales total. The
assistant remembers the conversation ([section 5.1](05-conversations-and-history.md#51-the-assistant-remembers-your-chat)).

Under the message box, the **spend line** shows what this chat has cost so far:

> Spent in this chat: $0.2104 · 45,120 in · 1,210 out

## 2.5 Your first change

Ask for a change, for example "Set the price of ABC-123 to 99". The assistant does not change
anything yet: it shows a **confirmation card** with the current and the new value. Click
**Confirm** to apply it, or **Cancel**. [Section 4.1](04-making-changes.md#41-the-confirmation-card) explains the card.

## 2.6 Getting help in the chat

Type `/help` for the list of commands, or `/help <command>` (for example `/help config`) for how to
use one. [Chapter 6](06-commands.md) describes every command.
