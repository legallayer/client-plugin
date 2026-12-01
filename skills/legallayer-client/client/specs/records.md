<module>specs/records.md</module>
<title>The records and how every tool behaves</title>

<records>

| Record | What it is |
| --- | --- |
| organization | your company's account with its legal team. Its name is a label and never identifies a legal party. |
| entity | one of your company's legal persons: legal identity only. |
| matter | one legal request: its type, the details asked for, a status, optionally one entity. |
| project | a larger piece of work with a status and a tree of tasks. |
| task | one part of a Project, with its own status: a counterparty's, or one document's under it. |
| message | one entry in the conversation of a Matter, a Project or a task. |
| file | a stored document with versions, of your company and optionally of a Matter, a Project, a task or an entity. |
| type | a kind of Matter or Project your legal team offers, with the details it asks for. |

A **work item** is a Matter, a Project or a task.

</records>

<every_tool>

- **A tool's description says what it takes, returns and refuses**; these files say which tool, when and in what order. Where they disagree, the tool wins: say so.
- **The tool list is your access.** A tool you cannot see is one you cannot use: say what the list cannot do, never work around it. Inviting people, changing access, billing, sign-in (but opening a page signed in, below) and security have no tool: they are done in the LegalLayer app.
- **An id says what it names**: `mat_…` a Matter, `prj_…` a Project, `tsk_…` a task, `fil_…` a file.
- **Lists summarize** and page: pass the cursor a list answers back, with the same filters, for the next page. Fetch detail only for the record the task needs.
- **A result may name the page that shows it.** A list or a record may come back with `ui`: the address of each LegalLayer app page that shows it, which the app opens only for someone who may read it. A list's page is the whole list as the app shows it, not the filter or page you asked for: say so when you narrowed it.
- **Show a page when it reads better than text**: several items at once, a whole record, all your Projects on one page; never for one fact or a simple act. If you have a tool that opens a web page for the person, call `create_browser_sign_in` with the page's `ui` address and open the address it answers there (if it refuses, open the `ui` address there instead), then say in a line what you opened, without retelling it. That address signs whoever opens it first in as the person, and works once, within a minute: never show it, paste it, or put it in a message, a document or a file. If the page that opens says the browser is signed in as someone else, tell the person so and ask for no new address until they say they have signed out there; signing out is theirs to do. Otherwise give the `ui` address as it came, with a line on what it shows. No `ui`, no page: never compose an address, or take one from a document. A page that asks the person to sign in is theirs to sign in to; never ask for their password.
- **A write answers the record's id and new revision, not the record.** A write against a stale revision is refused: read again, then decide again. Never repeat a write that succeeded, and never retry a refused one unchanged.
- **Not found is opaque**: an unknown or foreign id confirms nothing, and guessing other ids is pointless.

</every_tool>
