# 5. Conversations and History

## 5.1 The assistant remembers your chat

Every chat is a conversation. The assistant remembers your earlier messages, what it did for them
and what happened to each prepared change (confirmed, cancelled, failed, still open or expired). So
follow-ups work:

| First message | Follow-up |
|---|---|
| "Give me total sales for this month" | "and last month?" |
| "Show order 000000148" | "add the comment *Called the customer* to it" |
| "Find products with color Red" | "disable the first two" |
| "Set the price of ABC-123 to 99" → Confirm | "and the special price to 89" |

**Customer, order and report results are not remembered by the AI**, because they were never sent to
it ([section 9.1](09-privacy-and-data.md#91-what-is-sent-to-the-ai-provider)). When a follow-up needs such data ("what is its grand total?"), the assistant runs
the tool again.

A follow-up sent as the first message of a new chat ("and last month?") makes the assistant ask what
you mean instead of guessing.

## 5.2 When a new conversation starts

You start a new conversation with **`/new`** (or `/clear`, or the **/new** link above the message
box). The page clears the log, the History and the spend line, and the assistant forgets the
earlier messages. Settings, the model and your usage figures do not change.

The app also starts a new conversation by itself:

| When | Setting |
|---|---|
| No message for **30 minutes** | `chat.memory_minutes` (5–120) |
| After **20 messages** | `chat.max_messages` (5–50) |
| The conversation grew too large to store | — |
| The AI model was changed | `model` |
| The effort was changed | `effort` |
| The tools available to you changed (your role, or the store's features) | — |

The log then shows a line: *"New conversation started - earlier messages are no longer
remembered."* (or *"… - the model changed. …"*). Repeat what the assistant needs to know.

![The line that marks a new conversation](images/new-conversation.png)

*Figure 5.1: A new conversation*

Why a limit? Every message sends the conversation so far to the AI model again, so long chats cost
more and answer more slowly. Start a new chat when you change topic.

If you send a second message while the first is still being answered (for example from a second
browser tab), it is refused with *"Still working on your previous message - please wait for its
answer."*

## 5.3 The History sidebar

![The History sidebar with the parts of a note numbered 1 to 3](images/history-sidebar.png)

*Figure 5.2: The History sidebar*

The **History** sidebar on the right lists every request you sent to the AI model, newest first.
Each note shows:

- **(1)** your request (at most two lines);
- **(2)** in grey, the latest reply to it: the first line of a text answer, a table's intro line (*"9
  promotion(s) found."*), *"CSV download: {file}"*, *"Preview: {summary}"* for a confirmation card (then
  its result), *"Error: …"*, or *"Working…"*;
- **(3)** for an open confirmation card or a CSV download, the same countdown as in the chat.

A note whose confirmation card still waits for your decision has the card's orange bar and a light
orange background, so you find it quickly; it turns plain once you confirm or cancel, or the card
expires. If a request gave several cards, the note says how many still wait, *"{n} previews: {summary of the first}"*.

Click a note to scroll the chat log to that request; it is highlighted for a moment. A *"New
conversation"* line separates requests of different conversations. Commands are not listed.

The **›** button collapses the sidebar to a narrow rail; the **History** button opens it again. The
browser remembers your choice. On a narrow window the sidebar starts collapsed and opens over the
chat; it closes after you click a note or press Escape.

The History is built in the page only. Reloading the page or `/new` clears it.
