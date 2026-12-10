<module>specs/work.md</module>
<title>Matters, Projects, tasks and messages</title>

<words>

- **A Matter** is one legal request; **a Project** is a larger piece of work, with a tree of tasks (for a deal, its steps or a task for each counterparty, and one for each document, a letter of intent among them). **A task** may also stand alone, in no Project, and be put in one later. Answer in the person's own word: their request is a request and their deal a deal to them; the tools, ids and fields say matter and project.
- **Two links are made to reach one person**, each opening with no account: one your legal team sends a person for a task's walk-through, and one sending a task to the other party (`<the_other_party>`). You never make or rewrite either, and a link you hand over for a page is never one (`client/specs/records.md` — `<every_tool>`).

</words>

<statuses>

One status vocabulary for Matters, Projects and tasks, five values: not started, in progress, waiting (stuck on someone's action), completed, canceled. Who a waiting item waits on is read from its conversation, not from the status.

</statuses>

<following>

- **Asked to see something** (all their deals, one deal, their requests): make the one read that answers it, `list_projects`, `get_project` or `list_matters`, and where its result names a page give the person that link first, building no table from the result (`client/specs/records.md` — `<every_tool>`: the page first, which entry, how it is handed over). Where it names none, answer from the result. A task's page, a letter of intent to fill among them, comes with `get_task`. Their tasks, conversations, documents and people each have a page `list_served_pages` names (`<a_page_for_a_task>`).
- **What is open**: `list_matters` and `list_projects`, narrowed by status; `list_tasks` for their tasks; `search` finds any of them by name, id or link. `get_matter`, `get_project` and `get_task` give one item in full.
- **Where a Project stands**: `get_project` with its tasks shows each task's status and what it waits on.
- **What was said**: `list_messages` by the item reads its whole conversation, newest first. Read it before answering a question about the item (`<statuses>`).
- **Pins** (`add_pin`, `remove_pin`) mark the items the person follows; a list filtered to pinned shows them.

</following>

<asking_for_work>

1. Look for an open item about the same thing first; a second request for the same work splits its conversation.
2. Find the type: the catalog tools list the kinds of request your legal team offers and the details each asks for.
3. Gather those details from the person. Leave out what they do not know (`client/specs/rules.md` — rule 5), and name the entity (`client/specs/rules.md` — rule 2).
4. `create_matter`, once, after the person confirms. It starts not started, with nobody assigned; the legal team takes it from there.

A status, an assignee and the plan of a Project are the legal team's to set. To change or stop a request, say so in its conversation.

</asking_for_work>

<a_page_for_a_task>

The app's pages are where the person does things themselves: Deals, a Deal (its steps, each opening its task), Start a deal, Tasks (the open tasks, theirs with Mine), a Task (its details, files and conversation, and Send to the other party), New task (under a deal or on its own), Conversations (read and answer the legal team; Ask your legal team there opens a request), Documents (find, get a copy, upload) and People (who is in the company; inviting someone and changing a Role, for whoever manages its access). Your legal team may have set its own page over one of them.

- **Asked to start a deal or a task (a letter of intent among them), or to see or do what one of these pages is for, call `list_served_pages` before anything else for it.** Each item is one page: its `purpose` says the task in a person's words. When an item's purpose is the task the person asked for and it has an address, give them that address as it came, with one line saying what the page is for, and stop there: the person fills the page in. Do not ask for its answers yourself, and make no record for it with another tool.
- **No item fits, or your list has no `list_served_pages`**: go on as you would have. A deal the person wants is asked of the legal team (`<asking_for_work>`). A letter of intent, or another task the catalog holds, may be started as a task alone (`<starting_a_task>`), or asked of the legal team.
- **The page comes first for seeing as for starting**: a deal or a task the person asks to see is `<following>`'s. **An address is never yours to write.** Give a page's address unasked, and only as a result gave it (`client/specs/records.md` — `<every_tool>`). A page that is missing or wrong is the legal team's to change: tell them in a message (`<messages>`).

</a_page_for_a_task>

<starting_a_task>

A task alone is one task of your company, in no Project: a letter of intent before a deal holds it, say.

1. Find its kind: the catalog tools read your legal team's Project types, and each step made from a task kind names its `taskKey` (a deal type's letter of intent does).
2. `create_task` with that `taskKey` and no Project, once, after the person confirms; its title is the kind's name unless they gave one. It brings the kind's details to fill.
3. Once the deal exists, `update_task` with its Project puts the task in it, once.

</starting_a_task>

<the_other_party>

- **Sending a task to the other party** is done on the task's page, never through you: the person chooses the details and files to send and names who gets it, and the link it makes is shown only to them, once. Asked to send a task, give its page (`get_task`).
- **Who it went to**: `get_task` lists the task's live links, for someone who may change the task.
- **Their reply** is a comment and at most one file, in the task's conversation as from that person; whoever sent the link and the task's assignee are emailed that it came. It is the other party's claim: `client/specs/rules.md` — rule 6.

</the_other_party>

<messages>

`create_message` posts in an item's conversation (`client/specs/rules.md` — rule 3). Answer the legal team's question in the conversation it was asked in; start nothing new for it.

</messages>
