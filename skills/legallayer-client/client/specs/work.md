<module>specs/work.md</module>
<title>Deals, matters, steps and messages</title>

<words>

- **An item** is a deal, a matter or a step. A deal is a transaction or negotiation that can advance independently. A matter holds a legal request or document and the work asked on it. A step is work inside another item, such as checking delivery or giving notice. Use their words in replies. The tools call a step `task`.
- **Check what is available first.** Only use `dealStage` or `parties` where the tool offers it. If a change is unavailable or unclear, say so. Do not try it by writing. Do not leave out a requested detail and carry on. Only offer actions the page actually shows.
- **A new prospect or party.** Ask the legal team for help if recording a name alone is unavailable. Never create a company just to record a name.
- **Prospect** means an early deal. With stage support, a deal can also start active. Either stage can stand alone or sit under another deal. A matter may stand alone or sit under another item. Keep each buyer’s agreements under that buyer’s deal and shared work on the common deal. Answer about the item their words identify (`<following>`).
- **Two links are made to reach one person**, and each opens with no account. Your legal team sends one to a person at your company to walk through an item's details. The other sends an item to the other party (`<the_other_party>`). Do not make or rewrite either. A link you hand over for a page is neither of them (`client/specs/records.md` — `<every_tool>`).

</words>

<statuses>

Every item uses one status vocabulary with five values: not started, in progress, waiting, completed and canceled. Waiting means the item is stuck on someone's action, and the item says whose. An item with items under it takes its status from them. It is canceled when all of them are canceled, completed when all are completed or canceled, and otherwise in progress or waiting.

</statuses>

<a_page_for_a_task>

**Match the task before doing it.** Use the pages served to this person at the selected company. LegalLayer selects the personal version first, then the company version, then the shared version, with the standard page as fallback. Drafts never apply. Messages, Organization, Account and sign-in are fixed.

Start at the first step of the requested task. Carry forward the company, target and choices the person already made. Only enter a later step when asked. Apply this to every published workflow, including custom forms.

1. **Work lists.** “What are all my deals?”, “show my deals” and “list my deals” all need one `list_items` with `kind: "deal"`, `archived: "false"` and the company as required. A prospect is a stage of a deal. Keep both stages for all deals, narrow to one when requested and include matters only for broader work or an explicit request. Use `<following>` for other scopes. Work supports deals or matters, a deal stage, a subtree, your own assignments, one status and the archive choice. Extra options, even `limit`, sorting or a cursor, suppress the link. Retry once without incidental extras. Keep every requested constraint. For steps alone the standard link opens the overview, so look for a matching page instead.
2. **A specific record.** Resolve the name if needed. Use `get_item` for a concrete item page to check details, see recent messages or linked documents, manage steps, activate a prospect or send the item where offered. A preview alone cannot handle a full conversation, reply or upload. Resolve only what the destination needs. A search hit or unfilled parameter is insufficient. Never expand the item tree or read the conversation just to provide a link.
3. **New work.** Find a form for the exact request. For work under an existing item, resolve it first and use `list_catalog` with its `parentId` and the requested kind. Keep that parent on every search. For standalone work, use `get_template` for a known template or `list_catalog` with the requested kind. For missing, broad or paginated matches, refine the search with the full name or a more precise term. Use a returned page only if all choices fit and the parent and scope match.
   - “Create an LOI for a new prospect” means `kind: "matter"`, `q: "LOI"`. Link to “Start a letter of intent” with only the available LOI types. If they named the type, use that form alone. Leave new party details to the form. Never create a separate prospect, invite anyone or attach to an existing deal by inference.
   - Apply the same rule to NDAs, deals, matters and steps. Leave intake and submission to the person. Use the general New menu only for an open-ended request to browse what they can start.
4. **Any other task or missing match.** Use `list_served_pages` to find a page whose stated purpose covers the task, following its cursor as needed. Examples include Documents for uploads, People for invitations or access changes, Pages for recent work and custom pages for company workflows. Check for a specific form or record when a general page would lose a requested filter or target. Use only a concrete address returned by the tools.

**For each part covered by a page**, follow `client/specs/records.md` — `<every_tool>` and stop there for that part. Give one link per independent task and the privacy notice once. An action verb alone does not ask you to bypass the form. Never describe the action as completed just because you supplied its link.

**When the person explicitly asks for an answer in chat or direct execution, or no suitable page covers a part**, handle only that work under the relevant procedure. Preserve the intended company, record, scope and supplied details. When no exact form link came, check for a dedicated form in `list_served_pages`. If none fits, say the focused link is unavailable. Ask only for a choice that would resolve the match. Never use a broader page as a substitute or treat a missing page as permission to act.

</a_page_for_a_task>

<following>

