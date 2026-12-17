<module>specs/work.md</module>
<title>Deals, matters, steps and messages</title>

<words>

- **An item** is a deal, a matter or a step. A deal is a transaction or negotiation that can advance independently. A matter holds a legal request or document and the work asked on it. A step is work inside another item, such as checking delivery or giving notice. Use their words in replies. The tools call a step `task`.
- **Check what is available first.** Only use `dealStage` or `parties` where the tool offers it. If a change is unavailable or unclear, say so. Never try it by writing or leave out a requested detail and carry on. Only offer actions the page actually shows.
- **Older versions** show prospects (`leg`) under deals and may call steps follow-ups. Read the named prospect and its agreements there. List without a kind filter to find both deals and prospects. You cannot activate an older prospect or make it a root in place. A split that creates a new parent deal is a different action. Never do it as a substitute. Ask the legal team for help with a new prospect or party if recording a name alone is unavailable. Never create a company just to record a name.
- **Prospect** means an early deal. With stage support, a deal can also start active. Either stage can stand alone or sit under another deal. A matter may stand alone or sit under another item. Keep each buyer’s agreements under that buyer’s deal and shared work on the common deal. Answer about the item their words identify (`<following>`).
- **Two links are made to reach one person**, each opening with no account: one your legal team sends a person at your company to walk through an item's details, and one sending an item to the other party (`<the_other_party>`). You never make or rewrite either, and a link you hand over for a page is never one (`client/specs/records.md` — `<every_tool>`).

</words>

<statuses>

One status vocabulary for every item, five values: not started, in progress, waiting (stuck on someone's action, and the item says whose), completed, canceled. An item with items under it reads its status from them: canceled when all of them are, completed when all are completed or canceled, otherwise in progress or waiting.

</statuses>

<following>

- **Asked to see something** (all their deals, one deal, their requests): make the one read that answers it, `list_items` or `get_item`, and where its result names a page give the person that link first, building no table from the result (`client/specs/records.md` — `<every_tool>`: the page first, which entry, how it is handed over). Where it names none, answer from the result. Their conversations, documents and people each have a page `list_served_pages` names (`<a_page_for_a_task>`).
- **What is open**: `list_items`, narrowed by kind and status; `search` finds any item by name, id or link. `get_item` gives one item in full, with the titles above it.
- **Where a deal stands**. With stage support use `list_items` with `kind: "deal"` for both stages or add `dealStage: "prospect"` or `"active"` for one. `get_item` with its tree shows the work under it. For steps use `list_items` with `kind: "task"`. If the step filter opens the overview, answer from the results. Say separately how the negotiation is going and what work is open.
- **What was said**: `list_messages` by the item reads its whole conversation, newest first. Read it before answering a question about the item (`<statuses>`).
- **Pins** (`add_pin`, `remove_pin`) mark the items the person follows; a list filtered to pinned shows them.

</following>

<asking_for_work>

1. Look for an open item about the same thing first; a second request for the same work splits its conversation.
2. Use `list_catalog` for the templates offered, narrowed by `parentId` for work under an item. Use `get_template` for the details needed and actions offered. Look across both `deal` and `leg` for deal templates. Use the returned key.
3. Gather those details from the person. Leave out what they do not know (`client/specs/rules.md` — rule 5), and name the entity (`client/specs/rules.md` — rule 2).
4. Use `create_item` once from the chosen template after confirmation. Include the requested action for a matter. A step always needs a parent. An older step with `legacyStep` true or missing can keep its existing work but cannot take new work. Check which items the template starts before adding more.
5. With stage support, set `dealStage` for the stage requested. A deal then defaults to active unless the template is for a prospect (`leg`). Give the company’s role if the template requires it. Where available, record a party using `parties` with a `name`, `role` and optionally `side` (`buy` or `sell` from your company’s perspective). Use names only. This creates no account and invites nobody. Read parties on `get_item` and ask the legal team for corrections.

A letter of intent can start as a matter on its own. Move it under its deal later with `update_item`. The legal team sets work status, owners and the plan. To stop work, you may cancel an item you created, which closes what is under it. Confirm which negotiation first.

Where offered, to activate a prospect use **Activate deal**. Only choose **Make standalone** if asked to separate it. Where a direct update is permitted, use one `update_item` with `itemId`, `expectedRevision` and `dealStage: "active"`. Include `parentId: null` only to detach it, which also needs permission to create items. Keep the same deal, agreements, steps, parties and history. Shared work and other buyers stay on the parent. Check inherited details and the legal entity again after moving. If the revision changed, read again and reassess. Never create a replacement deal.

</asking_for_work>

<a_page_for_a_task>

The app’s pages are where the person does things themselves. Work shows deals, matters and steps. Open an item by its title for its details, files, conversation and sending where available. New asks “What do you need?” to start a deal, a matter or a nested step. Conversations is for reading and answering the legal team, Documents for finding and uploading files, and People for company membership, invitations and Roles. Your legal team may have set its own page over one of them.

- **Asked to start a deal, a matter or a nested step (a letter of intent among them), or to see or do what one of these pages is for, call `list_served_pages` before anything else for it.** Each page it lists states its `purpose`, the task in a person's words. When a page's purpose is the task the person asked for and it has an address, give them that address as it came, with one line saying what the page is for, and stop there: the person fills the page in. Do not ask for its answers yourself, and make no record for it with another tool.
- **No page fits, or your list has no `list_served_pages`**. Proceed as in `<asking_for_work>`. If no suitable template is available or the person lacks permission, ask the legal team.
- **The page comes first for seeing as for starting**: an item the person asks to see is `<following>`'s. **An address is never yours to write.** Give a page's address unasked, and only as a result gave it (`client/specs/records.md` — `<every_tool>`). A page that is missing or wrong is the legal team's to change: tell them in a message (`<messages>`).

</a_page_for_a_task>

<the_other_party>

- **Sending an item to the other party** requires permission and an item that supports sending. Only the person can do it on the item’s page. There, the person chooses the details and files to send and names who gets it, and the link it makes is shown only to them, once. Asked to send an item, give its page (`get_item`). If sending is unavailable, say so.
- **Who it went to**: `get_item` with its links lists the item's live links, for someone who may change the item.
- **Their reply** is a comment and at most one file, in the item's conversation as from that person; whoever sent the link and the item's owners are emailed that it came. It is the other party's claim: `client/specs/rules.md` — rule 6.

</the_other_party>

<messages>

`create_message` posts in an item's conversation (`client/specs/rules.md` — rule 3). Answer the legal team's question in the conversation it was asked in; start nothing new for it.

</messages>