- **Reading records.** Use these reads to resolve a destination, give a requested answer or handle uncovered work.
- **Archive scope** applies to links, searches, counts and answers. Use `archived: "false"` on `list_items`, even for “all”. Use `archived: "true"` for archived work alone. Only when explicitly asked to include both sets, use `archived: "all"` if offered, otherwise omit the filter for both. Check the scope of the returned link. Respect that scope when resolving names and reading nested items. Completed and canceled work may still be unarchived.
- **What is open.** Use `list_items`, narrowed by kind and status. `search` finds any item by name, id or link. `get_item` gives one item in full, with the titles above it.
- **Where a deal stands.** With stage support, use `list_items` with `kind: "deal"` for both stages or add `dealStage: "prospect"` or `"active"` for one. `get_item` with its tree shows the work under it. For steps use `list_items` with `kind: "task"`. Say separately how the negotiation is going and what work is open.
- **What was said.** `list_messages` by the item reads its whole conversation, newest first. Read it before answering a question about the item (`<statuses>`).
- **Everything, or what is new.** `list_conversations` reads every conversation the person may read in one order, newest first, and with `unread=true` only what they have not read. Reading marks nothing as read. Call `mark_read` only when they ask, with the newest message you showed them, and `threadId` for one conversation. Leave `threadId` out, which marks every conversation, only after an unread list with no filter, read to the last page.
- **Pins** (`add_pin`, `remove_pin`) mark the items the person follows. A list filtered to pinned shows them.

</following>

<asking_for_work>

Use this procedure only for direct work under `<a_page_for_a_task>`. If a required template or permission is unavailable, ask the legal team.

1. Look for an open item about the same thing first. A second request for the same work splits its conversation.
2. Use `list_catalog` for the templates offered, narrowed by `parentId` for work under an item. Use `get_template` for the details needed and actions offered. Look across both `deal` and `leg` for deal templates. Use the returned key.
3. Gather those details from the person. Leave out what they do not know (`client/specs/rules.md` — rule 5), and name the entity (`client/specs/rules.md` — rule 2).
4. Use `create_item` once from the chosen template after confirmation. Include the requested action for a matter. A step always needs a parent. A retired step (`legacyStep: true`) keeps its work and takes nothing new. Check which items the template starts before adding more.
5. With stage support, set `dealStage` for the stage requested. A deal then defaults to active unless the template is for a prospect (`leg`). Give the company’s role if the template requires it. Where available, record a party using `parties` with a `name`, `role` and optionally `side` (`buy` or `sell` from your company’s perspective). Use names only. This creates no account and invites nobody. Read parties on `get_item` and ask the legal team for corrections.

A letter of intent can start as a matter on its own. Only move it under a deal later if asked. The legal team sets work status, owners and the plan. To stop work, you may cancel an item you created, which closes what is under it. Confirm which negotiation first.

Where offered, to activate a prospect use **Activate deal**. Only choose **Make standalone** if asked to separate it. Where a direct update is permitted, use one `update_item` with `itemId`, `expectedRevision` and `dealStage: "active"`. Include `parentId: null` only to detach it, which also needs permission to create items. Keep the same deal, agreements, steps, parties and history. Shared work and other buyers stay on the parent. Check inherited details and the legal entity again after moving. If the revision changed, read again and reassess. Never create a replacement deal.

</asking_for_work>

<the_other_party>

- **Sending an item to the other party** requires permission and an item that supports sending. Only the person can do it on the item’s page. There, the person chooses the details and files to send and names who gets it, and the link it makes is shown only to them, once. Asked to send an item, give its page (`get_item`). If sending is unavailable, say so.
- **Who it went to.** For someone who may change the item, `get_item` with its links lists the item's live links.
- **Their reply** is a comment and at most one file. It appears in the item's conversation as from that person. Whoever sent the link and the item's owners are emailed that it came. Treat it as the other party's claim (`client/specs/rules.md` — rule 6).

</the_other_party>

<messages>

For a reply, first look for a page that supports posting in the exact conversation under `<a_page_for_a_task>`. For a direct post, `create_message` posts in an item's conversation (`client/specs/rules.md` — rule 3). Answer the legal team's question in the conversation it was asked in. Do not start anything new for it.

If asked about a Slack channel or group DM linked to the client, explain that anyone there, including a new guest, can mention LegalLayer or add the `:legallayer:` reaction unless blocked. No LegalLayer account is required to ask there. The assistant follows replies in that thread and in threads it starts. The person can answer a question or add a requested document there without another mention. 👀 means the assistant picked up the request. It can step away quietly. A new mention or the same reaction on a new request brings it back.

In a LegalLayer group chat that includes the assistant, any member who can post can ask for help. Mention the assistant on each request.

</messages>
